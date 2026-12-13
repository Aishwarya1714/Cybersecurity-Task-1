# Task 1: Scan Your Local Network for Open Ports
## Elevate Labs – Cyber Security Internship

### Objective
Discover active hosts and accessible TCP services using Nmap, interpret port states and assess potential security risks on an authorized local network.

### Tools and environment
- Nmap 7.993, Npcap 1.90, Windows Command Prompt
- Wi-Fi IPv4: 192.168.0.225; subnet mask: 255.255.255.0
- Default gateway: 192.168.0.1; target subnet: 192.168.0.0/24 (256 addresses, 254 conventional usable host addresses)

### Methodology
1. Verified installation with `nmap --version`.
2. Identified the active Wi-Fi interface and subnet using `ipconfig`.
3. Discovered active hosts using `nmap -sn 192.168.0.0/24`.
4. Examined localhost using `nmap -sS 127.0.0.1`.
5. Scanned the local subnet using `nmap -sS 192.168.0.0/24`.
6. Performed localhost service detection using `nmap -sV 127.0.0.1` on December 13.
7. Retained original December 12 text reports (saved using `-oN`) and December 13 screenshot evidence; compared results and assessed risks.

### Results: comparison of scan sessions
| Metric | Dec 12, 2026 | Dec 13, 2026 |
|---|---:|---:|
| Addresses targeted | 256 | 256 |
| Hosts discovered (-sn) | 5 | 4 |
| Hosts up during SYN scan | 4 | 4 |
| TCP port observations (network SYN scan) | 4000 | 4000 |
| Open | 8 | 9 |
| Closed | 997 | 996 |
| Filtered | 2995 | 2995 |
| Network SYN scan duration | 17.53 s | 41.61 s |
| Localhost open ports | 3 | 4 |

### Latest network scan findings (December 13)
| Host | Open TCP ports and reported services | Closed | Filtered |
|---|---|---:|---:|
| 192.168.0.1 | 22 SSH, 80 HTTP, 443 HTTPS, 1900 UPnP | 1 | 995 |
| 192.168.0.174 | None observed | 0 | 1000 |
| 192.168.0.238 | None observed | 0 | 1000 |
| 192.168.0.225 | 135 MSRPC, 139 NetBIOS, 445 Microsoft-DS, 3306 MySQL, 5357 WSDAPI | 995 | 0 |

TCP port 53 on the gateway was closed. Port 5357 was newly observed on the laptop compared with December 12. The additional host 192.168.0.143 appeared in the earlier discovery scan but not in either network SYN scan. Host availability, service activity and filtering may change; the precise causes were not established.

### Localhost service detection (December 13)
| TCP port | Reported service | Version or identification |
|---|---|---|
| 135 | msrpc | Microsoft Windows RPC |
| 445 | microsoft-ds? | Tentative identification |
| 3306 | mysql | MySQL 8.0.46 |
| 5357 | wsdapi? | Tentative identification |

Localhost had four open and 996 closed TCP ports. Service detection took 11.91 seconds. Port 139 appeared in the network scan but not the localhost scan; interface binding and filtering may explain this difference, but were not verified.

### Understanding port states
- Open: a service accepts connections on the port.
- Closed: the host responds, but no service accepts connections on that port.
- Filtered: Nmap cannot determine whether the port is open because probes or responses may be blocked or lost.
- TCP SYN scanning sends SYN probes and interprets responses without completing a normal TCP connection to an open port.

### Evidence
- `host_discovery.txt`: original December 12 discovery report.
- `network_scan.txt`: original December 12 network SYN report.
- `scan_results.txt`: original December 12 localhost report.
- `screenshots/`: December 13 installation, configuration, discovery, localhost, network and service detection evidence.
- [Security analysis](security_analysis.md): potential risks, recommendations and limitations.

### Learning outcomes and conclusion
This exercise demonstrated subnet identification, host discovery, TCP SYN scanning, service enumeration and interpretation of changing network conditions. The latest network scan identified four active hosts and nine open TCP ports. Restricting unnecessary services and maintaining secure configurations can reduce exposure. Open ports alone do not prove vulnerabilities; default service labels and tentative version detections require further verification.

### Ethical scope
For educational use only. Scan only networks and devices for which authorization has been obtained. No exploitation was performed. Redact personal identifiers and MAC addresses before public sharing.

## Practical Implementation and Evidence

### 1. Nmap Installation Verification
Verification of Nmap 7.993 and Npcap installation.

![Nmap Version](01_Nmap_Version.png)

### 2. Local Network Configuration
Identification of the local IPv4 address, subnet mask and default gateway.

![Network Configuration](02_Network_Configuration.png)

### 3. Active Host Discovery
Identification of four active hosts within the local network during the December 13 scan.

![Host Discovery](03_Host_Discovery.png)

### 4. Localhost TCP SYN Scan
Identification of four open TCP ports on the local system.

![Localhost Scan](04_Localhost_Scan.png)

### 5. Local Network TCP SYN Scan
Identification of nine open, 996 closed and 2995 filtered TCP port observations across four active hosts.

![Network Scan](05_TCP_SYN_Scan.png)

### 6. Service and Version Detection
Additional service enumeration, including Microsoft Windows RPC and MySQL 8.0.46.

![Service Detection](06_Service_Detection.png)

## Privacy and Ethical Considerations

All scans were conducted for educational purposes within an authorized local network. Sensitive identifiers, including MAC addresses and personal system information, have been redacted from publicly shared evidence. Technical findings remain unchanged. No exploitation or unauthorized access was performed.

The December 12 text reports are redacted copies of Nmap-generated outputs. The December 13 service detection text report is a transcription of the corresponding screenshot.

## Scan Reports and Documentation

- [Host Discovery Report](host_discovery.txt)
- [Network Scan Report](network_scan.txt)
- [Localhost Scan Report](scan_results.txt)
- [Service Detection Report](service_detection.txt)
- [Detailed Security Analysis](security_analysis.md)

## References

- [Official Nmap Documentation](https://nmap.org/docs.html)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Nmap Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html)
- [Nmap Service and Version Detection](https://nmap.org/book/man-version-detection.html)
