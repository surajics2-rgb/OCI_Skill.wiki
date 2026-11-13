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


**both servers public IP need to open in PuTTY.**

<img width="1334" height="605" alt="image" src="https://github.com/user-attachments/assets/3518a425-86ae-42d8-8ac9-b53ac8245ce0" />


**Connect to both servers using PuTTY**

 Open Compute → Instances and select the Comput_Storage compartment. Identify the public IP addresses of bastion1 and server.

** Open two PuTTY sessions. Enter 129.153.5.64 for bastion1 and 129.80.213.66 for amazonserver, using SSH port 22 and the respective configured private keys.**

**Sign in as opc to both servers. Keep the two terminal sessions open for the four connectivity tests.**
<img width="1312" height="421" alt="image" src="https://github.com/user-attachments/assets/c766f100-60d2-48a5-826e-ea5c47c666a9" />

****sudo su - root****
**After logging in, switch to the root account on each server:**

<img width="1326" height="420" alt="image" src="https://github.com/user-attachments/assets/84579c8d-eab5-4ff1-9b66-2abb4069c780" />

**hostname -i**
**The lab displays 10.0.0.94 for bastion1 and 10.0.0.143 for appserver. The command contains a space between hostname and -i.**
<img width="1324" height="426" alt="image" src="https://github.com/user-attachments/assets/480c6082-1087-4bd8-a6a2-07b1fb684a44" />

<img width="1346" height="402" alt="image" src="https://github.com/user-attachments/assets/ae7d409f-1707-4cd1-85b1-b07704985362" />

**Enable Stateless, leave the destination CIDR 0.0.0.0/0 and IP protocol All Protocols unchanged, then select Save changes.**
<img width="1339" height="608" alt="image" src="https://github.com/user-attachments/assets/1aa2620e-a39a-48e3-bc00-56c778db6f46" />

** Test connectivity from each server to the other server's private IP address:**
now  10.0.0.94 for bastion1 and 10.0.0.143 for appserver.

But Here : 
bastion1  ( ping 10.0.0.143 )
appserver (ping 10.0.0.94 )

<img width="1327" height="417" alt="image" src="https://github.com/user-attachments/assets/18d909c2-faa4-447a-834b-7e2530c18d07" />


..............................................................................................................

Allow ICMP ingress with the existing egress rule

 In Ingress Rules, remove the two existing ICMP Type 3 rules for this controlled lab test, leaving the SSH rule in place.

<img width="1365" height="630" alt="image" src="https://github.com/user-attachments/assets/e3211cad-e660-4b08-91fa-19c06ae71404" />


Configure the new rule as follows:

<img width="1017" height="283" alt="image" src="https://github.com/user-attachments/assets/bdb98e62-ce2d-4c50-8e5a-6b0ffe5341d2" />


<img width="1364" height="604" alt="image" src="https://github.com/user-attachments/assets/703233b2-7047-4e06-ba4b-e638dc38f523" />

Run the same ping commands in both PuTTY sessions:


bastion1 on ( ping 10.0.0.143 )
appserver on (ping 10.0.0.94 )

<img width="1324" height="433" alt="image" src="https://github.com/user-attachments/assets/f22ab089-f20b-4f26-9f40-ed3315108c57" />





 
 













