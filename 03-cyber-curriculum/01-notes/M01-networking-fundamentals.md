# 🌐 Module 01: Networking Fundamentals, Packet Anatomy & Wireshark

> **Official Study Guide** | Part of the *Cyber Security & Ethical Hacking Masterclass*  
> **Repository**: [cyber-security-masterclass](https://github.com/cybermukesh/cyber-security-masterclass)

---

## 🎯 1. Core Concept: How the Internet Actually Works
Whenever you send an email, visit a website, or log into an account, your data is chopped into microscopic units called **Packets**. 

To understand security, you must understand the journey of a single packet across the **OSI & TCP/IP Reference Models**:

```
+-------------------------------------------------------------+
| Layer 7: Application (HTTP, DNS, SSH) - The Payload/Message |
+-------------------------------------------------------------+
                              | Encapsulation
                              v
+-------------------------------------------------------------+
| Layer 4: Transport (TCP/UDP) - Ports (Src/Dst), Seq & Flags |
+-------------------------------------------------------------+
                              | Encapsulation
                              v
+-------------------------------------------------------------+
| Layer 3: Network (IP) - IP Addresses (Src/Dst), TTL, Protocol|
+-------------------------------------------------------------+
                              | Encapsulation
                              v
+-------------------------------------------------------------+
| Layer 2: Data Link (Ethernet) - MAC Addresses, Frame Check  |
+-------------------------------------------------------------+
                              | Physical Transmission
                              v
                         [01010110 Bits]
```

---

## 🔍 2. The TCP 3-Way Handshake Deep Dive

Before transmitting any HTTP or application data over TCP, a connection must be established:

1. **Client $\rightarrow$ Server (SYN)**:  
   Client picks a random Sequence Number ($X$) and sends a packet with the `SYN` flag set.
2. **Server $\rightarrow$ Client (SYN-ACK)**:  
   Server acknowledges with $ACK = X + 1$ and sends its own Sequence Number ($Y$) with `SYN-ACK` flags.
3. **Client $\rightarrow$ Server (ACK)**:  
   Client acknowledges with $ACK = Y + 1$. Connection is now **ESTABLISHED**.

### ⚠️ The Hacker's Exploitation: SYN Flood Attack
- The attacker sends thousands of `SYN` packets with spoofed source IPs.
- The target server allocates memory in its **TCP Backlog Queue** and sends `SYN-ACK`, waiting for an `ACK` that never arrives.
- The backlog queue overflows $\rightarrow$ Legitimate users are denied service (DoS).
- **Defense Mechanism**: Enable **SYN Cookies** in the OS kernel (`net.ipv4.tcp_syncookies = 1`).

---

## 🧪 3. Hands-On Practical Lab: Wireshark Packet Inspection

### Step-by-Step Exercise:
1. Open terminal and run packet capture tool or Wireshark.
2. Filter for HTTP and DNS traffic:
   ```bash
   # Terminal inspection with tcpdump
   sudo tcpdump -i any -nn -X "tcp port 80 or udp port 53"
   ```
3. Generate sample traffic:
   ```bash
   curl -v -A "SecurityStudent" http://neverssl.com
   ```
4. Examine the 4 stages of the packet:
   - **DNS Resolution**: Notice the query to port 53 and A record response.
   - **TCP Handshake**: Identify `Flags: [S]`, `Flags: [S.]`, and `Flags: [.]`.
   - **Cleartext Payload**: Look at the plaintext HTTP GET request (Method, User-Agent, Host header).
   - **TCP Teardown**: Spot the `FIN` and `ACK` flags closing the session.

---

## 💡 4. Top 10 Technical Placement & Interview Questions

### Q1: What is the difference between TCP and UDP? When would an attacker prefer UDP?
**Answer**: TCP is connection-oriented, reliable, and uses flow control with handshakes. UDP is connectionless and sends datagrams without verification. Attackers often prefer UDP for **Amplification DDoS attacks** (e.g., DNS or NTP amplification) because UDP source IPs can be easily spoofed without breaking a handshake.

### Q2: What happens when an ARP request is sent? What is ARP Spoofing?
**Answer**: When a device knows a destination IP but not its MAC address, it broadcasts an `ARP Request` ("Who has 192.168.1.1? Tell 192.168.1.100"). ARP Spoofing occurs because ARP has no built-in authentication; an attacker sends gratuitous ARP replies claiming to own the router's IP, intercepting all local network traffic (Man-In-The-Middle).

### Q3: What is the purpose of the TTL (Time to Live) field in an IP header?
**Answer**: TTL prevents packets from looping endlessly in a routing loop. Every router hop decrements the TTL by 1. When it hits 0, the router drops the packet and sends an ICMP Time Exceeded message back. This mechanism is also used by `traceroute`.

### Q4: Explain the difference between Layer 2 and Layer 3 switches.
**Answer**: A Layer 2 switch forwards frames based strictly on MAC addresses using its CAM (Content Addressable Memory) table. A Layer 3 switch has routing capabilities and inspects IP addresses to route packets between different VLANs and subnets at hardware speed (ASIC).

### Q5: How do SYN Cookies protect against SYN flood attacks?
**Answer**: Instead of allocating state and memory in the kernel backlog queue upon receiving a SYN, the server encodes the connection state inside the initial sequence number (calculated cryptographically using IPs, ports, and a secret). State is only allocated when the final ACK arrives with the valid cookie.

### Q6: Can HTTPS traffic be sniffed by an attacker using Wireshark?
**Answer**: An attacker can see the IP addresses, port numbers, packet timing, packet sizes, and the Server Name Indication (SNI in cleartext during TLS ClientHello). However, the HTTP payload, URLs, headers, and form data are encrypted and unreadable without decrypting credentials or SSL stripping.

### Q7: What is MTU and what happens if a packet exceeds it?
**Answer**: Maximum Transmission Unit (typically 1500 bytes for standard Ethernet). If an IP packet is larger than the MTU and the `DF` (Don't Fragment) flag is NOT set, the router fragments the packet into multiple smaller packets. If `DF=1`, the router drops it and sends an ICMP "Fragmentation Needed" packet.

### Q8: What is a Port Scan and how does a SYN Scan (`nmap -sS`) work?
**Answer**: A SYN scan (half-open scan) sends a `SYN` packet to target ports. If a port responds with `SYN-ACK`, the port is open; the scanner immediately sends a `RST` to terminate the connection before completing the handshake, often avoiding application-layer logging. If it responds with `RST`, the port is closed.

### Q9: Why is DNS poisoning critical and how does DNSSEC resolve it?
**Answer**: DNS poisoning injects fraudulent IP records into a recursive resolver's cache, redirecting users to malicious replica sites. DNSSEC uses cryptographic digital signatures (RRSIG, DNSKEY) to ensure that DNS records originate from the authoritative domain owner and have not been tampered with.

### Q10: What is the difference between a Stateful and a Stateless Firewall?
**Answer**: A stateless firewall filters traffic based strictly on static rules (source/dest IP, port) without remembering past packets. A stateful firewall tracks the state of active network connections (Connection Table: NEW, ESTABLISHED, RELATED) and automatically permits returning response traffic for valid outbound sessions.
