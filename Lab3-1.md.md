# Lab 3-1: Simple DHCP Relay – Hardware Lab

## 📌 Overview

This lab sets up a simple DHCP relay environment using a Cisco 1841 router, two switches, a Foster laptop, and a Skiff server running Kali Linux. The goal is to configure the Skiff server as a DHCP server for both subnets, and configure the router to relay DHCP requests from the Foster subnet.

## 🖥️ Equipment

- **1841 router** will be an 1841 router!
- **2960 switches** can be small Netgear switches for simplicity
- **Laptop/server** can be Foster Workstations booted to Kali Linux Thumbdrives

## 🔌 Lab Setup

1. **Plug everything in**
2. **Use ethernet cables to connect gear** - use Ethernet ports on the 1841 (and not the Serial ports)
3. **Download putty / open putty**
4. **Under Connection** - Go to Serial and enter the following:

```
Serial Line to Connect: COM port from Step 2
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none
Under Session - Select Serial and change the COM port to the # from Step 2:
Click Open 
```
<img width="491" height="458" alt="image" src="https://github.com/user-attachments/assets/58c5ff4c-c280-45c3-8d8a-4abdd5736633" />

## 🖥️ Topology

```
[Foster Laptop] -- [Foster Switch] -- (Fa0/0) [1841 Router] (Fa0/1) -- [Skiff Switch] -- [Skiff Server]
```

- **Foster Subnet:** `192.168.3.0/24`
- **Skiff Subnet:** `192.168.1.0/24`
- **Router Gateway Interfaces:**
  - Fa0/0 → `192.168.3.1`
  - Fa0/1 → `192.168.1.1`
- **DHCP Server (Skiff/Kali):** `192.168.1.100`

## ⚙️ Step 1: Configure Router

Console into the router and configure the interfaces:

```cisco
Router> enable
Router# configure terminal
Router(config)# interface fastethernet0/0
Router(config-if)# ip address 192.168.3.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface fastethernet0/1
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# exit
```

**Verify configuration:**
```cisco
Router# show run
```
*(space down until you find the interface configurations)*

**You will use Bootable Kali Thumbdrives for Foster Laptop and Skiff Server - but do not connect them to switches yet!**

## ⚙️ Step 2: Set-up DHCP on Skiff Server (live Kali)

1. **Leave the Skiff/Kali Live system on the Ireland Network** (make sure you have Internet Access)
2. **Open a terminal and update:**
   ```bash
   sudo apt update
   ```
3. **Install isc dhcp server:**
   ```bash
   sudo apt install isc-dhcp-server -y
   ```
4. **Disconnect Skiff/Kali NUC from Ireland network and connect to your Skiff Switch**

### Configure default interface

Edit:
```bash
sudo nano /etc/default/isc-dhcp-server
```

Set:
```bash
INTERFACESv4="eth0"
```
*(replace `eth0` with your NIC if different)*

### Configure DHCP subnets

Edit:
```bash
sudo nano /etc/dhcp/dhcpd.conf
```

Append:
```bash
subnet 192.168.1.0 netmask 255.255.255.0 {
  range 192.168.1.200 192.168.1.205;
  option routers 192.168.1.1;
}

subnet 192.168.3.0 netmask 255.255.255.0 {
  range 192.168.3.200 192.168.3.205;
  option routers 192.168.3.1;
}
```

### Assign static IP to server

```bash
sudo ip addr flush dev eth0
sudo ip addr add 192.168.1.100/24 dev eth0
sudo ip link set eth0 up
ip addr show eth0
```

Expected:
```
inet 192.168.1.100/24 brd 192.168.1.255 scope global eth0
```

### Restart DHCP service

```bash
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

## 👥 GROUP MEMBERS STEPS

**Update Cisco router with "ip helper-address" on the Foster interface using the ip address of the DHCP server (e.g. 192.168.1.100)**

```cisco
Router(config)# interface fastethernet0/0
Router(config-if)# ip helper-address 192.168.1.100
Router(config-if)# exit
Router(config)# exit
Router# write memory
```

## ⚙️ Getting DHCP to work for Foster laptop

1. **Make sure it's on DHCP for IP addressing**
2. **Set Foster laptop to DHCP and obtain address and IP config**

On the Foster laptop (Kali live):

```bash
sudo dhclient -v eth0
ip addr show eth0
```

Expected result: an address in the **192.168.3.200–205** range.

3. **If it works, you should be able to ping the Skiff server:**

```bash
ping 192.168.1.100
```

Response confirms Foster laptop can reach the Skiff server.

## ✅ Verification

- From Foster laptop, confirm lease:
  ```bash
  ip addr
  ```

- On Skiff server, confirm DHCP leases:
  ```bash
  cat /var/lib/dhcp/dhcpd.leases
  ```

- Test connectivity between subnets:
  ```bash
  ping 192.168.1.100
  ```

## 📷 Deliverables

1. **Screenshot of `ip addr` command on Foster laptop showing the DHCP assignment**

<img width="2012" height="1198" alt="image" src="https://github.com/user-attachments/assets/a9ac3c12-be4e-407f-b19d-9d577168ea3d" />


2. **Screenshot of the contents of `/var/lib/dhcp/dhcpd.leases` on skiff server showing DHCP lease**

<img width="1044" height="1348" alt="image" src="https://github.com/user-attachments/assets/e5103772-f2e3-4ff8-a5c5-620e17bb0bd8" />


## 📝 Notes & Troubleshooting

- Always restart DHCP service after config changes:
  ```bash
  sudo systemctl restart isc-dhcp-server
  ```

- Ensure Skiff server static IP (`192.168.1.100`) is outside the DHCP range to avoid conflicts.

- If interface name is not `eth0`, replace with actual NIC name (`ip addr` to check)

- Use Serial connection settings in PuTTY for router console access

- Make sure to use Ethernet ports on the 1841 router, not Serial ports for network connections


## Other Screenshots
![IMG_0267](https://github.com/user-attachments/assets/d60857fc-1ee4-4ef6-a0cf-2d9b907849af)
![IMG_0272](https://github.com/user-attachments/assets/5ec136d0-52e4-4302-b230-982f63c1aced)
![IMG_0270](https://github.com/user-attachments/assets/9b0945d7-f9a2-48ae-b86f-7de042b3a27d)
![IMG_0269](https://github.com/user-attachments/assets/ca40d5c3-6526-4610-9193-d8152c03c8db)
![IMG_0268 (1)](https://github.com/user-attachments/assets/133e98f3-1a21-4b83-a459-f87fdf694ffd)

