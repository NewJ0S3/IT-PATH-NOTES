# Connecting to The Internet

## Introduction

The internet connects a wide range of devices including desktops, laptops, servers, routers, tablets, cell phone, ATMs. industrial equipment, medical devices, and even some cars. These devices serve many different functions, making the Internet a vast and complex network.

---

## POTS and Dial-up

### Early Networking Technologies

Initial computer networks connected devices only within close physical proximity using primitive technologies. In the late 1970s, Duke University graduate students innovated by using the existing public telephone network to connect computers over longer distances.

### Dial-Up Connections and Modems

Dial-up connections used the Public Switched Telephone Network (PSTN) to transmit data by dialing phone numbers. Modems converted digital data into audio signals suitable for transmission over telephone line, with early speeds around 110 bits per second.

### Evolution and Legacy of Dial-Up

By the early 1990s, dial-up speeds improved to 14.4 kilobits per second, becoming a common way to access the internet. Although largely replaced by broadband, dial-up still exists in some rural areas and played a crucial role in the history of long-distance computer communication.

---

## Broadband Connections

**Broadband** is any connectivity technology that isn’t dial-up internet.

**T-carries technologies** originally invented by AT&T in order to transmit multiple phone calls over a single link.

### Definition and Characteristic of Broadband

Broadband refers to any Internet connection technology that is faster than dial-up and is always on, meaning it does not require re-establishing the connection each time. These connections provide long-lasting links that enable continuous Internet access.

### Historical Context and Business Use

Before broadband was common at home, businesses used broadband technologies like T-carrier systems to handle multiple users and higher bandwidth needs. T-carries technologies, developed by AT&T, allowed multiple phone calls or data transmissions over a single line and were faster than dial-up.

### Impact on Home Internet and Internet Usage

As the internet evolved with more complex content like images and multimedia, broadband became essential for home users. Dial-up connections were too slow for modern web content; for example,  downloading a single smartphone photo could take nearly 20 minutes on dial-up speeds.

Broadband enabled streaming, photo, sharing, and online courses, shaping the internet experience we have today.

### Cost and Availability

T-carrier broadband requires dedicated lines and is typically more expensive, so it is mostly used by businesses. Other broadband solutions exist that cater to both business and consumer needs.

---

### History and Purpose of T Carrier Technologies

T carrier technologies were invented by AT&T to allow multiple phone calls to travel over a single cable instead of individual copper wire pairs.

The first specification, T1, enabled 24 simultaneous phone calls or data channels over twisted pair copper, each at 64 kbps, totaling 1.544 Mbps.

### Evolution and Usage of T Carrier Lines

T1 lines were initially used to connect telecom company sites and later adopted by businesses for faster internet connectivity in the 1990s.

Multiple T1 lines can be multiplexed to form a T3 line, which provides a throughput of 44.736 Mbps by combining 28 T1 lines.

### Current Status and Alternatives

Although T carrier technologies are still in use, they have largely been replaced by more cost-effective broadband technologies like cable and fiber.

Fiber technologies have become the standard for ISP communications, replacing older copper-based systems.

---

### DSL Technology Overview

DSL operates over twisted pair copper telephone lines at frequencies that do not interfere with voice calls, allowing simultaneous phone and data use.

DSL connections use DSLAM devices (similar to modems) that maintain long-running data connections, unlike dial-up modems which connect and disconnect frequently.

### Types of DSL

ADSL (Asymmetric DSL) offers faster download speeds than upload speeds, suitable for typical home users who download more data than they upload.

SDSL (Symmetric DSL) provides equal upload and download speeds, historically used by businesses hosting servers but now also common for home users.

### Advanced DSL Variations

SDSL speeds are generally capped at 1.544 Mbps (equivalent to a T1 line).

Higher-speed variants like HDSL (High-bit-rate DSL) exceed this cap.

Numerous minor DSL variations exist, differing in bandwidth and operating distance, with details best obtained from the internet service provider.

---

### History and Evolution of Television and Cable

Television originally used wireless broadcasts from towers to antennas in homes, requiring proximity to the tower.

Cable television began in the late 1940s to serve remote areas out of broadcast range and expanded significantly after deregulation in 1984.

### Cable Internet Technology

Cable companies adapted coaxial cables used for TV to provide high-speed Internet by using different frequencies.

Cable broadband uses a shared bandwidth model where multiple users share bandwidth until reaching the ISP's core network.

### Network Architecture and Devices

Unlike DSL, which provides point-to-point connections to a central office (CO), cable Internet shares bandwidth among users in a neighborhood.

Cable Internet connections are managed by cable modems connecting to a Cable Modem Termination System (CMTS) that links to the ISP's core network.

---

### Fiber Optic Technology in Core Networks

Fiber uses light for data transmission, allowing higher speeds and longer distances without signal degradation compared to copper cables.

Copper cables can carry electrical signals only for thousands of feet before needing repeaters, while fiber can span many miles.

### Fiber Deployment Closer to End Users

Fiber is more expensive to produce and install than copper, so it was initially used mainly by ISPs in core networks and data centers.

Recently, fiber has been extended closer to users, leading to various deployment models summarized by the term FTTX (Fiber To The X).

### Common FTTX Variants

- FTTN (Fiber To The Neighborhood): Fiber reaches a local cabinet serving a neighborhood; copper or coaxial cables cover the last segment.
- FTTB (Fiber To The Building): Fiber runs to a building's entry point; copper cables connect inside the building.
- FTTH (Fiber To The Home): Fiber runs directly to individual residences, sometimes called FTTP (Fiber To The Premises).

The demarcation point for fiber is the Optical Network Terminator (ONT), which converts fiber protocols to those used by traditional copper networks.

---

## WANs

**Wide Area Networks** acts like a single network, but spans across multiple physical locations.

### Small Company Network Setup

Initially, a small company uses non-routable IP address space internally with a router performing Network Address Translation (NAT). Local DNS and DHCP servers simplify network management, and an ISP provides Internet connectivity.

### Remote Access and VPN

As the company grows, remote employees need access, so a VPN server is set up with port forwarding to allow secure connections from anywhere. This enables salespeople and remote workers to connect to the office network securely.

### Wide Area Networks (WAN)

When the company opens a second office in another city, WAN technology connects multiple physical locations into a single network. WANs rely on ISP-provided links between sites, with demarcation points marking where the ISP's network begins.

WANs use various data link layer protocols to transport data across sites, similar to protocols used in the Internet's core network.

---

### WAN Technologies vs. Point-to-Point VPNs

WAN technologies are designed for high-speed data transport across many sites but can be expensive. Point-to-point VPNs provide a cost-effective alternative by establishing secure tunnels between two sites.

### Impact of Cloud Computing on Networking

Many companies are moving services like email to the Cloud, outsourcing infrastructure management. Cloud solutions reduce the need for high-speed WAN connections between sites.

### How Point-to-Point VPNs Work

A point-to-point VPN (site-to-site VPN) creates a secure tunnel between two network locations. Network devices handle VPN tunneling, so individual users do not need to establish separate connections.

---

## Wireless Networking

**Frequency band** is a certain section of the radio spectrum that’s been agreed upon to be used for certain communications.

### Wireless Networking Basics

Wireless networking allows devices like laptops, tablets, and smartphones to connect to networks without cables, primarily using radio waves.

The IEEE 802.11 family of standards, commonly known as Wi-Fi, defines how wireless devices communicate, operating mainly on 2.4 GHz and 5 GHz frequency bands.

### Wireless Network Architectures and Protocols

Wireless networks can be infrastructure-based, involving access points that bridge wireless and wired networks, or ad hoc, where devices communicate directly. Devices associate with access points based on factors like signal strength, enabling proper routing of transmissions.

### 802.11 Frame Structure and Communication

An 802.11 frame includes fields such as frame control, duration, four address fields (to handle source, destination, transmitter, and receiver addresses), sequence control, data payload, and frame check sequence.

The four address fields accommodate the complexity of wireless communication involving access points, with all addresses represented as MAC addresses.

**Frame control field** is 16 bits long and contains a number of subfields that are used to describe how the frame itself should be processed.

**Duration field** it specifies how long the total frame is, so the receiver knows how long it should expect to have to listen to this transmission.

**Wireless access point** is a device that bridges the wireless and wired portions of a network.

**Receiver address** will be the MAC address of the access point that should receive the frame.

**Sequence Control Field** is 16 bits long and mainly contains a sequence number used to keep track of the ordering of frames.

**Data payload** has all of the data of the protocols further up the stack.

**Frame Check Sequence field** contains a checksum used for a cyclical redundancy check, just like how ethernet does it.

---

### Types of Wireless Networks

Ad-hoc networks: Simple networks where devices communicate directly with each other without infrastructure; useful for local device communication and disaster situations.

Wireless LANs (WLANs): Common in business, these use access points to bridge wireless devices to a wired LAN and the internet.

### Mesh Networks and Applications

Mesh networks: Hybrid networks where multiple wireless access points communicate with each other, extending range and performance without needing cables to each access point.

Practical uses: Ad-hoc networks for smartphone sharing and industrial communication; mesh networks for scalable wireless coverage.

### Network Infrastructure and Communication Flow

In WLANs, access points forward wireless traffic to a wired LAN and gateway router for internet access.

Mesh networks allow flexible deployment of access points, improving wireless network coverage and reliability.

---

### Wireless Channels and Collision Domains

Channels are smaller sections within a wireless frequency band that help reduce collisions where multiple devices transmit simultaneously. Collisions cause devices to stop and retry transmissions, slowing down the network; wired networks use switches to reduce this, but wireless networks rely on channels.

### Frequency Bands and Channel Overlap

Wireless networks operate on frequency bands like 2.4 GHz to 2.5 GHz, divided into channels with specific widths (e.g., 22 MHz for 802.11b). Some channels overlap, causing interference, while others (like channels 1, 6, and 11 in 802.11b) do not overlap and avoid interference.

### Channel Management and Troubleshooting

Modern wireless equipment can auto-sense channel congestion and adjust channels dynamically or at startup. Understanding channel overlap and collision domains helps troubleshoot wireless connectivity issues and optimize network deployments, especially in dense environments.

---

### Wireless Network Privacy Challenges

Unlike wired connections, wireless transmissions broadcast data through the air, making it possible for anyone within range to intercept the data. This inherent openness requires encryption methods to protect wireless communications from unauthorized access.

### Encryption Technologies for Wireless Networks

WEP (Wired Equivalent Privacy) was an early encryption standard designed to provide privacy similar to wired networks but is now considered weak due to its short 40-bit key length.

WPA (Wi-Fi Protected Access) improved security with a 128-bit key, and WPA2 further enhanced it with a 256-bit key, making wireless encryption much stronger.

### Additional Wireless Security Measures

MAC filtering restricts network access to devices with specific MAC addresses, adding a layer of control over which devices can connect. However, MAC filtering does not encrypt the wireless traffic itself; it only limits device access to the network.

Protocols & Encryption

---

### Cellular Networking Overview

Cellular networks are widely used globally and often serve as the primary means of Internet access. They operate over radio waves with specific frequency bands reserved for cellular transmissions.

### Comparison with Wi-Fi Networks

Cellular networks share similarities with 802.11 Wi-Fi networks, including multiple specifications and radio wave usage. Unlike Wi-Fi, cellular frequencies can cover much longer distances, often several kilometers or miles.

### Cell Structure and Devices

Cellular networks are organized into cells, each assigned a unique frequency band to avoid overlap with neighboring cells.

Cell towers function like access points but with a much larger coverage area. Many devices beyond phones, such as tablets, laptops, and some cars, use cellular networks for connectivity.

---

### Wireless Network Types and Configuration

Mobile devices use cellular networks, Wi-Fi, Bluetooth, and IoT protocols for communication. Users can toggle wireless radios (Wi-Fi, Bluetooth, cellular) on or off in settings, including airplane mode which disables all wireless connections.

### Network Selection and Troubleshooting

Devices prefer the most reliable and least expensive network, often avoiding metered cellular data when Wi-Fi is available.

IT support may need to help users switch between Wi-Fi and cellular networks to access restricted websites or improve connectivity. Wireless signals weaken with distance and interference, and device handling can affect signal strength.

### Bluetooth and Peripheral Connections

Bluetooth is a common short-range wireless network for connecting peripherals like headphones and keyboards. Pairing involves exchanging information so devices remember each other and connect automatically when in range.

Troubleshooting Bluetooth issues includes ensuring Bluetooth is enabled and re-pairing devices if needed.
