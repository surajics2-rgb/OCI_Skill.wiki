### Ping vs Telnet
## 1. Ping in OCI (ICMP)
### * Ping checks whether a destination device is reachable over the network.
 ICMP (Ping) traffic is blocked between OCI instances—even if they reside in the same subnet or VCN.


## 2. Telnet in OCI (TCP Port Testing)
### * Telnet checks whether a specific TCP port on a destination is accepting connections.
 Telnet relies on TCP connections to a specific port. By default, OCI blocks all incoming TCP ports unless explicitly opened.

<img width="772" height="354" alt="image" src="https://github.com/user-attachments/assets/aafe0d8e-bb09-4cd9-bcf3-50d2a4e14fbb" />

