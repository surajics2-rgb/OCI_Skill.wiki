N w troubleshooting ‐ create custom SL (TCP,ICMP).

To create a Custom Security List that manages TCP and ICMP traffic, you typically define ingress (inbound) and egress (outbound) firewall rules at the subnet or virtual network level. While the exact menu names depend on your cloud provider (such as [Oracle Cloud Infrastructure (OCI).

As a good security practice, we can remove the default Security List from a subnet after creating and associating an appropriate custom Security List.
Create a new custom Security List. Associate the custom Security List with the required subnet. Configure the necessary Ingress and Egress Rules.

Custom Security List:

1.. create a new Security List in our VCN:

Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Security > Create Security List

<img width="1358" height="605" alt="image" src="https://github.com/user-attachments/assets/c8639757-b500-490f-8b6a-594d2beb523c" />

**create Security List ---click on create Security List**

Name: customer_cl
Create in network compartment 
Allow Rules for Ingress: Leave empty for now.
Allow Rules for Egress: Leave empty for now.

<img width="1358" height="605" alt="image" src="https://github.com/user-attachments/assets/9575c436-c87e-452d-bb84-df8fc9a3dd71" />

created.(customer_c1)

<img width="1348" height="603" alt="image" src="https://github.com/user-attachments/assets/78c469bf-2ec8-4688-ba54-5085a96673f4" />

**go to subnet then go to public subnet (hub_vcn)**

<img width="1361" height="630" alt="image" src="https://github.com/user-attachments/assets/472b136d-ff3b-4d7e-9694-7734865431f3" />

public subnet's details page, select Security 

<img width="1353" height="618" alt="image" src="https://github.com/user-attachments/assets/fefc811e-83d4-4e76-945f-52ac31f9d050" />

<img width="1360" height="599" alt="image" src="https://github.com/user-attachments/assets/17bcb515-cacb-4f37-b0e0-c1932fa213a4" />


**The public subnet's Security Lists section now shows customer_cl along with the Default Security List for hub_vcn. At this point, both security lists are associated with the public subnet. The default list will be removed from the subnet only after the custom list has been configured.**

<img width="1349" height="598" alt="image" src="https://github.com/user-attachments/assets/bb663556-c35b-46e6-899c-73aee02329c4" />


**Step 1: Open the custom security list**

**From the public subnet's Security Lists section, select customer_cl to open its details page**

**Step 2: Open Security rules**

On the customer_cl details page, select the Security rules tab. This page contains separate sections for Ingress Rules (incoming traffic) and Egress Rules (outgoing traffic).

<img width="1348" height="594" alt="image" src="https://github.com/user-attachments/assets/0f0e2cb7-fe9c-44cd-820a-440459bc9961" />

**Step 3: Add ingress rules**

** Add the following rules one by one. Leave Stateless switched off so the rules remain stateful.**
 **Source Type: CIDR**
 **Source CIDR: Your Public IP address with /32**
 **IP Protocol: TCP**
 **Destination Port Range: 22**
 **Description: Allow SSH Access from My Public IP**

<img width="1365" height="631" alt="image" src="https://github.com/user-attachments/assets/4aee83e8-66bf-4718-9e17-86ae81a84a3d" />

three  Allow SSH from your own public IP
 Ingress Rules to save it. Allow SSH from the public subnet CIDR
 Allow ICMP from the public subnet CIDR
 Egress Rules and select Add Egress Rules.

<img width="1354" height="625" alt="image" src="https://github.com/user-attachments/assets/f1682ef5-bee7-4fac-aa6b-d07c86329b48" />
 Allow to all .
<img width="1356" height="610" alt="image" src="https://github.com/user-attachments/assets/2ff6440c-63f6-4c02-a4a3-aaf0544af6c2" />

<img width="1349" height="603" alt="image" src="https://github.com/user-attachments/assets/71b85018-bdd0-47ee-aa2a-02f0d4645564" />

<img width="1342" height="632" alt="image" src="https://github.com/user-attachments/assets/7ec5b204-c2f6-4eb9-89ee-342d260426e4" />


done 



















