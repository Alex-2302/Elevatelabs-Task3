# Cyber Security Internship – Task 3  
## Networking Basics for Cyber Security

###  Task Objective
The objective of this task is to understand basic networking concepts and analyze live network traffic using **Wireshark Graphical User Interface (GUI)**. This task helps build a foundation for traffic analysis and cybersecurity monitoring.

---

## Tools Used
- **Primary Tool:** Wireshark (GUI)
- **Alternatives (not used):** tcpdump, Microsoft Network Monitor

---

##  Concepts Covered
- IP Address
- MAC Address
- TCP and UDP
- DNS (Domain Name System)
- Packet Sniffing
- HTTP vs HTTPS
- TCP Three-Way Handshake

---

##  Task Activities Performed

1. Installed Wireshark and captured live network traffic
2. Applied protocol-based filters:
   - `tcp`
   - `http`
   - `dns`
3. Observed TCP traffic and understood how TCP ensures reliable communication
4. Analyzed HTTP traffic to identify plain-text data
5. Compared HTTP and HTTPS to understand encryption
6. Captured and analyzed DNS queries and responses
7. Studied packet sniffing and its importance in cybersecurity
8. Documented observations in simple language

---

##  Analysis Summary

### TCP Analysis
- TCP is a connection-oriented protocol
- Ensures reliable data transfer
- Uses a three-way handshake (SYN, SYN-ACK, ACK)

### HTTP Analysis
- HTTP traffic is transmitted in plain text
- Data such as URLs and headers are visible
- Considered insecure for sensitive communication

### DNS Analysis
- DNS resolves domain names into IP addresses
- Uses UDP port 53
- Queries and responses were observed in Wireshark

### HTTP vs HTTPS
| HTTP | HTTPS |
|----|------|
| Plain text | Encrypted |
| Insecure | Secure |
| Vulnerable to sniffing | Protected using TLS |

---

##  Interview Questions & Answers

**1. What is TCP handshake?**  
The TCP handshake is a three-step process (SYN, SYN-ACK, ACK) used to establish a reliable connection.

**2. Difference between TCP and UDP?**  
TCP is reliable and connection-oriented, while UDP is faster and connectionless.

**3. What is DNS?**  
DNS converts domain names into IP addresses.

**4. What is packet sniffing?**  
Packet sniffing is the process of capturing and analyzing network packets.

**5. Why is HTTPS more secure than HTTP?**  
HTTPS encrypts data using TLS, preventing attackers from reading the data.

---


