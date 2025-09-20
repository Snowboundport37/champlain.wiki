# SEC350 – Lab 3-3: DHCP Server in Packet Tracer

**Date:** YYYY-MM-DD  
**Objective:**  
Set up a centralized DHCP server to automatically assign IP addresses to all VLANs in the Packet Tracer network and configure the East-Core switch to relay DHCP requests from every VLAN.

---

---

## Steps Completed

### 1. DHCP Server Setup
1. Renamed the Generic Server next to **East-Core-Switch-01** to **DHCP-01**.
2. Services → **DHCP** → turned **Service On**.
3. Configured the **default pool (serverPool)** for **Management VLAN 1**:
   * **Default Gateway:** `10.34.100.1`
   * **Start IP:** `10.34.100.100`
   * **Subnet Mask:** `255.255.255.0`
   * **Maximum Users:** 50
4. Created additional pools:

| Pool Name | Default Gateway | Start IP | Subnet Mask | Max Users |
|-----------|-----------------|----------|-------------|----------|
| FacStaff  | 10.34.1.1  | 10.34.1.20  | 255.255.255.0   | 50 |
| Student   | 10.34.2.1  | 10.34.2.20  | 255.255.254.0   | 200 |
| Lab1      | 10.34.12.1 | 10.34.12.20 | 255.255.255.192 | 20 |
| Lab2      | 10.34.12.65| 10.34.12.70 | 255.255.255.192 | 20 |

<img width="696" height="488" alt="image" src="https://github.com/user-attachments/assets/4092415c-8a37-4d6f-b872-5ccf1ef3812f" />

---

### 2. DHCP Relay Configuration (East-Core Switch)
Because DHCP requests are broadcasts, East-Core must forward them to the DHCP server.

```plaintext
enable
configure terminal
interface vlan 100
 ip helper-address 10.34.100.2
interface vlan 110
 ip helper-address 10.34.100.2
interface vlan 130
 ip helper-address 10.34.100.2
interface vlan 140
 ip helper-address 10.34.100.2
end
write memory
```

---

### 3. Client Configuration
* All clients were switched from **Static** to **DHCP** in Desktop → IP Configuration.
* Each client received:
  - An IP address within the correct pool,
  - The proper subnet mask,
  - The correct default gateway.

<img width="427" height="261" alt="image" src="https://github.com/user-attachments/assets/ba011211-7f02-4b65-bf39-416958871b23" />

---

### 4. Verification

**Ping Tests from a Management VLAN PC**

```plaintext
ipconfig /release
ipconfig /renew
ping 10.34.100.1    (Mgmt Gateway)
ping 10.34.1.1      (FacStaff Gateway)
ping 10.34.2.1      (Student Gateway)
ping 10.34.12.1     (Lab1 Gateway)
ping 10.34.12.65    (Lab2 Gateway)
```

All pings were successful after pools were saved correctly.

<img width="570" height="445" alt="image" src="https://github.com/user-attachments/assets/e25d46f8-10e9-46e8-ac3f-bbf91aea34cb" />

---

## Issues Encountered
* **Gateway not saving** – Initially, the Default Gateway field on the DHCP server did not apply until clicking **Save** while the pool was highlighted.
* **Routing disabled** – Inter-VLAN pings failed until `ip routing` was enabled and all VLAN interfaces were brought **up** on East-Core.

---

## Key Commands Summary
```plaintext
show vlan brief           ! verify port-to-VLAN mapping
show ip interface brief   ! confirm SVI status and IPs
ip helper-address <DHCP_IP>
ip routing
```

---

## Lessons Learned
* Always click **Save** on each pool in the DHCP service.
* `ip helper-address` is required for DHCP across VLANs.
* Verify SVI status with `show ip interface brief` when pings fail.

---
