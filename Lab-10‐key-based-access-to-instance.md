### key based access to instance

Key-Based Access to an OCI Instance Using PuTTY

PuTTY can be used to access an OCI Linux instance remotely through SSH key-based authentication.

For this connection, the required details are:

Public IP address of the OCI instance
Private key in PPK format
Username of the instance
For this lab, the username used is

Step 1: Open PuTTY

<img width="544" height="442" alt="image" src="https://github.com/user-attachments/assets/5aa3b301-34ac-4c0f-b0e6-d2516e39b108" />

**Step 2: Get the Public IP from OCI**
Go to Instances page in the OCI Console.
Select the correct compartment and identify the required server.

<img width="1360" height="601" alt="image" src="https://github.com/user-attachments/assets/718522ca-f834-446c-882e-5e17c4869a3d" />
Download PuTTYGen for window--------- then extract files from zip.
then open PuTTY Gen 

**Step 3: Enter the Public IP in PuTTY**
<img width="828" height="555" alt="image" src="https://github.com/user-attachments/assets/0dca5d81-d4e6-4dfa-89af-93bd46ee16be" />


**After successful key authentication, the command prompt is displayed.**
<img width="716" height="482" alt="image" src="https://github.com/user-attachments/assets/971c3967-69a2-4ea1-9768-54daf26999cd" />



### step by step

**OCI Instance**
     **↓**

**Get Public IP**
     **↓**

**Open PuTTY**
     **↓**

**Enter Public IP**
     **↓**

**SSH → Auth → Credentials**
     **↓**

**Select PPK Private Key**
     **↓**

**Open Session**
     **↓**

**Login as opc**
     **↓**

**Remote Access to Instance**











