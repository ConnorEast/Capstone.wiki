<!DOCTYPE html><html><head></head><body>
<h2>CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0</h2>
<span>
<h3>Windows 10 VM [64-BIT] Hardware Requirements</h3>
<table><tr><th>Hardware</th><th>Setting</th></tr>
<tr><td>Bios/Firmware</td><td>OVMF (UEFI)</td></tr>
<tr><td>Machine Type</td><td><span>Machine: q35<br> --Required for modern UEFI features.<br> --i440fx is legacy and has limitations </span></td></tr>
<tr><td>CPU Configuration</td><td>--Processor type: x86-64-v2-AES<br>--cores 2</td></tr>
<tr><td>Memory</td><td>-- Minimum: 4096MB <br>-- Recommended: 8192MB</td></tr>
<tr><td>TPM Device</td><td>Must be added before windows installation in order to meet CIS Bitlocker requirements<br>
-- qm set <vmid> --tpmstate0 local-lvm:1,version=v2.0
</td></tr>
<tr><td>Hard Disk</td><td>-- Bus: IDE0<br>-- Controller: VirtI0 SCSI Single<br>-- Disk Size: 60GB<br>-- SSD Emulation</td></tr>
<tr><td>EFI Disk</td><td>-- Storage: [Same as OS]<br>-- Pre-Enrolled keys: yes<br>-- Format: Auto</td></tr>
</table>
<p></p>
<h5>Hardware</h5>
<span>OVMF enables UEFI and Secure Boot (required for VBS/Credential Guard). Q35 supports modern UEFI features. TPM 2.0 mandatory for BitLocker without exemptions. EFI disk with pre-enrolled keys enables Secure Boot. AES CPU supports encryption. These meet CIS sections 18.9.5.x (VBS), 18.10.10.2.14 (TPM/BitLocker), and foundational UEFI requirements.</span><br><br>
<table><tr><th>Software</th><th>Settings</th></tr>
<tr><td>Drivers:</td><td>-- Install Virtio Drivers.<br>-- Install Qemu Quest Agent.<br>-- </td></tr>
<tr><td>Flags:</td><td>
--<b>Intel:</b> qm set <vmid> --cpu x86-64-v2-AES,flags=+vmx;+aes
<br>--<b>AMD:</b> qm set <vmid> --cpu x86-64-v2-AES,flags=+svm;+aes
</td></tr>
<tr><td>Windows Update</td><td>You must check for the newest Windows Updates. You can do this by: 
<br>-- Install-Module PSWindowsUpdate -force
<br>-- Get-WindowsUpdate
<br>-- Install-WindowsUpdate -AcceptAll -AutoReboot
</td></tr>
<tr><td>SoftWare Removal</td><td>
<b>BloatWare</b>
<br>-- Get-AppxPackage *xbox* | Remove-AppxPackage
<br>-- Get-AppxPackage *zunemusic* | Remove-AppxPackage
<br>-- Get-AppxPackage *windowsmaps* | Remove-AppxPackage
<br>-- Get-AppxPackage *solitairecollection* | Remove-AppxPackage
<br>-- Get-AppxPackage *bingweather* | Remove-AppxPackage
<br>-- Get-AppxPackage *officehub* | Remove-AppxPackage
</td></tr>
</table>
<h5>Software Explanation</h5>
<span>CPU flags +vmx/+svm enable Virtualization Based Security and Credential Guard (CIS 18.9.5.x requirements). AES flag supports BitLocker encryption. Windows Updates ensure latest security patches per CIS recommendations. Bloatware removal reduces attack surface and unnecessary services, aligning with CIS security hardening principles by minimizing installed applications and potential vulnerabilities.</span><br><br>
<table><tr><th>Users</th><th>commands</th></tr>
<tr><td>All base accounts must have their usernames changed</td><td>
-- Rename-LocalUser -Name "Administrator" -NewName "[chooseName]"
<br>-- Set-LocalUser -Name "SysAdmin01" -Description "[chooseName]"
<br>-- Rename-LocalUser -Name "Guest" -NewName "[chooseName]"
</td></tr>
</table>
<h5>User Explanation</h5>
<span>Local user accounts are a main attack vector for attackers and as such are required to be changed prior to deployment (CIS 2.3.1.4 and 2.3.1.5 Requirements) </span><br><br>
<hr>
<h2>CIS Microsoft Windows 11 Enterprise Benchmark v4.0.0</h2>
<span>
<h3>Windows 11 VM [64-BIT] Hardware Requirements</h3>
<table><tr><th>Hardware</th><th>Setting</th></tr>
<tr><td>Bios/Firmware</td><td>OVMF (UEFI)</td></tr>
<tr><td>Machine Type</td><td><span>Machine: q35<br> --Required for modern UEFI features.<br> --i440fx is legacy and has limitations </span></td></tr>
<tr><td>CPU Configuration</td><td>--Processor type: x86-64-v2-AES<br>--Cores: 2 minimum<br><br><b>CRITICAL for Windows 11:</b><br>--Intel: Tiger Lake (11th Gen) or newer<br>--AMD: Zen 3 (Ryzen 5000 series) or newer<br>--Required for Kernel-mode Hardware-enforced Stack Protection (CIS 18.9.5.7)</td></tr>
<tr><td>Memory</td><td>-- Minimum: 4096MB <br>-- Recommended: 8192MB</td></tr>
<tr><td>TPM Device</td><td>Must be added before windows installation in order to meet CIS Bitlocker requirements<br>
-- qm set &lt;vmid&gt; --tpmstate0 local-lvm:1,version=v2.0
</td></tr>
<tr><td>Hard Disk</td><td>-- Bus: SCSI0 (NOT IDE0)<br>-- Controller: VirtIO SCSI Single<br>-- Disk Size: 60GB minimum<br>-- SSD Emulation: Enabled</td></tr>
<tr><td>EFI Disk</td><td>-- Storage: [Same as OS]<br>-- Pre-Enrolled keys: yes<br>-- Format: Auto</td></tr>
</table>
<p></p>
<h5>Hardware Explanation</h5>
<span>OVMF enables UEFI and Secure Boot (required for VBS/Credential Guard). Q35 supports modern UEFI features. TPM 2.0 mandatory for BitLocker without exemptions. EFI disk with pre-enrolled keys enables Secure Boot. AES CPU supports encryption. <b>Windows 11 additionally requires modern CPUs (Intel Tiger Lake 11th Gen+ or AMD Zen3+) for Kernel-mode Hardware-enforced Stack Protection.</b> These meet CIS sections 18.9.5.x (VBS), 18.9.5.7 (Kernel Stack Protection - NEW in Windows 11), 18.10.10.2.14 (TPM/BitLocker), and foundational UEFI requirements.</span><br><br>
<table><tr><th>Software</th><th>Settings</th></tr>
<tr><td>Drivers:</td><td>-- Install Virtio Drivers.<br>-- Install Qemu Guest Agent.</td></tr>
<tr><td>CPU Flags:</td><td>
--<b>Intel:</b> qm set &lt;vmid&gt; --cpu x86-64-v2-AES,flags=+vmx;+aes
<br>--<b>AMD:</b> qm set &lt;vmid&gt; --cpu x86-64-v2-AES,flags=+svm;+aes
<br><br><b>Note:</b> Ensure host CPU is Intel Tiger Lake (11th Gen) or newer, or AMD Zen 3 or newer for full Windows 11 CIS compliance
</td></tr>
<tr><td>Windows Update</td><td>You must check for the newest Windows Updates. You can do this by: 
<br>-- Install-Module PSWindowsUpdate -Force
<br>-- Get-WindowsUpdate
<br>-- Install-WindowsUpdate -AcceptAll -AutoReboot
<br><br><b>Minimum Windows 11 Version:</b> 22H2 or newer required for Kernel-mode Hardware-enforced Stack Protection
</td></tr>
<tr><td>Software Removal</td><td>
<b>BloatWare Removal</b>
<br>-- Get-AppxPackage *xbox* | Remove-AppxPackage
<br>-- Get-AppxPackage *zunemusic* | Remove-AppxPackage
<br>-- Get-AppxPackage *windowsmaps* | Remove-AppxPackage
<br>-- Get-AppxPackage *solitairecollection* | Remove-AppxPackage
<br>-- Get-AppxPackage *bingweather* | Remove-AppxPackage
<br>-- Get-AppxPackage *officehub* | Remove-AppxPackage
<br>-- Get-AppxPackage *getstarted* | Remove-AppxPackage
<br>-- Get-AppxPackage *skypeapp* | Remove-AppxPackage
</td></tr>
</table>
<h5>Software Explanation</h5>
<span>CPU flags +vmx/+svm enable Virtualization Based Security and Credential Guard (CIS 18.9.5.x requirements). AES flag supports BitLocker encryption. <b>Windows 11 requires modern CPU architecture (Tiger Lake/Zen3+) for hardware-enforced shadow stacks (CIS 18.9.5.7 - Level 1 requirement).</b> Windows Updates ensure latest security patches including 22H2+ for full VBS features. Bloatware removal reduces attack surface and unnecessary services, aligning with CIS security hardening principles by minimizing installed applications and potential vulnerabilities.</span><br><br>
<table><tr><th>Users</th><th>Commands</th></tr>
<tr><td>All base accounts must have their usernames changed</td><td>
-- Rename-LocalUser -Name "Administrator" -NewName "[chooseName]"
<br>-- Set-LocalUser -Name "[chooseName]" -Description "[chooseDescription]"
<br>-- Rename-LocalUser -Name "Guest" -NewName "[chooseName]"
</td></tr>
</table>
<h5>User Explanation</h5>
<span>Local user accounts are a main attack vector for attackers and as such are required to be changed prior to deployment. <b>Windows 11 CIS Sections: 2.3.1.3 (Rename Administrator) and 2.3.1.4 (Rename Guest)</b>. Note: Section numbers differ from Windows 10 benchmark.</span><br><br>
<hr>
<h2>CIS Microsoft Windows 11 Enterprise Benchmark v4.0.0</h2>
<span>
<h3>Windows 11 VM [64-BIT] Hardware Requirements</h3>
<table><tr><th>Hardware</th><th>Setting</th></tr>
<tr><td>Bios/Firmware</td><td>OVMF (UEFI)</td></tr>
<tr><td>Machine Type</td><td><span>Machine: q35<br> --Required for modern UEFI features.<br> --i440fx is legacy and has limitations </span></td></tr>
<tr><td>CPU Configuration</td><td>--Processor type: x86-64-v2-AES<br>--cores 2</td></tr>
<tr><td>Memory</td><td>-- Minimum: 4096MB <br>-- Recommended: 8192MB</td></tr>
<tr><td>TPM Device</td><td>Must be added before windows installation in order to meet CIS Bitlocker requirements<br>
-- qm set &lt;vmid&gt; --tpmstate0 local-lvm:1,version=v2.0
</td></tr>
<tr><td>Hard Disk</td><td>-- Bus: SCSI0<br>-- Controller: VirtIO SCSI Single<br>-- Disk Size: 60GB<br>-- SSD Emulation</td></tr>
<tr><td>EFI Disk</td><td>-- Storage: [Same as OS]<br>-- Pre-Enrolled keys: yes<br>-- Format: Auto</td></tr>
</table>
<p></p>
<h5>Hardware</h5>
<span>OVMF enables UEFI and Secure Boot (required for VBS/Credential Guard). Q35 supports modern UEFI features. TPM 2.0 mandatory for BitLocker without exemptions. EFI disk with pre-enrolled keys enables Secure Boot. AES CPU supports encryption. These meet CIS sections 18.9.5.x (VBS), 18.10.10.2.14 (TPM/BitLocker), and foundational UEFI requirements.</span><br><br>
<table><tr><th>Software</th><th>Settings</th></tr>
<tr><td>Drivers:</td><td>-- Install Virtio Drivers.<br>-- Install Qemu Quest Agent.<br>-- </td></tr>
<tr><td>Flags:</td><td>
--<b>Intel:</b> qm set &lt;vmid&gt; --cpu x86-64-v2-AES,flags=+vmx;+aes
<br>--<b>AMD:</b> qm set &lt;vmid&gt; --cpu x86-64-v2-AES,flags=+svm;+aes
</td></tr>
<tr><td>Windows Update</td><td>You must check for the newest Windows Updates. You can do this by: 
<br>-- Install-Module PSWindowsUpdate -force
<br>-- Get-WindowsUpdate
<br>-- Install-WindowsUpdate -AcceptAll -AutoReboot
</td></tr>
<tr><td>SoftWare Removal</td><td>
<b>BloatWare</b>
<br>-- Get-AppxPackage *xbox* | Remove-AppxPackage
<br>-- Get-AppxPackage *zunemusic* | Remove-AppxPackage
<br>-- Get-AppxPackage *windowsmaps* | Remove-AppxPackage
<br>-- Get-AppxPackage *solitairecollection* | Remove-AppxPackage
<br>-- Get-AppxPackage *bingweather* | Remove-AppxPackage
<br>-- Get-AppxPackage *officehub* | Remove-AppxPackage
</td></tr>
</table>
<h5>Software Explanation</h5>
<span>CPU flags +vmx/+svm enable Virtualization Based Security and Credential Guard (CIS 18.9.5.x requirements). AES flag supports BitLocker encryption. Windows Updates ensure latest security patches per CIS recommendations. Bloatware removal reduces attack surface and unnecessary services, aligning with CIS security hardening principles by minimizing installed applications and potential vulnerabilities.</span><br><br>
<table><tr><th>Users</th><th>commands</th></tr>
<tr><td>All base accounts must have their usernames changed</td><td>
-- Rename-LocalUser -Name "Administrator" -NewName "[chooseName]"
<br>-- Set-LocalUser -Name "SysAdmin01" -Description "[chooseName]"
<br>-- Rename-LocalUser -Name "Guest" -NewName "[chooseName]"
</td></tr>
</table>
<h5>User Explanation</h5>
<span>Local user accounts are a main attack vector for attackers and as such are required to be changed prior to deployment (CIS 2.3.1.3 and 2.3.1.4 Requirements) </span><br><br>
<hr>
</body></html>