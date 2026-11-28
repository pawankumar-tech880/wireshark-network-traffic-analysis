# Network Traffic Analysis & Investigation Using Wireshark

## 1. Practical Implementation

### Practical 1: Basic Network Packet Capturing

**Objective:** To capture live network traffic and understand packet-level communication.

**Command Used:**
`ping -c 4 google.com`

**Wireshark Filter:**
`icmp`

**Observation:** ICMP packets were captured and their source and destination IP addresses were observed.

**Result:** Successfully captured and viewed network packets using Wireshark.

**Screenshot:** `01_Packet_Capturing/`

---

### Practical 2: DNS Traffic Analysis

**Objective:** To understand DNS queries and responses.

**Commands Used:**
- `nslookup google.com`
- `nslookup github.com`

**Wireshark Filter:**
`dns`

**Observation:** DNS query and response packets were analyzed. Domain names and resolved IP addresses were observed.

**Result:** Successfully analyzed DNS request and response traffic.

**Screenshot:** `02_DNS_Analysis/`

---

### Practical 3: TCP Three-Way Handshake Analysis

**Objective:** To understand how a TCP connection is established.

**Command Used:**
`curl https://example.com`

**Wireshark Filter:**
`tcp.flags.syn == 1`

**Observation:** SYN, SYN-ACK and ACK packets were examined.

**Result:** Understood the TCP three-way handshake process.

**Screenshot:** `03_TCP_Handshake/`

---

### Practical 4: Source and Destination IP Investigation

**Objective:** To identify source and destination IP addresses in network packets.

**Command Used:**
`ping -c 4 8.8.8.8`

**Wireshark Filter:**
`ip.addr == 8.8.8.8`

**Observation:** Source IP, destination IP and ICMP protocol information were examined.

**Result:** Successfully identified IP addresses in captured packets.

**Screenshot:** `04_IP_Investigation/`

---

### Practical 5: Port Analysis

**Objective:** To identify TCP ports used during network communication.

**Command Used:**
`curl https://example.com`

**Wireshark Filter:**
`tcp.port == 443`

**Observation:** TCP communication over port 443 was observed.

**Result:** Understood how port numbers help identify network services.

**Screenshot:** `05_Port_Analysis/`

---

### Practical 6: Nmap Port Scanning Detection

**Objective:** To observe TCP SYN packets generated during a port scan.

**Command Used:**
`sudo nmap -sS -p 1-1000 127.0.0.1`

**Wireshark Filter:**
`tcp.flags.syn == 1 && tcp.flags.ack == 0`

**Observation:** Multiple TCP SYN packets targeting different ports were observed.

**Result:** Understood how basic port scanning activity can be identified using Wireshark.

**Screenshot:** `06_Nmap_Scanning/`

---

### Practical 7: TCP Reset (RST) Analysis

**Objective:** To understand TCP Reset packets.

**Command Used:**
`nc -zv 127.0.0.1 9999`

**Wireshark Filter:**
`tcp.flags.reset == 1`

**Observation:** TCP RST packets were captured after attempting to connect to a closed port.

**Result:** Understood how TCP connections can be reset.

**Screenshot:** `07_TCP_Reset/`

---

### Practical 8: DHCP Traffic Analysis

**Objective:** To understand how DHCP assigns IP addresses to network devices.

**Wireshark Filter:**
`dhcp`

**Observation:** DHCP Discover, Offer, Request and ACK messages were identified.

**Result:** Understood the DHCP DORA process.

**Screenshot:** `08_DHCP_Analysis/`

---

### Practical 9: DNS Anomaly Detection

**Objective:** To identify DNS error responses.

**Command Used:**
`nslookup nonexistentdomain123456.com`

**Wireshark Filter:**
`dns.flags.rcode == 3`

**Observation:** NXDOMAIN responses were observed for a non-existent domain.

**Result:** Understood how NXDOMAIN responses can be identified during DNS traffic analysis.

**Screenshot:** `09_DNS_Anomaly/`

---

## 2. Additional Practice

Apart from the main practical exercises, I also explored:

- UDP Traffic Analysis
- ARP Traffic Analysis
- ICMP Analysis
- TLS/HTTPS Traffic Capture
- TCP Retransmission Analysis

## 3. Investigation Findings

During the practical exercises, different types of network traffic were captured and analyzed.

The investigation helped identify DNS queries, TCP connection establishment, IP addresses, port numbers, DHCP messages, TCP reset packets and DNS error responses.

Nmap-generated SYN traffic was also examined to understand basic port scanning behavior.

## 4. Results and Analysis

All nine main practical exercises were performed in the Kali Linux lab environment.

Wireshark display filters helped isolate specific network protocols and packets. These exercises provided practical understanding of network communication and basic traffic investigation.

## 5. Conclusion

This project helped me gain practical experience in network traffic analysis using Wireshark.

I learned how to capture packets, analyze different protocols, identify IP addresses and ports, and recognize basic network activities.

These practical exercises helped me build a foundation in network security monitoring and SOC Analyst-related skills.

## 6. References

- Wireshark Official Documentation
- Nmap Official Documentation
- Kali Linux Official Documentation
