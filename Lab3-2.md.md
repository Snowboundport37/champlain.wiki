# SEC350 – Lab: Adding a Management VLAN Server

**Date:** YYYY-MM-DD  
**Device Modified:** East-Core-Switch-01 (Cisco 3560)  
**Purpose:** Add a management server on VLAN 1 (Management VLAN) and verify connectivity to the core router.

---

## Topology Snapshot
* **Server:** Generic Server connected to East-Core-Switch-01 `FastEthernet0/3`
* **Management VLAN (VLAN 1):** `10.34.100.0/24`
* **Gateway (Router/FacStaff):** `10.34.1.1`

---

## Configuration Steps

### 1. Server Setup
| Setting         | Value          |
|-----------------|-----------------|
| IP Address      | `10.34.100.2`  |
| Subnet Mask     | `255.255.255.0`|
| Default Gateway | `10.34.100.1`  |

Steps:
1. Drag **Generic Server** next to **East-Core-Switch-01**.
2. Connect `Server FastEthernet0` → `East-Core FastEthernet0/3` using a straight-through cable.
3. On the server **Desktop → IP Configuration**, apply the above IP information.

---

### 2. East-Core Switch Configuration

CLI commands entered on **East-Core-Switch-01**:

```plaintext
enable
configure terminal
!
interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 1
!
interface vlan 1
 ip address 10.34.100.1 255.255.255.0
 no shutdown
!
ip default-gateway 10.34.1.1
end
write memory

<img width="590" height="499" alt="image" src="https://github.com/user-attachments/assets/2efcedac-210c-4852-8d42-16e9080e2554" />
