# Network Scanning & Packet Sniffing — Nmap, Ping, Traceroute & Wireshark

A hands-on walkthrough of core network reconnaissance and traffic analysis techniques using **Ping, Traceroute, Nmap, and Wireshark**. Covers host discovery, port scanning, OS fingerprinting, and deep packet inspection including TCP flag analysis and HTTPS vs HTTP traffic comparison.

---

## Tools & Environment

| Tool | Purpose |
|------|---------|
| Ping | Host availability and latency testing |
| Traceroute | Network path and hop analysis |
| Nmap | Port scanning, service detection, OS fingerprinting |
| Wireshark | Packet capture and traffic analysis |
| Kali Linux | Attacker/analyst platform |

---

## Part A — Network Scanning

### Step 1 — Initial Setup

Configured the network environment and verified connectivity before scanning:

![screenshot-01](screenshots/screenshot-01.png)

---

### Step 2 — Ping — Host Discovery & Latency

Used `ping` to verify that target hosts are reachable and measure round-trip latency:

```bash
ping <target-ip>
```

![screenshot-02](screenshots/screenshot-02.png)

![screenshot-03](screenshots/screenshot-03.png)

![screenshot-04](screenshots/screenshot-04.png)

![screenshot-05](screenshots/screenshot-05.png)

---

### Step 3 — Traceroute — Network Path Analysis

Used `traceroute` to map the full network path between the source and destination, revealing each hop along the route:

```bash
traceroute <target>
```

Each line represents one hop — showing the router IP and round-trip time. Asterisks (`* * *`) indicate hops where no response was received within the timeout period, which commonly occurs when routers are configured to drop probe packets.

![screenshot-06](screenshots/screenshot-06.png)

![screenshot-07](screenshots/screenshot-07.png)

![screenshot-08](screenshots/screenshot-08.png)

![screenshot-09](screenshots/screenshot-09.png)

![screenshot-10](screenshots/screenshot-10.png)

---

### Step 4 — Nmap — Port Scanning & OS Fingerprinting

Ran Nmap scans to discover open ports, identify running services, and fingerprint the target operating system:

```bash
nmap -sV -O <target-ip>
```

![screenshot-11](screenshots/screenshot-11.png)

![screenshot-12](screenshots/screenshot-12.png)

![screenshot-13](screenshots/screenshot-13.png)

**Scan Results — Linux Server:**
- **Port 22 (SSH)** — OpenSSH
- **Port 80 (HTTP)** — Apache
- **Port 443 (HTTPS)** — Apache
- **OS** — Linux

![screenshot-14](screenshots/screenshot-14.png)

![screenshot-15](screenshots/screenshot-15.png)

![screenshot-16](screenshots/screenshot-16.png)

---

## Part B — Packet Sniffing with Wireshark

### Step 5 — Capture & Analyze Traffic

Launched Wireshark and captured live network traffic to analyze packet-level details:

![screenshot-17](screenshots/screenshot-17.png)

![screenshot-18](screenshots/screenshot-18.png)

**Destination IP identified:** `20.225.32.183`

---

### Step 6 — HTTP Header Analysis

Inspected HTTP request headers to identify the browser software client:

![screenshot-19](screenshots/screenshot-19.png)

![screenshot-20](screenshots/screenshot-20.png)

**Findings:**
- **Browser:** Mozilla/5.0
- **OS:** Linux x86_64 (64-bit)

---

### Step 7 — TCP Flag Analysis

Analyzed TCP flags present in the captured packets:

![screenshot-21](screenshots/screenshot-21.png)

| Flag | Meaning |
|------|---------|
| **SYN** | Initiates a new TCP connection |
| **ACK** | Acknowledges receipt of data |
| **PSH** | Pushes data immediately without buffering |

![screenshot-22](screenshots/screenshot-22.png)

![screenshot-23](screenshots/screenshot-23.png)

![screenshot-24](screenshots/screenshot-24.png)

![screenshot-25](screenshots/screenshot-25.png)

![screenshot-26](screenshots/screenshot-26.png)

---

### Step 8 — HTTPS vs HTTP — Credential Visibility

Tested whether login credentials submitted over HTTPS are visible in Wireshark:

**Result:** Canvas login credentials did **not** appear in the packet capture because the communication uses **HTTPS**, which encrypts the request before transmission. In contrast, credentials submitted over plain **HTTP** would be fully visible in Wireshark as cleartext — making HTTPS essential for protecting sensitive data in transit.

---

## Key Takeaways

- Ping and Traceroute are fast, lightweight tools for mapping network topology and identifying connectivity issues
- Nmap provides a detailed picture of the attack surface — open ports, services, and OS — in a single scan
- Wireshark enables deep packet inspection including protocol analysis, TCP state tracking, and header extraction
- HTTPS encrypts credentials in transit — HTTP does not, making unencrypted traffic a critical security risk
- Restricting open ports, keeping services patched, and deploying IDS are essential defenses against network-based attacks

---

## Disclaimer

All scanning and packet capture activities were performed in a controlled lab environment on systems owned by the tester. These techniques must only be used on systems you own or have explicit authorization to test.
