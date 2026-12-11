# ProtectionStack

A practical guide to building a Linux host protection stack, covering malware scanning, auditing, tuning, and sandboxing.

![Screenshot](./misc/logo/logo.png)

## Motivation

Too many GNU/Linux users install UFW and ClamAV and stop there, mistaking a basic firewall and a single signature-based scanner for complete security. This false sense of security leaves massive blind spots in system integrity, kernel hardening, and application isolation. True host protection requires defense in depth, layering complementary tools and cross-checking your system from multiple angles rather than relying on a single, standalone solution. This guide was created to bridge that gap by walking through a practical, multi-tool security stack across malware scanning, auditing, tuning, and sandboxing, spotlighting both established utilities and powerful tools.

Beyond this foundational stack, there are also custom, more powerful solutions :wink: tailored specifically to individual needs, web services, and Desktop/GUI applications. While those specialized setups can offer even deeper protection, they fall outside the scope of this guide.

## Tools

| Firewall & IPS        | Malware & Rootkits        | Auditing                               | Access Control & Sandboxing |
| :-------------------- | :------------------------ | :------------------------------------- | :-------------------------- |
| [UFW](#ufw)           | [ClamAV](#clamav)         | [Lynis](#lynis)                        | [AppArmor](#apparmor)       |
| [Fail2ban](#fail2ban) | [Kudu](#kudu)             | [auditd](#auditd)                      | [SELinux](#selinux)         |
|                       | [rkhunter](#rkhunter)     | [debsums / rpm -Va](#debsums--rpm--va) | [Firejail](#firejail)       |
|                       | [chkrootkit](#chkrootkit) |                                        | [Bubblewrap](#bubblewrap)   |

### UFW

[UFW](https://launchpad.net/ufw) is a frontend for managing Linux firewall rules (`iptables`/`nftables`) to control incoming and outgoing network traffic.

**Threats & issues it mitigates:**

- Unauthorized incoming network connections and port scans (by enforcing default-deny policies)
- Unintended exposure of local services (e.g., SSH, databases, or internal ports) to untrusted networks
- Brute-force connection attempts (via rate-limiting rules such as `ufw limit`)
- Suspicious or unwanted outbound traffic (when egress filtering rules are configured), with blocked attempts logged for auditing

```bash
# Install on Ubuntu / Debian
sudo apt update && sudo apt install -y ufw

# Install & start service on Arch Linux
sudo pacman -S --needed ufw
sudo systemctl enable --now ufw

# Configure default rules, enable logging, and activate UFW
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh # Optional: prevent locking yourself out over SSH
sudo ufw logging on
sudo ufw enable

# Reboot to verify persistence
sudo reboot

# Check rules (verbose and numbered)
sudo ufw status verbose
sudo ufw status numbered

# Access documentation and help for further configuration
man ufw
ufw -h
```

### ClamAV

[ClamAV](https://www.clamav.net/) is an open-source, signature-based antivirus engine for scanning files, directories, archives, and emails ([Official Documentation](https://docs.clamav.net/) | [Arch Wiki](https://wiki.archlinux.org/title/ClamAV)).

**Threats it detects:**

- Viruses, trojans, worms, and ransomware
- Web shells, phishing kits, and malicious scripts
- Microsoft Office macro viruses and mobile malware
- Infected attachments and threats hidden inside archives (`.zip`, `.rar`, `.7z`, `.tar`, `.iso`, etc.)

```bash
# Install on Ubuntu / Debian
sudo apt update && sudo apt install -y clamav clamav-daemon

# Note: Listing all four packages is optional—clamav and clamav-daemon automatically pull in clamav-freshclam and clamdscan as dependencies
sudo apt update && sudo apt install -y clamav clamav-freshclam clamav-daemon clamdscan


# Install on Arch Linux
sudo pacman -S --needed clamav

# Update virus definitions manually (required before starting clamav-daemon for the first time)
# On Ubuntu, stop the updater service first to avoid a lock error
sudo systemctl stop clamav-freshclam
sudo freshclam

# Enable automatic signature updates and the scanning daemon
# (Arch alternative: use clamav-freshclam-once.timer for a daily check instead of the daemon)
sudo systemctl enable --now clamav-freshclam.service
sudo systemctl enable --now clamav-daemon.service

# Optional (Arch/systemd): enable real-time on-access scanning
sudo systemctl enable --now clamav-clamonacc.service

# Scan a directory recursively (only show infected files)
sudo clamscan -r -i /path/to/scan

# Or scan faster using the running daemon (multi-threaded)
sudo clamdscan --multiscan --fdpass /path/to/scan

# Access documentation and help for further configuration
man clamscan
clamscan -h
```

### Kudu

[Kudu](https://usekudu.com/) is an open-source, cross-platform system maintenance and security tool featuring YARA/heuristic malware scanning, system cleanup, and one-click privacy hardening ([GitHub](https://github.com/adventdevinc/kudu) | [Releases](https://github.com/AdventDevInc/kudu/releases) | [CLI Documentation](https://github.com/adventdevinc/kudu/blob/main/CLI.md)).

**Threats & issues it detects:**

- PUPs, adware, spyware, trojans, and ransomware indicators (via YARA rules and heuristics)
- Malicious persistence mechanisms (startup items, scheduled tasks, and running processes)
- Suspicious browser extensions and privacy/security misconfigurations (firewall, encryption, telemetry)

```bash
# Install on Ubuntu / Debian (.deb from GitHub Releases)
curl -LO https://github.com/AdventDevInc/kudu/releases/download/v3.16.0/Kudu-3.16.0-amd64.deb
sudo apt install -y ./Kudu-3.16.0-amd64.deb

# Install on Arch Linux (AUR)
yay -S --needed kudu-app-bin

# Or install the headless Linux Agent on Ubuntu / Arch Linux (systemd service)
curl -fsSL https://raw.githubusercontent.com/adventdevinc/kudu/main/scripts/install.sh | sudo bash

# Run Kudu in headless CLI mode (supports --json for scripting)
kudu --cli --help
```

### rkhunter

[rkhunter (Rootkit Hunter)](https://rkhunter.sourceforge.net/) is an open-source Unix-based security monitoring tool that scans for known rootkits, backdoors, and suspicious local system modifications ([Official Site](https://rkhunter.sourceforge.net/) | [Arch Wiki](https://wiki.archlinux.org/title/Rkhunter)).

**Threats & issues it detects:**

- Known and unknown rootkits, backdoors, sniffers, and local exploits
- Unauthorized file modifications (by comparing SHA-1/SHA-256 hashes of critical system binaries)
- Suspicious strings in kernel modules, hidden files in system directories, and anomalous file permissions

```bash
# Install on Ubuntu / Debian
sudo apt update && sudo apt install -y rkhunter

# Install on Arch Linux
sudo pacman -S --needed rkhunter

# Update rkhunter data files and initialize the file properties database
sudo rkhunter --update
sudo rkhunter --propupd

# Run a full system scan (--sk skips interactive keypress prompts)
sudo rkhunter --check --sk

# View the scan log
sudo cat /var/log/rkhunter.log

# View help options, validate config, or open the man page
rkhunter --help
sudo rkhunter --config-check
man rkhunter
```

### chkrootkit

[chkrootkit](http://www.chkrootkit.org/) is a lightweight, shell-based scanner that inspects system binaries, processes, and logs for local signs of rootkit tampering ([FAQ](http://www.chkrootkit.org/faq/)).

**Threats & issues it detects:**

- Known rootkits, worms, and Loadable Kernel Module (LKM) trojans
- Modified or trojaned core system binaries (via signature and string checks)
- Network interfaces running in promiscuous mode (indicating potential packet sniffers)
- Tampering or deletions in system login logs (`lastlog`, `wtmp`, `utmp`)

```bash
# Install on Ubuntu / Debian
sudo apt update && sudo apt install -y chkrootkit

# Install on Arch Linux (from AUR, also net-tools provides netstat required by chkrootkit)
yay -S --needed chkrootkit net-tools

# Run a standard system scan
sudo chkrootkit

# Run in quiet mode (only shows warnings/INFECTED items)
sudo chkrootkit -q

# Run in expert mode (inspects binaries for suspicious strings)
sudo chkrootkit -x

# Scan an offline/mounted filesystem from a live USB
sudo chkrootkit -r /mnt

# View help options, list available tests, or open the man page
chkrootkit -h
chkrootkit -l
man chkrootkit
```

### Lynis

[Lynis](https://cisofy.com/lynis/) is an open-source security auditing tool for Unix-based systems that evaluates system configurations, kernel settings, and installed services for hardening opportunities ([Documentation](https://cisofy.com/documentation/lynis/) | [GitHub](https://github.com/CISOfy/lynis)).

**Threats & issues it detects:**

- Weak or misconfigured system, kernel (`sysctl`), and authentication settings (PAM, SSH, password policies)
- Vulnerable, outdated, or unnecessary software packages and running services
- Improper file permissions, insecurely mounted filesystems, and missing firewall/logging configurations
- Compliance gaps against security standards (e.g., ISO27001, PCI-DSS, HIPAA) and general hardening opportunities

```bash
# Install on Ubuntu / Debian
sudo apt update && sudo apt install -y lynis

# Install on Arch Linux
sudo pacman -S --needed lynis

# Run a full interactive system audit
sudo lynis audit system

# Run a non-interactive (quick) audit without pausing between sections
sudo lynis audit system --quick

# View the detailed scan log and findings report
sudo cat /var/log/lynis.log
sudo cat /var/log/lynis-report.dat

# View help options, available commands, or open the man page
lynis --help
lynis show options
man lynis
```

### AppArmor

[AppArmor](https://apparmor.net/) is a Mandatory Access Control (MAC) framework for confining processes at the kernel level using path-based security profiles ([Documentation](https://apparmor.net/) | [Arch Wiki](https://wiki.archlinux.org/title/AppArmor)).

**Threats & issues it mitigates:**

- Compromised or exploited applications accessing unauthorized files, directories, or sensitive system resources
- Privilege escalation via restricted Linux capabilities, `ptrace`, or unprivileged user namespaces
- Unauthorized network socket, D-Bus, and inter-process communication (IPC) activity
- Zero-day application flaws by enforcing least-privilege, per-program confinement

```bash
# Ubuntu / Debian (pre-installed and enabled by default, install extra utilities)
sudo apt update && sudo apt install -y apparmor apparmor-utils

# Arch Linux (install userspace tools and enable the service)
sudo pacman -S --needed apparmor
sudo systemctl enable --now apparmor.service
# Note: Add "lsm=landlock,lockdown,yama,integrity,apparmor,bpf" to your kernel boot parameters

# Check AppArmor status and loaded profiles
sudo aa-status

# Set a profile to enforce or complain (audit-only) mode
sudo aa-enforce /etc/apparmor.d/usr.bin.example
sudo aa-complain /etc/apparmor.d/usr.bin.example

# View AppArmor denial logs
sudo journalctl -fx -k --grep=apparmor

# View help options or open the man pages
aa-status --help
man apparmor
man aa-status
```

### SELinux

[SELinux](https://github.com/SELinuxProject/selinux/wiki) (Security-Enhanced Linux) is a Mandatory Access Control (MAC) framework that enforces strict, label-based security policies on processes and files at the kernel level ([Official Wiki](https://github.com/SELinuxProject/selinux/wiki) | [Arch Wiki](https://wiki.archlinux.org/title/SELinux)).

**Threats & issues it mitigates:**

- Lateral movement and privilege escalation by isolating processes into strictly labeled domains
- Unauthorized access to files, ports, and system objects even if a service or user account is compromised
- Tampering with system integrity by separating Discretionary Access Control (DAC) from kernel-enforced security policies
- Exploitation of flawed daemons by confining them to their exact intended Type Enforcement and Role-Based Access Control (RBAC) boundaries

```bash
# Ubuntu / Debian (note: Ubuntu uses AppArmor by default, installing SELinux disables AppArmor)
sudo apt update && sudo apt install -y policycoreutils selinux-basics selinux-policy-default
sudo selinux-activate

# Arch Linux (not officially supported; userspace tools & policies are in the AUR)
# Requires rebuilding core packages with SELinux support and setting the lsm= kernel parameter
# See: https://wiki.archlinux.org/title/SELinux

# Check current SELinux status and mode (Enforcing, Permissive, Disabled)
sestatus
getenforce

# Temporarily switch between Enforcing (1) and Permissive (0) mode
sudo setenforce 1
sudo setenforce 0

# View SELinux contexts on files and running processes
ls -Z
ps -eZ

# View help options or open the man pages
sestatus --help
man selinux
man sestatus
```

### Firejail

[Firejail](https://firejail.wordpress.com/) is an SUID sandboxing tool that isolates untrusted applications (like browsers and PDF viewers) using Linux namespaces, seccomp-bpf filters, and Linux capabilities ([GitHub](https://github.com/netblue30/firejail) | [Arch Wiki](https://wiki.archlinux.org/title/Firejail)).

**Threats & issues it mitigates:**

- Compromised desktop applications (e.g., browsers, PDF readers, media players) reading sensitive user files, passwords, or SSH/GPG keys
- Unauthorized network access or lateral movement by confining processes to private network namespaces or blocking networking entirely
- Privilege escalation and kernel-level exploits via `seccomp-bpf` syscall filtering and dropped Linux capabilities
- Persistent malware modifications to system directories by mounting core paths read-only and isolating `/home` and `/tmp`

```bash
# Install on Ubuntu / Debian (firetools is the optional GUI)
sudo apt update && sudo apt install -y firejail firetools

# Install on Arch Linux (official extra repository; firetools is the optional GUI)
sudo pacman -S --needed firejail firetools

# Run an application inside a Firejail sandbox (uses /etc/firejail/ profiles automatically)
firejail firefox

# Launch the Firetools GUI (app launcher, sandbox manager, and stats)
firetools

# Run an untrusted application with no network access and a private temporary home directory
firejail --net=none --private vlc

# Integrate Firejail with desktop launchers (creates symlinks in /usr/local/bin)
sudo firecfg

# List active sandboxes and monitor them
firejail --list
firemon

# View help options or open the man pages
firejail --help
man firejail
man firejail-profile
man firetools
```

### Fail2ban

[Fail2ban](https://www.fail2ban.org/) is an intrusion prevention framework that monitors log files and automatically bans IP addresses exhibiting brute-force or scanning behavior by updating firewall rules ([GitHub](https://github.com/fail2ban/fail2ban) | [Arch Wiki](https://wiki.archlinux.org/title/Fail2ban)).

**Threats & issues it mitigates:**

- Brute-force login attempts against SSH, FTP, mail servers, and web admin panels
- Automated vulnerability scanning, credential stuffing, and dictionary attacks
- Repeated HTTP errors, bad bots, and abusive traffic targeting web servers (e.g., Nginx, Apache)
- Distributed or persistent reconnaissance by dynamically blocking offending IPs at the firewall level

```bash
# Install on Ubuntu / Debian
sudo apt update && sudo apt install -y fail2ban

# Install on Arch Linux
sudo pacman -S --needed fail2ban

# Enable and start the Fail2ban service
sudo systemctl enable --now fail2ban

# Create a local configuration (never edit jail.conf directly; it gets overwritten on updates)
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

# Check overall status and active jails
sudo fail2ban-client status

# Check status and banned IPs for a specific jail (e.g., sshd)
sudo fail2ban-client status sshd

# List all banned IPs across all jails
sudo fail2ban-client banned

# Unban a specific IP address from a jail
sudo fail2ban-client set sshd unbanip <IP_ADDRESS>

# View help options or open the man pages
fail2ban-client --help
man fail2ban-client
man jail.conf
```

### auditd

[auditd](https://github.com/linux-audit/audit-userspace) is the userspace component of the Linux Auditing System for tracking low-level system calls, file access, and privilege escalation ([Arch Wiki](https://wiki.archlinux.org/title/Audit_framework)).

**Threats & issues it detects:**

- Unauthorized reads, writes, or attribute changes to sensitive files (e.g., `/etc/passwd`, `/etc/shadow`, `/etc/sudoers`)
- Privilege escalation attempts and suspicious `sudo`, `su`, or `execve` system calls
- Anomalous process activity, user logins, and policy or configuration tampering
- Compliance and forensic gaps by maintaining tamper-evident kernel audit trails

```bash
# Install on Ubuntu / Debian
sudo apt update && sudo apt install -y auditd audispd-plugins

# Install on Arch Linux
sudo pacman -S --needed audit

# Enable and start the auditd service
sudo systemctl enable --now auditd

# List currently active audit rules
sudo auditctl -l

# Add a temporary watch rule on /etc/passwd (reads/writes/attribute changes)
sudo auditctl -w /etc/passwd -p rwa -k passwd_changes

# Search audit logs by rule key
sudo ausearch -k passwd_changes

# Generate a summary report of audit events
sudo aureport --summary

# View help options or open the man pages
auditctl --help
man auditd
man auditctl
man ausearch
```

### debsums / rpm -Va

Built-in package integrity checkers (for Debian/Ubuntu and RHEL/Fedora) to verify that installed binaries and system files haven't been altered ([debsums Manpage](https://manpages.ubuntu.com/manpages/noble/man1/debsums.1.html)). _**Note:** On Arch Linux, the built-in equivalent is `pacman -Qkk`._

**Threats & issues it detects:**

- Tampered or trojanized system binaries replaced by rootkits or attackers
- Unauthorized modifications to packaged libraries, scripts, and system files
- Accidental file corruption or unexpected changes to configuration files

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install -y debsums

# Check all installed packages and report only changed files
sudo debsums -c

# Check all files including configuration files
sudo debsums -ca

# RHEL / Fedora (rpm)
# Verify all installed packages (flags differences in size, checksum, permissions, etc.)
# Note: DNF cannot perform this file-integrity check (`dnf check` only checks the RPM database, not files on disk)
sudo rpm -Va

# Reinstall a clean package via DNF if rpm -Va flags a modified file
sudo dnf reinstall <package_name>

# Arch Linux (pacman)
# Verify file properties and checksums for all installed packages
sudo pacman -Qkk

# View help options or open the man pages
debsums --help
man debsums
man rpm
```

### Bubblewrap

Lightweight, unprivileged sandboxing utility that runs applications in isolated environments using kernel namespaces ([GitHub](https://github.com/containers/bubblewrap) | [Arch Wiki](https://wiki.archlinux.org/title/Bubblewrap)).

**Threats & issues it mitigates:**

- Untrusted or compromised applications accessing sensitive user files (such as `~/.ssh`, `~/.gnupg`, or browser profiles)
- Privilege escalation risks associated with SUID sandboxes (Bubblewrap uses unprivileged user namespaces instead of requiring root/SUID)
- Lateral movement or persistence by confining processes to read-only system mounts and isolated `/tmp`, `/proc`, and network namespaces

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install -y bubblewrap

# Arch Linux
sudo pacman -S --needed bubblewrap

# Basic Usage
# Run a shell inside a minimal isolated sandbox (read-only /usr, isolated /tmp and /proc, no network)
bwrap --ro-bind /usr /usr --symlink usr/lib /lib --symlink usr/lib64 /lib64 --symlink usr/bin /bin --proc /proc --dev /dev --tmpfs /tmp --unshare-all --new-session /bin/sh

# View help options or open the man page
bwrap --help
man bwrap
```

## License

MIT - See the [LICENSE](https://github.com/ncklinux/ProtectionStack/blob/main/LICENSE) file in this project for details.

## Disclaimer

This project is currently under development, distributed FREE & WITHOUT ANY WARRANTY. Report any bugs or suggestions as an [issue](https://github.com/ncklinux/ProtectionStack/issues/new).

## Commit Messages

This repository follows the [Conventional Commits](https://www.conventionalcommits.org) specification, the commit message should never exceed 100 characters and must be structured as follows:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

## Note

I will keep and maintain this project as open source forever! [Watch it](https://github.com/ncklinux/ProtectionStack/subscription), give it a :star: and follow me.

## Powered by

<img height="33" style="margin-right: 3px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/unix/unix-original.svg" /><img height="33" style="margin-right: 3px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" /><img height="33" style="margin-right: 3px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" />
