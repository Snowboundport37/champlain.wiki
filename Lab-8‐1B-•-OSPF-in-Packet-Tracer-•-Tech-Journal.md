<!-- README: NET-330 Lab 8-1B OSPF Tech Journal (Andrei) -->

<h1>Lab 8-1B • OSPF in Packet Tracer • Tech Journal</h1>

<p><strong>Author:</strong> Andrei • <strong>Date:</strong> 2025-10-27</p>

<h2>Goal</h2>
<p>Build a small enterprise network with four routers and enable OSPF area 0 so that East-PC can reach West-PC through the DataCenter router. Border is included as an external neighbor on the same area for completeness.</p>

<h2>Topology</h2>
<ul>
  <li>Border-Router1 Gi0/0 ↔ DataCenter-Router3 Gi0/2</li>
  <li>DataCenter-Router3 Gi0/0 ↔ East-Router2 Gi0/0</li>
  <li>DataCenter-Router3 Gi0/1 ↔ West-Router4 Gi0/0</li>
  <li>East-Router2 Gi0/1 ↔ East-Switch Fa0/1 ↔ East-PC Fa0</li>
  <li>West-Router4 Gi0/1 ↔ West-Switch Fa0/1 ↔ West-PC Fa0</li>
</ul>

<h2>Address Plan (X = 12)</h2>
<table>
  <thead>
    <tr><th>Link or LAN</th><th>Device</th><th>Interface</th><th>IP</th><th>Mask</th></tr>
  </thead>
  <tbody>
    <tr><td>Border ↔ DataCenter</td><td>Border-Router1</td><td>Gi0/0</td><td>10.12.1.1</td><td>255.255.255.248</td></tr>
    <tr><td>Border ↔ DataCenter</td><td>DataCenter-Router3</td><td>Gi0/2</td><td>10.12.1.2</td><td>255.255.255.248</td></tr>

    <tr><td>DataCenter ↔ East</td><td>East-Router2</td><td>Gi0/0</td><td>10.12.1.21</td><td>255.255.255.252</td></tr>
    <tr><td>DataCenter ↔ East</td><td>DataCenter-Router3</td><td>Gi0/0</td><td>10.12.1.22</td><td>255.255.255.252</td></tr>

    <tr><td>DataCenter ↔ West</td><td>West-Router4</td><td>Gi0/0</td><td>10.12.1.33</td><td>255.255.255.252</td></tr>
    <tr><td>DataCenter ↔ West</td><td>DataCenter-Router3</td><td>Gi0/1</td><td>10.12.1.34</td><td>255.255.255.252</td></tr>

    <tr><td>East LAN</td><td>East-Router2</td><td>Gi0/1</td><td>10.12.20.1</td><td>255.255.255.0</td></tr>
    <tr><td>West LAN</td><td>West-Router4</td><td>Gi0/1</td><td>10.12.40.1</td><td>255.255.255.0</td></tr>
  </tbody>
</table>

<h3>PC Settings</h3>
<ul>
  <li><strong>East-PC</strong> IP 10.12.20.10 • Mask 255.255.255.0 • GW 10.12.20.1</li>
  <li><strong>West-PC</strong> IP 10.12.40.10 • Mask 255.255.255.0 • GW 10.12.40.1</li>
</ul>

<h2>Configuration Steps</h2>

<h3>Border-Router1</h3>
<pre><code>enable
conf t
hostname Border-Router1
interface g0/0
 ip address 10.12.1.1 255.255.255.248
 no shutdown
!
router ospf 1
 network 10.12.1.0 0.0.0.7 area 0
end
write memory
</code></pre>

<h3>DataCenter-Router3</h3>
<pre><code>enable
conf t
hostname DataCenter-Router3
interface g0/0
 ip address 10.12.1.22 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.12.1.34 255.255.255.252
 no shutdown
interface g0/2
 ip address 10.12.1.2 255.255.255.248
 no shutdown
!
router ospf 1
 network 10.12.1.20 0.0.0.3 area 0
 network 10.12.1.32 0.0.0.3 area 0
 network 10.12.1.0  0.0.0.7 area 0
end
write memory
</code></pre>

<h3>East-Router2</h3>
<pre><code>enable
conf t
hostname East-Router2
interface g0/0
 ip address 10.12.1.21 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.12.20.1 255.255.255.0
 no shutdown
!
router ospf 1
 network 10.12.1.20 0.0.0.3 area 0
 network 10.12.20.0 0.0.0.255 area 0
end
write memory
</code></pre>

<h3>West-Router4</h3>
<pre><code>enable
conf t
hostname West-Router4
interface g0/0
 ip address 10.12.1.33 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.12.40.1 255.255.255.0
 no shutdown
!
router ospf 1
 network 10.12.1.32 0.0.0.3 area 0
 network 10.12.40.0 0.0.0.255 area 0
end
write memory
</code></pre>

<h2>Verification</h2>

<h3>Neighbors</h3>
<pre><code>show ip ospf neighbor
</code></pre>
<p>Expected on DataCenter-Router3: neighbors for East (on Gi0/0) and West (on Gi0/1). Expected on East and West: one neighbor each to DataCenter. Border will also show as a neighbor on Gi0/2.</p>

<h3>Routing Tables</h3>
<pre><code>show ip route
</code></pre>
<p>Expected entries marked with <strong>O</strong> for:</p>
<ul>
  <li>On East: 10.12.40.0/24 via 10.12.1.22</li>
  <li>On West: 10.12.20.0/24 via 10.12.1.34</li>
  <li>On DataCenter: 10.12.20.0/24 via 10.12.1.21 and 10.12.40.0/24 via 10.12.1.33</li>
</ul>

<h3>End to End Test</h3>
<pre><code>East-PC&gt; ping 10.12.40.10
West-PC&gt; ping 10.12.20.10
</code></pre>
<p>Both tests should return replies.</p>

<h2>Screenshots to Capture</h2>
<ol>
  <li>Topology view after everything is green</li>
  <li>East-PC ping to West-PC success</li>
  <li><code>show ip route</code> on DataCenter-Router3</li>
  <li><code>show ip route</code> on East-Router2</li>
  <li><code>show ip route</code> on West-Router4</li>
  <li><code>show ip ospf neighbor</code> on DataCenter-Router3</li>
</ol>
<!-- Replace the placeholders with real images in your repo
<img src="images/topology.png" alt="Topology">
<img src="images/east-to-west-ping.png" alt="Ping success">
<img src="images/dc-show-ip-route.png" alt="DC routes">
-->

<h2>Troubleshooting Notes</h2>
<ul>
  <li>If neighbors do not form, confirm both ends of a link are in the same area and the correct network is matched. Interface method is a quick fix:
<pre><code>interface g0/0
 ip ospf 1 area 0
</code></pre>
  </li>
  <li>If ping fails with host unreachable from a PC, check the PC gateway and the router LAN address.</li>
  <li>If a link shows up on one side and down on the other, verify the cable type is Copper Straight-Through and interfaces are <code>no shutdown</code>.</li>
  <li>Use <code>show cdp neighbors</code> to confirm which interfaces are actually connected.</li>
</ul>

<h2>What I Learned</h2>
<p>I practiced building an OSPF area 0 design with point-to-point links that use small subnets for efficient addressing. I verified adjacencies, checked OSPF-learned routes, and validated end-to-end PC reachability. I also used CDP and interface checks to resolve neighbor issues fast when an interface or port did not match the cabling.</p>

<hr>
<p><em>End of Tech Journal</em></p>
# 