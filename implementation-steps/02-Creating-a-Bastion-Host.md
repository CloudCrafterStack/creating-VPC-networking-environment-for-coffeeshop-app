## Objective
Deploy a Bastion Host in the Public Subnet for secure access to private EC2 instances.

## Steps
1. EC2 → Launch Instance.
2. Configure:
   - Name: `Bastion Host`
   - AMI: Amazon Linux 2023
   - Instance type: t2.micro
   - Key Pair: `vockey`
3. For the network settings:
   - VPC: Lab VPC
   - Subnet: Public Subnet
   - Auto-assign Public IP: Enabled
   - SG: Create `Bastion Host SG`
     - Allow SSH (port 22) from **My IP**
4. Launch instance.

![Architecture Diagram](screenshots/2a-bastion-host-created.png)

![Architecture Diagram](screenshots/2-task2-diagram.png)
