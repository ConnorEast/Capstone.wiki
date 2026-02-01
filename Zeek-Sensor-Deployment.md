# Zeek Sensor Deployment on Proxmox (Ubuntu 24.04) – Build Notes

This document captures everything completed so far to deploy a working Zeek network sensor VM in a Proxmox lab.

**It includes:**
- Proxmox VM build settings
- Dual NIC architecture (management + monitoring)
- Ubuntu 24.04 setup and netplan changes
- Zeek installation on Ubuntu 24.04 (repo required)
- Fixes for common issues (missing apt package, PATH, wrong interface, Zeek crash)
- Validation steps (zeekctl status, live conn.log traffic)

---

## 1. Goal and Design

### Objective

Deploy a dedicated Zeek sensor VM that passively captures traffic on a Proxmox virtual bridge and generates Zeek logs for analysis and later automation work.

### Design

- **Management NIC**: SSH, updates, admin access (has IP)
- **Monitoring NIC**: passive sniffing only (no IPv4), bound to Zeek interface

This mirrors real enterprise sensor design. Zeek should not run on infected hosts.

---

## 2. Proxmox VM Creation

### VM Specs Used

| Setting | Value |
|---------|-------|
| OS | Ubuntu Server 24.04 LTS |
| CPU | 3 cores (1 socket, 3 cores) |
| RAM | 4 to 5 GB (currently limited) |
| Disk | 32 GB (SCSI), IO thread enabled |
| Network | 2 NICs (VirtIO) |

### Disk Settings (Proxmox)

| Setting | Value |
|---------|-------|
| Bus/Device | SCSI |
| SCSI Controller | VirtIO SCSI single |
| Disk | 32 GiB |
| IO Thread | Enabled |

### CPU Settings (Proxmox)

| Setting | Value |
|---------|-------|
| Sockets | 1 |
| Cores | 3 |
| Type | default `x86-64-v2-AES` (host is fine if available) |

### Network Devices (Proxmox)

Add two network adapters:

#### NIC 1 – Management

| Setting | Value |
|---------|-------|
| Bridge | `vmbr0` |
| Model | VirtIO |
| Firewall | optional (can be on or off) |

#### NIC 2 – Monitoring

| Setting | Value |
|---------|-------|
| Bridge | `vmbr0` (for now) |
| Model | VirtIO |
| Firewall | off recommended |

> **Important:**
> - Zeek will sniff on **NIC 2 only**.
> - If moving later to another bridge, edit the NIC bridge and update the interface name in Zeek config if needed.

---

## 3. Ubuntu 24.04 Installation

### Network During Install

Only configure the management NIC during install:

| Setting | Value |
|---------|-------|
| Interface | `ens18` |
| DHCP | enabled |

Leave the monitoring NIC unconfigured.

---

## 4. Verify Interfaces After Boot

After Ubuntu boots:
```bash
ip a
```

**Expected:**
- `ens18` has IPv4 address (management)
- `ens19` exists and has no IPv4 (monitoring)

**Example from current build:**
- `ens18`: 192.168.40.65/24
- `ens19`: no IPv4 (link-local IPv6 only)

> If only one NIC appears, confirm in Proxmox Hardware that `net1` exists and reboot the VM.

---

## 5. Netplan Configuration

### Goal

- Keep DHCP on `ens18`
- Ensure `ens19` has no IPv4 and can still be UP

### Edit netplan
```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Use:
```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: true
    ens19:
      dhcp4: false
      optional: true
```

### Apply
```bash
sudo netplan apply
```

### Bring monitoring interface up (no IP is fine)
```bash
sudo ip link set ens19 up
```

### Fix Netplan Permission Warning

Netplan warned that permissions were too open. Fix:
```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan apply
```

---

## 6. Zeek Installation on Ubuntu 24.04

> **Note:** Ubuntu 24.04 does not provide Zeek from default apt repos. A Zeek repository must be added.

### Install dependencies
```bash
sudo apt update
sudo apt install -y curl gnupg lsb-release
```

### Add Zeek repo key
```bash
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_24.04/Release.key \
| sudo gpg --dearmor -o /usr/share/keyrings/zeek-archive-keyring.gpg
```

### Add Zeek repo
```bash
echo "deb [signed-by=/usr/share/keyrings/zeek-archive-keyring.gpg] \
https://download.opensuse.org/repositories/security:/zeek/xUbuntu_24.04/ /" \
| sudo tee /etc/apt/sources.list.d/zeek.list
```

### Update and install Zeek
```bash
sudo apt update
sudo apt install -y zeek
```

During install, Postfix prompts for configuration. Choose:
```
1. No configuration
```

---

## 7. Zeek Binary Path Fix

After install, running `zeek -v` failed because `/opt/zeek/bin` is not in PATH by default.

### Verify Zeek binaries exist
```bash
ls /opt/zeek/bin
```

**Expected:**
- `zeek`
- `zeekctl`

### Add Zeek to PATH
```bash
echo 'export PATH=$PATH:/opt/zeek/bin' >> ~/.bashrc
source ~/.bashrc
```

### Verify
```bash
zeek -v
```

**Expected output:**
```
zeek version 8.1.0 (or similar)
```

---

## 8. ZeekControl Configuration (node.cfg)

Zeek initially failed because it tried to sniff `eth0`, which does not exist on Ubuntu 24.04 (uses `ens18`/`ens19`).

### Edit node.cfg
```bash
sudo nano /opt/zeek/etc/node.cfg
```

Set:
```ini
[zeek]
type=standalone
host=localhost
interface=ens19
```

Save and exit.

---

## 9. Fix Zeek Crash: Still Using eth0

Zeek still launched with `-i eth0` even after editing `node.cfg` because ZeekControl needed to regenerate configs.

### Run
```bash
sudo /opt/zeek/bin/zeekctl stop
sudo /opt/zeek/bin/zeekctl install
sudo /opt/zeek/bin/zeekctl deploy
```

---

## 10. ZeekControl Status Check
```bash
sudo /opt/zeek/bin/zeekctl status
```

**Expected:**
```
Name  Type       Host       Status   Pid   Started
zeek  standalone localhost  running  <pid> <time>
```

✅ Current build confirmed: **Zeek is running**

---

## 11. Non-Blocking Warnings Observed

### WebSockets Warning

ZeekControl printed a warning that websockets module was missing:
```
Failed to import websockets module ... No module named 'websockets.sync'
```

This does not stop Zeek from running.

**Optional fix:**
```bash
sudo apt install -y python3-websockets
```

### Postfix sendmail error (after earlier crash)

During deploy, it attempted to send a crash report and failed because postfix config did not exist:
```
sendmail: fatal: open /etc/postfix/main.cf: No such file or directory
```

This does not stop Zeek from running. It only occurred because Zeek previously crashed and ZeekControl attempted to email a report.

**Optional fix (not required):**
```bash
sudo apt install -y postfix
```

Choose:
```
No configuration
```

---

## 12. Verify Zeek Logs

List current log directory:
```bash
ls /opt/zeek/logs/current
```

**Examples observed:**
- `conn.log`
- `dns.log`
- `notice.log`
- `stats.log`
- `stderr.log`
- `stdout.log`

---

## 13. Confirm Live Traffic Capture

### Tail connections
```bash
tail -f /opt/zeek/logs/current/conn.log
```

**Observed working:**
- UDP DNS traffic (mDNS to 224.0.0.251:5353)
- ICMP traffic
- Internal LAN traffic
- New conn.log lines streaming live

✅ This confirms:
- Zeek is active
- Monitoring interface is functional
- Logs are updating continuously

---

## 14. Current State Summary

### ✅ Completed and working

- [x] Zeek VM deployed on Proxmox
- [x] Ubuntu 24.04 installed
- [x] Dual NIC architecture (ens18 management, ens19 monitoring)
- [x] Zeek installed via repo
- [x] ZeekControl configured to sniff ens19
- [x] Zeek running and generating logs
- [x] Live conn.log traffic confirmed

### ⬜ Not implemented yet

- [ ] Web based log viewing interface
- [ ] Hostname enrichment in conn.log
- [ ] Detection rules / Notice scripting for malware behaviors
- [ ] Automation linkage (Zeek logs to Ansible remediation)

---

## 15. Commands Quick Reference

### ZeekControl
```bash
sudo /opt/zeek/bin/zeekctl status
sudo /opt/zeek/bin/zeekctl deploy
sudo /opt/zeek/bin/zeekctl stop
sudo /opt/zeek/bin/zeekctl install
sudo /opt/zeek/bin/zeekctl diag
```

### Log Viewing
```bash
ls /opt/zeek/logs/current
tail -f /opt/zeek/logs/current/conn.log
tail -f /opt/zeek/logs/current/dns.log
tail -f /opt/zeek/logs/current/notice.log
```

### Networking
```bash
ip a
sudo ip link set ens19 up
sudo netplan apply
```

---

## 16. Next Planned Steps (future work)

1. Deploy a lightweight log viewer (web or desktop workflow)
2. Correlate hostnames using `dns.log`
3. Write Zeek Notice rules for:
   - RAT beaconing patterns
   - Worm-style scanning bursts
   - Ransomware C2 or unusual DNS behavior
4. Use Zeek output to drive Ansible remediation playbooks