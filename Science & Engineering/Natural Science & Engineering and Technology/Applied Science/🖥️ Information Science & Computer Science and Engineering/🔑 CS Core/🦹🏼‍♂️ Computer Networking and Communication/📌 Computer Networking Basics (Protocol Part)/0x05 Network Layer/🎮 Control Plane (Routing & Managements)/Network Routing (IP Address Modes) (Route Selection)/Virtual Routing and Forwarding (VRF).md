# Virtual Routing and Forwarding (VRF)

[TOC]



## Res
### Related Topics
↗ [vLAN & VxLAN](../../../0x06%20Data%20Link%20Layer/Switched%20LAN/vLAN%20&%20VxLAN/vLAN%20&%20VxLAN.md)
↗ [Multiprotocol Label Switching (MPLS) (Layer 2.5 Protocol)](Multiprotocol%20Label%20Switching%20%28MPLS%29%20%28Layer%202.5%20Protocol%29.md)
↗ [L2TP (Layer 2 Tunneling Protocol) (over IPSec)](../../../../../../CyberSecurity/Network%20%28&%20Communication%29%20Security/Anonymous%20&%20Private%20Networks/👻%20Tunneling%20&%20VPN%20%28Virtual%20Personal%20Network%29/📌%20Tunneling%20Protocols%20&%20Technologies/L2TP%20%28Layer%202%20Tunneling%20Protocol%29%20%28over%20IPSec%29.md)

↗ [Linux network-namespace](../../../../Network%20Virtualization%20%28NV%29/📌%20NV%20Implementations/Virtual%20Network%20Layer/Virtual%20Network%20%28vNetwork%29/Linux%20network-namespace.md)



## Intro
> 🔗 https://en.wikipedia.org/wiki/Virtual_routing_and_forwarding

In IP-based computer networks, virtual routing and forwarding (VRF) is a technology that allows multiple instances of a routing table to co-exist within the same router at the same time. One or more logical or physical interfaces may have a VRF and these VRFs do not share routes. Therefore, the packets are only forwarded between interfaces on the same VRF. VRFs are the TCP/IP layer 3 equivalent of a VLAN. Because the routing instances are independent, the same or overlapping IP addresses can be used without conflicting with each other. Network functionality is improved because network paths can be segmented without requiring multiple routers



## Ref
