**# Explain the IAM Policy Levels in OCI**
**1 . Inspect — I can see basic information .**

**2 . Read — I can see more details .**

**3 . Use — I can use the resource .**

**4 . Manage — I have full control .**

1. Inspect gives the user permission to view basic information about a resource, but not its detailed contents or configuration.

2. Read includes the permissions of Inspect and allows the user to view more detailed information about a resource.

3. Use includes the permissions of Read and allows the user to perform certain actions using the resource, but generally not change its core configuration.

4. Manage is the highest predefined permission level. It includes the permissions of Inspect, Read, and Use, and allows the user to create, modify, and delete resources where the relevant service supports those operations.



<img width="1312" height="1199" alt="OCI IAM Policy Levels Infographic" src="https://github.com/user-attachments/assets/3837db1b-edee-4a7b-a1b2-eb6f2b53ce16" />


