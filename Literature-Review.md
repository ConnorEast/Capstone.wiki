<!DOCTYPE html>
<html><body>
<h3><b><i>Tool Review:</i></b></h3>
<span>This section details the tools relevant to our project. Every source used is linked and will additionally be listed in our Bibliography.</span><br><br>
<table><tr><th>Tool</th><th>Description</th></tr>
<tr><td><b>Terraform</b>:</td>
<td><ul>
<li>Terraform, the de facto lead in Infrastructure as Code (IaC) technology, allows for the application of Hashicorp Configuration Language (HCL) to define infrastructure as code. The tool itself is useful for automation as long as the required API key has been installed into it. One of the main reasons provided for use of the tool is to cut down on user inaccuracies <a href="https://spacelift.io/blog/terraform-infrastructure-as-code">[1]</a>. Some well known API connections being AWS, Azure, GCP, Kubernetes, Helm, Github, Splunk, and DataDog <a href="https://developer.hashicorp.com/terraform/tutorials/aws-get-started/infrastructure-as-code">[2]</a>. The reason this tool was researched is due to its similarities with Ansible. A tool which will be used in our environment. Similarities include the fact both are agentless, both use ssh to perform configuration, and both are considered masterless. The tools themselves are similar outside of language, syntax, and their default approach <a href="https://spacelift.io/blog/ansible-vs-terraform">[3]</a>. One thing to note is that companies will often use both in tandem.</li>
</ul></td></tr>
<tr><td><b>Pulumi</b></td>
<td><ul>
<li>Pulumi, is an open source IAC used to define, deploy and manage cloud based deployments using multiple coding languages. You can use TypeScript, Python, C#,Go,F# and Java <a href="https://docs.aws.amazon.com/prescriptive-guidance/latest/choose-iac-tool/pulumi.html">[4]</a>. The main benefit to Pulumi is its ability to use well known and complex languages for more specificity. <a href="https://www.pulumi.com/product/infrastructure-as-code">[5]</a>. In some cases it is reliant on API’s as most other IAC’s are. This will be similar to our project as it will use ansible and N8N to run infrastructure queries and deployments quickly and simply.</li>
</ul></td></tr>
<tr><td><b>Ansible</b></td>
<td><ul>
<li>Ansible connects to systems over SSH and runs commands without installing any software on them. You write "playbooks" in simple YAML that describe what you want done, and Ansible figures out how to do it. It can manage thousands of systems simultaneously and ensure they're all configured identically.</li>
</ul></td></tr>
<tr><td><b>Puppet</b></td>
<td><ul>
<li>Puppet is a pretty well known enterprise configuration management platform for automated deployments, security enforcement, and remediation across large scale environments. This tool is meant to decrease the burden of environmental remediation by completing real-time audit reports and automated enforcement <a href="https://www.puppet.com/">[6]</a>. The major similarity between this tool and our capstone project is that both have the goal of remediation. There is also a parallel with Puppets automated deployment and our goal of automated VM deployments.</li>
</ul></td></tr>
<tr><td><b>Chef</b></td>
<td><ul>
<li>Chef is an enterprise automation platform that targets management, security compliance and overall infrastructure remediation. It is a consistent infrastructure tool for remaining compliant to CIS standards with little human moderation. A nice part about this program is that it has the inbuilt ability to rotate its keys <a href="https://www.chef.io/products/chef-infra">[7]</a>. This tool is almost an exact parallel to the type of tool we wish to build for the LeahyCenter LLC. It contains system remediation, the ability for large scale deployments, and security compliance tools. <a href="https://www.chef.io/blog/configuration-and-compliance-as-code-with-vmware-and-chef"[8]</a></li>
</ul></td></tr>
<tr><td><b>Packer</b></td>
<td><ul>
<li>This open source tool is used for the creation and templating of a golden image. A ISO, Qcow2, [et;all] image which can be used for redeploying at mass scale <a href="https://developer.hashicorp.com/packer/tutorials/cloud-production/golden-image-with-hcp-packer">[9]</a>. These images can often be used in addition to a fog server for large scale deployments. This directly relates to our project due to the fact that the tool aligns perfectly with our expectation to redeploy golden images should the cryptographic hash not be expected.</li>
</ul></td></tr>
<tr><td><b>Veewee</b></td>
<td><ul>
<li>This tool is used for the creation of KVM’s and VM images. It is also used for automating the creation process, provisioning and packaging of specific VM images <a href="https://www.graphapp.ai/engineering-glossary/devops/veewee">[10]</a>. This is similar to the project as we want to make deployments of VMs simpler for the administrative user. Both this tool and the project match in scope by allowing for rapid deployment of clean and consistent environments</li>
</ul></td></tr>
<tr><td><b>Vagrant</b></td>
<td><ul>
<li>This tool is used for deploying environments through automated means. It was designed to decrease the amount of time between deployments and allow for a more seamless transition. It can be used to automatically install software and alter configurations of servers <a href="https://developer.hashicorp.com/vagrant/intro">[11]</a></li>
</ul></td></tr>
<tr><td><b>Red Hat Satellite && Suse Manager</b></td>
<td><ul>
<li>Satellite works as a remote management tool created specifically for system administrators. Its purpose being for automated patch management, system updating, and compliance checks on remote machines <a href="https://medium.com/hybrid-cloud-survival-guide/benefits-of-deploying-red-hat-satellite-and-ansible-for-patch-management-6461220ad5c5">[12]</a>. For Suse manager it is essentially the same as Satellite but its main focus is on Linux based distributions This correlates with our project as it parallels our goals of automated malware artifact cleanup and system restoration.</li>
</ul></td></tr>
<tr><td><b>ManageEngine OpManager && Zabbix && Nagios</b>
<td><ul>
<li>All of the tools above are network and infrastructure monitoring tools. ManageEngine is used to analyze network infrastructure with a focus on integrated troubleshooting and configuration management <a href="https://www.manageengine.com/network-monitoring/">[13]</a>. While Manage Engine doesn’t necessarily correlate with the goals of the project, its centralized alerting capabilities might be a good thing to research for the end of our project depending on how much time is left.</li>
<li>Zabbix is an open source monitoring tool for VMs which collects and displays basal VM metrics. As a tool, Zabbix, allows for performance monitoring and cloud services <a href="https://www.grandmetric.com/zabbix-network-monitoring">[14]</a>. This tool relates to the project through its ability to detect system changes indicating a potential for malware presence on proxmox VMs.</li>
<li>Nagios is an open source event monitoring engine that is meant to prevent IT downtime. It does this by maintaining moderation of systems while alerting services for servers, switches, applications failure <a href="https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/about.html">[15]</a>. This tool only relates to the project because of its ability to check for system state changes and alert infrastructure. Implementing alert infrastructure into our tool would only heighten the overall production quality of our tool.</li>
</ul></td></tr>

</table><br><hr>
<h3><b><i>Benchmark Review:</i></b></h3>
<table>
<tr><th><b>BenchMark Name</b></th><th>Description</th></tr>
<tr><td><b>ISO/IEC 27035 Incident Management</b></td>
<td><ul>
<li><span>Remediation processes often are not fully comprehended and as such, undetermined measures, failures in service, and other issues will often arise. In most cases vulnerability can be caused by a variety of weaknesses in OS's or applications. The 5-phase process suggested for Incident manage consists of the following: <a href="https://www.iso27001security.com/html/27035.html">[16]</a></span> <br>
<section>~~~ <b>1. Plan & Prepare</b>: Create a management policy<br>
~~~ <b>2. Identify & Report</b>: Locate and report events to a centralized system<br>
~~~ <b>3. Assess and decide</b>: Confirm the incident is indeed an incident and formulate a response. <br>
~~~ <b>4. Respond</b>: Contain, Eradicate, recover from and analyze the incident. <br>
~~~ <b>5. Learn</b>: This section is essentially to modify your management policy in order to decrease the likelihood of these causing issues in the future</section>
<br><br>
<span>There is more to this specific benchmark however, this will be more thoroughly explained through how it relates to the project. This relates to the project as it provides a structured approach for detecting, reporting, assessing, and responding to incidents which is the second part of our project. By implementing basic risk-management and incident response into our project we hope to improve and make the tool more reliable for large scale enterprises. The major consideration to keep in mind is that, given our project will be mostly autonomous, concepts present in this framework will need to be present in our scripts. </span>
</li>
</ul></td></tr>
<tr><td><b>MITRE ATT&CK Framework</b></td>
<td><ul>
<li>This framework goes over the tactics and techniques modern day threat actors have used and as such is a great reference for automating threat hunting and remediation. The major part to this framework which will benefit our project would be the TTPS [Tactics, Techniques and Procedures] listed by this framework. It shows sub techniques and procedure run by actual malware strains. <a href="https://attack.mitre.org/">[17]</a>
<br><br> The reason this will be useful for our project as its goes over and will help explain how malware samples compromise our systems. Everything from how they are executed, how they Persist on the system, how they evade Defense monitoring; and more can be used in further explaining high level concepts.
</li>
</ul></td></tr>
<tr><td><b>NIST Cybersecurity Framework 2.0 and SP 800-61r3</b></td>
<td><ul>
<li>This framework focuses on the base functions necessary for a proper cybersecurity response. Its main functions are "Govern", "Identify", "Protect", "Detect", "respond", and "recover". All steps have their own connection to the project and justification for discussion in our project. Below you can see a description of each phase as well as how it relates to our project: <a href="https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf">[18]</a><br>
<section>~~~ <b>1. Govern</b>: This section is primarily supporting the preparation phase as it establishes the foundation for incident response. By having thorough policies, procedures, and individual responsibility delineations; you will have a better ability to manage potential incidents. This can also be helpful for legal and regulatory compliance. Overall, this section doesn't majorly relate to our project outside of basal incident response. <br>
~~~ <b>2. Identify</b>: This section spans the preparatory, as well as the detection & analysis phases of source 18. Its main role in said phase is for asset discovery, threat intelligence and vulnerability management. By managing ones Assets; you better know what needs to be protected. By understanding the Threat landscape you can better located known vulnerabilities on your system. Finally, by understanding your risk tolerance and your prioritization you will better know the amount of resources in which you will need for the completion of your project. The major sectors of this that correlate to our project are Asset Inventory collection and Risk Identification.<br>
~~~ <b>3. Protect</b>: This item is considered to be primarily a member of the Preparation Phase. It is used specifically for the goal of limiting incidents through safeguard implementation. This include's access control and authentication, security awareness training, data protection, and system hardening specifically. In relation to our project system hardening would be the closest. We want to implement VM creation as well as VM hardening, server hardening and general implementation of security software.<br>
~~~ <b>4. Detect</b>: This item directly correlates with the Detection & Analysis phase for the purpose of monitoring and event identification. This includes log analysis, anomaly detection, and threat hunting activities. A major part of this is that the function must support successful incident response and recovery activities. Given our project will eventually include anomaly detection and log collection this section directly connects to our goals.<br>
~~~ <b>5. Respond</b>: This item directly connects to the Containment, Eradication, and Recovery Phase and focuses specifically on Active Incident Response Activities such as Incident containment, evidence collection, communication and threat mitigation actions.<br>
~~~ <b>6. Recover</b>: This section is a part of both the Recovery portion of Phase 3 and the Post-Incident Activity phase. The only part of this which actively relates to our project is the service level restoration aspect.</section>
<br><br></li>
</ul></td></tr>
<tr><td><b>CIS (Center for Internet Security) Benchmarks</b></td>
<td><ul>
<li>This benchmark is by far the most comprehensive and correlative benchmark for our project. It serves as both a foundation for the creation of a secure infrastructure, as well as a compliance benchmark. The major part of this benchmark would be the CIS Debian 12 Benchmark which goes over Debian, the base OS type for Proxmox, and how to harden it. Things like Host OS Security, Network Security, Access Controls, and Logging and Monitoring are all specified by this documentation <a href="https://www.cisecurity.org/cis-benchmarks">[19]</a>. For golden image deployments we can also look at their benchmarks as they have some for windows, ubuntu, debian, and more. Some of the major items that should be integrated into our system are as follows:
<br>~~~ <b>1. Proxmox VE Hardening</b>: Improve host OS security, network security, access management, and monitoring implementation.
<br>~~~ <b>2. VM hardening</b>: Use the benchmarks to harden our VM template golden images
<br>~~~ <b>3. Compliance Integration</b>: Using ansible we should implement compliance checks both during and following deployment.
<br>~~~ <b>4. Improve Hardware Security</b>: Apply CIS networking device benchmark to the TP-Link and Cisco Switch.<br><br>
The major benefit which will come from the implementation of this specific benchmark would be two fold. Firstly it will prepare us for the compliance requirements most companies require (Soc, PCI-DSS, etc). Secondly it will teach us how to build our own infrastructure-as-code program through ansibilization. </li>
</ul></td></tr>
<tr><td><b></b></td>
<td><ul>
<li></li>
</ul></td></tr>
<tr><td><b></b></td>
<td><ul>
<li></li>
</ul></td></tr>
</table>
<br><hr>
<h3><b><i>Academic Literature Review</i></b></h3>
<h4><a href="https://www.researchgate.net/publication/325248581_Unleashing_Full_Potential_of_Ansible_Framework_University_Labs_Administration">Unleashing Full Potential of Ansible Framework: University Labs Administration</a></h4>
<span><b><i>Overview</i></b>: Ansible, A language programmed using python, is a large contributor in IaC [Infrastructure as code] environments. The document spans how the DevOp's team, using Ansibles language YAML, was able to bridge the knowledge gap between IT operations professionals and software developers. For practical application, the Ansible based platform was tested at Brno University of Technology following its completion. They then go into comparisons between other IaC platforms such as Chef, Puppet, SaltStackm CloudFormation and Terraform in comparison to Ansible. Specific packages will be required depending on the goal of the ansible script. for installing or removing items on a windows VM or computer, chocolatey must be installed. </span>
<img width="479" height="237" alt="image" src="https://github.com/user-attachments/assets/c494f0a7-44ba-424c-90ba-29dcc8a005c4" /><br>
<span><b><i>Major Points</i></b>: 
<ul>
<li>Idempotency: an IaC principle whos sole purpose is to reconfigure an environment to basal metrics as to achieve consistent configuration for environmental recreation, script deployments, et;all.  </li>
<li>Deployment needs: For the intended scenario the scripts used must be able to install or uninstall programs from multiple OS distributions; in addition to enabling system operations, displaying information, restarting and shutting down stations, user creation and more.</li>
<li>Playbook Scripting: Playbooks can have a lot of inbuilt host information or it can use roles. Different devices will require different syntax so configuring with that in mind is a must</li>
</ul>
</span>
<br><br><hr><h4><a href="https://acnsci.org/journal/index.php/etq/article/view/36">The practice of developing the academic cloud using the Proxmox VE platform</a></h4>
<span><b><i>Overview</i></b>: This paper discusses the practical implementation of cloud based computing into a Proxmox based educational infrastructure. This paper was designed for locations with limited qualified IT staff, as well as education institutions which may not have the resources for self hosted virtual environments. Given this paper is originally surrounding Ukraine, it is pertinent to mention that the means in which universities, schools, or government agencies act may not relate fully to western conceptualizations. Given cloud services ability for virtualization of computing resources, high productivity, reduced cost, and scalability it is a logical next step to implement virtualization. Given Proxmox is free and open source, colleges and universities with minimal budgets can see improved performance, operational integrity, scalability, and perform reliable and cost effective risk assessment tests. While I doubt we will add cloud computing into our project, parts of this can most definitely be incorporated into our project</span>
<img width="902" height="413" alt="image" src="https://github.com/user-attachments/assets/9a34f122-aa6e-41c2-b143-ee5cacc932fc" />

<br><br><hr><h4><a href="https://cybersecurity.springeropen.com/articles/10.1186/s42400-019-0043-x">An emerging threat Fileless malware: a survey and research challenges</a></h4>
<span><b><i>Warning: May be too specific for this project but still a good read.</i></b></span><br>
<span><b><i>Overview</i></b>: This document is made for the explicit purpose of talking about multifarious [multivariable and varied] fileless malware strains that run off legitimate processes . While, we will not be explicitly using Fileless malware some items of this may be useful for further reference. Fileless malware takes control of vulnerabilities in locally installed legitimate software's in an effort to exploit and load a script in memory without requiring any interaction with the local file systems. Tools inbuilt in windows such as WMI and PowerShell have been found too be two of said programs which contain vulnerabilities for Fileless malware. Interestingly it seems that Microsoft's .NET framework revolutionized the malware industry as it allowed malware creators to essentially interact with the operating system and exploit inbuilt vulnerabilities in products using said framework. Fileless malware can be used for Reconnaissance, execution, persistence, or data theft. The lifecycle begins with the attack vector [first infection], followed by the execution of the malware, and finally escalation into a trusted source. </span><br>
<img width="786" height="376" alt="image" src="https://github.com/user-attachments/assets/c9227396-4e1e-4b94-8886-18c891cccff4" /><br><br>
<span><b><i>Malware Types:</i></b></span><ul>
<li><b><i>Memory-Resident Malware</i></b>: This type of malware remains in memory until it is called by a legitimate process or authenticate process. Some examples would be Code Red, SQL Slammer, and Poweliks. Poweliks upon being ran added 2 registry keys for persistence.</li>
<li><b><i>Windows Registry Malware</i></b>: This form of malware installs a registry key with obfuscated and encrypted JavaScript for execution using PowerShell or WMI. If powershell is used then the encoded shellcode is injected into a process using a technique called Process Hollowing. A example of this would be PowerWare.</li>
<li><b><i>Rootkits fileless malware</i></b>: This type of malware requires admin level credentials and is not considered fully fileless. An example of this would be Phase bot which stole victim information and FTP data. It hid itself in registry.</li>
</ul><br>
<span><b><i>System Behavior Detection:</i></b></span>
<ol>
<li>Monitor Remote command execution in PowerShell</li>
<li>If the user had admin privileges for WMI and .NET framework base class libraries</li>
<li>If a program is running in main memory there is the possibility for maliciousness</li>
<li>Event ID 4688: monitoring of processes created by PowerShell is paramount</li>
<li>Event ID 7040: Monitor that it is set to disabled and has not been changed</li>
<li>Event ID 10148: This mould be to monitor WS-Management related requests to specific IP's and Ports.</li>
</ol><br>
<span><b><i>rule based detection:</i></b></span>
<ol>
<li>If cmd.exe has the parent of winword.exe, excel.exe, powerpnt.exe or outlook.exe and a child process of powershell.exe its likely malware</li>
<li>if cmd.exe has the parent of winword.exe, excel.exe, powerpnt.exe or outlook.exe that is cause for suspicion</li>
<li>If powershell.exe has the parent process of winword.exe that is cause for suspicion</li>
</ol>
<img width="705" height="431" alt="image" src="https://github.com/user-attachments/assets/03ac52ce-a9e7-4faf-a58e-b54a38c19c3f" /><br>
<span><b><i>Detection and collection:</i></b></span>
<ol>
<li>Malicious files are interpreted files such as JavaScript, Visual Basics, and PowerShell. </li>
<li>Detection methods must decrease the amount of false positives.</li>
</ol><br>
<span><b><i>Correlation to Project</i></b>: This document is made for the full explanation of showing attack vectors of fileless malware. Almost all instances specified in this relate to Registry edits using PowerShell or WMI for escalation. Many in built system tools can give unnecessary access so scripting reconnaissance for the specific registry and events present in this academic resource would improve the scope of our project. With this information we will be able to make our tool significantly better.</span>
<br><br><hr><h4><a href="https://www.researchgate.net/publication/376476103_Systematic_Analysis_of_Infrastructure_as_Code_Technologies">
Systematic Analysis of Infrastructure as Code Technologies</a></h4>
<span><b><i>Overview</i></b>: This document goes over what IAC technologies are, their purpose, and finally has the goal of getting you to implement IAC technology. Given our project is by extension a IAC for proxmox, this was a logical option for this literature review. This study found the following usage percentaged; CloudFormation 51%, Terraform 30%, Ansible 20%, Chef: 14%, Puppet:16%, and SaltStack at 10%. The purpose of IAC tools is for scripting processes which can be carried out in a infastructure. Some of the main concepts for analyzing IaC tools are idempotency, approach, statelessness, architecture, infastructure state, programming language compatability, data format, management purpose, scalability, security, and cloud intergration. Our project will specifically be analized for idempotency, approach, architecture, infastructure state, management purpose, scalability, and security respectively.</span>
<img width="937" height="536" alt="image" src="https://github.com/user-attachments/assets/c322dd5f-e332-4461-9570-83f13675cb43" />
<br><br><hr>
<br><br><hr><h4><a href="[=](https://research-ebsco-com.cobalt.champlain.edu/c/uomcmi/search/details/ukuyrpusvz?limiters=&q=practical%20malware%20analysis)">Practical Malware Analysis by Michael Sikorski & Andrew Honig</a></h4>
<span><b><i>Overview</i></b>: </span>

<br><br><hr>
<h3><b><i>Sources</i></b></h3>
<ul>
<li>(PDF) Systematic Analysis of Infrastructure as Code Technologies, www.researchgate.net/publication/376476103_Systematic_Analysis_of_Infrastructure_as_Code_Technologies. Accessed 29 Sept. 2025. </li>
<li>(PDF) Unleashing Full Potential of Ansible Framework: University Labs Administration, www.researchgate.net/publication/325248581_Unleashing_Full_Potential_of_Ansible_Framework_University_Labs_Administration. Accessed 29 Sept. 2025. </li>
<li>“About Nagios Core .” About Nagios Core · Nagios Core Documentation, assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/about.html. Accessed 29 Sept. 2025. </li>
<li>“Build a Golden Image Pipeline with HCP Packer: Packer: HashiCorp Developer.” Build a Golden Image Pipeline with HCP Packer | Packer | HashiCorp Developer, developer.hashicorp.com/packer/tutorials/cloud-production/golden-image-with-hcp-packer. Accessed 29 Sept. 2025. </li>
<li>“CIS Benchmarks®.” CIS, Center for Internet Security, www.cisecurity.org/cis-benchmarks. Accessed 29 Sept. 2025. </li>
<li>“Configuration Management System Software - Chef Infra: Chef.” Chef Software, www.chef.io/products/chef-infra. Accessed 29 Sept. 2025. </li>
<li>Dinu, Flavius. “Terraform Infrastructure as Code (IAC) Guide with Examples.” Spacelift, Spacelift, 21 July 2025, spacelift.io/blog/terraform-infrastructure-as-code. </li>
<li>Grzelski, Jakub. “Zabbix - Network Monitoring.” Grandmetric, 17 Aug. 2025, www.grandmetric.com/zabbix-network-monitoring. </li>
<li>“Infrastructure as Code in Any Language – Pulumi IAC.” Pulumi, www.pulumi.com/product/infrastructure-as-code/. Accessed 29 Sept. 2025. </li>
<li>“Introduction: Vagrant: HashiCorp Developer.” Introduction | Vagrant | HashiCorp Developer, developer.hashicorp.com/vagrant/intro. Accessed 29 Sept. 2025. </li>
<li>ManageEngine, communications@manageengine.com. “Monitor Routers, Switches, Firewalls, Servers, and VMS for Fault and Performance.” Network Monitoring Software & Solutions - ManageEngine OpManager, www.manageengine.com/network-monitoring/. Accessed 29 Sept. 2025. </li>
<li>“Mitre ATT&CK®.” MITRE ATT&CK®, attack.mitre.org/. Accessed 29 Sept. 2025. </li>
<li>Ninawe, Sumeet. “Terraform vs. Ansible: Differences and Comparison of Tools.” Spacelift, Spacelift, 5 Aug. 2025, spacelift.io/blog/ansible-vs-terraform. </li>
<li>The NIST Cybersecurity Framework (CSF) 2.0, nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf. Accessed 29 Sept. 2025. </li>
Oleksiuk, Vasyl P., and Olesia R. Oleksiuk. “The Practice of Developing the Academic Cloud Using the Proxmox VE Platform.” Educational Technology Quarterly, acnsci.org/journal/index.php/etq/article/view/36. Accessed 29 Sept. 2025. </li>
<li>“Secure, Scalable Automation Built for the Modern Enterprise.” Perforce Puppet: Infrastructure Automation & Operations at Scale, www.puppet.com/. Accessed 29 Sept. 2025. </li>
<li>Sudhakar, and Sushil Kumar. “An Emerging Threat Fileless Malware: A Survey and Research Challenges - Cybersecurity.” SpringerOpen, Springer Singapore, 14 Jan. 2020, cybersecurity.springeropen.com/articles/10.1186/s42400-019-0043-x. </li>
<li>Using Pulumi as an IAC Tool for the AWS Cloud - AWS Prescriptive Guidance, docs.aws.amazon.com/prescriptive-guidance/latest/choose-iac-tool/pulumi.html. Accessed 29 Sept. 2025. </li>
<li>“What Is Infrastructure as Code with Terraform?: Terraform: HashiCorp Developer.” What Is Infrastructure as Code with Terraform? | Terraform | HashiCorp Developer, developer.hashicorp.com/terraform/tutorials/aws-get-started/infrastructure-as-code. Accessed 29 Sept. 2025. </li>
<li>Windon, Ivan. “Benefits of Deploying Red Hat Satellite and Ansible for Patch Management.” Medium, Hybrid Cloud How-tos, 21 Nov. 2022, medium.com/hybrid-cloud-survival-guide/benefits-of-deploying-red-hat-satellite-and-ansible-for-patch-management-6461220ad5c5. </li>
<li>www.isect.com, IsecT Ltd. “ISO/IEC 27035:2020-2024 - Information Technology - Information Security Incident Management(4 Parts).” ISO/IEC 27035 Infosec Incident Management, www.iso27001security.com/html/27035.html. Accessed 29 Sept. 2025. </li>
</ul>
</body></html>