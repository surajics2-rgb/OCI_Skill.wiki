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













