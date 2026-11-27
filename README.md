# hybrid-infra

Secure, monitored hybrid infrastructure: a Linux server (VirtualBox, on-prem style) connected to AWS, managed with Ansible and Terraform.

## Goal
Show how a small business can run a physical-style server and the cloud together, safely and reliably.

## Architecture (planned)
- On-prem style: Ubuntu Server 26.04 VM (VirtualBox)
- Cloud: AWS (EC2, VPC, IAM, CloudWatch)
- Automation: Ansible, Terraform
- Monitoring: Prometheus, Grafana
- Access: SSH keys only, least privilege

## Status
- [x] Ubuntu Server VM built, SSH access working
- [x] Git repo and workflow
- [ ] Ansible baseline
- [ ] AWS side (Terraform)
- [ ] Monitoring and alerts
- [ ] Failure drills and runbooks
- [ ] Cost and security report
