## Objective
Enable internet access **from private subnets** without exposing them.

## Steps
1. Create NAT Gateway:
   - Subnet: Public Subnet
   - Elastic IP: Allocate
   - Name: `Lab NAT Gateway`
2. Create new route table:
   - Name: `Private Route Table`
   - Add route: `0.0.0.0/0 → NAT Gateway`
3. Associate route table with the Private Subnet.

## Result
Private EC2 instances can reach the internet securely.

![Architecture Diagram](screenshots/5a-nat-gateway.png)

![Architecture Diagram](screenshots/5b-route-table-created.png)

![Architecture Diagram](screenshots/5c-add-nat-to-route-table.png)
