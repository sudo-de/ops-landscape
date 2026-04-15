# IaC — Infrastructure as Code

> Provision and manage infrastructure with code. No more clicking in cloud consoles. No more snowflake servers. Infrastructure that is versioned, tested, and reproducible.

---

## Why IaC

- Reproducible — spin up a clone of prod in 10 minutes
- Auditable — every change is a git commit
- Reversible — rollback infrastructure like code
- Scalable — provision 1 or 1000 servers the same way

---

## Terraform — beginner

### Core concepts

```
Provider    — plugin to talk to AWS, GCP, Azure, k8s etc.
Resource    — a piece of infrastructure (VM, VPC, S3 bucket)
Data source — read existing infrastructure (don't create it)
Variable    — input parameter
Output      — value to export after apply
State       — Terraform's record of what it created
Module      — reusable group of resources
```

### First Terraform config

```hcl
# main.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0c02fb55956c7d316"  # Amazon Linux 2
  instance_type = "t3.micro"

  tags = {
    Name        = "web-server"
    Environment = "dev"
  }
}

output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

```bash
terraform init          # download providers
terraform plan          # preview what will change
terraform apply         # apply changes (prompts for confirmation)
terraform apply -auto-approve  # skip prompt
terraform destroy       # destroy everything
terraform show          # show current state
terraform state list    # list managed resources
```

### Variables

```hcl
# variables.tf
variable "environment" {
  type        = string
  description = "Deployment environment"
  default     = "dev"
}

variable "instance_count" {
  type    = number
  default = 2
}

# Use in resources:
tags = {
  Environment = var.environment
}
```

```bash
# Pass variables
terraform apply -var="environment=prod"
terraform apply -var-file="prod.tfvars"

# prod.tfvars
environment    = "prod"
instance_count = 5
```

---

## Terraform — advanced

### Modules

```hcl
# modules/vpc/main.tf — reusable VPC module
resource "aws_vpc" "this" {
  cidr_block = var.cidr
  tags       = { Name = var.name }
}

# Call from root module:
module "prod_vpc" {
  source = "./modules/vpc"
  cidr   = "10.0.0.0/16"
  name   = "production"
}

output "vpc_id" {
  value = module.prod_vpc.vpc_id
}
```

### Remote state

```hcl
# Store state in S3 (required for team use)
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"  # prevents concurrent applies
    encrypt        = true
  }
}
```

### Data sources

```hcl
# Read existing resources without managing them
data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["production"]
  }
}

resource "aws_security_group" "app" {
  vpc_id = data.aws_vpc.existing.id
}
```

### Workspaces

```bash
terraform workspace new staging
terraform workspace new prod
terraform workspace select prod
terraform workspace list

# Use in config:
locals {
  instance_type = terraform.workspace == "prod" ? "t3.large" : "t3.micro"
}
```

### Project — advanced

Provision a production-like environment:
1. VPC with public/private/data subnets across 2 AZs
2. EC2 in private subnet behind an ALB in public subnet
3. RDS Postgres in data subnet
4. Security groups with least-privilege rules
5. All state in S3 with DynamoDB locking
6. Separate workspaces for staging and prod

---

## Terraform — pro

### Terragrunt — DRY Terraform at scale

```hcl
# terragrunt.hcl — root config
remote_state {
  backend = "s3"
  config = {
    bucket = "tf-state-${get_aws_account_id()}"
    key    = "${path_relative_to_include()}/terraform.tfstate"
    region = "us-east-1"
  }
}

# environments/prod/vpc/terragrunt.hcl
include "root" {
  path = find_in_parent_folders()
}

terraform {
  source = "../../../modules/vpc"
}

inputs = {
  cidr = "10.0.0.0/16"
  name = "prod"
}
```

### Policy as code with OPA / Sentinel

```rego
# opa/policy/no_public_s3.rego
package terraform

deny[msg] {
  resource := input.resource_changes[_]
  resource.type == "aws_s3_bucket"
  resource.change.after.acl == "public-read"
  msg := sprintf("S3 bucket %s must not be public", [resource.address])
}
```

```bash
# Check policy before apply
terraform plan -out=plan.tfplan
terraform show -json plan.tfplan | opa eval -d policy/ -I data.terraform.deny
```

---

## Ansible — beginner

```yaml
# inventory.yml
all:
  hosts:
    web1:
      ansible_host: 10.0.1.10
    web2:
      ansible_host: 10.0.1.11
  vars:
    ansible_user: ubuntu
    ansible_ssh_private_key_file: ~/.ssh/id_rsa
```

```yaml
# playbook.yml
- name: Set up web server
  hosts: all
  become: yes

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes

    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Start nginx
      systemd:
        name: nginx
        state: started
        enabled: yes

    - name: Copy config
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/sites-available/default
      notify: Restart nginx

  handlers:
    - name: Restart nginx
      systemd:
        name: nginx
        state: restarted
```

```bash
ansible-playbook -i inventory.yml playbook.yml
ansible-playbook -i inventory.yml playbook.yml --check  # dry run
ansible all -i inventory.yml -m ping                    # test connectivity
ansible all -i inventory.yml -a "df -h"                 # run command
```

---

## Resources

| Resource | Type | Level |
|---|---|---|
| [Terraform docs](https://developer.hashicorp.com/terraform/docs) | Official | All |
| [Terraform: Up & Running](https://www.terraformupandrunning.com) | Book | Intermediate |
| [Terragrunt](https://terragrunt.gruntwork.io) | Tool | Advanced |
| [Ansible docs](https://docs.ansible.com) | Official | All |
| [Checkov](https://www.checkov.io) — IaC security scanner | Tool | Advanced |
| Terraform Associate certification | Exam | Intermediate |
