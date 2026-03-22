# EC2 — Airflow Installation Guide

Apache Airflow setup on an Ubuntu EC2 instance, including SQLite (lightweight) and PostgreSQL (production) options.

---

## Step 1 — Update the system

```bash
sudo apt update
```

---

## Step 2 — Install Python

```bash
sudo apt install python3 python3-pip
```

---

## Step 3 — Install a metadata database

Airflow requires a metadata database. Choose one option based on your workload:

### Option A — SQLite (lightweight; suitable for development and small jobs only)

```bash
sudo apt install sqlite3
```

### Option B — PostgreSQL (recommended for production and heavy workloads)

```bash
sudo apt-get install postgresql postgresql-contrib
sudo -i -u postgres
psql
```

```sql
CREATE DATABASE airflow;
CREATE USER airflow WITH PASSWORD 'airflow';
GRANT ALL PRIVILEGES ON DATABASE airflow TO airflow;
```

> MySQL is also a supported alternative to PostgreSQL.

---

## Step 4 — Install dependencies and create a virtual environment

```bash
sudo apt-get install libpq-dev
sudo apt install python3.12-venv
python3 -m venv venv
source venv/bin/activate
```

---

## Step 5 — Install Airflow and AWS providers

```bash
pip install "apache-airflow==2.9.3" \
  --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.9.3/constraints-3.12.txt"

pip install apache-airflow-providers-amazon apache-airflow-providers-ssh \
  --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.9.3/constraints-3.12.txt"
```

If you are using **PostgreSQL or MySQL**, update `airflow.cfg` to switch the executor and database connection string:

```bash
sed -i 's#SequentialExecutor#LocalExecutor#g' ~/airflow/airflow.cfg
sed -i 's#sqlite:////home/ubuntu/airflow/airflow.db#postgresql+psycopg2://airflow:airflow@localhost/airflow#g' ~/airflow/airflow.cfg
```

> Switching from `SequentialExecutor` to `LocalExecutor` allows tasks to run in parallel. This requires a non-SQLite database.

Initialise the database, create an admin user, and start the services:

```bash
airflow db init

airflow users create \
  -u airflow -f airflow -l airflow \
  -r Admin -e airflow@gmail.com \
  -p airflow

airflow webserver &
airflow scheduler &
```

---

## Step 6 — Access the Airflow web UI

Open the following URL in your browser:

```
http://<your-ec2-public-ip>:8080
```

> If the page is unreachable, navigate to your EC2 instance in the AWS Console → **Security** tab → **Inbound rules**. Add a rule for port **8080** (Custom TCP, source `0.0.0.0/0` or your IP) as shown below.

| Type | Port range | Source |
|------|-----------|--------|
| Custom TCP | 8080 | 0.0.0.0/0 (or restrict to your IP for security) |


<img width="1918" height="577" alt="image" src="https://github.com/user-attachments/assets/5f017f17-9ca6-4a9c-8f57-5f6847c93019" />
