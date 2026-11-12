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



**number 3**
<img width="1317" height="280" alt="image" src="https://github.com/user-attachments/assets/d32c653c-b4d4-4cf8-b0d5-ea0badfad294" />

step 4
<img width="558" height="78" alt="image" src="https://github.com/user-attachments/assets/30a9f4b7-aed4-4efa-a2d6-6e4f290b449f" />

5

<img width="651" height="177" alt="image" src="https://github.com/user-attachments/assets/fc09ad28-fdb8-4251-ae0c-6b1227a896fd" />

6
<img width="676" height="450" alt="image" src="https://github.com/user-attachments/assets/8ad475b3-442a-4477-8628-01814f78b713" />
7
<img width="791" height="225" alt="image" src="https://github.com/user-attachments/assets/4ec1cd03-dc3f-4805-aa96-4ce123f6c357" />
8
<img width="647" height="81" alt="image" src="https://github.com/user-attachments/assets/766b1dc8-eba9-40ca-9908-c949c2f4a6c3" />
9
<img width="722" height="437" alt="image" src="https://github.com/user-attachments/assets/b81c238e-354d-4c87-a96d-3497794238b0" />

10
<img width="657" height="409" alt="image" src="https://github.com/user-attachments/assets/66526324-1d12-4d32-af60-ec4bc3d1798e" />
11
<img width="617" height="395" alt="image" src="https://github.com/user-attachments/assets/5c7ea25b-7c53-4d25-9f66-1860870ba535" />
12
<img width="655" height="306" alt="image" src="https://github.com/user-attachments/assets/01e0b0b2-931f-418f-8fba-75b42648aaaf" />

13
<img width="660" height="408" alt="image" src="https://github.com/user-attachments/assets/d155ae38-141b-4bfe-a0c6-db6b088e1425" />
14
<img width="660" height="453" alt="image" src="https://github.com/user-attachments/assets/aee547fd-f910-42b4-a186-3b967f687dbc" />
15
<img width="642" height="92" alt="image" src="https://github.com/user-attachments/assets/47731c67-b01f-4052-9248-dba42193a75a" />
16
<img width="659" height="267" alt="image" src="https://github.com/user-attachments/assets/5d0df3a0-54c2-4f8d-b6b4-9d36885fba37" />
17
<img width="640" height="313" alt="image" src="https://github.com/user-attachments/assets/cd34eee0-42c2-47ee-ad92-a09f9fdc0c54" />
18
<img width="661" height="126" alt="image" src="https://github.com/user-attachments/assets/964a2a22-21e2-4eb6-b37d-275f36368850" />
19
<img width="669" height="228" alt="image" src="https://github.com/user-attachments/assets/79023fb3-0246-4d56-b315-abda4b669af7" />
20

































