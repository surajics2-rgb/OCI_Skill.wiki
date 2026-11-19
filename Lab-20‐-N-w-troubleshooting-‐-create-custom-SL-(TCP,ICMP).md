N w troubleshooting ‐ create custom SL (TCP,ICMP).

To create a Custom Security List that manages TCP and ICMP traffic, you typically define ingress (inbound) and egress (outbound) firewall rules at the subnet or virtual network level. While the exact menu names depend on your cloud provider (such as [Oracle Cloud Infrastructure (OCI).

As a good security practice, we can remove the default Security List from a subnet after creating and associating an appropriate custom Security List.
Create a new custom Security List. Associate the custom Security List with the required subnet. Configure the necessary Ingress and Egress Rules.

Custom Security List:

1.. create a new Security List in our VCN:

Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Security > Create Security List

<img width="1358" height="605" alt="image" src="https://github.com/user-attachments/assets/c8639757-b500-490f-8b6a-594d2beb523c" />

**create Security List ---click on create Security List**

Name: custom_cl
Create in network compartment 
Allow Rules for Ingress: Leave empty for now.
Allow Rules for Egress: Leave empty for now.

<img width="1358" height="605" alt="image" src="https://github.com/user-attachments/assets/9575c436-c87e-452d-bb84-df8fc9a3dd71" />

created.(customer_c1)

<img width="1348" height="603" alt="image" src="https://github.com/user-attachments/assets/78c469bf-2ec8-4688-ba54-5085a96673f4" />

**go to subnet then go to public subnet (hub_vcn)**

<img width="1361" height="630" alt="image" src="https://github.com/user-attachments/assets/472b136d-ff3b-4d7e-9694-7734865431f3" />

public subnet's details page, select Security 

<img width="1307" height="591" alt="image" src="https://github.com/user-attachments/assets/c2cf1f43-682d-405f-a3fe-e1a57b874e91" />

<img width="1353" height="618" alt="image" src="https://github.com/user-attachments/assets/fefc811e-83d4-4e76-945f-52ac31f9d050" />

<img width="1360" height="599" alt="image" src="https://github.com/user-attachments/assets/17bcb515-cacb-4f37-b0e0-c1932fa213a4" />








