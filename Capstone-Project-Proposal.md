<!DOCTYPE html>
<html><body>
<h2><b><i>Project 1:</i></b> Enterprise Ansible Deployment for Malware removal.</h2>
<h3><i>Problem Statement:</i></h3>
<span> This project encompasses a college capstone for better moderation and deployments of a ProxMox based environment. The plan is for the creation of an enterprise level virtualization environment in which scripts can be natively run to make deployments simpler, manage traffic, and fix environmental issues [Such as malware distribution on the network]. Ansible will be used for both the PVE host's and VM's alike. This project was created following Broadcoms aquisition of Vcenter, subsequently increasing the costs for colleges all over the world. ProxMox, being a free open-source alteernative, seemed to be an adequate replacement and as such we want to make it simpler for the user. </span>
<h3><i>Proposed Solution:</i></h3>
<span>By mixing digital forensics and cybersecurity, the goal of our project is to create a testing environment to run malware samples on. This will allow us to locate artifacts that would be left over by specific malware and potentially ansible-ize the fixes at scale for both PVE hosts and VM’s alike. After Broadcom bought Vcenter most corporations plan on changing their virtualization hosts to proxmox given it is freeware. This means a large share of this project will be both a good learning tool and an adequate job acquisition tool.</span>
<h3><i>Scope:</i></h3>
<ul>
<li>Create an Enterprise level virtualization using proxmox including free and open source tools for. [Openwrt, Pihole, zeek, kape, browmal,  Ansible, nmap, et’all]</li>
<li>Locate Malware samples for common attacks and or create malware for testing purposes.</li>
<li>Use open source tools to locate and document any and all artifacts left over on specified OS’s.</li>
<li>Ansible-ize scripts to fix or minimize the damage caused by the malware</li>
<li>Create a fog server and locate a way to confirm hash integrity of the golden image to confirm no malware got onto the golden image.</li>
</ul>
<h4><i>Success Metrics:</i></h4>
<ul>
<li>Have a functioning network infrastructure which could be applicable as an enterprise level virtualization. See SYS350 as reference <a href="https://github.com/ConnorEast/Tech-Journal/wiki/SEC%E2%80%90350-Enterprise-&-Net-Security">Sec350 WIki</a></li>
<li>Have boxes disconnected from the network for malware analysis see For330 for reference <a href="https://github.com/ConnorEast/Tech-Journal/wiki/For330%E2%80%90MalwareAnalysis">For330 Wiki</a>. Check hashes of the malware and the image prior to running any malware.</li>
<li>Documentation of finding is thorough and extensive. The end goal is at least a 70 page paper on findings.</li>
</ul>
<h3><i>Current Equipment:</i></h3>
<table><tr><td>
<ol>
<li><b><i>Router:</i></b> TP-Link AX5400 WiFi 6 Router </li>
<li><b><i>Distribution Switch:</i></b> Pre-owned Catalyst 2960-CX </li>
<li><b><i>Server:</i></b> Refurbished Dell PowerEdge R340 </li>
<li><b><i>Plug:</i></b> Kasa Smart Wifi Plug Mini </li>
</ol>
</td></tr></table>
<br><br><hr>
<h2><b><i>Project 2:</i></b> Project 2: IOT and VR</h2>
<h3><i>Problem Statement:</i></h3>
<span>With the creation and population of IOT Devices throughout modern life; security is paramount. From online camera systems, to VR equipment there is a need for major security measures over-halling. These devices continuously transmit sensitive data over tunnels with weak authentication, unencrypted traffic, and a lack of network monitoring. As such a method of detecting abnormal behavior across IoT and VR devices is necessary</span>
<h3><i>Proposed Solution:</i></h3>
<span>Create network scripts to better understand IOT data transmission metrics. This would help us understand the flow of traffic. This will require us to create a baseline for each device, and apply anomaly detection during continuous monitoring</span>
<h3><i>Scope:</i></h3>
<ul>
<li>Recorded baseline traffic patterns must be recorded and common protocols, transmission intervals, and cloud endpoints must be noted.</li>
<li>Real time VR traffic must be monitored [Idle, Gaming, Streaming], Bandwidth and connection destinations must be noted.</li>
<li>Apply server level scripts for packet capture and analysis</li>
</ul>
<h3><i>Success Metric:</i></h3>
<ul>
<li>Note and compile baseline metrics for each specified IOT device</li>
<li>Automate traffic reports.</li>
<li>Show adequate anomaly detection [Penetration testing]</li>
</ul>
<h3><i>Current Equipment:</i></h3>
<table><tr><td>
<ul>
<li><b><i>Router</i></b>: AX5400 WiFi 6 Router</li>
<li><b><i>Distribution Switch</i></b>: Pre-owned Catalyst 2960-CX</li>
<li><b><i>Server</i></b>: Dell PowerEdge R340</li>
<li><b><i>Plug</i></b>: Kasa Smart Wifi Plug Mini</li>
<li><b><i>VR Equipment</i></b>: Quest VR Headset</li>
<li><b><i>VR Equipment</i></b>: Oculus Headset</li>
<li><b><i>IOT</i></b>: Home Camera System</li>
</ul>

</td></tr></table>
</html></body>