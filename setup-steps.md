# Step-by-Step Implementation Guide

## Step 1: Create Instance Template

- Selected machine type
- Configured boot disk
- Enabled HTTP/HTTPS traffic

## Step 2: Create Managed Instance Group

- Named: vikas-auto-scale
- Zone: us-central1-c
- Attached instance template

## Step 3: Configure Autoscaling

- Enabled autoscaling
- Min instances: 1
- Max instances: 2
- Target CPU utilization: 90%

## Step 4: Install Apache Web Server

- SSH into VM
- Install Apache
- Start Apache service

## Step 5: Generate Load

- Installed stress package
- Ran CPU stress test
- Observed scale-out behavior

## Step 6: Configure Security

- Created firewall rule for HTTP (port 80)
- Verified SSH access (port 22)
- Assigned IAM roles for access control
