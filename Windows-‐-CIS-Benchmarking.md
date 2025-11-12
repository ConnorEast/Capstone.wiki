<h1>CIS Benchmark Requirements Comparison</h1>
<h2>Proxmox VM Configuration for CIS Compliance</h2>

<h3>Systems Covered:</h3>
<ul>
<li><b>Windows 10</b> - CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0</li>
<li><b>Windows 11</b> - CIS Microsoft Windows 11 Enterprise Benchmark v4.0.0</li>
<li><b>Server 2022</b> - CIS Azure Compute Microsoft Windows Server 2022 Benchmark v1.0.0</li>
</ul>

<hr>

<h2>1. Requirements IDENTICAL Across All Systems</h2>

<h3>1.1 Hardware Requirements (Common to All)</h3>
<table>
<tr>
<th>Component</th>
<th>Requirement</th>
<th>CIS Sections</th>
</tr>
<tr>
<td><b>BIOS/Firmware</b></td>
<td>OVMF (UEFI) - NOT SeaBIOS</td>
<td>18.9.5.x (Win10/11), 18.8.5.x (Server 2022)</td>
</tr>
<tr>
<td><b>Machine Type</b></td>
<td>q35 (i440fx is legacy and has limitations)</td>
<td>Foundation requirement</td>
</tr>
<tr>
<td><b>CPU Type</b></td>
<td>x86-64-v2-AES</td>
<td>Encryption support requirement</td>
</tr>
<tr>
<td><b>Minimum Cores</b></td>
<td>2</td>
<td>Performance requirement</td>
</tr>
<tr>
<td><b>Minimum Memory</b></td>
<td>4096MB (4GB)</td>
<td>Performance requirement</td>
</tr>
<tr>
<td><b>Recommended Memory</b></td>
<td>8192MB (8GB)</td>
<td>Performance requirement</td>
</tr>
<tr>
<td><b>Hard Disk Bus</b></td>
<td>SCSI0 (VirtIO SCSI Single)</td>
<td>Performance/compatibility</td>
</tr>
<tr>
<td><b>Disk Size</b></td>
<td>60GB minimum</td>
<td>Storage requirement</td>
</tr>
<tr>
<td><b>SSD Emulation</b></td>
<td>Enabled</td>
<td>Performance optimization</td>
</tr>
<tr>
<td><b>EFI Disk</b></td>
<td>Pre-Enrolled keys: YES, Format: Auto</td>
<td>Secure Boot enablement</td>
</tr>
</table>

<h3>1.2 Software Requirements (Common to All)</h3>
<table>
<tr>
<th>Component</th>
<th>Requirement</th>
</tr>
<tr>
<td><b>Drivers</b></td>
<td>Install VirtIO Drivers<br>Install QEMU Guest Agent</td>
</tr>
<tr>
<td><b>CPU Flags (Intel)</b></td>
<td>qm set &lt;vmid&gt; --cpu x86-64-v2-AES,flags=+vmx;+aes</td>
</tr>
<tr>
<td><b>CPU Flags (AMD)</b></td>
<td>qm set &lt;vmid&gt; --cpu x86-64-v2-AES,flags=+svm;+aes</td>
</tr>
<tr>
<td><b>Windows Updates</b></td>
<td>Install-Module PSWindowsUpdate -Force<br>Get-WindowsUpdate<br>Install-WindowsUpdate -AcceptAll -AutoReboot</td>
</tr>
</table>

<h3>1.3 Account Configuration (Common to All)</h3>
<table>
<tr>
<th>Requirement</th>
<th>Commands</th>
</tr>
<tr>
<td><b>Rename Administrator Account</b></td>
<td>Rename-LocalUser -Name "Administrator" -NewName "[chooseName]"<br>Set-LocalUser -Name "[newName]" -Description "[chooseDescription]"</td>
</tr>
<tr>
<td><b>Rename Guest Account</b></td>
<td>Rename-LocalUser -Name "Guest" -NewName "[chooseName]"</td>
</tr>
</table>

<p><b>Purpose:</b> UEFI, Secure Boot, CPU virtualization (VT-x/AMD-V), and AES encryption support are foundational requirements for Virtualization Based Security (VBS), Credential Guard, and modern security features across all Windows systems.</p>

<hr>

<h2>2. Requirements DIFFERENT Between Systems</h2>

<h3>2.1 TPM Requirements</h3>
<table>
<tr>
<th>System</th>
<th>TPM Requirement</th>
<th>CIS Section</th>
<th>Proxmox Command</th>
</tr>
<tr>
<td><b>Windows 10</b></td>
<td><b>MANDATORY</b> - Required for BitLocker (cannot use "Allow BitLocker without compatible TPM")</td>
<td>18.10.10.2.14</td>
<td>qm set &lt;vmid&gt; --tpmstate0 local-lvm:1,version=v2.0</td>
</tr>
<tr>
<td><b>Windows 11</b></td>
<td><b>MANDATORY</b> - Required for BitLocker (cannot use "Allow BitLocker without compatible TPM")</td>
<td>18.10.10.2.14</td>
<td>qm set &lt;vmid&gt; --tpmstate0 local-lvm:1,version=v2.0</td>
</tr>
<tr>
<td><b>Server 2022</b></td>
<td><b>OPTIONAL</b> - No BitLocker requirements in base benchmark</td>
<td>N/A</td>
<td>Optional - can be added if needed</td>
</tr>
</table>

<p><b>CRITICAL:</b> Windows 10 and 11 require TPM 2.0 to be added BEFORE Windows installation for CIS compliance. Server 2022 does not require TPM unless implementing BitLocker.</p>

<h3>2.2 CPU Requirements - Windows 11 Specific</h3>
<table>
<tr>
<th>System</th>
<th>CPU Generation Requirement</th>
<th>CIS Section</th>
<th>Reason</th>
</tr>
<tr>
<td><b>Windows 10</b></td>
<td>Any modern CPU with VT-x/AMD-V</td>
<td>18.9.5.x</td>
<td>VBS/Credential Guard support</td>
</tr>
<tr>
<td><b>Windows 11</b></td>
<td><b>Intel Tiger Lake (11th Gen) or AMD Zen 3 minimum</b></td>
<td>18.9.5.7 (Level 1)</td>
<td>Kernel-mode Hardware-enforced Stack Protection</td>
</tr>
<tr>
<td><b>Server 2022</b></td>
<td>Any modern CPU with VT-x/AMD-V</td>
<td>18.8.5.x (NG profile)</td>
<td>VBS/Credential Guard support (optional NG profile)</td>
</tr>
</table>

<p><b>Windows 11 Only:</b> Requires modern CPU architecture (Intel 11th Gen+ or AMD Zen 3+) released Fall 2020 or later. Older CPUs CANNOT achieve full Windows 11 Level 1 CIS compliance.</p>
<p><b>Compatible CPUs:</b></p>
<ul>
<li>Intel: Core i3/i5/i7/i9 11th, 12th, 13th, 14th Gen</li>
<li>AMD: Ryzen 5000, 6000, 7000, 8000, 9000 series</li>
</ul>

<h3>2.3 Account Rename Section Numbers</h3>
<table>
<tr>
<th>System</th>
<th>Rename Administrator</th>
<th>Rename Guest</th>
</tr>
<tr>
<td><b>Windows 10</b></td>
<td>CIS 2.3.1.4</td>
<td>CIS 2.3.1.5</td>
</tr>
<tr>
<td><b>Windows 11</b></td>
<td>CIS 2.3.1.3</td>
<td>CIS 2.3.1.4</td>
</tr>
<tr>
<td><b>Server 2022</b></td>
<td>CIS 2.3.1.4</td>
<td>CIS 2.3.1.5</td>
</tr>
</table>
<p><i>Note: The actual requirement is the same, only the section numbering differs between Windows 10/Server 2022 and Windows 11.</i></p>

<h3>2.4 VBS/Credential Guard Profile Level</h3>
<table>
<tr>
<th>System</th>
<th>VBS Profile</th>
<th>Kernel Stack Protection</th>
<th>CIS Sections</th>
</tr>
<tr>
<td><b>Windows 10</b></td>
<td>Next Generation (NG) - Optional</td>
<td>NG profile only (optional)</td>
<td>18.9.5.x</td>
</tr>
<tr>
<td><b>Windows 11</b></td>
<td><b>Level 1 (L1) - Mandatory</b></td>
<td><b>Level 1 - Mandatory (18.9.5.7)</b></td>
<td>18.9.5.x</td>
</tr>
<tr>
<td><b>Server 2022</b></td>
<td>Next Generation (NG) - Optional</td>
<td>Not included</td>
<td>18.8.5.x</td>
</tr>
</table>

<p><b>Key Difference:</b> Windows 11 makes VBS and Kernel-mode Hardware-enforced Stack Protection part of Level 1 baseline requirements, while Windows 10 and Server 2022 keep them as optional "Next Generation" features.</p>

<h3>2.5 Bloatware/Software Removal</h3>
<table>
<tr>
<th>System</th>
<th>Removal Commands</th>
</tr>
<tr>
<td><b>Windows 10 / Windows 11</b></td>
<td>Get-AppxPackage *xbox* | Remove-AppxPackage<br>Get-AppxPackage *zunemusic* | Remove-AppxPackage<br>Get-AppxPackage *windowsmaps* | Remove-AppxPackage<br>Get-AppxPackage *solitairecollection* | Remove-AppxPackage<br>Get-AppxPackage *bingweather* | Remove-AppxPackage<br>Get-AppxPackage *officehub* | Remove-AppxPackage</td>
</tr>
<tr>
<td><b>Server 2022</b></td>
<td>Get-WindowsFeature | Where-Object { $_.InstallState -eq 'Installed' -and $_.Name -notlike '*Windows-Defender*' } | Remove-WindowsFeature</td>
</tr>
</table>

<hr>

<h2>3. Server 2022 Specific Requirements</h2>

<h3>3.1 Print Spooler Service (Domain Controllers Only)</h3>
<table>
<tr>
<th>Requirement</th>
<th>CIS Section</th>
<th>Command</th>
<th>Reason</th>
</tr>
<tr>
<td><b>Disable Print Spooler on Domain Controllers</b></td>
<td>5.1 (L1 - DC only)</td>
<td>Set-Service -Name Spooler -StartupType Disabled<br>Stop-Service -Name Spooler -Force</td>
<td>Mitigates PrintNightmare vulnerability (CVE-2021-34527)</td>
</tr>
</table>

<p><b>CRITICAL for Domain Controllers:</b> Print Spooler MUST be disabled on all Domain Controllers. This is a Level 1 requirement specific to DCs.</p>

<h3>3.2 Windows Defender Firewall</h3>
<p><b>Server 2022</b> has explicit CIS sections (Chapter 9) for Windows Defender Firewall configuration across all profiles (Domain, Private, Public).</p>

<table>
<tr>
<th>Profile</th>
<th>Firewall State</th>
<th>Inbound Default</th>
<th>Outbound Default</th>
<th>CIS Sections</th>
</tr>
<tr>
<td><b>Domain Profile</b></td>
<td>On (recommended)</td>
<td>Block (default)</td>
<td>Allow (default)</td>
<td>9.1.1 - 9.1.7</td>
</tr>
<tr>
<td><b>Private Profile</b></td>
<td>On (recommended)</td>
<td>Block (default)</td>
<td>Allow (default)</td>
<td>9.2.1 - 9.2.7</td>
</tr>
<tr>
<td><b>Public Profile</b></td>
<td>On (recommended)</td>
<td>Block (default)</td>
<td>Allow (default)</td>
<td>9.3.1 - 9.3.7</td>
</tr>
</table>

<h3>3.3 Advanced Audit Policy Configuration</h3>
<p><b>Server 2022</b> has extensive audit policy requirements in Chapter 17, with different requirements for Domain Controllers vs Member Servers.</p>

<table>
<tr>
<th>Category</th>
<th>Domain Controller</th>
<th>Member Server</th>
</tr>
<tr>
<td><b>Account Logon</b></td>
<td>Audit Credential Validation<br>Audit Kerberos Authentication<br>Audit Kerberos Service Tickets</td>
<td>Audit Credential Validation</td>
</tr>
<tr>
<td><b>Account Management</b></td>
<td>Additional requirements for Distribution Group Management</td>
<td>Standard account management auditing</td>
</tr>
<tr>
<td><b>LDAP</b></td>
<td>LDAP signing required (2.3.5.4)</td>
<td>N/A</td>
</tr>
</table>

<h3>3.4 Server Roles Considerations</h3>
<table>
<tr>
<th>Server Role</th>
<th>Special Considerations</th>
</tr>
<tr>
<td><b>Domain Controller</b></td>
<td>- Print Spooler must be disabled<br>- Additional audit policies<br>- LDAP signing required<br>- Different user rights assignments</td>
</tr>
<tr>
<td><b>Member Server</b></td>
<td>- Guest account must be disabled<br>- Role-specific exceptions may apply</td>
</tr>
<tr>
<td><b>IIS Web Server</b></td>
<td>- Additional user rights for IIS_IUSRS<br>- Application pool accounts need special permissions</td>
</tr>
<tr>
<td><b>SQL Server</b></td>
<td>- Service accounts need special user rights<br>- Integration Services may require additional permissions</td>
</tr>
<tr>
<td><b>Remote Desktop Services</b></td>
<td>- Additional logon rights required<br>- Special Remote Desktop Users configuration</td>
</tr>
</table>

<hr>

