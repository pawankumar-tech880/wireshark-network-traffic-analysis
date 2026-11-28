# Network Traffic Analysis – Investigation Findings

## 1. DNS Traffic
DNS queries and responses were captured. Domain names and resolved IP addresses were observed during the analysis.

## 2. TCP Three-Way Handshake
SYN, SYN-ACK and ACK packets were identified, showing the TCP connection establishment process.

## 3. IP Address Investigation
Source and destination IP addresses were examined in captured ICMP packets.

## 4. Port Analysis
TCP port 443 traffic was observed during HTTPS communication.

## 5. Nmap Port Scanning
Multiple TCP SYN packets targeting different ports were observed during the Nmap scan of the local system.

## 6. TCP Reset Analysis
TCP RST packets were captured after attempting to connect to a closed local port.

## 7. DHCP Analysis
DHCP Discover, Offer, Request and ACK messages were identified, demonstrating the DORA process.

## 8. DNS Anomaly Detection
An NXDOMAIN response was observed after requesting a non-existent domain.

## 9. Basic Packet Capturing
ICMP packets generated through the ping command were captured and examined.

## Overall Findings

The practical exercises helped me understand normal network communication and identify different types of network packets using Wireshark.

I also learned how basic network activities, such as port scanning and DNS errors, can be investigated through packet analysis.
