### ICMP Protocol.

ICMP stands for Internet Control Message Protocol. It is a network-layer protocol used to send error messages, diagnostic information, and operational status between network devices.

In simple words, ICMP helps us check whether a server or network device is reachable and identify network problems.
1. Why do we use ICMP?
ICMP is mainly used for:
- Checking network connectivity.
- Troubleshooting network issues.
- Identifying unreachable destinations.
- Checking packet delivery problems.
- Measuring network response time


2. Common ICMP Commands
Ping command

Used to check whether another server or device is reachable.

ping 10.0.2.10


output

64 bytes from 10.0.2.10: icmp_seq=1 ttl=64 time=0.75 ms
64 bytes from 10.0.2.10: icmp_seq=2 ttl=64 time=0.81 ms
64 bytes from 10.0.2.10: icmp_seq=3 ttl=64 time=0.72 ms

<img width="809" height="423" alt="image" src="https://github.com/user-attachments/assets/4f618c8c-0c6a-4278-971e-871c5fcaf960" />

### ICMP Type	Description
0	Echo Reply
3	Destination Unreachable
5	Redirect
8	Echo Request
11	Time Exceeded

<img width="721" height="422" alt="image" src="https://github.com/user-attachments/assets/835c43e7-fd42-4861-82fb-fdacd4e061ca" />


ICMP is an essential network protocol used to check connectivity, report network errors, and troubleshoot communication problems.

Through ICMP messages such as Echo Request, Echo Reply, Destination Unreachable, and Time Exceeded, administrators can understand whether network communication is functioning correctly.




