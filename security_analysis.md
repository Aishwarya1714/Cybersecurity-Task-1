# Network Security Analysis
## Scope and evidence
Nmap 7.993 was used to examine the local subnet 192.168.0.0/24 and localhost. The December 12 text reports show eight open TCP ports across four active hosts in the network SYN scan. December 13 screenshots show nine open ports across four hosts. The additional port is 5357/tcp on the laptop.

## Potential risks and recommended controls
| TCP port | Reported service | Potential risk | Recommended control |
|---|---|---|---|
| 22 | SSH | Unauthorized remote administration | Restrict management access and use strong authentication |
| 80 | HTTP | Unencrypted management traffic | Prefer HTTPS and restrict management interfaces |
| 443 | HTTPS | Weak TLS or outdated software | Maintain firmware and secure TLS settings |
| 1900 | UPnP | Unnecessary discovery or control exposure | Verify service identity and disable unused UPnP functionality |
| 135 | MSRPC | Unauthorized access to RPC services | Restrict inbound access using host firewall rules |
| 139 | NetBIOS | Information disclosure or unnecessary legacy sharing | Disable legacy NetBIOS where not required |
| 445 | Microsoft-DS / SMB | Unauthorized file sharing access | Restrict sharing to trusted hosts, patch Windows and disable SMBv1 if present |
| 3306 | MySQL | Unauthorized database access | Restrict network binding and firewall access; use least privilege and strong credentials |
| 5357 | WSDAPI | Unnecessary device discovery exposure | Review network discovery requirements and restrict access if unnecessary |

## Observations
- The gateway reported four open TCP ports on both dates; TCP 53 was closed.
- The laptop reported four open TCP ports on December 12 and five on December 13 in the network scan.
- Two other hosts each had all 1000 examined TCP ports filtered on both network scans. Filtering does not prove the absence of services.
- Localhost had three open ports on December 12 and four on December 13. Port 139 was observed on the Wi-Fi address but not localhost.
- December 13 localhost service detection identified Microsoft Windows RPC and MySQL 8.0.46. Microsoft-DS and WSDAPI were tentative identifications (marked with question marks by Nmap).
- Discovery found five hosts on December 12 and four on December 13. Network membership or responsiveness may have changed; the exact reason is unknown.

## Recommended priorities
1. Review whether MySQL, SMB and legacy sharing need to be accessible from other local devices.
2. Restrict router administration to trusted devices and review unused services.
3. Review firewall and network discovery settings without disrupting necessary functionality.
4. Keep operating systems, applications and router firmware updated; repeat authorized scans after configuration changes to verify exposure.

## Limitations
- Only the default 1000 TCP ports per responding host were examined; UDP and remaining TCP ports were not scanned.
- Network scan service labels are based on Nmap port mappings, not independently confirmed application identities.
- Version detection was performed only on localhost on December 13; the reported version does not establish vulnerability status.
- No exploitation or vulnerability confirmation was performed.
- Local reachability does not establish internet-facing exposure.
- Scan results represent snapshots and may change with device availability, firewall policy and running services.

## Conclusion
The latest network scan recorded 9 open, 996 closed and 2995 filtered TCP port observations across four hosts. Comparing two sessions illustrates that network exposure is dynamic. The identified services warrant configuration review, but no confirmed vulnerabilities can be inferred from these scans alone.
