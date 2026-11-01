# Networking-and-Network-Security
Basic networking concepts and network security fundamentals :-

Part 1: Networking Fundamentals
1. What is a network?
A computer network is a group of devices (computers, phones, servers, printers) connected so they can share data and resources. The internet is a global network of networks.

2. Types of networks by size
Type	Full form	Scope	Example
PAN	Personal Area Network	A few meters	Bluetooth headphones
LAN	Local Area Network	Home, office, building	Office Wi-Fi
MAN	Metropolitan Area Network	City	City-wide cable network
WAN	Wide Area Network	Country or world	The internet
3. Network topologies
Bus: all devices share one cable. Cheap, but one break kills the network.
Star: all devices connect to a central switch. The most common today. Easy to manage, but the center is a single point of failure.
Ring: each device connects to two neighbors.
Mesh: devices connect to many others. Highly reliable but expensive.
Hybrid: a mix of the above.
4. Common network devices
Hub: broadcasts data to all ports (obsolete).
Switch: forwards frames only to the right port using MAC addresses (Layer 2).
Router: connects different networks and forwards packets using IP addresses (Layer 3).
Modem: converts signals between your ISP and your network.
Access Point: provides Wi-Fi.
Firewall: filters traffic by rules.
Gateway: a node connecting networks that use different protocols.
5. The OSI model (7 layers)
A conceptual framework for how data moves across a network. A common memory aid is “Please Do Not Throw Sausage Pizza Away”, from layer 1 up.

#	Layer	Role	Examples
7	Application	Interface for user apps	HTTP, FTP, SMTP, DNS
6	Presentation	Formatting, encryption, compression	SSL/TLS, JPEG
5	Session	Opens, manages, closes sessions	NetBIOS, RPC
4	Transport	End-to-end delivery, ports	TCP, UDP
3	Network	Logical addressing, routing	IP, ICMP, routers
2	Data Link	MAC addressing, frames, error detection	Ethernet, switches
1	Physical	Raw bits over a medium	Cables, Wi-Fi signals
Data moving down the layers gets encapsulated: data → segment → packet → frame → bits.

6. TCP/IP model (what the internet actually uses)
It has 4 layers: Application (OSI 5–7), Transport (4), Internet (3), and Network Access (1–2).

7. IP addressing
IPv4: 32-bit, written like 192.168.1.10, about 4.3 billion addresses.
IPv6: 128-bit, written like 2001:db8::1, built to solve address exhaustion.
Public vs private: private ranges are 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16. They aren’t routable on the internet.
Subnet mask / CIDR: splits an address into a network part and a host part. 192.168.1.0/24 means the first 24 bits identify the network, leaving 256 addresses (254 usable).
Subnetting: dividing a large network into smaller ones for better organization, performance, and security.
Default gateway: the router address a device uses to reach other networks.
8. MAC address
A 48-bit hardware address (like 00:1A:2B:3C:4D:5E) burned into the network card. It works at Layer 2 within a local network. IP addresses can change, but MAC addresses are tied to the hardware. ARP maps an IP to a MAC address.

9. Ports and sockets
A port number identifies a specific service on a device. A socket is IP + port.

Port	Service
20/21	FTP
22	SSH
23	Telnet
25	SMTP
53	DNS
67/68	DHCP
80	HTTP
110	POP3
143	IMAP
443	HTTPS
3389	RDP
10. TCP vs UDP
TCP	UDP
Connection	Connection-oriented (3-way handshake: SYN, SYN-ACK, ACK)	Connectionless
Reliability	Guaranteed delivery, ordering, retransmission	No guarantees
Speed	Slower	Faster
Use cases	Web, email, file transfer	Video streaming, gaming, DNS, VoIP
11. Key protocols
DHCP: automatically assigns IP addresses to devices.
DNS: translates domain names (google.com) to IP addresses.
HTTP/HTTPS: web communication. HTTPS adds encryption.
FTP/SFTP: file transfer.
SMTP/POP3/IMAP: email sending and receiving.
ICMP: error reporting and diagnostics (used by ping).
SSH: secure remote login.
NAT: lets many private devices share one public IP.
12. Routing and switching
Switching moves frames within a LAN using a MAC address table.
Routing moves packets between networks using a routing table.
Static routing: routes set manually.
Dynamic routing: routers learn routes automatically (RIP, OSPF, BGP).
VLAN: logically splits one physical switch into separate networks.
13. Wireless basics
Wi-Fi standards (802.11n/ac/ax) operate on 2.4 GHz and 5 GHz (and 6 GHz for Wi-Fi 6E). An SSID is the network name.

14. Basic troubleshooting tools
ping (reachability), traceroute/tracert (path), ipconfig/ifconfig/ip a (IP settings), nslookup/dig (DNS), netstat/ss (connections), and nmap (scanning).

Part 2: Network Security Concepts
1. What is network security?
It is the practice of protecting a network and its data from unauthorized access, misuse, modification, or disruption.

2. The CIA Triad (core principles)
Confidentiality: only authorized people can see the data (encryption, access control).
Integrity: data isn’t altered without permission (hashing, checksums).
Availability: systems and data are accessible when needed (redundancy, backups, DDoS protection).
Related ideas: Authentication (who are you?), Authorization (what can you do?), Accounting (what did you do?), and Non-repudiation (you can’t deny your action).

3. Common threats and attacks
Attack	What it is
Malware	Viruses, worms, trojans, ransomware, spyware
Phishing	Fake emails or sites that trick users into giving credentials
Social engineering	Manipulating people rather than systems
DoS / DDoS	Flooding a target so legitimate users can’t reach it
Man-in-the-Middle (MITM)	Attacker secretly intercepts or alters communication
Sniffing	Capturing network traffic
Spoofing	Faking an IP, MAC, or DNS identity (ARP/DNS spoofing)
SQL injection / XSS	Web application attacks
Brute force / credential stuffing	Guessing or reusing passwords
Port scanning	Probing for open services
Insider threat	Misuse by someone inside the organization
Zero-day	Exploiting a flaw that has no patch yet
4. Cryptography basics
Symmetric encryption: one shared key for encrypting and decrypting. It’s fast (AES).
Asymmetric encryption: a public/private key pair. It’s slower but solves key sharing (RSA, ECC).
Hashing: a one-way fingerprint of data, used for integrity and password storage (SHA-256). MD5 and SHA-1 are considered weak.
Digital signatures: a hash signed with a private key to prove origin and integrity.
Digital certificates and PKI: a Certificate Authority (CA) vouches that a public key belongs to a specific entity.
SSL/TLS: the protocol securing HTTPS. The handshake uses asymmetric crypto to agree on a symmetric session key.
5. Key defensive technologies
Firewall: allows or blocks traffic using rules. Types include packet-filtering, stateful, proxy, and Next-Generation Firewall (NGFW).
IDS (Intrusion Detection System): detects and alerts on suspicious activity.
IPS (Intrusion Prevention System): detects and actively blocks it.
VPN: an encrypted tunnel over a public network (IPSec, OpenVPN, WireGuard).
DMZ: a separate network zone for public-facing servers, isolated from the internal LAN.
Proxy / reverse proxy: an intermediary that filters and hides clients or servers.
NAC (Network Access Control): only compliant, authorized devices can join.
Antivirus / EDR: endpoint protection.
SIEM: collects and correlates logs for monitoring and incident response.
WAF: protects web applications.
6. Authentication and access control
Strong, unique passwords plus a password manager.
Multi-Factor Authentication (MFA) combines something you know, have, and are.
Least privilege: give only the access needed.
RBAC: access based on roles.
Protocols/services: RADIUS, TACACS+, LDAP, Kerberos, SSO.
7. Secure network design
Segmentation (VLANs, subnets) limits how far an attacker can move.
Defense in depth: multiple layers of security rather than one.
Zero Trust: “never trust, always verify”, even inside the network.
Disable unused ports and services, and change default credentials.
8. Secure protocols (use these instead of the old ones)
Insecure	Secure alternative
HTTP	HTTPS
Telnet	SSH
FTP	SFTP / FTPS
SNMPv1/v2	SNMPv3
WEP / WPA	WPA2 / WPA3
9. Wireless security
Use WPA3 (or WPA2-AES at minimum), a strong passphrase, disable WPS, change router admin credentials, keep firmware updated, and use a separate guest network.

10. Security operations
Patch management: keep OS, apps, and firmware updated.
Vulnerability assessment and penetration testing: find weaknesses before attackers do.
Logging and monitoring: detect incidents early.
Backups: follow the 3-2-1 rule (3 copies, 2 media types, 1 offsite).
Incident response: prepare, detect, contain, eradicate, recover, learn.
Security awareness training: people are often the weakest link.
11. Common tools to explore (legally, in a lab)
Wireshark (packet analysis), Nmap (scanning), Nessus/OpenVAS (vulnerability scanning), Metasploit (exploitation framework), Snort/Suricata (IDS/IPS), and pfSense (firewall). Only practice on networks you own or have written permission to test, such as a home lab, VirtualBox VMs, or platforms like TryHackMe and Hack The Box.
