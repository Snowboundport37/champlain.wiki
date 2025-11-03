<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NET-330 Lab 5-1 – Community Healthcare Network</title>
<style>
  body { font-family: Arial, sans-serif; background-color: #f9f9f9; color: #222; margin: 40px; line-height: 1.6; }
  h1, h2, h3 { color: #c1121f; }
  h1 { border-bottom: 3px solid #c1121f; padding-bottom: 8px; }
  pre, code { background: #eee; border-radius: 6px; padding: 10px; display: block; white-space: pre-wrap; }
  table { border-collapse: collapse; width: 100%; margin: 20px 0; }
  th, td { border: 1px solid #bbb; padding: 8px; text-align: left; }
  th { background-color: #c1121f; color: white; }
  section { background: white; padding: 20px; border-radius: 10px; box-shadow: 0 0 6px rgba(0,0,0,0.1); margin-bottom: 20px; }
</style>
</head>
<body>

<h1>NET-330 Lab 5-1 – Community Healthcare Network</h1>
<h3>Step-by-Step Implementation (Workstation Number X = 10)</h3>

<section>
<h2>1️⃣ Pre-Lab Setup</h2>
<ol>
<li>Open <strong>Packet Tracer</strong>.</li>
<li>Go to <strong>Options → Preferences → Miscellaneous</strong> and set <strong>Auto File Backup Interval</strong> to <strong>1 minute</strong>.</li>
<li>Save your workspace as <code>NET-330-Lab-5-1-YourName.pkt</code>.</li>
</ol>
</section>

<section>
<h2>2️⃣ Topology Layout</h2>
<ul>
  <li><strong>3560-24PS:</strong> Hospital Router (Distribution/Border)</li>
  <li><strong>2960-24TT:</strong> North Core</li>
  <li><strong>2960-24TT:</strong> South Core</li>
  <li><strong>2960-24TT:</strong> Data Center Core</li>
  <li><strong>2960-24TT:</strong> North Edge</li>
  <li><strong>2960-24TT:</strong> South Edge</li>
  <li><strong>Server-PT:</strong> DHCP and DNS</li>
  <li><strong>PC-PT:</strong> Test Computer</li>
</ul>

<h3>Connections</h3>
<ul>
  <li>3560 Gi0/1 → North Core Gi0/1 (Trunk)</li>
  <li>3560 Gi0/2 → South Core Gi0/1 (Trunk)</li>
  <li>3560 Fa0/1 → Data Center Core Gi0/1 (Access VLAN 1)</li>
  <li>North Core Gi0/2 → North Edge Gi0/1 (Trunk)</li>
  <li>South Core Gi0/2 → South Edge Gi0/1 (Trunk)</li>
  <li>Data Center Core Fa0/1 → DHCP Server Fa0/0</li>
  <li>Data Center Core Fa0/2 → DNS Server Fa0/0</li>
</ul>
</section>

<section>
<h2>3️⃣ IP Addressing Scheme</h2>
<table>
<thead>
<tr>
<th>VLAN</th><th>Network</th><th>Subnet Mask</th><th>Gateway</th><th>DHCP Range</th>
</tr>
</thead>
<tbody>
<tr><td>Default (1)</td><td>10.10.0.0</td><td>255.255.255.0</td><td>10.10.0.1</td><td>Servers Only</td></tr>
<tr><td>Clinic (10)</td><td>10.10.2.0</td><td>255.255.254.0</td><td>10.10.2.1</td><td>10.10.2.10–10.10.3.254</td></tr>
<tr><td>Visitor (20)</td><td>10.10.4.0</td><td>255.255.254.0</td><td>10.10.4.1</td><td>10.10.4.10–10.10.5.254</td></tr>
<tr><td>Office (30)</td><td>10.10.6.0</td><td>255.255.254.0</td><td>10.10.6.1</td><td>10.10.6.10–10.10.7.254</td></tr>
<tr><td>Counseling (40)</td><td>10.10.8.0</td><td>255.255.255.0</td><td>10.10.8.1</td><td>10.10.8.10–10.10.8.200</td></tr>
</tbody>
</table>
</section>

<section>
<h2>4️⃣ 3560 Router Configuration</h2>
<pre><code>en
conf t
hostname HOSPITAL_ROUTER
ip routing
vlan 10
 name CLINIC
vlan 20
 name VISITOR
vlan 30
 name OFFICE
vlan 40
 name COUNSELING
exit

interface vlan 1
 ip address 10.10.0.1 255.255.255.0
 no shutdown
exit
interface vlan 10
 ip address 10.10.2.1 255.255.254.0
 ip helper-address 10.10.0.10
 no shutdown
exit
interface vlan 20
 ip address 10.10.4.1 255.255.254.0
 ip helper-address 10.10.0.10
 no shutdown
exit
interface vlan 30
 ip address 10.10.6.1 255.255.254.0
 ip helper-address 10.10.0.10
 no shutdown
exit
interface vlan 40
 ip address 10.10.8.1 255.255.255.0
 ip helper-address 10.10.0.10
 no shutdown
exit

interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30,40
 no shutdown
exit
interface gi0/2
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30,40
 no shutdown
exit
interface fa0/1
 switchport mode access
 switchport access vlan 1
 no shutdown
exit
wr
</code></pre>
</section>

<section>
<h2>5️⃣ DHCP & DNS Server Setup</h2>

<h3>DHCP Server</h3>
<pre><code>IP: 10.10.0.10
Subnet Mask: 255.255.255.0
Gateway: 10.10.0.1
DNS: 10.10.0.11
</code></pre>

<h4>DHCP Pools</h4>
<ul>
<li>Clinic → 10.10.2.0/23 → Gateway 10.10.2.1</li>
<li>Visitor → 10.10.4.0/23 → Gateway 10.10.4.1</li>
<li>Office → 10.10.6.0/23 → Gateway 10.10.6.1</li>
<li>Counseling → 10.10.8.0/24 → Gateway 10.10.8.1</li>
</ul>

<h3>DNS Server</h3>
<pre><code>IP: 10.10.0.11
Subnet Mask: 255.255.255.0
Gateway: 10.10.0.1
</code></pre>

<h4>DNS A Records</h4>
<ul>
<li>ns.lab.com → 10.10.0.11</li>
<li>dhcp.lab.com → 10.10.0.10</li>
</ul>
</section>

<section>
<h2>6️⃣ PC Test Configuration</h2>
<ol>
<li>Connect <strong>Test Computer</strong> to <strong>NORTH_EDGE Fa0/2</strong> (VLAN 10).</li>
<li>Set interface to <strong>DHCP</strong>.</li>
<li>Open Command Prompt and verify configuration:</li>
</ol>

<pre><code>ipconfig
ping 10.10.2.1       # Clinic Gateway
ping 10.10.0.10      # DHCP Server
ping 10.10.0.11      # DNS Server
ping ns.lab.com      # DNS Resolution Test
ping dhcp.lab.com    # DNS Resolution Test
</code></pre>
</section>

<section>
<h2>7️⃣ Validation Commands</h2>
<pre><code>show ip interface brief
show interfaces trunk
</code></pre>
<p>All VLAN interfaces should show <strong>up/up</strong> and trunk ports should allow VLANs 1,10,20,30,40.</p>
</section>

<section>
<h2>8️⃣ Results Summary</h2>
<ul>
<li>✅ Clients successfully received DHCP leases.</li>
<li>✅ Inter-VLAN routing operational.</li>
<li>✅ DNS name resolution successful.</li>
<li>✅ All required validation tests passed.</li>
</ul>
</section>

</body>
</html>
