# **Week X - System and Network Enumeration**

## **Topics Covered**
- Basic system and network commands for reconnaissance.
- Tracing routes and analyzing network hops.
- Querying Active Directory for system and user enumeration.
- Checking DNS records and reverse lookups.

---

## **Assignments**

### **Assignment 1: System and Network Checks**
**Objective:** Use basic system commands to gather information about the local machine and its network configuration.

#### **Steps:**
1. Identify the currently logged-in user:
   ```bash
   whoami
   ```
2. Check the system hostname:
   ```bash
   hostname
   ```
3. Test external connectivity with a single ping:
   ```bash
   ping -n 1 google.com
   ```
4. Display IP address and network configuration:
   ```bash
   ipconfig
   ```

**Deliverable:**  
- Screenshot of command outputs showing system and network details.

---

### **Assignment 2: Pinging and Tracing Champlain.edu**
**Objective:** Verify connectivity and analyze the route to `champlain.edu`.

#### **Steps:**
1. Ping Champlain’s domain:
   ```bash
   ping champlain.edu
   ```
2. Trace the route and identify network hops:
   ```bash
   tracert champlain.edu
   ```
3. Record the number of hops and note any unusual delays.

**Deliverable:**  
- Screenshot of the `tracert` output with the number of hops recorded.

---

### **Assignment 3: Querying Active Directory from MGMT01**
**Objective:** Enumerate Windows machines and domain users from the Active Directory.

#### **Steps:**
1. List all Windows computers in the domain:
   ```powershell
   Get-ADComputer -Filter *
   ```
2. Enumerate domain users:
   ```powershell
   Get-ADUser -Filter *
   ```

**Deliverable:**  
- List of retrieved domain computers and users.

---

### **Assignment 4: DNS Record Lookup**
**Objective:** Identify DNS A records and perform a reverse lookup for PTR records.

#### **Steps:**
1. Find the A record for Champlain.edu:
   ```powershell
   nslookup champlain.edu
   ```
2. Perform a reverse lookup for an IP address (PTR record):
   ```powershell
   nslookup <IP-ADDRESS>
   ```

**Deliverable:**  
- Screenshot of DNS queries and PTR lookup results.

---

## **Notes**
- Tracing network routes helps identify latency and potential bottlenecks.
- Active Directory enumeration provides insight into domain structure.
- DNS records are crucial for verifying domain configurations.

---

[Back to Main Page](README.md)
