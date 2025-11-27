# simulation-of-str-topologynetwork
## AIM:
    To simulate a network with Topology, using Cisco Packet Tracer and to verify the connectivity between computer using ICMP.

## EQUIPMENTS REQUIRED:

    Desktop computer Cisco Packet Tracer 5.0 Software.

## IP ASSIGNMENT:

|NAME	|IP ADDRESS|	SUBNET MASK	|NETWORK ID	|NETWORK CLASS|
|-----|----------|-------------|-----------|-------------|
|PC0	|192.168.1.10	|255.255.255.0|	192.168.1.1|	Class C|
PC1	  |192.168.1.30	 |255.255.255.0|192.168.1.1|	Class C|
PC2|	192.168.1.20 |255.255.255.0|	192.168.1.1|	Class C|
PC3|	192.168.2.20|	255.255.255.0	|192.168.1.2|	Class C|
PC4	|192.168.2.30|	255.255.255.0	|192.168.1.2|	Class C|
PC5	|192.168.2.10	|255.255.255.0	|192.168.1.2	|Class C|
## PROCEDURE:
~~~
STEP 1: Open a Packet Tracer Software. 
STEP 2: Drag a 2950 Switch from tool bar and drop it in work area. 
STEP 3: Drag a PC Terminal from tool bar and drop it in work area. 
STEP 4: Repeat the Step:3 for four terminals. 
STEP 5: Select Copper straight-through cable from tool bar and connect each PC Terminal with 
2950 switch in different ports. 
STEP 6: Click on the PC Terminal, Select the fast Ethernet Interface from configuration table 
and set IP address and Subnet mask. 
STEP 7: Repeat the Step:6 for all the PC Terminals. 
STEP 8: click on the PC Terminal and Select Terminal from the Desktop tab to verify the 
connectivity between the PC Terminals using Ping Command. 
STEP 9: Select “add simple PDU” from tool bar and place it in source and destination PC 
Terminals to verify the connectivity
~~~
## NETWORK DIAGRAM:

<img width="1586" height="797" alt="image" src="https://github.com/user-attachments/assets/0d60ca8f-12ba-47f6-ba4f-cc4603d17b7b" />

## BASIC NETWORKING COMMANDS

~~~~

IP Configuration Details: 
(i) ipconfig Command(windows OS) (or) ifconfig command(Linux OS) Syntax: 
C:\> ipconfig 
(ii) ipconfig/all Command: 
Syntax: 
C:\> ipconfig /all Testing 
Connectivity: 
(i) Self Ping Command: 
Syntax: 
c:\> ping <ipaddress> Example: 
C:\> ping 172.17.80.201 
C:\> ping 127.0.0.1 (ii) 
Ping to Destination 
Syntax: 
c:\> ping <destination-ipaddress> Example: 
C:\ping 172.17.80.1 
To Display IP to Physical address Translation Table and trace the route 
i) Arp Command Syntax: 
10  
C:\arp –a 
(ii) To trace the route Syntax: 
C:\tracert <ipaddress (or) specific address> Example: 
C:\tracert 172.17.80.1 
C:\tracert www.saveetha.ac.in
~~~~
## OUTPUT:

<img width="1097" height="650" alt="image" src="https://github.com/user-attachments/assets/7ba8c216-656c-41f3-910a-127feff5a5a9" />

## RESULT:

Thus the computers in same network are able to communicate with each other and the communication between them were verified.
