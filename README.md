# Technical Documentation: Ubuntu Server Configuration & Wazuh Deployment

## 1. Environment Overview
* **Operating System:** Ubuntu Server 24 LTS (Guest VM)
* **Hypervisor:** VMware Workstation / Player
* **Primary Application:** Wazuh Server (Single-Node / All-in-One Architecture)
* **Desktop Environment:** XFCE4 (Lightweight Desktop)
* **Remote Access Protocol:** RDP (XRDP Server)

---

## 2. Remote Desktop (RDP) & GUI Setup

To provide a graphical interface for server management without bloating system resources, a lightweight desktop environment and an RDP server were deployed.

### Core Software Installation
The system package repositories were updated, and the **XFCE4** desktop environment along with the **XRDP** service were installed:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install xfce4 xfce4-goodies xrdp -y
```

### Session & Security Configuration
1. **User Session Configuration:** Configured the system to pass the XFCE session string upon user initialization:
   ```bash
   echo xfce4-session > ~/.xsession
   ```
2. **Firewall Rule Adjustment:** Allowed inbound traffic on the standard RDP port (**TCP 3389**) via the Uncomplicated Firewall (UFW):
   ```bash
   sudo ufw allow 3389/tcp
   sudo ufw reload
   ```

---

## 3. Wazuh Server Deployment

The central security monitoring engine was installed as a single-node stack (comprising the Wazuh Indexer, Manager, and Dashboard) using the official automated installation assistant.

### Installation Steps
1. **Script Retrieval:** Downloaded the deployment script directly from the secure Wazuh package repository:
   ```bash
   curl -sO https://wazuh.com
   ```
2. **Execution:** Executed the script using the all-in-one flag (`-a`). 
   ```bash
   sudo bash wazuh-install.sh -a
   ```
3. **Web UI Verification:** The console printed a unique generated password for the `admin` account. The dashboard was verified as accessible over the local network via:
   ```text
   https://<YOUR_SERVER_IP>
   ```

---

## 4. Troubleshooting: "Failed to Start Session" on VMware Console

### Problem Analysis
After idling, the local VMware display manager (**LightDM**) automatically locked the session. Upon entering the correct credentials, the screen threw a red error: **"Failed to start session."** 

The root cause was an incomplete installation profile where LightDM attempted to look for a standard Ubuntu GNOME desktop manager (which is absent on Ubuntu Server flavors), combined with missing target files for `xfce4-session`.

### Resolution Steps Performed
Because the VMware console session was visually locked and key-hijacking blocked `Ctrl+Alt+F3` TTY terminal combinations on the host machine, fixing the issue required logging in via the working **Windows 10 RDP connection** to execute system-level repairs:

1. **Package Reinstallation & Repair:** Forced a clean metadata overwrite and re-download of desktop binaries:
   ```bash
   sudo apt update && sudo apt install --reinstall xfce4 xfce4-session lightdm -y
   ```
2. **Defining Global Alternatives:** Forced the underlying Debian system alternatives architecture to default strictly to XFCE:
   ```bash
   sudo update-alternatives --set x-session-manager /usr/bin/xfce4-session
   ```
3. **Display Manager Override:** Built a dedicated override file for LightDM to ensure it intercepts all seats (including the local VMware virtual monitor) and maps them to XFCE directly:
   ```bash
   sudo mkdir -p /etc/lightdm/lightdm.conf.d/
   echo -e "[Seat:*]\nuser-session=xfce" | sudo tee /etc/lightdm/lightdm.conf.d/60-xfce.conf
   ```
4. **Cache Cleansing & Reboot:** Deleted old, corrupted `.Xauthority` session lock markers and issued a system reboot to initialize the changes cleanly:
   ```bash
   rm -f ~/.Xauthority ~/.xsession-errors
   sudo reboot
   ```

---

## 5. Troubleshooting: Dual GUI Conflicts & Console Isolation

### Problem Analysis
After fixing the desktop configuration, a workflow conflict was identified. The VMware local console screen was still forcing a graphical login interface. This was unnecessary for a dedicated server environment, led to session-locking annoyances on the hypervisor, and occasionally conflicted with active remote sessions. 

The requirement was to isolate the two interfaces entirely: keep the **local VMware console as a pure text prompt** for direct, crash-free command-line entry, while **keeping Windows 10 RDP functional** as the sole graphical desktop gateway.

### Resolution Steps Performed
Because Windows RDP runs on its own background server (`xrdp`), it does not require a running graphical interface on the physical monitor. The local display manager was safely isolated and disabled at the system kernel level via an SSH/RDP session:

1. **Disabling Graphical Boot target:** Changed the system boot targets to force a text-only environment (`multi-user.target`) and disabled the local screen login manager (`LightDM`):
   ```bash
   sudo systemctl disable lightdm
   sudo systemctl set-default multi-user.target
   ```
2. **Ensuring Independent RDP persistence:** Ensured that the XRDP background service remains persistent and starts automatically regardless of the local display state:
   ```bash
   sudo systemctl enable xrdp
   sudo systemctl start xrdp
   ```
3. **System Reinitialization:** Restarted the server to clean out memory-cached display variables:
   ```bash
   sudo reboot
   ```

---

## 6. Summary of Final System State
* **Local VMware Console:** Operates as a fast, secure, lightweight text-only terminal prompt (`login:`/`password:`). Completely immune to GUI session crashes or automatic display locks.
* **Remote Management:** Windows Remote Desktop (RDP) connects directly over port 3389, spawning an isolated graphical XFCE session for desktop administration.

  ---

## 7. Troubleshooting: Storage Exhaustion & Package Database Corruption

### Problem Analysis
During the Wazuh single-node deployment, the installation script aborted abruptly during the Filebeat stage, throwing the following errors:
* `E: You don't have enough free space in /var/cache/apt/archives/.`
* `E: Write error - write (28: No space left on device)`

Although the underlying VMware virtual disk was configured for 50 GB, the Ubuntu Logical Volume Manager (LVM) layout had only allocated **9.8 GB** to the root (`/`) directory partition. The installation script filled the drive to 100%, crashed mid-execution, and corrupted the active `dpkg` and `apt` databases.

Subsequent re-installation attempts failed immediately with port conflict alerts:
* `ERROR: Port 1515 is being used by another process.`
* `ERROR: Port 55000 is being used by another process.`

Because the initial installation crashed, orphan background processes (`wazuh-modulesd`, `wazuh-authd`) remained active in memory, locking the required communication ports. Furthermore, standard `apt purge` commands failed because the corrupted `wazuh-manager` metadata state files (`/var/lib/dpkg/info/wazuh-manager.*`) blocked the package manager from completing cleanup tasks.

---

### Resolution Steps Performed

#### Step 1: Hot-Resizing the Active LVM Root Volume
Instead of powering off the machine, the SCSI block storage subsystem was scanned directly from the running kernel to recognize the unallocated storage block layout, growing the root directory partition safely to **30 GB**:
```bash
# Force the Linux kernel to rescan the primary virtual storage disk
sudo echo 1 > /sys/class/block/sda/device/rescan

# Resize the low-level LVM physical volume configuration layer
sudo pvresize /dev/sda3

# Extend the filesystem boundaries to target an exact absolute size of 30 GB
sudo lvresize -L 30G /dev/mapper/ubuntu--vg-ubuntu--lv --resizefs
```

#### Step 2: Termination of Orphan Processes & Port Clearing
To clear the port `1515` and `55000` utilization blocks, all dangling application processes locking up the network interfaces were force-killed:
```bash
sudo systemctl stop wazuh-manager 2>/dev/null
sudo killall -9 wazuh-modulesd wazuh-authd wazuh-db wazuh-execd ossec-authd 2>/dev/null
```

#### Step 3: Purging Corrupted Package Manager Metadata
To resolve the broken `apt` and `dpkg` package registries, the corrupted state configuration descriptors were bypassed manually and wiped from the primary system database:
```bash
# Purge broken info and service unit files tricking the system
sudo rm -f /var/lib/dpkg/info/wazuh-manager.*
sudo rm -f /usr/lib/systemd/system/wazuh-manager.service

# Force-remove the broken package registry record from dpkg tracking
sudo dpkg --remove --force-remove-reinstreq wazuh-manager

# Clean lingering system lock files and empty out old directory trees
sudo rm -rf /var/ossec
sudo rm -f /var/lib/dpkg/lock-frontend /var/lib/apt/lists/lock
sudo apt update --fix-missing
```

#### Step 4: Execution of Clean Deployment
With the package tracking architecture repaired, ports cleared, and space successfully updated to 30 GB, the automated installation assistant script was executed safely with the clean overwrite flag:
```bash
curl -sO https://wazuh.com
sudo bash ./wazuh-install.sh -a -o
```

* **SIEM Capability:** Wazuh Server is active, fully isolated from console display overhead, and running its web dashboard interface normally.
