<!DOCTYPE html>
<html>
<head>
    <title>CIS Benchmark Requirements Comparison</title>
</head>
<body>

<div>
    <h1>CIS Benchmark Requirements Comparison</h1>
    <h2>Proxmox VM Configuration for CIS Compliance</h2>
    
    <div>
        <h3>Systems Covered:</h3>
        <ul>
            <li><b>Windows 10</b> - CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0</li>
            <li><b>Windows 11</b> - CIS Microsoft Windows 11 Enterprise Benchmark v4.0.0</li>
            <li><b>Server 2022</b> - CIS Azure Compute Microsoft Windows Server 2022 Benchmark v1.0.0</li>
        </ul>
    </div>

    <hr>

    <h2>1. Requirements IDENTICAL Across All Systems</h2>
    
    <h3>1.1 Hardware Requirements (Common to All)</h3>
    <table border="1" cellpadding="8" cellspacing="0" width="100%">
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
    <table border="1" cellpadding="8" cellspacing="0" width="100%">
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
            <td>
                Install-Module PSWindowsUpdate -Force<br>
                Get-WindowsUpdate<br>
                Install-WindowsUpdate -AcceptAll -AutoReboot
            </td>
        </tr>
    </table>

    <h3>1.3 Account Configuration (Common to All)</h3>
    <table border="1" cellpadding="8" cellspacing="0" width="100%">
        <tr>
            <th>Requirement</th>
            <th>Commands</th>
        </tr>
        <tr>
            <td><b>Rename Administrator Account</b></td>
            <td>
                Rename-LocalUser -Name "Administrator" -NewName "[chooseName]"<br>
                Set-LocalUser -Name "[newName]" -Description "[chooseDescription]"
            </td>
        </tr>
        <tr>
            <td><b>Rename Guest Account</b></td>
            <td>Rename-LocalUser -Name "Guest" -NewName "[chooseName]"</td>
        </tr>
    </table>

    <div>
        <p><b>Purpose:</b> UEFI, Secure Boot, CPU virtualization (VT-x/AMD-V), and AES encryption support are foundational requirements for Virtualization Based Security (VBS), Credential Guard, and modern security features across all Windows systems.</p>
    </div>

    <hr>

    <h2>2. Requirements DIFFERENT Between Systems</h2>

    <h3>2.1 TPM Requirements</h3>
    <table border="1" cellpadding="8" cellspacing="0" width="100%">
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
            <td rowspan="2">qm set &lt;vmid&gt; --tpmstate0 local-lvm:1,version=v2.0</td>
        </tr>
        <tr>
            <td><b>Windows 11</b></td>
            <td><b>MANDATORY</b> - Required for BitLocker (cannot use "Allow BitLocker without compatible TPM")</td>
            <td>18.10.10.2.14</td>
        </tr>
        <tr>
            <td><b>Server 2022</b></td>
            <td><b>OPTIONAL</b> - No BitLocker requirements in base benchmark</td>
            <td>N/A</td>
            <td>Optional - can be added if needed</td>
        </tr>
    </table>

    <div>
        <p><b>CRITICAL:</b> Windows 10 and 11 require TPM 2.0 to be added BEFORE Windows installation for CIS compliance. Server 2022 does not require TPM unless implementing BitLocker.</p>
    </div>

    <h3>2.2 CPU Requirements - Windows 11 Specific</h3>
    <table border="1" cellpadding="8" cellspacing="0" width="100%">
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

    <div>
        <p><b>Windows 11 Only:</b> Requires modern CPU architecture (Intel 11th Gen+ or AMD Zen 3+) released Fall 2020 or later. Older CPUs CANNOT achieve full Windows 11 Level 1 CIS compliance.</p>
        <p><b>Compatible CPUs:</b></p>
        <ul>
            <li>Intel: Core i3/i5/i7/i9 11th, 12th, 13th, 14th Gen</li>
            <li>AMD: Ryzen 5000, 6000, 7000, 8000, 9000 series</li>
        </ul>
    </div>

    <h3>2.3 Account Rename Section Numbers</h3>
    <table border="1" cellpadding="8" cellspacing="0" width="100%">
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
    <table border="1" cellpadding="8" cellspacing="0" width="100%">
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

    <div>
        <p><b>Key Difference:</b> Windows 11 makes VBS and Kernel-mode Hardware-enforced Stack Protection part of Level 1 baseline requirements, while Windows 10 and Server 2022 keep them as optional "Next Generation" features.</p>
    </div>

    <h3>2.5 Bloatware/Software Removal</h3>
    <table border="1" cellpadding="8" cellspacing="0" width="100%">
        <tr>
            <th>System</th>
            <th>Removal Commands</th>
        </tr>
        <tr>
            <td><b>Windows 10 / Windows 11</b></td>
            <td>
                Get-AppxPackage *xbox* | Remove-AppxPackage<br>
                Get-AppxPackage *zunemusic* | Remove-AppxPackage<br>
                Get-AppxPackage *windowsmaps* | Remove-AppxPackage<br>
                Get-AppxPackage *solitairecollection* | Remove-AppxPackage<br>
                Get-AppxPackage *bingweather* | Remove-AppxPackage<br>
                Get-AppxPackage *officehub* | Remove-AppxPackage
            </td>
        </tr>
        <tr>
            <td><b>Server 2022</b></td>
            <td>
                Get-WindowsFeature | Where-Object { $_.InstallState -eq 'Installed' -and $_.Name -notlike '*Windows-Defender*' } | Remove-WindowsFeature
            </td>
        </tr>
    </table>

    <hr>

    <h2>3. Server 2022 Specific Requirements</h2>

    <h3>3.1 Print Spooler Service (Domain Controllers Only)</h3>
    <table border="1" cellpadding="8" cellspacing="0" width="100%">
        <tr>
            <th>Requirement</th>
            <th>CIS Section</th>
            <th>Command</th>
            <th>Reason</th>
        </tr>
        <tr>
            <td><b>Disable Print Spooler on Domain Controllers</b></td>
            <td>5.1 (L1 - DC only)</td>
            <td>
                Set-Service -Name Spooler -StartupType Disabled<br>
                Stop-Service -Name Spooler -Force
            </td>
            <td>Mitigates PrintNightmare vulnerability (CVE-2021-34527)</td>
        </tr>
    </table>

    <div>
        <p><b>CRITICAL for Domain Controllers:</b> Print Spooler MUST be disabled on all Domain Controllers. This is a Level 1 requirement specific to DCs.</p>
    </div>

    <h3>3.2 Windows Defender Firewall</h3>
    <p><b>Server 2022</b> has explicit CIS sections (Chapter 9) for Windows Defender Firewall configuration across all profiles (Domain, Private, Public).</p>

    <table border="1" cellpadding="8" cellspacing="0" width="100%">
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

    <table border="1" cellpadding="8" cellspacing="0" width="100%">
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
    <table border="1" cellpadding="8" cellspacing="0" width="100%">
        <tr>
            <th>Server Role</th>
            <th>Special Considerations</th>
        </tr>
        <tr>
            <td><b>Domain Controller</b></td>
            <td>
                - Print Spooler must be disabled<br>
                - Additional audit policies<br>
                - LDAP signing required<br>
                - Different user rights assignments
            </td>
        </tr>
        <tr>
            <td><b>Member Server</b></td>
            <td>
                - Guest account must be disabled<br>
                - Role-specific exceptions may apply
            </td>
        </tr>
        <tr>
            <td><b>IIS Web Server</b></td>
            <td>
                - Additional user rights for IIS_IUSRS<br>
                - Application pool accounts need special permissions
            </td>
        </tr>
        <tr>
            <td><b>SQL Server</b></td>
            <td>
                - Service accounts need special user rights<br>
                - Integration Services may require additional permissions
            </td>
        </tr>
        <tr>
            <td><b>Remote Desktop Services</b></td>
            <td>
                - Additional logon rights required<br>
                - Special Remote Desktop Users configuration
            </td>
        </tr>
    </table>

    <hr>

    <h2>4. Proxmox VM Creation Commands</h2>

    <h3>4.1 For Windows 10 / Server 2022</h3>
    <pre>
#!/bin/bash
# Create CIS-compliant Windows 10 or Server 2022 VM

VMID=100
VMNAME="Windows-CIS-Template"
STORAGE="local-lvm"
ISO_STORAGE="local"
WIN_ISO="Windows.iso"
VIRTIO_ISO="virtio-win.iso"

qm create $VMID \
  --name $VMNAME \
  --machine q35 \
  --bios ovmf \
  --cpu host,flags=+aes;+vmx \
  --cores 4 \
  --memory 8192 \
  --ostype win10 \
  --scsihw virtio-scsi-single \
  --scsi0 $STORAGE:60,discard=on,ssd=1 \
  --net0 virtio,bridge=vmbr0 \
  --ide2 $ISO_STORAGE:iso/$WIN_ISO,media=cdrom \
  --ide3 $ISO_STORAGE:iso/$VIRTIO_ISO,media=cdrom \
  --boot order=scsi0;ide2

# Add EFI disk with Secure Boot
qm set $VMID --efidisk0 $STORAGE:1,pre-enrolled-keys=1,efitype=4m

# Add TPM 2.0 (CRITICAL for Windows 10, optional for Server 2022)
qm set $VMID --tpmstate0 $STORAGE:1,version=v2.0

# For AMD hosts, change +vmx to +svm
    </pre>

    <h3>4.2 For Windows 11</h3>
    <pre>
#!/bin/bash
# Create CIS-compliant Windows 11 VM
# REQUIRES: Intel Tiger Lake (11th Gen)+ OR AMD Zen 3+ host CPU

VMID=101
VMNAME="Win11-CIS-Template"
STORAGE="local-lvm"
ISO_STORAGE="local"
WIN11_ISO="Win11_Enterprise.iso"
VIRTIO_ISO="virtio-win.iso"

qm create $VMID \
  --name $VMNAME \
  --machine q35 \
  --bios ovmf \
  --cpu host,flags=+aes;+vmx \
  --cores 4 \
  --memory 8192 \
  --ostype win11 \
  --scsihw virtio-scsi-single \
  --scsi0 $STORAGE:60,discard=on,ssd=1 \
  --net0 virtio,bridge=vmbr0 \
  --ide2 $ISO_STORAGE:iso/$WIN11_ISO,media=cdrom \
  --ide3 $ISO_STORAGE:iso/$VIRTIO_ISO,media=cdrom \
  --boot order=scsi0;ide2

# Add EFI disk with Secure Boot
qm set $VMID --efidisk0 $STORAGE:1,pre-enrolled-keys=1,efitype=4m

# Add TPM 2.0 (MANDATORY for Windows 11)
qm set $VMID --tpmstate0 $STORAGE:1,version=v2.0
    </pre>

    <hr>

    <h2>5. Verification Commands</h2>

    <h3>5.1 Universal Verification (All Systems)</h3>
    <pre>
# PowerShell (Run as Administrator)

# 1. Check UEFI Boot
$env:firmware_type
# Expected: UEFI

# 2. Check Secure Boot
Confirm-SecureBootUEFI
# Expected: True

# 3. Check TPM 2.0
Get-Tpm
# Expected: TpmPresent: True, TpmReady: True, SpecVersion: 2.0

# 4. Check CPU Virtualization
Get-ComputerInfo | Select-Object HyperVRequirementVirtualizationFirmwareEnabled
# Expected: True

# 5. Check VBS Status
Get-ComputerInfo | Select-Object DeviceGuard*

# 6. Verify Accounts Renamed
Get-LocalUser
# Expected: No "Administrator" or "Guest" accounts visible

# 7. Check Windows Updates
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
    </pre>

    <h3>5.2 Windows 11 Specific Verification</h3>
    <pre>
# PowerShell (Run as Administrator)

# Check Windows 11 Version (must be 22H2 or newer)
(Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion").DisplayVersion

# Verify Kernel-mode Hardware-enforced Stack Protection
Get-ComputerInfo | Select-Object DeviceGuardSecurityServicesConfigured

# Check Stack Protection Registry
Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard" -Name "ConfigureKernelShadowStacksLaunch"
# Expected: 1 (enforcement mode)

# Verify CPU Generation
Get-ComputerInfo | Select-Object CsProcessors
    </pre>

    <h3>5.3 Server 2022 Specific Verification</h3>
    <pre>
# PowerShell (Run as Administrator)

# For Domain Controllers - Verify Print Spooler is Disabled
Get-Service Spooler
# Expected: Status: Stopped, StartType: Disabled

# Check Firewall Status (All Profiles)
Get-NetFirewallProfile | Select-Object Name, Enabled

# Verify Server Role
Get-WindowsFeature | Where-Object {$_.InstallState -eq 'Installed'}

# Check if Domain Controller
Get-ADDomainController -Discover
    </pre>

    <hr>

    <h2>6. Summary Matrix</h2>

    <table border="1" cellpadding="8" cellspacing="0" width="100%">
        <tr>
            <th>Requirement</th>
            <th>Windows 10</th>
            <th>Windows 11</th>
            <th>Server 2022</th>
        </tr>
        <tr>
            <td><b>UEFI Boot</b></td>
            <td>✓ Mandatory</td>
            <td>✓ Mandatory</td>
            <td>✓ Mandatory</td>
        </tr>
        <tr>
            <td><b>Secure Boot</b></td>
            <td>✓ Mandatory</td>
            <td>✓ Mandatory</td>
            <td>✓ Mandatory</td>
        </tr>
        <tr>
            <td><b>TPM 2.0</b></td>
            <td>✓ Mandatory</td>
            <td>✓ Mandatory</td>
            <td>○ Optional</td>
        </tr>
        <tr>
            <td><b>CPU Virtualization</b></td>
            <td>✓ VT-x/AMD-V</td>
            <td>✓ VT-x/AMD-V</td>
            <td>✓ VT-x/AMD-V</td>
        </tr>
        <tr>
            <td><b>Modern CPU Required</b></td>
            <td>○ Any VT-x/AMD-V</td>
            <td>✓ Tiger Lake/Zen3+</td>
            <td>○ Any VT-x/AMD-V</td>
        </tr>
        <tr>
            <td><b>VBS Level</b></td>
            <td>NG Profile (Optional)</td>
            <td>Level 1 (Mandatory)</td>
            <td>NG Profile (Optional)</td>
        </tr>
        <tr>
            <td><b>Kernel Stack Protection</b></td>
            <td>NG Profile (Optional)</td>
            <td>✓ Level 1 (Mandatory)</td>
            <td>○ Not Included</td>
        </tr>
        <tr>
            <td><b>Account Rename Sections</b></td>
            <td>2.3.1.4 / 2.3.1.5</td>
            <td>2.3.1.3 / 2.3.1.4</td>
            <td>2.3.1.4 / 2.3.1.5</td>
        </tr>
        <tr>
            <td><b>Print Spooler (DC)</b></td>
            <td>N/A</td>
            <td>N/A</td>
            <td>✓ Must Disable</td>
        </tr>
        <tr>
            <td><b>Advanced Audit Policy</b></td>
            <td>○ Limited</td>
            <td>○ Limited</td>
            <td>✓ Extensive (Ch 17)</td>
        </tr>
        <tr>
            <td><b>Firewall Requirements</b></td>
            <td>○ Basic</td>
            <td>○ Basic</td>
            <td>✓ Detailed (Ch 9)</td>
        </tr>
    </table>

    <p><b>Legend:</b> ✓ = Required/Included | ○ = Optional/Limited | N/A = Not Applicable</p>

    <hr>

    <h2>7. Key Takeaways</h2>

    <h3>Windows 10 Enterprise</h3>
    <ul>
        <li>✓ Mature, well-tested platform</li>
        <li>✓ Works with older hardware (any VT-x/AMD-V capable CPU)</li>
        <li>✓ VBS/Credential Guard optional (NG profile)</li>
        <li>✓ TPM 2.0 required for BitLocker compliance</li>
        <li>○ Support ending October 2025</li>
    </ul>

    <h3>Windows 11 Enterprise</h3>
    <ul>
        <li>✓ Most secure (VBS and Stack Protection are Level 1)</li>
        <li>✓ Latest features and longest support</li>
        <li>✗ Requires modern hardware (Intel 11th Gen+ / AMD Zen3+)</li>
        <li>✗ Higher hardware investment</li>
        <li>✓ TPM 2.0 mandatory</li>
    </ul>

    <h3>Windows Server 2022</h3>
    <ul>
        <li>✓ Server-specific optimizations</li>
        <li>✓ Works with any VT-x/AMD-V capable CPU</li>
        <li>✓ Extensive audit and firewall requirements</li>
        <li>✓ Domain Controller specific controls</li>
        <li>○ TPM optional (unless using BitLocker)</li>
        <li>✓ VBS optional (NG profile)</li>
        <li>✓ Print Spooler must be disabled on DCs</li>
    </ul>

    <h3>Critical Planning Considerations</h3>
    <ul>
        <li><b>Hardware Refresh:</b> If deploying Windows 11, budget for modern CPUs (2020+)</li>
        <li><b>TPM Requirement:</b> Windows 10/11 require TPM 2.0 to be configured before installation</li>
        <li><b>Domain Controllers:</b> Server 2022 DCs must have Print Spooler disabled</li>
        <li><b>VBS Compatibility:</b> Test VBS features before mass deployment</li>
        <li><b>Legacy Hardware:</b> Older systems cannot meet Windows 11 Level 1 compliance - document exceptions or upgrade</li>
    </ul>

    <hr>

    <div>
        <p><b>Document Version:</b> 1.0</p>
        <p><b>CIS Benchmarks Referenced:</b></p>
        <ul>
            <li>Windows 10 Enterprise v4.0.0</li>
            <li>Windows 11 Enterprise v4.0.0</li>
            <li>Azure Compute Windows Server 2022 v1.0.0</li>
        </ul>
        <p><b>Last Updated:</b> 2025</p>
    </div>

</div>

</body>
</html>