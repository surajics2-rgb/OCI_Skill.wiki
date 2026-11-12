##  Allow ICMP in Security List for Instances within Same Subnet,

ICMP (ping) traffic for instances within the same subnet in Oracle Cloud Infrastructure you need to add both Ingress (inbound) and Egress (outbound) security list or security group rules that permit ICMP traffic from your subnet's CIDR block.

1 Locate your Security List or Security Group associated with the subnet or instances.
2 Add an Ingress Rule (Inbound)
• Protocol: ICMP
• Source Type: CIDR (or Subnet CIDR)
• Source CIDR: Enter your subnet's CIDR block (e.g., 10.0.0.0/24) or 0.0.0.0/0 if unrestricted testing is needed.

### To create a new Security List, navigate to the following location:

Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub_vcn) > Security.
<img width="1287" height="557" alt="image" src="https://github.com/user-attachments/assets/608a7d2f-a676-4b7e-9a0c-f7b23ac0c277" />

open vcn as per created (hub_vcn) i had created.
<img width="1350" height="620" alt="image" src="https://github.com/user-attachments/assets/b29d1659-631c-4f83-a0ae-d24e471349ab" />

### After creating the Security List, we need to associate it with our public subnet.
<img width="1329" height="607" alt="image" src="https://github.com/user-attachments/assets/1b14885a-b1ac-4e34-92b3-d4fcdfa41be7" />

<img width="1365" height="620" alt="image" src="https://github.com/user-attachments/assets/eb6a7768-8849-4c47-b54c-beb214db1dc6" />


### When we create a VCN and subnet in OCI, a default Security List is automatically provided.
<img width="1337" height="598" alt="image" src="https://github.com/user-attachments/assets/712fb5e5-6c3d-468c-9941-e456bd9176e4" />

<img width="1364" height="642" alt="image" src="https://github.com/user-attachments/assets/b4a8f2c8-4cf4-44f8-b090-d20f19dd0c54" />


**Understand the existing security rules**

Ingress rules control traffic arriving at a server or instance. The default list shown in the lab contains:

* TCP, destination port 22, source 0.0.0.0/0: Allows incoming SSH connections from any IPv4 address.
* ICMP Type 3, Code 4, source 0.0.0.0/0: Allows Destination Unreachable – Fragmentation Needed messages, which are used for Path MTU Discovery.
* ICMP Type 3, source 10.0.0.0/16: Allows Destination Unreachable error messages originating within the VCN.
* 0.0.0.0/0 means all IPv4 addresses. It does not mean that every protocol is automatically allowed; the protocol and any additional rule conditions still apply. The existing ICMP Type 3 rules do not permit ICMP Echo Requests (ping).


<img width="1353" height="582" alt="image" src="https://github.com/user-attachments/assets/f48fa9ef-108c-450e-95c0-d231da8be34e" />


**Egress rules control traffic leaving an instance. The default egress rule shown here has destination 0.0.0.0/0 with All Protocols, allowing outbound traffic to any IPv4 destination. By default, this rule is stateful, meaning reply traffic for an allowed outgoing connection is automatically permitted.**

<img width="1350" height="388" alt="image" src="https://github.com/user-attachments/assets/1f8371ac-c388-4fc7-b86e-b76c6ba855a7" />


Stateful and stateless rules: A stateful rule tracks permitted traffic and automatically allows its responses. A stateless rule does not automatically permit response traffic; a matching rule is needed in the opposite direction.

**Connect to both servers using PuTTY**

Step 1. Open Compute → Instances and select the Comput_Storage compartment. Identify the public IP addresses of bastion1 and server.


























