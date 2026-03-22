---

## Step 1 — Install PySpark and AWS packages

```bash
pip install pyspark==3.5.1 boto3 awscli
```

---

## Step 2 — Install JDK and verify PySpark

PySpark requires Java. Install OpenJDK 11, then verify the Spark version before launching the interactive shell.

### Install OpenJDK 11

```bash
sudo apt install openjdk-11-jdk -y
```

### Verify Spark installation

```bash
spark-submit --version
```

### Launch the PySpark shell with S3 support

```bash
pyspark \
  --packages org.apache.hadoop:hadoop-aws:3.3.4,com.amazonaws:aws-java-sdk-bundle:1.12.641 \
  --conf spark.hadoop.fs.s3a.impl=org.apache.hadoop.fs.s3a.S3AFileSystem \
  --conf spark.hadoop.fs.s3a.aws.credentials.provider=com.amazonaws.auth.DefaultAWSCredentialsProviderChain \
  --conf spark.hadoop.fs.s3a.endpoint=s3.us-east-1.amazonaws.com
```

---

## Step 3 — Configure IAM for S3 access

There are two ways to grant your EC2 instance access to S3 — via an **IAM user** (access keys) or an **IAM role** attached directly to the instance. Using an IAM role is the recommended approach for EC2 as it avoids storing long-lived credentials.

### Option A — Create an IAM user (access key method)

1. Navigate to **IAM → Users → Create user** and enter a username.
2. Under **Add permissions**, attach the `AmazonS3FullAccess` and `AmazonEC2FullAccess` policies.
3. Go to **IAM → <username> → Security credentials → Create access key**.
4. Copy and securely store the **Access Key ID** and **Secret Access Key**.

<img width="1901" height="790" alt="image" src="https://github.com/user-attachments/assets/f205259b-847a-4a9a-9377-e9593b0dc561" />



<img width="1901" height="826" alt="image" src="https://github.com/user-attachments/assets/819d706f-194d-4432-ad65-aeca7377ca0b" />


<img width="1918" height="785" alt="image" src="https://github.com/user-attachments/assets/b0283e97-ea68-4eda-8455-f94dad3e1ab1" />


### Option B — Attach an IAM role to the EC2 instance (recommended)

1. Go to **AWS Console → EC2 → Instances** and select your instance.
2. Click **Actions → Security → Modify IAM Role**.
3. Create a new role (or select an existing one) and attach the policy below.
4. After attaching the role, add the `AmazonS3FullAccess` and `AmazonEC2FullAccess` managed policies to it.

Minimum recommended S3 policy (replace `bucketname` with your actual bucket):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::bucketname",
        "arn:aws:s3:::bucketname/*"
      ]
    }
  ]
}
```

> **Warning:** Never commit your AWS Access Key ID or Secret Access Key to a public repository. Use IAM roles on EC2 wherever possible to avoid storing long-lived credentials.

<img width="1910" height="792" alt="image" src="https://github.com/user-attachments/assets/cb60eaae-39cd-4dfd-9b6a-e64f3818cddb" />


**After Creating the role add permissions s3fullaccess and EC2fullaccess for the Role**



<img width="1896" height="816" alt="image" src="https://github.com/user-attachments/assets/4f21465b-b7e9-46f7-800f-366d28446766" />

### Configure the AWS CLI with your credentials (IAM user method only)

```bash
aws configure
```

Enter the following when prompted:

```
AWS Access Key ID:     <your-access-key-id>
AWS Secret Access Key: <your-secret-access-key>
Default region name:   us-east-1
Default output format: json
```

---

## Step 4 — Verify S3 access

### Check IAM metadata (IMDSv1)

```bash
curl http://169.254.169.254/latest/meta-data/iam/info
```

### If the above fails, use the token-based request (IMDSv2)

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/info

curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/<IAM-role-name>
```

> Replace `<IAM-role-name>` with the name of the IAM role attached to your EC2 instance.

### Confirm the active AWS identity

```bash
aws sts get-caller-identity
```

### List your S3 bucket contents

```bash
aws s3 ls s3://bucketname
```

> Use `s3://` (not `s3a://`) with the AWS CLI. The `s3a://` prefix is for Spark/Hadoop only.
