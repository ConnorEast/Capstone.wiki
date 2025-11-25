<!DOCTYPE html>
<html><body>
<h3><a href="https://github.com/ConnorEast/Capstone/wiki/Capstone-Project-Proposal">Project exploration:</a></h3>
<span>With the proliferation of malware incidents in both Enterprise and Educational Environments, detection, response, and recovery are paramount. On top of this, the increasing costs surrounding virtualization have led Enterprise and Educational environments to move too different providers. The goal of this project is to create a IAC [Infrastructure As Code] tool that can be used for VM deployments which can be used as a testing environment for artifact collection from multiple malware strains. </span><hr>
<h3>Practical Application:</h3>
<span>This project has multiple applications in real world scenarios; from environmental isolation, Network & Infrastructure deployments, and remediation strategy creation. Another major benefit to this project is that it will also familiarize the group with ISO/IEC 27035, NIST Frameworks 2.0 and SP 800-61r3, CIS benchmarking, and the MITRE ATT&CK framework.
</span>
<hr>
<h3><a href="https://github.com/ConnorEast/Capstone/wiki/Methodology:-Automated-Deployment-&-Malware-Remediation-Tool">Goals:</a></h3>
<span>The goal of this project is as follows:<br>
<ul>
<li>Create Golden images of various OS types. [Windows, Linux, Mac]</li>
<li>Create a tool which is able to redeploy a enterprise level environment on Proxmox. [N8N & Ansible] </li>
<li>Test Obtained, or Self Designed, Malware on the enterprise level environment created by our tool</li>
<li>Collect and Document all artifacts found on the system for integration into a remediation script. </li>
<li>Rerun environmental creation script and Malware on system before confirming remediation script is functional. </li>
</ul>
</span><hr>
<h3><a href="#">Planned Tools & Hardware:</a></h3>
<h3><b><i><a href="https://github.com/Snowboundport37/capstone-stuff/wiki/Complete-Tools-Documentation">Current Tools</a></i></b></h3>
<table><tr><td><ol>
<li><b>N8N</b>: An Open-source workflow automation platform to simplify deployments</li>
<li><b>Ansible</b>: The main program which will be used for automating the Proxmox Environment. </li>
<li><b>Pihole</b>: A DNS blocker which will be used in both the malware environment and the management network</li>
<li><b>Zeek</b>: This will be enabled for network traffic analysis, connection logging between VM's. </li>
<li><b>KAPE</b>: This will be used for windows artifact collection in order to simplify artifact collection upon malware running. </li>
</ol></td></tr></table>

<h4><b><i><a href="https://github.com/ConnorEast/Capstone/wiki/Hardware-and-Tools">Current Hardware</a></i></b></h4>
<table><tr><td><ol>
<li><b>Router</b>: TP-Link AX5400 WiFi 6 Router</li>
<li><b>Distribution Switch</b>: Pre-owned Catalyst 2960-CX</li>
<li><b>Server 1</b>: Refurbished Dell PowerEdge R430</li>
<li><b>Server 2</b>: Name Unknown <br>
<span>--- MotherBoard Manufacturer: Gigabyte Technology Co., Ltd.</span>
<br><span>--- MotherBoard Model: B365M DS3H</span>
<br><span>--- MotherBoard chipset: Intel B365</span></li>
<li><b>Server 3</b>: Cisco UCS C250 M1</li>
<li><b>Plug</b>: Kasa Smart Wifi Plug Mini</li>
<li><b></b>:</li>
<li><b>Tunnel</b>: CloudFlare based tunnel with self owned DNS</li>
</ol></td></tr></table><hr>
<h3> Key Components: </h3>
<table>
<tr><td>
<ul>
<li>Proxmoxs' Inbuilt QM commands will allow for automating deployments and information gathering. </li>
<li>Proxmoxs' Inbuilt pct and pvecm commands will be used for container and cluster management. </li>
<li>Ansible for Environment Deployment and Remediation.</li>
<li>N8N for Frontend Ansible deployments <br>
<span>--- All ansible scripts can be found <a href="https://github.com/ConnorEast/Capstone">here</a>.</span>
</li>
<li></li>
</ul>
</td></tr>









</body></html>