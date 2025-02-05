# Lab: Network Management

## Overview
In this lab, we will configure SNMP services on `fw01`, `web01`, and `ad01`, and set up a network monitoring system on `nmon01`. The objective is to establish SNMP-based monitoring across the environment and validate connectivity and functionality.

---

## Prerequisites
- `web01` is configured with:
  - **IP**: `10.0.5.200/24`
  - **Hostname**: `web01-yourname`
  - **AD**: Not joined
  - **DNS**: Resolving correctly
- Active Directory (AD01) and DNS names are resolving.
- All VMs are accessible via SSH or Remote Desktop.

---

## Steps

### Step 1: Configure `fw01` SNMP Service
1. **Enable SNMP Service**:
   - Navigate to the SNMP settings in the pfSense WebUI (`https://10.0.5.2`).
   - Enable the SNMP Daemon.
   - Set the following values:
     - **System Contact**: `yourname`
     - **Community String**: `SYS265`
     - **Bind Interface**: `LAN`
   - Save the changes.

2. **Restart SNMP Service**:
   - In the pfSense WebUI, restart the SNMP service.

3. **Verify SNMP**:
   - Use `nmon01` to query `fw01`:
     ```bash
     snmpwalk -Os -c SYS265 -v2c fw01-yourname system
     ```
   - Take a screenshot of the output for **Deliverable 1**.

---

### Step 2: Configure `nmon01`
1. **Set Up Networking**:
   - IP: `10.0.5.11/24`
   - Gateway: `10.0.5.2`
   - DNS: `10.0.5.5`
   - Hostname: `nmon01-yourname`
   - Add domain to the search suffix in the network configuration.

2. **Harden Security**:
   - Disable root SSH access.
   - Create a named sudo user.

3. **Install SNMP Tools**:
   - Install the SNMP client:
     ```bash
     sudo apt install snmp snmp-mibs-downloader -y
     ```
   - Test SNMP connectivity:
     ```bash
     snmpwalk -Os -c SYS265 -v2c fw01-yourname system
     ```

---

### Step 3: Install SNMPD on `web01`
1. **Install SNMP Server**:
   - Install `net-snmp`:
     ```bash
     sudo dnf install net-snmp net-snmp-utils -y
     ```

2. **Backup Configuration**:
   - Create a backup of the default configuration:
     ```bash
     sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak
     ```

3. **Create New Configuration**:
   - Edit the SNMP configuration file:
     ```bash
     sudo nano /etc/snmp/snmpd.conf
     ```
   - Add the following lines:
     ```plaintext
     com2sec myNetwork 10.0.5.0/24 SYS265
     group myROGroup v2c myNetwork
     view all included .1 80
     access myROGroup "" any noauth exact all none none
     ```

4. **Enable and Start SNMP**:
   - Start the SNMP service:
     ```bash
     sudo systemctl enable --now snmpd
     ```

5. **Open Firewall**:
   - Allow SNMP traffic:
     ```bash
     sudo firewall-cmd --add-port=161/udp --permanent
     sudo firewall-cmd --reload
     ```

6. **Verify Configuration**:
   - Test SNMP locally:
     ```bash
     snmpwalk -Os -c SYS265 -v2c localhost system
     ```

7. **Query `web01` from `nmon01`**:
   - Run:
     ```bash
     snmpwalk -Os -c SYS265 -v2c web01-yourname system
     ```
   - Save the output for **Deliverable 2**.

---

### Step 4: Configure `ad01`
1. **Install SNMP Service**:
   - From MGMT01, open **Server Manager** and add the SNMP feature to AD01.

2. **Enable SNMP**:
   - Open SNMP Service properties.
   - Add `SYS265` as the community string.
   - Limit access to `nmon01` (`10.0.5.11`).

3. **Open Firewall**:
   - On AD01, run:
     ```powershell
     Enable-NetFirewallRule -Group "Remote Event Log Management"
     ```

4. **Restart SNMP**:
   - Restart the SNMP service:
     ```powershell
     Restart-Service snmp
     ```

5. **Query `ad01` from `nmon01`**:
   - Run:
     ```bash
     snmpwalk -Os -c SYS265 -v2c ad01-yourname system
     ```
   - Save the output for **Deliverable 3**.

---

### Step 5: Capture SNMP Packets
1. **Set Up `web01`**:
   - Install `tcpdump`:
     ```bash
     sudo dnf install tcpdump -y
     ```
   - Start packet capture:
     ```bash
     sudo tcpdump -i ens192 port 161 -A -c 10
     ```

2. **Query `web01` from `nmon01`**:
   - Run:
     ```bash
     snmpwalk -Os -c SYS265 -v2c web01-yourname system
     ```
   - Capture and save the output for **Deliverable 4**.

---

### Deliverables
1. **Deliverable 1**: Screenshot of SNMP values from `fw01`.
2. **Deliverable 2**: Output of SNMP query on `web01` from `nmon01`.
3. **Deliverable 3**: Output of SNMP query on `ad01` from `nmon01`.
4. **Deliverable 4**: Screenshot of `tcpdump` showing SNMP packets and the community string in clear text.
5. **Deliverable 5**: Tech Journal entry with:
   - Notes on SNMP configuration and testing.
   - Research on at least three SNMP-related topics.
   - Reflection on troubleshooting and setup challenges.

---

## Notes
- Ensure all configurations are saved and persistent.
- Test connectivity and SNMP functionality after each step.
- Use screenshots to document progress for each deliverable.

