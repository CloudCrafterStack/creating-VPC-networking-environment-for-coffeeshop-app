# Creating a VPC Networking Environment for the Café

This project builts a secure, production-ready VPC architecture including public/private subnets, a bastion host, a NAT gateway, and custom network ACLs.

## What the project covers

![Architecture](architecture-diagram.png)

### VPC Architecture  
- Custom VPC  
- Public + Private Subnets  
- Internet Gateway  
- NAT Gateway  
- Route Tables

### EC2 Infrastructure  
- Bastion Host (SSH jump box)  
- Private Application Server  
- Test Instance for NACL validation  
- SSH Agent Forwarding for secure access

### Security Layers  
- Security Groups  
- Custom Network ACL (NACL)  
- Blocking ICMP traffic at subnet level  
- Principle of "Defense in Depth"

