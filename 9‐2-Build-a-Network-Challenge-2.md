<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<title>NET-330 • Lab 9-2 • Build a Network Challenge 2 • BGP</title>
<meta name="viewport" content="width=device-width, initial-scale=1" />
<style>
  :root { --bg:#0d1117; --panel:#161b22; --ink:#c9d1d9; --link:#58a6ff; --mono:#a5d6ff; }
  html,body{background:var(--bg); color:var(--ink); font-family:ui-sans-serif,system-ui,Segoe UI,Roboto,Ubuntu,"Helvetica Neue",Arial;}
  h1,h2,h3{color:var(--link); margin:1.2rem 0 .4rem}
  p,li{line-height:1.55}
  .grid{display:grid; gap:14px}
  .two{grid-template-columns:repeat(auto-fit,minmax(320px,1fr))}
  .card{background:var(--panel); border:1px solid #30363d; border-radius:10px; padding:14px}
  code,kbd,pre{font-family:ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace}
  pre{background:#0f1420; border:1px solid #283142; border-radius:10px; padding:12px; overflow:auto; color:var(--mono)}
  .todo{background:#12221a; border-color:#1f6f42}
  .ok{color:#56d364}
  a{color:var(--link); text-decoration:none}
  .small{font-size:.95rem}
  .muted{color:#8b949e}
  .k{color:#ffd580}
</style>
</head>
<body>

<h1>Lab 9-2 • Build a Network Challenge 2 • BGP</h1>
<p class="muted">Course: NET-330 • Points: 100 • Deliverable: single lab report with configs and proof</p>

<h2>Objective</h2>
<p>Extend Foster 202 Company connectivity to a Partner network and a Customer network using BGP, while keeping OSPF inside Foster 202. All laptops must reach each other. No static routes except the single default on BTV Router.</p>

<h2>Topology summary</h2>
<ul>
  <li>Foster 202 AS <strong>3033</strong> runs OSPF inside the company.</li>
  <li>Vermont ISP AS <strong>1010</strong> peers with Pacific ISP and with BTV Router.</li>
  <li>Pacific ISP AS <strong>2054</strong> peers with Vermont ISP, Partner, Customer.</li>
  <li>Partner Company AS <strong>34908</strong> advertises <code>10.15.6.0/24</code>.</li>
  <li>Customer Company AS <strong>5132</strong> advertises <code>10.200.24.0/24</code>.</li>
</ul>

<div class="grid two">
  <div class="card">
    <h3>Key links and addresses</h3>
    <ul class="small">
      <li>Vermont ISP ↔ Pacific ISP: <code>192.168.1.1/30</code> ↔ <code>192.168.1.2/30</code></li>
      <li>Vermont ISP ↔ BTV Router: <code>192.168.2.1/30</code> ↔ <code>192.168.2.2/30</code></li>
      <li>Pacific ISP ↔ Partner: <code>192.168.3.1/30</code> ↔ <code>192.168.3.2/30</code></li>
      <li>Pacific ISP ↔ Customer: <code>192.168.4.1/30</code> ↔ <code>192.168.4.2/30</code></li>
      <li>Partner LAN: <code>10.15.6.0/24</code> gateway <code>10.15.6.1</code></li>
      <li>Customer LAN: <code>10.200.24.0/24</code> gateway <code>10.200.24.1</code></li>
    </ul>
  </div>
  <div class="card">
    <h3>Foster 202 internal subnets</h3>
    <ul class="small">
      <li>BTV ↔ MTL link: <code>172.16.0.0/30</code></li>
      <li>BTV Core: <code>172.16.10.0/24</code></li>
      <li>User VLAN: <code>172.16.5.0/24</code></li>
      <li>Data Center VLAN: <code>172.16.6.0/24</code></li>
      <li>Montreal LAN: <code>172.16.20.0/24</code></li>
    </ul>
  </div>
</div>

<h2>What I built</h2>
<ol>
  <li>Left OSPF running inside Foster 202. Added a single default on BTV Router that points to Vermont ISP.</li>
  <li>Turned on EBGP sessions across all ISP edges and to Partner and Customer.</li>
  <li>Redistributed OSPF from BTV Router into BGP for AS 3033 so the ISPs learn all Foster 202 routes.</li>
  <li>Verified reachability by pinging between Partner PC, Customer PC, and Foster 202 hosts. All pings succeed.</li>
</ol>

<h2>Device configurations</h2>

<h3>BTV Router • Foster 202 • AS 3033</h3>
<pre><code>enable
configure terminal
! Interfaces are already addressed (Fa0/0 172.16.10.1, S0/1/0 172.16.0.1, Fa0/1 192.168.2.2)
ip route 0.0.0.0 0.0.0.0 192.168.2.1

router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.10.0 0.0.0.255 area 0
 default-information originate

! EBGP with Vermont ISP so we can export our OSPF routes outward
router bgp 3033
 bgp log-neighbor-changes
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
</code></pre>

<h3>BTV 3550 Multilayer Switch • Foster 202</h3>
<pre><code>enable
configure terminal
ip routing
interface vlan5
 ip address 172.16.5.1 255.255.255.0
 no shutdown
interface vlan6
 ip address 172.16.6.1 255.255.255.0
 no shutdown
interface vlan10
 ip address 172.16.10.2 255.255.255.0
 no shutdown
router ospf 1
 network 172.16.5.0 0.0.0.255 area 0
 network 172.16.6.0 0.0.0.255 area 0
 network 172.16.10.0 0.0.0.255 area 0
</code></pre>

<h3>MTL Router • Foster 202 • AS 3033 (OSPF only)</h3>
<pre><code>enable
configure terminal
! Interfaces: S0/1/0 172.16.0.2, Fa0/0 172.16.20.1
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.20.0 0.0.0.255 area 0
</code></pre>

<h3>Vermont ISP • AS 1010</h3>
<pre><code>enable
configure terminal
! Interfaces: Fa0/0 192.168.1.1 255.255.255.252, Fa0/1 192.168.2.1 255.255.255.252
router bgp 1010
 bgp log-neighbor-changes
 neighbor 192.168.1.2 remote-as 2054
 neighbor 192.168.2.2 remote-as 3033
 ! Advertise point to point nets if needed
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
</code></pre>

<h3>Pacific ISP • AS 2054</h3>
<pre><code>enable
configure terminal
! Interfaces: Fa0/0 192.168.3.1, S0/1/0 192.168.1.2, Fa0/1 192.168.4.1
router bgp 2054
 bgp log-neighbor-changes
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
</code></pre>

<h3>Partner Company • AS 34908</h3>
<pre><code>enable
configure terminal
! Interfaces: Fa0/0 192.168.3.2, Fa0/1 10.15.6.1
router bgp 34908
 bgp log-neighbor-changes
 neighbor 192.168.3.1 remote-as 2054
 network 10.15.6.0 mask 255.255.255.0
</code></pre>

<h3>Customer Company • AS 5132</h3>
<pre><code>enable
configure terminal
! Interfaces: S0/1/0 192.168.4.2, Fa0/0 10.200.24.1
router bgp 5132
 bgp log-neighbor-changes
 neighbor 192.168.4.1 remote-as 2054
 network 10.200.24.0 mask 255.255.255.0
</code></pre>

<h2>End device IPs</h2>
<ul class="small">
  <li>User-Laptop: <code>172.16.5.2/24</code> gw <code>172.16.5.1</code></li>
  <li>DataCenter-Station: <code>172.16.6.2/24</code> gw <code>172.16.6.1</code></li>
  <li>Montreal-Laptop: <code>172.16.20.2/24</code> gw <code>172.16.20.1</code></li>
  <li>Partner-PC: <code>10.15.6.2/24</code> gw <code>10.15.6.1</code></li>
  <li>Customer-PC: <code>10.200.24.2/24</code> gw <code>10.200.24.1</code></li>
</ul>

<h2>Verification</h2>
<div class="card">
  <p class="small">Core checks I ran.</p>
  <pre><code>! Pacific ISP
show ip route
show ip bgp summary

! Vermont ISP
show ip route
show ip bgp summary

! BTV Router
show ip route

! Customer PC
ping 172.16.6.2

! Partner PC
ping 10.200.24.2
ping 172.16.5.2
</code></pre>
  <p class="small">Results: all pings succeed. BGP neighborships show Established on all four peering points. Foster routes appear on the ISPs via redistribution from BTV Router.</p>
</div>

<h2>Screenshots to include</h2>
<ul>
  <li><strong>Pacific ISP</strong> output of <code>show ip route</code></li>
  <li><strong>Vermont ISP</strong> output of <code>show ip route</code></li>
  <li><strong>BTV Router</strong> output of <code>show ip route</code></li>
  <li><strong>Customer PC</strong> terminal showing success ping to DataCenter-Station <code>172.16.6.2</code></li>
  <li>(optional but nice) <code>show ip bgp summary</code> on all BGP speakers</li>
</ul>

<h2>Notes and gotchas</h2>
<ul class="small">
  <li>Use <kbd>copy running-config startup-config</kbd> to save on every device.</li>
  <li>Packet Tracer sometimes tries to resolve unknown words. If you accidentally type a bare word like <code>wr</code> or <code>end</code> while not in the right mode, it may try DNS. Disable name lookup if needed: <code>no ip domain-lookup</code>.</li>
  <li>Make sure the point to point links have the correct port pairings. Example: Vermont Fa0/1 to BTV Fa0/1, Pacific Fa0/0 to Partner Fa0/0, and Pacific Fa0/1 to Customer S0/1/0 per the diagram.</li>
</ul>

<h2>Reflection • Tech journal</h2>
<p class="small">
I kept OSPF inside the enterprise to keep reconvergence fast and to avoid leaking external paths into the interior. I added one default on BTV toward Vermont so hosts can exit the AS. I built EBGP on the edges and used a single redistribution point on BTV to announce all Foster 202 routes into BGP. This keeps policy simple and limits redistribution to one place. I validated with route tables and end to end pings from every campus to Partner and Customer. This pattern is reusable in future labs by keeping IGP inside, EBGP outside, and using a single redistribution boundary.
</p>

<hr style="border:0;border-top:1px solid #30363d;margin:24px 0" />
<p class="muted small">
Place your topology image here: <code>Build-a-Ne-Challenge2-BGP.jpg</code><br />
Report authored by Andrei Gorlitsky
</p>

</body>
</html>
