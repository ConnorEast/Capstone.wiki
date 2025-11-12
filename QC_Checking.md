<!DOCTYPE html><html><head></head><body>
<h2>CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0</h2>
<span>
<h3>Windows 10 VM [64-BIT] Hardware Requirements</h3>
<table><tr><th>Hardware</th><th>Setting</th></tr>
<tr><td>Bios/Firmware</td><td>OVMF (UEFI)</td></tr>
<tr><td>Machine Type</td><td><span>Machine: q35<br> --Required for modern UEFI features.<br> --i440fx is legacy and has limitations </span></td></tr>
<tr><td>CPU Configuration</td><td>--Processor type: x86-64-v2-AES<br>--cores 2</td></tr>
<tr><td>Memory</td><td>-- Minimum: 4096MB <br>-- Recommended: 8192MB</td></tr>
<tr><td>TPM Device</td><td>Must be added before windows installation in order to meet CIS Bitlocker requirements</td></tr>
<tr><td>Hard Disk</td><td>-- Bus: IDE0<br>-- Controller: VirtI0 SCSI Single<br>-- Disk Size: 60GB<br>-- SSD Emulation</td></tr>
<tr><td>EFI Disk</td><td>-- Storage: [Same as OS]<br>-- Pre-Enrolled keys: yes<br>-- Format: Auto</td></tr>
</table>
<table><tr><th>Software</th><th>Settings</th></tr>
<tr><td>Drivers:</td><td>-- Install Virtio Drivers.<br>-- Install Qemu Quest Agent.<br>-- </td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td></td><td></td></tr>
<tr><td>Windows Update</td><td>You must check for the newest Windows Updates. You can do this by: 
<br>-- Install-Module PSWindowsUpdate -force
<br>-- Get-WindowsUpdate
<br>-- Install-WindowsUpdate -AcceptAll -AutoReboot
</td></tr>
<tr><td>SoftWare Removal</td><td>The following content should be removed:
<br>-- Adware:
<br>-- Trialware:
<br>-- Utility Apps:
<br>-- Unneccessary applications:
</td></tr>
</table>
<table><tr><th>Users</th><th>commands</th></tr>
<tr><td>All base accounts must have their usernames changed</td><td>
-- Rename-LocalUser -Name "Administrator" -NewName "[chooseName]"
<br>-- Set-LocalUser -Name "SysAdmin01" -Description "[chooseName]"
<br>-- Rename-LocalUser -Name "Guest" -NewName "[chooseName]"

</td></tr>


</table>
</body></html>