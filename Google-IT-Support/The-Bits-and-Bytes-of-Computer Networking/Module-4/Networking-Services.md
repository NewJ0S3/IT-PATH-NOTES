# Networking Services

## Name Resolution

**Domain Name System (DNS)** is a global and highly distributed network service that resolves strings of letters into IP addresses for you.

**Domain name** is the term we use for something that can be resolved by DNS.

### Role of DNS in Networking

Computers communicate using binary numbers, but humans find easier to remember words rather than numeric IP addresses.

DNS translates humna-friendly domain names (like /www.microsoft.com) into IP addresses that computers use to locate websites.

### Benefits of DNS

DNS allows IP addresses associated with a domain name to change without affecting the user experience. It enables seamless administrative changes, such as moving web servers to different data centers, without requiring users to memorize new IP addresses.

### Global Distribution and Performance

DNS supports geographic distribution of web servers to improve access speed by resolving domain names to IP addresses based on the user’s location. This geographic resolution helps global companies provide faster and more reliable website access to user worldwide.

---

**Name resolution** is the process of using DNS to turn a domain name into an IP address is known as name resolution.

**Recursive name servers** performs full DNS resolution requests.

**Tine To Live (TTL)** is a value, in second, that can be configured by the owner of a domain name for how long a name server is allowed to cache an entry before it should discard it and perform a full resolution again.

**Anycast** is a technique that’s used to route traffic to different destinations depending on factors like location, congestion, or link health.

**Top-Level Domain (TLD)** represents the top of the hierarchical DNS name resolution system.

### DNS Server Configuration and Roles

DNS servers must be configured on network nodes along with IP address, subnet mask, and gateway for proper network operation.

There are five main types of DNS servers: catching, recursive, root, top-level domain (TLD), and authoritative servers, each playing distinct roles in resolving domain names.

### DNS Resolution Process and Caching

Local DNS servers often act as both caching and recursive servers to speed up domain name lookups by storing recent resolutions. Domain name have a TTL (Time To Live) that determines how long a DNS entry is cached before a fresh lookup is required.

### Hierarchical DNS Lookup Steps

Recursive resolution starts by querying a root name server, which directs to the appropriate TLD server. The TLD server then points to the authoritative server responsible for the specific domain, which provides the final IP address.

### Importance of DNS Hierarchy and Caching

The hierarchical DNS system ensures stability and security by controlling the resolution path through trusted entities. Caching at local and ISP servers reduces the need for repeated full DNS lookups, improving network efficiency and user experience.

---

### DNS and UDP Efficiency

UDP is connectionless, meaning no setup or teardown of connections is needed, resulting in less traffic. A typical DNS request and response fit within a single UDP datagram, making UDP ideal  for DNS.

### DNS over TCP Packet Overhead

TCP requires a three-way handshake to establish a connection, multiple ACK packets, and a four-way handshake to close the connection. A full recursive DNS lookup over TCP can involve around 44 packets due to multiple handshake and request to root, TLD, and authoritative servers.

### DNS over UDP Packet Efficiency

DNS lookups over UDP require significantly fewer packets, about 8 packets for a full recursive lookup. UDP’s simplicity reduces overhead, making it more efficient for DNS traffic.

### Error Handling and Exceptions

UDP lacks built-in error recovery, so DNS resolvers simply entry requests if no response is received. DNS over TCP is used when responses are too large to fit a UDP datagram, requiring TCP’s reliability.

---

## Name Resolution in Practice

**A record** is used to point a certain domain name at a certain IPv4 IP address.

**Round robin** is a concept that involves iterating over a list of items one by one in an orderly fashion.

**Quad A record** is very similar to an A record, except that it returns an IPv6 address instead of an IPv4 address.

**CNAME record** is used to redirect traffic from one domain name to another. By setting up a CNAME that points microsoft.com at /www.microsoft.com, you’d only have to change the A record for /www.microsoft.com.

**Mail exchange (MX)** is a resource record that is used in order to deliver email to other correct server.

**Service record (SRV)** is used to define the location of various specific services.

**Text record (TXT)** Originally intended to be used only for associating some descriptive text with a domain name for human consumption.

### Main Idea

DNS resource records are structured entries stored on name servers that tell the Domain Name System what kind of information a domain name holds and where to route different kinds of network traffic. Rather than assuming every lookup wants a website, DNS uses specific record types—such as **A** or **AAAA** for IP addresses, **CNAME** for domain aliases, **MX** for mail servers, **TXT** for text rules or verification, and **NS** for authoritative name servers—so a single domain can handle web browsing, email, and other services cleanly.

---

**ICANN** is the Internet Corporation for Assigned Names and Numbers.

**Domains** are used to demarcate where control moves from a TLD name server to an authoritative name server.

### Parts of a Domain Name

A domain name consists of three primary parts separated by periods: the subdomain (e.g., www), the domain (e.g., google), and the top-level domain (TLD) (e.g., com).

The TLD is the last part and includes common types like .com, .net, .edu, as well as country-specific ones like .de or .cn, and newer vanity TLDs such as .museum or .pizza.

### Subdomain and Fully Qualified Domain Name (FQDN)

The subdomain (e.g., www) can be freely assigned by the domain owner and may represent specific hosts. Combining subdomain, domain, and TLD forms a fully qualified domain name (FQDN), which can technically have up to 127 levels but is usually shorter.

Domain name length restrictions include a maximum of 63 character per section and 255 character total for the FQDN.

---

**DNS zones** allow for easier control over multiple levels of a domain.

**Zone files** simple configuration files that declare all resource records for a particular zone.

**Start of authority (SOA)** declares the zone and the name of the name server that is authoritative for it.

**NS records** indicate other name servers that might also be responsible for this zone.

**Reverse lookup zone files** these let DNS resolvers ask for an IP and get the FQDN associated with it returned.

**Pointer record (PTR)** resolves an IP to a name.

### DNS Zones and Authority

Authoritative name servers are responsible for specific DNS zones, which are hierarchical and non-overlapping segments of the DNS namespace.

Root and TLD name servers are special cases of authoritative servers, each managing their respective zones.

### Zone Management and Configuration

Large domains can be divided into multiple zones to simplify management, such as splitting a company domain into subdomains for different offices. Zones are configured using zone file that include SOA records declaring the zone and NS records listing authoritative servers.

### Additional Zone Details

Multiple physical servers often serve a single zone for redundancy and reliability. Zone files contain various resource records like A, AAA, CNAME, and PTR for reverse lookups, which map IP addresses back to domain names.

---

## Dynamic Host Configuration Protocol

**DHCP** is an application layer protocol that automate the configuration process of the hosts on a network.

**Network Time Protocol (NTP)** is used to keep all computers on a network synchronized in time.

### The Need for DHCP

Every device on a TCP/IP network requires configuration of an IP address, subnet mask, primary gateway, and name server. Configuring these manually on many devices is tedious, especially since IP addresses must be unique per device.

### How DHCP Works

DHCP automate network configuration by allowing devices to request and receive all necessary settings from a DHCP server upon connecting. This reduces administrative overhead and solves the problem of assigning unique IP addresses dynamically.

### Types of DHCP Allocation

**Dynamic Allocation** is a range of IP addresses is set aside for client devices and one of these IPs is issued to these devices when they request one.

**Automatic Allocation** is a range of IP addresses is set aside for assignment purposes.

**Fixed allocation** requires a manually specified list of MAC address and their corresponding IPs.

### Additional DHCP Capabilities

DHCP can also assign other network setting like NTP server to keep devices synchronized in time. Static IPs remain important for servers and network equipment to ensure consisten accesibility and troubleshooting.

---

**DHCP discovery** is the process by which a client configured to use DHCP attempts to get network configuration information.

### DHCP Discovery Process

DHCP is an application layer protocol that helps configure the network layer by communicating without prior network configuration.

The process starts with the client sending a DHCP discover broadcast message to find available DHCP servers.

### DHCP Offer and Request

DHCP server respond with a DHCP offer message broadcasting an IP address offer to the client. The client typically accepts by sending a DHCP request message, indicating it wants to use the offered IP address.

### DHCP Acknowledgment and Lease

The server sends a DHCP acknowledgment message to confirm the IP assignment. The client uses this configuration to set up its network layer, with the IP lease lasting for a specified time before renewal or release.

---

## Network Address Translation

**NAT** is a technology that allows a gateway, usually a router or firewall, to rewrite the source IP of an outgoing IP datagram while retaining the original IP in order to rewrite it into the response.

### What is NAT and Its Purpose

In simple terms NAT is a technique, not a strict protocol, used to translate one IP address into another. It helps with security and conserves the limited IPv4 address space by hiding internal IP addresses.

### How NAT Works

A router or firewall acting as a gateway rewrites the source IP address of outgoing packets to its own IP address on the external network. When responses come back, the gateway rewrites the destination IP back to the original internal IP.

### Security Benefits of NAT

NAT provides IP masquerading, hiding the internal IP addresses from external networks. This prevents direct connections  to internal devices, enhancing network security by making internal devices invisible to outsiders.

---

**Port preservation** is a technique where the source port chosen by a client is the same port used by the router.

**Port forwarding** is a technique where specific destination ports can be configured to always be delivered to specific nodes.

### NAT and Port Preservation

NAT translate one IP address to another, typically at the network layer, but at the transport layer, it also manages ports to direct traffic correctly. Port preservation means the source port chosen by a client is kept the same by the router to track and forward return traffic to the correct device.

### Handling Port Conflict and Port Forwading

When two devices choose the same source port, the router assigns an unused port to avoid conflicts. Port forwarding allows specific destination ports on the external IP to be forwarded to designated internal IPs, enabling services like web and mail servers to be accesible externally despite IP masquerading.

### Use Cases of Port Forwading

Port forwarding simplifies external access to multiple internal services by directing traffic based on destination ports to different servers. This technique supports scenarios where multiple servers run different services but share a single external IP address for incoming connections.

---

## VPNs and Proxies

**Virtual Private Networks (VPN)** is a technology that allows for the extension of a private or local network to hosts that might not work on that same local network.

**Two-factor authentication** is a technique where more than just a username and password are required to authenticate.

### Purpose and Use of VPNs

VPNs allow remote users, such as employees working from home or traveling, to securely access a private network as if they were physically connected to it. They extend a local network to remote hosts by creating encrypted tunnels that carry network traffic securely over the internet.

### How VPNs Work

VPNs create a virtual interface on the user's device with an IP address matching the private network's address space. Data sent through this virtual interface is encrypted and encapsulated, then decrypted and processed at the VPN endpoint to access internal resources.

### Security and Authentication

VPNs require strict authentication, often using two-factor authentication, to ensure only authorized users and devices can connect. They can also be used for site-to-site connections, linking two separate physical networks securely over a VPN tunnel.

### General Characteristics

VPNs are a broad technology concept with many implementations and protocols. Their main function is to provide secure, remote access to networks by simulating a local network connection through encrypted tunnels.

---

**Proxy service** is a server that acts on behalf of a client in order to access another service.

**Reverse proxy** is a service that might appear to be a single server to external clients, but actually represents many servers living behind it.

### Definition and Purpose of Proxies

A proxy service acts as an intermediary server between a client and another server, providing benefits like anonymity, security, content filtering, and performance enhancement. Proxies are an abstraction and exist at almost every layer of the networking model, with many different implementations.

### Web Proxies

Web proxies specifically handle web traffic and were historically used to improve performance by caching web pages for faster access. Today, web proxies are more commonly used for content filtering, such as blocking access to certain websites during work hours.

### Reverse Proxies

A reverse proxy appears as a single server to clients but actually distributes incoming requests to multiple backend servers, enabling load balancing. Reverse proxies also handle tasks like decrypting encrypted web traffic to offload processing from web servers.

Overall, proxies serve as intermediaries that facilitate various networking functions, from performance optimization to security and traffic management.
