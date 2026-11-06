### **A Security List in Oracle Cloud Infrastructure (OCI) Networking is a virtual firewall that controls packet-level ingress (incoming) and egress (outgoing) traffic for all Virtual Network Interface Cards assigned to a specific subnet .**
### In Oracle Cloud Infrastructure (OCI), a Security List is a virtual firewall that controls incoming and outgoing network traffic for resources inside a subnet.

### It contains a set of security rules that specify which network traffic is allowed based on:
### - Source or destination IP address (CIDR).
### - Protocol (TCP, UDP, ICMP, or all protocols).
### - Port numbers.
### - Traffic direction (Ingress or Egress).
### Security Lists help protect OCI resources such as Compute Instances, databases, and other cloud resources from unauthorized network access.
1. Virtual Cloud Network (VCN)

A Virtual Cloud Network (VCN) is a private virtual network created within Oracle Cloud Infrastructure.

It provides a networking environment where cloud resources, such as compute instances and databases, can communicate with one another.

A VCN is created using a defined IP address range called a CIDR (Classless Inter-Domain Routing) block.

Example:

Suppose an organization creates a VCN with the following configuration:

VCN Name: hub_vcn
CIDR Block: 10.0.0.0/16
The organization can divide this VCN into multiple smaller networks called subnets.

These subnets help organize resources and control their network connectivity.




### Private Subnet

A Private Subnet does not allow resources to have public IP addresses.

Resources in a Private Subnet cannot be accessed directly from the public internet.

Example:

An application server or database server can be placed in a Private Subnet.

Subnet Name: private_subnet
CIDR Block: 10.0.2.0/24



2. Public Subnet and Private Subnet

A subnet is a smaller network created within a VCN.

In OCI, subnets are categorized as Public Subnets or Private Subnets.

### Public Subnet

A Public Subnet allows resources to have public IP addresses so they can communicate directly with the internet when the required networking configuration permits it.

Example:

A web server or Bastion Server can be placed in a Public Subnet.

Subnet Name: public_subnet
CIDR Block: 10.0.1.0/24

 ## Bastion Server (Jump Server)

A Bastion Server, also called a Jump Server, is a server used as an intermediate point to securely access other servers within a private network.

What is an Egress Rule in OCI?

An Egress Rule in Oracle Cloud Infrastructure (OCI) is a security rule that controls outgoing network traffic from resources in a subnet to other destinations.

In simple words:

### Egress = Outgoing Traffic

It determines which external IP addresses, networks, or services your Compute Instances can communicate with.

<img width="785" height="147" alt="image" src="https://github.com/user-attachments/assets/e785dc90-e4e4-44d5-bd3e-f61592415462" />

### Ingress (Incoming Traffic) 
Ingress controls traffic coming into your OCI subnet or Compute Instance.

Example:
- A user connects to your Linux server using SSH (port 22).
- A customer accesses your web server using HTTP (port 80).
- A customer accesses your application using HTTPS (port 443).



## If Server A wants to initiate communication with Server B:

Subnet A must have an Egress Rule allowing the outgoing traffic.
Subnet B must have an Ingress Rule allowing the incoming traffic.
For Server B to initiate a separate connection to Server A, the corresponding Egress and Ingress permissions are required in the opposite direction.

This example explains how network traffic permissions work between two subnets.

For stateful connections, response traffic is automatically allowed. Therefore, separate reverse-direction rules are not required merely for the response to an established permitted connection.