
# Terraform Interview Questions & Answers Part 1

This repository contains common Terraform interview questions with detailed explanations and practical examples.
Use this as a study guide to prepare for DevOps interviews focused on Terraform.

---

## Table of Contents

* [Basic Questions](#basic-questions)
* [Intermediate Questions](#intermediate-questions)
* [Advanced Questions](#advanced-questions)

---

## Basic Questions

### 1. Q1: What is Terraform, and why is it used in DevOps projects?

Terraform is an Infrastructure as Code tool that lets you define and provision infrastructure using declarative configuration files.
It helps automate infrastructure management, making deployments consistent, repeatable, and version-controlled.

---

### 2 What is Infrastructure as Code, and how does Terraform implement it?

Infrastructure as Code (IaC) is managing infrastructure through code rather than manual processes.
Terraform implements IaC by using configuration files written in HCL to define cloud resources, which can then be deployed automatically.

---

### 3. What are Terraform commands, resources and providers?

Terraform commands are CLI instructions used to manage infrastructure lifecycle.
The most common commands include:

* `terraform init` — Initialize a working directory containing Terraform configuration files. It downloads the required providers.
* `terraform plan` — Shows the changes Terraform will make before applying them.
* `terraform apply` — Applies the changes to create or update infrastructure.
* `terraform destroy` — Destroys all resources managed by the current configuration.

**Example:**

```bash
terraform init
terraform plan
terraform apply
```

* **Resources:** These are the components of your infrastructure, like servers, databases, or load balancers, defined in Terraform configuration files.
* **Providers:** These are plugins that allow Terraform to interact with cloud platforms or services, such as AWS, Azure, or Google Cloud. Providers translate your configuration into API calls.

**Example resource block:**

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```

---

### 4. What is the Terraform workflow—init, plan, and apply?

terraform init initializes the working directory and downloads providers.
terraform plan shows what changes Terraform will make.
terraform apply executes those changes to create or update infrastructure.

---

## Intermediate Questions

### 1. What is Terraform state, and why is it important?

Terraform state is a file that tracks the current state of your infrastructure.
It maps resources in your configuration to real-world objects, enabling Terraform to know what to create, update, or delete.
Terraform state is a file that keeps track of the infrastructure resources Terraform manages. It maps your code to the real-world resources so Terraform knows what to create, update, or delete.
How to use it:
By default, state is stored locally (terraform.tfstate), but for teams and production, use a remote backend like AWS S3 with locking to safely share state.
Use commands like terraform state list and terraform state show to inspect the state.
Avoid manual edits; instead, use Terraform commands to manage state safely.
Using state properly ensures consistent, safe, and efficient infrastructure management.

---

### 2. What is a remote backend, and why is it preferred over local state?

A remote backend stores the Terraform state file on a shared service like S3 instead of locally.
This enables collaboration, state locking, and better security.
A remote backend stores Terraform’s state file on a shared service like AWS S3, instead of your local machine.
Why prefer remote backend?
Enables team collaboration by sharing state safely.
Provides state locking to prevent conflicting changes.
Offers better security and backup options than local files.
Using a remote backend makes Terraform state management reliable and scalable for teams and production.

---

### 3. What are Terraform modules, and how do we use them?

Modules are reusable, self-contained packages of Terraform configuration. They help organize and standardize code for reuse across projects or environments.

Usage:

Create a module with its own .tf files in a directory.

Call the module from your root configuration using the module block.

Example:
Module directory modules/network/main.tf:

resource "aws_vpc" "main" {
  cidr_block = var.cidr_block
}


Calling the module:

module "network" {
  source     = "./modules/network"
  cidr_block = "10.0.0.0/16"
}

---

### 4. How do you manage Terraform state in a team environment?

In team environments, storing state locally can cause conflicts. Instead, use a **remote backend** like AWS S3 with DynamoDB for state locking.

**Example backend configuration:**

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-lock"
    encrypt        = true
  }
}
```

This setup ensures only one user can modify state at a time, preventing corruption.

---


### 5. What is the difference between `count` and `for_each`?

* `count` lets you create multiple instances of a resource using an integer count. Resources are indexed by number.
* `for_each` lets you create resources for each item in a map or set, allowing unique keys and easier referencing.

**Example with `count`:**

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```

**Example with `for_each`:**

```hcl
resource "aws_instance" "web" {
  for_each      = { "one" = "ami-1", "two" = "ami-2" }
  ami           = each.value
  instance_type = "t2.micro"
}
```
---
## Advanced Questions

### 1. What is Terraform drift, and how do you handle it?

Terraform drift happens when infrastructure changes outside Terraform (e.g., manual console edits). This causes the state to differ from reality.

**How to handle:**

* Run `terraform plan` to detect drift.
* Update Terraform code to match changes or let Terraform revert them.
* Use policies and restricted access to minimize drift.

---

### 2. How do you import existing resources into Terraform?

Use the `terraform import` command to bring existing infrastructure under Terraform management.

**Example:**

```bash
terraform import aws_instance.web i-1234567890abcdef0
```

After import, update your `.tf` files to reflect the resource.

---

### 3. How do you manage secrets securely in Terraform?

Never hardcode secrets in configuration files. Use external secret management tools like AWS Secrets Manager or SSM Parameter Store and reference them in Terraform.

**Example:**

```hcl
data "aws_ssm_parameter" "db_password" {
  name = "/prod/db_password"
  with_decryption = true
}
```

---

### 4. What happens if `terraform apply` fails midway?

Terraform will stop and save the state for successfully applied resources. Fix the error and rerun `terraform apply` to complete remaining changes.

---

### 5. How do you structure Terraform code for multiple environments?

To manage multiple environments (like dev, staging, prod), you:
Use separate state files or workspaces for each environment to keep resources isolated.
Create reusable modules for common infrastructure components.
Use input variables to customize settings per environment (e.g., instance sizes, regions).
Organize your code with folders or workspaces named after each environment for clarity.
This approach keeps your infrastructure consistent and manageable across environments.

---

