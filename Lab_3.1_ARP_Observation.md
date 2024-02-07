This weeks labs were about ARP packets but this specific lab focused on how to dissect an ARP packet captured ion Wireshark and when they are used. Below are some useful definition(s) and command(s) used in the lab:

ARP - Stands for Address Resolution Protocol and is used when finding the MAC addresses and host information for given IP addresses on a network. 

arp -d: Windows command that requires admin terminal to clear the entire ARP cache

for e in $(arp -a); do arp -d $e; - Command for clearing the arp cache on a Linux machine

This exercise was informative as I have never really worked with ARP packets as much as I have other concepts of networking. I did struggle with this lab when attempting to do it on my personal computer but that is an issues that I can resolve with some personal network configurations. Overall this was a relatively straightforward lab that I ended up completing most of in Canada which was interesting to observe the differences than when I completed this on the much better set up lab networks here. 