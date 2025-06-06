<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Cisco Networking Basics: Switch Configuration &amp; MAC Table Learning (Packet Tracer)</h1>
<h2>🚀 Summary</h2>
<p>This guide is based on a walkthrough video on how to interact with a Cisco switch using Cisco Packet Tracer and real devices. It covers the basics of switch boot-up, user/privileged modes, configuring a hostname, and understanding MAC address table learning.</p>
<hr>
<h2>📌 Useful Concepts</h2>
<h3>Cisco IOS</h3>
<ul>
<li>
<p>Cisco devices run an OS called <strong>Cisco IOS</strong> or <strong>IOS XE</strong>.</p>
</li>
<li>
<p>It is NOT the same as Apple iOS.</p>
</li>
</ul>
<h3>Switch Boot-Up</h3>
<ul>
<li>
<p>Switches boot and may prompt: <code inline="">Would you like to enter the initial configuration dialog?</code></p>
<ul>
<li>
<p>Recommended: Type <code inline="">no</code></p>
</li>
</ul>
</li>
</ul>
<h3>Console Access</h3>
<ul>
<li>
<p>Legacy: Console cable from COM port to switch.</p>
</li>
<li>
<p>Modern: USB-to-COM adapter or micro USB.</p>
</li>
<li>
<p>Use <strong>PuTTY</strong> to connect via serial (e.g. COM8).</p>
</li>
</ul>
<h3>IOS CLI Modes</h3>

Mode | Prompt | Purpose
-- | -- | --
User EXEC Mode | > | Limited view-only commands
Privileged EXEC | # | Full access to view/run commands
Global Config Mode | (config)# | Configure system-wide settings


<hr>
<h2>🧠 Basic CLI Commands</h2>
<h3>Navigation &amp; Autocomplete</h3>
<pre><code class="language-bash">?               # Shows available commands
TAB             # Autocompletes command
UP Arrow        # Recall last command
</code></pre>
<h3>Mode Transition Commands</h3>
<pre><code class="language-bash">enable          # Move from user to privileged mode
disable         # Back to user mode
configure terminal  # Enter global config mode
end             # Exit to privileged mode
exit            # Exit a session or mode
</code></pre>
<h3>Show Commands (Read-Only)</h3>
<pre><code class="language-bash">show version                # Display IOS version and uptime
show mac address-table      # View MAC address learning table
</code></pre>
<hr>
<h2>🧾 MAC Address Table</h2>
<ul>
<li>
<p>Switches learn MAC addresses dynamically when devices send traffic.</p>
</li>
<li>
<p>Command:</p>
</li>
</ul>
<pre><code class="language-bash">show mac address-table
</code></pre>
<h3>MAC Address Table Example Output:</h3>
<pre><code>Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0011.2233.4455    DYNAMIC     Gi1/1
   1    00aa.bbcc.ddee    DYNAMIC     Gi1/3
</code></pre>
<h3>Key Concepts:</h3>
<ul>
<li>
<p><strong>DYNAMIC</strong> means the MAC was learned when traffic was detected.</p>
</li>
<li>
<p><strong>Ports</strong> correspond to physical switch interfaces (e.g. <code inline="">GigabitEthernet1/1</code>).</p>
</li>
<li>
<p>If a device moves ports, the switch removes the old MAC entry and learns the new one.</p>
</li>
</ul>
<hr>
<h2>🛠️ Factory Reset + Reload</h2>
<pre><code class="language-bash">erase startup-config     # Erases configuration
reload                   # Reboots the switch
</code></pre>
<hr>
<h2>💡 Tips</h2>
<ul>
<li>
<p>Spanning Tree Protocol (STP) can delay port activity for ~30 seconds.</p>
</li>
<li>
<p>MAC address entries timeout after inactivity.</p>
</li>
<li>
<p>Use <code inline="">ipconfig /all</code> on Windows to verify MAC address.</p>
</li>
<li>
<p>Use Packet Tracer for practice; real switches have more commands.</p>
</li>
</ul>
<hr>
<h2>🧪 Example Workflow in Packet Tracer</h2>
<ol>
<li>
<p><strong>Boot the switch</strong> → Say <strong>No</strong> to initial config dialog.</p>
</li>
<li>
<p>Enter CLI → Press <strong>Enter</strong>.</p>
</li>
<li>
<p>Enter privileged mode:</p>
<pre><code class="language-bash">enable
</code></pre>
</li>
<li>
<p>Enter global config mode:</p>
<pre><code class="language-bash">configure terminal
</code></pre>
</li>
<li>
<p>Set hostname:</p>
<pre><code class="language-bash">hostname S1
</code></pre>
</li>
<li>
<p>Exit and save config:</p>
<pre><code class="language-bash">end
write memory
</code></pre>
</li>
<li>
<p>View MAC address table after devices communicate:</p>
<pre><code class="language-bash">show mac address-table
</code></pre>
</li>
</ol>
<hr>
<h2>📚 Terms</h2>
<ul>
<li>
<p><strong>CLI</strong>: Command Line Interface</p>
</li>
<li>
<p><strong>IOS</strong>: Internetwork Operating System</p>
</li>
<li>
<p><strong>MAC Table / CAM Table</strong>: Mapping of MAC addresses to switch ports</p>
</li>
<li>
<p><strong>Spanning Tree Protocol</strong>: Prevents loops in switch topology</p>
</li>
</ul>
<hr>
<h2>✅ Final Thoughts</h2>
<p>The best way to learn networking is to build and break small labs. Use Packet Tracer or physical equipment to reinforce CLI skills and core concepts like MAC address learning. Repetition and hands-on practice are key to success.</p>
<hr>
<p><strong>📦 Repo maintained by:</strong> [Your GitHub Handle Here]<br>
<strong>🎓 Based on video lesson by:</strong> David Bombal or similar resource</p></body></html><!--EndFragment-->
</body>
</html>