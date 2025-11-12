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
<h2>CIS Microsoft Windows Server 2022 Benchmark v1.0.0</h2>
<span>
<h3>Windows Server 2022 VM [64-BIT] Hardware Requirements</h3>
<table><tr><th>Hardware</th><th>Setting</th></tr>
<tr><td>Bios/Firmware</td><td>OVMF (UEFI)</td></tr>
<tr><td>Machine Type</td><td><span>Machine: q35<br> --Required for modern UEFI features.<br> --i440fx is legacy and has limitations </span></td></tr>
<tr><td>CPU Configuration</td><td>--Processor type: x86-64-v2-AES<br>--cores 2</td></tr>
<tr><td>Memory</td><td>-- Minimum: 4096MB <br>-- Recommended: 8192MB<br>-- Domain Controllers: 8192MB minimum recommended</td></tr>
<tr><td>TPM Device</td><td>Optional for Server 2022 (no BitLocker requirements in base benchmark)<br>
-- qm set &lt;vmid&gt; --tpmstate0 local-lvm:1,version=v2.0
</td></tr>
<tr><td>Hard Disk</td><td>-- Bus: SCSI0<br>-- Controller: VirtIO SCSI Single<br>-- Disk Size: 60GB minimum<br>-- SSD Emulation</td></tr>
<tr><td>EFI Disk</td><td>-- Storage: [Same as OS]<br>-- Pre-Enrolled keys: yes<br>-- Format: Auto</td></tr>
</table>
<p></p>
<h5>Hardware</h5>
<span>OVMF enables UEFI and Secure Boot (required for VBS/Credential Guard in NG profile). Q35 supports modern UEFI features. EFI disk with pre-enrolled keys enables Secure Boot. AES CPU supports encryption. These meet CIS sections 18.8.5.x (VBS - Next Generation profile) and foundational UEFI requirements.</span><br><br>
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
<tr><td>Services Configuration</td><td>
<b>Domain Controllers (DC only):</b>
<br>-- Disable Print Spooler service (CIS 5.1):
<br>&nbsp;&nbsp;&nbsp;Set-Service -Name Spooler -StartupType Disabled
<br>&nbsp;&nbsp;&nbsp;Stop-Service -Name Spooler -Force
<br><br><b>All Servers:</b>
<br>-- Enable Windows Defender Firewall (all profiles)
<br>-- Configure Advanced Audit Policy (Chapter 17)
<br>-- Remove unnecessary roles/features
</td></tr>
</table>
<h5>Software Explanation</h5>
<span>CPU flags +vmx/+svm enable Virtualization Based Security and Credential Guard (CIS 18.8.5.x requirements - Next Generation profile). AES flag supports encryption. Windows Updates ensure latest security patches per CIS recommendations. Print Spooler must be disabled on Domain Controllers to mitigate PrintNightmare (CVE-2021-34527). Windows Defender Firewall must be enabled on all profiles. Removing unnecessary features reduces attack surface and aligns with CIS security hardening principles.</span><br><br>
<table><tr><th>Users</th><th>commands</th></tr>
<tr><td>All base accounts must have their usernames changed</td><td>
-- Rename-LocalUser -Name "Administrator" -NewName "[chooseName]"
<br>-- Set-LocalUser -Name "SysAdmin01" -Description "[chooseName]"
<br>-- Rename-LocalUser -Name "Guest" -NewName "[chooseName]"
</td></tr>
</table>
<h5>User Explanation</h5>
<span>Local user accounts are a main attack vector for attackers and as such are required to be changed prior to deployment (CIS 2.3.1.4 and 2.3.1.5 Requirements) </span><br><br>
<table><tr><th>Server Role</th><th>Additional Considerations</th></tr>
<tr><td><b>Domain Controller</b></td><td>
-- Print Spooler MUST be disabled (CIS 5.1)<br>
-- Additional audit policies apply (Chapter 17.2)<br>
-- LDAP signing required (CIS 2.3.5.4)<br>
-- Different User Rights Assignments than Member Servers
</td></tr>
<tr><td><b>Member Server</b></td><td>
-- Guest account must be disabled (CIS 2.3.1.2)<br>
-- Configure based on installed roles (IIS, SQL, RDS, etc.)<br>
-- Some exceptions needed for specific roles/features
</td></tr>
</table>
<hr>
</body></html>