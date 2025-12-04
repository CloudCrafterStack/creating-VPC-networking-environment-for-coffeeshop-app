## Objective
Access the Private Instance through the Bastion Host using key forwarding without copying private keys.

## Steps (Linux/macOS)
1. Add keys to agent:
   ```bash
   ssh-add -K vockey.pem
   ssh-add -K vockey2.pem
   ssh-add -L
   ```
  
2. Connect to Bastion:
   ```bash
   ssh -A ec2-user@<Bastion-IP>
   ```
   
3. Connect to Private Instance:
   ```bash
   ssh ec2-user@<Private-IP>
   ```
   
## Result
Secure multi-hop SSH access enabled.

![Architecture Diagram](screenshots/7-configuring-your-ssh-client-for-ssh-passthrough.png)
