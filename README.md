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

Protocol	Full Form	Purpose
HTTP	HyperText Transfer Protocol	Transfers web pages
HTTPS	HyperText Transfer Protocol Secure	Secure web browsing
FTP	File Transfer Protocol	Transfers files
SMTP	Simple Mail Transfer Protocol	Sends emails
POP3	Post Office Protocol Version 3	Receives emails
IMAP	Internet Message Access Protocol	Accesses emails from a server
DNS	Domain Name System	Converts domain names to IP addresses
DHCP	Dynamic Host Configuration Protocol	Assigns IP addresses automatically
TCP	Transmission Control Protocol	Ensures reliable data delivery
IP	Internet Protocol	Routes data packets to the correct destination

Like that it collects the basic information and sends to the presentation layer


Presentation Layer :
In this layer there are mainly three process that are 
1. Data Translation (it convert the given data which is in the one format to another common format so that other computers can understand correctly)
2. Data Compression
3. Data Encryption (to encrypt the data there is some protocols that is TLS and SSL


Session Layer :

Establishes a communication session between two devices.
Maintains the session while data is being exchanged.
Synchronizes communication to keep data organized and support recovery after interruptions.
Terminates the session when communication is complete.
Manages multiple simultaneous sessions without mixing their data.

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


Network Layer : (It works logically also there is the important process that is routing)

Transport layer sends the data to the network layer It is send by only segment wise also in that this layer will add the source IP address and the destination IP address and that is called packet (packet holds the segment ID,Source port, destination port source IP address,Destination IP address) for the each segment it creates the packet 

 In next step it checks the Subnet Mask
 if the Network ID was same there is no problem or if the network id is different then the routing process will be appear and the data will send through the router for this there is a protocols that is (“RIP,EIGRP,OSPF”) this protocol decides the routing speed ( like it checks the shorts path, high speed path and it is according to the protocol )

Data Link layer :
 
There is two main process that :
	1. It fills the MAC address
	2. Error checking
In this layer the data will be come from the network layer in the form of packet and in that packet this layer add the MAC address  

For the error checking it use the FCS all the information are stored in the form of Frame  

Physical Layer ( In this layer there is the actual data transmission will be process)

After all the process the data will transmit to this layer and in this layer it will convert the data into the bit for transmission or else it convert it into some other way according to there receiver 





Network IP:


{
 This rule applies to normal subnets (such as /24, /25, /26, etc.). There are a few special cases, such as /31 networks, where both addresses can be used for point-to-point links, but for your networking course and most practical LANs, remember this simple rule:
First IP = Network Address (cannot be assigned) Last IP = Broadcast Address (cannot be assigned) Middle IPs = Usable host addresses (can be assigned to devices)
}
It is the unique identifying number which is assign to the device to communicate over the network to share the information 
 
* Version(IP 4 IP6)
* Structure
* Range (0-255)
* Size
* Subnet (IT is use to find which part is network id and which part is host id)
* Class

The is the two version that is IP v4 and IP v6
IP v4:

	it was developed in 1 jan 1983 it is the most commonly used version till now . IP v4 address are 32-bit number and it is it expressed in the 4 octets in dotted decimal 
	IPv4, this pool is 32-bits (232) in size and contains 4,294,967,296 IPv4 addresses. 
pool :

		Ip v4pool is the group of IP addresses that use to assign the address dynamically or statically to the device on the network and it is more efficient 
	Not every IP address in the IPv4 or IPv6 pool can be assigned to the machines and devices used to access the Internet. Some IP addresses have been reserved for other uses, such as for use in private networks. 


CIDR (Classless Inter-Domain Routing) notation. (“IN THE NETWORK OBLIQUE or SOLIDUS MEANS FORWARD SLASH”)
		it is way which is use to represent the size of the IP example 192.168.1.0/24 after the slash it tells about the bits that is used by the network portion

Types of the Ip address by the Operation Method
		1.Unicast : a single sender sends the data to the single receiver

		2.Boardcast : a single sender sends the data to all the devices on the local network . It is only available in the IP v4 not in the IP v6 instead of this the IP v6 uses the multicast

		3.Mulitcast : a single sender sends data to the group of addresses it is use to send the data through the intermediate router

		4.Anycast : sender sends the data to the logically closest devices in the network . It is same as the multicast and broadcast it is use to send the data to the device which is logically connected to it.

Type of the IP address by the classes

127.0.0.0 to 127.255.255.255 cannot be used and is reserved for loopback and diagnostic functions. 

Class	Address Range	Detail	Network / Host Part	Default Subnet Mask
Class A	1.0.0.1 – 126.255.255.254	Supports 16 million hosts on each of 127 networks	N.H.H.H	255.0.0.0
Class B	128.1.0.1 – 191.255.255.254	Supports 65,000 hosts on each of 16,000 networks	N.N.H.H	255.255.0.0
Class C	192.0.1.1 – 223.255.254.254	Supports 254 hosts on each of 2Million networks	N.N.N.H	255.255.255.0
Class D	224.0.0.0 – 239.255.255.255	Reserved for multicast groups		
Class E	240.0.0.0 – 254.255.255.254	Reserved for future use & R&D purposes		

Private IP Address :

It is the IP address which is given by the router and it cannot access by the Network and it can be accessible only by the local network on that range only and also in the router these is two IP 
1. Gateway
2. Public IP
The information first send through the Private IP to the router and then it sends to the Destination Ip with the help of the Public IP and for this process there is the protocol to use that is DHCP and using the NAT the router convert the Private IP to the Public IP

Class	Private IP Range
Class A	10.0.0.0 – 10.255.255.255
Class B	172.16.0.0 – 172.31.255.255
Class C	192.168.0.0 – 192.168.255.255
In the most of the Home wifi router uses there class C because the number of the host will be less ..






 




