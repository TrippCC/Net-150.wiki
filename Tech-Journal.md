# Class Lab 1-1
## Setting up a windows 10 VM
### How to change VM adapter from NAT to Bridged
On the top of your VMware Workstation Window, there is a tab titled “VM”
Click “VM” and go to “Settings”
Select the Network Adapter setting and change the network connection from NAT to Bridged.
### How to turn off Windows Firewall
Go to the search bar of your vm and search for Windows Firewall. On the left of the firewall options window there should be an option to Turn Windows Firewall On or Off
Select OFF for both Private and Public Network Settings. 
### Part 1
ipconfig - command to find the IPv4 Address, Subnet Mask, and Default Gateway.
##
ipconfig /all - command to find the Physical Address and DNS Servers.
##
ping - command to test your connection to another device.
### Part 2
tracert - command that reports how each router between your work station an the ip address you give it
nslookup - command reports the domain name
# Class Lab 2-1
### Assign IP to eth0 (wired) on Raspberry Pi
Right click on wifi symbol in top right corner of the screen
go to network preferences
select eth0 from the drop down menu
enter IP address
ip addr - command that reports the wlan eth0 IP addresses
# Class lab 2-2
### Finding the Source and Destination MAC addresses
Click on the pack you are interested in 
The MAC address can be found in the white back below the list of packages
#Class Lab 3-1
### How to open an Admin Command Prompt
Press the windows button
type "cmd"
right click on the cmd icon and press "run as admin"
netsh interface ip delete arpcache - command will delete any saved ARP results
#Class Lab 4-1
## Packet Tracer Tips
### How to make copies of an item fast
hold ctrl while selecting the item place the item while still holding ctrl and when you place the item another should be able to be placed.
### Trouble shooting connectivity
if you find that your devices are not connecting to each other, make sure you are using the right cables and that the ports are turned on.
if you want to see the configuration for each device you can hover your mouse of the device.
# Class Lab 4-2 
## Tips for Packet Tracer
arp -a - command reports the arp table
## Show MAC address table
Click on the switch and the select CLI. This is the Command Line Interface. You need to get to the root CLI prompt which looks like Switch#
If the prompt looks like: Switch>, then type enable to enter admin mode
If the prompt looks like  Switch (config)# type exit to get back to the basic mode for admin
Then type show mac-address-table
# Class Lab 4-3
### Traffic analysis in Packet Tracer
Go into "Simulation Mode" in Packet Tracer (stopwatch on lower right)
From Laptop - open up "Web Browser" on Laptop Desktop
Enter the IP address of server and hit "go"
Use Capture/Forward to send to packets hop-by-hop
Continue until you see HTTP Packets in the Simulation Panel
Review Packet Details of a HTTP Packet in the Simulation Panel
### Saving router config
Go back to Real-Time mode (clock)
From Router: Config Tab: Save NVRAM
From Router: Got to "Physical Tab" and use power button to turn off router. 
Power back on by clicking the button again
Use Fast Forward button to get links back
Check router to make sure Interface IP's are still there
# Class Lab 5-1
### Troubleshooting device connectivity
make sure the ports of the device are on and the cables you are using are correct(use straight-through for like devices and cross-over cable for non like devices
# Class Lab 6-2
### Configuring interfaces and Assigning IP's
2^x = # of subnets
IP address need to be unique to each device.
# Class Lab 9-1
### Configuring Static Routes w/ Console
"Routes" tell routers how to reach other networks.  They don't need to include a lot of information - just the network address, subnet mask, and which of it's interfaces to send out of.
1. to configure a static route you need to go to the router
2. Click CLI, type "enable", and then "config terminal"
3. Ip route 192.168.30.0 (Network Address) 255.255.255.0 (Subnet Mask) 10.10.20.2 (Next Hop)
# Class Lab 10-1
### Configuring RIPv2 on packet tracer

1.Go to CLI on desired router

2.From "config" mode type:
                 1.router rip

3.This will now put you in "router config mode"

4.Then specify the version with:

                 1.version 2

5.And then specify the networks directly connected to Router 2

                 1.network 192.168.30.0

                 2.network 10.10.20.0
# Class Lab 11-1
### Configuring VLAN's on a Switch
For VLAN's to be configured they need a specific number, other than 1, and a name
In packet tracer:
1. Go to your desired switch>config>VLAN database
2. Give your new VLAN a number and a name
3. Click add
4. Configure which FastEthernet ports are going to be part of which VLAN (aka engineering will be on port 1) 
5. If you plan to connect switches, then configure a GigabitEthernet
6. Change it to trunk and add the desired VLANs that you want to be able to communicate through it.
7. Repeat steps 1-3 for all switches in the network








