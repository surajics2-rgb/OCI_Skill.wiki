 ## stateless and stateful security list.

### (stateful)

*  Stateful rules keep track of the state of network connections. This means that if an incoming request is allowed, the corresponding response is automatically allowed.

* Default security rules in OCI are stateful.

* Stateful rules are useful for applications where maintaining the state of connections is important, such as SSH or database connections.

### (stateless) 
*  Stateless rules do not keep track of the state of network connections. Each packet is evaluated independently.
* Stateless rules can reduce overhead and improve performance, especially for high-volume, internet-facing applications like web servers.
* If a network traffic matches both stateful and stateless rules, the stateless rule takes precedence.

