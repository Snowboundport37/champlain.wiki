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



#### **4. Click "Save Page"**
- After saving, **copy the URL of the Wiki page** and submit it for Deliverable 8.

---

### **📌 Deliverable 9: Write Your Reflection**
#### **1. Create a New Wiki Page**
- Click **"New Page"** in the **Wiki** section.
- Name it **"DNS Enumeration Reflection"**.

#### **2. Add the Following Content**
Copy and paste this into the **wiki editor**:
```markdown
# DNS Enumeration Reflection

## What I Learned
During this lab, I explored multiple techniques for DNS enumeration. I learned:
- How to scan a **/24 network for open DNS servers** using a **Bash script**.
- How to perform **reverse lookups** using the `host` command.
- How to use **Nmap** for port scanning and DNS discovery.
- How to attempt a **zone transfer** and extract useful information.

## Challenges Faced
One of the challenges I faced was:
- **GitHub Authentication Issues:** I had to configure SSH keys and personal access tokens to push my scripts.
- **Slow Scanning:** My first Bash script was slow, but I improved it using **parallel processing**.

## Scripts and Commands Used
Here are the scripts and commands I used:
- **[DNS Scan Script](https://github.com/Snowboundport37/champlain/blob/main/dns_scan_fast.sh)**
- **[Reverse Lookup Script](https://github.com/Snowboundport37/champlain/blob/main/dns_reverse_lookup.sh)**
- **Nmap Commands:**
  ```bash
  nmap -p 53 --open -Pn -oG dns-servers2.txt 10.0.5.0/24
  grep "53/open" dns-servers2.txt | awk '{print $2}'


#### **3. Click "Save Page"**
- After saving, **copy the URL of the Wiki page** and submit it for Deliverable 9.

---

### **✅ Final Submission Checklist**
✔ **Deliverable 8:** Submit the **GitHub Wiki Page URL** (DNS Enumeration).  
✔ **Deliverable 9:** Submit the **Reflection Wiki Page URL**.  
✔ **Ensure all scripts and files are in your GitHub repo**.  
✔ **Take screenshots of script outputs and GitHub repository**.  

---

🚀 **You're Done!** Let me know if you need any final tweaks! 🎉🔥

