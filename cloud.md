# Cloud Technologies: Languages and Tools Guide

## Overview

This document outlines the languages and formats used for various cloud technologies and concepts.

---

## 1. CI/CD

### Languages/Formats

- **YAML** (most common) — configuration files for CI/CD pipelines
  - GitHub Actions: `.github/workflows/*.yml`
  - GitLab CI: `.gitlab-ci.yml`
  - Jenkins: `Jenkinsfile` (Groovy or YAML)
  - CircleCI: `.circleci/config.yml`
- **Groovy** — Jenkins pipelines (declarative/scripted)
- **Bash/Shell scripts** — custom steps/commands
- **Python/Node.js** — custom scripts in pipelines

### Example Structure

```yaml
# GitHub Actions (YAML)
name: Deploy
on: [push]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: npm test
      - run: docker build .
```

> **Memorize:** CI/CD uses YAML config files (like GitHub Actions) with bash/Python scripts for custom steps.

---

## 2. Terraform

### Languages/Formats

- **HCL** (HashiCorp Configuration Language) — Terraform's own language
  - Files: `.tf` (main), `.tfvars` (variables)
- **JSON** — alternative format (less common)
- **Bash/PowerShell** — scripts to run Terraform commands

### Example Structure

```hcl
# main.tf (HCL)
resource "aws_instance" "web" {
  ami           = "ami-12345"
  instance_type = "t2.micro"
}
```

> **Memorize:** Terraform uses HCL (HashiCorp Configuration Language) — `.tf` files written in HCL syntax.

---

## 3. Docker/Containers

### Languages/Formats

- **Dockerfile** — special syntax (not a programming language, but a config format)
  - Uses commands like `FROM`, `RUN`, `COPY`, `CMD`
- **YAML** — Docker Compose files (`docker-compose.yml`)
- **Any language** — the app inside the container (Node.js, Python, Java, Go, etc.)

### Example Structure

```dockerfile
# Dockerfile
FROM node:18
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
CMD ["npm", "start"]
```

> **Memorize:** Docker uses Dockerfile syntax for building containers, and YAML for Docker Compose. The app inside can be any language (Node.js, Python, etc.).

---

## 4. Cloud Services (AWS)

### Languages/Tools

- **Python** — AWS SDK (boto3)
- **JavaScript/TypeScript** — AWS SDK for JavaScript
- **Terraform (HCL)** — Infrastructure as Code
- **CloudFormation (YAML/JSON)** — AWS native IaC
- **Bash/PowerShell** — AWS CLI commands
- **Go, Java, .NET** — AWS SDKs available

### Example Structure

```python
# Python (boto3)
import boto3
s3 = boto3.client('s3')
s3.create_bucket(Bucket='my-bucket')
```

```bash
# AWS CLI (Bash)
aws s3 mb s3://my-bucket
```

> **Memorize:** AWS can be managed via Python (boto3), JavaScript (AWS SDK), Terraform (HCL), CloudFormation (YAML/JSON), or AWS CLI (bash commands).

---

## 5. Load Balancer

### Languages/Tools

- **Terraform (HCL)** — define load balancers as code
- **CloudFormation (YAML/JSON)** — AWS native
- **Python (boto3)** — programmatic creation
- **AWS Console** — GUI (no code)
- **YAML** — Kubernetes Ingress (if using Kubernetes)

### Example Structure

```hcl
# Terraform (HCL)
resource "aws_lb" "main" {
  name               = "my-load-balancer"
  load_balancer_type = "application"
  subnets            = [subnet1, subnet2]
}
```

> **Memorize:** Load balancers are configured via Terraform (HCL), CloudFormation (YAML/JSON), or Python (boto3). In Kubernetes, you'd use YAML for Ingress.

---

## 6. Monitoring & Logging

### Languages/Tools

- **Python** — CloudWatch SDK, custom metrics/logs
- **JavaScript/TypeScript** — AWS SDK, logging libraries

### Structured Formats

- **JSON** — log format (most common)
- **YAML** — monitoring configs (Prometheus, Grafana)

### Query Languages

- **SQL-like** — CloudWatch Insights, LogQL (Loki)
- **PromQL** — Prometheus queries
- **Bash** — log parsing scripts

### Example Structure

```python
# Python (CloudWatch)
import boto3
cloudwatch = boto3.client('cloudwatch')
cloudwatch.put_metric_data(
    Namespace='MyApp',
    MetricData=[{'MetricName': 'Errors', 'Value': 5}]
)
```

```json
// JSON log format
{
  "timestamp": "2024-01-01",
  "level": "ERROR",
  "message": "Failed to connect"
}
```

> **Memorize:** Monitoring uses Python/JavaScript for sending metrics, JSON for logs, and SQL-like query languages (CloudWatch Insights) or PromQL (Prometheus) for analysis.

---

## Quick Summary Table

| Concept | Primary Language/Format | Secondary Options |
|---------|------------------------|-------------------|
| CI/CD | YAML (config files) | Bash, Python, Groovy (Jenkins) |
| Terraform | HCL (.tf files) | JSON (alternative) |
| Docker | Dockerfile syntax | YAML (Compose), any app language |
| Cloud Services | Python (boto3), JavaScript | Terraform (HCL), CloudFormation (YAML/JSON), AWS CLI (bash) |
| Load Balancer | Terraform (HCL), CloudFormation (YAML) | Python (boto3), YAML (Kubernetes) |
| Monitoring | Python/JavaScript (SDKs), JSON (logs) | SQL-like queries, PromQL, YAML (configs) |

---

## Teaching Answer Template

If asked: *"What languages do you use for [concept]?"*

### Your Answer Structure

> "For [concept], the primary language/format is [X] because [reason]. For example, [brief example]. You can also use [alternative] for [specific use case]."

### Example

> "For CI/CD, the primary format is YAML because most CI/CD tools (GitHub Actions, GitLab CI) use YAML config files. For example, you write a `.github/workflows/deploy.yml` file. You can also use bash scripts for custom commands, or Python/Node.js for more complex automation."

---

## Memorization Tips

- **YAML** = config files (CI/CD, Docker Compose, CloudFormation)
- **HCL** = Terraform (infrastructure)
- **Python/JavaScript** = AWS SDKs (programmatic cloud control)
- **JSON** = logs and some configs
- **Dockerfile** = container builds

> **Focus:** YAML and HCL are the most common declarative formats, with Python/JavaScript for programmatic control.
