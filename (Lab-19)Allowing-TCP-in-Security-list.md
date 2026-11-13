### Allowing TCP in Security list

Allowing TCP traffic in a network security list or firewall (such as in Oracle Cloud Infrastructure [OCI] or cloud security groups) acts as a virtual firewall rule that controls inbound (ingress) and outbound (egress) packets at the subnet or instance level.

SSH is an Application Layer Protocol that uses TCP (Transmission Control Protocol) at the Transport Layer. By default, SSH communication takes place through TCP port 22.

During our earlier Security List configuration and cleanup, we retained the default TCP Ingress Rule on port 22 because we still needed remote SSH access to our instances.