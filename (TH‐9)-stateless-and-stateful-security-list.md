 ## stateless and stateful security list.

### (stateful)

*  Stateful rules keep track of the state of network connections. This means that if an incoming request is allowed, the corresponding response is automatically allowed.

* Default security rules in OCI are stateful.

* Stateful rules are useful for applications where maintaining the state of connections is important, such as SSH or database connections.

* When you allow incoming traffic, OCI automatically allows the corresponding outgoing response traffic. You do not need to create a separate outbound rule for that response.

* Client IP: 10.0.0.10
* OCI Compute Instance: 192.168.1.10
* Application port: 80 (HTTP)

### (stateless) 
*  Stateless rules do not keep track of the state of network connections. Each packet is evaluated independently.
* Stateless rules can reduce overhead and improve performance, especially for high-volume, internet-facing applications like web servers.
* If a network traffic matches both stateful and stateless rules, the stateless rule takes precedence.
* You must create separate Ingress and Egress rules to allow both the request and its response.

<img width="793" height="269" alt="image" src="https://github.com/user-attachments/assets/2d78e877-f12f-4f96-bd0d-a8e1399561fb" />











