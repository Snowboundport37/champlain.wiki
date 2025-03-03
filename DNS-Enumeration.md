# DNS Enumeration Lab

## 1. /24 Port Scanner
- **Script:** [dns_scan_fast.sh](https://github.com/Snowboundport37/champlain/blob/main/dns_scan_fast.sh)
- **Purpose:** This script scans a /24 subnet for open DNS servers on port 53.
- **Command to Run:**
  ```bash
  ./dns_scan_fast.sh 10.0.5 53

2. Reverse Lookup
Script: [dns_reverse_lookup.sh](https://github.com/Snowboundport37/champlain/blob/main/dns_reverse_lookup.sh)
Purpose: This script resolves IPs to domain names using a specific DNS server.
Command to Run:

./dns_reverse_lookup.sh 10.0.5 10.0.5.22

2. Reverse Lookup
Script: [dns_reverse_lookup.sh](https://github.com/Snowboundport37/champlain/blob/main/dns_reverse_lookup.sh)
Purpose: This script resolves IPs to domain names using a specific DNS server.
Command to Run:

./dns_reverse_lookup.sh 10.0.5 10.0.5.22
3. Nmap Scans
Command to Find DNS Servers:

nmap -p 53 --open -Pn -oG dns-servers2.txt 10.0.5.0/24
grep "53/open" dns-servers2.txt | awk '{print $2}'
Command for Reverse Lookup:

nmap -sL -R --dns-servers 10.0.5.22 10.0.5.0/24 | grep "Nmap scan report" | awk '{print $5}'
4. Zone Transfer
Command to Find Name Servers:

dig ns zonetransfer.me
Command to Attempt Zone Transfer:

dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt
Command to Extract IPs:

cat zt.txt | grep -E "IN\s+A" | awk '{print $1, $5}'
🔗 Links
[GitHub Repository](https://github.com/Snowboundport37/champlain)
[DNS Scan Script](https://github.com/Snowboundport37/champlain/blob/main/dns_scan_fast.sh)
[Reverse Lookup Script](https://github.com/Snowboundport37/champlain/blob/main/dns_reverse_lookup.sh)

