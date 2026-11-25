<h1>Cisco Packet Tracer Lab 02</h1>
<h2>Lab 2: Connect Two LANs with a Router</h2>

<h3>Scenario</h3>
Two CYTACS classrooms use different IPv4 networks. Deploy a router between the LANs so a PC in Classroom A can communicate with a PC in Classroom B.

<h3>Required Devices</h3>
<ul>
<li> 1 x Cisco 1941 or 2911 router</li>
<li> 2 x Cisco 2960 switches</li>
<li> 2 x PCs</li>
<li> 4 x copper straight-through cables</li>
</ul>

<h3>Addressing Plan</h3>
<table>
<tr>
<th>Device</th>
<th>Interface</th>
<th>IPv4 address</th>
<th>Subnet mask</th>
<th>Default Gateway</th>
</tr>
<tr>
<td>R1</td>
<td>G0/0</td>
<td>192.168.10.1</td>
<td>255.255.255.0</td>
<td>N/A</td>
</tr>
<tr>
<td>R1</td>
<td>G0/1</td>
<td>192.168.20.1</td>
<td>255.255.255.0</td>
<td>N/A</td>
</tr>
<tr>
<td>PC1</td>
<td>FastEthernet0</td>
<td>192.168.10.10</td>
<td>255.255.255.0</td>
<td>192.168.10.1</td>
</tr>
<tr>
<td>PC2</td>
<td>FastEthernet0</td>
<td>192.168.20.10</td>
<td>255.255.255.0</td>
<td>192.168.20.1</td>
</tr>
</table>

<h3>Tasks</h3>
<ol>
<li>Build and label the topology PC1-SW1-R1-SW2-PC2</li>
<li>Configure hostname R1</li>
<li>Configure both router interfaces using the addressing plan</li>
<li>Use no shutdown on both router interfaces</li>
<li>Configure PC1 and PC2 including their default gateways</li>
<li>Use show ip interface to confirm both router interfaces are up/up</li>
<li>Ping PC2 from PC1 and record the result</li>
<li>Save as StudentName_Lab02_TwoLANs.pkt</li>
</ol>

<h3>Evidence to Submit</h3>
<ol>
<li><b>Copy the output of show ip interface brief into your evidence sheet.</b></li>
<img width="818" height="145" alt="image" src="https://github.com/user-attachments/assets/75aa3daf-2e02-412c-ab8a-0f8d62b6d89e"/>

<li>Record the PC1-to-PC2 ping result.</li>
<img width="524" height="297" alt="image" src="https://github.com/user-attachments/assets/9bf9545b-5b25-48a8-84f4-66d73985fcc8"/>

<li>Explain the function of the default gateway in one or two sentences.</li>
<p>The default gateway is the way to “leaving” the LAN to connect your device to the Internet and other devices across the Internet. Without the correct gateway any communication or requests for information are not received or sent.</p>
</ol>

<h3>Independent Challenge</h3>
<p>Shut down R1 G0/1, observe the failure, then restore service and document the symptom and fix.</p>
<img width="525" height="260" alt="image" src="https://github.com/user-attachments/assets/54c3ab61-ad54-496c-8978-5c02548476be"/>

<p><b>Resolving Connectivity issues within two LANs</b></p>
<p><b>Symptom:</b> Unable to reach Destination Host message shown during ping from current host to destination host.</p>
<p><b>Documentation:</b></p>
<ul>
<li>Ping provides a message of: Destination host unreachable.</li>
<ul>
<li>Check the addressing of Source IP address, subnet, and default gateway of current host.</li>
<li>Check the addressing of Destination Hosts IP address, subnet, and default gateway, retry ping.</li>
<ul>
<li>Error still occurs and provides Destination host unreachable. Check router addressing for each address and status for the ports using 'show ip interface brief'. If ports are not showing 'up/up' then ports status must be corrected and retry ping.</li>
<li>If message is 'lost a packet', retry ping again to ensure the connection and all four packets sent are received. It may take a moment for connection to become live.</li>
</ul>
</ul>
</ul>
<h3>Knowledge Check</h3>
<ol>
<li><b>Why does a router require an address in each connected network?</b></li>
<p>The address is what tells the router where to send the information or from where to receive incoming information.</p>
<li><b>What does administratively down mean?</b></li>
<p>Administratively down means that the connection may have been shutdown by a person using the shutdown command.</p>
<li><b>Which table does a router consult before forwarding a packet?</b></li>
<p>A router will consult a routing table prior to forwarding packets to ensure the path packets will be sent on.</p>
</ol>


<h2>Languages & Environments Used</h2>
<ul>
<li>Cisco Packet Tracer</li>
<li>Command Line Interface (CLI)</li>
</ul>

<h2>What was learned</h2>
<p>The process of checking connections using ping and learning what ping packets and messages mean. The process and importance of checking connectivity and for the port status.</p>
