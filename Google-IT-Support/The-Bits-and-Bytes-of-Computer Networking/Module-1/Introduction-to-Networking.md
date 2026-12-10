# Introduction to Networking

## Introduction to Computer Networking

### Concept of Computer Networking

Computers communicate using defined rules called protocols, similar to how humans use language and follow conversational rules. Networking ensures computers can send, receive, and understand messages correctly, involving multiple layers of protocols working together.

### Networking Models and Course Goals

The course focuses on the TCP/IP five-layer model and also touches on the OSI seven-layer model to explain how data moves through networks.

## The TCP/IP Five-Layer Network Model

## TCP/IP

**Physical layer** represents the physical devices that interconnect computers.

**Data link layer** responsible for defining a common way of interpreting these signals so network devices can communicate.

**The Ethernet** standards also define a protocol responsible for getting data to nodes on the same network or link.

**Network Layer** allows different  networks to communicate with each other through devices known as routers.

**Internetwork** a collection of networks connected together through routers, the most famous of these being the internet.

**IP** is the heart of the internet and most smaller networks around the world.

**Transport layer** sorts out which client and server programs are supposed to get that data.

**Application layer** is where software programs (like browsers, email clients, and games) format and exchange data over a network.

### The Five-Layer Networking Model

The physical layer involves the actual hardware like cables and connectors that link devices and transmit signals. The data link layer defines protocols such as Ethernet that interpret signals and enable communication on the same network link.

### Network and Transport Layers

The network layer (Internet layer) uses routers and protocols like IP to deliver data across multiple interconnected networks. The transport layer ensures data reaches the correct applications on devices, using protocols like TCP for reliable delivery and UDP for faster, connectionless communications.

### Application Layer and Overall Analogy

The application layer includes protocols specific to user applications, such as web browsing and email. The layers can be thought of as parts of a delivery system: physical layer as roads and trucks, data link as local navigation, network as route planning, transport as delivery confirmation, and application as the package contents.

## The Basics of Networking Devices

**Cables** connect different devices to each other, allowing data to be transmitted over them. There are two categories copper and fiber.

The most common forms of copper twisted-pair cable used in networking are **Cat5**, **Cat5e**, and **Cat6** cables.

**Crosstalk** when an electrical pulse on one wire is accidentally detected on another wire.

**Fiber cables** contain individual optical fibers, which are tiny  tubes made out of glass about the width of a human hair.

### Networking Cables

Network cables connect devices and transmit data, primarily categorized into copper and fiber cables. Copper cables, such as Cat5, Cat5e, and Cat6, use twisted pairs of copper wires to transmit data via voltage changes representing binary signals.

### Copper Cable Details

Cat5e cables reduce crosstalk better than older Cat5 cables, improving data transmission efficiency.

Cat6 cables offer faster and more reliable data transfer than Cat5e but have shorter maximum distances at higher speeds.

### Fiber Optic Cables

Fiber cables use glass fibers to transmit data as pulses of light, making them resistant to electromagnetic interference. They  support higher speeds and longer distances than copper cables but are more expensive and fragile, commonly used in data centers rather than typical office environments.

### Network Connections and Hubs

Point to point connections link only two devices directly, which is limited for large networks.

**Hub** is a physical layer device that allows for connections from many computers at once but broadcast data to all, casing network noise and collisions.

**Collision domain** is a network segment where only one device can communicate at a time. If multiple systems try sending data at the same time, the electrical pulses sent across the cable can interfere with each other.

### Switches and Collision Domains

A network switch operates at the data link layer and connects many devices like a hub. Unlike hubs, switches send data only to the intended recipient, reducing or eliminating collision domains and improving network efficiency.

### Devices in Networking

**Hubs and switches** are the primary devices used to connect computers on a single network, usually referred to as a LAN, or local area network.

**Router** is a device that knows how to forward data between independent networks.

### Types of Routers and Their Functions

Home or small office routers have simple routing tables and mainly forward traffic from the LAN to the internet Service Provider (ISP).

Core ISP router handle large volumes of traffic and complex routing decisions, connecting many router and forming the internet backbone.

### Routing Protocols and Internet Traffic

**Border Gateway Protocol (BGP)** routers share data with each other via this protocol, which lets them learn about the most optimal paths to forward traffic.

Internet traffic often passes through dozens of routers to reach its destination, highlighting the complexity and scale of global networking.

### Servers and Clients

A server is defined as something that provides data to a requester. A client is the entity that receives data from a server.

### Nodes and Their Roles

Nodes can be servers or clients, but the terms are broad because even programs on the same node can act as servers or clients to each other.

Most nodes are both servers and clients at different times, multitasking between these roles.

### Primary Purpose of Nodes

In network topologies, nodes usually have a primary role as either a server or a client.

For example, an email server primarily serves data to clients but can also act as a client to a DNS server. Conversely, a desktop computer mainly acts as a client fetching data from servers.

!Screenshot 2026-12-10 104133.png

## The Physical Layer

Remember a **bit** is the smallest representation of data that a computer can understand: it’s a one or a zero.

**Modulation** is a way of varying the voltage of this charge moving across the cable.

### Basics

It deals with devices and methods for sending bits, the smallest data units, across networks. All digital communication, like streaming or emailing, ultimately involves sending these bits over the physical layer.

### Transmission Mechanism

Network cables carry a constant electrical charge between connected devices. Bits are transmitted by modulating the voltage of this charge, a process called line coding in networking.

### Importance for IT Support

Understanding the physical layer helps troubleshoot network issues and set up network effectively. Despite complex underlaying physics and engineering, the key takeaway is how bits are represented and transmitted over physical media.

### Twisted Pair Cabling Basics

Consist of pairs of copper wires twisted together to reduce electromagnetic interference and cross-talk.

A standard Cat6 cable contains eight wires arranged as four twisted pairs inside a single jacket.

### Communication Types in Networking

Duplex communication allows information to flow in both directions simultaneously across the cable.

Simplex communication is unidirectional, meaning data flows only one way.

### Duplex Communication Details

Networking cables reserve pairs of wire for communication in each direction to enable full duplex.

Full duplex means devices can communicate at the same time; half duplex mean communication can occur in both directions but only one device transmits at a time.

### Network Cable Termination and Ports

Twisted pair network cable end with an RJ 45 plug, the most common plug in computer networking.

RJ 45 plugs connect to RJ 45 networks ports, which are usually attached directly to devices like switches, servers, and desktops.

### Network Port Indicators and Usage

Network ports often have two LEDs: a link light indicating a proper connection and an activity light showing data transmission. Some devices use a single LED for both link and activity status, sometimes also indicating link speed.

### Patch Panels and Network Infrsatructure

Network ports may be mounted in walls or desks and connect through cables to patch panels. Path panels serve as containers for cable endpoint and connect to switches or routers to provide network access.

## The Data Link Layer

### Ethernet and Data Link Layer

Ethernet is the most widely used protocol for sending data across individual links, abstracting physical hardware details from higher software layers. It allows applications like web browsers to send  and receive data without needing to no the type of physical connection (wired or wireless).

### Ethernet History and Collision Handling

Ethernet was standardized in 1983 and originally operated in networks where all devices shared a single collision domain. To manage simultaneous transmissions, Ethernet uses Carrier Sense Multiple Access with Collision Detection (CSMA/CD), where devices listen before sending and back off randomly if collisions occur.

### MAC (Media Access Control) Addresses and Network Identification

Each network interface has a unique 48-bit MAC address, represented by six groups of two hexadecimal digits, ensuring global uniqueness. The first half of the MAC address identifies the manufacturer (OUI), while the second half is assigned uniquely by the manufacturer.

MAC addresses help devices on a shared network segment identify the intended recipient of data transmissions.

### Unicast Transmision

Unicast sends data from one device to exactly one receiving device. At the Ethernet level, a special bit in the destination MAC address indicates unicast by being set to zero in the least significant bit of the first octet.

### Multicast Transmission

Multicast frames are sent to multiple devices on the local network segment. Devices decide whether to accept or discard the multicast frame based on configured multicast addresses, not just their own MAC address.

### Broadcast Transmission

Broadcast frames are sent to every device on the LAN. This uses a special broadcast address consisting of all F’s (FF:FF:FF:FF:FF:FF) in the destination MAC address, allowing devices to discover each other on the network.

### Dissecting an Ethernet Frame

**Data packet** is an all-encompassing term that represents any single set of binary data being sent across a network link.

**Ethernet frame** is a highly structured collection of information presented in a specific order. It begins with an 8-byte preamble used for synchronization, followed by the Start Frame Delimiter (SFD) signaling the start of the actual frame.

**Preamble** is 8 bytes (or 64 bits) long, and cand itself be split into two sections.

**Start Frame Delimiter (SFD)** signals to a receiving device that the preamble  is over and that the actual frame contents will now follow.

**Ether-type field** 16 bits long and used to describe the protocol of the contents of the frame.

**Virtual Local Area Network (VLAN)** is a technique that lets you have multiple logical LANs operating on the same physical equipment.

**Payload** in networking terms, is the actual data being transported, which is everything that isn’t a header.

**Frame Check Sequence** is a 4-byte (or 32-bit) number that represents a checksum value for the entire frame. This **checksum value** is calculated by performing what’s known as a cyclical redundancy check against the frame.

**Cyclical Redundancy Check (CRC)** is an important concept for data integrity, and is used all over computing, not just network transmissions.

### Key Components of the Frame

The destination and source MAC addresses (each 6 bytes) identify the recipient and sender hardware. The Ether-Type field (16 bits) indicates the protocol of the frame’s contents; optionally, a VLAN header may appear to support virtual LANs.

### Data and Integrity

The payload carries the actual data from higher  network layers, ranging from 46 to 1500 bytes. The frame ends with a 4-byte FCS, a checksum calculated via a CRC to verify data integrity during transmission.

### Quick Resume

An Ethernet frame is a carefully organized package of information that travels between devices. It starts with a "preamble," which is like a signal to get ready, helping devices sync up like tuning instruments before a concert. Then, it includes the destination and source addresses (like the "to" and "from" on an envelope), telling the network where the data is going and where it came from. Inside the frame is the actual data (the letter), and at the end, there’s a special "checksum" number that acts like a safety check to make sure the data wasn’t damaged during the trip. If the check doesn’t match, the data is discarded, and the sender might try again.
