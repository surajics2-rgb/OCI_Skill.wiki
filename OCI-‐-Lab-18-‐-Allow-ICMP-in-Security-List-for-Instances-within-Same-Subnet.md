##  Allow ICMP in Security List for Instances within Same Subnet,

ICMP (ping) traffic for instances within the same subnet in Oracle Cloud Infrastructure you need to add both Ingress (inbound) and Egress (outbound) security list or security group rules that permit ICMP traffic from your subnet's CIDR block.

1 Locate your Security List or Security Group associated with the subnet or instances.
2 Add an Ingress Rule (Inbound)
• Protocol: ICMP
• Source Type: CIDR (or Subnet CIDR)
• Source CIDR: Enter your subnet's CIDR block (e.g., 10.0.0.0/24) or 0.0.0.0/0 if unrestricted testing is needed.

### To create a new Security List, navigate to the following location:

Navigation Menu > Networking > Virtual Cloud Networks > VCN (hubvcn) > Security.