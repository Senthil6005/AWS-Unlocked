# 01 – Amazon EC2 (Elastic Compute Cloud)

> **AWS Unlocked | Compute Services | Beginner to Intermediate**

Learn Amazon EC2 through structured notes, visual architecture explanations, Linux commands, and guided hands-on labs.

## 🚀 Open the interactive EC2 training guide

### [▶ Launch the interactive EC2 classroom](https://senthil6005.github.io/AWS-Unlocked/01-EC2/aws_ec2.html)

Explore the lesson as a scrollable, animated training website with:
- Scroll-reveal explanations and section-by-section learning.
- AWS architecture diagrams and animated traffic-flow arrows.
- EC2 concepts, instance families, EBS, security groups, IAM roles, and lifecycle.
- Copyable Linux and SSH commands.
- Apache web-server deployment walkthrough.
- Hands-on student lab and knowledge-check questions.

> **If the link does not open:** GitHub Pages may not be enabled yet. Follow the setup instructions below.

---

## 📚 Learning roadmap

| No. | Topic | What you will learn |
|---:|---|---|
| 01 | What is Amazon EC2? | Virtual servers, cloud compute, and real-world use cases |
| 02 | EC2 architecture | VPC, Availability Zones, subnets, ALB, and Auto Scaling |
| 03 | Instance types | General purpose, burstable, compute, memory, storage, and accelerated families |
| 04 | AMIs | Operating-system images and instance launch configuration |
| 05 | EC2 storage | EBS volumes, snapshots, and instance store |
| 06 | Network security | Security groups, inbound/outbound rules, and key pairs |
| 07 | IAM roles | Secure AWS service access from an EC2 instance |
| 08 | Instance lifecycle | Pending, running, stopping, stopped, rebooting, and terminated |
| 09 | Linux connectivity | Connect to Linux EC2 using SSH |
| 10 | Web-server deployment | Install Apache and publish a sample web page |
| 11 | Monitoring and cost | Status checks, CloudWatch basics, and cost awareness |
| 12 | Hands-on lab | Launch, connect, configure, test, and clean up an EC2 instance |

## 🏗️ Example architecture

A typical highly available web application can use an Application Load Balancer to distribute requests to EC2 instances in private subnets across multiple Availability Zones. An Auto Scaling Group maintains the required capacity.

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

**Discuss with your trainer:** Why should application instances normally be placed in private subnets behind the load balancer? Which security-group rules are required between the ALB and EC2 instances?

## 💻 Practical commands

The following examples assume an Amazon Linux 2023 instance unless stated otherwise.

### Connect using SSH

```bash
chmod 400 my-ec2-key.pem
ssh -i my-ec2-key.pem ec2-user@PUBLIC_IP
```

For Ubuntu AMIs, the default login user is commonly `ubuntu`. Confirm the correct username for the selected AMI.

### Install and start Apache

```bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl enable --now httpd

echo '<h1>Hello from Amazon EC2</h1>' | sudo tee /var/www/html/index.html

sudo systemctl status httpd --no-pager
```

To access the page, configure the required network path and an inbound HTTP rule. In production, prefer allowing application traffic from the ALB security group rather than opening the EC2 instance directly to the internet.

## 🧪 Hands-on student lab

- [ ] Launch a Linux EC2 instance in the training VPC.
- [ ] Select an appropriate AMI and instance type.
- [ ] Configure a key pair and a security group.
- [ ] Restrict SSH access to your trusted public IP.
- [ ] Connect to the instance using SSH.
- [ ] Install Apache and create a custom HTML page.
- [ ] Verify the page from a browser.
- [ ] Review instance status checks and basic monitoring.
- [ ] Stop or terminate lab resources as instructed.
- [ ] Check for remaining billable resources.

## 🔐 Security and cost reminders

- Never commit `.pem` private keys, passwords, or AWS access keys to GitHub.
- Prefer IAM roles for applications running on EC2 instead of storing long-lived access keys.
- Avoid exposing SSH (TCP 22) to `0.0.0.0/0`.
- Stopping an instance does not necessarily stop charges for EBS volumes, snapshots, public IPv4 addresses, or other associated resources.
- Check current AWS pricing, Free Tier eligibility, and regional availability before launching resources.

## 📁 Files in this lesson

| File | Purpose |
|---|---|
| `README.md` | Topic roadmap, quick notes, commands, and lab checklist |
| `aws_ec2.html` | Full interactive EC2 training presentation |

## ⚙️ Enable the interactive website with GitHub Pages

The HTML file must be served by GitHub Pages to run its CSS animations and JavaScript. Viewing the HTML file in GitHub's normal code view shows its source instead of running it as a website.

1. Open the **AWS-Unlocked** repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose branch **main** and folder **/(root)**, then save.
5. Wait for GitHub Pages to publish the site.

For this repository structure, the expected lesson URL is:

`https://senthil6005.github.io/AWS-Unlocked/01-EC2/aws_ec2.html`

If Pages is already enabled, open that URL to test it. If your Pages configuration uses a different publishing source, adjust the publishing configuration or URL accordingly.

---

**AWS Unlocked** · Learn the concept · Understand the architecture · Practice the commands · Build it yourself

*Training material is for education. Verify current AWS console labels, service limits, security recommendations, and pricing before conducting a live lab.*
