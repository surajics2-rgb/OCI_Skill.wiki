 Object Storage Configuration

### Structured Data
Structured data is information arranged in a predefined format, where each field follows a specific structure. Examples include:
* Customer Relationship Management (CRM) records
* Online transaction details
* Stock market data

### Unstructured Data
* Images
* Audio files
* Videos
* Documents
* Other file formats
Unstructured data does not follow a fixed format or predefined structure. It can include different types of files.

<img width="700" height="404" alt="WhatsApp Image 2026-11-20 at 11 10 59 PM" src="https://github.com/user-attachments/assets/53df1b27-182b-4992-b55e-f8f79ead2954" />


### The main difference between Block Storage and Object Storage is how the data is maintained:

* Block Storage: Data is divided into fixed-size blocks.
* Object Storage: Data is stored as individual objects inside containers called buckets.

**A Bucket is a logical container used to organize and store objects in OCI Object Storage.**
 
### how it store

<img width="736" height="464" alt="WhatsApp Image 2026-11-20 at 11 24 02 PM" src="https://github.com/user-attachments/assets/fbdc9f76-1174-4517-8794-aea1b6f31d79" />



### Cost Comparison: Block Volume vs Object Storage

**The supplied screenshots compare 200 GB of storage using the estimator settings illustrated below. The estimates are examples in Indian rupees (INR), not fixed rates for every account or region.**


* Block Volume — Balanced, 10 VPU/GB | 200 GB | ₹812.13
* Object Storage — Standard | 200 GB | ₹462.92
* Object Storage — Infrequent Access | 200 GB | ₹181.54
* Object Storage — Archive | 200 GB | ₹47.20

**The Block Volume example uses the Balanced performance level. The Object Storage examples show progressively lower storage estimates for Standard, Infrequent Access, and Archive. Lower monthly storage cost does not automatically mean lower total cost: infrequent retrieval, minimum retention, requests, and other billing conditions can matter. The estimator is used for planning, while actual charges depend on usage and the current Oracle rate card. A Block Volume should not be replaced with Object Storage solely because the displayed storage price is lower.**

Block Volume cost estimate: 200 GB, 

<img width="1344" height="594" alt="image" src="https://github.com/user-attachments/assets/7104c14b-b3e9-43d7-8913-c5994af10c18" />




### Creating a bucket in OCI.

<img width="1351" height="568" alt="image" src="https://github.com/user-attachments/assets/54745699-99a1-4307-957a-49afcb54cffc" />

<img width="1362" height="602" alt="image" src="https://github.com/user-attachments/assets/169a8d8d-f601-41f3-9891-5b6653caac16" />

### Enter the Bucket Name
### On the Create Bucket page, provide the following bucket name:

<img width="1359" height="617" alt="image" src="https://github.com/user-attachments/assets/37cd761d-b982-4921-9297-9002c7a2c565" />


<img width="1362" height="615" alt="image" src="https://github.com/user-attachments/assets/871bb091-bf63-47b3-a28a-bbc8a37cc9c3" />

<img width="1374" height="605" alt="image" src="https://github.com/user-attachments/assets/3c39a1fb-4523-4582-b293-e644c4fe4648" />

<img width="1353" height="633" alt="image" src="https://github.com/user-attachments/assets/fa7e1c35-5cf3-4934-9ea8-24d786dfcb6d" />

**created sample-bucket**

<img width="1365" height="596" alt="image" src="https://github.com/user-attachments/assets/0367f7e1-3651-40a0-81eb-f66cf6c337e9" />

Step 1 — Open the Objects tab
<img width="1365" height="620" alt="image" src="https://github.com/user-attachments/assets/c782b0db-7866-47cd-bea0-5d859b50f58c" />




** 2.Select Upload objects**

Inside sample-bucket1, click Objects.

<img width="1363" height="630" alt="image" src="https://github.com/user-attachments/assets/d8ecddad-9db7-456a-a35f-884ffdaa3f53" />

Step 3 — Select a file and the storage tier

<img width="1349" height="601" alt="image" src="https://github.com/user-attachments/assets/dcdd5900-b938-4816-8cac-c5832bcf6a24" />


Step 4 — Select Upload objects

**The Objects page initially shows No items to display because the bucket is empty. Click Upload objects.**

**5 After the selected file appears in the upload list, click Next.**

<img width="1330" height="681" alt="image" src="https://github.com/user-attachments/assets/83305063-b54a-479d-801c-d744c9c00777" />

** 6 after any file selection go to next button.**

<img width="1347" height="612" alt="image" src="https://github.com/user-attachments/assets/51832dba-813f-4a8c-a7b5-1ad085b1719d" />

** 7 Verify the file name and size in Review and upload files, then click Upload objects.**

<img width="1326" height="579" alt="image" src="https://github.com/user-attachments/assets/10ba0ccd-9bfe-48e9-beba-8ba19275c692" />

<img width="1328" height="595" alt="image" src="https://github.com/user-attachments/assets/d19abdbf-d3ed-4bb9-8cd4-0566b8b217c4" />

<img width="1357" height="605" alt="image" src="https://github.com/user-attachments/assets/b60a7271-836e-4e0d-af54-b90813ff267e" />

### What is PAR(Pre-Authorization Request)?
A Pre-Authorization Request is a request sent to an insurance company to get approval for a medical treatment or hospital admission before the treatment is performed.

### **How does pre-authorization work?**

* ### Bucket Owner: 
**You create a private bucket and upload a file.**

* ### Create PAR:
** You generate a link with specific permissions.**

* ### Control Sharing:

** Set read/write access and expiration time.**

* ### Share Link:
** Send the URL to the recipient through email or WhatsApp.**

* ### Recipient:

** Opens the link and accesses the permitted object**

<img width="736" height="424" alt="WhatsApp Image 2026-11-30 at 12 25 41 PM" src="https://github.com/user-attachments/assets/0a1854c5-70c1-45e6-aeee-cd48ef107e63" />


### Example

**1. Patient visits the hospital**
   
   **The patient provides their health insurance card, policy details and ID proof.**

**2. Hospital sends a pre-authorization request**
   
   **The hospital's insurance/TPA desk submits a request to the insurance company with:**
  *  **- Patient details**
*    **- Diagnosis**
*    **- Proposed treatment**
*    **- Estimated treatment cost**
*    **- Doctor's recommendation**

**3. Insurance company reviews the request**
   
 * **  **The insurer checks:****
*    ****- Whether the policy is active****
*    ****- Whether the treatment is covered****
*    ****- Waiting periods and exclusions****
*    ****- Sum insured available****
*    ****- Medical necessity****

**4. Insurance company gives a decision**
   
 *   **Approved**
    **Cashless treatment is authorized up to the approved amount.**
*    **Rejected**
    **The request is denied with a reason.**
   
*    **Query / Pending**
    **Additional documents or clarification are required.**
**5. Final bill submission**
   
   **After treatment, the hospital submits the final bill and discharge summary. The insurer reviews the final claim and settles the eligible amount directly with the hospital.**
****Example****
* **Suppose:**
* **- Estimated hospital bill: ₹2,00,000**
* **- Pre-authorization approved: ₹1,50,000**
* **- Final bill: ₹1,80,000**


Step 1 — Navigate to Management

Inside sample-bucket, select the Management tab.

<img width="1361" height="629" alt="image" src="https://github.com/user-attachments/assets/6dec0f62-413c-4f3f-8577-970cef3f9f34" />


<img width="1347" height="600" alt="image" src="https://github.com/user-attachments/assets/72286249-7b84-45c9-b080-ee06fce5cb46" />

<img width="1370" height="612" alt="image" src="https://github.com/user-attachments/assets/15dadb79-1cae-4b1d-baba-f91a18dbaf20" />

**Complete object name including the extension.**

**Copy the newly generated URL**

<img width="1364" height="614" alt="image" src="https://github.com/user-attachments/assets/f6456cb9-c202-44fd-8efe-197bb3703b33" />

Test the link in a browser

<img width="1357" height="644" alt="image" src="https://github.com/user-attachments/assets/8cc8e2a6-766d-440f-993c-348ea3172ef8" />


<img width="1365" height="685" alt="image" src="https://github.com/user-attachments/assets/7534efa6-9d4c-4f2e-b5fc-e13a3f86abca" />

### Bucket policies

Three relevant bucket-management features are Lifecycle policies, Retention rules, and Replication policies. They have different purposes:

**Open Policies. In sample-bucket, click the Policies tab.**

<img width="1363" height="634" alt="image" src="https://github.com/user-attachments/assets/4dbc1f55-62bd-4340-94bb-7dedb340ec3e" />


<img width="1352" height="652" alt="image" src="https://github.com/user-attachments/assets/a3949cf9-db7a-4324-8b84-4815d3a83ee6" />

**Choose Create rule. In Lifecycle policy rules, click Create rule.**

The configured Number of days is the trigger interval for the chosen rule, based on the relevant object/version timestamps. Selecting Latest Versions is not the same as disabling versioning. The period should follow the organization's or client's storage policy.


<img width="1349" height="550" alt="image" src="https://github.com/user-attachments/assets/ba33f154-9586-408a-b674-3e8e3b1a60f5" />

<img width="1365" height="636" alt="image" src="https://github.com/user-attachments/assets/d8cf3edf-a426-4b7e-a3d5-3d09066d128f" />


<img width="1348" height="622" alt="image" src="https://github.com/user-attachments/assets/a6253599-831a-43bd-91ae-d51ebe0c0afe" />


### Retention rules

<img width="1363" height="624" alt="image" src="https://github.com/user-attachments/assets/669acb09-4316-4bb9-9cd6-adf530289e70" />


<img width="1366" height="633" alt="image" src="https://github.com/user-attachments/assets/16ed9945-6c93-4265-893c-e959837bddfe" />

**if you get error when you create then **

<img width="1348" height="572" alt="image" src="https://github.com/user-attachments/assets/7838e3d5-9aa3-4add-9cb3-d8c1a717598d" />


**then go to **

<img width="1365" height="596" alt="image" src="https://github.com/user-attachments/assets/b99aec34-8d72-4135-bbbc-67386f8c9305" />



<img width="1362" height="613" alt="image" src="https://github.com/user-attachments/assets/23b22c1b-0740-4e5a-a059-f0b414b460ca" />




### Replication policy

<img width="1355" height="699" alt="image" src="https://github.com/user-attachments/assets/c31abb26-307e-4b23-8ae5-17de8a800e94" />


<img width="1362" height="619" alt="image" src="https://github.com/user-attachments/assets/ba90769e-14f2-4811-9504-49f4e4514e1e" />








<img width="1354" height="626" alt="image" src="https://github.com/user-attachments/assets/01b46d0a-01a7-4c22-a74a-8cec733fa420" />


















  


























