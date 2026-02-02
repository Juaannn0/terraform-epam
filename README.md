# EPAM – Terraform AWS Tasks

This repository contains the Terraform code used to complete the EPAM Cloud & DevOps final tasks.

The goal of this project is to demonstrate basic Infrastructure as Code (IaC) skills using **Terraform** and **AWS**, following best practices and Free Tier–friendly resources.

---

## 🛠 Technologies Used

- Terraform
- AWS (EC2, VPC, Security Groups, Classic Load Balancer)
- Amazon Linux 2
- Git & GitHub

---

## 📌 Tasks Overview

### Task 1 – Terraform Initialization
- Installed and configured Terraform
- Initialized AWS provider
- Verified configuration using `terraform plan`

### Task 2 – VPC Creation
- Created a VPC using an official Terraform module
- Configured public subnets in two availability zones
- Enabled internet access for resources

### Task 3 – EC2 Instances
- Launched two EC2 instances
- Attached security groups allowing SSH and HTTP traffic
- Deployed instances inside the VPC public subnet

### Task 4 – Load Balancer
- Created an AWS Classic Load Balancer (ELB)
- Distributed traffic across the two EC2 instances
- Verified configuration through execution plan and AWS Console

---

## 📂 Repository Structure

```

.
├── main.tf
├── .gitignore
├── README.md
└── screenshots/
├── task1/
├── task2/
├── task3/
└── task4/

```

---

## 📸 Evidence

Screenshots showing Terraform execution and AWS Console verification are included in the `screenshots/` folder and in the final PDF submission.

---

## ⚠️ Notes

- Terraform state files and sensitive data are excluded using `.gitignore`
- This project is intended for educational purposes only
- Resources were created following AWS Free Tier limitations
