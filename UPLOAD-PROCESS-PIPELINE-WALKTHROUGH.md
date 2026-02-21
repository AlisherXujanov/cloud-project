# Upload & Process Pipeline — Full Walkthrough

This document is a **step-by-step guide** to build one small AWS project that combines **three-tier architecture**, **serverless (S3 + Lambda)**, and **Docker/ECS**, all defined with **Terraform**. After you finish, you can honestly say: *"I built a pipeline where uploads go to S3, Lambda processes them and writes to RDS, and a containerized API serves the results."*

---

## Table of Contents

- [Upload \& Process Pipeline — Full Walkthrough](#upload--process-pipeline--full-walkthrough)
  - [Table of Contents](#table-of-contents)
  - [1. What You're Building](#1-what-youre-building)
  - [2. Architecture Overview](#2-architecture-overview)
  - [3. What You Need Installed](#3-what-you-need-installed)
  - [4. Phase 1: Project Setup](#4-phase-1-project-setup)
  - [5. Phase 2: Terraform — Infrastructure](#5-phase-2-terraform--infrastructure)
    - [5.1 Provider and variables](#51-provider-and-variables)
    - [5.2 VPC and subnets](#52-vpc-and-subnets)
    - [5.3 Security group (for RDS and Lambda/ECS)](#53-security-group-for-rds-and-lambdaecs)
    - [5.4 RDS (database)](#54-rds-database)
    - [5.5 Create the table in the database](#55-create-the-table-in-the-database)
    - [5.6 S3 bucket](#56-s3-bucket)
    - [5.7 Lambda (execution role and placeholder function)](#57-lambda-execution-role-and-placeholder-function)
    - [5.8 ECR and ECS (container registry and run the API)](#58-ecr-and-ecs-container-registry-and-run-the-api)
  - [6. Phase 3: Lambda Code (Serverless)](#6-phase-3-lambda-code-serverless)
  - [7. Phase 4: API + Docker App](#7-phase-4-api--docker-app)
  - [8. Phase 5: Deploy and Test](#8-phase-5-deploy-and-test)
  - [9. Interview Cheat Sheet](#9-interview-cheat-sheet)
  - [Summary Checklist](#summary-checklist)

---

## 1. What You're Building

**Idea:** A small system where:

- **Users** (or you, for testing) upload a file to an **S3 bucket**.
- **Lambda** runs automatically when the file lands. It reads the file metadata (size, name) and saves it into a **database (RDS)**.
- A **web API** (running in a **Docker** container on AWS) reads from that database and shows "processed files" (e.g. in JSON or a simple HTML list).

So in one project you get:

| Concept        | What you use                          |
|----------------|----------------------------------------|
| **Three-tier** | Frontend/API → App (container) → RDS   |
| **Serverless** | S3 event → Lambda (Python/Boto3) → RDS |
| **Docker**     | Your API in a container → ECR → ECS    |
| **IaC**        | Terraform for VPC, RDS, S3, Lambda, ECR, ECS |

The project **makes sense** because it mimics a real pattern: *upload → auto-process → view results*.

---

## 2. Architecture Overview

```
┌─────────────┐     upload       ┌─────────────┐    event     ┌─────────────┐
│   Browser   │ ───────────────► │  S3 Bucket  │ ───────────► │   Lambda    │
└─────────────┘                  └─────────────┘              └──────┬──────┘
       │                                                             │
       │  GET /files                                                 │  insert row
       ▼                                                             ▼
┌─────────────┐                  ┌─────────────┐              ┌─────────────┐
│  API (HTML  │ ◄── read ─────── │    RDS      │ ◄─────────── │  (metadata) │
│  or JSON)   │                  │  (Postgres) │              └─────────────┘
└──────┬──────┘                  └─────────────┘
       │
       │  runs inside
       ▼
┌─────────────┐
│ Docker → ECS│  (or EC2)
└─────────────┘
```

- **Terraform** creates: VPC, subnets, RDS, S3 bucket, Lambda + trigger, ECR repo, ECS cluster + task + service (or EC2).

---

## 3. What You Need Installed

Before starting, have these on your machine:

| Tool        | Purpose                    | How to check           |
|------------|----------------------------|------------------------|
| **Terraform** | Create AWS resources     | `terraform version`    |
| **AWS CLI**   | Auth and ad-hoc commands | `aws --version`        |
| **Docker**    | Build and run container  | `docker --version`     |
| **Python 3.10+** | Lambda + API code    | `python --version`     |

**AWS account:** You need an AWS account and a user with permissions for VPC, RDS, S3, Lambda, ECR, ECS (and IAM for roles). Use a **sandbox or personal account** to avoid affecting production.

**Configure AWS CLI:**

```bash
aws configure
```

Enter:

- **AWS Access Key ID**
- **AWS Secret Access Key**
- **Default region** (e.g. `us-east-1`)

You will use this region everywhere (Terraform, Lambda, ECR, ECS).

---

## 4. Phase 1: Project Setup

**What you're doing:** Creating a clear folder structure so Terraform, Lambda code, and the API app don't get mixed up.

**Steps:**

1. Create a new folder (e.g. `upload-process-pipeline`) and go into it:
   ```bash
   mkdir upload-process-pipeline
   cd upload-process-pipeline
   ```

2. Inside it, create these folders (you'll add files in the next phases):
   ```text
   upload-process-pipeline/
   ├── terraform/          ← all .tf files
   ├── lambda/             ← Lambda function code
   └── app/                ← API + Dockerfile
   ```

3. **Optional but recommended:** Initialize a Git repo and use a `.gitignore` that includes:
   - `terraform/.terraform/`
   - `terraform/*.tfstate`
   - `terraform/*.tfstate.backup`
   - `*.tfvars` (if you put secrets in vars; better to use env or AWS Secrets Manager)

**Why this order:** You'll write Terraform first so the infrastructure exists, then add Lambda code and the app that use that infrastructure.

---

## 5. Phase 2: Terraform — Infrastructure

**What you're doing:** Defining all AWS resources in code. You will create the network (VPC, subnets), then the database (RDS), then S3 and Lambda, then ECR and ECS. Run Terraform from inside the `terraform/` directory.

Use a **single AWS region** everywhere (e.g. `us-east-1`). Replace `YOUR_AWS_REGION` and `YOUR_ACCOUNT_ID` where noted.

---

### 5.1 Provider and variables

**File: `terraform/provider.tf`**

- Create `terraform/provider.tf` and set the AWS provider and default region (use your region, e.g. `us-east-1`).

**What to put in the file:**

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"   # change to your region
}
```

**What you need to do:** Create the file, set `region` to your chosen region, then run:

```bash
cd terraform
terraform init
```

**Interview point:** "I use the AWS provider and pin the version so the project is reproducible."

---

### 5.2 VPC and subnets

**File: `terraform/vpc.tf`**

- You need a VPC and at least two subnets (in two availability zones) so RDS and ECS can run in a proper network.

**What to put in the file:**

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "upload-pipeline-vpc"
  }
}

resource "aws_subnet" "public_a" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = data.aws_availability_zones.available.names[0]

  tags = { Name = "upload-pipeline-public-a" }
}

resource "aws_subnet" "public_b" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = data.aws_availability_zones.available.names[1]

  tags = { Name = "upload-pipeline-public-b" }
}

data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "upload-pipeline-igw" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
  tags = { Name = "upload-pipeline-public-rt" }
}

resource "aws_route_table_association" "public_a" {
  subnet_id      = aws_subnet.public_a.id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "public_b" {
  subnet_id      = aws_subnet.public_b.id
  route_table_id = aws_route_table.public.id
}
```

**What you need to do:** Create `vpc.tf` with the content above. Then run:

```bash
terraform plan
terraform apply
```

Type `yes` when prompted. After this, you have a VPC and two public subnets.

**Interview point:** "I created a VPC and two subnets in different AZs for availability, and an internet gateway so resources that need to reach the internet (e.g. Lambda, ECS pulling images) can."

---

### 5.3 Security group (for RDS and Lambda/ECS)

**File: `terraform/security_groups.tf`**

- RDS must only accept connections from your app (and optionally from Lambda if you run it in the VPC). For simplicity, one security group allows traffic from within the VPC.

**What to put in the file:**

```hcl
resource "aws_security_group" "app" {
  name        = "upload-pipeline-app"
  description = "Allow app and Lambda to talk to RDS and outbound"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "Postgres from VPC"
    from_port   = 5432
    to_port     = 5432
    protocol    = "tcp"
    cidr_blocks = [aws_vpc.main.cidr_block]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "upload-pipeline-app" }
}
```

**What you need to do:** Create the file and run `terraform apply` again. No need to change anything if your VPC CIDR is 10.0.0.0/16.

**Interview point:** "Only resources inside the VPC can connect to RDS on port 5432; nothing from the public internet can."

---

### 5.4 RDS (database)

**File: `terraform/rds.tf`**

- You need a small PostgreSQL instance and a database and user for the app and Lambda. We use a **default password in a variable** only for learning; in production you’d use Secrets Manager.

**What to put in the file:**

```hcl
variable "db_password" {
  description = "Password for RDS master"
  type        = string
  sensitive   = true
}

resource "aws_db_subnet_group" "main" {
  name       = "upload-pipeline-db-subnet"
  subnet_ids = [aws_subnet.public_a.id, aws_subnet.public_b.id]
  tags       = { Name = "upload-pipeline-db-subnet" }
}

resource "aws_db_instance" "main" {
  identifier             = "upload-pipeline-db"
  engine                 = "postgres"
  engine_version         = "15"
  instance_class         = "db.t3.micro"
  allocated_storage      = 20
  storage_encrypted      = false
  db_name                = "pipeline"
  username               = "pipeline_admin"
  password               = var.db_password
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.app.id]
  publicly_accessible    = true
  skip_final_snapshot    = true

  tags = { Name = "upload-pipeline-db" }
}

output "rds_endpoint" {
  value     = aws_db_instance.main.endpoint
  sensitive = false
}

output "rds_address" {
  value = aws_db_instance.main.address
}
```

**What you need to do:**

1. Create `rds.tf` with the content above.
2. Set the DB password when applying (never commit this in a file):
   ```bash
   terraform apply -var="db_password=YourSecurePassword123!"
   ```
   Or create a file `terraform/terraform.tfvars` (and add it to `.gitignore`) with:
   ```hcl
   db_password = "YourSecurePassword123!"
   ```
   Then run `terraform apply`.

3. Wait for RDS to be available (several minutes). You can check in the AWS Console (RDS → Databases).

**Interview point:** "I created a PostgreSQL RDS in a DB subnet group and restricted access with a security group so only the app (and Lambda, if in VPC) can connect."

---

### 5.5 Create the table in the database

**What you're doing:** Lambda and the API will read/write a simple table. You create it once.

**Option A — Using `psql` (if installed):**

- Get the endpoint from Terraform output: `terraform output rds_endpoint`
- Connect (replace with your endpoint and password):
  ```bash
  PGPASSWORD='YourSecurePassword123!' psql -h <rds_endpoint> -U pipeline_admin -d pipeline
  ```
- Run:
  ```sql
  CREATE TABLE processed_files (
    id SERIAL PRIMARY KEY,
    bucket TEXT NOT NULL,
    "key" TEXT NOT NULL,
    size_bytes BIGINT,
    processed_at TIMESTAMPTZ DEFAULT NOW()
  );
  ```

**Option B — Using a one-off Lambda or a small script:** You could add a Terraform `null_resource` that runs a local script with `psql`, or run the same SQL from your laptop with `psql` as above.

**What you need to do:** However you can run SQL against your RDS, create the table `processed_files` as above. Then both Lambda and the API will use it.

---

### 5.6 S3 bucket

**File: `terraform/s3.tf`**

- One bucket for uploads. Lambda will be triggered when objects are put here.

**What to put in the file:**

```hcl
resource "aws_s3_bucket" "uploads" {
  bucket = "upload-pipeline-uploads-${data.aws_caller_identity.current.account_id}"

  tags = { Name = "upload-pipeline-uploads" }
}

resource "aws_s3_bucket_public_access_block" "uploads" {
  bucket = aws_s3_bucket.uploads.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

data "aws_caller_identity" "current" {}
```

**What you need to do:** Create `s3.tf`, run `terraform apply`. The bucket name is unique per account.

**Interview point:** "I created an S3 bucket and blocked public access so only our Lambda and IAM roles can access it."

---

### 5.7 Lambda (execution role and placeholder function)

**What you're doing:** Lambda needs an IAM role to read from S3 and (if you give it network access) to reach RDS. You’ll add the function code in Phase 3; here you create the role and a placeholder so Terraform can create the event trigger.

**File: `terraform/lambda.tf`**

- Create the IAM role and a Lambda function that you will later update with real code. The function will be triggered by S3 Put.

**What to put in the file (adjust paths if your Lambda zip is elsewhere):**

```hcl
# IAM role for Lambda
resource "aws_iam_role" "lambda" {
  name = "upload-pipeline-lambda-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "lambda_basic" {
  role       = aws_iam_role.lambda.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}

resource "aws_iam_role_policy_attachment" "lambda_vpc" {
  role       = aws_iam_role.lambda.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole"
}

resource "aws_iam_role_policy" "lambda_s3" {
  name = "lambda-s3-read"
  role = aws_iam_role.lambda.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["s3:GetObject", "s3:GetObjectVersion"]
      Resource = "${aws_s3_bucket.uploads.arn}/*"
    }]
  })
}

# You will zip the Lambda code in Phase 3 and run terraform apply again
data "archive_file" "lambda_zip" {
  type        = "zip"
  source_dir  = "${path.module}/../lambda"
  output_path = "${path.module}/lambda.zip"
}

resource "aws_lambda_function" "processor" {
  filename         = data.archive_file.lambda_zip.output_path
  function_name    = "upload-pipeline-processor"
  role             = aws_iam_role.lambda.arn
  handler          = "index.handler"
  source_code_hash = data.archive_file.lambda_zip.output_base64sha256
  runtime          = "python3.11"
  timeout          = 30

  vpc_config {
    subnet_ids         = [aws_subnet.public_a.id, aws_subnet.public_b.id]
    security_group_ids = [aws_security_group.app.id]
  }

  environment {
    variables = {
      RDS_HOST     = aws_db_instance.main.address
      RDS_PORT     = tostring(aws_db_instance.main.port)
      RDS_DB       = aws_db_instance.main.db_name
      RDS_USER     = aws_db_instance.main.username
      RDS_PASSWORD = aws_db_instance.main.password
    }
  }
}

resource "aws_lambda_permission" "allow_s3" {
  statement_id  = "AllowExecutionFromS3"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.processor.function_name
  principal     = "s3.amazonaws.com"
  source_arn    = aws_s3_bucket.uploads.arn
}

resource "aws_s3_bucket_notification" "uploads" {
  bucket = aws_s3_bucket.uploads.id

  lambda_function {
    lambda_function_arn = aws_lambda_function.processor.arn
    events              = ["s3:ObjectCreated:*"]
  }

  depends_on = [aws_lambda_permission.allow_s3]
}

output "lambda_function_name" {
  value = aws_lambda_function.processor.function_name
}

output "s3_bucket_name" {
  value = aws_s3_bucket.uploads.id
}
```

**Important:** Lambda must run inside the VPC (same subnets and security group as the app) so it can connect to RDS. The `lambda.tf` block above already includes `vpc_config` and the `lambda_vpc` policy attachment so Lambda can create network interfaces in the VPC.

**What you need to do:**

1. Create the Lambda code in Phase 3 first (so `../lambda` exists and zips correctly), then create `lambda.tf` with the full content above.
2. Run `terraform apply`. Terraform will zip `../lambda` and create the function and S3 trigger.

**Interview point:** "Lambda is triggered by S3 ObjectCreated. I gave it an IAM role to read S3 and run in the VPC so it can connect to RDS. I pass DB connection details via environment variables."

---

### 5.8 ECR and ECS (container registry and run the API)

**What you're doing:** ECR holds your Docker image; ECS runs it so the API can connect to RDS.

**File: `terraform/ecr.tf`**

```hcl
resource "aws_ecr_repository" "api" {
  name                 = "upload-pipeline-api"
  image_tag_mutability = "MUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }
}

output "ecr_repository_url" {
  value = aws_ecr_repository.api.repository_url
}
```

**File: `terraform/ecs.tf`**

- This is a minimal ECS Fargate setup: one task definition (with placeholders for the image URL and DB env vars), one service. You’ll need an Application Load Balancer (ALB) to expose the API; that’s a few more resources (ALB, target group, listener, and security group allowing 80/443 from the internet and from the ALB to the task on 8000). For the walkthrough we keep the idea; you can add ALB in a follow-up or use a single EC2 to simplify.

**Simpler alternative for “one small project”:** Use **one EC2 instance** instead of ECS:

- Terraform creates an EC2 in one of your subnets, with the app security group.
- User data installs Docker, logs into ECR, pulls the image, and runs it with env vars (from Terraform template).
- You get the “Docker + AWS” story without ALB/ECS complexity.

**What to put for ECS (minimal, so you see the pattern):**

```hcl
resource "aws_ecs_cluster" "main" {
  name = "upload-pipeline-cluster"
}

resource "aws_iam_role" "ecs_task_execution" {
  name = "upload-pipeline-ecs-exec"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = { Service = "ecs-tasks.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ecs_exec" {
  role       = aws_iam_role.ecs_task_execution.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

resource "aws_ecs_task_definition" "api" {
  family                   = "upload-pipeline-api"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "256"
  memory                   = "512"
  execution_role_arn       = aws_iam_role.ecs_task_execution.arn

  container_definitions = jsonencode([{
    name  = "api"
    image = "${aws_ecr_repository.api.repository_url}:latest"
    portMappings = [{ containerPort = 8000 }]
    environment = [
      { name = "RDS_HOST", value = aws_db_instance.main.address },
      { name = "RDS_PORT", value = tostring(aws_db_instance.main.port) },
      { name = "RDS_DB", value = aws_db_instance.main.db_name },
      { name = "RDS_USER", value = aws_db_instance.main.username },
      { name = "RDS_PASSWORD", value = aws_db_instance.main.password }
    ]
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = "/ecs/upload-pipeline-api"
        "awslogs-region"        = data.aws_region.current.name
        "awslogs-create-group"  = "true"
      }
    }
  }])
}

data "aws_region" "current" {}

resource "aws_ecs_service" "api" {
  name            = "upload-pipeline-api"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = 1
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = [aws_subnet.public_a.id, aws_subnet.public_b.id]
    security_group_ids = [aws_security_group.app.id]
    assign_public_ip = true
  }
}
```

**What you need to do:** Create `ecr.tf` and `ecs.tf`. After you build and push the Docker image (Phase 4), run `terraform apply`. ECS will run your API container and pass RDS env vars. To expose it on the internet you’d add an ALB; for the walkthrough you can test by running the same container locally with the same env vars, or add a simple ALB + listener in another `.tf` file.

**Interview point:** "I store the API image in ECR and run it on ECS Fargate with the same security group as RDS so the container can connect to the database. I pass credentials via environment variables."

---

## 6. Phase 3: Lambda Code (Serverless)

**What you're doing:** Writing the code that runs when a file is uploaded to S3. It reads the S3 event, gets object metadata (or the object itself if needed), and inserts a row into RDS.

**Steps:**

1. In the `lambda/` folder (next to `terraform/`), create a file named `index.py`.

2. **What to put in `lambda/index.py`:**

```python
import os
import json
import boto3
import psycopg2
from datetime import datetime

def handler(event, context):
    """
    Triggered by S3 ObjectCreated. Reads bucket/key from event,
    gets object metadata from S3, inserts a row into RDS.
    """
    bucket = event["Records"][0]["s3"]["bucket"]["name"]
    key = event["Records"][0]["s3"]["object"]["key"]

    s3 = boto3.client("s3")
    head = s3.head_object(Bucket=bucket, Key=key)
    size = head.get("ContentLength", 0)

    conn = psycopg2.connect(
        host=os.environ["RDS_HOST"],
        port=os.environ["RDS_PORT"],
        dbname=os.environ["RDS_DB"],
        user=os.environ["RDS_USER"],
        password=os.environ["RDS_PASSWORD"],
    )
    cur = conn.cursor()
    cur.execute(
        """
        INSERT INTO processed_files (bucket, "key", size_bytes, processed_at)
        VALUES (%s, %s, %s, %s)
        """,
        (bucket, key, size, datetime.utcnow()),
    )
    conn.commit()
    cur.close()
    conn.close()

    return {"statusCode": 200, "body": json.dumps({"bucket": bucket, "key": key, "size": size})}
```

3. **Dependencies:** Lambda needs `psycopg2` in the deployment package. Install it in a folder and zip that folder (or use a Lambda layer). Easiest for learning: install locally and zip:

   - Create a folder `lambda/lib` and install there:
     ```bash
     pip install psycopg2-binary -t lambda/lib
     ```
   - In the Terraform zip, include `lambda/lib` so that `index.py` and `lib/` are at the root of the zip. So in Terraform you might zip the **contents** of `lambda/` (including `lib/`) into one zip. So your Terraform `source_dir` should be `lambda/` and the zip should contain `index.py` and `lib/` (so handler stays `index.handler`). So keep `source_dir = "${path.module}/../lambda"` and ensure `lambda/` has `index.py` and a `lib/` with psycopg2. Then the handler can stay `index.handler`.

   **Alternative:** Use a Lambda layer for `psycopg2` and keep the Terraform zip only your code. For the walkthrough, bundling `lib` inside the zip is fine.

4. **What you need to do:** Save `index.py`, install `psycopg2-binary` into `lambda/lib`, ensure Terraform zips the whole `lambda/` directory (so the zip has `index.py` and `lib/`). Run `terraform apply` again so Lambda gets the new code.

**Interview point:** "The handler receives the S3 event, uses Boto3 to get object metadata, connects to RDS with psycopg2, and inserts a row. No polling—event-driven."

---

## 7. Phase 4: API + Docker App

**What you're doing:** Building a small API that reads from the `processed_files` table and serving it from a Docker container so you can run it locally and later push to ECR and run on ECS.

**Steps:**

1. **Create `app/` contents:**

   - **`app/requirements.txt`:**
     ```text
     fastapi
     uvicorn
     psycopg2-binary
     ```

   - **`app/main.py`** (or `app/app.py` and change the Docker CMD to match):
     ```python
     import os
     from fastapi import FastAPI
     from fastapi.responses import HTMLResponse
     import psycopg2
     from psycopg2.extras import RealDictCursor

     app = FastAPI(title="Upload Pipeline API")

     def get_conn():
         return psycopg2.connect(
             host=os.environ.get("RDS_HOST", "localhost"),
             port=os.environ.get("RDS_PORT", "5432"),
             dbname=os.environ.get("RDS_DB", "pipeline"),
             user=os.environ.get("RDS_USER", "pipeline_admin"),
             password=os.environ.get("RDS_PASSWORD", ""),
             cursor_factory=RealDictCursor,
         )

     @app.get("/health")
     def health():
         return {"status": "ok"}

     @app.get("/files")
     def list_files():
         conn = get_conn()
         cur = conn.cursor()
         cur.execute("SELECT id, bucket, key, size_bytes, processed_at FROM processed_files ORDER BY processed_at DESC")
         rows = cur.fetchall()
         cur.close()
         conn.close()
         return {"files": rows}

     @app.get("/", response_class=HTMLResponse)
     def home():
         return """
         <!DOCTYPE html>
         <html>
           <head><title>Upload Pipeline</title></head>
           <body>
             <h1>Processed Files</h1>
             <p>GET <a href="/files">/files</a> for JSON.</p>
           </body>
         </html>
         """
     ```

2. **Dockerfile in `app/Dockerfile`:**

   ```dockerfile
   FROM python:3.11-slim
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   COPY . .
   EXPOSE 8000
   CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
   ```

   If you named the file `app.py`, use `app:app` in CMD.

3. **Run locally (optional but recommended):**
   - Set env vars to your RDS endpoint and credentials.
   - Run:
     ```bash
     cd app
     docker build -t upload-pipeline-api .
     docker run -p 8000:8000 -e RDS_HOST=... -e RDS_PORT=5432 -e RDS_DB=pipeline -e RDS_USER=pipeline_admin -e RDS_PASSWORD=... upload-pipeline-api
     ```
   - Open `http://localhost:8000/files` and `/health` to confirm DB connectivity.

**What you need to do:** Create the files above, build the image, run it locally with your RDS env vars, then in Phase 5 push to ECR and deploy.

**Interview point:** "The API is a small FastAPI app that connects to RDS and exposes /files. I containerized it with Docker and run it on ECS; Terraform passes RDS credentials via environment variables."

---

## 8. Phase 5: Deploy and Test

**What you're doing:** Pushing your Docker image to ECR, updating ECS (or running the container on EC2), and verifying the full flow.

**Steps:**

1. **Log in to ECR (use your region and account):**
   ```bash
   aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin YOUR_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com
   ```

2. **Build and tag:**
   ```bash
   cd app
   docker build -t upload-pipeline-api .
   docker tag upload-pipeline-api:latest YOUR_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/upload-pipeline-api:latest
   ```

3. **Push:**
   ```bash
   docker push YOUR_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/upload-pipeline-api:latest
   ```

4. **Force ECS to deploy the new image (if using ECS):**
   ```bash
   aws ecs update-service --cluster upload-pipeline-cluster --service upload-pipeline-api --force-new-deployment --region us-east-1
   ```

5. **Test the pipeline:**
   - Upload a file to the S3 bucket:
     ```bash
     aws s3 cp somefile.txt s3://upload-pipeline-uploads-YOUR_ACCOUNT_ID/
     ```
   - Check Lambda logs in CloudWatch to confirm it ran.
   - Call your API (if exposed via ALB or EC2) at `GET /files` and confirm a new row appears. If you only ran the container locally, run it again with RDS env vars and hit `/files` after uploading to S3.

**What you need to do:** Replace YOUR_ACCOUNT_ID and region in every command. Run the S3 upload and verify the row in the API response.

---

## 9. Interview Cheat Sheet

Use this to describe the project in an interview.

| Topic | What to say |
|-------|-------------|
| **Project** | "I built a small upload pipeline: files go to S3, Lambda processes them and writes metadata to RDS, and a containerized API serves that list." |
| **Three-tier** | "Presentation is the API’s HTML or a frontend; application tier is the FastAPI app in Docker; data tier is PostgreSQL on RDS." |
| **Serverless** | "S3 triggers Lambda on ObjectCreated. Lambda uses Boto3 to get object metadata and inserts into RDS. No polling." |
| **Docker** | "The API runs in a Docker container. I build the image, push to ECR, and ECS runs it so it can connect to RDS in the VPC." |
| **Terraform** | "All infrastructure is in Terraform: VPC, subnets, RDS, S3, Lambda and its role and trigger, ECR, ECS task and service. I run terraform apply to deploy." |
| **Security** | "RDS is in a private-style setup with a security group that only allows the app and Lambda. S3 is not public. Lambda and ECS have IAM roles with least privilege." |

---

## Summary Checklist

- [ ] Installed Terraform, AWS CLI, Docker, Python; configured `aws configure`.
- [ ] Created project folders: `terraform/`, `lambda/`, `app/`.
- [ ] Added Terraform: provider, VPC, security group, RDS, S3, Lambda (role, function, S3 trigger), ECR, ECS (or EC2).
- [ ] Created `processed_files` table in RDS.
- [ ] Wrote Lambda `index.py` and bundled psycopg2; applied Terraform.
- [ ] Wrote FastAPI app and Dockerfile; built and ran locally with RDS env vars.
- [ ] Pushed image to ECR; deployed on ECS (or EC2).
- [ ] Uploaded a file to S3 and verified a new row via `GET /files`.

Once this is done, you have one coherent project that demonstrates three-tier, serverless, and Docker on AWS with Terraform, and you can explain each part clearly in an interview.
