# The Transport and Application Layers

**Transport Layer** allows traffic to be directed to specific network applications.

**Application Layer** allows these applications to communicate in a way they understand.

## The Transport Layer

### Multiplexing and Demultiplexing

Multiplexing allows a network node to send data to multiple receiving services by directing traffic to specific ports.

Demultiplexing occurs at the receiving end, delivering incoming traffic to the correct service based on port numbers.

### Ports and Socket Addresses

Ports are 16-bit numbers used to identify specific services on a computer, enabling multiple service to run simultaneously on one device. A combination of an IP address and a port number is called a socket address, such as 10.1.1.100:80 for HTTP traffic.

### Practical Applications

Common services listen on standard ports, like HTTP on port 80 and FTP on port 21. Multiplexing and demultiplexing allow a single server to host various services (web, mail, file sharing, printing) simultaneously, which is common in small business IT environments.

### TCP Segment Structure

A TCP segment consist of a TCP header and a data section, where the data section carries application layer data. The TCP header contains multiple fields that manage communication, including source and destination ports, sequence and acknowledgment numbers, and control flags.

### Key TCP Header Fields

Source ports is an ephemeral port used to distinguish outgoing connections, while the destination port identifies the service receiving the traffic. Sequence numbers track the order of segments, and acknowledgment numbers indicate the next expected segment to ensure reliable data transfer.

### Additional TCP Header Details

- The data offset field specifies the length of the TCP header to locate the data payload.
- The TCP window controls flow by specifying how much data can be sent before requiring acknowledgment.
- Checksum ensures data integrity by verifying that the segment was not corrupted during transmission.
- Other fields like the urgent pointer and options are rarely used but exist for special purposes, and padding aligns the data payload properly.

### TCP Control Flags

TCP uses six control flags in its header:

- URG (urgent)
- ACK (acknowledgment)
- PSH (push)
- RST (reset)
- SYN (synchronize)
- FIN (finish)

### TCP Connection Establishment

A TCP connection is established through a three-way handshake involving SYN, SYN/ACK, and ACK flags. This handshake ensures both side synchronize sequence numbers and agree to communication, enabling full duplex data transfer.

**Handshake** is a way for two devices to ensure that they’re speaking the same protocol and will be able to understand each other.

### TCP Connection Termination

Closing TCP connection involves  a four-way handshake where FIN and ACK flags are exchanged to gracefully end communication. Both sides acknowledge the closure, ensuring no data is lost and the connection is properly terminated.

### TCP Socket Basics

A socket is an actual endpoint instantiated by a program for a TCP connection, unlike a port which is a virtual descriptor. TCP sockets require programs to open them to respond to network traffic on specific ports.

### Common TCP Socket States

- Listen: Server-side socket is ready and waiting for incoming connections.
- SYN_SENT: Client-side  socket has sent a synchronization request but connection is not yet established.
- SYN_RECEIVED: Server-side socket has received a sync request and sent a SYN/ACK but awaits final ACK from client.
- Established: Both client and server have an active connection and can exchange data.

### Connection Termination State

- FIN_WAIT: A finish signal has been sent but acknowledgment is pending.
- CLOSE_WAIT: TCP connection closed but application still holds the socket.
- CLOSED: Connection fully terminated with no further communication possible.

### Additional Notes on TCP Sockets

Socket states can vary by operating system since they are outside the core TCP protocol definition. Understanding these states helps troubleshoot network connectivity issues effectively.

### Connection-Oriented Protocols (TCP)

TCP establishes a connection and ensures all data segments are acknowledged, allowing both ends to know which data has been successfully delivered. It handles retransmission of lost or corrupted data segments using sequence numbers to reorder data correctly, despite potential out-of-oder arrival.

### Connectionless Protocols (UDP)

UDP does not establish connections or require acknowledgments; it simply sends packets to a destination port. This make UDP suitable for applications like streaming video, where occasional data loss is acceptable and lower overhead allows for higher data throughput.

### Protocol Overhead and Uses Cases

TCP’s connection management and acknowledgments add overhear but guarantee reliable data delivery.

UDP’s minimal overhead is beneficial when speed and efficiency are prioritized over perfect data delivery.

### Firewall Basics

A firewall is a device or program that blocks network traffic based on defined criteria to protect a network. Firewalls can operate at various network  layers, including the application layer and the transport layer.

### Firewall Use Case and Configuration

At the transport layer, firewalls typically block or allow traffic based on port numbers. Example: A small business firewall might allow external access to port 80 for a web server but block access to other ports to protect confidential files.

### Firewall Deployment and Integration

Firewalls can be standalone devices or software programs running on router or individual hosts. Modern operating systems include built-in firewall functionality to control traffic at the host level.

## The Application Layer

Is the top layer of the TCP/IP model that defines the rules, language and data formats software relies on to talk over a network rather than the apps themselves. Using shared protocols like HTTP/HTTPS for web browsing, DNS for looking up website addresses, and SMTP/IMAP for email, it structures what a software is asking for or sending before passing that data down to lower layers to deliver across the network, while also covering the formatting and session tasks that the seven-layer OSI model splits into its Presentation and Session layers.

### Common Application Layer Protocols

| **Protocol** | **What It Does** | **Everyday Example** |
| --- | --- | --- |
| **HTTP / HTTPS** | Transfers web pages and API data (HTTPS adds encryption) | Loading a website in Chrome or Safari |
| **DNS** | Translates human-friendly domain names into IP addresses | Finding the address for `example.com` |
| **SMTP / IMAP / POP3** | Sends, syncs, and retrieves email messages | Sending or checking mail in an email client |
| **FTP / SFTP** | Uploads and downloads files between computers | Transferring website files to a server |
| **SSH** | Opens a secure, encrypted remote command-line session | Managing a remote Linux server safely |

### Network Layer Models Overview

There are multiple network layer models; the five-layer model is commonly used but others combine layers differently.

The OSI model is a seven-layer model that is rigorously defined and widely used in academic and certification contexts.

### OSI Model Additional Layers

The OSI model adds two layers between the transport and application layers: the session layer and the presentation layer.

The session layer manages communication between application and the transport layer, while the presentation layer ensures data is understandable by handling tasks like encryption and compression.

### Comparison and Practical Use

The five-layer model combines the functions of the session and presentation layers into the application layer for simplicity. Understanding both models is important, but the five-model is often more practical for everyday networking tasks.
