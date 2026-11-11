**Create a Block Volume in the OCI Console**


### step1
<img width="1357" height="611" alt="image" src="https://github.com/user-attachments/assets/926b5ae4-4ede-44e4-ba02-87d3b46f43c9" />

### step2

<img width="1351" height="563" alt="image" src="https://github.com/user-attachments/assets/81c1bcbc-d00b-4c05-99b7-88fab26de11d" />

### step3

**choose the right compartment // then click to block volume **
<img width="1357" height="629" alt="image" src="https://github.com/user-attachments/assets/5df12573-a0b5-4b9e-bd37-2f117aeb81c3" />

### step4

**give server name **
<img width="1344" height="587" alt="image" src="https://github.com/user-attachments/assets/a20a3518-daef-4470-ab81-e519d972d8e0" />
### step5
<img width="1344" height="579" alt="image" src="https://github.com/user-attachments/assets/4285100c-cb43-43f9-a929-feaaa0f8c30c" />
### step6
<img width="1337" height="579" alt="image" src="https://github.com/user-attachments/assets/8922d216-8c16-40dd-b4b5-e2fbc2e4af73" />
### step7
<img width="1355" height="598" alt="image" src="https://github.com/user-attachments/assets/f4f61818-e6aa-47db-83cf-2041bab0015a" />

### step8

**Block Volume: server_bv**

**Compartment: comput_storage**

**Availability Domain: AD-1**

**Size: 50 GB**

**Encryption: Oracle-managed key**

**Cross-region replication: Off**

**Performance-based auto-tune: Off**

**Scheduled backups: Gold**

### step9

<img width="1355" height="657" alt="image" src="https://github.com/user-attachments/assets/76464f8a-d72b-4556-9d3c-e3ea1c384d3e" />


### step10

<img width="1361" height="629" alt="image" src="https://github.com/user-attachments/assets/630115cd-285a-4f70-b6d1-85e01117565a" />

### step12

<img width="1365" height="614" alt="image" src="https://github.com/user-attachments/assets/217f197a-8c92-49a0-a9ab-1c60b1afb871" />

### step13

<img width="1347" height="586" alt="image" src="https://github.com/user-attachments/assets/e1b3ecfe-4082-4c55-8eb5-76d50b4a1472" />

### step14

<img width="1361" height="629" alt="image" src="https://github.com/user-attachments/assets/381e9d11-badd-40f1-8426-6fa1821f5543" />

### step15

<img width="1361" height="557" alt="image" src="https://github.com/user-attachments/assets/91e2f625-eec7-4198-ae80-3257b4469856" />

### step16

<img width="1344" height="571" alt="image" src="https://github.com/user-attachments/assets/906e68e1-0541-45c4-8c3d-edaa63a58239" />

### step17

<img width="1286" height="587" alt="image" src="https://github.com/user-attachments/assets/5b0f124f-c4f3-4cc2-bd00-3833056fc57b" />
..............................................................


**Step 1 Log in to the server using PuTTY

 — Log in to the server using PuTTY. Connect to hub_server1 over SSH with the opc account and the private key configured for the instance. Check the currently visible storage:**

<img width="752" height="440" alt="image" src="https://github.com/user-attachments/assets/67825253-a833-4170-aa71-25619263c60e" />


Step 2 — Copy and execute the iSCSI Connect commands. Return to iSCSI commands & information, copy the Connect section and execute its commands in PuTTY, in the same order.

<img width="749" height="513" alt="image" src="https://github.com/user-attachments/assets/5453ab2f-48d2-440e-8705-07d6bb6ef519" />


sudo iscsiadm -m node -o new -T iqn.2015-12.com.oracleiaas:959be010-f6a4-4f1a-a0d3-0195d03a353c -p 169.254.2.2:3260
sudo iscsiadm -m node -o update -T iqn.2015-12.com.oracleiaas:959be010-f6a4-4f1a-a0d3-0195d03a353c -n node.startup -v automatic
sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:959be010-f6a4-4f1a-a0d3-0195d03a353c -p 169.254.2.2:3260 -l

Step 3 — Verify the new disk. In PuTTY, run:
<img width="665" height="419" alt="image" src="https://github.com/user-attachments/assets/5ea654c2-4edd-4091-8337-b5f227a14a80" />

<img width="626" height="489" alt="image" src="https://github.com/user-attachments/assets/3df3a913-d65a-4c0d-bf45-85eaaefdad86" />

<img width="930" height="722" alt="image" src="https://github.com/user-attachments/assets/2b68a264-d61d-48c7-bd56-feed2c99c65c" />


<img width="787" height="717" alt="image" src="https://github.com/user-attachments/assets/4b099674-6289-4fa1-8ed5-cc54ac82929e" />
<img width="654" height="414" alt="image" src="https://github.com/user-attachments/assets/c42ecf89-f154-4b39-9e08-a5039fd20449" />
<img width="645" height="416" alt="image" src="https://github.com/user-attachments/assets/7caade14-ba62-4ec6-b5e1-591a70650187" />

<img width="628" height="404" alt="image" src="https://github.com/user-attachments/assets/7c3c30b6-0029-45bc-8b81-2dfb6ba811b2" />

9
<img width="633" height="415" alt="image" src="https://github.com/user-attachments/assets/0f271599-14f4-4ad1-93a4-92d47d87a74e" />

10
<img width="642" height="417" alt="image" src="https://github.com/user-attachments/assets/19705489-bb29-4e7a-be7b-c67e521abd2b" />

11
<img width="614" height="48" alt="image" src="https://github.com/user-attachments/assets/261f2709-c522-42ce-9c21-167e4823b3bb" />

12
<img width="639" height="231" alt="image" src="https://github.com/user-attachments/assets/659d4324-6735-4b0e-bf91-b1aef3613b43" />

<img width="475" height="196" alt="image" src="https://github.com/user-attachments/assets/39250230-48df-4b7e-b54e-146a17084f9c" />


13

<img width="655" height="62" alt="image" src="https://github.com/user-attachments/assets/0e62a7a8-f8d2-4893-b188-77b6caed1c64" />
14

<img width="647" height="410" alt="image" src="https://github.com/user-attachments/assets/575c6dee-bb31-4a87-8fc3-5f9ae2cad609" />

15

<img width="650" height="413" alt="image" src="https://github.com/user-attachments/assets/53a80c58-1cfa-4a01-99e7-eca339558461" />
16
<img width="719" height="711" alt="image" src="https://github.com/user-attachments/assets/17e9ecfc-5557-4836-a8ad-5dbe25d1ff93" />
17
<img width="738" height="684" alt="image" src="https://github.com/user-attachments/assets/b4f54617-67ad-481c-8cb3-11e78c75cee9" />


<img width="664" height="454" alt="image" src="https://github.com/user-attachments/assets/4cde5d38-f92f-4139-8ee1-68c33f7ec7d9" />


<img width="1365" height="542" alt="image" src="https://github.com/user-attachments/assets/0bd07ffb-7cd8-433a-a3f1-b11254e142cb" />

<img width="1359" height="610" alt="image" src="https://github.com/user-attachments/assets/05482af2-92cc-45ce-a370-71064cc4a378" />

### All command
<img width="451" height="404" alt="image" src="https://github.com/user-attachments/assets/3e0b3244-6705-4420-9d58-cbd0a5328c7b" />





















