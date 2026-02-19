# Incident Analysis Walkthrough (GitHub Version)

## Overview
This document explains step-by-step how the tcpdump logs were analyzed and how the network protocols were identified.

---

# Step 1: Understanding the Log Format

Each tcpdump line follows this format:

`timestamp  protocol  source > destination: details`

Example:

`14:18:32.192571 IP your.machine.52444 > dns.google.domain`

Breakdown:
- Timestamp → 14:18:32.192571
- Source → your.machine using port 52444
- Destination → dns.google (domain = port 53)
- Protocol → IP (IPv4)

---

# Step 2: Identifying DNS Activity

Log Entry:

`A? yummyrecipesforme.com`

This means:
- The host requested an A record (IPv4 address).
- DNS response returned: 203.0.113.22

Conclusion:
DNS protocol (Application Layer) was used for domain resolution.

This same process occurred later for:
- greatrecipesforme.com → 192.0.2.17

---

# Step 3: Identifying TCP Connection Establishment

The following flags were observed:

- [S] → SYN
- [S.] → SYN-ACK
- [.] → ACK

This sequence represents the TCP three-way handshake.

Conclusion:
A TCP connection was successfully established.

---

# Step 4: Identifying HTTP Activity

Log Entry:

`HTTP: GET / HTTP/1.1`

This confirms:
- The client requested the root webpage (/)
- Protocol used: HTTP
- Port used: 80

Port 80 indicates unencrypted HTTP traffic.

---

# Step 5: Identifying Continued Traffic

The logs indicate:

"<a lot of traffic on port 80>"

This suggests:
- Additional HTTP objects were transmitted
- Possible webpage content, scripts, or redirects

---

# Final Protocol Identification

Protocols Observed:

1. DNS (Application Layer)
2. TCP (Transport Layer)
3. HTTP (Application Layer)

TCP/IP Model Mapping:

- Application Layer → DNS, HTTP
- Transport Layer → TCP
- Internet Layer → IP

---

# Key Takeaways

- DNS resolves domain names to IP addresses.
- TCP establishes reliable communication.
- HTTP transfers web content over port 80.
- The logs clearly show outbound web activity initiated by the host.

This structured analysis method can be reused for future packet investigations.

