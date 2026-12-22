# Troubleshooting and the Future of Networking

---

## Introduction

### Error Detection and Recovery

Error detection allows protocols or programs to identify when something has gone wrong during data transmission. Error recovery involves attempts by protocols or programs to fix detected errors, such as resending data if a cyclical redundancy check (CRC) fails.

### Common Network Issues and Troubleshooting

Despite built-in safeguards, errors, misconfigurations, hardware failures, and incompatibilities still occur in networks. IT support specialists use various techniques and tools to detect and resolve these common network connectivity problems.

---

## Verifying Connectivity

### ICMP and Network Error Communication

ICMP (Internet Control Message Protocol) is used by routers and hosts to communicate network transmission errors back to the source. ICMP packets include a type field (e.g., destination unreachable), a code field for specific reasons, a checksum, and data to identify the original transmission causing the error.

### Using Ping for Troubleshooting

The ping tool sends ICMP echo request messages to check if a destination is reachable. If the destination is active, it responds with an ICMP echo reply, allowing measurement of round-trip time and packet loss.

### Ping Command Details

Ping is available on almost all operating systems with similar output showing response times, TTL, and packet statistics.

On Linux/macOS, ping runs continuously until interrupted; on Windows, it sends four requests by default.

Command line options allow customization of ping behavior such as number of requests and packet size.

```powershell
Windows
PS C:\Users\steve> ping 8.8.8.8
```

```bash
Linux
james@james-nyc:~$ ping 8.8.8.8
```

---

**Traceroute** is a utility that lets you discover the path between two nodes, and give you information about each hop along the way.

### How Traceroute Works

Traceroute manipulates the TTL (Time To Live) field in IP packets, starting with TTL=1 and incrementing for each subsequent packet. Each router decrements TTL by one; when TTL reaches zero, the router discards the packet and sends back an ICMP time-exceeded message, revealing the router's identity.

### Traceroute Output and Usage

For each hop, traceroute sends three packets and reports the hop number, round-trip times, IP address, and hostname if resolvable. On Linux/macOS, traceroute uses UDP packets to high port numbers; on Windows, the command is "tracert" and uses ICMP echo requests.

### Related Tools for Network Path Analysis

MTR (Linux/macOS) and Pathping (Windows) provide continuous or aggregated traceroute data over time for better monitoring.

MTR updates results in real-time, while Pathping runs for a set period and then displays summary data.

```powershell
Windows
PS C:\Users\steve> tracert google.com
```

```bash
Linux
james@james-nyc:~$ traceroute google.com
```

---

### Testing Transport Layer Connectivity

Netcat (nc) is a powerful tool on Linux and MacOS used to test connectivity to a specific host and port. Running "nc host port" attempts to connect; success shows a blinking cursor for input, failure exits the command.

### Using Flags for Specific Tests

The "-z" flag in netcat enables zero input/output mode to simply check port status without sending data. The "-v" flag makes output verbose, providing human-readable connection status useful for troubleshooting.

```bash
Linux
james@james-nyc:~$ nc -z -v google.com 80
```

### Windows Equivalent Tool: Test-NetConnection

Test-NetConnection on Windows defaults to ICMP echo requests (like ping) when only a host is specified. Adding the "-Port" flag tests connectivity to a specific port, offering detailed network layer information.

```powershell
Windows
PS C:\Users\steve> Test-NetConnection google.com
```

### Additional Notes

Both netcat and Test-NetConnection have many advanced features beyond basic port testing. Exploring their full capabilities requires further reading beyond this introductory overview.

---

## Digging into DNS

### Name Resolution and nslookup Basics

Name resolution translates domain names into IP addresses, usually handled by the operating system. The nslookup tool is available on Linux, Mac, and Windows for manually querying DNS records.

### Using nslookup Interactively

Running nslookup without arguments enters interactive mode, allowing multiple queries and configurations. You can specify a DNS server with the "server" command and request different record types (A, AAAA, MX, TXT) using "set type=".

### Advanced nslookup Features

The "set debug" option shows detailed DNS response packets, including TTL and zone file serial numbers. This detailed output helps with in-depth troubleshooting but can be verbose and complex.

```bash
Linux
james@james-nyc:~$ nslookup
> coursera.org
```

---

An ISP almost always gives you access to a **recursive name server** as part of the service it provides.

**Public DNS servers** name servers specifically set up so that anyone can use them, for free.

Most public DNS servers are available globally through **anycast.**

**Always** make sure the name server is run by a **reputable** company, and try to use the name servers provided by **your ISP** outside of troubleshooting scenarios.

### DNS Service Models

ISPs typically provide recursive name servers that are sufficient for most Internet communication needs. Businesses often run their own DNS servers to resolve internal hostnames and network resources. DNS as a service providers are becoming popular as an alternative DNS solution.

### Public DNS Servers and Troubleshooting

Public DNS servers are freely accessible name servers run by organizations for anyone to use. Level 3 Communications and Google are notable providers of public DNS servers with easy-to-remember IP addresses. Public DNS servers can be used for troubleshooting DNS issues or as backup DNS options.

### Security and Best Practices

Always verify the reputation of public DNS providers before configuring devices to use them. Using ISP-provided DNS servers is recommended outside of troubleshooting scenarios. Public DNS servers often respond to ping requests, making them useful for testing Internet connectivity.

---

**Registrar** is an organization responsible for assigning individual domain names to other organizations or individuals.

### DNS Registration and Management

DNS is a global system managed in a tiered hierarchy with ICANN at the top level to ensure domain names are globally unique. Registrars are organizations authorized to assign domain names to individuals or organizations, originally dominated by Network Solutions Inc., but now many companies worldwide participate.

### Domain Name Registration Process

To register a domain, you create an account with a registrar, search for an available domain name, agree on a price and registration length. After registration, you can use the registrar's name servers or configure your own as authoritative for the domain.

### Domain Name Transfer and Expiration

Domains can be transferred between owners or registrars using a unique authorization string placed in DNS records to verify ownership. Domain registrations are time-limited; if not renewed, the domain expires and becomes available for others to register.

---

The **original** way that numbered network addresses were correlated with words was through **hosts files**.

### Host Files and Their Purpose

Host files are simple text files that map IP addresses to human-readable host names, allowing users to refer to devices by names instead of numeric IPs. These files are processed by the operating system's networking stack, enabling name resolution locally before any DNS lookup.

### Loopback Address and Host Files Today

The loopback address (127.0.0.1 for IPv4 and ::1 for IPv6) is configured via host files and is used to send network traffic to the same device, bypassing external network infrastructure. Despite being an older technology, host files still exist on modern operating systems and are essential for certain functions and troubleshooting.

### Relevance and Security Considerations

Host files are checked before DNS resolution, allowing forced mappings of domain names to specific IPs on a single machine. They can be exploited by malware to redirect traffic, so while not commonly used for everyday networking, they remain important for IT support and specific software requirements.

---

## The Cloud

**Cloud Computing** is a technological approach where computing resources are provisioned in a shareable way so that lots of user get what they need, when they need it.

**Virtualization** is a single physical machine, called a host, could run many individual virtual instances, called guests.

**Hypervisor** is a piece of software that runs and manages virtual machines, while also offering these guests a virtual operating platform that’s indistinguishable from actual hardware.

**Public Cloud** is a large cluster of machines run by another company.

**Private Cloud** is used by a single large corporation and generally physically hosted on its own premises.

**Hybrid Cloud** is a term used to describe situations where companies might run things like their most sensitive proprietary technologies on a private cloud, while entrusting their less-sensitive servers to a public cloud.

### Cloud Computing Overview

The cloud is a concept where computing resources are shared and provisioned to many users as needed, rather than a single tangible technology. It relies heavily on hardware virtualization, which allows one physical machine (host) to run multiple virtual machines (guests) independently.

### Hardware Virtualization and Hypervisors

Virtualization abstracts physical hardware from operating systems, enabling multiple virtual instances on one physical machine. A hypervisor manages these virtual machines, providing each guest with a virtual platform indistinguishable from real hardware.

### Public, Private, and Hybrid Clouds

Public clouds are large clusters of interconnected servers run by companies that host virtual instances for clients.

Private clouds use the same technology but are dedicated to a single organization, often hosted on-premises.

Hybrid clouds combine both, with sensitive data on private clouds and less sensitive workloads on public clouds.

### Benefits of Cloud Computing

Cloud computing allows flexible resource allocation, reducing the need to buy and maintain physical servers. It offers additional services like backup and load balancing, with high availability through seamless hardware failover. Provisioning new servers is quick and can be done via web interfaces without waiting for physical hardware delivery.

---

### Cloud Computing and "X as a Service"

Cloud computing initially referred to hosting virtual machines but now encompasses various service models.

"X as a service" means different types of services provided over the cloud, where "X" can be infrastructure, platform, or software.

### Infrastructure as a Service (IaaS)

IaaS provides virtualized computing resources over the internet, allowing users to avoid managing physical servers and networks. Users pay for the infrastructure services without worrying about the underlying hardware.

### Platform as a Service (PaaS)

PaaS offers a platform or environment for developers to run their applications without managing servers. It abstracts server management, providing just the execution environment needed for software to run.

### Software as a Service (SaaS)

SaaS delivers software applications over the internet, centrally hosted and managed by providers. Examples include email services like Gmail for Business and Office 365 Outlook, where users access software via web browsers without local installation.

---

### Benefits of Cloud Storage

The Cloud provider manages the physical hardware, reducing the need for customers to monitor and replace storage devices. Data can be duplicated across multiple geographic regions, enhancing availability and protection against data loss.

### Scalability and Cost Management

Cloud storage scales with user needs, charging based on actual usage rather than fixed capacity. This pay-as-you-go model helps users better manage storage expenses, though it may not always be cheaper than local storage.

### Practical Uses of Cloud Storage

Cloud storage can replace large-scale local storage arrays. It is also useful for backing up smaller data, such as automatically uploading smartphone photos to prevent loss.

---

## IPv6

### IPv4 Address Exhaustion and IPv6 Introduction

IPv4 uses 32-bit addresses, allowing about 4.2 billion unique addresses, which proved insufficient as the Internet grew. IPv6 was developed with 128-bit addresses to provide a vastly larger address space, enough to assign an IP to every atom on Earth.

### IPv6 Address Format and Notation

IPv6 addresses are written as eight groups of 16 bits, represented in hexadecimal, making them much longer than IPv4 addresses. To simplify, IPv6 allows removing leading zeros and replacing consecutive zero groups with double colons (::), but only once per address.

### IPv6 Address Types and Structure

Certain IPv6 address ranges are reserved for specific purposes, such as documentation (2001:0db8::), multicast (FF00::), and link-local unicast (FE80::). IPv6 addresses have a simple division: the first 64 bits are the network ID, and the last 64 bits are the host ID, allowing for enormous subnet sizes without traditional address classes.

---

**Version Field** is a 4-bit field that defines what version of IP is in use.

**Traffic class field** is an 8-bit field that defines the type of traffic contained within the IP datagram, and allows for different classes of traffic to receive different priorities.

**Flow label field** is a 20-bit field that’s used in conjunction with the traffic class field for routers to make decisions about the quality of service level  for a specific datagram.

**Payload length field** is a 16-bit fiel that  defines how long the data payload section of the datagram is.

**Next header field** is a unique concept to IPv6, and needs a little extra explanation.

**Hop limit field** is an 8-bit field that’s identical in purpose to the TTL field in an IPv4 header.

### IPv6 Header Structure

The IPv6 header starts with a 4-bit version field, similar to IPv4, indicating the IP version. It includes an 8-bit traffic class field for prioritizing different types of traffic and a 20-bit flow label field to assist routers in managing quality of service.

### Payload and Header Management

The payload length field (16 bits) specifies the size of the data payload. The next header field is unique to IPv6, pointing to optional headers that follow the main header, allowing for a chain of headers without bloating the main header.

### Additional Fields and Addressing

The hop limit field (8 bits) functions like the IPv4 TTL field, limiting packet lifespan. Source and destination addresses are each 128 bits long, reflecting the expanded address space of IPv6.

image.png

---

**IPv6 tunnels** Servers take incoming IPv6 traffic and encapsulate it within traditional IPv4 datagram.

**IPv6 tunnel broker** Companies that provide IPv6 tunneling endpoints for you, so you don’t have to introduce additional equipment to your network.

### IPv6 and IPv4 Coexistence

The entire Internet cannot switch to IPv6 simultaneously due to legacy devices and coordination challenges. IPv6 and IPv4 traffic must coexist, allowing organizations to transition individually.

### IPv4-Mapped Address Space

IPv6 reserves address space that maps directly to IPv4 addresses, identified by a specific prefix pattern. This mapping allows IPv4 traffic to travel over IPv6 networks and vice versa.

### IPv6 Tunneling

IPv6 tunnels encapsulate IPv6 packets inside IPv4 datagrams to traverse IPv4 networks. Tunnel brokers provide tunneling endpoints, simplifying IPv6 adoption without extra hardware.

### The Future of Networking

Various tunneling protocols compete, but tunneling is a temporary solution. Eventually, IPv6 will become the dominant protocol, eliminating the need for tunnels.

---
