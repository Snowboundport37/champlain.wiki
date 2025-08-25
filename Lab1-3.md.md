<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Lab 1 – Simple Network Hardware & Packet Tracer Review</title>
  <style>
    body { font-family: Arial, sans-serif; line-height: 1.6; margin: 20px; max-width: 900px; }
    h1, h2, h3 { color: #2c3e50; }
    code, pre { background: #f4f4f4; padding: 5px; border-radius: 4px; }
    table { border-collapse: collapse; width: 100%; margin: 15px 0; }
    table, th, td { border: 1px solid #ccc; }
    th, td { padding: 8px; text-align: left; }
    .footer { margin-top: 40px; font-size: 0.9em; color: #555; }
  </style>
</head>
<body>

<h1>Lab 1 – Simple Network Hardware &amp; Packet Tracer Review</h1>
<p><strong>Course:</strong> NET 330 – Fall 2025<br>
<strong>Student:</strong> Andrei Gorlitsky<br>
<strong>Date:</strong> August 25, 2025</p>

<hr>
<h2>🎯 Objective</h2>
<ul>
  <li><strong>Lab 1-1:</strong> Physically build a simple network using Cisco 1841 router, 2960 switches, a laptop, and a server. Configure IP addresses and test connectivity.</li>
  <li><strong>Lab 1-3:</strong> Recreate the same network in Cisco Packet Tracer, configure the router and end devices, and verify connectivity using pings.</li>
</ul>
<p>Both labs demonstrate how to set up subnets, connect hardware, configure router interfaces, and test end-to-end communication.</p>

<hr>
<h2>🖼️ Topology</h2>
<h3>Physical (Lab 1-1)</h3>
<pre>
Laptop -- Switch0 -- Fa0/0 [Router0] Fa0/1 -- Switch1 -- Server
</pre>

<h3>Packet Tracer (Lab 1-3)</h3>
<pre>
[ Laptop0 ] -- [ Switch0 ] -- Fa0/0 [ Router0 ] Fa0/1 -- [ Switch1 ] -- [ Server0 ]
</pre>

<hr>
<h2>⚙️ IP Addressing Plan</h2>
<table>
  <tr>
    <th>Device</th>
    <th>Interface</th>
    <th>IP Address</th>
    <th>Subnet Mask</th>
    <th>Default Gateway</th>
  </tr>
  <tr>
    <td>Router0</td>
    <td>Fa0/0</td>
    <td>192.168.3.1</td>
    <td>255.255.255.0</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Router0</td>
    <td>Fa0/1</td>
    <td>192.168.1.1</td>
    <td>255.255.255.0</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Laptop0</td>
    <td>FastEthernet0</td>
    <td>192.168.3.10</td>
    <td>255.255.255.0</td>
    <td>192.168.3.1</td>
  </tr>
  <tr>
    <td>Server0</td>
    <td>FastEthernet0</td>
    <td>192.168.1.10</td>
    <td>255.255.255.0</td>
    <td>192.168.1.1</td>
  </tr>
</table>
<p><strong>Foster Network:</strong> 192.168.3.0/24<br>
<strong>Skiff Network:</strong> 192.168.1.0/24</p>

<hr>
<h2>🧾 Router Configuration</h2>
<pre>
enable
configure terminal
interface fastethernet 0/0
 ip address 192.168.3.1 255.255.255.0
 no shutdown
exit
interface fastethernet 0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
end
write memory
</pre>
<p>Verify with:</p>
<pre>show ip interface brief</pre>

<hr>
<h2>🔌 Lab 1-1: Physical Build Notes</h2>
<ol>
  <li><strong>Cabling</strong>
    <ul>
      <li>Router Fa0/0 → Switch0 (Foster)</li>
      <li>Router Fa0/1 → Switch1 (Skiff)</li>
      <li>Laptop → Switch0</li>
      <li>Server → Switch1</li>
    </ul>
  </li>
  <li><strong>Console Access</strong>
    <ul>
      <li>Connect console cable from router → workstation.</li>
      <li>Use PuTTY, Serial settings: 9600 8-N-1 None.</li>
      <li>Access router CLI.</li>
    </ul>
  </li>
  <li><strong>Device Setup</strong>
    <ul>
      <li>Boot classroom NUCs into Kali via USB.</li>
      <li>Configure Laptop and Server with static IPs (see table above).</li>
    </ul>
  </li>
  <li><strong>Testing</strong>
    <ul>
      <li>Ping Router IPs from Laptop.</li>
      <li>Ping Server from Laptop.</li>
      <li>Take screenshot of successful ping.</li>
    </ul>
  </li>
</ol>

<hr>
<h2>💻 Lab 1-3: Packet Tracer Notes</h2>
<ol>
  <li>Build Topology in Packet Tracer with 1 router, 2 switches, 1 laptop, 1 server.</li>
  <li>Configure Router (see config above).</li>
  <li>Configure End Devices:
    <ul>
      <li>Laptop0 → 192.168.3.10 /24, GW 192.168.3.1</li>
      <li>Server0 → 192.168.1.10 /24, GW 192.168.1.1</li>
    </ul>
  </li>
  <li>Ping Tests from Laptop0:
    <ul>
      <li>ping 192.168.3.1 ✅</li>
      <li>ping 192.168.1.1 ✅</li>
      <li>ping 192.168.1.10 ✅ (3/4 replies successful in Packet Tracer)</li>
    </ul>
  </li>
  <li>Save Config: <code>write memory</code></li>
</ol>

<hr>
<h2>📷 Screenshots</h2>
<ul>
  <li>Router config showing up/up interfaces.</li>
  <li>Laptop IP config (192.168.3.10).</li>
  <li>Server IP config (192.168.1.10).</li>
  <li>Successful ping from Laptop → Server.</li>
</ul>
<p><em>(Insert actual images into your GitHub repo’s screenshots folder and link them here.)</em></p>
<p>Example: <br>
<img src="../screenshots/lab1-3-ping.png" alt="Ping Screenshot"></p>

<hr>
<h2>✅ Test Results</h2>
<ul>
  <li><strong>Physical Lab (1-1):</strong> Able to console into router, configure IPs, and ping across network.</li>
  <li><strong>Packet Tracer Lab (1-3):</strong> Verified routing and connectivity between Laptop and Server.</li>
</ul>
<p>Both confirm correct cabling, addressing, and router setup.</p>

<hr>
<h2>🧠 Reflection</h2>
<p>This lab reinforced the process of:</p>
<ul>
  <li>Physically connecting Cisco devices and using a console session.</li>
  <li>Configuring router interfaces with IP addresses.</li>
  <li>Assigning static IPs and default gateways on hosts.</li>
  <li>Testing and verifying connectivity with ping.</li>
</ul>
<p>Even though Packet Tracer sometimes drops the first ping, the successful responses confirm correct configuration. This lab builds the foundation for working with real Cisco hardware and understanding inter-subnet communication.</p>

<div class="footer">
  © Andrei Gorlitsky 2025 – Champlain College
</div>

</body>
</html>
