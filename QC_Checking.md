<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CIS Benchmark Requirements Comparison</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 20px;
            background-color: #f5f5f5;
        }
        .container {
            max-width: 1400px;
            margin: 0 auto;
            background-color: white;
            padding: 30px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        h1 {
            color: #2c3e50;
            border-bottom: 3px solid #3498db;
            padding-bottom: 10px;
        }
        h2 {
            color: #34495e;
            border-bottom: 2px solid #95a5a6;
            padding-bottom: 8px;
            margin-top: 30px;
        }
        h3 {
            color: #16a085;
            margin-top: 25px;
        }
        h4 {
            color: #27ae60;
            margin-top: 20px;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            background-color: white;
        }
        th {
            background-color: #3498db;
            color: white;
            padding: 12px;
            text-align: left;
            font-weight: 600;
        }
        td {
            padding: 10px;
            border: 1px solid #ddd;
        }
        tr:nth-child(even) {
            background-color: #f9f9f9;
        }
        .same {
            background-color: #d4edda;
            border-left: 4px solid #28a745;
        }
        .different {
            background-color: #fff3cd;
            border-left: 4px solid #ffc107;
        }
        .critical {
            background-color: #f8d7da;
            border-left: 4px solid #dc3545;
        }
        .info-box {
            background-color: #e7f3fe;
            border-left: 4px solid #2196F3;
            padding: 15px;
            margin: 20px 0;
        }
        .warning-box {
            background-color: #fff3cd;
            border-left: 4px solid #ffc107;
            padding: 15px;
            margin: 20px 0;
        }
        .code {
            background-color: #f4f4f4;
            padding: 10px;
            border-left: 3px solid #666;
            font-family: 'Courier New', monospace;
            overflow-x: auto;
            margin: 10px 0;
        }
        .system-badge {
            display: inline-block;
            padding: 4px 8px;
            border-radius: 3px;
            font-size: 0.85em;
            font-weight: bold;
            margin-right: 5px;
        }
        .win10 { background-color: #0078d4; color: white; }
        .win11 { background-color: #0067c0; color: white; }
        .server2022 { background-color: #107c10; color: white; }
        ul {
            margin: 10px 0;
            padding-left: 25px;
        }
        li {
            margin: 5px 0;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>CIS Benchmark Requirements Comparison</h1>
        <p><strong>Proxmox VM Configuration for CIS Compliance</strong></p>
        <p>This document compares the CIS benchmark requirements across Windows 10 Enterprise, Windows 11 Enterprise, and Windows Server 2022.</p>

        <div class="info-box">
            <strong>Systems Covered:</strong>
            <ul>
                <li><span class="system-badge win10">Windows 10</span> CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0</li>
                <li><span class="system-badge win11">Windows 11</span> CIS Microsoft Windows 11 Enterprise Benchmark v4.0.0</li>
                <li><span class="system-badge server2022">Server 2022</span> CIS Azure Compute Microsoft Windows Server 2022 Benchmark v1.0.0</li>
            </ul>
        </div>

        <h2>1. Requirements IDENTICAL Across All Systems</h2>
        <div class="same">
            <h3>Hardware Requirements (Common to All)</h3>
            <table>
                <tr>
                    <th>Component</th>
                    <th>Requirement</th>
                    <th>CIS Sections</th>
                </tr>
                <tr>
                    <td><strong>BIOS/Firmware</strong></td>
                    <td>OVMF (UEFI) - NOT SeaBIOS</td>
                    <td>18.9.5.x (Win10/11), 18.8.5.x (Server 2022)</td>
                </tr>
                <tr>
                    <td><strong>Machine Type</strong></td>
                    <td>q35 (i440fx is legacy and has limitations)</td>
                    <td>Foundation requirement</td>
                </tr>
                <tr>
                    <td><strong>CPU Type</strong></td>
                    <td>x86-64-v2-AES</td>
                    <td>Encryption support requirement</td>
                </tr>
                <tr>
                    <td><strong>Minimum Cores</strong></td>
                    <td>2</td>
                    <td>Performance requirement</td>
                </tr>
                <tr>
                    <td><strong>Minimum Memory</strong></td>
                    <td>4096MB (4GB)</td>
                    <td>Performance requirement</td>
                </tr>
                <tr>
                    <td><strong>Recommended Memory</strong></td>
                    <td>8192MB (8GB)</td>
                    <td>Performance requirement</td>
                </tr>
                <tr>
                    <td><strong>Hard Disk Bus</strong></td>
                    <td>SCSI0 (VirtIO SCSI Single)</td>
                    <td>Performance/compatibility</td>
                </tr>
                <tr>
                    <td><strong>Disk Size</strong></td>
                    <td>60GB minimum</td>
                    <td>Storage requirement</td>
                </tr>
                <tr>
                    <td><strong>SSD Emulation</strong></td>
                    <td>Enabled</td>
                    <td>Performance optimization</td>
                </tr>
                <tr>
                    <td><strong>EFI Disk</strong></td>
                    <td>Pre-Enrolled keys: YES, Format: Auto</td>
                    <td>Secure Boot enablement</td>
                </tr>
            </table>

            <h3>Software Requirements (Common to All)</h3>
            <table>
                <tr>
                    <th>Component</th>
                    <th>Requirement</th>
                </tr>
                <tr>
                    <td><strong>Drivers</strong></td>
                    <td>Install VirtIO Drivers<br>Install QEMU Guest Agent</td>
                </tr>
                <tr>
                    <td><strong>CPU Flags (Intel)</strong></td>
                    <td><code>qm set &lt;vmid&gt; --cpu x86-64-v2-AES,flags=+vmx;+aes</code></td>
                </tr>
                <tr>
                    <td><strong>CPU Flags (AMD)</strong></td>
                    <td><code>qm set &lt;vmid&gt; --cpu x86-64-v2-AES,flags=+svm;+aes</code></td>
                </tr>
                <tr>
                    <td><strong>Windows Updates</strong></td>
                    <td>
                        Install-Module PSWindowsUpdate -Force<br>
                        Get-WindowsUpdate<br>
                        Install-WindowsUpdate -AcceptAll -AutoReboot
                    </td>
                </tr>
            </table>

            <h3>Account Configuration (Common to All)</h3>
            <table>
                <tr>
                    <th>Requirement</th>
                    <th>Commands</th>
                </tr>
                <tr>
                    <td><strong>Rename Administrator Account</strong></td>
                    <td>
                        <code>Rename-LocalUser -Name "Administrator" -NewName "[chooseName]"</code><br>
                        <code>Set-LocalUser -Name "[newName]" -Description "[chooseDescription]"</code>
                    </td>
                </tr>
                <tr>
                    <td><strong>Rename Guest Account</strong></td>
                    <td><code>Rename-LocalUser -Name "Guest" -NewName "[chooseName]"</code></td>
                </tr>
            </table>

            <div class="info-box">
                <strong>Purpose:</strong> UEFI, Secure Boot, CPU virtualization (VT-x/AMD-V), and AES encryption support are foundational requirements for Virtualization Based Security (VBS), Credential Guard, and modern security features across all Windows systems.
            </div>
        </div>

        <h2>2. Requirements DIFFERENT Between Systems</h2>

        <div class="different">
            <h3>2.1 TPM Requirements</h3>
            <table>
                <tr>
                    <th>System</th>
                    <th>TPM Requirement</th>
                    <th>CIS Section</th>
                    <th>Proxmox Command</th>
                </tr>
                <tr class="critical">
                    <td><span class="system-badge win10">Windows 10</span></td>
                    <td><strong>MANDATORY</strong> - Required for BitLocker (cannot use "Allow BitLocker without compatible TPM")</td>
                    <td>18.10.10.2.14</td>
                    <td rowspan="2"><code>qm set &lt;vmid&gt; --tpmstate0 local-lvm:1,version=v2.0</code></td>
                </tr>
                <tr class="critical">
                    <td><span class="system-badge win11">Windows 11</span></td>
                    <td><strong>MANDATORY</strong> - Required for BitLocker (cannot use "Allow BitLocker without compatible TPM")</td>
                    <td>18.10.10.2.14</td>
                </tr>
                <tr>
                    <td><span class="system-badge server2022">Server 2022</span></td>
                    <td><strong>OPTIONAL</strong> - No BitLocker requirements in base benchmark</td>
                    <td>N/A</td>
                    <td><code>Optional - can be added if needed</code></td>
                </tr>
            </table>

            <div class="warning-box">
                <strong>Critical:</strong> Windows 10 and 11 require TPM 2.0 to be added BEFORE Windows installation for CIS compliance. Server 2022 does not require TPM unless implementing BitLocker.
            </div>
        </div>

        <div class="different">
            <h3>2.2 CPU Requirements - Windows 11 Specific</h3>
            <table>
                <tr>
                    <th>System</th>
                    <th>CPU Generation Requirement</th>
                    <th>CIS Section</th>
                    <th>Reason</th>
                </tr>
                <tr>
                    <td><span class="system-badge win10">Windows 10</span></td>
                    <td>Any modern CPU with VT-x/AMD-V</td>
                    <td>18.9.5.x</td>
                    <td>VBS/Credential Guard support</td>
                </tr>
                <tr class="critical">
                    <td><span class="system-badge win11">Windows 11</span></td>
                    <td><strong>Intel Tiger Lake (11th Gen) or AMD Zen 3 minimum</strong></td>
                    <td>18.9.5.7 (Level 1)</td>
                    <td>Kernel-mode Hardware-enforced Stack Protection</td>
                </tr>
                <tr>
                    <td><span class="system-badge server2022">Server 2022</span></td>
                    <td>Any modern CPU with VT-x/AMD-V</td>
                    <td>18.8.5.x (NG profile)</td>
                    <td>VBS/Credential Guard support (optional NG profile)</td>
                </tr>
            </table>

            <div class="warning-box">
                <strong>Windows 11 Only:</strong> Requires modern CPU architecture (Intel 11th Gen+ or AMD Zen 3+) released Fall 2020 or later. Older CPUs CANNOT achieve full Windows 11 Level 1 CIS compliance.
                <br><br>
                <strong>Compatible CPUs:</strong>
                <ul>
                    <li>Intel: Core i3/i5/i7/i9 11th, 12th, 13th, 14th Gen</li>
                    <li>AMD: Ryzen 5000, 6000, 7000, 8000, 9000 series</li>
                </ul>
            </div>
        </div>

        <div class="different">
            <h3>2.3 Account Rename Section Numbers</h3>
            <table>
                <tr>
                    <th>System</th>
                    <th>Rename Administrator</th>
                    <th>Rename Guest</th>
                </tr>
                <tr>
                    <td><span class="system-badge win10">Windows 10</span></td>
                    <td>CIS 2.3.1.4</td>
                    <td>CIS 2.3.1.5</td>
                </tr>
                <tr>
                    <td><span class="system-badge win11">Windows 11</span></td>
                    <td>CIS 2.3.1.3</td>
                    <td>CIS 2.3.1.4</td>
                </tr>
                <tr>
                    <td><span class="system-badge server2022">Server 2022</span></td>
                    <td>CIS 2.3.1.4</td>
                    <td>CIS 2.3.1.5</td>
                </tr>
            </table>
            <p><em>Note: The actual requirement is the same, only the section numbering differs between Windows 10/Server 2022 and Windows 11.</em></p>
        </div>

        <div class="different">
            <h3>2.4 VBS/Credential Guard Profile Level</h3>
            <table>
                <tr>
                    <th>System</th>
                    <th>VBS Profile</th>
                    <th>Kernel Stack Protection</th>
                    <th>CIS Sections</th>
                </tr>
                <tr>
                    <td><span class="system-badge win10">Windows 10</span></td>
                    <td>Next Generation (NG) - Optional</td>
                    <td>NG profile only (optional)</td>
                    <td>18.9.5.x</td>
                </tr>
                <tr class="critical">
                    <td><span class="system-badge win11">Windows 11</span></td>
                    <td><strong>Level 1 (L1) - Mandatory</strong></td>
                    <td><strong>Level 1 - Mandatory (18.9.5.7)</strong></td>
                    <td>18.9.5.x</td>
                </tr>
                <tr>
                    <td><span class="system-badge server2022">Server 2022</span></td>
                    <td>Next Generation (NG) - Optional</td>
                    <td>Not included</td>
                    <td>18.8.5.x</td>
                </tr>
            </table>

            <div class="info-box">
                <strong>Key Difference:</strong> Windows 11 makes VBS and Kernel-mode Hardware-enforced Stack Protection part of Level 1 baseline requirements, while Windows 10 and Server 2022 keep them as optional "Next Generation" features.
            </div>
        </div>

        <div class="different">
            <h3>2.5 Bloatware/Software Removal</h3>
            <table>
                <tr>
                    <th>System</th>
                    <th>Removal Commands</th>
                </tr>
                <tr>
                    <td><span class="system-badge win10">Windows 10</span><br><span class="system-badge win11">Windows 11</span></td>
                    <td>
                        <div class="code">
Get-AppxPackage *xbox* | Remove-AppxPackage
Get-AppxPackage *zunemusic* | Remove-AppxPackage
Get-AppxPackage *windowsmaps* | Remove-AppxPackage
Get-AppxPackage *solitairecollection* | Remove-AppxPackage
Get-AppxPackage *bingweather* | Remove-AppxPackage
Get-AppxPackage *officehub* | Remove-AppxPackage
                        </div>
                    </td>
                </tr>
                <tr>
                    <td><span class="system-badge server2022">Server 2022</span></td>
                    <td>
                        <div class="code">
# Remove unnecessary Windows Features/Roles
Get-WindowsFeature | Where-Object {
    $_.InstallState -eq 'Installed' -and 
    $_.Name -notlike '*Windows-Defender*'
} | Remove-WindowsFeature

# Remove unused server roles to reduce attack surface
                        </div>
                    </td>
                </tr>
            </table>
        </div>

        <h2>3. Server 2022 Specific Requirements</h2>

        <div class="critical">
            <h3>3.1 Print Spooler Service (Domain Controllers Only)</h3>
            <table>
                <tr>
                    <th>Requirement</th>
                    <th>CIS Section</th>
                    <th>Command</th>
                    <th>Reason</th>
                </tr>
                <tr>
                    <td><strong>Disable Print Spooler on Domain Controllers</strong></td>
                    <td>5.1 (L1 - DC only)</td>
                    <td>
                        <div class="code">
Set-Service -Name Spooler -StartupType Disabled
Stop-Service -Name Spooler -Force
                        </div>
                    </td>
                    <td>Mitigates PrintNightmare vulnerability (CVE-2021-34527)</td>
                </tr>
            </table>

            <div class="warning-box">
                <strong>Critical for Domain Controllers:</strong> Print Spooler MUST be disabled on all Domain Controllers. This is a Level 1 requirement specific to DCs.
            </div>
        </div>

        <div class="different">
            <h3>3.2 Windows Defender Firewall</h3>
            <p><span class="system-badge server2022">Server 2022</span> has explicit CIS sections (Chapter 9) for Windows Defender Firewall configuration across all profiles (Domain, Private, Public). While Windows 10/11 also require firewall configuration, Server 2022 has more detailed requirements.</p>

            <table>
                <tr>
                    <th>Profile</th>
                    <th>Firewall State</th>
                    <th>Inbound Default</th>
                    <th>Outbound Default</th>
                    <th>CIS Sections</th>
                </tr>
                <tr>
                    <td><strong>Domain Profile</strong></td>
                    <td>On (recommended)</td>
                    <td>Block (default)</td>
                    <td>Allow (default)</td>
                    <td>9.1.1 - 9.1.7</td>
                </tr>
                <tr>
                    <td><strong>Private Profile</strong></td>
                    <td>On (recommended)</td>
                    <td>Block (default)</td>
                    <td>Allow (default)</td>
                    <td>9.2.1 - 9.2.7</td>
                </tr>
                <tr>
                    <td><strong>Public Profile</strong></td>
                    <td>On (recommended)</td>
                    <td>Block (default)</td>
                    <td>Allow (default)</td>
                    <td>9.3.1 - 9.3.7</td>
                </tr>
            </table>
        </div>

        <div class="different">
            <h3>3.3 Advanced Audit Policy Configuration</h3>
            <p><span class="system-badge server2022">Server 2022</span> has extensive audit policy requirements in Chapter 17, with different requirements for Domain Controllers vs Member Servers.</p>

            <table>
                <tr>
                    <th>Category</th>
                    <th>Domain Controller</th>
                    <th>Member Server</th>
                </tr>
                <tr>
                    <td><strong>Account Logon</strong></td>
                    <td>Audit Credential Validation<br>Audit Kerberos Authentication<br>Audit Kerberos Service Tickets</td>
                    <td>Audit Credential Validation</td>
                </tr>
                <tr>
                    <td><strong>Account Management</strong></td>
                    <td>Additional requirements for Distribution Group Management</td>
                    <td>Standard account management auditing</td>
                </tr>
                <tr>
                    <td><strong>LDAP</strong></td>
                    <td>LDAP signing required (2.3.5.4)</td>
                    <td>N/A</td>
                </tr>
            </table>
        </div>

        <div class="different">
            <h3>3.4 Server Roles Considerations</h3>
            <p><span class="system-badge server2022">Server 2022</span> benchmark accounts for various server roles with specific exceptions:</p>

            <table>
                <tr>
                    <th>Server Role</th>
                    <th>Special Considerations</th>
                </tr>
                <tr>
                    <td><strong>Domain Controller</strong></td>
                    <td>
                        • Print Spooler must be disabled<br>
                        • Additional audit policies<br>
                        • LDAP signing required<br>
                        • Different user rights assignments
                    </td>
                </tr>
                <tr>
                    <td><strong>Member Server</strong></td>
                    <td>
                        • Guest account must be disabled<br>
                        • Role-specific exceptions may apply
                    </td>
                </tr>
                <tr>
                    <td><strong>IIS Web Server</strong></td>
                    <td>
                        • Additional user rights for IIS_IUSRS<br>
                        • Application pool accounts need special permissions
                    </td>
                </tr>
                <tr>
                    <td><strong>SQL Server</strong></td>
                    <td>
                        • Service accounts need special user rights<br>
                        • Integration Services may require additional permissions
                    </td>
                </tr>
                <tr>
                    <td><strong>Remote Desktop Services</strong></td>
                    <td>
                        • Additional logon rights required<br>
                        • Special Remote Desktop Users configuration
                    </td>
                </tr>
            </table>
        </div>

        <h2>4. Quick Reference: Proxmox VM Creation</h2>

        <div class="info-box">
            <h3>4.1 For Windows 10 / Server 2022</h3>
            <div class="code">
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

# For AMD hosts, change +vmx to +svm:
# --cpu host,flags=+aes;+svm
            </div>
        </div>

        <div class="warning-box">
            <h3>4.2 For Windows 11 (Additional Requirements)</h3>
            <div class="code">
#!/bin/bash
# Create CIS-compliant Windows 11 VM
# REQUIRES: Intel Tiger Lake (11th Gen)+ OR AMD Zen 3+ host CPU

VMID=101
VMNAME="Win11-CIS-Template"
STORAGE="local-lvm"
ISO_STORAGE="local"
WIN11_ISO="Win11_Enterprise.iso"
VIRTIO_ISO="virtio-win.iso"

# CRITICAL: Host CPU must be Tiger Lake/Zen3 or newer
# Verify with: lscpu | grep "Model name"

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

echo "IMPORTANT: Verify host CPU is Tiger Lake/Zen3 or newer!"
            </div>
        </div>

        <h2>5. Verification Commands</h2>

        <div class="info-box">
            <h3>5.1 Universal Verification (All Systems)</h3>
            <div class="code">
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
# Expected: VBS features available

# 6. Verify Accounts Renamed
Get-LocalUser
# Expected: No "Administrator" or "Guest" accounts visible

# 7. Check Windows Updates
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
            </div>
        </div>

        <div class="warning-box">
            <h3>5.2 Windows 11 Specific Verification</h3>
            <div class="code">
# PowerShell (Run as Administrator)

# Check Windows 11 Version (must be 22H2 or newer)
(Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion").DisplayVersion

# Verify Kernel-mode Hardware-enforced Stack Protection
Get-ComputerInfo | Select-Object DeviceGuardSecurityServicesConfigured
# Should include: KernelControlFlowGuard

# Check Stack Protection Registry
Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard" `
  -Name "ConfigureKernelShadowStacksLaunch"
# Expected: 1 (enforcement mode)

# Verify CPU Generation
Get-ComputerInfo | Select-Object CsProcessors
# Expected: Intel 11th Gen+ or AMD Zen3+
            </div>
        </div>

        <div class="info-box">
            <h3>5.3 Server 2022 Specific Verification</h3>
            <div class="code">
# PowerShell (Run as Administrator)

# For Domain Controllers - Verify Print Spooler is Disabled
Get-Service Spooler
# Expected: Status: Stopped, StartType: Disabled

# Check Firewall Status (All Profiles)
Get-NetFirewallProfile | Select-Object Name, Enabled
# Expected: All profiles Enabled: True

# Verify Server Role
Get-WindowsFeature | Where-Object {$_.InstallState -eq 'Installed'}

# Check if Domain Controller
Get-ADDomainController -Discover
            </div>
        </div>

        <h2>6. Summary Matrix</h2>

        <table>
            <tr>
                <th>Requirement</th>
                <th><span class="system-badge win10">Windows 10</span></th>
                <th><span class="system-badge win11">Windows 11</span></th>
                <th><span class="system-badge server2022">Server 2022</span></th>
            </tr>
            <tr>
                <td><strong>UEFI Boot</strong></td>
                <td>✓ Mandatory</td>
                <td>✓ Mandatory</td>
                <td>✓ Mandatory</td>
            </tr>
            <tr>
                <td><strong>Secure Boot</strong></td>
                <td>✓ Mandatory</td>
                <td>✓ Mandatory</td>
                <td>✓ Mandatory</td>
            </tr>
            <tr>
                <td><strong>TPM 2.0</strong></td>
                <td>✓ Mandatory</td>
                <td>✓ Mandatory</td>
                <td>○ Optional</td>
            </tr>
            <tr>
                <td><strong>CPU Virtualization</strong></td>
                <td>✓ VT-x/AMD-V</td>
                <td>✓ VT-x/AMD-V</td>
                <td>✓ VT-x/AMD-V</td>
            </tr>
            <tr>
                <td><strong>Modern CPU Required</strong></td>
                <td>○ Any VT-x/AMD-V</td>
                <td>✓ Tiger Lake/Zen3+</td>
                <td>○ Any VT-x/AMD-V</td>
            </tr>
            <tr>
                <td><strong>VBS Level</strong></td>
                <td>NG Profile (Optional)</td>
                <td>Level 1 (Mandatory)</td>
                <td>NG Profile (Optional)</td>
            </tr>
            <tr>
                <td><strong>Kernel Stack Protection</strong></td>
                <td>NG Profile (Optional)</td>
                <td>✓ Level 1 (Mandatory)</td>
                <td>○ Not Included</td>
            </tr>
            <tr>
                <td><strong>Account Rename Sections</strong></td>
                <td>2.3.1.4 / 2.3.1.5</td>
                <td>2.3.1.3 / 2.3.1.4</td>
                <td>2.3.1.4 / 2.3.1.5</td>
            </tr>
            <tr>
                <td><strong>Print Spooler (DC)</strong></td>
                <td>N/A</td>
                <td>N/A</td>
                <td>✓ Must Disable</td>
            </tr>
            <tr>
                <td><strong>Advanced Audit Policy</strong></td>
                <td>○ Limited</td>
                <td>○ Limited</td>
                <td>✓ Extensive (Ch 17)</td>
            </tr>
            <tr>
                <td><strong>Firewall Requirements</strong></td>
                <td>○ Basic</td>
                <td>○ Basic</td>
                <td>✓ Detailed (Ch 9)</td>
            </tr>
        </table>

        <p><strong>Legend:</strong> ✓ = Required/Included | ○ = Optional/Limited | N/A = Not Applicable</p>

        <h2>7. Key Takeaways</h2>

        <div class="info-box">
            <h3>Choose Your System Based On:</h3>
            
            <h4>Windows 10 Enterprise</h4>
            <ul>
                <li>✓ Mature, well-tested platform</li>
                <li>✓ Works with older hardware (any VT-x/AMD-V capable CPU)</li>
                <li>✓ VBS/Credential Guard optional (NG profile)</li>
                <li>✓ TPM 2.0 required for BitLocker compliance</li>
                <li>○ Support ending October 2025</li>
            </ul>

            <h4>Windows 11 Enterprise</h4>
            <ul>
                <li>✓ Most secure (VBS and Stack Protection are Level 1)</li>
                <li>✓ Latest features and longest support</li>
                <li>✗ Requires modern hardware (Intel 11th Gen+ / AMD Zen3+)</li>
                <li>✗ Higher hardware investment</li>
                <li>✓ TPM 2.0 mandatory</li>
            </ul>

            <h4>Windows Server 2022</h4>
            <ul>
                <li>✓ Server-specific optimizations</li>
                <li>✓ Works with any VT-x/AMD-V capable CPU</li>
                <li>✓ Extensive audit and firewall requirements</li>
                <li>✓ Domain Controller specific controls</li>
                <li>○ TPM optional (unless using BitLocker)</li>
                <li>✓ VBS optional (NG profile)</li>
                <li>✓ Print Spooler must be disabled on DCs</li>
            </ul>
        </div>

        <div class="warning-box">
            <h3>Critical Planning Considerations</h3>
            <ul>
                <li><strong>Hardware Refresh:</strong> If deploying Windows 11, budget for modern CPUs (2020+)</li>
                <li><strong>TPM Requirement:</strong> Windows 10/11 require TPM 2.0 to be configured before installation</li>
                <li><strong>Domain Controllers:</strong> Server 2022 DCs must have Print Spooler disabled</li>
                <li><strong>VBS Compatibility:</strong> Test VBS features before mass deployment (use Windows Security app)</li>
                <li><strong>Legacy Hardware:</strong> Older systems cannot meet Windows 11 Level 1 compliance - document exceptions or upgrade</li>
            </ul>
        </div>

        <hr style="margin: 40px 0;">

        <p style="text-align: center; color: #7f8c8d; font-size: 0.9em;">
            <strong>Document Version:</strong> 1.0<br>
            <strong>CIS Benchmarks Referenced:</strong><br>
            Windows 10 Enterprise v4.0.0 | Windows 11 Enterprise v4.0.0 | Azure Compute Windows Server 2022 v1.0.0<br>
            <strong>Last Updated:</strong> 2025
        </p>
    </div>

</body></html>