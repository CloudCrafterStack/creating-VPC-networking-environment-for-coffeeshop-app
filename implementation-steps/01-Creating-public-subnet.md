## Objective
Create a public subnet inside the Lab VPC and configure it with an Internet Gateway (IGW) for outbound and inbound internet access.

## Steps
1. VPC console.
2. **Create Subnet**.
3. Configure:
   - VPC: **Lab VPC**
   - Name: `Public Subnet`
   - Availability Zone: `<Region>a`
   - CIDR: `10.0.0.0/24`
4. Create an **Internet Gateway** and attach it to the VPC.
5. Edit the main route table:
   - Add route: `0.0.0.0/0 → Internet Gateway`
6. Save.

![Architecture Diagram](screenshots/1a-public-subnet-created.png)

![Architecture Diagram](screenshots/1b-internet-gateway-created.png)

![Architecture Diagram](screenshots/1-task1-diagram.png)

