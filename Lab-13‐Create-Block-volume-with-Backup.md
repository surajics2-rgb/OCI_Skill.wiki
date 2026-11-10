**Create a Block Volume in the OCI Console**



<img width="1357" height="611" alt="image" src="https://github.com/user-attachments/assets/926b5ae4-4ede-44e4-ba02-87d3b46f43c9" />
<img width="1351" height="563" alt="image" src="https://github.com/user-attachments/assets/81c1bcbc-d00b-4c05-99b7-88fab26de11d" />

**choose the right compartment // then click to block volume **
<img width="1357" height="629" alt="image" src="https://github.com/user-attachments/assets/5df12573-a0b5-4b9e-bd37-2f117aeb81c3" />

**give server name **
<img width="1344" height="587" alt="image" src="https://github.com/user-attachments/assets/a20a3518-daef-4470-ab81-e519d972d8e0" />
<img width="1344" height="579" alt="image" src="https://github.com/user-attachments/assets/4285100c-cb43-43f9-a929-feaaa0f8c30c" />
<img width="1337" height="579" alt="image" src="https://github.com/user-attachments/assets/8922d216-8c16-40dd-b4b5-e2fbc2e4af73" />
<img width="1355" height="598" alt="image" src="https://github.com/user-attachments/assets/f4f61818-e6aa-47db-83cf-2041bab0015a" />

**Block Volume: server_bv**

**Compartment: comput_storage**

**Availability Domain: AD-1**

**Size: 50 GB**

**Encryption: Oracle-managed key**

**Cross-region replication: Off**

**Performance-based auto-tune: Off**

**Scheduled backups: Gold**

<img width="1355" height="657" alt="image" src="https://github.com/user-attachments/assets/76464f8a-d72b-4556-9d3c-e3ea1c384d3e" />




<img width="1361" height="629" alt="image" src="https://github.com/user-attachments/assets/630115cd-285a-4f70-b6d1-85e01117565a" />
<img width="1365" height="614" alt="image" src="https://github.com/user-attachments/assets/217f197a-8c92-49a0-a9ab-1c60b1afb871" />
<img width="1347" height="586" alt="image" src="https://github.com/user-attachments/assets/e1b3ecfe-4082-4c55-8eb5-76d50b4a1472" />
<img width="1361" height="629" alt="image" src="https://github.com/user-attachments/assets/381e9d11-badd-40f1-8426-6fa1821f5543" />

<img width="1361" height="557" alt="image" src="https://github.com/user-attachments/assets/91e2f625-eec7-4198-ae80-3257b4469856" />

<img width="1344" height="571" alt="image" src="https://github.com/user-attachments/assets/906e68e1-0541-45c4-8c3d-edaa63a58239" />
<img width="1286" height="587" alt="image" src="https://github.com/user-attachments/assets/5b0f124f-c4f3-4cc2-bd00-3833056fc57b" />
..............................................................


**Step 1 — Log in to the server using PuTTY. Connect to hub_server1 over SSH with the opc account and the private key configured for the instance. Check the currently visible storage:**

<img width="654" height="410" alt="image" src="https://github.com/user-attachments/assets/a1a910e8-002d-4e5c-8a86-8ee6f69eda8f" />

Step 2 — Copy and execute the iSCSI Connect commands. Return to iSCSI commands & information, copy the Connect section and execute its commands in PuTTY, in the same order.

<img width="1363" height="583" alt="image" src="https://github.com/user-attachments/assets/5954e676-1fcf-4860-8ba8-4ed15360cb54" />

sudo iscsiadm -m node -o new -T iqn.2015-12.com.oracleiaas:959be010-f6a4-4f1a-a0d3-0195d03a353c -p 169.254.2.2:3260
sudo iscsiadm -m node -o update -T iqn.2015-12.com.oracleiaas:959be010-f6a4-4f1a-a0d3-0195d03a353c -n node.startup -v automatic
sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:959be010-f6a4-4f1a-a0d3-0195d03a353c -p 169.254.2.2:3260 -l














