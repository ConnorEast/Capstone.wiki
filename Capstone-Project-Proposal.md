<!DOCTYPE html>
<html><body>
<h2><b><i>Project 1:</i></b> Enterprise Ansible Deployment for Malware removal.</h2>
<h3><i>Problem Statement:</i></h3>
<span> Malware incidents in enterprise and educational networks continue to increase every year, creating higher costs for detection, response, and recovery. According to the 2024 Verizon Data Breach Investigations Report, the education sector remains one of the top three targets for ransomware attacks, with an average time of around six days before detection. At the same time, organizations are facing significant cost increases for proprietary virtualization platforms such as VMware vCenter. After Broadcom’s acquisition of VMware, licensing fees have risen sharply, with many institutions reporting 60–80% higher costs for equivalent functionality.
<br />&nbsp;<br />
Proxmox Virtual Environment (VE) is a powerful, open-source alternative to VMware that eliminates licensing fees while offering enterprise-grade virtualization features. However, setting up a secure Proxmox infrastructure and handling malware remediation across hosts and virtual machines (VMs) presents challenges. Malware infections can leave behind hidden artifacts such as registry entries, scheduled tasks, startup services, or memory artifacts, even after antivirus cleanup. Manual remediation is slow, error-prone, and inconsistent. </span>
<h3><i>Proposed Solution:</i></h3>
<span>This project will build an enterprise-grade Proxmox virtualization lab integrated with Ansible automation and open-source forensic tools. The lab will:
<br />&nbsp;<br />
<ul>
<li>Provide a safe, segmented network for controlled malware testing.</li>
<li>Use forensic tools to detect malware artifacts across both Proxmox hosts and guest VMs.</li>
<li>Employ Ansible playbooks to automate deployment, configuration, and artifact remediation, reducing human error and speeding recovery.</li>
<li>Maintain a golden image for every VM and verify integrity with cryptographic hashing to guarantee clean restoration after testing.</li>
</ul>
The environment will simulate a small enterprise network, enabling repeatable testing and demonstrating how automation can drastically improve malware response and reduce operational costs.</span>
<h3><i>Scope:</i></h3>
<span>The project will include the following:</span>
<br />&nbsp;<br />
<ol>
  <li>
    <strong>Infrastructure Setup</strong>
    <ul>
      <li>Install Proxmox VE on a Dell PowerEdge R340 server.</li>
      <li>Configure isolated network segments using a TP-Link AX5400 router and Cisco Catalyst 2960-CX switch.</li>
      <li>Deploy network monitoring tools such as Zeek and DNS filtering with Pi-hole.</li>
    </ul>
  </li>
  
  <li>
    <strong>Malware Testing</strong>
    <ul>
      <li>Obtain and safely execute at least three different malware samples (e.g., ransomware, trojans, worms) within isolated VMs.</li>
      <li>Collect and document forensic artifacts (e.g., file system changes, registry modifications, scheduled tasks, network logs, memory artifacts) using tools such as Zeek, KAPE, Volatility, etc.</li>
    </ul>
  </li>
  
  <li>
    <strong>Automation &amp; Remediation</strong>
    <ul>
      <li>Develop Ansible playbooks to:
        <ul>
          <li>Deploy hardened VM templates.</li>
          <li>Detect and remediate malware artifacts automatically.</li>
          <li>Revert systems to a golden image with hash-verified integrity.</li>
        </ul>
      </li>
    </ul>
  </li>
  
  <li>
    <strong>Golden Image Management</strong>
    <ul>
      <li>Create and maintain clean VM images using FOG or similar imaging software.</li>
      <li>Perform automated SHA-256 hash verification before and after each test to confirm image integrity.</li>
    </ul>
  </li>
</ol>
<h3><i>Success Metrics:</i></h3>
<span>Based on published automation benchmarks and internal targets, the project aims to achieve the following measurable outcomes:</span>
<br />&nbsp;<br />
<table>
  <thead>
    <tr>
      <th>Metric</th>
      <th>Baseline (Manual)</th>
      <th>Target with Proxmox + Ansible</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Mean Time to Remediation (MTTR)</strong></td>
      <td>3–5 days for artifact cleanup</td>
      <td>&lt;24–48 hours for full cleanup and verification</td>
    </tr>
    <tr>
      <td><strong>Detection-to-Remediation Lead Time</strong></td>
      <td>Several hours to days</td>
      <td>&lt;1 hour for automated playbook initiation</td>
    </tr>
    <tr>
      <td><strong>Consistency of Artifact Removal</strong></td>
      <td>~70% success rate (human error)</td>
      <td>&gt;90% successful, repeatable artifact removal</td>
    </tr>
    <tr>
      <td><strong>Parallel Remediation</strong></td>
      <td>One VM at a time</td>
      <td>Simultaneous remediation on 100% of affected VMs</td>
    </tr>
    <tr>
      <td><strong>Operational Cost Reduction</strong></td>
      <td>High VMware licensing + labor</td>
      <td>60–80% lower software costs + 50–70% fewer admin hours</td>
    </tr>
  </tbody>
</table>

<span>Additional goals:</span>
<ul>
  <li>Restore golden images and verify clean states in under 3 hours after each malware test.</li>
  <li>Produce a comprehensive 70+ page report documenting methodology, artifacts discovered, remediation scripts, and performance metrics.</li>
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
<h3><i>References</i></h3>
<ul>
  <li>Verizon. (2024). <em>Data Breach Investigations Report</em>. https://www.verizon.com/business/resources/reports/dbir/</li>
  <li>SaturnME. (2024). <em>How Proxmox Delivers Massive Cost Savings for Enterprises</em>. https://www.saturnme.com/how-proxmox-delivers-massive-cost-savings-for-enterprises/</li>
  <li>JATIT. (2022). <em>Advancing Malware Artifact Detection and Analysis through Memory Forensics</em>. https://www.jatit.org/volumes/Vol102No4/21Vol102No4.pdf</li>
  <li>ThinkMind. (2022). <em>Longitudinal Study of Persistence Vectors in Windows Malware</em>. https://www.thinkmind.org/articles/securware_2022_1_50_30018.pdf</li>
  <li>Red Hat. (2024). <em>Ansible Automation Insights Datasheet</em>. https://www.redhat.com/en/resources/ansible-automation-insights-datasheet</li>
  <li>Tamnoon. (2024). <em>Automated Cloud Remediation Guide</em>. https://tamnoon.io/blog/automated-cloud-remediation-guide/</li>
</ul>
<br><hr>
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