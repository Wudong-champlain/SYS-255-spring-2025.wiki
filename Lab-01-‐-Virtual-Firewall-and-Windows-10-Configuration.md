For this lab we set up the firewall and give internet connection to our workstation, these are the steps i did-
1. in the vcenter make sure for the firewall is connected to both the wan and lan, then when you power on the firewall make sure WAN-em0 and LAn-em1, and double check that the mac address is the same. To chech the mac address on firewall i need to go to option 1, the rest of the step is listed here: 
-Do not configure VLANs now
-The WAN interface name should be changed to em0
-The LAN interface name should be changed to em1
-If prompted for an optional interface, just select <ENTER>
-If successful, your interfaces should look like this: WAN-em0 LAN-em1

2. Now i need to set the ip address for the firewall to do it i followed these step, 
WAN- I first select option 2 then i work on WAN first so i did 1 and when it ask for my IP address i put in 10.0.17.106 (the one i was assign with), the Do not use DHCP for the WAN IPv4 address, and i using a 24 bit subnet,  mask, For the WAN, your upstream gateway is 10.0.17.2, i also Use the gateway as your IPv4 name server as well, I will not be using IPv6, respond no when asked about DHCP. also when it asked When asked about HTTP for the GUI, respond no. That all for WAN
LAN- Select 2 then pick 2 again for LAN, We are not using DHCP, my LAN IP Address is 10.0.5.2., using a 24 bit subnet mask, i dont have an upstream LAN gateway, and it no to everything else after that. 

3. Next i need to go to WKS and change the hostname Open File Explorer, Right-click on “This PC”, Click “Properties”, Click on “Change Settings” ,Click “Change” next to “To rename this computer…”

4. Next i made a new local adm by going to "lusrmgr.msc" and add a new user, and in the member of i give ti adm power

5. In the new local adm account i change the network for 1p 4, to 10.0.5.100, 255.255.255.0 , 10.0.5.2 for DNS server i did 10.0.5.2

6. I went into google and go to pfsense and chang emy host name to fw1-wu, Domain: wu.local
Primary DNS: 8.8.8.8
Secondary DNS: 1.1.1.1
System Wizard:  Configure WAN Interface
RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"

7. "On wks01, research how to use the tracert command against champlain.edu with a maximum of three hops.  This command should illustrate how packets are being routed from your private LAN to your WAN Provide a screenshot showing your tracert command and hops 1-3. (1 points)" 

Command i used was "tracert -h 3 champlain.edu"

Problem that i went into- Didnt apply the setting in pfsense


-