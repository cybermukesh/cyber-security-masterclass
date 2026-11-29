# 🌐 Module 01: CCNA Networking Fundamentals & Packet Anatomy

## 🎯 Learning Goal
Understand how data moves across the internet at the byte level, and how hackers intercept or manipulate it.

---

### 1. The Core Mental Model: Postal System vs Packet Switching
* **Application (Data)**: The letter content.
* **Transport (TCP/UDP)**: Registered post vs regular postcard.
* **Network (IP)**: Sender & Receiver Home Addresses.
* **Data Link (MAC)**: The local postal van moving between distribution hubs.

---

### 2. Deep Dive: OSI 7-Layer vs TCP/IP Protocol Stack

| Layer | Protocol Examples | Hacker's Attack Vector | Defense / Detection |
|---|---|---|---|
| **L7: Application** | HTTP, DNS, SSH, FTP | SQLi, XSS, DNS Poisoning | WAF, Input Sanitization, DNSSEC |
| **L4: Transport** | TCP, UDP | SYN Flood, Port Scanning | SYN Cookies, Stateful Firewall |
| **L3: Network** | IPv4, IPv6, ICMP | IP Spoofing, Routing loop attacks | Ingress/Egress Filtering |
| **L2: Data Link** | Ethernet, ARP, VLAN (802.1Q) | ARP Spoofing, MAC Flooding | Dynamic ARP Inspection (DAI), Port Security |

---

### 3. Hands-on Lab 01: The Live Packet Dissection
1. **Tool**: Wireshark.
2. **Action**: Capture `curl -I http://example.com`.
3. **Observations to Note**:
   - ARP resolution (`Who has 192.168.1.1?`).
   - DNS query over UDP port 53.
   - TCP 3-Way Handshake (`SYN` $\rightarrow$ `SYN-ACK` $\rightarrow$ `ACK`).
   - HTTP GET Request and `200 OK` Response.
   - TCP Teardown (`FIN` / `ACK`).

---

### 🎬 Video Production Concept (For Studio Engine)
- **Visual Beats**:
  1. *Beat 1 (Cold Hook)*: Screen shows an interception alert — *"Before a hacker touches code, they watch your packets."*
  2. *Beat 2 (Desk Element)*: A physical vintage network diagram drops onto the archival desk.
  3. *Beat 3 (Animation)*: Wireshark packet breakdown turns into physical typewriter cards showing byte headers.
  4. *Beat 4 (Call-to-Action)*: Hands-on command executed in terminal window.
