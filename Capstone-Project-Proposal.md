<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Enterprise Security Projects | Team Documentation</title>
</head>
<body>
    <header>
        <h1>Enterprise Security Projects</h1>
        <p><strong>Team Members:</strong> Connor East, Seraphim Gerber, Andrei Gorlitsky</p>
    </header>

    <main>
        <section>
            <h2>Project 1: Enterprise Ansible Deployment for Malware Removal</h2>

            <h3>Problem Statement</h3>
            <p>Cybercrime is on the rise, people and corporations are being affected alike, many have been stolen from and as such a solution is paramount. As technology becomes more and more prominent and the data that corporations hold becomes more and more invasive, we must learn to better protect our data. With the increase of malware written by AI continues to advance and become more complex, so too must our responses.</p>

            <h3>Proposed Solution</h3>
            <p>By mixing digital forensics and cybersecurity, the goal of our project is to create a testing environment to run malware samples on. This will allow us to locate artifacts that would be left over by specific malware and potentially ansible-ize the fixes at scale for both PVE hosts and VM's alike. After Broadcom bought Vcenter most corporations plan on changing their virtualization hosts to proxmox given it is freeware. This means a large share of this project will be both a good learning tool and an adequate job acquisition tool.</p>

            <h3>Scope</h3>
            <ul>
                <li>Create an Enterprise level virtualization using proxmox including free and open source tools [Openwrt, Pihole, zeek, kape, browmal, Ansible, nmap, et'all]</li>
                <li>Locate Malware samples for common attacks and or create malware for testing purposes</li>
                <li>Use open source tools to locate and document any and all artifacts left over on specified OS's</li>
                <li>Ansible-ize scripts to fix or minimize the damage caused by the malware</li>
                <li>Create a fog server and locate a way to confirm hash integrity of the golden image to confirm no malware got onto the golden image</li>
            </ul>

            <h3>Success Metrics [Baseline]</h3>
            <ul>
                <li>Have a functioning network infrastructure which could be applicable as an enterprise level virtualization. See SYS350 as reference [Sec350 Wiki]</li>
                <li>Have boxes disconnected from the network for malware analysis see For330 for reference [For330 Wiki]. Check hashes of the malware and the image prior to running any malware</li>
                <li>Documentation of finding is thorough and extensive. The end goal is at least a 70 page paper on findings</li>
                <li><strong>Andrei Gorlitsky</strong> will see improvements in networking/Forensic knowledge</li>
                <li><strong>Seraphim Gerber</strong> will see improvements in infrastructure deployments and tools</li>
                <li><strong>Connor East</strong> will see improvements in Automation, Scripting, and hardware setup</li>
            </ul>

            <h3>Reasons for Success</h3>
            <h4>Andrei Gorlitsky:</h4>
            <ul>
                <li>Strong Automation Ability</li>
                <li>Strong understanding of Cybersecurity fundamentals / practices</li>
            </ul>

            <h4>Seraphim Gerber: [Leahy Cyber Range/DevOps Team member]</h4>
            <ul>
                <li>Strong Stress test ability</li>
                <li>Strong Penetration testing abilities</li>
            </ul>

            <h4>Connor East: [Leahy Cyber Range/DevOps Team member]</h4>
            <ul>
                <li>Relatively strong networking/troubleshooting skills</li>
                <li>Hardware availability</li>
                <li>Strong documentor</li>
            </ul>
        </section>

        <section>
            <h2>Project 2: IOT and VR Security Analysis</h2>

            <h3>Problem Statement</h3>
            <p>With the creation and population of IOT Devices throughout modern life; security is paramount. From online camera systems, to VR equipment there is a need for major security measures over-halling. These devices continuously transmit sensitive data over tunnels with weak authentication, unencrypted traffic, and a lack of network monitoring. As such a method of detecting abnormal behavior across IoT and VR devices is necessary.</p>

            <h3>Proposed Solution</h3>
            <p>Create network scripts to better understand IOT data transmission metrics. This would help us understand the flow of traffic. This will require us to create a baseline for each device, and apply anomaly detection during continuous monitoring.</p>

            <h3>Scope</h3>
            <ul>
                <li>Recorded baseline traffic patterns must be recorded and common protocols, transmission intervals, and cloud endpoints must be noted</li>
                <li>Real time VR traffic must be monitored [Idle, Gaming, Streaming], Bandwidth and connection destinations must be noted</li>
                <li>Apply server level scripts for packet capture and analysis</li>
            </ul>

            <h3>Success Metrics [Baseline]</h3>
            <ul>
                <li>Note and compile baseline metrics for each specified IOT device</li>
                <li>Automate traffic reports</li>
                <li>Show adequate anomaly detection [Penetration testing]</li>
            </ul>
        </section>

        <section>
            <h2>Current Equipment</h2>
            <table border="1">
                <tr>
                    <th>Equipment Type</th>
                    <th>Model/Description</th>
                </tr>
                <tr>
                    <td>Router</td>
                    <td>TP-Link AX5400 WiFi 6 Router</td>
                </tr>
                <tr>
                    <td>Distribution Switch</td>
                    <td>Pre-owned Catalyst 2960-CX</td>
                </tr>
                <tr>
                    <td>Server</td>
                    <td>Refurbished Dell PowerEdge R340</td>
                </tr>
                <tr>
                    <td>Smart Plug</td>
                    <td>Kasa Smart Wifi Plug Mini</td>
                </tr>
                <tr>
                    <td>VR Equipment</td>
                    <td>Quest VR Headset</td>
                </tr>
                <tr>
                    <td>VR Equipment</td>
                    <td>Oculus Headset</td>
                </tr>
                <tr>
                    <td>Security System</td>
                    <td>Home Camera System</td>
                </tr>
            </table>
        </section>
    </main>
</body>
</html>