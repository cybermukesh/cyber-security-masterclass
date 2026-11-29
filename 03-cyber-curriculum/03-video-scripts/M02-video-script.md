# EPISODE 002 VIDEO SCRIPT: Layer 2 Revealed & ARP Poisoning

**Title**: I Intercepted My Local Network in 60 Seconds (ARP Poisoning & MITM Attacks Decoded)  
**Duration**: 11 mins 45 secs  
**Format**: Modern Retention Formula (15s Cold Open Hook -> 10s Official Intro -> Main Masterclass)

---

### [00:00 - 00:15] SECTION 1: THE COLD OPEN HOOK
*(Visual: Red glowing warning box over Wireshark stream displaying duplicate MAC entries. Split screen with attacker terminal).*

**Mukesh (Voiceover / On-Camera)**:
"Did you know that right now, anyone on the same Wi-Fi as you can redirect every single byte of your internet traffic into their laptop—without you ever seeing a warning? No malware. No password hacking. Just a 40-year-old flaw built into the foundation of how computers talk to each other. Welcome back to CyberMukesh. Today, we break down Layer 2 and execute a live ARP poisoning MITM attack."

---

### [00:15 - 00:25] SECTION 2: OFFICIAL CHANNEL INTRO
*(Visual: CyberMukesh YouTube Intro plays with authentic 3D CM emblem, high-energy impact sound design, and brand tagline: CYBER SECURITY • MADE SIMPLE).*

---

### [00:25 - 03:00] SECTION 3: THE LAYER 2 FOUNDATION (WHY MAC MATTERS)
*(Visual: Animated diagram transitioning from OSI Layer 3 IP to Layer 2 48-bit MAC addresses with OUI vendor prefixes).*

**Mukesh**:
"Before we exploit anything, you must understand why MAC addresses exist if we already have IP addresses. Think of your IP address like a postal address: Country, City, Street, House number. That gets the letter across oceans and highways. But once the postal carrier reaches your doorstep, how do they know which person inside the house gets the letter? That is the MAC address: the physical, hardware-burned identity of the network card.

Every single network frame on Ethernet or Wi-Fi needs an Address Resolution Protocol—or ARP—request. 'Who has 192.168.1.1? Tell 192.168.1.50.' And this is where the entire architecture breaks down."

---

### [03:00 - 06:30] SECTION 4: THE 1982 FLAW (RFC 826 INSECURITY)
*(Visual: Dissection of RFC 826 text highlighting statelessness and absence of authentication).*

**Mukesh**:
"ARP was drafted in 1982 under RFC 826. Back then, networks consisted of trusted university research labs. Nobody anticipated rogue laptops in coffee shops. 
Here are the two critical weaknesses that make ARP poisoning possible:
First, ARP is completely stateless and unauthenticated. There is no cryptographic handshake, no signature, no verification.
Second, computers accept what we call 'Gratuitous ARP replies'. If an attacker machine sends an unprompted message saying, 'Hey, the default gateway router is now at my MAC address,' your computer blindly updates its ARP cache without asking questions."

---

### [06:30 - 09:30] SECTION 5: LIVE PACKET DISSECTION & WIRESHARK ANALYSIS
*(Visual: Wireshark capture with filter `arp.duplicate-address-frame`. Attacker machine poisoning ARP cache).*

**Mukesh**:
"Let us inspect the live capture. Look at packet number 142. We see two distinct MAC addresses claiming ownership of IP `192.168.1.1`. Notice Wireshark flags this with a black and red expert warning: 'Duplicate IP address detected for 192.168.1.1'.
The attacker machine has poisoned the victim's ARP table, and at the exact same moment, poisoned the router's ARP table. All upload traffic flows from the victim to the attacker, and all download traffic flows from the router through the attacker before forwarding. This is a full bidirectional Man-In-The-Middle."

---

### [09:30 - 11:45] SECTION 6: ENTERPRISE DEFENSE & TOP INTERVIEW QUESTIONS
*(Visual: Cisco Dynamic ARP Inspection (DAI) topology, DHCP Snooping table, and static ARP commands).*

**Mukesh**:
"How do top security teams prevent this? In enterprise SOCs and campus networks, we don't rely on trust.
1. **Dynamic ARP Inspection (DAI)** on managed switches. The switch maintains a trusted DHCP snooping database. If a rogue device sends an ARP reply claiming to be the default gateway, the switch immediately drops the packet and disables the port.
2. **Static ARP entries** on critical servers so hardware bindings can never be overwritten dynamically.

If you are interviewing for a SOC Analyst or Network Security role, here is your question: 'Does HTTPS protect you from ARP Poisoning?'
The answer: HTTPS protects payload encryption, but it does NOT protect against metadata leaks, DNS spoofing, or SSL stripping. Always explain the difference between Layer 2 interception and Layer 7 encryption.

All notes, Wireshark PCAPs, and lab setup commands are live on our official GitHub repository. Hit subscribe, drop your questions in the comments, and I will see you in Episode 003!"
