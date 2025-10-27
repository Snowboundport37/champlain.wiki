<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Foster 202 Company – Build-a-Network: Challenge 1</title>
<style>
  body { font-family: Arial, sans-serif; background: #0d1117; color: #c9d1d9; line-height: 1.6; padding: 20px; }
  h1, h2, h3 { color: #58a6ff; }
  pre { background: #161b22; padding: 10px; border-radius: 5px; overflow-x: auto; color: #f0f6fc; }
  code { color: #79c0ff; }
  table { border-collapse: collapse; width: 100%; margin-top: 10px; }
  th, td { border: 1px solid #30363d; padding: 8px; text-align: left; }
  th { background: #21262d; color: #58a6ff; }
</style>
</head>
<body>

<h1>🌐 Foster 202 Company – Build-a-Network: Challenge 1</h1>
<p>This project configures the <strong>Foster 202 Co.</strong> internal OSPF network connecting the <strong>Burlington (BTV)</strong> and <strong>Montreal (MTL)</strong> offices using Cisco Packet Tracer.<br>
The goal is full connectivity among all internal VLANs and subnets.</p>

<h2>🧭 Network Overview</h2>
<table>
<tr><th>Site</th><th>Device</th><th>Interface</th><th>IP</th><th>Purpose</th></tr>
<tr><td>BTV-Router</td><td>Router</td><td>S0/1/0</td><td>172.16.0.1/30</td><td>Link to MTL</td></tr>
<tr><td></td><td></td><td>Fa0/0</td><td>172.16.10.1/24</td><td>To BTV Switch</td></tr>
<tr><td>BTV-Switch</td><td>3550</td><td>VLAN5</td><td>172.16.5.1/24</td><td>Users</td></tr>
<tr><td></td><td></td><td>VLAN6</td><td>172.16.6.1/24</td><td>Data Center</td></tr>
<tr><td></td><td></td><td>VLAN10</td><td>172.16.10.2/24</td><td>Core link</td></tr>
<tr><td>MTL-Router</td><td>Router</td><td>S0/1/0</td><td>172.16.0.2/30</td><td>Link to BTV</td></tr>
<tr><td></td><td></td><td>Fa0/0</td><td>172.16.20.1/24</td><td>To MTL Switch</td></tr>
<tr><td>MTL-Switch</td><td>2950</td><td>VLAN20</td><td>—</td><td>Montreal LAN</td></tr>
<tr><td>Laptops</td><td>—</td><td>—</td><td>172.16.5.2 / 172.16.6.2 / 172.16.20.2</td><td>End devices</td></tr>
</table>

<h2>⚙️ Configuration Summary</h2>

<h3>🧱 BTV Router</h3>
<pre><code>enable
conf t
interface fastEthernet0/0
 ip address 172.16.10.1 255.255.255.0
 no shutdown
exit
interface serial0/1/0
 ip address 172.16.0.1 255.255.255.252
 clock rate 64000
 no shutdown
exit
router ospf 1
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.0.0 0.0.0.3 area 0
end
write</code></pre>

<h3>🧩 BTV Multilayer Switch</h3>
<pre><code>enable
conf t
ip routing
vlan 5
 name USERS
vlan 6
 name DATACENTER
vlan 10
 name CORE
exit

interface vlan5
 ip address 172.16.5.1 255.255.255.0
 no shutdown
exit
interface vlan6
 ip address 172.16.6.1 255.255.255.0
 no shutdown
exit
interface vlan10
 ip address 172.16.10.2 255.255.255.0
 no shutdown
exit

interface fa0/1
 switchport mode access
 switchport access vlan10
 no shutdown
exit
interface fa0/2
 switchport mode access
 switchport access vlan5
 no shutdown
exit
interface fa0/6
 switchport mode access
 switchport access vlan6
 no shutdown
exit

router ospf 1
 network 172.16.5.0 0.0.0.255 area 0
 network 172.16.6.0 0.0.0.255 area 0
 network 172.16.10.0 0.0.0.255 area 0
end
write</code></pre>

<h3>🌍 MTL Router</h3>
<pre><code>enable
conf t
interface fastEthernet0/0
 ip address 172.16.20.1 255.255.255.0
 no shutdown
exit
interface serial0/1/0
 ip address 172.16.0.2 255.255.255.252
 no shutdown
exit
router ospf 1
 network 172.16.20.0 0.0.0.255 area 0
 network 172.16.0.0 0.0.0.3 area 0
end
write</code></pre>

<h3>🖧 MTL Switch</h3>
<pre><code>enable
conf t
vlan 20
 name MTL-NET
exit

interface fa0/1
 switchport mode access
 switchport access vlan20
 no shutdown
exit
interface fa0/2
 switchport mode access
 switchport access vlan20
 no shutdown
exit
end
write</code></pre>

<h2>💻 End Device Configuration</h2>
<table>
<tr><th>Device</th><th>IP</th><th>Subnet Mask</th><th>Default Gateway</th></tr>
<tr><td>User Laptop</td><td>172.16.5.2</td><td>255.255.255.0</td><td>172.16.5.1</td></tr>
<tr><td>DataCenter Station</td><td>172.16.6.2</td><td>255.255.255.0</td><td>172.16.6.1</td></tr>
<tr><td>Montreal Laptop</td><td>172.16.20.2</td><td>255.255.255.0</td><td>172.16.20.1</td></tr>
</table>

<h2>✅ Verification</h2>
<pre><code>show ip route
show ip ospf neighbor</code></pre>

<table>
<tr><th>From</th><th>To</th><th>Result</th></tr>
<tr><td>172.16.5.2</td><td>172.16.6.2</td><td>✅ Reply</td></tr>
<tr><td>172.16.5.2</td><td>172.16.20.2</td><td>✅ Reply</td></tr>
<tr><td>172.16.6.2</td><td>172.16.20.2</td><td>✅ Reply</td></tr>
</table>

<h2>🧾 Deliverables</h2>
<ul>
<li>Screenshot of <code>show ip route</code> on BTV-Router</li>
<li>Screenshot of <code>show ip route</code> on MTL-Router</li>
<li>Screenshot of successful ping from User Laptop → Montreal Laptop</li>
</ul>

<p><strong>Instructor:</strong> SEC-345<br>
<strong>Author:</strong> Andrei Gorlitsky<br>
<strong>Date:</strong> 2025</p>

</body>
</html>
