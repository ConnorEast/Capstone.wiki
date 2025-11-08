<!DOCTYPE html>
<html><body>
<h3><b><i>1. Research Design:</i></b></h3>

<h4><b><i>1.1 Research Approach:</i></b></h4>
<ul>
<li>Our research approach for this project is experimental by nature. We will be using scripts to test and validate automated malware remediation and VM deployments on multiple Proxmox nodes. This process combines infrastructure engineering, malware analysis, and automation in order to improve and streamline enterprise deployments.</li>
</ul>
<h4><b><i>1.2 Environment Type:</i></b></h4>
<ul>
<li>The environment type is currently a small enterprise environment in an isolated laboratory network. Following the creation of segmented security zones we will be ready for the implementation and execution of malware samples.</li>
</ul>
<hr>
<h3><b><i>2.1 Infrastructure Setup & Configuration:</i></b></h3>
<h4><b><i>2.1.1 Physical Infrastructure</i></b></h4>
<ul>
<li>Dell R430: --- Main Proxmox virtualization host</li>
<li>TP-Link AX5400 router: --- Main gateway for home Internet</li>
<li>Cisco Catalyst 2960-CX: --- Allows the server to connect to the TP-Link Router. Logging will be enabled.</li>
<li>Kasa SmartPlug: --- Used for remote power management.</li>
</ul>
<h4><b><i>2.1.2 Initial Server Configuration:</i></b></h4>
<ul>
<li>Install Proxmox VE on server</li>
<li>Configure storage pools for VM storage [ongoing]</li>
<li>Enable hardware virtualization</li>
</ul>
<h3><b><i>2.2: Network Architecture</i></b></h3>
<h4><b><i>2.2.1 Network Segmentation</i></b></h4>
<ul>
<li>The malware network needs to be segmented so that outbound traffic is not available for the malware if we intend to run any C2 attacks</li>
</ul>
<h4><b><i>2.2.2 Network Security Controls</i></b></h4>
<ul>
<li>Configure firewall to prevent outbound traffic from the malware network. This should include NAT with strict filtering, Pi-hole for DNS filtering, and traffic capturing on the switch.</li>
</ul>
<h4><b><i>2.2.3 Network Monitoring Infrastructure</i></b></h4>
<ul>
<li>Deploy Zeek for network traffic analysis, connection logging, DNS querying, HTTP requests, and file transferring</li>
</ul>
<h3><b><i>2.3 Virtual Machine Infrastructure:</i></b></h3>
<h4><b><i>2.3.1 Baseline VM Templates</i></b></h4>
<ul>
<li>Windows 10:</li>
<li>Windows 11:</li>
<li>Windows Server 2019/2022:</li>
<li>Ubuntu Server</li>
<li>Kali Linux</li>
<li>Vyos [Important: confirm MAC address is not the same for any deployment of this machine]</li>
</ul>
<h4><b><i>2.3.2 VM Configuration Standards</i></b></h4>
<ul>
<li>Fixed CPU allocation: (2 cores)</li>
<li>Memory Allocation: (4-8GB)</li>
<li>QEMU Guest Agent Installed: (used for automation)</li>
<li>Deployer Account for Ansible integration</li>
<li>Logging and auditing enabled</li>
</ul>
<h4><b><i>2.3.3 Golden Image Management</i></b></h4>
<ul>
<li>Install FOG for image capture and deployment</li>
<li>Create golden images based on <a href="https://github.com/ConnorEast/Capstone/wiki/Literature-Review">CIS benchmark</a></li>
<li>Generate SHA256, MD5, and DeepHash for each golden image.</li>
<li>Store images and hashes in a database.</li>
<li>Document Image creation date, installed software, patch level, and overall creation of the golden image</li>
</ul>
<hr>
<h3><b><i>3.1 Ansible & N8N Environment Creation Scripting:</i></b></h3>
<h4><b><i>3.1.1 VM Environment Script Creation</i></b></h4>
<ul>
<li>Create an enterprise level creation script for testing purposes and make it modular later for class deployments. This should include network creation & post deployment snapshots.</li>
<li>Create a script to check the IPs of all VMs on the Proxmox network for quality assurance.</li>
<li>Create a script to apply CIS Benchmarks.</li>
<li>Create an Ansible script to join VMs to a test domain.</li>
<li>Create a script to redeploy golden image templates to VMs depending on changes to a VMs base hash.</li>
</ul><hr>
<h3><b><i>4.1 Malware Sample Handling:</i></b></h3>
<h4><b><i>4.1.1 Sample Acquisition</i></b></h4>
<ul>
<li>Professor Duane -- Potential sample from FOR350 </li>
<li>Cyber Range -- Guaranteed acquisition of non malicious malware</li>
<li>Malware Bazaar -- Reputable source for malware</li>
<li>Self Created Malware -- TBD</li>
</ul>
<h4><b><i>4.1.2 Sample Criteria</i></b></h4>
<ul>
<li>The three major attacks we should collect samples for are 1. Ransomware; 2. Worm; 3. RAT. None of the samples should have a C2 server connection. None of them must be able to make it out of the network segment created for it.</li>
</ul>
<h3><b><i>4.2 Safe Handling Procedure:</i></b></h3>
<h4><b><i>4.2.1 Storage Security:</i></b></h4>
<ul>
<li>Until deployment, all malware samples should be encrypted to decrease risk of accidental infection. Passwords must be complex; minimum of 14 alpha-numeric characters. Maintain a chain of custody document for each malware sample, including any applicable VM names, VM IDs and usage times.</li>
</ul>
<h4><b><i>4.2.2 Execution Safety:</i></b></h4>
<ul>
<li>During the testing of the malware samples, it is imperative to disconnect internet access or route through a controlled sink to decrease system risk. VM snapshots should be used prior to execution and execution must be closely monitored.</li>
</ul>
<hr>
<h3><b><i>5.1 Malware Data Collection</i></b></h3>
<h4><b><i>5.1.1 Baseline System Documentation:</i></b></h4>
<ul>
<li>Prior to running any malware on any golden image based VMs, we must ensure to grab a full system hash and check timestamps. Print and save all registry exports. Check running processes and services. Check all active net connections and their corresponding port. Check any and all scheduled tasks and startup items.</li>
</ul>
<h4><b><i>5.1.2 Malware Execution Monitoring</i></b></h4>
<ul>
<li>The major tools we will use for real-time monitoring will be Sysinternals Suite, Process Monitor for registry changes, Zeek for network traffic, and Pi-hole for DNS. The Cisco switch log may be used if internet is left on during the execution of the attack. Each piece of malware will be left to run for 15 minutes.</li>
</ul>
<h4><b><i>5.1.3 Post Execution Forensics Analysis</i></b></h4>
<ul>
<li>A KAPE server should be employed only for the forensics testing environment in order to collect Windows event logs, prefetch files, registry hives, browser history, recent files, scheduled tasks, windows service configurations, and persistence locations related artifacts. Memory forensics, file systems, and network traffic analysis would come in next. These can be completed using Sysinternals tools and other internal commands + Zeek.</li>
</ul>
<h4><b><i>5.1.4 Forensic Analysis Documentation:</i></b></h4>
<ul>
<li>For this section we actively need to create an artifact repository for file system, registry, scheduled tasks, services, network, and memory artifacts. This repository needs to include file paths, registry keys, process names, indicators of compromise, and a description of what the artifact is meant for.</li>
</ul>
<h3><b><i>5.2 Malware Remediation Scripting</i></b></h3>
<h4><b><i>5.2.1 VM Hardening Script</i></b></h4>
<ul>
<li>This section should be covered by the original deployment script, however, at this step, implementation of other benchmarks to our deployment would be beneficial.</li>
</ul>
<h4><b><i>5.2.2 Artifact Detection Playbook</i></b></h4>
<ul>
<li>Using the information provided from section "5.1.4 Forensic Analysis Document," create scripts using base Proxmox/Ansible/N8N tool suites to scan file systems, query for persistence mechanisms, enumerate scheduled tasks and services, check net connections, and potentially generate a report with the findings.</li>
</ul>
<h4><b><i>5.2.3 Remediation Playbook</i></b></h4>
<ul>
<li>Using the Artifact Detection Playbook, we will create a script that stops known malicious processes, removes malicious files, registry keys and scheduled tasks. Other tasks that will need to be done will be to clear persistence mechanisms, flush DNS cache, reset network configurations, apply security patches, and generate a summary log of the changes done.</li>
</ul>
<hr>
<h3><b><i>6.0 Full Testing & Leahy Center Implementation (?)</i></b></h3>
<h4><b><i>6.0.1 Redeploy a Testing Environment</i></b></h4>
<ul>
<li>Use the deployment script to redeploy the infrastructure without the KAPE server or any other monitoring tools. This is to be done so we can fully test if our network itself can be secured solely from our scripts.</li>
</ul>
<h4><b><i>6.0.2 Run the Malware Strains</i></b></h4>
<ul>
<li>When run on our system, this will be left for a total of 15 minutes before script based remediation will be used. This will allow any and all artifacts to be collected on our system.</li>
</ul>
<h4><b><i>6.0.3 Use Scripts for Remediation</i></b></h4>
<ul>
<li>Use remediation scripts and check to see if any of the malware is still on the artifacts are still located on the system. </li>
</ul>
<h4><b><i>6.0.4 Implement at Leahy Center [If Applicable]</i></b></h4>
<ul>
<li>Theoretical deployment of scripts at Leahy Center for a more thorough class deployment can be completed. </li>
</ul>


</body></html>
</html>