# Segmented-home-network-with-4-VLANs-router-on-a-stick-and-DHCP
Designed a segmented home network in Cisco Packet Tracer: a 2911 router and two 2960 switches with 4 VLANs (PCs, home Wi-Fi, guest Wi-Fi, CCTV), router-on-a-stick over 802.1Q trunks, DHCP for wireless, and a dedicated camera network. Verified with a 10-test plan and documented fixes, including one-way CDP from a native VLAN change.

Network topology

Goals
Give every wired and wireless device in the home network access
Separate desktop PCs, home Wi-Fi, guest Wi-Fi and security cameras into their own networks (VLANs)
Record three security cameras to a local storage server without loading the rest of the network
Prepare the network for access rules (ACLs) that will limit what guests and cameras can reach
Document and test the design so it can be reviewed and extended
Topology
Device	Model	Role
Home Router	Cisco 2911	Inter-VLAN routing (router-on-a-stick), DHCP server, gateway for every VLAN
Desktop Switch	Cisco 2960-24TT	Connects the desktop PCs, printer and both wireless access points
Camera Switch	Cisco 2960-24TT	Connects the three cameras and the storage server
Home Wi-Fi AP	AccessPoint-PT	Wireless network for household phones and laptop
Guest Wi-Fi AP	AccessPoint-PT	Separate wireless network for guests and the smart TV
Camera Storage Server	Server-PT	Records the camera footage (acts as NVR)
Webcams ×3	Webcam (IoT)	Front, living room and rear cameras
Desktop PCs ×3	PC-PT	Home-Administrator-PC, PC1, PC2
Home Printer	Printer-PT	Shared network printer
Wireless clients	Smartphones, laptop, smart TV	Home and guest Wi-Fi users
Internet	Cloud-PT	Represents the ISP
Router connections
Router port	Connects to	Link type	VLANs carried
G0/0	Camera Switch	802.1Q trunk	40
G0/1	Desktop Switch	802.1Q trunk	10, 20, 30
G0/2	Cloud (Internet)	Routed port	—

Each switch has its own trunk to the router, so camera recording traffic never shares a link with the desktop and wireless traffic.

VLAN and IP Addressing Plan
VLAN	Name	Devices	Subnet	Gateway	Addressing
10	Desktop PCs	Admin PC, PC1, PC2, printer	192.168.10.0/24	192.168.10.1	Static
20	Guest Wi-Fi	Guest phone, smart TV	192.168.20.0/24	192.168.20.1	DHCP
30	Home Wi-Fi	Phones, laptop	192.168.30.0/24	192.168.30.1	DHCP
40	Cameras	3 webcams, storage server	192.168.40.0/24	192.168.40.1	Static
999	Native	None (unused on purpose)	—	—	—
Static addresses
Device	IP Address
Home-Administrator-PC	TODO
PC1	TODO
PC2	TODO
Home Printer	TODO
Camera Storage Server	TODO
House-Front-Camera	TODO
Living-Room-Camera	TODO
House-Rear-Camera	TODO

All static devices use a /24 mask (255.255.255.0) and their VLAN's .1 address as the default gateway.

Design Decisions

Separate VLANs by purpose. PCs, household Wi-Fi, guest Wi-Fi and cameras each get their own VLAN and subnet. This keeps broadcast traffic contained and creates clear boundaries where access rules (ACLs) can be applied later, for example to stop guests from reaching the cameras.

Router-on-a-stick with one trunk per switch. The router splits each physical port into subinterfaces, one per VLAN, using 802.1Q tagging. Giving each switch its own router port keeps camera traffic and household traffic on separate links.

Cameras and storage server on the same switch. Recording traffic goes from each camera to the server through the camera switch only and never has to cross the router.

Unused native VLAN (999) on trunks. Untagged traffic on a trunk belongs to the native VLAN. Moving it from the default VLAN 1 to an empty VLAN protects against VLAN-hopping attacks.

Static addresses for wired devices, DHCP for wireless. Desktop PCs, the printer, cameras and the storage server have fixed addresses so they are always reachable at the same place. Phones, the laptop, guests and the TV come and go, so they receive addresses automatically from DHCP pools on the router.

Two separate wireless networks. Each access point has its own SSID and sits in its own VLAN, so guests are kept apart from household devices.

Testing

All 10 tests passed. Full results with screenshots: docs/test-results.pdf.

#	Test	How	Result
1	Router gateways are up	show ip interface brief on the router	Pass
2	Ports are in the right VLANs	show vlan brief on each switch	Pass
3	Trunks work, native VLAN 999	show interfaces trunk on each switch	Pass
4	DHCP works on Home and Guest Wi-Fi	ipconfig on a home and a guest device	Pass
5	Static devices are set correctly	Device Config tabs	Pass
6	Every VLAN reaches its gateway	Ping .1 from each VLAN	Pass
7	Recording path works	Simple PDU, camera → storage server	Pass
8	Routing across VLANs	PC1 → laptop (VLAN 10 → 30)	Pass
9	Routing across switches	Admin PC → storage server, plus tracert	Pass
10	Configs survive a restart	write memory, save, reopen, repeat test 6	Pass
Problems Encountered and Fixes

1. Cameras were isolated from the network (v1). The camera switch was first connected with a console cable, which only manages a device and carries no network traffic. Fix: Replaced it with a straight-through Ethernet cable.

2. No device was storing the video (v1). Fix: Added a Server-PT as a dedicated camera storage server.

3. Wireless devices labeled "via WAN" (v1). WAN is the internet side of the router; Wi-Fi clients connect over the WLAN. Fix: Corrected the label.

4. Mixing up "static IP" and "DHCP reservation" (v1). A static IP is set on the device and must sit outside the DHCP pool. A DHCP reservation is set on the router, which always hands that device the same address. Fix: Used the correct term for each device, and moved to static addresses for wired devices in v2.

5. The router could not see its neighbors with CDP (v2). After setting native VLAN 999 on the trunks, show cdp neighbors on the switches listed the router, but the router listed neither switch. Cisco switches send CDP on VLAN 1; once VLAN 1 is no longer native, those messages are tagged VLAN 1, and the router has no subinterface for VLAN 1, so it ignores them. The router's own CDP messages go out untagged, which is why the switches could still see it. Decision: Kept native VLAN 999 for security and used show cdp neighbors on the switches to verify the connections. Network traffic is unaffected.

Version History
Version	Changes
v1	Flat network (192.168.0.0/24) with a home router, two switches, DHCP reservations and a CCTV storage server
v2	Cisco 2911 router and 2960 switches; four VLANs with router-on-a-stick; native VLAN 999; separate home and guest Wi-Fi; 10-step test plan
Skills Demonstrated
Network design and documentation for a home / small office
VLANs, 802.1Q trunking and native VLAN security
Inter-VLAN routing with router-on-a-stick (subinterfaces)
IP addressing and subnetting (/24 per VLAN)
DHCP pools, static addressing, and the difference between static IPs and DHCP reservations
Wired and wireless (WLAN) networking with separate guest access
Cisco IOS CLI configuration and verification commands
Structured testing and troubleshooting
Future Improvements (v3)
ACLs: guests get internet access only; only the Admin PC can reach the cameras and storage server
NAT so every VLAN can reach the internet
Device hardening: SSH instead of Telnet, enable secret, and shut down unused switch ports
Management VLAN for remote switch administration
Wi-Fi security: WPA2 passphrases on both access points
Files
File	Description
home-network-vlan.pkt	Packet Tracer project file
configs/router.txt	Router running configuration
configs/desktop-switch.txt	Desktop switch running configuration
configs/camera-switch.txt	Camera switch running configuration
images/	Topology diagram and key screenshots
docs/test-results.pdf	Completed test results with screenshots
