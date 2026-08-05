OSI Model 
Reference :  (https://www.geeksforgeeks.org/computer-networks/open-systems-interconnection-model-osi/)
(Open System Interconnection Model)

It tell about how the data is transmit from one device to another device

There are 7 layers :
7.Application
6.Presentation
5.Session
4.Transport
3.Network
2.Data link
1.Physical

When the data is send the process is from 7 - 1 also when the data is receive the process is from 1 - 7

Application Layer

(DNS it is use to find the IP address from the host name and it is one of the protocol in the Application Layer)

In the Application layer it decide  about what protocol to be done such as

Protocol	Full Form	                			 	 	  Purpose
HTTP	HyperText Transfer Protocol 					Transfers web pages
HTTPS	HyperText Transfer Protocol Secure				Secure web browsing
FTP		File Transfer Protocol							Transfers files
SMTP	Simple Mail Transfer Protocol					Sends emails
POP3	Post Office Protocol Version 3					Receives emails
IMAP	Internet Message Access Protocol				Accesses emails from a server
DNS		Domain Name System								Converts domain names to IP addresses
DHCP	Dynamic Host Configuration Protocol	Assigns     IP addresses automatically
TCP		Transmission Control Protocol				    Ensures reliable data delivery
IP		Internet Protocol						Routes data packets to the correct destination

Like that it collects the basic information and sends to the presentation layer

The Hacker's Perspective: This is the playground for web application attacks. When an attacker performs SQL Injection, Cross-Site Scripting (XSS), or exploits a vulnerable API, they are operating entirely at Layer 7. If the application code is poorly written, the attacker can manipulate the Layer 7 protocols to steal data or execute commands.



Presentation Layer :
In this layer there are mainly three process that are 
1. Data Translation (it convert the given data which is in the one format to another common format so that other computers can understand correctly)
2. Data Compression
3. Data Encryption (to encrypt the data there is some protocols that is TLS and SSL

The Defender's Perspective: When you see a padlock icon in your browser, you are looking at Layer 6 in action. Protocols like SSL/TLS operate here to encrypt your web traffic. If a defender captures network traffic and it looks like unreadable gibberish, it’s because Layer 6 did its job and encrypted the payload.



Session Layer :

Establishes a communication session between two devices.
Maintains the session while data is being exchanged.
Synchronizes communication to keep data organized and support recovery after interruptions.
Terminates the session when communication is complete.
Manages multiple simultaneous sessions without mixing their data.

Attackers love the Session layer. In a Session Hijacking attack, the attacker doesn't need to steal your password. Instead, they steal your "session token" (a digital ID badge passed back and forth at Layer 5). If they can intercept that token, they can impersonate you to the server without ever knowing your actual credentials.



Transport Layer :

It is use to separate the data into segments (in segments it mainly tell tells about the segment ID,Source port number,Destination port number)

[note “the port number is based on the network service “]

In this layer there are two types of protocols that is TCP and UDP

TCP (Transmission Control Protocol)
(It creates the communication between the sender and the receiver also this is based on the reliablity also it will give the acknowledgement message)
1. TCP first establishes a connection.
2. It divides the file into smaller pieces called segments.
3. It sends each segment one by one.
4. The receiver acknowledges (ACK) each segment.
5. If a segment is lost, TCP sends it again.
6. After all segments are received, TCP closes the connection.

UDP (User Datagram Protocol)
(It will not create the communication it is connectionless it is use to send the data quickly and it will not bother about the data is reserved or not)

The Hacker's Perspective: This is the layer of Port Scanning. When you run Nmap to see what services are running on a target, you are knocking on Layer 4 ports. Furthermore, stateful firewalls operate at Layer 4, deciding whether to allow or block traffic based on the port number and the state of the TCP connection.



Network Layer : (It works logically also there is the important process that is routing)

Transport layer sends the data to the network layer It is send by only segment wise also in that this layer will add the source IP address and the destination IP address and that is called packet (packet holds the segment ID,Source port, destination port source IP address,Destination IP address) for the each segment it creates the packet 

 In next step it checks the Subnet Mask
 if the Network ID was same there is no problem or if the network id is different then the routing process will be appear and the data will send through the router for this there is a protocols that is (“RIP,EIGRP,OSPF”) this protocol decides the routing speed ( like it checks the shorts path, high speed path and it is according to the protocol )

The Hacker's Perspective: Layer 3 is the realm of IP manipulation. Attackers use IP Spoofing to forge the source IP address of a packet, hiding their identity or launching DDoS attacks. Defenders use Layer 3 Access Control Lists (ACLs) on routers to block malicious IP addresses from entering the network.



Data Link layer :
 
There is two main process that :
	1. It fills the MAC address - for this ARP protocol used 
	2. Error checking
In this layer the data will be come from the network layer in the form of packet and in that packet this layer add the MAC address  

For the error checking it use the FCS all the information are stored in the form of Frame  

The Hacker's Perspective: Layer 2 is incredibly trusting, which makes it a goldmine for local network attacks. In an ARP Spoofing attack, a hacker on the same Wi-Fi sends fake Layer 2 messages, tricking the router into sending all the victim's traffic to the hacker's laptop instead. It is the classic Man-in-the-Middle (MITM) attack.



Physical Layer ( In this layer there is the actual data transmission will be process)

After all the process the data will transmit to this layer and in this layer it will convert the data into the bit for transmission or else it convert it into some other way according to there receiver 

Layer 1 takes the Frames from Layer 2 and converts them into raw electrical voltages, light pulses, or radio frequencies—collectively known as Bits (1s and 0s)—and transmits them across the physical medium.

The Defender's Perspective: It sounds basic, but Layer 1 issues cause 50% of all network downtime. A bad cable, a loose connection, or physical interference can bring down a million-dollar network. From a security standpoint, Layer 1 is about physical security: locking down server rooms, preventing rogue Wi-Fi access points, and ensuring no one can physically tap into your fiber optic lines.



 






Network Devices:
It is use to connect the hardware devices which are in the same network.

 Switches :
It is use to connect the device within the local areas and it will uses only the MAC address in the frame and then it is used in the layer 2 and layer 3 also using switch we can communicate only within the local area only for the internet it was not applicable and then MAC address uses only for local area and IP will used for the internet

It will filter and forward the data using the physical hardware switch that is ASICs(Application-Specific Integrated Circuits) and the switch haves the RAM in that large portion  is use to stores the frames and then it is use to connect the device with the help of that data and in another  section is use to MAC address table (it contains the list of the Mac addresses which is connected)

Switch haves the two ports that are 
1. Access Port
2. Trunk Port
Access port means in the switch it have many ports in that ports if we connect the router and any other device it provide one MAC address or IP address and that port is known as Access port and Trunk Port means if we connect the another switch in any of one port and that port is called trunk port

Router :
 It is use to connect the device within the local area and it also use to communicate with the internet . It uses the IP address to communicate with the internet and then in the router we can use the broadcast concept also . It will use the IP address Protocols to find the fastest path to communicate also it use to maintain the routing table for making the decision 

1. Network:

- Interconnected devices communicate and share data with each other.

1. Hub:(layer 1)(raw bits)
- It just broadcasts the data with connected device in the local network.
- It does not store any address and has no storage.

1. Switch:(layer 2)(frames)
- It sends data to the destination via MAC address within the local network.
- It stores the MAC address in the CAM(Content Addressable Memory) table.
- When pinged another device via IP address it sends arp(Address Resolution Protocol) request.
- arp request is send to connected devices and the specific IP device returns a direct message and the MAC address is stored.

1. Router:(layer 3)(packets)
- It works by logical addressing(IPs).
- Used to connect different networks.



1. OSI:
layer-7: Application layer(data)
HTTP - Hypertext Transfer Protocol
HTTPS - Hypertext Transfer Protocol Secure
FTP - File Transfer Protocol
TFTP - Trival File Transfer Protocol
DNS - Domain Name System
SMTP - Simple Mail Transfer Protocol
IMAP - Internet Message Access Protocol
DHCP - Dynamic Host Configuration Protocol
SNMP - Simple Network Management Protocol



Protocols:

Layer-7: Application layer

- HTTP/HTTPS: Allows web browsing securely.
- FTP: Transfer files between local computer and remote server.
- TFTP: Simple, lightweight protocol to transfer files between network devices.
- SMTP/IMAP: Handles sending and retrieving emails.
- DNS: Translates domains into IP adresses.
- DHCP: Automatically assigns IP addresses, subnet masks, and default gateways to devices.
- SNMP: Used to monitor, manage and configure network devices like routers, etc.

layer-6: Presentation layer(data)
SSL - Secure Sockets Layer
TLS - Transport Layer Security
SSH - Secure Shell(Secure Socket Shell)

Protocols:

- SSL/TLS: Secure web traffic by encrypting data before transmission.
- SSH: Provides secure, encrypted remote access to computer systems.

layer-5: Session layer(data)

NetBIOS - Network Basic Input/Output System
RPC - Remote Procedure Call
PPTP - Point-to-Point Tunneling Protocol
PAP - Password Authentication Protocol
Protocols:

- NetBIOS: Provides services(sessions) for applications on different computers to communicate over a local area network(LAN).
- RPC: Allows a program on one computer to execute code on a different computer without the programmer needing to explicitly code the network details.
- PPTP: An older method used to create secure Virtual Private Network (VPN) tunnels over the internet.
- PAP: A simple, plain-text routing protocol used to validate user credentials before letting them access a network.

layer-4: Transport layer(segment/datagrams)
TCP - Transmission Control Protocol
UDP - User Datagram Protocol
Protocols:

- TCP: TCP is a reliable transmission as if any packages is failed to deliver then it resends the certain package.
- UDP: UDP just transmits the data after the connection but doesn't bother whether the reciever got all packages.

layer-3: Network layer(packets)
OSPF - Open Shortest Path First
BGP - Border Gateway Protocol
RIP - Routing Information Protocol
ICMP - Internet Control Message Protocol
IGMP - Internet Group Management Protocol
Protocols:

- IPv4: Uses 32 bit addresses to route data packets.
- IPv6: Uses 128 bit addresses to provide unique id addresses and replace IPv4.
- OSPF: Finds the fastest path within a single corporate or campus network.
- BGP: Manages data routing between different internet service providers across the global internet.
- RIP: Old simpler protocol that counts the number of routers to find a path.
- ICMP: Sends error messages and operational data used by ping command.
- IPsec: Secures IP communications by encrypting and authenticating data packets.
- IGMP: Instead of unicast or broadcast, the network layer uses IGMP to send just one stream of data that only goes to the devices that explicitly asked for it.(multicast)

layer-2: Data link layer(frames)
PPP - Point-to-Point Protocol
HDLC - High-Level Data Link Control
ARP - Address Resolution Protocol
STP - Spanning Tree Protocol
L2TP - Layer 2 Tunneling Protocol
Protocols:

- Ethernet(IEEE 802.3): Used to transmit data frames for wired local area networks(LANs).
- Wi-Fi(IEEE 802.11): Used to transmit data frames over radio waves.
- PPP: Used to establish a direct connection between two nodes.
- HDLC: A synchronous, bit-oriented protocol used to transmit data over point-to-point leased lines in WANs.
- ARP: Translates known layer 3 IP address into a local layer 2 MAC address.
- STP: A management protocol that prevents network killing broadcast loops.
- L2TP: Used by ISPs and VPNs to tunnel and support virtual private network connections.

layer-1: Physical layer(bits)
DSL - Digital Subscriber Line
USB - Universal Serial Bus
SONET/SDH - Synchronous Optical Networking
OTN - Optical Transport Network
Standards:

- Wi-Fi Physical Layer: Handles radio frequency modulation to send bits through the air.
- Bluetooth Physical Layer: Uses short-range radio frequencies.
- Cellular Physical Layer: Manages advanced radio wave modulation techniques for mobile tower connections.
- Ethernet Physical Layer: Copper twisted-pair cables.
- Fiber Optic Standards:
- DSL: Uses traditional telephone copper lines to transmit high frequency digital data.
- USB: Defines peripheral device connections.
- SONET/SDH: Standard for high-speed laser data transmission over long-distance fiber-optic networks.
- OTN: Modern framework used by internet providers to route massive amounts of data over fiber globally.


- Network based on geography:

    1. Personal Area Network(PAN):
        1. A small scale network designed to connect devices within in a range of 10 meters. 
        2. It enables communication and resources sharing between personal devices such as smartphones, laptops, printers, headphones and tablets.
        3. It is widely used in homes and offices for its flexibility, portability and low cost.
        4. Types of PAN:
            1. Wireless PAN(WPAN): Uses technologies like Bluetooth, ZigBee, Infrared(IrDA) and Ultra-Wideband for cable-free communications.
            2. Wired PAN: Uses USB or FireWire cables for direct device-to-device connections.
            3. Body Area Network(BAN): Devices specifically for human body and wearable space.  Uses Bluetooth or Zigbee.
            4. Offline PAN: Local network connecting personal devices within a short radius without external network.  Uses Bluetooth and physical USB cables.
            5. Home Office PAN: Personal network localized to a specific room for business or remote work tasks.  Uses a combination of local Wi-Fi, Ethernet cables and Bluetooth devices.


    2. Local Area Network(LAN)
        1. This connects computers and devices within a limited area such as a home, office or building.
        2. LAN consists of cables, access points and switches that enable devices to connect to internal servers and web servers.
        3. The primary technology used are Ethernet(wired connections) and Wi-Fi(wireless connections).
        4. Types of LAN:
            1. Client/Server LAN: Multiple devices(clients) are connected to a main server. The server controls network traffic, device access and file storage.
            2. Peer-to-Peer LAN: A network where all connected computers share equal rights, responsibilities, and data access without a central controller.  Each user decides which files to share to rest of the network.


    3. Campus Area Network(CAN):
        1. This connects multiple LANs within a campus or a group of nearby buildings.
        2. Network administrator take care of the security of the campus network by limiting access, monitoring and tracking.
        3. Utilizes Ethernet and fiber optics


    4. Metropolitan Area Network(MAN):
        1. This connects multiple networks within a city range.
        2. Wired MANs used optical fibers and wireless MANs use radio frequencies for communication.
        3. MAN is made of hybrid topology.


    5. Wide Area Network(WAN):
        1. This network covers large geographical area consisting of multiple networks.
- Network based on by access and use:



    1. Private Network(Private IP):
        1. A private network is secured and isolated from the public internet, allowing only authorized devices and apps to connect and exchange data with one another. 
        2. Private networks are often used by business to create local area networks, which offer secure access to network resources within a defined geographic location.
        3. Specific reserved ranges like 10.x.x.x , 172.16.x.x - 172.31.x.x and 192.168.x.x
        4. Utilizes NAT in router to access the internet.


    2. Public Network(Public IP):
        1. The public Internet is a globally interconnected system of computer networks that is open and accessible to anyone with an internet service provider (ISP) and a connected device.
        2. It relies on globally unique, public IP addresses to route traffic seamlessly across the world.


    3. VPN Network:
        1. A Virtual Private Network (VPN) creates a secure, encrypted connection called a "tunnel" over a public network (like the internet). 
        2. It allows remote devices or separate offices to securely access private network resources as if they were physically connected to the same local infrastructure.
        3. Work Flow:
            1. Encapsulation: The VPN software takes a data packet, wraps it inside another packet, and encrypts the contents.
            2. **Tunneling**: This encrypted packet travels securely through the public internet, hiding the data from hackers, ISPs, and eavesdroppers.
            3. **Decryption**: The VPN gateway at the destination receives the packet, decrypts it, and routes it to the internal private network.
    
    4. Types of VPNs:
            1. Remote Access VPN: Connects individual users to a private network. An employee uses a VPN client app on their laptop to securely access company files from home.
            2. Site-to-Site VPN:  Connects entire networks together. It permanently links a branch office network to the main corporate headquarters network over the public internet.
            3. Client-based VPN: software installed on a device.
            4. Clientless/SSL VPN: accessed through a browser without installing dedicated software, often used for accessing specific web apps securely
       
        5. Protocols:
            1. **OpenVPN:** Open-source, highly configurable, uses SSL/TLS, considered very secure, slightly slower due to overhead.
            2. **WireGuard:** Newer, much leaner codebase  faster, uses modern cryptography.
            3. IPsec/IKEv2: Common in enterprise and mobile — good at reconnecting when networks switch.
            4. L2TP/IPsec: Older, L2TP handles tunneling, IPsec handles encryption — considered weaker/legacy now.
            5. PPTP: Very old, fast but cryptographically broken — avoid.
      
      6. Key Components:
            1. Protocols: OpenVPN(highly secure) , WireGuard(modern and fast) and IPsec(Standard site-to-site setups).
            2. Authentication: Verifies user identify before granting network entry, using passwords, digital certificates and Multi-Factor Authentication(MFA).

-1. Network:
    - Interconnected devices communicate with each other to share data and resources.
    - Network consists of:
        1. Nodes:
            1. Devices like printer, computer, server, mobiles, routers and switches.
            2. Nodes can be end devices or intermediary devices.
        2. Links:
            1. Channel used to transmit data from one node to other node.
            2. Links can be physical or virtual.
            3. Point-to-Point link, Broadcast link and Multipoint link.
        3. Protocols:
            1. Set of rules to transmit, format, acknowledge and receive in a network.
            2. Network protocols operates in layers as illustrated by OSI model or TCP/IP.
   

 - Computer network architecture:
        1. Client-Server model:
            1. Centralized Control: Nodes acts as server or client where server monitors the client.
            2. Request-Response Mechanism: Client initiates communication by sending a request, the server listens and provides the requested service or resource.
            3.  Scalability: Servers can process multiple requests simultaneously.

        2. Peer-to-Peer model:
            1. Decentralized architecture: Operates without a central server where any node in a network can act either as server or client.
            2. Fault Tolerance: P2P networks are resilient to node failure because of the absence of a central server.
            3. Scalability: P2P networks can operate smoothly with large number of nodes without the need for centralized server.
            4. Resource Sharing: P2P network nodes can share files, data and resources directly with each other.
    - Network based on geography:
        1. Personal Area Network(PAN):
            1. A small scale network designed to connect devices within in a range of 10 meters. 
            2. It enables communication and resources sharing between personal devices such as smartphones, laptops, printers, headphones and tablets.
            3. It is widely used in homes and offices for its flexibility, portability and low cost.
            4. Types of PAN:
                1. Wireless PAN(WPAN): Uses technologies like Bluetooth, ZigBee, Infrared(IrDA) and Ultra-Wideband for cable-free communications.
                2. Wired PAN: Uses USB or FireWire cables for direct device-to-device connections.
                3. Body Area Network(BAN): Devices specifically for human body and wearable space.  Uses Bluetooth or Zigbee.
                4. Offline PAN: Local network connecting personal devices within a short radius without external network.  Uses Bluetooth and physical USB cables.
                5. Home Office PAN: Personal network localized to a specific room for business or remote work tasks.  Uses a combination of local Wi-Fi, Ethernet cables and Bluetooth devices.

        2. Local Area Network(LAN)
            1. This connects computers and devices within a limited area such as a home, office or building.
            2. LAN consists of cables, access points and switches that enable devices to connect to internal servers and web servers.
            3. The primary technology used are Ethernet(wired connections) and Wi-Fi(wireless connections).

            4. Types of LAN:
                1. Client/Server LAN: Multiple devices(clients) are connected to a main server. The server controls network traffic, device access and file storage.

                2. Peer-to-Peer LAN: A network where all connected computers share equal rights, responsibilities, and data access without a central controller.  Each user decides which files to share to rest of the network.

        3. Campus Area Network(CAN):
            1. This connects multiple LANs within a campus or a group of nearby buildings.
            2. Network administrator take care of the security of the campus network by limiting access, monitoring and tracking.
            3. Utilizes Ethernet and fiber optic
s
        4. Metropolitan Area Network(MAN):
            1. This connects multiple networks within a city range.
            2. Wired MANs used optical fibers and wireless MANs use radio frequencies for communication.
            3. MAN is made of hybrid topology.

        5. Wide Area Network(WAN):
            1. This network covers large geographical area consisting of multiple networks.
    - Network based on by access and use:

        1. Private Network(Private IP):
            1. A private network is secured and isolated from the public internet, allowing only authorised devices and apps to connect and exchange data with one another. 
            2. Private networks are often used by business to create local area networks, which offer secure access to network resources within a defined geographic location.
            3. Specific reserved ranges like 10.x.x.x , 172.16.x.x - 172.31.x.x and 192.168.x.x
            4. Utilizes NAT in router to access the internet.

        2. Public Network(Public IP):
            1. The public Internet is **a globally interconnected system of computer networks that is open and accessible to anyone with an internet service provider (ISP) and a connected device**.
            2. It relies on globally unique, public IP addresses to route traffic seamlessly across the world.

        3. VPN Network:
            1. A Virtual Private Network (VPN) **creates a secure, encrypted connection—often called a "tunnel"—over a public network** (like the internet). 
            2. It allows remote devices or separate offices to securely access private network resources as if they were physically connected to the same local infrastructure.
            3. Work Flow:
                1. Encapsulation: The VPN software takes a data packet, wraps it inside another packet, and encrypts the contents.
                2. **Tunneling**: This encrypted packet travels securely through the public internet, hiding the data from hackers, ISPs, and eavesdroppers.
                3. **Decryption**: The VPN gateway at the destination receives the packet, decrypts it, and routes it to the internal private network.
            4. Types of VPNs:
                1. Remote Access VPN: Connects individual users to a private network. An employee uses a VPN client app on their laptop to securely access company files from home.
                2. Site-to-Site VPN:  Connects entire networks together. It permanently links a branch office network to the main corporate headquarters network over the public internet.
                3. Client-based VPN: software installed on a device.
                4. Clientless/SSL VPN: accessed through a browser without installing dedicated software, often used for accessing specific web apps securely
            5. 
2. Network Devices:

    - Allows devices to connect and make communication and interaction between other devices in a network
    - Layer 1(Physical layer):
        1. Hub:
            1. It just broadcasts the incoming data to all connected device in the local network.
            2. It does not store any address and has no storage.
            3. Data is send in raw bits.
            4. The transmission mode is half-duplex.
            5. Types of Hubs:
                1. Active Hub: They have a power supply for regenerating and amplifying the weak signals from a port and broadcasts it to all other ports.
                2. Passive Hub: They do not regenerate or amplify the weak signals it simply connects different devices.
                3. Intelligent Hub: Transformed from a traditional hub by integration of SNMP(Simple Network Management Protocol) it contains MIB(Management Information Base).  It alerts administrators during excessive collisions.

        2. Repeater:
            1. It regenerates signals to extend the range of a network.
            2. It receives a weak signal, amplifies it and retransmits it. 
            3. Types of Repeater:
                1. Wired Repeater: Physical cables like fiber optics or ethernet(copper).  Extremely stable with zero interference from walls or weather.
                2. Wireless Repeaters: Radio waves to transmit.  Captures wireless signals through antenna, regenerates them and rebroadcasts them.
                3. Analog Repeaters: Amplifies both the data signal and background noise along the way.
                4. Digital Repeaters: Reads the incoming degraded 1s and 0s, strips away the noise and creates a brand-new, clean digital signal from scratch.  If signal is too degraded the data is completely lost.

        3. Modem(Modulator-Demodulator)
            1. This bridges the gap between digital computer data and analog signals, allowing devices to connect to internet via telephone, cable or fiber lines.
            2. It takes the digital packets from router and converts to analog signals and sends to the ISP via cables.
            3. Modulation(sending) - digital to analog, Demodulation(receiving) - analog to digital.
            4. Types of Modem:
                1. Fiber Modems: It connects to fiber-optic cables and translates digital electrical pulses from router into digital light pulses.  ONT(Optical Network Terminal) - have processing power and ports to handle one home’s network.  ONU(Optical Network Unit) - can run separate ethernet cables or copper wires to routers of 24 or 48 different homes.
                2. Cable Modems: It connects to television coaxial cables.  It send data over radio frequencies.  Highly common in urban areas where cable TV infrastructure already exists.
                3. Cellular Modems(4G LTE/5G): It uses SIM(Subscriber Identity Module) which verifies subscription and the cellular modem converts the digital data into radio waves to connect to cellular towers.
                4. DSL Modems(Digital Subscriber Line): It connects to standard copper telephone lines.  It uses frequencies that are higher than human speech, allowing you to use the internet and landline phone at the same time.  Used in rural areas where fiber or cable has not been laid.
                5. Dial-Up Modems: It connects over standard telephone line.  It completely takes up the line and cannot make a voice call and  surf the internet at the same time.


    - Layer 2(Data Link layer):
        1. Switch:
            1. It connects devices within a LAN and works by MAC address and operates in full-duplex mode.
            2. It sends data only to specific port where the destination device is connected.
            3. It stores the MAC address of the devices that sends and receive data in the switch in CAM(Content Addressable Memory) table.
            4. When the CAM table is full the switch acts like a hub broadcasting to all other devices which can be sniffed by attacker.
            5. Types of Switches:
                1. Unmanaged Switch: Device with zero configuration. They build their MAC address tables automatically and cannot be modified.
                2. Managed Switch: Fully customizable units.  They allow network administrators to configure security, monitor traffic and optimize speed via command line or web dashboard.
                3. Smart Switch: They offer simple managed features(VLANs) through a simple web interface, but lack advanced enterprise tools.
                4. Layer 2 switch: They forward data packets strictly based on MAC addresses and physical switch ports.
                5. Layer 3 switch: Switches that can read IP addresses and handle internal routing, blending features of a switch and a router.
                6. PoE(Power over Ethernet) Switch: These units send both internet data and electrical power down the same Ethernet cable.  Used to power devices without a power outlet nearby.

        2. Bridge:
            1. Bridge is used to connect devices just like switch but has less ports than switch.
            2. It is powered by software and slow and operate in half-duplex mode.
            3. It stores the MAC address of the source and destination in a MAC table.
            4. Types of Bridge:
                1. Local Bridges: Connect two local network segments that are in the same room or building physically plugged using Ethernet cables.
                2. Remote Bridges: Connect two distant networks in a long-distance leased telephone line or a wireless microwave link.
                3. Transparent Bridges: These are completely invisible to the computers on the network but intercepts data, builds MAC address table and forwards packets.
                4. Source-Route Bridges: Does not make routing decisions the sender computer must calculate the exact path to the destination and bake the route into the data frame, the bridge just reads the pre-made map and passes it along.
                5. Translational Bridges: A hybrid bridge used to connect two completely different network architectures.  It can translate the formatting of data frames on the fly so that the different networks can talk to each other.
                6. Linux/Virtual Bridges: Software based bridges inside the modern computer os.  They are used to link a physical computer’s network card to the internet cards of the Virtual Machines(VMs) running inside it, allowing the VMs to get their own IP addresses on home network.

        3. Access Point(AP):
            1. Device that allows Wi-Fi enabled devices such as laptops and smartphones to connect to a wired network.
            2. Acts as a bridge between wired Ethernet and wireless Wi-Fi devices.  AP only provides Wi-Fi signal and it does not route traffic or assign IP addresses.
            3. Types of AP:
                1. Standalone/Desktop APs: Small, consumer-grade boxes that sit on a desk or shelf. Ideal for small offices or single-floor homes.
                2. Ceiling-Mounted APs: Designed to mounted high up on walls or ceilings.  This placement provides maximum coverage while minimizing physical obstructions.
                3. In-Wall APs: Compact units that offers Ethernet switch ports at the bottom for wired devices.
                4. Outdoor APs: Industrial-grade devices housed in waterproof, dust-resistant shells. Suitable for open-air long distance broadcasting and have specialized antennas to handle extreme heat and freezing temperatures.
                5. Fat/Autonomous Access Points: Every single AP operates independently and must configure its Wi-Fi name, password and security settings separately.
                6. Thin/Controller-Based Access Points: Has no configuration but plug into a central physical or cloud based Wireless LAN Controller(WLC).  The controller pushes settings to hundreds of APs simultaneously.
                7. Fit Access Points: Handles data encryption locally but still take their overall network policies and Wi-Fi configurations from a centralized management dashboard.
                8. Root Access Points: Any AP that is physically connected to the main network infrastructure via a wired Ethernet cable.
                9. Mesh Access Points: Instead of using wires, these APs connect to each other wirelessly across a house or building to pass data packets  along to the closest wired Root AP.


    - Layer 3(Network layer):
        1. Router:
            1. It is used to connect multiple networks and manage routing using IP addresses.
            2. It maintains a Routing Table to store IPs and make decision based on it.
            3. IP Address Management: Uses DHCP(Dynamic Host Configuration Protocol) server to automatically assign unique local IP addresses to every devices in the network using DORA(Discover, Offer, Request, Acknowledge).
            4. Network Address Translation(NAT): It takes all the private traffic from a network and bundles it under a single Public IP address so that the outside internet can communicate back to the local network.
            5. Security(Firewall): It protects the network by inspecting incoming internet traffic and blocking unauthorized access requests.
            6. Types of routers:
                1. Wireless Home Routers: Common consumer box that merges a router, a network switch and access point into a single device.  Also runs a DHCP server and operates a basic firewall.
                2. Core Routers: Giant, expensive and industrial-grade routing systems.  Their sole purpose is to forward massive TBs of data packets across cities, states cables at lightning-fast speeds.
                3. Edge Routers: Connects company’s internal local network to external network like the internet or public WAN.  It handles critical security tasks, manages traffic filtering and use advanced routing protocols to talk directly to ISP.
                4. Distribution Routers: Receives data from Edge Routers and distribute it across different internal departments.  They route traffic between separate internal networks.
                5. Virtual Routers: Software application running inside a virtual machine that performs the exact same packet-routing functions.  It allows cloud networks to scale up dynamically without requiring physical cable installations.

        2. Brouter(Bridging Router):
            1. hybrid device that combines both the features of bridge and a router into a single piece.
            2. It is designed to handle multiple network protocols efficiently by working at layer 2 and layer 3 simultaneously.
            3. It routes known protocols like router and bridges unknown protocols to their MAC address.
            4. Types of brouters:
                1. Hardware-Based Routers: Designed to quickly pass non-routable traffic across MAC addresses while sending IP traffic to an internal routing processor.
                2. Software-Based Brouters: Modern enterprise router use software configurations top act as a brouter on specific interfaces.
                3. Transparent Brouters: Learns MAC address automatically by listening to traffic and building an internal address table.  They forward packets seamlessly without the sender knowing the brouter is there. 
                4. Source-Route Brouters: Instead of figuring out where to send the packet, the sender must bake the exact path inside the data packet itself.  The brouter simply reads the instructions and passes the packet along.
                5. Static Brouters: Network administrator manually programs fixed rules into the device.  It does not make dynamic adjustments based on the incoming traffic.
                6. Dynamic Brouters: The device automatically analyzes incoming traffic.  If it recognize protocol it stores in routing table and routes it.  Otherwise it automatically falls back to bridging mode.

    - Layer 4-7:
        1. Gateway:
            1. Used to connect networks with different configuration and protocols, also known as protocol converter.
            2. Types of Gateway:
                1. Protocol Gateway: Translates communication languages between networks using different protocols.
                2. Cloud Storage Gateway: Connects local physical storage to remote cloud servers.
                3. API Gateway: Manages traffic into an application.  It handles authentication, rate limits and directs requests to correct internal service.
                4. IoT Gateway: Gathers data from smart devices, sensors and wearables.  It translates low-power wireless signals into standard internet protocols.
                5. Web Application Firewall Gateway(WAF): Filters web traffic to protect applications.  It stops external attacks like SQL injection and cross-site scripting.
                6. VoIP Gateway: Converts traditional analog telephone signals into digital data packets.  This allows standard phones to make internet calls.
                7. Unidirectional Gateway: Allows data to flow in only one direction.  It is used in high-security facilities like power plants to let data out while blocking external entry.
                8. Bidirectional Gateway: Allows data to flow in both ways.  It allows users to send and receive data.
      
         2. Firewall:
            1. It is a network security device that monitors and filters incoming and outgoing traffic based on organization’s previously established security policies.
            2. Traffic Filtering: Checks data packets against security rules to either allow or block them.
            3. Access Control: Prevents unauthorized external users from accessing private network resources.
            4. Threat Prevention: Stops malicious software, hacking attempts and unauthorized data transmissions.
            5. Types of Firewall:
                1. Packet Filtering: Inspects individual data packets’ source and destination IP addresses, ports and protocols.
                2. Stateful Inspection: Tracks the state of active network connections to ensure incoming traffic matches a safe, requested outgoing session.
                3. Proxy/Application-Level: Acts as an intermediary between systems inspecting the actual data payload at the application layer to block hidden threats.
                4. Next-Generation Firewall: Combines standard firewall features with advanced capabilities like deep packet inspection, encrypted traffic scanning and intrusion prevention.

VPN Protocols:

1. **OpenVPN:**
    - ****Open-source, ability to bypass firewalls, SSL/TLS encapsulation, Uses TCP or UDP protocols for different network performance needs.
    - strong encryption and configurability, not support natively by most OS.
2. **WireGuard:** 
    - known for simplicity and high speed.  It works by assigning static IP to VPN clients and manages traffic through cryptographic keys
    - IP inspection, Key Matching, Encryption, Transmission, Decryption, Spoof Check and Validation for handling outbound and inbound traffic.
    - lightweight and can run on embedded systems, static IP address raises privacy concerns.
    - uses only UDP.
3. IPsec: 
    - support secure communication over Internet Protocol (IP) networks through authentication and encryption.
    - Transport mode encrypts only the message within the data packet, while Tunnel mode encrypts the entire data packet.
    - the Authentication Header (AH) and Encapsulating Security Payload (ESP), provide data origin authentication and an anti-replay service.
    - AH - data not encrypted , rejects or old or duplicate packets, cryptographic hash covers parts of IP packet to prove sender’s identity and data was not changed in transit.
    - ESP -
4. L2TP/IPsec: Older, L2TP handles tunneling, IPsec handles encryption — considered weaker/legacy now.
5. PPTP(Point to Point Tunneling Protocol): Very old, fast but cryptographically broken — avoid.
6. SSTP(Secure Socket Tunneling Protocol)
7. Layer 2 Tunneling Protocol(L2TP)
8. SoftEther

Encapsulation 
 

It is use to adding the additional information(Headers)  to the OSI or TCP/IP layer  like in the transport layer usually divides the data into chunks adding the Source and destination port and sequence order and transmit that chunks is transmit through the TCP  means these chunks called as Segments or these chunks are transmit through the UDP means it is called as Datagrams and it transmit to the Network layer in that layer adding the Source and the destination IP address and this information called as Packet and then these packet is transmit to the Data link layer and in that adding the source and the destination MAC address and this information called as Frame so adding this information is called as Encapsulation 

PDU(Protocol Data unit)

So the encapsulated data is called in the different names when it travels in the different layers and that names are called as PDU


VPN : 

It is the tool that use to encrypt the data , hides the real IP and it create the virtual tunnel to connect the device and the internet 
In first it use to encrypt the data and then it create the virtual tunnel to communicate  the device and the internet 

Work Flow :

1. Device will ON the VPN and generate the data and the data will be encrypted by the VPN and then the data will sends to the VPN server
2. The VPN server hides the original IP and server itself provide the IP dynamically and then the data will transmit to the internet 


Client Server Model 

It act like the nodes which is request the the information and the server will provide the information  if the server is failed then the hole process is failed (one to more)


Peer to Peer 

It act like that all the nodes which have the information and they will share the data if one device is fail then there is no issue (more to more)




1. Network:
LAN(Local Area Network) - Intranet - Private
WAN(Wide Area Network) - Internet + ISP - Public
2. Network Architecture:
- Client-Server Model
- Peer-to-Peer (P2P) Model
1. Tunneling or Encapsulation Evasion:
- Each layer accepts the payload from the layer above it blindly.

1. PDU(Protocol Data Units):
- Application layer - data
- Transport layer - segments or datagrams
- Internet layer - packets
- Network Access layer - Frames and bits

1. MAC Address:
- 48 bit colon separated value - 24 bit OUI and 24 bit NIC specific
OUI(Organizationally Unique Identifier) - identify manufacturer
NIC(Network Interface Card) - Unique serial number

1. ARP protocol - Layer 2:(Address Resolution Protocol)
- bridges gap between layer 3 IP and layer two MAC addresses.
- ARP Request - Broadcast, ARP Reply - Unicast, ARP Cache - Stores data
Exploit:
ARP Poisoning or ARP Spoofing - MITM attack - Sending fake ARP Reply to the victim.
Prevention:
To defend ARP Spoofing - use DAI(Dynamic ARP Inspector) on switch to prevent MITM(Man-In-The-Middle) - matches MAC address from the port to which ARP Request is send.



1. IPv4 - 32 bit doted decimals - Eg: 192.168.1.10 - each section can contain 8 bit of 1s or 0s.
- Each part can be from 0 to 255
- Network Portion - part that describes specific network
- Host Portion - part that describes the specific host device

1. Subnetting:(Divide and Conquer)
- The process of dividing large network into manageable and secure subnets.
- Subnetting allows segmentation which makes the attacker within a network "blast radius"
- Subnet Mask - acts as a filter - Eg: 255.255.255.0 where 255 represents Network Portion and 0 represents
Host Portion
- For a device to talk to other device within the same network does not require router while communicating external network requires the router's default gateway


- CIDR(Classless Inter-Domain Routing) - shorthand of counts of 1s in a subnet's network portion -
Eg: 192.168.1.0/24 means the network part is composed of 24 1s and remaining 8 bits can be used for host part.

1. Public IP:
- globally unique - routable on Open internet - leased from ISP or cloud provider.

1. Private IP:
- Reserved for internal use - not routable on public internet - cannot access public website directly.
- 10.0.0.0 to 10.255.255.255 - Massive enterprise networks
- 172.16.0.0 to 172.31.255.255 - Medium sized networks
- 192.168.0.0 to 192.168.255.255 - Home routers and small offices


1. NAT(Network Address Translation):
- router has public IP and end user has private IP
- when end user want to access public internet it uses private IP by router
1. IPv6 - 64 bit hexadecimal separated by colons
Difference:
- No Broadcast < Multicast and Anycast
- Simplified Header - fast routing process
- SLAAC(Stateless Address Autoconfiguration) - devices itself generate IPv6 based on router's prefix and MAC address.
Exploit:
- IPv6 Tunneling - Firewall haven't configured to inspect IPv6 - encapsulate IPv4 inside IPv6

1. ICMP(Internet Control Message Protocol):
- caries control, diagnostic and error messages
- Destination unreachable(Type 3) - when not available in routing table or blocked by local firewall
- Time Exceeded(Type 11) - IP packets whose TTL(Time to Live) reduces by 1 for every hop(when reaches next router) when it reaches 0 it sends this ICMP message.

1. Ping - measure RTT(Round Trip Time) - gives latency of the network
- uses Echo request(Type 8) and Echo Reply(Type 0)
- Request Timed out - server is offline or firewall hide server existence when pinged

1. Traceroute - maps all router till the target server
- abuses TTL and ICMP Time exceeded error and is not blocked by firewall as ICMP is used for diagnostics.
- First send packet with TTL of 1 then the ICMP is created and send back to client then the IP of the router is mapped and sends packet incremented TTL - Finally when destination reached sends ICMP Port Unreachable

Weaponizing ICMP:
- ICMP Reconnaissance - Performing "ping sweep" which sends echo requests to every IPs in subnets and narrows down target by reply.
- ICMP Tunneling - In compromised machine "ptunnel" to encapsulate malicious code within ICMP echo request which received by external server and extracts the code and returns output in ICMP echo reply.
- ICMP Flood - Overwhelm a target by sending a massive ICMP echo requests and waste the target system's CPU and bandwidth to generate echo reply freezing the system.
1. Ports - 16 bit numbers from 0 to 65535 - used for routing data internally.
- Port Multiplexing - single IP can make multiple conversation
- 0 - 1023 Standard system services, 1024 - 49151 Specific applications, 49152 - 65535 Ephemeral ports
1. TCP/IP - 3-Way Handshake(SYN,SYN-ACK,ACK) - Sequencing, Acknowledgements and Retransmissions
- "Stateful Firewalls" - keeps track of ACK that is it sent from the same SYN requested device
1. UDP - no handshakes, no acknowledgements and no sequencing
- unreliable but fast than TCP/IP
Exploit:
- UDP Reflection/Amplification Attack - flooding UDP requests to take down websites via DDOS(Distributed Denial of Service).

1. HTTP - stateless, Request-Response protocol, plain text
Client Request:
- GET - Retrieves data from server
- POST - Sends data to update or create a resource
- PUT - Replaces an entire resource in server
- DELETE - Removes a resource from server
- OPTIONS - Asks the server which HTTP methods are allowed for specific URL
- HEAD - Identical to GET only return the header not body
Server's Reply:
- 2XX(Success) - 200 OK = successful, 201 Created = new resource created successfully
- 3XX(Redirection) - 301 Moved Permanently = Resource has new URL, 302 Found = Temporary Redirect
- 4XX(Client Error) - 400 Bad Request = The server couldn't understand your request, 401 Unauthorized = Authentication is required, 403 Forbidden = Authenticated but don't have access permission to access the resources, 404 Not Found = Resource doesn't exist.
- 5XX(Server Error) - 500 Internal Server = Server crashed when processing your request, 502 Bad Gateway = Invalid Response from the backend, 503 Service Unavailable = Server is overload or under maintenance
Exploit:
- If the server's access controls is misconfigured, attackers use Burp Suite to change GET request to PUT request

1. HTTPS - TLS handshake before data is send, certificate verification and Encrypted Communication - all request and reply are encrypted
Exploit:
- SSL Stripping - If website supports HTTP and HTTPS attacker intercept the connection and downgrades to HTTP results in no padlock in victim browser.
Defender:
- HSTS(HTTP Strict Transport Security) - forces browser to HTTPS

1. FTP(File Transfer Protocol) - designed for uploading and downloading files between client and a server
- port 21 Control Channel(used to send commands), port 20 Data Channel(used to transfer files)
- uses plain text authentication, Plain text data and Two port complexity(nightmare to configure through firewall)
Exploit:
- FTP Credential Harvesting - attackers sniff plaintext credentials on network
Prevention:
- FTPS(FTP Secure) - FTP wrapped in TLS/SSL encryption

1. SMB(Server Message Block) - Windows File Sharing Protocol - works on port 445 over TCP and on port 139 over NetBIOS
- allows users to access files, printers and serial ports on remote computers
Exploit:
- Lateral Movement - When a single system is compromised in a network they use SMB to access shared folders, to login other machines moving laterally between network.
- EternalBlue and WannaCry - exploited SMBv1 enabled attackers to execute arbitrary code on unpatched Windows machine without credentials itself.
- NTLM Relay Attacks - Windows automatically sends the credentials in form of NTLM hashes to authenticate, attackers uses "Responder" to send that NTLM hashes to them and crack that hash offline.
Prevention:
- Disable SMBv1 use SMBv2 or SMBv3
- Block port 445 to public internet.
- Enable SMB Signaling - digitally signs every SMB packet to prevent MITM attacks
- Provide least privilege on shared folders

1. SMTP(Simple Mail Transfer Protocol) - push protocol
- port 25(Server-to-Server relay), port 587(Client-to-Server Submission with encryption), port 465(Legacy SMTPS)
Steps:
- Email sent to organization's STMP server - fetch reciptant domain - quires DNS for Mail Exchange(MX) records - relays the message to Google's SMTP server
Flaws:
- No built in mechanism to verify "From" address
- If the STMP server is misconfigured as open relay, it will accept and send mails from anyone on the internet leading to blacklist of the server.

1. POP3 (Post Office Protocol version 3)
- retrieves message to local and deletes in server.
- only the first accessed device does have the message.
- No sync exists - Port 110 (unencrypted) and port 995 (Encrypted via SSL/TLS)

1. IMAP (Internet Message Access Protocol)
- retrieves message to local and exists in server as read.
- multiple devices have the message by sync exists between devices
- Port 143 (unencrypted) , Port 993(encrypted via SSL/TLS)
Exploit:
- attackers uses Wireshark on local network to sniff on port 110 and 143
Prevention:
- can be prevented by forcing port 995 and 993 rather than 110 and 143

1. LDAP (Lightweight Directory Access Protocol)
directory service - database that stores and manage network users, devices and resources - In windows Active Directory(AD) database and LDAP is the language to communicate
- used to read and modify directory service - Port 389 (unencrypted) and port 636 (Encrypted via LDAPS)
- data is stored in hierarchical tree structure - folders = OUs(Organizational Units) - files = Objects(have unique name called Distinguished Name(DN))
Exploit:
- LDAP injection - hacker target AD with unsanitised user input to bypass authentication
- If machine compromised within corporation network, attackers query LDAP to perform LDAP enumeration to map entire organization without admin privileges.
- Attacker can extract complete list of usernames - password policies - organizational structure

1. Kerberos - Port 88 (TCP and UDP) - Authenticator
NTLM - older Windows Authentication protocol for active directory(AD), sends password hashes back and forth on the network to authenticate which can be intercepted and cracked.
- Kerberos is complex and highly secure protocol that relays on tickets and asymmetric cryptography.
Methods:
- AS-REQ/AS-REP: KDC(Key Distribution Centre) authenticates user using password hash. KDC verifies and issues TGT(Ticket Granting Ticket) which is encrypted with secret key known only by KDC.
- TGS-REQ/TGS-REP: If user needs specific service, they present the TGT, KDC validates and issues ST(Service Ticket) to that particular service.
- AP-REQ/AP-REP: User presents the Service Ticket to target server and the server decrypts, verifies user and grant access.
Exploit:
service accounts - service accounts in Access Directory is a non-human account created to run background applications, services or scripts.
- Kerberoasting - Every service has service accounts, when attacker request server ticket KDC generates ticket and encrypts it using NTLM password hash of the the service account, the attacker cracks it offline.
Prevention:
- service accounts must have complex, randomly generated passwords(25+ characters)




[1] OSI Model: (Open System Interconnections)

1. Application layer: (Layer 7)
- The layer at which the application can use network options.
- The data is passed to the Presentation layer.
1. Presentation layer: (Layer 6)
- The data is translated into a specific format, encryption, decryption and compression occurs at this layer.
1. Session layer: (Layer 5)
- This maintance the session between the two computers.
- The session created must be unique to communication which is this layer's role.
- If the connection failed it returns a error.
1. Transport layer: (Layer 4)
- It decides the transfer protocol of the data sent whether TCP or UDP.
- TCP is a reliable transmission as if any packages is failed to deliver then it resends the certain package.
- UDP just transmits the data after the connection but doesn't bother whether the reciever got all packages. Used in video calls.
- When the transfer protocol is selected the data is transferred to Network layer.
1. Network layer: (Layer 3)
- It utilizes the logical addressing IP address using which it finds the easiest route for data transfer.
- logical addressing are IPV4 and IPV6 format.
1. Data Link layer: (Layer 2)
- It focuses on the physical addressing (MAC address) which is burnt into the hardware that cannot be changed.
- The packages are received by the devices MAC address which is unique.
- This layer make sure the data is in suitable format for transmission and checks for corrupted data.
1. Physical layer: (Layer 1)
- The layer where the data transmission is through hardware of the computer.

[2] Encapsulation:

The process of wrapping layer specific information at the head and trail of the data travelling down the OSI layers.

1. At the application layer the raw data is sent.
2. At the transport layer the header contains the protocol used. The data at this layer is called the segments.
3. At the network layer the header contains the sender and receiver IPs. The data at network layer is called packets.
4. At the datalink layer it contains both header and trailer. It checks for data corruption and adds an extra security. The MAC address of source and destination is added. The data at the datalink layer is called frames.
5. At the physical layer the frames is converted to bits(electrical signals).

[3] TCP/IP Model: (Transmission Control Protocol/ Internet Protocol)
TCP is a reliable transmission as if any packages is failed to deliver then it resends the certain package.

1. Application layer:
- The application layer is the combination of application, presentation and session layer of the OSI model.
1. Transport layer:
- The transport layer determines the protocol used as in OSI model.
1. Internet layer:
- The internet layer is same as the network layer.
- It is responsible for routing, logical addressing, packetization and fragmentation.
1. Network Interface layer:
- The network interface layer is combination of both data link layer and physical layer.
- It controls MAC addressing to specific NIC(Network Interface Card) , Physical transmission and Error detection.
1. Three-Way Handsake:
- TCP is a connection based protocol in which the sender sends an syncronize bit(SYN) to the receiver. It requests the receiver for connection.
- The receiver sends SYN/ACK bit to sender when its accepts the connection request. It also contains the SYN bit by the sender.
- Then the sender sends an acknowledgement bit(ACK) to the receiver.
- After the three way handsake the data is sent safely between the connected devices.

[4] DNS(Domain Name System):
DNS maps the domain name with its server IP.

1. First looks for local DNS cache or "hosts file".
2. If not found requests recursive DNS server. The details of the recursive DNS server is located at the router or the computer. This server contains results of popular domains.
3. If no results found it passes request to root name server.
4. Then the root name server redirects the request to Top Level Domain(TLD) server.
5. The TLD server pass down the request to the Authoritative Name Server. Each domains are stored in the Authoritative Name Server somewhere.

[5] Commands:

1. ping command:
- ping is a command which is used to check whether a connection to remote computer is possible or not.
- Syntax: ping <target> [options]
1. traceroute command:
- It is used to trace the packets to the destination whatever route does the packets take to reach the destination.
- It utilizes ICMP(Internet Control Message Protocol) used to report connection issues and transmission errors.
- Syntax: traceroute <destination> [options]
1. whois lookup:
- It is used to find information about the domain registration.
- Syntax: whois <domain>
1. dig command:
- It is used to retrieve information from the name server.
- Syntax: dig <domain> @<dns-server-ip>




Protocols

Three types 
1. Wireless (WIFI, Bluetooth, NIC)
2. Routing (RIP, EIGRP, OSPF)    
3. Internet (TCP, UDP, HTTP,HTTPS,ARP)

Internet Protocol :
 HTTP(Hyper Text Transfer Protocol):

https://singhsourav206.medium.com/working-of-http-and-https-security-explained-e487d7e54775

It is the basic language the web browser  and the web server can communicate 

In the HTTP there is the set of methods that are :

GET  :
  * it is use to get the information of the web site from the the web server only in readable form 
POST :
  * it is use to send the information to the web server 
PUT :
  *it is use to replace the information totally that you already send to the web server
PATCH :
  *it is use to replace the specific information that you already send to the web server
DELETE :
  *it is use to remove the information on the web server that you send
HEAD 
   * it is use to retrieve only the meta data of the information from the web server
OPTION 
    *it is use to ask what are all the methads can be use  to access the specific url 
CONNECT,  TRACE 
Status Code : it is use to indicate the request has been successfully completed or not and for this there is the five class that are :
Informational response (100 - 199)
Succesfull response  (200 - 299)
Redirection message (300 - 399)
Client error responses (400 - 499)
Server error responses (500 - 599)

In the https it which have the SSL certrificate and it consists of 

* The Domain Name: (e.g., amazon.com)
* The Server's Public Key
* The Issuer: Who created this certificate? (e.g., DigiCert or Let's Encrypt)
* Expiration Date: (e.g., Valid from Jan 2026 to Apr 2026)
* The Digital Signature: An encrypted stamp created by the Certificate Authority (CA).

ISP(Internet Service Provider) :
 It is work like the mediatory and it is uses is , the device sends the informations like source IP, destination IP and data and it is use to request the ISP to connect 
It to the server and ISP will connect it to the destination IP 

Man In the Middle Attack : it means when the device use the http to share the data to the server then the attacker will come inbetween and they can also view the data who was in the same network 

In the usage of the http the data which sent by the client ISP and man in the middle attack can able to see the data which is not encrypted but the usage of the https the ISP can able to watch some information like source and destination IP address 




TLS (it is the newer version of the SSL protocol) (Layer 7 Protocols)

Cipher suites it consist of several set of cryptography instructions which is use to encrypt the network connection  and it consist of some algorithm that are :
* Key Exchange Algorithm: How client and server negotiate a shared secret key over an open network (e.g., ECDHE).
* Authentication Algorithm: How the server proves its identity via its SSL certificate (e.g., RSA or ECDSA).
* Bulk Encryption Algorithm: The fast symmetric cipher used to encrypt actual web traffic once the key is established (e.g., AES-128-GCM or ChaCha20-Poly1305).
* Data Integrity / Hashing Algorithm: Generates a hash signature to ensure no bytes were altered or corrupted in transit (e.g., SHA256).

Working flow :
Stage 1 :
In is the device is use to send the message to the server like “client hello” in that message it consist of the TLS version pool , cipher suites , client random  and the public key 

Stage 2 :
In is the server will be respond to the client like it sends the SSL certificate , supported version , 32 bytes server random and the public key to the device (client)

Stage 3 :
In this the client use to verify the SSL certificate with the help of the conforms the domain name, expire date , Validates  digital signature ,chain of trust against its pre-installed Root CAs

Stage 4 :
After all this process now the secret key should be created for the future communication for that it uses the algorithm that is Key Exchange Algorithm (ECDHE)
In that first the client and the server will create the private key for kept their secret safe and never to transmit and then it generate the corresponding public key from the private key and only this key will be exchange for their communication , both sides independently perform the same mathematical calculation and arrive at an identical value called the Pre-Master Secret . Once the public key are exchanged between each other then the pre master secret are never transmit over network 
Then after this pre master secret combines with the client and the server randoms and use to create the session key on both the client and the server. These session keys are symmetric keys, meaning the same key is used for both encryption and decryption. These keys are used only for the current session and are discarded when the connection ends, ensuring that every TLS session has unique encryption keys.

Stage 5 :
After the session keys have been successfully generated, the TLS handshake is almost complete. Before sending actual application data, both the client and the server exchange an encrypted Finished message. This message is encrypted using the newly generated session keys and confirms that both parties have successfully completed the handshake and derived the same encryption keys. If the Finished messages are verified successfully, both sides know that the handshake has not been modified or tampered with.
Once the Finished messages are exchanged, the secure communication channel is established. From this point onward, all application data, including HTTP requests, HTTP responses, cookies, login credentials, images, videos, and downloaded files, is passed to the TLS Record Layer. The Record Layer divides large amounts of data into smaller TLS records, encrypts each record using fast symmetric encryption algorithms such as AES-GCM or ChaCha20-Poly1305, optionally adds integrity protection, and then sends the encrypted records over the existing TCP connection. Because symmetric encryption is much faster than public-key cryptography, it is ideal for encrypting large amounts of data efficiently while maintaining confidentiality and integrity.


[TCP is use to create the connection between the client and the server but the TLS is use to secure that connection]

TCP - connection orientated protocol (Layer 5 Protocols)
(Transmission Control Protocol ) :

Reliability ( TCP ensure that send the segment to the destination it there is any error then it is retransmit)
Accuracy
Order  ( TCP is use to separate the huge data into the segments and then it will sends to the network layer in orderly )  

    It establishes the connection between the client and the server and then only it is use to transfer the data 
    TCT uses the checksum to detect the corrupted data if the error is found the it ask to retransmit the data
   If the data from the Clint is more then the TCP will control it and slow down the process 

1. SYN (Syncronize) : it is use to send the request for the connection
2. SYN + ACK : when the client sends the request in the server side the request has been accept by the server and then server will send the acknowledge to the client as well as sends the message ‘I am Ready’ and this process was done in this step 
3. ACK :Again  the client will send the acknowledgement to establish the connection stable
These three steps are called as TCP’s 3 Way Handshake after this connection are done proper then only the data can be transmit
 

UDP - connection less protocol (Layer 5 Protocols)
(User Datagram Protocol) :
Unreliable 
Faster ,Lightweight
Order is not guaranteed 
 
“Layer 2 protocols’

ARP - (Layer 2 Protocols)
(Address Resolution Protocol)
In this protocol is used to access the MAC address through the IP address in that local network and it also haves the ARP caches and it is use to stores the MAC address for the time consuming issues and if it want the MAC address then it can take from the cache memory and there is the timing for access it if timeout then it cannot be access in the cache . 
