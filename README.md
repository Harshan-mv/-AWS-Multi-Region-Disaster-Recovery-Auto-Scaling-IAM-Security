# -AWS-Multi-Region-Disaster-Recovery-Auto-Scaling-IAM-Security


# 🛡️ AWS Multi-Region DR + Auto Scaling + IAM Security

> Built in response to a real-world scenario — Middle East 
> AWS region disruption during the Iran conflict exposed a 
> single-region e-commerce platform with no DR, no scaling, 
> and no IAM security.

## What this project covers

| Layer         | Technology                          |
|---------------|-------------------------------------|
| Networking    | VPC · Public/Private Subnets · SGs  |
| DNS + Failover| Route 53 · Health Checks · TTL 30s  |
| Load Balancing| ALB · SSL · Path routing            |
| Protection    | AWS WAF · Managed rule sets         |
| Storage       | S3 · Public read policy             |
| Compute       | EC2 · nginx · Launch Templates      |
| Auto Scaling  | ASG · Target tracking · CPU 60%     |
| Security      | IAM Roles · Least privilege · MFA   |
| Monitoring    | CloudWatch · SNS · Alarms           |

## Regions
- **Primary** — ap-south-1 (Mumbai)  
- **Failover** — ap-south-2 (Hyderabad)  
- **RTO** — ~90 seconds (live tested)  
- **RPO** — near zero

🚨 The call came in at 3:00 AM. Again.



This time it wasn’t the AWS Middle East region going dark in the Iran conflict.



This time it was us.



The attack on the Saudi Arabia AWS centre taught us to build multi-region DR.

But we never asked the next question:



“What happens when traffic spikes INSIDE the surviving region?”



Answer: The 2 EC2 instances we manually launched couldn’t handle it.

The site went down — even though the region was perfectly healthy.



And when our security team audited the setup, they found something worse:

🔴 Root account used for deployments

🔴 Access keys hardcoded on EC2 instances

🔴 No MFA. No role boundaries. No least privilege.



We had built a fortress with a glass door.



So we upgraded aws.farmfresh.click — properly this time.



─────────────────────────

🔧 What we added to the architecture:

─────────────────────────



⚖️ IAM Role-Based Access (Security upgrade)

→ Created EC2AppRole — S3 read-only + CloudWatch logs. Nothing else.

→ No access keys on any server. Ever. Role provides temp credentials automatically.

→ Separate ASGRole with only launch + terminate permissions

→ MFA enforced on IAM admin user

→ Root account locked. Not used. Not accessible.

→ Secrets Manager for all credentials — no hardcoding anywhere



⚖️ Auto Scaling Groups (Scaling upgrade)

→ Launch Template with EC2AppRole, nginx user-data, SG pre-configured

→ Mumbai ASG: min 2 · desired 2 · max 6 across 2 AZs

→ Hyderabad ASG: min 1 · desired 1 · max 6 (warm standby, scales on failover)

→ Target tracking policy: CPU > 60% → scale out automatically

→ ELB health checks on ASG — replaces instances the ALB marks unhealthy

→ CloudWatch alarm + SNS email when scaling triggers



─────────────────────────

🧪 Live tests we ran:

─────────────────────────



✓ Stress tested CPU to 100% — ASG launched new instance in under 4 minutes

✓ Stopped all Mumbai instances — Route 53 failed over to Hyderabad in 90 seconds

✓ Hyderabad ASG auto-scaled to handle full traffic load

✓ Ran 100 requests / 30 seconds for 5 minutes — zero errors during normal operation

✓ Confirmed IAM role works: aws s3 ls without a single access key on the server



─────────────────────────

💡 3 things this upgrade taught me:

─────────────────────────



1️⃣ DR without auto-scaling is half a solution. Surviving a region failure means nothing if the surviving region can’t handle the traffic. Both problems must be solved together.



2️⃣ IAM roles are not optional. An access key on an EC2 instance is a ticking bomb. One breach = full AWS account exposure. Roles give zero-standing-access — temp credentials that expire automatically.



3️⃣ ELB health checks on ASG — not EC2 health checks. EC2 health check only replaces a terminated instance. ELB health check replaces one where nginx crashed but the server is still running. That’s the real failure mode.



─────────────────────────



Live at 👉 aws.farmfresh.click

Full architecture diagram + IAM policies + ASG config on GitHub

[link in comments]



V1 gave us multi-region DR.

V2 gave us security + scale.

V3 is coming — HTTPS, custom error pages, and CloudFront.



#AWS #IAM #AutoScaling #CloudSecurity #DevOps #SRE #CloudEngineering #Route53 #EC2 #HighAvailability #DisasterRecovery #LeastPrivilege #AWSCommunity #Ecommerce #CloudArchitecture
