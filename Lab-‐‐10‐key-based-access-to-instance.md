key based access to instance

PuTTY can be used to access an OCI Linux instance remotely through SSH key-based authentication.

For this connection, the required details are:

* Public IP address of the OCI instance
* Private key in PPK format
* Username of the instance

Step 1: Open PuTTY
22

<img width="456" height="439" alt="image" src="https://github.com/user-attachments/assets/9ae144f0-2d04-404e-9ccf-f5ad5f21c905" />


Step 2: Get the Public IP from OCI

Open the Instances page in the OCI Console.

Select the correct compartment and identify the required server.

Compartment: Comput_Storage
Instance: bastion1
Public IP: 129.153.47.230


<img width="1349" height="582" alt="image" src="https://github.com/user-attachments/assets/384bc0c8-2396-4b86-bca6-d230fa0877e8" />


Step 3: Enter the Public IP in PuTTY

Enter the instance Public IP in the Host Name (or IP address) field.

Port: 22
Connection type: SSH


<img width="602" height="464" alt="image" src="https://github.com/user-attachments/assets/32fbacdb-bbc7-49d8-b000-74689af53373" />


Connection
   ↓
SSH
   ↓
Auth
   ↓
Credentials

<img width="452" height="437" alt="image" src="https://github.com/user-attachments/assets/f150b4b6-a029-4559-a5c3-40624f7e5f42" />

Click Browse and select the required PPK private key.

Once selected, the key path appears in the Private key file for authentication field.

<img width="465" height="436" alt="image" src="https://github.com/user-attachments/assets/c7aa857f-c383-4428-8e48-bdf21ab1df97" />


<img width="449" height="438" alt="image" src="https://github.com/user-attachments/assets/6cb3e5e1-d323-47a7-8509-b81b3c6cc2fc" />

After the Public IP and private key are configured, click Open.


opc
After successful key authentication, the command prompt is displayed.


<img width="706" height="477" alt="image" src="https://github.com/user-attachments/assets/a05914b7-d924-4129-adeb-41cc553dadf3" />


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







