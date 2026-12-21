<h1 align="center">Amazon EC2 – Elastic Compute Cloud</h1>
<p align="center"><b>AWS Unlocked · 01 · Compute · Beginner to Intermediate</b><br>
Last updated: 21 Dec 2026</p>

<table>
<tr>
<td valign="top" width="230">

**EC2 Basics**

- [Introduction](#introduction)
- [Architecture](#architecture)
- [Core concepts](#core-concepts)

**Compute**

- [Instance types](#instance-types)
- [Instance lifecycle](#instance-lifecycle)
- [Pricing models](#pricing-models)

**Hands-on**

- [Connect using SSH](#connect-using-ssh)
- [AWS CLI commands](#aws-cli-commands)
- [Install Apache](#install-apache)
- [User Data](#user-data)
- [Student lab](#student-lab)

**Reference**

- [Learning roadmap](#learning-roadmap)
- [Security and cost](#security-and-cost)
- [Interview questions](#interview-questions)

---

**Interactive version**

[▶ Open the EC2 classroom](https://senthil6005.github.io/AWS-Unlocked/01-EC2/aws_ec2.html)

</td>
<td valign="top">

## Introduction

Amazon EC2 gives you virtual servers (instances) in the cloud that you can launch, resize and terminate at any time.

EC2 is the foundation of AWS. Web servers, Jenkins, databases and most labs run on it.

## Architecture

A typical highly available web app puts an Application Load Balancer in front of EC2 instances in private subnets across multiple Availability Zones. An Auto Scaling Group keeps the required number of instances running.

```mermaid
flowchart TD
    U[Users] --> R53[Amazon Route 53]
    R53 --> ALB[Application Load Balancer]
    ALB --> ASG[Auto Scaling Group]
    ASG --> A[EC2 - Availability Zone A]
    ASG --> B[EC2 - Availability Zone B]
    A --> CW[Amazon CloudWatch]
    B --> CW
```

> **Discuss with your trainer:** Why should application instances normally sit in private subnets behind the load balancer? Which security-group rules are needed between the ALB and the EC2 instances?

## Core concepts

| Concept | What it means |
|---|---|
| **AMI** | Amazon Machine Image – the OS template an instance boots from |
| **Instance type** | CPU, memory and network size, e.g. `t2.micro` |
| **Key pair** | SSH login – the private key (`.pem`) stays with you |
| **Security group** | Stateful virtual firewall at the instance level |
| **User Data** | Script that runs at first boot |
| **Elastic IP** | Static public IPv4 address |
| **EBS / instance store** | EBS persists and supports snapshots; instance store is lost on stop |
| **IAM role** | Gives the instance AWS permissions without access keys |
| **Instance metadata** | `http://169.254.169.254` – use IMDSv2 |

## Instance types

| Letter | Family | Use it for |
|:---:|---|---|
| `t` | Burstable | Dev boxes, small sites |
| `m` | General purpose | Balanced app servers |
| `c` | Compute optimised | CPU-heavy work |
| `r` | Memory optimised | Databases, caches |
| `i` / `d` | Storage optimised | High local disk I/O |
| `g` / `p` | Accelerated (GPU) | ML, graphics |

`t2.micro` = family **t**, generation **2**, size **micro**.

## Instance lifecycle

```
pending → running → stopping → stopped → terminated
```

- **Stop** – instance shuts down, EBS root volume is kept, you can start it again.
- **Terminate** – instance is deleted, root volume is deleted by default. Cannot be undone.
- **Reboot** – stays on the same host and keeps its public IP.

## Pricing models

| Model | How it works | Discount |
|---|---|---|
| **On-Demand** | Pay per second, no commitment | Baseline |
| **Reserved / Savings Plans** | 1 or 3 year commitment | Large |
| **Spot** | Unused capacity, can be interrupted | Up to ~90% |
| **Dedicated Hosts** | Physical server for licensing / compliance | – |

## Connect using SSH

Examples assume Amazon Linux 2023. On Ubuntu AMIs the user is usually `ubuntu`.

```bash
chmod 400 my-ec2-key.pem
ssh -i my-ec2-key.pem ec2-user@PUBLIC_IP
```

## AWS CLI commands

```bash
aws ec2 describe-instances --output table
aws ec2 run-instances --image-id <ami-id> --instance-type t2.micro --key-name mykey --security-group-ids <sg-id>
aws ec2 stop-instances --instance-ids <id>
aws ec2 terminate-instances --instance-ids <id>
```

## Install Apache

```bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl enable --now httpd

echo '<h1>Hello from Amazon EC2</h1>' | sudo tee /var/www/html/index.html

sudo systemctl status httpd --no-pager
```

To open the page you need an inbound HTTP rule. In production, allow traffic from the ALB security group instead of opening the instance to the internet.

## User Data

Quick practice: launch a Linux EC2, install nginx with User Data, open port 80 in the security group and load it in a browser.

```bash
#!/bin/bash
dnf install -y nginx
systemctl enable --now nginx
```

## Student lab

- [ ] Launch a Linux EC2 instance in the training VPC
- [ ] Select an appropriate AMI and instance type
- [ ] Configure a key pair and a security group
- [ ] Restrict SSH access to your trusted public IP
- [ ] Connect to the instance using SSH
- [ ] Install Apache and create a custom HTML page
- [ ] Verify the page from a browser
- [ ] Review instance status checks and basic monitoring
- [ ] Stop or terminate lab resources as instructed
- [ ] Check for remaining billable resources

## Learning roadmap

| No. | Topic | What you will learn |
|---:|---|---|
| 01 | What is Amazon EC2? | Virtual servers, cloud compute, use cases |
| 02 | EC2 architecture | VPC, AZs, subnets, ALB, Auto Scaling |
| 03 | Instance types | Instance families |
| 04 | AMIs | OS images and launch configuration |
| 05 | EC2 storage | EBS volumes, snapshots, instance store |
| 06 | Network security | Security groups, rules, key pairs |
| 07 | IAM roles | Secure AWS access from an instance |
| 08 | Instance lifecycle | All instance states |
| 09 | Linux connectivity | SSH to Linux EC2 |
| 10 | Web-server deployment | Apache and a sample page |
| 11 | Monitoring and cost | Status checks, CloudWatch, cost awareness |
| 12 | Hands-on lab | Launch, connect, configure, test, clean up |

## Security and cost

- Never commit `.pem` private keys, passwords or AWS access keys to GitHub.
- Use IAM roles for apps on EC2 instead of long-lived access keys.
- Don't open SSH (TCP 22) to `0.0.0.0/0`.
- A stopped instance can still cost money: EBS volumes, snapshots, public IPv4 addresses and other attached resources keep billing.
- Check current pricing, Free Tier eligibility and region availability before launching.

## Interview questions

<details><summary><b>1. Stop vs terminate?</b></summary>

Stop shuts the instance down but keeps it and its EBS volumes, so you can start it again. Terminate deletes it permanently, along with the root volume by default.
</details>

<details><summary><b>2. Security Group vs NACL?</b></summary>

Security groups work at the instance level, are stateful and only have allow rules. NACLs work at the subnet level, are stateless, support allow and deny, and are checked in rule-number order.
</details>

<details><summary><b>3. What is User Data?</b></summary>

A script passed at launch that runs once at first boot, usually to install and configure software.
</details>

<details><summary><b>4. On-Demand vs Reserved vs Spot?</b></summary>

On-Demand: pay per second, no commitment. Reserved / Savings Plans: 1 or 3 year commitment for a big discount. Spot: spare capacity at up to ~90% off, but AWS can reclaim it with a 2-minute warning.
</details>

<details><summary><b>5. How do you recover access if the key pair is lost?</b></summary>

Use EC2 Instance Connect or Session Manager if available. Otherwise stop the instance, detach the root volume, attach it to a helper instance, add a new public key to `~/.ssh/authorized_keys`, reattach it and start the instance.
</details>

</td>
</tr>
</table>

<p align="center"><sub><b>AWS Unlocked</b> · Learn the concept · Understand the architecture · Practise the commands · Build it yourself<br>
Verify current AWS console labels, limits and pricing before a live lab.</sub></p>
