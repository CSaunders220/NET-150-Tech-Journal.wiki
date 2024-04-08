This lab was a continuation of the lab titled "VLANs in Packet Tracer" aka 11.1. In this lab we took the VLANs that we had set up in the previous lab for the three floor model in packet tracer and connected them into one virtual network so that they can communicate. We did this by implementing the "router on a stick" method. To do so, we had to change a couple of commands form the router so that there was no native in the encapsulation of the router so that they can communicate between VLANs. Below are the commands used to remove native form the router's settings for encapsulation:

- config t
- interface FastEthernet0/0.10
- no encapsulation dot1Q 10 native
- encapsulation dot1Q 10
- ip address 192.168.10.1 255.255.255.0

Overall, this was an interesting lab that demonstrated how to interconnect VLANs. For more information on setting up VLANs please see Lab 11.1 (VLANs in packet tracer part 1).