# Module 02: Layer 2 Deep Dive — MAC Addresses, ARP Protocol & MITM Poisoning

> **Course**: Cyber Security 120-Hour Masterclass  
> **Instructor**: Mukesh Kumar Rao (CyberMukesh)  
> **Duration**: 11 mins 45 secs  
> **Prerequisites**: Module 01 (Networking Fundamentals & Packet Anatomy)

---

## 1. Executive Summary & Architecture

While IP addresses route data across global networks (Layer 3), physical hardware delivery within a Local Area Network (LAN) occurs entirely at **Layer 2 (Data Link Layer)** using **Media Access Control (MAC) addresses**.

```
+-------------------------------------------------------------+
|                      OSI Layer 2 vs Layer 3                 |
+-------------------------------------------------------------+
| Layer 3 (Network)   : Logical Addressing (IP: 192.168.1.50)  |
|                                |                            |
|                     ARP (Address Resolution)                |
|                                v                            |
| Layer 2 (Data Link) : Physical Addressing (MAC: 00:0C:29...) |
+-------------------------------------------------------------+
```

### The Fundamental Flaw of ARP (RFC 826)
1. **Stateless & Unauthenticated**: ARP has no concept of cryptographic verification or session state.
2. **Gratuitous ARP Acceptance**: A machine will update its internal ARP cache even if it never requested the translation, accepting unsolicited ARP responses.

---

## 2. ARP Poisoning / Man-In-The-Middle (MITM) Mechanics

In a switched network, an attacker tricks the victim and gateway into routing traffic through the attacker's machine:

```
+----------------+          Unsolicited ARP Reply          +------------------+
| Victim Machine | <-------------------------------------- | Attacker Machine |
| 192.168.1.10   |   "Gateway (192.168.1.1) is at AA:AA"   | (MAC: AA:AA)     |
+----------------+                                         +------------------+
        |                                                           |
        | Intercepted Traffic                                       | Unsolicited ARP Reply
        v                                                           v
+-----------------------------------------------------------------------------+
| Gateway Router (192.168.1.1) <--- "Victim (192.168.1.10) is at AA:AA"      |
+-----------------------------------------------------------------------------+
```

### Wireshark Detection Signature
- **Filter**: `arp.duplicate-address-frame or (arp.opcode == 2)`
- **Behavior**: Multiple conflicting MAC addresses responding for the same IP within milliseconds.

---

## 3. Hands-On Lab: Defense & Mitigation

1. **Dynamic ARP Inspection (DAI)** on Managed Switches:
   - Switches inspect ARP packets against the DHCP Snooping database.
   - Drops any ARP reply where IP-to-MAC does not match the leased binding.
2. **Static ARP Entries** for Critical Infrastructure:
   ```bash
   # Windows
   netsh interface ip add neighbors "Ethernet" "192.168.1.1" "00-11-22-33-44-55"
   # Linux
   sudo arp -s 192.168.1.1 00:11:22:33:44:55
   ```

---

## 4. Top 10 Placement & SOC Tier 1/2 Interview Questions

| # | Question | Senior Engineer Answer |
|---|---|---|
| **1** | Why do we need MAC addresses if we already have IP addresses? | IP addresses route packets across heterogeneous networks logically; MAC addresses deliver frames physically across a single hop/broadcast collision domain. |
| **2** | What RFC defines ARP and why is it inherently insecure? | RFC 826 (1982). Insecurity stems from being unauthenticated, trust-based, and accepting unsolicited replies. |
| **3** | How does Gratuitous ARP work? | A host broadcasts an ARP announcement for its own IP to detect IP conflicts and update neighbors' caches during boot. |
| **4** | What is the difference between ARP Spoofing and MAC Flooding? | ARP spoofing forges ARP replies to poison caches; MAC flooding fills the switch CAM table with random MACs to force it into hub mode (fail-open). |
| **5** | How do enterprise switches defeat ARP Poisoning? | Dynamic ARP Inspection (DAI) coupled with DHCP Snooping. |
| **6** | Can HTTPS protect against ARP Poisoning? | HTTPS protects data payload confidentiality and integrity, but does not stop the MITM from sniffing metadata, DNS queries, or executing SSL stripping/downgrades. |
| **7** | What Wireshark display filter isolates ARP poisoning? | `arp.duplicate-address-frame` |
| **8** | What happens to switch performance during a CAM table overflow? | The switch exhausts TCAM memory and begins broadcasting all unicast traffic out every port, degrading performance and compromising confidentiality. |
| **9** | What is IPv6's replacement for ARP? | Neighbor Discovery Protocol (NDP), which operates over ICMPv6 and supports Secure Neighbor Discovery (SEND). |
| **10** | How do you investigate an ARP poisoning alert in a SOC? | Check SIEM/NDR for duplicate MAC alerts, correlate with DHCP logs to identify the rogue physical port, and isolate the endpoint via 802.1X/NAC. |
