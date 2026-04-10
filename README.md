# Multi-AZ Web App — ALB + Auto Scaling Group
This project is a fully working **Multi-AZ web application** running across **2 Availability Zones** behind an **Application Load Balancer (ALB)** and **Auto Scaling Group (ASG)** — built to demonstrate high availability and self-healing infrastructure on AWS.

---

## Architecture
![Architecture](https://raw.githubusercontent.com/syedshaaharham/AutoScalingGroup/main/ASG_Architecture.png)

---

## What I Built
A web app deployed across 2 AZs with an ALB distributing traffic and an ASG managing EC2 instances. Then I terminated an instance mid-traffic to see what would actually happen.

**The app never went down.**

- ALB detected the unhealthy instance and immediately stopped routing traffic to it
- ASG automatically launched a fresh replacement
- The whole recovery happened within seconds — without me touching anything

---

## Architecture
```
          Internet
             ↓
Application Load Balancer (ALB)
    ↓                 ↓
  AZ-1               AZ-2
  EC2                EC2
```

---

## AWS Services Used
| Service | Purpose |
|---|---|
| EC2 | Web server instances |
| Application Load Balancer | Distributes traffic across AZs |
| Auto Scaling Group | Automatically replaces unhealthy instances |
| Launch Template | Defines instance configuration |
| Target Group | Health checks and traffic routing |
| VPC + Subnets | Network isolation across 2 AZs |

---

## Setup Guide

### Prerequisites
- An AWS account with appropriate IAM permissions (EC2, ALB, ASG, VPC)
- AWS CLI installed and configured (`aws configure`)
- A key pair created in your target region

---

### Step 1 — Create a VPC and Subnets
1. Go to **VPC Console → Create VPC**
2. Create a VPC with CIDR block `10.0.0.0/16`
3. Create **2 public subnets** in different AZs (e.g. `us-east-1a` and `us-east-1b`)
   - Subnet 1: `10.0.1.0/24` → AZ-1
   - Subnet 2: `10.0.2.0/24` → AZ-2
4. Attach an **Internet Gateway** to the VPC
5. Update the route table to route `0.0.0.0/0` → Internet Gateway for both subnets
6. Enable **Auto-assign public IP** on both subnets

---

### Step 2 — Create a Security Group
1. Go to **EC2 → Security Groups → Create**
2. Allow inbound:
   - **HTTP (port 80)** from `0.0.0.0/0`
   - **SSH (port 22)** from your IP (for debugging only)
3. Allow all outbound traffic

---

### Step 3 — Create a Launch Template
1. Go to **EC2 → Launch Templates → Create**
2. Set:
   - AMI: Amazon Linux 2
   - Instance type: `t2.micro` (free tier)
   - Key pair: your existing key pair
   - Security group: the one created above
3. Under **Advanced Details → User Data**, paste this script:

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd

TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

EC2_AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/placement/availability-zone)

EC2_ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)

cat > /var/www/html/index.html <<EOF
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Multi-AZ Failover Demo</title>
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;600;700&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            min-height: 100vh;
            background: #0a0a0a;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Space Grotesk', sans-serif;
            overflow: hidden;
        }
        .grid-bg {
            position: fixed;
            inset: 0;
            background-image:
                linear-gradient(rgba(255,153,0,0.03) 1px, transparent 1px),
                linear-gradient(90deg, rgba(255,153,0,0.03) 1px, transparent 1px);
            background-size: 40px 40px;
        }
        .glow {
            position: fixed;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(255,153,0,0.08) 0%, transparent 70%);
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            pointer-events: none;
        }
        .card {
            position: relative;
            background: rgba(255,255,255,0.03);
            border: 1px solid rgba(255,153,0,0.2);
            border-radius: 16px;
            padding: 50px 60px;
            text-align: center;
            backdrop-filter: blur(10px);
            box-shadow: 0 0 60px rgba(255,153,0,0.05);
            max-width: 600px;
            width: 90%;
            animation: fadeIn 0.8s ease;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .aws-badge {
            display: inline-block;
            background: rgba(255,153,0,0.1);
            border: 1px solid rgba(255,153,0,0.3);
            color: #FF9900;
            font-size: 11px;
            font-family: 'JetBrains Mono', monospace;
            letter-spacing: 3px;
            text-transform: uppercase;
            padding: 6px 16px;
            border-radius: 20px;
            margin-bottom: 30px;
        }
        h1 { color: #ffffff; font-size: 28px; font-weight: 700; margin-bottom: 8px; }
        .subtitle { color: rgba(255,255,255,0.3); font-size: 13px; margin-bottom: 40px; }
        .divider { border: none; border-top: 1px solid rgba(255,153,0,0.15); margin: 30px 0; }
        .info-block { margin: 20px 0; text-align: left; }
        .label { color: rgba(255,255,255,0.3); font-size: 10px; font-family: 'JetBrains Mono', monospace; letter-spacing: 3px; text-transform: uppercase; margin-bottom: 6px; }
        .value { color: #FF9900; font-size: 18px; font-weight: 600; font-family: 'JetBrains Mono', monospace; word-break: break-all; }
        .status { display: inline-flex; align-items: center; gap: 8px; background: rgba(0,255,100,0.05); border: 1px solid rgba(0,255,100,0.2); border-radius: 20px; padding: 8px 20px; margin-top: 30px; }
        .dot { width: 8px; height: 8px; background: #00ff64; border-radius: 50%; animation: pulse 1.5s infinite; }
        @keyframes pulse { 0%, 100% { opacity: 1; transform: scale(1); } 50% { opacity: 0.4; transform: scale(0.8); } }
        .status-text { color: #00ff64; font-size: 12px; font-family: 'JetBrains Mono', monospace; letter-spacing: 2px; text-transform: uppercase; }
    </style>
</head>
<body>
    <div class="grid-bg"></div>
    <div class="glow"></div>
    <div class="card">
        <div class="aws-badge">AWS Multi-AZ Demo</div>
        <h1>Failover Active</h1>
        <p class="subtitle">Auto Scaling Group · Application Load Balancer</p>
        <hr class="divider">
        <div class="info-block">
            <div class="label">Instance ID</div>
            <div class="value">\$EC2_ID</div>
        </div>
        <div class="info-block">
            <div class="label">Availability Zone</div>
            <div class="value">\$EC2_AZ</div>
        </div>
        <hr class="divider">
        <div class="status">
            <div class="dot"></div>
            <span class="status-text">Instance Healthy</span>
        </div>
    </div>
</body>
</html>
EOF
```

Each instance serves a dark-themed page showing its **Instance ID** and **Availability Zone**. Refresh the ALB DNS URL a few times — you'll see it switch between AZs, confirming load balancing is working. Uses **IMDSv2** (token-based metadata) which is the secure, modern standard for fetching EC2 instance metadata.

---

### Step 4 — Create a Target Group
1. Go to **EC2 → Target Groups → Create**
2. Target type: **Instances**
3. Protocol: HTTP, Port: 80
4. Health check path: `/`
5. Leave instances empty for now — ASG will register them automatically

---

### Step 5 — Create the Application Load Balancer
1. Go to **EC2 → Load Balancers → Create → Application Load Balancer**
2. Scheme: **Internet-facing**
3. Select both public subnets (AZ-1 and AZ-2)
4. Attach the security group from Step 2
5. Listener: HTTP on port 80 → forward to the Target Group from Step 4
6. Create the ALB and copy the **DNS name** — this is your app's public URL

---

### Step 6 — Create the Auto Scaling Group
1. Go to **EC2 → Auto Scaling Groups → Create**
2. Select the Launch Template from Step 3
3. Select both public subnets
4. Attach to the **existing load balancer** → select your Target Group
5. Enable **ELB health checks**
6. Set capacity:
   - Minimum: `2`
   - Desired: `2`
   - Maximum: `4`
7. Create the ASG — instances will launch automatically

---

### Step 7 — Verify It's Working
1. Open the ALB DNS name in your browser
2. Refresh a few times — you should see responses from both AZs
3. Go to **EC2 → Instances**, terminate one instance manually
4. Watch the Target Group health checks mark it unhealthy
5. Watch ASG activity logs show a replacement launching automatically
6. Refresh the browser — the app keeps running

---

## Key Concepts Demonstrated

**High Availability** — Running across 2 AZs means no single point of failure. If one AZ goes down, traffic automatically shifts to the other.

**Self-Healing Infrastructure** — ASG continuously monitors instance health. The moment an instance becomes unhealthy, ASG terminates it and launches a replacement automatically.

**Elastic Scaling** — ASG scales out when demand increases and scales in when it drops — no manual intervention needed.

---

## Why This Matters at Scale
This exact same mechanism is what keeps the world running:
- When **Uber** surges on New Year's Eve and millions request rides simultaneously, ASG scales out instantly
- When **Instagram** goes viral after a major event and traffic spikes within minutes, ALB distributes every request across healthy instances without a single user seeing an error
- When **Amazon** gets hit with millions of orders on Prime Day, no engineer is manually provisioning servers — the infrastructure responds on its own

---

## What I Learned
- How ALB health checks detect and respond to unhealthy instances in real time
- How ASG activity logs show exactly what happened and when
- The difference between *using* AWS and *understanding* how it behaves under failure
- Why Multi-AZ is the baseline for any production-grade architecture

---

## Live Demo
A full video walkthrough showing the instance termination and automatic recovery in real time is included in this repo.

---

*The foundation is being built. One project at a time. 🚀*
