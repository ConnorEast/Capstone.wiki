<!DOCTYPE html><html><head></head><body>
<h3>CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0</h3>
<span>
<h4>Windows 10 VM<</h4>
### 1.1 VM Hardware Settings - CRITICAL

When creating the VM in Proxmox, configure these settings:

#### BIOS/Firmware Type
```
VM → Hardware → BIOS: OVMF (UEFI)
```
**NOT SeaBIOS (Legacy BIOS)**

- This CANNOT be changed after VM creation
- Required for Secure Boot and all VBS features
- SeaBIOS VMs cannot meet CIS requirements

#### Machine Type
```
VM → Hardware → Machine: q35
```
- Required for modern UEFI features
- i440fx is legacy and has limitations

#### CPU Configuration
```
VM → Hardware → Processors
- Type: host (or specific modern CPU type like x86-64-v2-AES)
- Enable: CPU flags → +aes (for BitLocker/encryption)
- Cores: Minimum 2 (4 recommended)
```

**CRITICAL CPU Flags to Enable:**
```bash
# Edit VM config file or via GUI
vmx (Intel VT-x emulation)
svm (AMD-V emulation) 
aes (AES-NI for encryption)
```

In Proxmox GUI:
- Processors → Advanced → CPU Flags → Add:
  - `+vmx` (for Intel hosts)
  - `+svm` (for AMD hosts)
  - `+aes`

Or via command line:
```bash
qm set <vmid> --cpu host,flags=+aes;+vmx
# Or for AMD:
qm set <vmid> --cpu host,flags=+aes;+svm
```

#### Memory
```
VM → Hardware → Memory
- Minimum: 4096 MB (4 GB)
- Recommended: 8192 MB (8 GB) or more
- Enable: Ballooning (optional)
```

#### TPM Device (CRITICAL for BitLocker)
```
VM → Hardware → Add → TPM State
- TPM Version: 2.0
- Storage: Select local storage for TPM state
```

**IMPORTANT:** 
- TPM must be added BEFORE Windows installation
- Cannot be added later without issues
- Required for CIS BitLocker requirements (18.10.10.2.14)

#### Storage Configuration
```
VM → Hardware → Hard Disk
- Bus/Device: SCSI (VirtIO SCSI)
- Controller: VirtIO SCSI Single
- Disk Size: Minimum 60 GB
- Cache: Write back (for better performance)
- Discard: Enable (for thin provisioning)
- SSD Emulation: Enable (optional, for better performance)
```

#### EFI Disk (CRITICAL)
```
VM → Hardware → Add → EFI Disk
- Storage: Same as OS disk storage
- Pre-Enroll keys: YES (enables Secure Boot)
- Format: Auto
```

**IMPORTANT:**
- Required for UEFI boot
- "Pre-Enroll keys" enables Secure Boot capability
- Cannot be added after installation

#### Network Adapter
```
VM → Hardware → Network Device
- Model: VirtIO (paravirtualized)
- Bridge: vmbr0 (or your network bridge)
```

**Note:** You'll need VirtIO drivers during Windows installation

---

## PART 2: WINDOWS INSTALLATION PREPARATION

### 2.1 Required Installation Media

1. **Windows 10 Enterprise ISO** (64-bit only)
   - 32-bit does not meet CIS requirements
   - Professional/Home editions lack some required features

2. **VirtIO Drivers ISO** (CRITICAL)
   - Download from: https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/
   - Required for storage and network during installation
   - Latest stable version recommended

### 2.2 Attach Installation Media to VM

```bash
# Via Proxmox GUI:
VM → Hardware → CD/DVD Drive → Use CD/DVD disc image file (iso)
Select: Windows 10 Enterprise ISO

# Add second CD drive for VirtIO drivers:
VM → Hardware → Add → CD/DVD Drive
Select: virtio-win.iso
```

### 2.3 Boot Order Configuration

```
VM → Options → Boot Order
1. CD-ROM (Windows ISO)
2. Hard Disk
```

---

## PART 3: WINDOWS INSTALLATION PROCESS

### 3.1 Start VM and Begin Installation

**CRITICAL: Ensure VM boots in UEFI mode**
- Check VM console during boot
- Should show UEFI boot screen (not BIOS text)
- Windows installer should load

### 3.2 Load VirtIO Drivers During Installation

When you reach "Where do you want to install Windows?" and see no drives:

1. Click "Load driver"
2. Click "Browse"
3. Navigate to the VirtIO CD drive
4. Select: `vioscsi\w10\amd64` (for storage)
5. Click OK and Next
6. Repeat for network if needed: `NetKVM\w10\amd64`

Now you should see the VirtIO SCSI disk available

### 3.3 Disk Partitioning

**Let Windows installer create partitions automatically:**
- Click "New" → "Apply"
- Windows will create:
  - EFI System Partition (ESP) - ~100MB
  - Microsoft Reserved (MSR) - ~16MB  
  - Primary partition (remaining space)
  
**OR manually create (Advanced):**
```
Partition 1: EFI System - 500MB (for BitLocker)
Partition 2: MSR - 128MB
Partition 3: Primary - Remaining space
```

**CRITICAL:** 
- Partitions will be GPT (automatic with UEFI)
- Do NOT delete the EFI partition
- Larger EFI partition (500MB) recommended for BitLocker

### 3.4 Complete Windows Installation

- Select partition for Windows installation
- Let installation complete
- Choose "Domain join instead" (configure domain later)
- Create temporary local admin account
- Complete OOBE (Out of Box Experience)

---

## PART 4: POST-INSTALLATION - IMAGE PREPARATION

### 4.1 Install VirtIO Guest Tools

After Windows boots:
1. Mount virtio-win.iso to VM
2. Run: `virtio-win-guest-tools.exe`
3. Install all components:
   - Balloon driver
   - SPICE agent (for console)
   - QEMU Guest Agent
   - All other drivers

### 4.2 Install Additional VirtIO Drivers

Via Device Manager, update drivers for any missing devices using virtio-win.iso

### 4.3 Enable and Verify Secure Boot

**In Proxmox host (SSH):**
```bash
# Check if Secure Boot keys are enrolled
qm guest exec <vmid> -- powershell.exe -Command "Confirm-SecureBootUEFI"
```

**Inside Windows VM (PowerShell as Admin):**
```powershell
# Verify Secure Boot is enabled
Confirm-SecureBootUEFI
# Should return: True

# If returns error, Secure Boot is not enabled
# Verify in msinfo32.exe → System Summary → Secure Boot State
```

**If Secure Boot is not enabled:**
- Shutdown VM completely
- In Proxmox: Ensure EFI disk has "Pre-Enroll keys" enabled
- May need to recreate VM with proper settings

### 4.4 Verify TPM

**PowerShell (Admin):**
```powershell
# Check TPM presence and status
Get-Tpm

# Should show:
# TpmPresent : True
# TpmReady   : True
# SpecVersion: 2.0
```

**If TPM not ready:**
```powershell
# Initialize TPM
Initialize-Tpm
```

### 4.5 Verify UEFI and Hardware Compatibility

**PowerShell (Admin):**
```powershell
# Check firmware type
$env:firmware_type
# Should return: UEFI

# Check BitLocker prerequisites
Get-BitLockerVolume
# Should show volume ready for encryption

# Check VBS capability
Get-ComputerInfo | Select-Object DeviceGuard*
# Check for available security features

# Detailed system info
msinfo32.exe
# Verify:
# - BIOS Mode: UEFI
# - Secure Boot State: On
# - Device Encryption Support: Meets Prerequisites
```

### 4.6 CIS Account Configuration (CRITICAL)

**Rename Built-in Administrator Account:**

```powershell
# PowerShell method
Rename-LocalUser -Name "Administrator" -NewName "SysAdmin01"
# (Choose your own non-obvious name)

# Also change description
Set-LocalUser -Name "SysAdmin01" -Description "System Account"
# (Generic, non-obvious description)
```

**Rename Guest Account:**
```powershell
Rename-LocalUser -Name "Guest" -NewName "Visitor01"
# (Choose your own non-obvious name)
```

**Via GUI method:**
1. Computer Management → Local Users and Groups → Users
2. Right-click Administrator → Rename
3. Right-click Administrator (now renamed) → Properties → Change description
4. Repeat for Guest account

**CIS Sections:** 2.3.1.4, 2.3.1.5

### 4.7 Install Windows Updates

```powershell
# Check for updates
Install-Module PSWindowsUpdate -Force
Get-WindowsUpdate
Install-WindowsUpdate -AcceptAll -AutoReboot
```

Or use Windows Update GUI - install ALL updates before creating image

### 4.8 Install QEMU Guest Agent (if not done)

```powershell
# From virtio-win ISO
D:\guest-agent\qemu-ga-x86_64.msi
# Install and verify service is running
Get-Service QEMU-GA
```

### 4.9 Enable Remote Management (Optional)

```powershell
# Enable WinRM for remote management
Enable-PSRemoting -Force

# Or enable RDP if needed
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

### 4.10 Pre-configure for Sysprep (Optional but Recommended)

If creating a template image:

```powershell
# Create unattend.xml for Administrator/Guest rename automation
# Place in C:\Windows\System32\Sysprep\
```

**Sample unattend.xml snippet for account rename:**
```xml
<settings pass="oobeSystem">
    <component name="Microsoft-Windows-Shell-Setup">
        <UserAccounts>
            <AdministratorPassword>
                <Value>YourStrongPassword</Value>
                <PlainText>false</PlainText>
            </AdministratorPassword>
        </UserAccounts>
    </component>
</settings>
```

---

## PART 5: VERIFY CIS HARDWARE REQUIREMENTS

Before creating the image, verify all hardware requirements are met:

### 5.1 Run Verification Script

**PowerShell (Admin):**
```powershell
# Complete verification script
Write-Host "=== CIS Windows 10 Hardware Compliance Check ===" -ForegroundColor Cyan

# 1. Check UEFI
Write-Host "`n1. UEFI Boot Mode:" -ForegroundColor Yellow
$firmware = $env:firmware_type
if ($firmware -eq "UEFI") {
    Write-Host "   PASS - UEFI mode enabled" -ForegroundColor Green
} else {
    Write-Host "   FAIL - Not UEFI (Legacy BIOS detected)" -ForegroundColor Red
}

# 2. Check Secure Boot
Write-Host "`n2. Secure Boot:" -ForegroundColor Yellow
try {
    $secureboot = Confirm-SecureBootUEFI
    if ($secureboot) {
        Write-Host "   PASS - Secure Boot enabled" -ForegroundColor Green
    } else {
        Write-Host "   FAIL - Secure Boot disabled" -ForegroundColor Red
    }
} catch {
    Write-Host "   FAIL - Secure Boot not available" -ForegroundColor Red
}

# 3. Check TPM
Write-Host "`n3. TPM 2.0:" -ForegroundColor Yellow
$tpm = Get-Tpm
if ($tpm.TpmPresent -and $tpm.TpmReady) {
    Write-Host "   PASS - TPM Present and Ready (Version: $($tpm.SpecVersion))" -ForegroundColor Green
} else {
    Write-Host "   FAIL - TPM not present or not ready" -ForegroundColor Red
}

# 4. Check 64-bit
Write-Host "`n4. 64-bit Operating System:" -ForegroundColor Yellow
$arch = (Get-WmiObject Win32_OperatingSystem).OSArchitecture
if ($arch -eq "64-bit") {
    Write-Host "   PASS - 64-bit Windows" -ForegroundColor Green
} else {
    Write-Host "   FAIL - 32-bit Windows (not supported)" -ForegroundColor Red
}

# 5. Check Virtualization
Write-Host "`n5. Virtualization Support:" -ForegroundColor Yellow
$hyperv = Get-ComputerInfo | Select-Object -ExpandProperty HyperVRequirementVirtualizationFirmwareEnabled
if ($hyperv) {
    Write-Host "   PASS - CPU virtualization enabled" -ForegroundColor Green
} else {
    Write-Host "   FAIL - CPU virtualization not enabled" -ForegroundColor Red
}

# 6. Check VBS Capability
Write-Host "`n6. Virtualization-Based Security:" -ForegroundColor Yellow
$vbs = Get-ComputerInfo | Select-Object DeviceGuard*
if ($vbs.DeviceGuardAvailableSecurityProperties -match "Hypervisor") {
    Write-Host "   PASS - VBS capable" -ForegroundColor Green
} else {
    Write-Host "   WARNING - VBS may not be fully supported" -ForegroundColor Yellow
}

# 7. Check BitLocker Readiness
Write-Host "`n7. BitLocker Prerequisites:" -ForegroundColor Yellow
$bl = Get-BitLockerVolume -MountPoint C:
if ($bl.ProtectionStatus -eq "Off") {
    Write-Host "   PASS - BitLocker ready (not yet enabled)" -ForegroundColor Green
} else {
    Write-Host "   Status: $($bl.ProtectionStatus)" -ForegroundColor Yellow
}

# 8. Check Account Renames
Write-Host "`n8. Account Configuration:" -ForegroundColor Yellow
$adminExists = Get-LocalUser | Where-Object {$_.Name -eq "Administrator"}
$guestExists = Get-LocalUser | Where-Object {$_.Name -eq "Guest"}
if (-not $adminExists) {
    Write-Host "   PASS - Administrator account renamed" -ForegroundColor Green
} else {
    Write-Host "   FAIL - Administrator account NOT renamed" -ForegroundColor Red
}
if (-not $guestExists) {
    Write-Host "   PASS - Guest account renamed" -ForegroundColor Green
} else {
    Write-Host "   FAIL - Guest account NOT renamed" -ForegroundColor Red
}

Write-Host "`n=== Verification Complete ===" -ForegroundColor Cyan
```

Save as `C:\CIS-Verify.ps1` and run before image creation

---

## PART 6: CREATE THE IMAGE/TEMPLATE

### Option A: Convert VM to Template (Recommended)

**After all configuration is complete:**

1. **Shutdown the VM completely**
   ```bash
   qm shutdown <vmid>
   ```

2. **Convert to template:**
   ```bash
   qm template <vmid>
   ```

3. **Clone template for new VMs:**
   ```bash
   qm clone <vmid> <newvmid> --name "Win10-CIS-001" --full
   ```

### Option B: Sysprep for Deployment

**Inside Windows before creating image:**

```powershell
# Run Sysprep
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown
```

**After sysprep completes:**
- VM will shutdown automatically
- Convert to template or backup the disk image
- Clone for new deployments

**IMPORTANT:** If using Sysprep:
- Account renames may need to be scripted in unattend.xml
- Or apply via Group Policy after domain join
- Or use configuration management tools

---

## PART 7: DEPLOYMENT CHECKLIST

When deploying from your image/template:

### For Each New VM:

- [ ] Clone from template (full clone, not linked)
- [ ] Verify UEFI boot mode
- [ ] Verify Secure Boot enabled
- [ ] Verify TPM 2.0 present
- [ ] Verify accounts are renamed (Administrator, Guest)
- [ ] Apply domain join and GPO policies
- [ ] Enable BitLocker on system drive
- [ ] Run Windows Updates
- [ ] Verify VBS/Credential Guard status (if using NG profile)
- [ ] Run CIS compliance scan

---

## SUMMARY: CRITICAL ITEMS FOR PROXMOX

### Items You MUST Configure in Proxmox VM (Before Installation):

1. ✅ **BIOS: OVMF (UEFI)** - NOT SeaBIOS
2. ✅ **Machine: q35** - NOT i440fx
3. ✅ **Add EFI Disk** with Pre-Enroll keys enabled
4. ✅ **Add TPM 2.0** device
5. ✅ **CPU flags: +aes +vmx** (or +svm for AMD)
6. ✅ **Attach VirtIO drivers ISO** for installation

### Items You MUST Configure in Windows Image:

1. ✅ **Rename Administrator account** (CIS 2.3.1.4)
2. ✅ **Rename Guest account** (CIS 2.3.1.5)
3. ✅ **Install VirtIO drivers** completely
4. ✅ **Verify Secure Boot** is enabled
5. ✅ **Verify TPM 2.0** is ready
6. ✅ **Install QEMU Guest Agent**
7. ✅ **Install Windows Updates**

### Items Handled Automatically:

- ✅ **UEFI installation** (automatic with OVMF)
- ✅ **GPT partitioning** (automatic with UEFI)
- ✅ **BitLocker EFI partition** (created by installer)
- ✅ **64-bit Windows** (from ISO selection)

---

## TROUBLESHOOTING

### VM won't boot / No bootable device found
- Check: EFI Disk is added to VM
- Check: Boot order has Hard Disk enabled
- Check: OVMF (UEFI) is selected, not SeaBIOS

### Cannot see disk during Windows installation
- Mount virtio-win.iso as second CD drive
- Load vioscsi driver during installation

### Secure Boot shows as disabled
- Shutdown VM completely
- Verify EFI Disk has "Pre-Enroll keys: Yes"
- May need to recreate EFI disk

### TPM not found in Windows
- Shutdown VM
- Add TPM 2.0 device in Proxmox
- Cannot be added while VM is running

### VBS/Credential Guard not available
- Check CPU flags include vmx/svm
- Verify Secure Boot is enabled
- Check: `Get-ComputerInfo | Select DeviceGuard*`

---

## QUICK REFERENCE: Proxmox VM Creation Commands

```bash
#!/bin/bash
# Create CIS-compliant Windows 10 VM in Proxmox

VMID=100
VMNAME="Win10-CIS-Template"
STORAGE="local-lvm"
ISO_STORAGE="local"
WIN_ISO="Win10_Enterprise_x64.iso"
VIRTIO_ISO="virtio-win.iso"

# Create VM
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
  --boot order=ide2;scsi0 \
  --vga qxl

# Add EFI disk with Secure Boot
qm set $VMID --efidisk0 $STORAGE:1,pre-enrolled-keys=1,efitype=4m

# Add TPM 2.0
qm set $VMID --tpmstate0 $STORAGE:1,version=v2.0

echo "VM $VMID created. Start installation and follow the guide."
```

For AMD hosts, change `+vmx` to `+svm` in the CPU flags.
</span>
</body></html>