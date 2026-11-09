### Ping vs Telnet
## 1. Ping in OCI (ICMP)
### * Ping checks whether a destination device is reachable over the network.
 ICMP (Ping) traffic is blocked between OCI instances—even if they reside in the same subnet or VCN.

<img width="850" height="451" alt="image" src="https://github.com/user-attachments/assets/95b1002e-3ab5-474d-8be4-bc8be7c7fd7d" />



## 2. Telnet in OCI (TCP Port Testing)
### * Telnet checks whether a specific TCP port on a destination is accepting connections.
 Telnet relies on TCP connections to a specific port. By default, OCI blocks all incoming TCP ports unless explicitly opened.

Telnet is a network protocol that provides a command-line interface (CLI) for communicating with a remote device. Essentially, it allows you to open a virtual terminal to another machine over the network, as if you were sitting right in front of it. It was one of the first original internet standards and is still used for simple connectivity tests.

### Client-Server Protocol:
 Telnet works on a client-server model. A user on a client machine uses a Telnet client to establish a connection with a Telnet server running on the remote host.

<img width="772" height="354" alt="image" src="https://github.com/user-attachments/assets/aafe0d8e-bb09-4cd9-bcf3-50d2a4e14fbb" />

10.0.0.20 is the destination IP address.
22 is the TCP port number.
Telnet attempts to establish a TCP connection with port 22 on the destination instance.

### Example
telnet 10.0.0.20 22
