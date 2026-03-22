---

## Step 1 — Activate the virtual environment and create the jobs directory

```bash
source venv/bin/activate
mkdir -p /home/ubuntu/spark_jobs
```

---

## Step 2 — Create the PySpark job script

```bash
cd /home/ubuntu/spark_jobs
vi s3_csv_to_json.py
```

> Press **i** to enter insert mode, paste the script below, then press **Esc** and type **:wq!** to save and exit.

```python
from pyspark.sql import SparkSession
from pyspark.sql.types import *
from pyspark.sql.functions import *
from pyspark.sql.window import *

spark = (
    SparkSession.builder
    .appName("s3-csv-to-json")
    .config("spark.hadoop.fs.s3a.impl", "org.apache.hadoop.fs.s3a.S3AFileSystem")
    .config(
        "spark.hadoop.fs.s3a.aws.credentials.provider",
        "com.amazonaws.auth.DefaultAWSCredentialsProviderChain",
    )
    .config("spark.hadoop.fs.s3a.endpoint", "s3.us-east-1.amazonaws.com")
    .getOrCreate()
)

# Read CSV from S3
df = (
    spark.read
    .option("header", "true")
    .option("inferSchema", "true")
    .csv("s3a://<source-bucket>/<path>/")
)

# Write output as JSON, partitioned by timestamp
df.write.mode("overwrite").format("json").partitionBy("time_stamp").save("s3a://<target-bucket>/<path>/")
```

> Replace `<source-bucket>` and `<target-bucket>` with your actual S3 bucket names and paths.

---

## Step 3 — Create the Airflow DAG

```bash
cd /home/ubuntu/airflow/dags/
vi spark_s3_job.py
```

> Press **i** to enter insert mode, paste the DAG below, then press **Esc** and type **:wq!** to save and exit.

```python
from airflow import DAG
from airflow.operators.bash import BashOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'airflow',
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
}

SPARK_SUBMIT = "/home/ubuntu/venv/bin/spark-submit"
SCRIPT_PATH  = "/home/ubuntu/spark_jobs/s3_csv_to_json.py"
PACKAGES     = "org.apache.hadoop:hadoop-aws:3.3.4,com.amazonaws:aws-java-sdk-bundle:1.12.641"

with DAG(
    dag_id='spark_s3_csv_to_json',
    default_args=default_args,
    start_date=datetime(2024, 1, 1),
    schedule='@daily',
    catchup=False,
    tags=['spark', 's3'],
) as dag:

    # Task 1 — Verify the script exists before submitting
    check_script = BashOperator(
        task_id='check_script_exists',
        bash_command=f'test -f {SCRIPT_PATH} && echo "Script found" || exit 1',
    )

    # Task 2 — Submit the PySpark job via spark-submit
    submit_spark_job = BashOperator(
        task_id='submit_spark_job',
        bash_command=f"""
            {SPARK_SUBMIT} \
            --packages {PACKAGES} \
            --conf spark.hadoop.fs.s3a.impl=org.apache.hadoop.fs.s3a.S3AFileSystem \
            --conf spark.hadoop.fs.s3a.aws.credentials.provider=com.amazonaws.auth.DefaultAWSCredentialsProviderChain \
            --conf spark.hadoop.fs.s3a.endpoint=s3.us-east-1.amazonaws.com \
            {SCRIPT_PATH}
        """,
    )

    # Task 3 — Verify output landed in S3
    verify_output = BashOperator(
        task_id='verify_output',
        bash_command='aws s3 ls s3://<target-bucket>/Target/ && echo "Output verified!"',
    )

    # Task dependency chain
    check_script >> submit_spark_job >> verify_output
```

---

## Step 5 — Verify the DAG is picked up by Airflow

### List all DAGs and filter for the new one

```bash
airflow dags list | grep spark_s3
```

### Validate the DAG file for syntax errors

```bash
python ~/airflow/dags/spark_s3_job.py
```

> If this command returns no output and exits cleanly, the DAG is syntactically valid.

---

## Step 6 — Pre-flight checklist

| Check | Command |
|---|---|
| Script exists | `ls /home/ubuntu/spark_jobs/s3_csv_to_json.py` |
| spark-submit works | `spark-submit --version` |
| S3 bucket accessible | `aws s3 ls s3://<bucket-name>` |
| AWS identity confirmed | `aws sts get-caller-identity` |

**IAM role check — IMDSv1:**

```bash
curl http://169.254.169.254/latest/meta-data/iam/info
```

**IAM role check — IMDSv2 (use if IMDSv1 returns 401 or no response):**

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/info

curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/<IAM-role-name>
```

> Replace `<IAM-role-name>` with the name of the role attached to your EC2 instance.

---

## Step 7 — Trigger the DAG

### Stop any running Airflow processes

```bash
ps -ef | grep -i airflow
pkill -f airflow
```

### Restart the webserver and scheduler

```bash
airflow webserver &
airflow scheduler &
```

### Open the Airflow UI and trigger the DAG

```
http://<ec2-public-ip-or-hostname>:8080
```

### Open the Airflow UI and trigger the DAG

Navigate to the Airflow web UI in your browser using your EC2 instance's public IP or hostname:

```
http://<ec2-public-ip-or-hostname>:8080
```

Once logged in, follow these steps to trigger the DAG:

1. In the **DAGs** list, use the search bar to find your DAG by its ID (e.g. `spark_s3_csv_to_json`).
2. Toggle the **Unpause** switch on the left side of the DAG row to enable it. Paused DAGs will not run on schedule or when manually triggered.
3. Click the **Trigger DAG** button (▶) on the right side of the row to start a manual run.
4. Click on the DAG name to open its detail view, then select the **Graph** or **Grid** tab to monitor task progress in real time.
5. Wait for all tasks to turn **green** (success). If any task turns **red** (failed), click on it and select **Logs** to investigate the error.

> **Note:** Task states: `queued` → `running` → `success` or `failed`. A task shown in light green is currently running; dark green indicates successful completion.

> **Port 8080 must be open** in your EC2 security group inbound rules. If the page is unreachable, go to **AWS Console → EC2 → Security → Inbound rules** and add a **Custom TCP** rule for port **8080** with your IP as the source.