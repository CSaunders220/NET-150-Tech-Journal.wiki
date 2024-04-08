This lab was quite interesting as it covered the idea of creating a VLAN on a network as to segment the network based on a criteria that you, as the system admin, decides. In this lab's example, it was segmented based on their division of the company (Engineering, marketing, or accounting) but also by the floor of the fake building they were on. Below are the steps that we used for creating a VLAN on a network.

- Go in to the switch that you wish to create the VLAN on and go to the VLAN database tab (In CLI this is the config page)
- Enter the VLAN number and the VLAN name that you wish to create. (In CLI enter vlan #; name "" too set the VLAN number and the name of the VLAN)
- Enter the switch's configuration for the port that the workstation you want on the VLAN is connected to. 
- In the config page for that port, select "Access" form the dropdown menu in packet tracer (or in the CLI go to the config-if page and type in switchport mode access)
- In the VLAN dropdown set the VLAN that you want the workstation to have access to to the created VLAN. (In CLI the command is "switchport access vlan #")
- The workstation should now be able to ping other computers that are networked to the same VLAN. 

It is important for a VLAN that it has a trunk port. On the switch use the port that is connected to the router (or will be connected) and select trunk from the dropdown menu in the port's configuration page. Then, set the dropdown on the right to the VLAN range that you wish for the port to serve as a trunk for. Then connect the switch to the router and this will serve as a trunk port. More on the next steps for the networking of the trunk port and the VLAN setup can eb found in the Lab: 11.2 page.