## Objective
Deploy a private EC2 instance reachable only via the Bastion Host.

## Steps
1. Create a new key pair: `vockey2`.
2. Launch EC2 instance:
   - Name: `Private Instance`
   - AMI: Amazon Linux 2023
   - Subnet: Private Subnet
   - SG: `Private Instance SG`
     - Allow SSH only from Bastion Host SG
3. Launch instance.

![Architecture Diagram](screenshots/6a-create-private-instance.png)
