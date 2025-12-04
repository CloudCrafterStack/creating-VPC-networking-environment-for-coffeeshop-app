## Objective
Validate NACL deny rules using ICMP (ping).

## Steps
1. Launch `Test Instance` in Public Subnet with ICMP allowed.
2. From Private Instance:
   ```bash
   ping <Test-Instance-Private-IP>
   ```
   
![Architecture Diagram](screenshots/10b-test-ping-from-private-instance.png)

3. Add NACL deny rule:
    - DENY ICMP from <Test-IP>/32

![Architecture Diagram](screenshots/10c-block-icmp.png)

4. Ping stop responding.

## Result
NACL successfully blocks ICMP traffic.
