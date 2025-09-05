<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tech Journal Entry - Lab 2-1 Subnet Design</h1>
<h2>Lab Overview</h2>
<p>This lab implemented a hierarchical network design for a school environment using VLSM (Variable Length Subnet Masking) with the base network 10.12.0.0/16 (birth day = 12). The network consists of Core and Edge layers with 7 VLANs supporting different user groups.</p>
<h2>Network Topology and Device Placement</h2>
<h3>Physical Infrastructure</h3>
<ul>
<li><strong>Core Layer:</strong> East-Core-Switch-01 (3560-24PS), West-Core-Switch-01 (3560-24PS)</li>
<li><strong>Edge Layer:</strong> East-Edge-01, East-Edge-02, West-Edge-01, West-Edge-02 (all 2960-24TT)</li>
<li><strong>Inter-Core Connection:</strong> GigabitEthernet 0/1 crossover cable between core switches</li>
<li><strong>Edge-to-Core Connections:</strong> FastEthernet 0/1 on edge switches to FastEthernet 0/1-2 on core switches</li>
</ul>
<h3>Device Connections and Configurations</h3>
<h4>East-Edge-01 Switch</h4>
<p><strong>Connected Devices:</strong></p>
<ul>
<li><strong>FacStaff-01:</strong> Port Fa0/4, IP 10.12.11.10/24, Gateway 10.12.11.1</li>
<li><strong>FacStaff-02:</strong> Port Fa0/5, IP 10.12.11.11/24, Gateway 10.12.11.1</li>
<li><strong>Student-01:</strong> Port Fa0/13, IP 10.12.8.10/23, Gateway 10.12.8.1</li>
<li><strong>Student-02:</strong> Port Fa0/14, IP 10.12.8.11/23, Gateway 10.12.8.1</li>
</ul>
<p><strong>Switch Configuration:</strong></p>
<pre><code class="language-bash">enable
configure terminal
vlan 100
name FacStaff
vlan 110
name Student
exit
interface range fastethernet 0/4-12
switchport mode access
switchport access vlan 100
exit
interface range fastethernet 0/13-20
switchport mode access
switchport access vlan 110
exit
interface fastethernet 0/1
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
exit
</code></pre>
<h4>East-Edge-02 Switch</h4>
<p><strong>Connected Devices:</strong></p>
<ul>
<li><strong>FacStaff-03:</strong> Port Fa0/4, IP 10.12.11.12/24, Gateway 10.12.11.1</li>
<li><strong>FacStaff-04:</strong> Port Fa0/5, IP 10.12.11.13/24, Gateway 10.12.11.1</li>
<li><strong>Student-03:</strong> Port Fa0/13, IP 10.12.8.12/23, Gateway 10.12.8.1</li>
<li><strong>Student-04:</strong> Port Fa0/14, IP 10.12.8.13/23, Gateway 10.12.8.1</li>
<li><strong>Lab1-01:</strong> Port Fa0/21, IP 10.12.12.10/26, Gateway 10.12.12.1</li>
<li><strong>Lab1-02:</strong> Port Fa0/22, IP 10.12.12.11/26, Gateway 10.12.12.1</li>
</ul>
<p><strong>Switch Configuration:</strong></p>
<pre><code class="language-bash">enable
configure terminal
vlan 100
name FacStaff
vlan 110
name Student
vlan 130
name Lab1
exit
interface range fastethernet 0/4-12
switchport mode access
switchport access vlan 100
exit
interface range fastethernet 0/13-20
switchport mode access
switchport access vlan 110
exit
interface range fastethernet 0/21-24
switchport mode access
switchport access vlan 130
exit
interface fastethernet 0/1
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
exit
</code></pre>
<h4>West-Edge-01 Switch</h4>
<p><strong>Connected Devices:</strong></p>
<ul>
<li><strong>FacStaff-05:</strong> Port Fa0/4, IP 10.12.11.14/24, Gateway 10.12.11.1</li>
<li><strong>Student-05:</strong> Port Fa0/13, IP 10.12.8.14/23, Gateway 10.12.8.1</li>
</ul>
<p><strong>Switch Configuration:</strong></p>
<pre><code class="language-bash">enable
configure terminal
vlan 100
name FacStaff
vlan 110
name Student
exit
interface range fastethernet 0/4-12
switchport mode access
switchport access vlan 100
exit
interface range fastethernet 0/13-20
switchport mode access
switchport access vlan 110
exit
interface fastethernet 0/1
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
exit
</code></pre>
<h4>West-Edge-02 Switch</h4>
<p><strong>Connected Devices:</strong></p>
<ul>
<li><strong>FacStaff-06:</strong> Port Fa0/4, IP 10.12.11.15/24, Gateway 10.12.11.1</li>
<li><strong>Student-06:</strong> Port Fa0/13, IP 10.12.8.15/23, Gateway 10.12.8.1</li>
<li><strong>Lab2-01:</strong> Port Fa0/21, IP 10.12.12.75/26, Gateway 10.12.12.65</li>
</ul>
<p><strong>Switch Configuration:</strong></p>
<pre><code class="language-bash">enable
configure terminal
vlan 100
name FacStaff
vlan 110
name Student
vlan 140
name Lab2
exit
interface range fastethernet 0/4-12
switchport mode access
switchport access vlan 100
exit
interface range fastethernet 0/13-20
switchport mode access
switchport access vlan 110
exit
interface range fastethernet 0/21-24
switchport mode access
switchport access vlan 140
exit
interface fastethernet 0/1
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
exit
</code></pre>
<h2>Core Switch Configurations</h2>
<h3>East-Core-Switch-01 (Routing Switch)</h3>
<p><strong>Function:</strong> Primary router for inter-VLAN routing and gateway services</p>
<p><strong>Configuration:</strong></p>
<pre><code class="language-bash">enable
configure terminal
vlan 100
name FacStaff
vlan 110
name Student
vlan 130
name Lab1
vlan 140
name Lab2
exit
interface range fastethernet 0/1-2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
exit
interface gigabitethernet 0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
exit
ip routing
interface vlan 100
ip address 10.12.11.1 255.255.255.0
no shutdown
exit
interface vlan 110
ip address 10.12.8.1 255.255.254.0
no shutdown
exit
interface vlan 130
ip address 10.12.12.1 255.255.255.192
no shutdown
exit
interface vlan 140
ip address 10.12.12.65 255.255.255.192
no shutdown
exit
</code></pre>
<h3>West-Core-Switch-01 (Layer 2 Switch)</h3>
<p><strong>Function:</strong> Forwards traffic between West edge switches and East core switch</p>
<p><strong>Configuration:</strong></p>
<pre><code class="language-bash">enable
configure terminal
vlan 100
name FacStaff
vlan 110
name Student
vlan 130
name Lab1
vlan 140
name Lab2
exit
interface range fastethernet 0/1-2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
exit
interface gigabitethernet 0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
exit
</code></pre>
<h2>VLAN Design and IP Addressing Scheme</h2>
<h3>Complete Subnet Allocation Table</h3>

VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address
-- | -- | -- | -- | -- | --
1 | Management | 250 | 10.12.10.0/24 | 255.255.255.0 | 10.12.10.1
100 | FacStaff | 200 | 10.12.11.0/24 | 255.255.255.0 | 10.12.11.1
110 | Student | 450 | 10.12.8.0/23 | 255.255.254.0 | 10.12.8.1
130 | StuLab1 | 35 | 10.12.12.0/26 | 255.255.255.192 | 10.12.12.1
140 | StuLab2 | 35 | 10.12.12.64/26 | 255.255.255.192 | 10.12.12.65
200 | StuWireless | 900 | 10.12.0.0/22 | 255.255.252.0 | 10.12.0.1
210 | FSWireless | 650 | 10.12.4.0/22 | 255.255.252.0 | 10.12.4.1


<h3>Device IP Assignments</h3>
<h4>VLAN 100 (FacStaff) - 10.12.11.0/24</h4>
<ul>
<li><strong>FacStaff-01:</strong> 10.12.11.10 (East-Edge-01 Fa0/4)</li>
<li><strong>FacStaff-02:</strong> 10.12.11.11 (East-Edge-01 Fa0/5)</li>
<li><strong>FacStaff-03:</strong> 10.12.11.12 (East-Edge-02 Fa0/4)</li>
<li><strong>FacStaff-04:</strong> 10.12.11.13 (East-Edge-02 Fa0/5)</li>
<li><strong>FacStaff-05:</strong> 10.12.11.14 (West-Edge-01 Fa0/4)</li>
<li><strong>FacStaff-06:</strong> 10.12.11.15 (West-Edge-02 Fa0/4)</li>
</ul>
<h4>VLAN 110 (Student) - 10.12.8.0/23</h4>
<ul>
<li><strong>Student-01:</strong> 10.12.8.10 (East-Edge-01 Fa0/13)</li>
<li><strong>Student-02:</strong> 10.12.8.11 (East-Edge-01 Fa0/14)</li>
<li><strong>Student-03:</strong> 10.12.8.12 (East-Edge-02 Fa0/13)</li>
<li><strong>Student-04:</strong> 10.12.8.13 (East-Edge-02 Fa0/14)</li>
<li><strong>Student-05:</strong> 10.12.8.14 (West-Edge-01 Fa0/13)</li>
<li><strong>Student-06:</strong> 10.12.8.15 (West-Edge-02 Fa0/13)</li>
</ul>
<h4>VLAN 130 (Lab1) - 10.12.12.0/26</h4>
<ul>
<li><strong>Lab1-01:</strong> 10.12.12.10 (East-Edge-02 Fa0/21)</li>
<li><strong>Lab1-02:</strong> 10.12.12.11 (East-Edge-02 Fa0/22)</li>
</ul>
<h4>VLAN 140 (Lab2) - 10.12.12.64/26</h4>
<ul>
<li><strong>Lab2-01:</strong> 10.12.12.75 (West-Edge-02 Fa0/21)</li>
</ul>
<h2>Commands Reference</h2>
<h3>1. Navigating Cisco Switch/Router Modes</h3>
<h4>Mode Identification and Navigation</h4>
<pre><code class="language-bash"># User EXEC Mode (Switch&gt;)
Switch&gt;

# Privileged EXEC Mode (Switch#)
Switch&gt; enable
Switch#

# Global Configuration Mode (Switch(config)#)
Switch# configure terminal
Switch(config)#

# Interface Configuration Mode (Switch(config-if)#)
Switch(config)# interface fastethernet 0/1
Switch(config-if)#

# VLAN Configuration Mode (Switch(config-vlan)#)
Switch(config)# vlan 100
Switch(config-vlan)#
</code></pre>
<h4>Mode Recognition</h4>
<ul>
<li><strong>User EXEC:</strong> Prompt shows <code>&gt;</code></li>
<li><strong>Privileged EXEC:</strong> Prompt shows <code>#</code></li>
<li><strong>Global Config:</strong> Prompt shows <code>(config)#</code></li>
<li><strong>Interface Config:</strong> Prompt shows <code>(config-if)#</code></li>
<li><strong>VLAN Config:</strong> Prompt shows <code>(config-vlan)#</code></li>
</ul>
<h3>2. Creating VLANs on Switch</h3>
<h4>VLAN Creation Commands</h4>
<pre><code class="language-bash">Switch# configure terminal
Switch(config)# vlan 100
Switch(config-vlan)# name FacStaff
Switch(config-vlan)# vlan 110
Switch(config-vlan)# name Student
Switch(config-vlan)# exit
</code></pre>
<h4>Verification Commands</h4>
<pre><code class="language-bash">Switch# show vlan brief
Switch# show vlan
</code></pre>
<h3>3. Setting Access and Trunk Ports</h3>
<h4>Access Port Configuration</h4>
<pre><code class="language-bash"># Single port configuration
Switch(config)# interface fastethernet 0/4
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 100
Switch(config-if)# exit
</code></pre>
<h4>Trunk Port Configuration</h4>
<pre><code class="language-bash"># For multilayer switches (3560 series)
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport trunk encapsulation dot1q
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 100,110,130,140
Switch(config-if)# exit

# For basic switches (2960 series)
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 100,110,130,140
Switch(config-if)# exit
</code></pre>
<h3>4. Configure Interfaces in Ranges</h3>
<h4>Range Configuration Examples</h4>
<pre><code class="language-bash"># FacStaff ports on all edge switches
Switch(config)# interface range fastethernet 0/4-12
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 100
Switch(config-if-range)# exit

# Student ports on all edge switches
Switch(config)# interface range fastethernet 0/13-20
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 110
Switch(config-if-range)# exit

# Lab ports configuration
Switch(config)# interface range fastethernet 0/21-24
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 130
Switch(config-if-range)# exit
</code></pre>
<h2>Network Testing and Verification</h2>
<h3>Connectivity Tests Performed</h3>
<ol>
<li><strong>Same VLAN, Same Switch:</strong> FacStaff-01 → FacStaff-02 ✓</li>
<li><strong>Same VLAN, Different Switches:</strong> FacStaff-01 → FacStaff-05 ✓</li>
<li><strong>Inter-VLAN Routing:</strong> FacStaff-01 → Student-01 ✓</li>
<li><strong>Cross-Campus Inter-VLAN:</strong> Lab1-01 → Lab2-01 ✓</li>
</ol>
<h3>Verification Commands Used</h3>
<pre><code class="language-bash">show vlan brief
show interfaces status
show interfaces trunk
show ip interface brief
show ip route
show running-config
ping [destination IP]
</code></pre>
<h2>Key Implementation Challenges and Solutions</h2>
<h3>Challenge 1: Trunk Encapsulation</h3>
<p><strong>Issue:</strong> Core switches required trunk encapsulation configuration
<strong>Solution:</strong> Added <code>switchport trunk encapsulation dot1q</code> before trunk mode</p>
<h3>Challenge 2: Physical Connectivity</h3>
<p><strong>Issue:</strong> Many devices were not physically connected to switches
<strong>Solution:</strong> Systematically connected all devices using appropriate cable types</p>
<h3>Challenge 3: Inter-VLAN Routing</h3>
<p><strong>Issue:</strong> Initial confusion about which switch handles routing
<strong>Solution:</strong> Configured East-Core as the primary router with VLAN interfaces</p>
<h2>Lessons Learned</h2>
<h3>Network Design Principles</h3>
<ul>
<li>Physical connectivity must be established before logical configuration</li>
<li>Hierarchical design separates routing (core) from switching (edge) functions</li>
<li>VLSM allows efficient IP address space utilization</li>
<li>Consistent port assignments simplify network management</li>
</ul>
<h3>Configuration Best Practices</h3>
<ul>
<li>Use interface ranges for bulk configuration efficiency</li>
<li>Configure trunk ports before connecting switches</li>
<li>Test connectivity incrementally (Layer 1 → Layer 2 → Layer 3)</li>
<li>Maintain consistent naming conventions across all devices</li>
<li>Document all IP assignments and port mappings</li>
</ul>
<h3>Troubleshooting Methodology</h3>
<ol>
<li>Verify physical layer connectivity</li>
<li>Check VLAN assignments and memberships</li>
<li>Confirm trunk configurations and allowed VLANs</li>
<li>Validate IP addressing and default gateways</li>
<li>Test routing functionality with ping commands</li>
</ol>
<h2>Conclusion</h2>
<p>This lab successfully demonstrated the implementation of a hierarchical VLAN design using VLSM principles. The network supports 15 end devices across 4 VLANs with full inter-VLAN routing capabilities. The systematic approach to configuration and testing ensured reliable network operation across both East and West campus segment</p></body></html><!--EndFragment-->
</body>
</html>