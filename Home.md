# SEC350: Network Configuration Project (web01, fw01, rw01)

## Project Overview
This project focuses on configuring a secure network with multiple systems: `rw01`, `fw01`, and `web01`. The configuration includes setting static IPs, routing, NAT, DNS forwarding, and ensuring connectivity between systems while addressing encountered issues.

---

## Systems Involved

### 1. **`web01`**
- **Role:** Web server located in the DMZ.
- **Tasks:**
  - Configure a static IP address.
  - Set up HTTP services.
  - Forward logs to `log01`.

### 2. **`fw01`**
- **Role:** VyOS firewall/router.
- **Tasks:**
  - Route traffic between WAN, LAN, and DMZ.
  - Configure NAT for WAN access.
  - Enable DNS forwarding.

### 3. **`rw01`**
- **Role:** External client system.
- **Tasks:**
  - Access DMZ resources.
  - Test connectivity to the internet.

---

## Step-by-Step Configuration

### **1. Configuring `web01`**

#### **Static IP Configuration (ens192)**
1. Edit the network script:
   ```bash
   sudo nano /etc/sysconfig/network-scripts/ifcfg-ens192
   ```
2. Configuration file content:
   ```bash
   DEVICE=ens192
   BOOTPROTO=none
   ONBOOT=yes
   IPADDR=172.16.50.3
   NETMASK=255.255.255.248
   GATEWAY=172.16.50.2
   DNS1=8.8.8.8
   DNS2=8.8.4.4
   ```
3. Restart the network:
   ```bash
   sudo systemctl restart NetworkManager
   ```
4. Verify:
   ```bash
   ip a
   ping 172.16.50.2
   ping google.com
   ```

#### **HTTP Server Setup**
1. Install and start `httpd`:
   ```bash
   sudo yum install httpd -y
   sudo systemctl enable httpd
   sudo systemctl start httpd
   ```
2. Add a test page:
   ```bash
   echo "<h1>web01 is working!</h1>" | sudo tee /var/www/html/index.html
   ```
3. Configure firewall for HTTP:
   ```bash
   sudo firewall-cmd --permanent --add-service=http
   sudo firewall-cmd --permanent --add-service=https
   sudo firewall-cmd --reload
   ```

#### **Syslog Configuration**
1. Install `rsyslog`:
   ```bash
   sudo yum install rsyslog -y
   ```
2. Configure log forwarding:
   ```bash
   sudo nano /etc/rsyslog.d/sec350.conf
   ```
   Add:
   ```
   *.info @172.16.50.5
   ```
3. Restart `rsyslog`:
   ```bash
   sudo systemctl restart rsyslog
   ```
4. Test:
   ```bash
   logger -p user.notice "Test log message from web01"
   ```

---

### **2. Configuring `fw01`**

#### **Set Hostname**
1. Set and save the hostname:
   ```bash
   configure
   set system host-name fw01-Andrei
   commit
   save
   exit
   ```

#### **Interface Configuration**
1. Assign descriptions and IPs:
   ```bash
   configure
   set interfaces ethernet eth0 description SEC350-WAN
   set interfaces ethernet eth1 description SEC350-DMZ
   set interfaces ethernet eth2 description SEC350-LAN
   set interfaces ethernet eth0 address <Your_WAN_IP>/<Subnet_Mask>
   set interfaces ethernet eth1 address 172.16.50.2/29
   set interfaces ethernet eth2 address 192.168.1.1/24
   commit
   save
   ```

#### **NAT Configuration**
1. Set up NAT rules:
   ```bash
   configure
   set nat source rule 10 description "NAT FROM DMZ to WAN"
   set nat source rule 10 outbound-interface eth0
   set nat source rule 10 source address 172.16.50.0/29
   set nat source rule 10 translation address masquerade

   set nat source rule 20 description "NAT FROM LAN to WAN"
   set nat source rule 20 outbound-interface eth0
   set nat source rule 20 source address 192.168.1.0/24
   set nat source rule 20 translation address masquerade
   commit
   save
   ```

#### **DNS Forwarding**
1. Enable DNS forwarding:
   ```bash
   configure
   set service dns forwarding listen-on eth1
   set service dns forwarding listen-on eth2
   set service dns forwarding allow-from 172.16.50.0/29
   set service dns forwarding allow-from 192.168.1.0/24
   set service dns forwarding system
   commit
   save
   ```
2. Test:
   ```bash
   ping google.com
   ```

---

### **3. Configuring `rw01`**

#### **Static IP Configuration**
1. Edit Netplan configuration:
   ```bash
   sudo nano /etc/netplan/01-netcfg.yaml
   ```
2. Configuration file content:
   ```yaml
   network:
     version: 2
     ethernets:
       eth0:
         dhcp4: no
         addresses:
           - 10.0.17.55/24
         gateway4: 10.0.17.2
         nameservers:
           addresses:
             - 8.8.8.8
             - 8.8.4.4
   ```
3. Apply and verify:
   ```bash
   sudo netplan apply
   ip a
   ping 10.0.17.2
   ping google.com
   ```

---

## Issues Encountered and Resolutions

### **1. `web01` Network Unreachable**
- **Problem:** Unable to ping gateway `172.16.50.2`.
- **Resolution:** Verified `ens192` configuration, corrected static IP setup, and restarted `NetworkManager`.

### **2. `fw01` Hostname Not Changing**
- **Problem:** Command `set system host-name` failed initially.
- **Resolution:** Ensured the configuration mode was active and committed the changes.

### **3. `rw01` Netplan Indentation Errors**
- **Problem:** YAML configuration failed due to incorrect indentation.
- **Resolution:** Corrected spacing to use consistent 2-space indentation.

### **4. NAT Rules Not Forwarding Traffic**
- **Problem:** DMZ devices could not access the internet.
- **Resolution:** Added NAT rules for both DMZ and LAN to forward traffic to the WAN interface.

---

## Verification Steps
1. Ping between all systems:
   - `rw01 -> web01`
   - `web01 -> fw01`
2. Access the `web01` HTTP server from `rw01`:
   ```bash
   curl http://172.16.50.3
   ```
3. Verify syslog entries from `web01` on `log01`.

---