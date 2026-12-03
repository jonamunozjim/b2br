*This project has been created as part of the 42 curriculum by jmunoz-j.*

# Born2beRoot

## Description

**Born2beRoot** is a System Administration project from the 42 curriculum focused on virtualization, Linux server hardening, and service configuration. The goal is to set up a secure virtual machine running **Debian** without a graphical interface, implementing strict security policies, encrypted LVM disk partitioning, automated system monitoring, and a functional bonus web stack.

### Main Choices & System Architecture

* **Operating System:** Debian (latest stable version, CLI-only without GUI).
* **Disk Partitioning:** Unencrypted `/boot` partition (`sda1`) and an encrypted LVM container (`sda5_crypt`) housing the logical volumes required for the bonus architecture (`/`, `swap`, `/home`, `/var`, `/srv`, `/tmp`, `/var/log`).
* **Security & Access:**
  * `SSH` running exclusively on port `4242` with `PermitRootLogin no`.
  * `UFW` firewall active on startup, allowing only required ports (`4242` for SSH, `8088` for the bonus web server, etc.).
  * Strict `sudo` policy with input/output logging (`/var/log/sudo/`), `requiretty` enabled, restricted `secure_path`, custom `badpass_message`, and a maximum of 3 authentication attempts.
  * Strong password policy enforced via `PAM` (`libpam-pwquality`) and `/etc/login.defs` / `chage` (30-day expiration, 2-day minimum between changes, 7-day expiration warning, minimum 10 characters with uppercase, lowercase, digit, max 3 consecutive identical chars, no username, and at least 7 different characters from the previous password for non-root users).
* **User Management:** `root` account and user `jmunoz-j` belonging to both `sudo` and `user42` groups.
* **Monitoring:** Custom Bash script (`/usr/local/bin/monitoring.sh`) executed at `@reboot` and every 10 minutes via `cron`, broadcasting system telemetry to all active terminals.
* **Bonus Stack:** Functional WordPress website powered by **OpenLiteSpeed**, **PHP**, and **MariaDB** on port `8088`, plus an additional custom service.

---

## Technical Comparisons

### 1. How a Virtual Machine Works & Purpose
A **Virtual Machine (VM)** is an isolated software-emulated computer running inside a host operating system via a **hypervisor** (VirtualBox). It abstracts physical hardware (CPU, RAM, disk, network) so multiple OS environments can run safely on a single machine without risking the host system—ideal for testing, server isolation, and reproducible deployments.

### 2. Debian vs. Rocky Linux (CentOS)

| Feature | Debian | Rocky Linux (RHEL/CentOS) |
| :--- | :--- | :--- |
| **Base / Ecosystem** | Independent, community-driven (`.deb` / `apt`) | RHEL-compatible downstream (`.rpm` / `dnf`) |
| **Security Module** | AppArmor (enabled by default) | SELinux (enabled by default) |
| **Target Use Case** | General-purpose servers, lightweight setups, broad package availability | Enterprise environments requiring Red Hat binary compatibility |
| **Why Debian?** | Lightweight footprint, straightforward `apt` package management, and extensive community documentation for system administration. | — |

### 3. `apt` vs. `aptitude`
* **`apt`:** Lower-level/standard command-line package manager in Debian that performs direct package installations, upgrades, and removals cleanly and quickly.
* **`aptitude`:** Higher-level package manager featuring an interactive terminal UI (`ncurses`) and a more sophisticated dependency resolver that suggests multiple solutions when package conflicts occur.

### 4. AppArmor vs. SELinux
* **AppArmor** (*Application Armor*): Linux Security Module (LSM) used by Debian that restricts program capabilities using **file-path-based** profiles. Easier to read, configure, and maintain.
* **SELinux** (*Security-Enhanced Linux*): Mandatory Access Control (MAC) system used by Rocky/RHEL based on **inodes and security labels**. Provides granular system-wide isolation across files, processes, and ports at the cost of higher administrative complexity.

### 5. UFW vs. firewalld
* **UFW** (*Uncomplicated Firewall*): User-friendly CLI frontend for `iptables`/`nftables` on Debian designed to manage firewall rules quickly (`ufw allow 4242`).
* **firewalld**: Dynamic firewall daemon on Rocky/RHEL that organizes rules into trust **zones** and applies changes at runtime without dropping existing connections.

### 6. VirtualBox vs. UTM
* **VirtualBox**: Cross-platform Type-2 hypervisor for `x86_64` systems with mature virtual networking (NAT, Port Forwarding, Bridged) and snapshot management.
* **UTM**: Virtualization and emulation frontend built on QEMU, optimized specifically for **Apple Silicon (ARM64)** hosts where VirtualBox lacks native support.

---

## System Administration and Auditing Guide

This section outlines the standard procedures to verify service statuses, manage users and permissions, and audit server security.

### 1. Base Environment and Storage Verification
- **Operating system and kernel version:**
  ```bash
  uname --kernel-version
  head -n 2 /etc/os-release
  ```
- **Absence of graphical environment (headless server mode):**
  ```bash
  ls /usr/bin/*session
  ```
- **Partition scheme, logical volumes (LVM), and encryption:**
  ```bash
  lsblk
  ```

### 2. Identity, User, and Group Management
- **Check administrative group membership:**
  ```bash
  getent group sudo user42
  ```
- **Create a new user (automatically enforces PAM and `/etc/login.defs` password policies):**
  ```bash
  sudo adduser <new_user>
  ```
- **Create a group and assign users:**
  ```bash
  sudo addgroup <new_group>
  sudo adduser <new_user> <new_group>
  getent group <new_group>
  ```
- **Grant `sudo` privileges to a user:**
  ```bash
  sudo adduser <new_user> sudo
  getent group sudo
  ```

### 3. Privilege Auditing (`sudo`)
- **Verify binary installation:**
  ```bash
  which sudo
  ```
- **Inspect enforced security policies:**
  ```bash
  sudo cat /etc/sudoers.d/sudo_config
  ```
- **Review activity logs and command traceability:**
  ```bash
  ls -la /var/log/sudo/
  sudo cat /var/log/sudo/sudo.log
  ```

### 4. Network Identification (`Hostname`)
- **Check current machine hostname:**
  ```bash
  hostname
  ```
- **Permanently modify the server hostname:**
  1. Edit `/etc/hostname` and replace the old name with `<new_hostname>`.
  2. Update the local reference (`127.0.1.1`) in `/etc/hosts`.
  3. Reboot the system to apply changes and verify:
     ```bash
     sudo reboot
     hostname
     ```

### 5. Perimeter Security and Firewall (`UFW`)
- **Check package installation, service status, and active rules:**
  ```bash
  dpkg -s ufw
  sudo ufw status
  sudo service ufw status
  sudo ufw status numbered
  ```
- **Temporarily open and delete a port (example using `8080`):**
  ```bash
  sudo ufw allow 8080
  sudo ufw status numbered
  # Delete both IPv4 and IPv6 rules using their numeric index:
  sudo ufw delete <rule_number>
  sudo ufw status numbered
  ```

### 6. Secure Remote Access (`SSH`)
- **Verify installation, service status, and listening port (`4242`):**
  ```bash
  which ssh
  sudo service ssh status
  sudo ss -tulpn | grep 4242
  ```
- **Validate access policies (`root` login blocked and standard user access):**
  ```bash
  # Must deny access (Permission denied):
  ssh root@localhost -p 4242

  # Must allow successful login:
  ssh <new_user>@localhost -p 4242
  ```

### 7. Scheduled Monitoring (`Cron`)
- **Check and adjust the monitoring script execution interval:**
  ```bash
  # List current scheduled tasks:
  sudo crontab -u root -l

  # Edit frequency (e.g., change from */10 * * * * to * * * * *):
  sudo crontab -u root -e
  ```

### 8. Bonus Verification (WordPress & Extra Service)
Verify that the web stack and additional service are active:

```bash
# Check OpenLiteSpeed and MariaDB status
sudo /usr/local/lsws/bin/lswsctrl status
sudo systemctl status mariadb

# Test WordPress HTTP response on port 8088
curl -I http://localhost:8088
```

---

## Resources

* **Official Documentation:**
  * [Debian Administrator's Handbook](https://www.debian.org/doc/)
  * [OpenLiteSpeed Documentation](https://docs.openlitespeed.org/)
  * [MariaDB Knowledge Base](https://mariadb.com/kb/en/)
  * [WordPress Installation Guide](https://developer.wordpress.org/advanced-administration/before-install/howto-install/)
* **Community Guides:**
  * [Born2beRoot GitBook references](https://noreply.gitbook.io/born2beroot/)
* **AI Usage:** AI assistance was used to troubleshoot specific configuration issues  as well as to organize and structure this documentation.