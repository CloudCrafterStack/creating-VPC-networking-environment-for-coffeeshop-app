## Objective
Verify that SSH access to the Bastion Host works.

## Steps
1. Download SSH key.
2. In terminal:
   ```bash
   chmod 400 labuser.pem
   ssh -i labuser.pem ec2-user@<Bastion-Public-IP>
   ```
   
3. Confirm successful login.

![Architecture Diagram](screenshots/3-terminal.png)

