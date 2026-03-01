# GCP VM Autoscaling and Security Configuration

## Objective

To set up a Virtual Machine environment in Google Cloud Platform (GCP), configure autoscaling based on CPU utilization, and implement security controls using IAM roles and firewall rules.

---

## Architecture Overview

The system consists of:

- Managed Instance Group (MIG)
- Instance Template
- Autoscaler (CPU-based scaling)
- Apache Web Server
- Firewall Rules (HTTP & SSH)
- IAM Role-based access control

The autoscaler dynamically adjusts the number of VM instances based on CPU utilization.

---

## Autoscaling Configuration

- Instance Group Name: vikas-auto-scale
- Machine Type: (mention your machine type)
- Minimum Instances: 1
- Maximum Instances: 2
- Scaling Metric: CPU Utilization
- Target CPU Threshold: 50%

When CPU load increases, the system scales out from 1 -> 2 instances.
When CPU load decreases, the system scales in from 2 -> 1 instance.

---

## Security Configuration

### IAM Roles

- Owner: Full administrative access
- Viewer: Read-only access (restricted modification)

This enforces the principle of least privilege.

### Firewall Rules

- allow-ssh -> Port 22 (Ingress)
- allow-http -> Port 80 (Ingress)

By default, all inbound traffic is denied unless explicitly allowed.

---

## Demonstration Summary

- Installed Apache Web Server.
- Generated CPU load using the stress command.
- Observed automatic scaling behavior.
- Verified restricted access using IAM roles.
- Demonstrated HTTP access via firewall rule.

---

## Conclusion

The system successfully demonstrates cloud elasticity through autoscaling and secure access control using IAM and firewall policies.
