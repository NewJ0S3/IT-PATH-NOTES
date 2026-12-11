# The Network Layer

## IP Address

### MAC Addressing and its Limitations

Nodes on a local area network (LAN) communicate using physical MAC addresses. MAC addressing works well on small scales but does not scale globally because MAC addresses are unique and unordered worldwide.

### Need for Network Layer and IP Addressing

MAC addresses cannot indicate the location of a device across different networks. Address Resolution Protocol (ARP) only works within a single network segment, highlighting the need for a broader addressing scheme.

### Introduction to IP and IP Datagram Structure

The network layer uses the Internet Protocol (IP) and IP addresses to enable communication across networks. The lesson aims to teach identification of IP  addresses, encapsulation of IP datagrams inside Ethernet frames, and understanding the fields of an IP datagram header.

### IP Address Structure

IP Addresses are 32-bit numbers divided into four octets, each represented in decimal form ranging from 0 to 255. The format used is called  dotted decimal notation, for example, 12.34.56.78 is valid, while 123.456.789.100 is invalid due to numbers exceeding 255.

### Hierarchical Distribution of IP Addresses

IP addresses are allocated in large block to organizations rather than being tied to hardware vendors. This hierarchical system simplifies routing, as router can direct packets to an organization’s network based on the first octet, such as IBM owning all IP´s starting with 9.

### Dynamic vs Static IP Addresses

IP addresses belong to networks, not individual devices; a device’s IP can change depending on the network it connects to.

Dynamic IP addresses are assigned automatically via DHCP, commonly used for client devices, while static IP addresses are manually configured and typically reserved for servers and network devices.

### IP Datagram Structure

An IP datagram consists of a header and a payload, with the header containing more detailed information than an Ethernet frame header. The header includes fields such as version (IPv4 or IPv6), header length, service type for quality of service (QoS), and total length of the datagram.

### Fragmentation and Identification

**Flag field** used to indicate if a datagram is allowed to be fragmented, or to indicate that the datagram has already been fragmented.

**Fragmentation** is the process of taking a single IP datagram and splitting it up into several smaller datagrams

The identification field group fragmented packets that belong to the same original message. Flags indicate whether fragmentation is allowed or if the datagram has been fragmented, and the fragmentation offset helps reassemble fragmented packets correctly.

### Routing and Protocol Information

**Time To Live field** is an 8-bit field that indicates how many router hops a datagram can traverse before it’s thrown away.

TTL field limits how many router hops a datagram can traverse to prevent endless loops. The protocol field specifies the transport layer protocol used, commonly TCP or UDP. The header checksum ensures integrity of the header data.

### Source, Destination, and Options

Source and destination IP addresses are 32 bits each in IPv4. Optional IP options and padding fields allow for special  characteristics and ensure proper header size.

**IP options field** is an optional field and is used to set special characteristics for datagrams primarily used for testing purposes.

### Encapsulation Concept

The IP datagram itself is encapsulated as the payload within an Ethernet frame. The payload of the IP datagram contains the entire TCP or UDP packet, illustrating the layered nature of networking protocols.

An IP address consists of two parts: the network ID and the host ID. For example, in the IP address 9.100.100.100, the first octet (9) is the network ID, and the remaining three octets are the host ID.

### Address Classes

There are three primary address classes: Class A, Class B, and Class C, which differ in how many octets are used for the network ID versus the host ID.

Class A uses the first octet for the network ID and the last three for hosts; Class B uses the first two octets for the network ID; Class uses the first three octets for the network ID.

### Address Class Identification and Size

The class of an IP address can be identified by the first bits or the decimal range of the first octet: Class A (0-127), Class B (128-191), Class C (192-223).

Class A networks support about 16 million hosts, Class B supports about 65,000, and Class C supports 256 hosts.

### Other Classes and Modern Usage

Class D addresses (224-239) are used for multicasting, and Class E addresses are reserved for experimental use. Although the class system is largely replaced by CIDR (Classless Inter-Domain Routing), understanding address classes remains important for networking fundamentals.

### Address Resolution Protocol (ARP) Purpose

ARP is used to find the hardware (MAC) address associated with a given IP address. It allows an IP datagram to be encapsulated inside an Ethernet frame by providing the destination MAC address.

### ARP Operation and ARP Table

Devices maintain a local ARP table mapping IP addresses to MAC addresses for quick reference. If the destination IP is not in the ARP table, the device sends a broadcast ARP request to all devices on the local network.

### ARP Response and Frame Delivery

The device with the matching IP address replies with its MAC address in an ARP response. The sender uses this MAC address to complete the Ethernet frame and sends the data. The ARP table is updated with this new mapping and entries expire after a short time to reflect network changes.

## Subnetting

### Subnetting and Network Addressing

Subnetting is the process of dividing a large network into smaller subnetworks (subnets) to manage and route traffic more efficiently. IP address classes (like Class A) help organize the global IP space into discrete networks, but a single Class A network can contain over 16 million IP address, which is too large for one router.

### Role of Routers and Gateway Routers

Core routers on the Internet route data to the appropriate network by looking at the network ID. Gateway routers serve as entry and exit points for individual networks or subnets, routing data within those smaller networks by looking at the host ID.

### Nee for Subneting

Because large networks contain too many devices for a single router to handle, subnetting breaks them into smaller, manageable subnets. Each subnet has its own gateway router, improving network organization and traffic management.

### Subnetting and IP Address Structure

Remember, an IP address is a 32-bit number divided into network ID, subnet ID, and host ID. Subnetting uses bits from the host ID portion to create subnet IDs, allowing finer division withing networks.

### Subnet Masks and Their Role

Subnet masks are 32-bit numbers with a sequence of one followed by zeros, indicating which bits represent the subnet ID. The mask helps routers determine which part of the IP address is the subnet ID and which part is the host ID.

### Examples and Notation

Example: IP 9.100.100.100 with subnet mask 255.255.255.0 means the last octet is for host IDs, allowing 256 addresses minus reserved ones. Subnet masks can be written is shorthand notation, e.g., /27 for 255.255.255.224, indicating 27 bits for network and subnet combined.

### Understanding Binary Numbers

Binary numbers use only two numerals, 0 and 1, unlike decimal numbers which use ten numerals (0-9). Counting and arithmetic in binary follow the same principles as decimal but with base 2 instead of base 10.

### Binary Arithmetic and Logic Operators

Binary addition has four basic cases:

0 + 0 = 0
0 + 1 = 1
1 + 0 = 1
1 + 1 = 10 (with a carry)

Logical operator OR and AND are used in computing, where 1 represents True and 0 represents False; OR returns True if either input is True, AND returns True only if both inputs are True.

### Application to Networking: Subnet Masks

Subnet masks use the AND operator to determine if an IP address is on the same network by comparing the network ID portions. By performing a binary AND between an IP address and its subnet mask, the network ID is obtained, which helps computers identify network membership.

### Address Classes and Subneting

Address classes (A, B, C) initially divided the global IP space but had fixed network sizes and inefficient routing table entries. Subnetting was introduced to improve organization but still couldn’t handle the growing internet’s needs effectively.

### Limitations of Traditional Subnetting

Class A networks had too few networks but many hosts; Class C networks had many networks but too few hosts. Businesses often used multiple Class C networks, causing routing tables to have many entries for networks routed to the same place.

### CIDR (Classless Inter-Domain Routing)

CIDR eliminates address classes and combines network ID and subnet ID into one using subnet masks.

CIDR notation (e.g., 9.100.100.100/24) allows flexible network sizes and reduces routing table entries by aggregating contiguous address blocks. It increases available host addresses by allowing networks to be sized arbitrarily, improving efficiency in IP address allocation and routing.

## Routing

**Router** is a network device that forwards traffic depending on the destination address of the traffic.

### Routing Fundamentals

Routing enables communication across million of interconnected networks by forwarding data based on destination IP addresses. A router connects at least two networks and uses a routing table to determine the best path for forwarding packets.

### How Routing Works

When a router receives a packet, it examines the destination IP, looks up the destination network in it routing table, and forwards the packet through the appropriate interface. The example shows a router connecting two networks, forwarding packets from one network to another by updating packet headers and MAC addresses.

### More Complex Routing Scenarios

Introducing a third network and a second router illustrates how packets can be forwarded across multiple routers to reach distant networks. Internet routing involves many routers connected in a mesh, providing multiple paths for packets to reach their destinations efficiently.

### Routing Table Basics

Routing tables are consulted by routers to determine where to send data packets based on their destination IP addresses. Early routers were simple computers with two network interfaces and manually updated routing tables; modern operating systems still use routing tables.

### Key Components of a Routing Table

Destination Network: Defines the remote network by network ID and netmask, helping the router identify which network an IP address belongs to.

Next Hop: The IP address of the next router to forward the data to, or indicates if the network is directly connected.

### Routing Decisions and Interfaces

Total Hops: Routers track the number of hops to a destination to choose the shortest and most efficient path, adapting to network changes.

Interface: Specifies which router interface to use for forwarding traffic to the destination network.

### Additional Notes

Routing tables can vary widely in size and complexity; core Internet routers may have millions of entries to process for each packet. The dynamic nature of routing ensures data is  delivered efficiently despite network changes like downed routers or congestion.

### Routing Protocols Overview

Routers use routing protocols to communicate and share information about network paths. These protocols are divided into interior gateway protocols (within a single autonomous system) and exterior gateway protocols (between different autonomous system).

### Interior Gateway Protocols

**Autonomous system** is a collection of networks that all fall under the control of a single network operator.

Interior gateway protocols operate within a single autonomous system, such as a large corporation or an ISP’s network. They are categorized into distance vector protocols and link state protocols.

### Distance Vector Protocols

Distance vector protocols send routing tables as lists of networks and hop counts to neighboring routers. Routers only know about their immediate neighbors, which can cause slower reactions to distant network changes.

### Link State Protocols

Link state protocols share detailed information about the state of each router’s links with all routers in the system. Each router builds a complete map of the network and uses algorithms to find the best paths, requiring more memory and processing power.

Advances in hardware have made link state protocols more common, replacing distance vector protocols in many cases.

### Exterior Gateway Protocols and  Autonomous Systems

EGPs enable communication between routers at the edges of different autonomous systems, which are collections of networks under separate administrative control. These protocols are essential for the internet’s operation, allowing core routers to forward traffic between autonomous systems.

### Role of IANA and Autonomous System Numbers (ASNs)

The Internet Assigned Number Authority (IANA) manages IP address allocation and assigns Autonomous System Numbers (ASNs) to individual autonomous systems. ASNs are 32-bit numbers used to identify autonomous systems uniquely, typically represented as single decimal numbers for simplicity.

### Routing and Identification

Core internet routers use ASNs to route traffic to the correct autonomous system’s edge router. Unlike IP addresses, ASNs do not need represent network or host portions and are less frequently referenced by humans, serving mainly for routing purposes.

### The Main Difference

IGPs operate within a single autonomous system, a network or group of networks under one organization’s control, and EGPs operate between different autonomous system, enabling routing across separate organization or networks.

### IPv4 Address Limitations

IPv4 uses a 32-bit number for addresses, allowing about 4.3 billion unique addresses. By 2017, the global population exceeded this number, making IPv4 addresses insufficient for every device.

### Non-Routable Address Space and RFC 1918

RFC 1918, published in 1996, defined specific IP ranges as non-routable, meaning they cannot be routed on the public internet.

These address range (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) are free for anyone to use internally within private networks.

### Usage and Routing of Non-Routable Addresses

Non-routable addresses allow devices within the same network to communicate without being accessible from the internet. Interior gateway protocols route these addresses within autonomous systems, but exterior gateway protocols do not route them across the internet.

Network Address Translation (NAT), enables communication between non-routable address spaces and the internet.
