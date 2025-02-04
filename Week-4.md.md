# Activity 4.1 - Exploiting Cupcake

## Objective
The purpose of this activity is to understand the steps involved in reconnaissance, assessment, exploitation, privilege escalation, and achieving a foothold on a system.

The target system is **cupcake.shire.org** at **10.0.5.23**.

---

## Part 1 - Active Recon (20 minutes)
### **Steps:**
1. Scan the target's top 100 TCP ports to identify open ports.
2. Run a follow-up scan on open ports to detect service versions.
3. Examine any publicly accessible applications.
4. Research the identified services and determine:
   - Related operating system
   - Release version
   
### **Deliverables:**
- **Deliverable 1:** Screenshot of your version detection scan.
- **Deliverable 2:** Report on publicly accessible applications.
- **Deliverable 3:** Findings on OS and service releases, including research methodology.

💡 **Pause here until instructed to continue.**

---

## Part 2 - Dealing with Targets and Scans (10 minutes)
### **Prerequisites:**
Install `nmaptocsv` for organizing scan results:
```bash
sudo apt update
sudo apt install python3-pip
sudo pip install nmaptocsv
```

### **Deliverables:**
- **Deliverable 4:** Screenshot of your exported Google Sheet containing `nmap` scan results for **cupcake** (including version detection).

---

## Part 3 - Vulnerability Detection (10 minutes)
### **Steps:**
1. Research potential remote vulnerabilities based on:
   - OS version
   - Web service information
2. Use **Google** and **Exploit-DB** to find vulnerabilities.

### **Deliverables:**
- **Deliverable 5:** List of potential remote vulnerabilities.

💡 **Pause here until instructed to continue.**

---

## Part 4 - Remote Code Execution Vulnerability
### **Steps:**
1. Confirm vulnerabilities manually and using `nmap` scripts.
2. Identify the target’s running kernel version:
   ```bash
   uname -r
   ```
3. Investigate system files and network interfaces:
   - `/etc/passwd`
   - Web server CGI scripts
   - `ifconfig`

### **Deliverables:**
- **Deliverable 6:** Screenshot of `uname -r` output.
- **Deliverable 7:** Screenshots of:
  - `/etc/passwd`
  - Web server code
  - `ifconfig` results

---

## Part 5 - The Foothold
### **Steps:**
1. Generate a password list using `rockyou.txt`:
   ```bash
   zcat /usr/share/wordlists/rockyou.txt.gz | grep -i <search_term> > password_list.txt
   ```
2. Use `hydra` to brute-force SSH login:
   ```bash
   hydra -l <username> -P password_list.txt ssh://10.0.5.23
   ```

### **Deliverables:**
- **Deliverable 8:** Screenshot showing password list generation.
- **Deliverable 9:** Screenshots of:
  - Successful `hydra` attack.
  - SSH login session.
  - `user-flag.txt` contents.

---

## Part 6 - Root Compromise
### **Steps:**
1. Use a privilege escalation exploit.
2. Verify root access:
   ```bash
   id
   cat /root/root-flag.txt
   ```

### **Deliverables:**
- **Deliverable 10:** Screenshot of `id` output and `root-flag.txt` contents.

---

## Part 7 - Tech Journal
### **Deliverables:**
- **Deliverable 11:** Link(s) to technical documentation covering:
  - Service version identification
  - Parsing `nmap` results using `nmaptocsv`
  - Remote code execution techniques
  - Password list generation and SSH brute force attack
  - File transfer techniques (e.g., `wget`, `python` HTTP server)
  - Privilege escalation exploit execution
- **Deliverable 12:** Reflection on techniques that were challenging or require further research.

---

## Important Notes
💣 **Shared Target:**
- Do **not** modify flags or passwords unless necessary.
- Clean up any dropped files.
- Use a separate directory for your work.
- If the system is compromised, revert it to **ExploitReady** state in vCenter.

💡 **Other Exploit Paths:** Feel free to explore alternate attack methods.

---

[Back to Main Page](README.md)