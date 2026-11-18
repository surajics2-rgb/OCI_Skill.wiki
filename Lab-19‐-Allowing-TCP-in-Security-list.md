<img width="600" height="600" alt="WhatsApp Image 2026-11-17 at 8 56 13 PM" src="https://github.com/user-attachments/assets/41ee9750-9a30-44f5-b736-4675222e9381" />


**To allow TCP traffic in a cloud security list (such as in Oracle Cloud Infrastructure or similar virtual firewalls), you configure an ingress (inbound) or egress (outbound) rule specifying TCP as the protocol and defining the target port range and source/destination IP blocks.**

**An organization is using Oracle Cloud Infrastructure (OCI) for its cloud services. The network administrator has been asked to ensure that all instances within a specific subnet can only communicate with each other on port 22 (SSH) and should not accept any other inbound traffic from outside the subnet. The administrator decides to use OCI's networking features to accomplish this task. Which of the following should the administrator configure to meet the requirement.**

**Create a security list for the subnet that allows inbound traffic on port 22 from the subnet's CIDR range and denies all other inbound traffic.**

**Assign a security group to each instance within the subnet, with a rule that allows inbound traffic on port 22 from the subnet's CIDR range.**

**Configure a stateful security group that drops all network traffic except for SSH traffic on port 22 for the entire subnet.**


**Lab environment: VCN hub_vcn; public subnet public subnet-hub_vcn (10.0.0.0/24); private subnet private subnet-hub_vcn (10.0.1.0/24); instances bastion1 (PuTTY hostname bastion-1).**

### (Step 1)Remove the SSH login rule and test connectivity.

go to vcn server then subnet.

<img width="1365" height="603" alt="image" src="https://github.com/user-attachments/assets/d03c7435-410f-4fb0-9d3c-bcfb57e08639" />

**Step 2. In the Subnets tab, select the appropriate network compartment.**

<img width="1365" height="617" alt="image" src="https://github.com/user-attachments/assets/ddba4adf-5cf0-4d7b-92a5-85ec77e4c4f6" />

**Step 3**

<img width="1365" height="607" alt="image" src="https://github.com/user-attachments/assets/07862eb2-73d1-45ce-87ed-33028f18de90" />

**Step 4.** In the public subnet, select the Security tab.

<img width="1365" height="639" alt="image" src="https://github.com/user-attachments/assets/676ac71b-5d28-4c8f-9f5f-dc4710de9533" />

**Step 5**

<img width="1361" height="630" alt="image" src="https://github.com/user-attachments/assets/3cc1fb6a-fc78-421d-b923-900ec2191026" />

**Step 6**

<img width="1365" height="656" alt="image" src="https://github.com/user-attachments/assets/d3c65f8a-15f4-469f-9b10-9788e39be46d" />

**Step 7**  Open PuTTY and try to connect to the bastion server in the public subnet using its public IP address.

<img width="1362" height="586" alt="image" src="https://github.com/user-attachments/assets/6bf6fea2-64ef-47cc-a8fa-7a2db965e0e5" />

**Step 8: Observe the result. The new PuTTY connection cannot be established after the SSH ingress rule is removed.**

<img width="1360" height="626" alt="image" src="https://github.com/user-attachments/assets/f18878bc-738f-45c2-acdf-fb8abc072dab" />

**Step 9. Add the SSH ingress rule again, selecting TCP and destination port 22. Use the appropriate source CIDR for the authorized client.**

<img width="1341" height="623" alt="image" src="https://github.com/user-attachments/assets/9507af4c-a55c-499d-92aa-6736d5433b3a" />


<img width="1348" height="600" alt="image" src="https://github.com/user-attachments/assets/678c838b-1d28-4e6c-a472-96866ac60d22" />

<img width="1365" height="598" alt="image" src="https://github.com/user-attachments/assets/651274e8-2d06-418b-9d3f-9f5ea2cc3043" />

**Add the SSH ingress rule again, selecting TCP and destination port 22. Use the appropriate source CIDR for the authorized client.**

<img width="1343" height="613" alt="image" src="https://github.com/user-attachments/assets/e91bc4c3-9092-4240-be52-20c19d8d335e" />

<img width="1328" height="620" alt="image" src="https://github.com/user-attachments/assets/dfe69f7e-a270-48f5-822a-207d3f287419" />

**. Attempt the PuTTY login again. The SSH connection to the bastion server succeeds after the permitted rule is restored.**

<img width="1365" height="636" alt="image" src="https://github.com/user-attachments/assets/c52512b7-8129-41ee-9419-86719af6ee03" />




**Observation: Removing the matching ingress rule blocks a new SSH login in this lab. Restoring the TCP/22 ingress rule permits the login again.**
###  Allow SSH only from a specific public IP address.


** step---- 1**

<img width="1335" height="635" alt="image" src="https://github.com/user-attachments/assets/7faab902-a9a1-4af4-a665-fb9c204feee6" />


<img width="1365" height="605" alt="image" src="https://github.com/user-attachments/assets/1003cbce-491a-46db-9b6a-24e6d62a0467" />

** step ----2**

<img width="1365" height="721" alt="image" src="https://github.com/user-attachments/assets/4c204f12-c9c7-49b6-9afc-21659c6458d4" />


**Step 3. Replace the source CIDR with the client public IP and append /32. In the recorded example, enter 223.191.70.43/32, select TCP, keep destination **port 22, and save changes.

**Step 4**
<img width="1362" height="616" alt="image" src="https://github.com/user-attachments/assets/04c24db0-00a7-496d-b9c2-9b537b9eda00" />


**Step 5**
change IP.

<img width="1094" height="574" alt="image" src="https://github.com/user-attachments/assets/790a8e1a-8538-437c-8305-d447c3a5bdf0" />

Open PuTTY and attempt a new SSH connection to the bastion server in the public subnet.
























