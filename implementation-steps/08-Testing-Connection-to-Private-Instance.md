## Objective
Verify successful SSH access and internet connectivity.

## Steps
1. SSH into Bastion Host.
2. SSH into Private Instance.
3. Test internet:
   ```bash
   ping 8.8.8.8
   ```
   
## Result
Private instance can reach internet via NAT Gateway.

![Architecture Diagram](screenshots/8a-test-internet-connectivity-through-nat-gateway.png)

![Architecture Diagram](screenshots/8b-diagram.png)


