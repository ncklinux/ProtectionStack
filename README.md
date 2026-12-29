# ProtectionStack

A practical guide to building a Linux host protection stack, covering malware scanning, auditing, tuning, and sandboxing.

![Screenshot](./misc/logo/logo.png)

## Motivation

Many GNU/Linux users install UFW and ClamAV and stop there, mistaking a basic firewall and a single signature based scanner for complete security. This false sense of security leaves massive blind spots in system integrity, kernel hardening, and application isolation. True host protection requires defense in depth, layering complementary tools and checking your system from multiple angles rather than relying on a single, standalone solution. Explore a practical, multi security stack across malware scanning, auditing, tuning, and sandboxing, spotlighting both established utilities and powerful tools.

Beyond this foundational stack, more specialized (custom) solutions are available to meet particular needs, including web services, APIs, and desktop applications. These in many cases offer more targeted protection or isolation, but are outside the scope of this guide.

Gufw

## Overview

| Firewall & IPs        | Malware & Rootkits        | Auditing                               | Access Control & Sandboxing | UIs                       |
| :-------------------- | :------------------------ | :------------------------------------- | :-------------------------- | :------------------------ |
| [UFW](#ufw)           | [ClamAV](#clamav)         | [Lynis](#lynis)                        | [AppArmor](#apparmor)       | [ClamUI](#clamui)         |
| [Fail2ban](#fail2ban) | [Kudu](#kudu)             | [auditd](#auditd)                      | [SELinux](#selinux)         | [Gufw](#gufw)             |
|                       | [rkhunter](#rkhunter)     | [debsums / rpm -Va](#debsums--rpm--va) | [Firejail](#firejail)       | [Fail2banUI](#fail2banui) |
|                       | [chkrootkit](#chkrootkit) |                                        | [Bubblewrap](#bubblewrap)   |                           |
|                       |                           |                                        | [Flatseal](#flatseal)       |                           |

## Security Updates

Protect your system against emerging threats by installing updates regularly, ensuring you always receive the latest security fixes and improvements.

```bash
# Arch Linux
sudo pacman -Syu # Always perform a full system upgrade, avoid pacman -Sy by itself.
sudo paccache -r # Optional: requires the pacman-contrib package, keeps recent cached packages.
pacman -Qdtq # Review orphan packages before removing them.

# Ubuntu / Debian
sudo apt update
sudo apt upgrade
sudo apt autoremove
sudo apt clean

# Raspberry Pi OS
sudo apt update
sudo apt full-upgrade
sudo apt autoremove
sudo apt clean

# Fedora / Rocky Linux / RHEL
sudo dnf upgrade
sudo dnf autoremove
sudo dnf clean all

# openSUSE
sudo zypper refresh
sudo zypper update
sudo zypper clean --all
sudo zypper packages --unneeded # Review unneeded packages.

# Slackware
slackpkg update # Run as root (or prefix commands with sudo if configured).
slackpkg install-new
slackpkg upgrade-all
slackpkg clean-system # Review the list carefully, this may identify third-party packages for removal.

# Alpine Linux
sudo apk update
sudo apk upgrade
sudo apk del <package> # Review and remove unneeded packages manually.

# Void Linux
sudo xbps-install -Su
sudo xbps-remove -o # Review and remove orphaned packages.

# NixOS
sudo nix-channel --update
sudo nixos-rebuild switch --upgrade
sudo nix-collect-garbage -d # Optional: remove old generations

# Gentoo
sudo emerge --sync
sudo emerge --ask --verbose --update --deep --newuse @world
sudo emerge --ask --depclean # Review and remove unused dependencies

# FreeBSD
sudo pkg update
sudo pkg upgrade
sudo pkg autoremove
sudo pkg clean -a

# OpenBSD
sudo syspatch
sudo pkg_add -u

# Snap
sudo snap refresh

# Flatpak
flatpak update
flatpak uninstall --unused
```

## Security Databases and Advisories

Use these online databases and resources to look up known vulnerabilities (CVEs), check if a package is affected, understand weakness types, or stay updated on active threats.

### General Vulnerability Databases

- **[CVE (Common Vulnerabilities and Exposures)](https://www.cve.org/)** — Public identifiers and descriptions for known cybersecurity vulnerabilities.
- **[NVD (National Vulnerability Database)](https://nvd.nist.gov/)** — U.S. government repository with detailed CVE analysis, severity scores (CVSS), and affected products.
- **[CISA KEV (Known Exploited Vulnerabilities)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)** — Catalog of vulnerabilities actively being exploited in the wild (useful for prioritizing urgent updates).
- **[OSV.dev (Open Source Vulnerabilities)](https://osv.dev/)** — Vulnerability database focused on Open Source software, with package and version specific data.
- **[GitHub Advisory Database](https://github.com/advisories)** — Security advisories for Open Source repositories and package ecosystems (npm, pip, Go, Rust, etc.).

### Advisories, Frameworks & Weakness Catalogs

- **[CISA Cybersecurity Advisories](https://www.cisa.gov/news-events/cybersecurity-advisories)** — Official alerts and advisories about current threats and vulnerabilities.
- **[MITRE ATT&CK](https://attack.mitre.org/)** — Knowledge base of real world adversary tactics and techniques.
- **[CWE (Common Weakness Enumeration)](https://cwe.mitre.org/)** — Catalog of common software and hardware weakness types.

### Linux Distribution Security Trackers

- **[Ubuntu Security Notices (USN)](https://ubuntu.com/security/notices)** — Official security advisories and CVE status for Ubuntu packages.
- **[Debian Security Tracker](https://security-tracker.debian.org/)** — Tracks CVE status across Debian releases.
- **[Arch Linux Security Tracker](https://security.archlinux.org/)** — Lists known vulnerabilities and patched versions for Arch packages.
- **[Red Hat Security Advisories](https://access.redhat.com/security/security-updates/)** — Security updates and CVE details for RHEL (also relevant for Rocky Linux and Fedora).

### Exploit Databases

- **[Exploit-DB](https://www.exploit-db.com/)** — Archive of public exploits and vulnerable software, maintained by OffSec.

## Tools

### UFW

[UFW](https://launchpad.net/ufw) is a frontend for managing Linux firewall rules through the netfilter framework, controlling incoming, outgoing, and forwarded network traffic.

**Threats & issues it can help mitigate:**

- Unwanted incoming connections by applying default deny policies and specific allow rules
- Unintended exposure of local services, such as SSH or databases, to untrusted networks
- Repeated connection attempts, with rate limiting rules such as `ufw limit`
- Unwanted outbound traffic, when egress filtering rules are configured

![Screenshot](./misc/screenshots/ufw.png)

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

[ClamAV](https://www.clamav.net/) is an Open Source antivirus toolkit that scans files, directories, archives, and emails for malware using signatures and other detection methods ([Official Documentation](https://docs.clamav.net/) | [Arch Wiki](https://wiki.archlinux.org/title/ClamAV)).

**Threats it can help detect:**

- Known viruses, trojans, worms, ransomware, and other malware
- Some malicious scripts, web shells, and phishing content, when covered by its signatures or heuristics
- Microsoft Office macro malware and some mobile malware
- Malware inside supported archives, subject to scan limits and file accessibility

<table>
  <tr>
    <td><img src="./misc/screenshots/clamav_01.png" alt="Screenshot 1"></td>
    <td><img src="./misc/screenshots/clamav_02.png" alt="Screenshot 2"></td>
    <td><img src="./misc/screenshots/clamav_03.png" alt="Screenshot 3"></td>
  </tr>
  <tr>
    <td><img src="./misc/screenshots/clamav_04.png" alt="Screenshot 4"></td>
    <td><img src="./misc/screenshots/clamav_05.png" alt="Screenshot 5"></td>
    <td><img src="./misc/screenshots/clamav_06.png" alt="Screenshot 6"></td>
  </tr>
</table>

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

# We need to edit the ClamAV daemon configuration file
sudo vim /etc/clamav/clamd.conf
# Required: exclude the clamd user to prevent infinite scanning loops
OnAccessExcludeUname clamav
# Required: specify at least one directory to watch (recursively)
OnAccessIncludePath /home
# Save and exit
:wq

# Make sure that the quarantine directory exists so moving detections doesn't fail later
sudo mkdir -p /root/quarantine

# Restart both services and check the status
sudo systemctl restart clamav-daemon
sudo systemctl restart clamav-clamonacc.service
sudo systemctl status clamav-clamonacc.service

# Scan a directory recursively (only show infected files)
sudo clamscan -r -i /path/to/scan

# Or scan faster using the running daemon (multi-threaded)
sudo clamdscan --multiscan --fdpass /path/to/scan

# Access documentation and help for further configuration
man clamscan
clamscan -h
```

### Kudu

[Kudu](https://usekudu.com/) is an Open Source, cross platform and system maintenance tool that includes malware scanning, privacy and security settings ([GitHub](https://github.com/AdventDevInc/kudu) | [Documentation](https://usekudu.com/docs)).

**Issues it can help identify:**

- Potential malware indicators, including patterns matched by available YARA rules and file heuristics
- Suspicious startup or persistence entries and other system integrity changes
- Some privacy and security misconfigurations through its settings review; available checks vary by operating system

![Screenshot](./misc/screenshots/kudu_09.png)

<table>
  <tr>
    <td><img src="./misc/screenshots/kudu_01.png" alt="Screenshot 1"></td>
    <td><img src="./misc/screenshots/kudu_02.png" alt="Screenshot 2"></td>
    <td><img src="./misc/screenshots/kudu_03.png" alt="Screenshot 3"></td>
    <td><img src="./misc/screenshots/kudu_04.png" alt="Screenshot 3"></td>
    <td><img src="./misc/screenshots/kudu_05.png" alt="Screenshot 3"></td>
  </tr>
  <tr>
    <td><img src="./misc/screenshots/kudu_06.png" alt="Screenshot 4"></td>
    <td><img src="./misc/screenshots/kudu_07.png" alt="Screenshot 5"></td>
    <td><img src="./misc/screenshots/kudu_08.png" alt="Screenshot 6"></td>
    <td><img src="./misc/screenshots/kudu_09.png" alt="Screenshot 6"></td>
    <td><img src="./misc/screenshots/kudu_10.png" alt="Screenshot 6"></td>
  </tr>
</table>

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

[rkhunter (Rootkit Hunter)](https://rkhunter.sourceforge.net/) is an open source security scanner for Unix-like systems that checks for signs of rootkits, backdoors, and other suspicious system changes ([Official Site](https://rkhunter.sourceforge.net/) | [Arch Wiki](https://wiki.archlinux.org/title/Rkhunter)).

**Issues it can help detect:**

- Indicators of known rootkits, backdoors, sniffers, and some exploits
- Changes to important files compared with a stored baseline, using a configured hash function and other file properties
- Suspicious strings in kernel modules, hidden files in system directories, and executables with unusual permissions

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

[chkrootkit](http://www.chkrootkit.org/) is a lightweight, shell based tool that checks a system for signs of known rootkits and related compromises ([FAQ](http://www.chkrootkit.org/faq/)).

**Issues it can help detect:**

- Signs of known rootkits, worms, and Loadable Kernel Module (LKM) trojans
- Known rootkit indicators in system binaries, its optional expert mode can display suspicious strings for manual review
- Network interfaces in promiscuous mode, which may warrant investigation
- Possible deletions from login records such as `lastlog`, `wtmp`, and `utmp`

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

[Lynis](https://cisofy.com/lynis/) is an Open Source security auditing tool for Unix-like systems. It evaluates system configuration, kernel settings, and installed services, and provides hardening recommendations ([Documentation](https://cisofy.com/documentation/lynis/) | [GitHub](https://github.com/CISOfy/lynis)).

**Issues it can help identify:**

- Weak or misconfigured system, kernel (`sysctl`), and authentication settings, such as PAM, SSH, and password policies
- Vulnerable or outdated packages, where supported by the system’s package tools, and potentially unnecessary services
- Insecure file permissions or filesystem mounts, and missing or weak firewall and logging configurations
- Potential gaps against selected compliance requirements, such as PCI DSS or HIPAA, and other hardening opportunities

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

[AppArmor](https://apparmor.net/) is a Mandatory Access Control (MAC) framework that confines processes at the kernel level using security profiles, primarily based on file paths ([Documentation](https://apparmor.net/) | [Arch Wiki](https://wiki.archlinux.org/title/AppArmor)).

**Risks it can help reduce, depending on the active profile:**

- Access by compromised or exploited applications to files, directories, and other system resources beyond those permitted by the profile
- Some privilege escalation paths by restricting Linux capabilities, `ptrace`, and, where supported and configured, unprivileged user namespaces
- Unauthorized network, D-Bus, and other IPC activity
- The impact of application flaws by limiting the actions and resources available to confined programs

![Screenshot](./misc/screenshots/apparmor.png)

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

[SELinux](https://github.com/SELinuxProject/selinux/wiki) (Security-Enhanced Linux) is a Mandatory Access Control (MAC) system that enforces policy driven access controls on processes and system objects using security labels ([Official Wiki](https://github.com/SELinuxProject/selinux/wiki) | [Arch Wiki](https://wiki.archlinux.org/title/SELinux)).

**Threats & issues it can help mitigate, depending on policy:**

- Unauthorized access to files, ports, and other system objects, including after a confined service or account is compromised
- Some privilege escalation and lateral movement by restricting what processes in a confined domain can access or do
- Damage from exploited daemons by limiting their permitted actions through policy, primarily Type Enforcement (TE)
- Unauthorized changes to protected files and system resources, through access controls enforced in addition to standard DAC permissions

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

[Firejail](https://firejail.wordpress.com/) is an SUID sandboxing tool that isolates untrusted applications (like browsers and PDF viewers) using Linux namespaces, seccomp filters, and Linux capabilities ([GitHub](https://github.com/netblue30/firejail) | [Arch Wiki](https://wiki.archlinux.org/title/Firejail)).

**Threats & issues it mitigates:**

- Compromised desktop applications (e.g. browsers, PDF readers, media players) accessing sensitive user files, passwords, or SSH/GPG keys
- Unauthorized network access or lateral movement, which Firejail can limit through network isolation or by disabling networking
- Seccomp syscall filtering and dropped Linux capabilities can reduce the risk of privilege escalation and kernel exploits
- Firejail can limit malware’s ability to modify system directories by mounting them without write access and, when configured, restricting access to `/home` and `/tmp`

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

[Fail2ban](https://www.fail2ban.org/) is an intrusion prevention framework that monitors log files and can ban IPs when their activity matches configured filters, typically by updating firewall rules ([GitHub](https://github.com/fail2ban/fail2ban) | [Arch Wiki](https://wiki.archlinux.org/title/Fail2ban)).

**Threats & issues it can help mitigate:**

- Repeated brute force login attempts against services such as SSH, FTP, Mail Servers, and Web Admin Panels
- Vulnerability scanning, credential stuffing, and dictionary attacks that are recorded in logs and match configured filters
- Repeated HTTP errors, bad bots, and abusive traffic targeting web servers such as Nginx and Apache, when the relevant filters are configured
- Further connections from IP addresses identified by those filters, helping limit repeated activity from those addresses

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
fail2ban-client -h
man fail2ban-client
man jail.conf
```

### Fail2banUI

[Fail2banUI](https://github.com/swissmakers/fail2ban-ui) is a lightweight web interface for monitoring Fail2ban jails, viewing active bans, and managing IP addresses ([GitHub](https://github.com/swissmakers/fail2ban-ui) | [Docker Hub](https://hub.docker.com/r/swissmakers/fail2ban-ui)).

**Key features & use cases:**

- Monitoring active Fail2ban jails and banned IP addresses from a clean dashboard
- Unbanning IP addresses quickly when legitimate users or services get locked out
- Viewing and adjusting jail settings without manually editing configuration files over SSH
- Managing a local Fail2ban instance or multiple remote servers from one place

<table>
  <tr>
    <td><img src="./misc/screenshots/fail2banui_01.png"></td>
    <td><img src="./misc/screenshots/fail2banui_02.png"></td>
    <td><img src="./misc/screenshots/fail2banui_03.png"></td>
    <td><img src="./misc/screenshots/fail2banui_04.png"></td>
  </tr>
  <tr>
    <td><img src="./misc/screenshots/fail2banui_05.png"></td>
    <td><img src="./misc/screenshots/fail2banui_06.png"></td>
    <td><img src="./misc/screenshots/fail2banui_07.png"></td>
    <td><img src="./misc/screenshots/fail2banui_08.png"></td>
  </tr>
</table>

```bash
# Run Fail2ban UI using Docker
sudo docker run -d --name fail2ban-ui --restart unless-stopped --network=host -v /opt/fail2ban-ui:/config -v /etc/fail2ban:/etc/fail2ban -v /var/run/fail2ban:/var/run/fail2ban -v /var/log:/var/log:ro swissmakers/fail2ban-ui:latest

# Or deploy using Docker Compose (save as docker-compose.yml first)
cat << 'EOF' > docker-compose.yml
services:
  fail2ban-ui:
    image: swissmakers/fail2ban-ui:latest
    container_name: fail2ban-ui
    restart: unless-stopped
    network_mode: host
    volumes:
      - /opt/fail2ban-ui:/config
      - /etc/fail2ban:/etc/fail2ban
      - /var/run/fail2ban:/var/run/fail2ban
      - /var/log:/var/log:ro
EOF

# Or use Vim and paste the above docker-compose.yml content
cd ~/Downloads
vim docker-compose.yml

# Run it in the background
sudo docker compose up -d

# Check container logs
sudo docker logs -f fail2ban-ui

# Access securely from your local machine via an SSH tunnel (recommended for remote servers and VMs)
ssh -L 8080:localhost:8080 <USER>@<VM_IP>

# Open in your browser (use http://<VM_IP>:8080 instead if accessing directly on a local network or VPN)
# http://localhost:8080
```

### auditd

[auditd](https://github.com/linux-audit/audit-userspace) is the userspace daemon for the Linux Auditing System. It takes audit records generated by the kernel and writes them to disk, capturing whatever events the audit rules are configured to watch ([Arch Wiki](https://wiki.archlinux.org/title/Audit_framework)).

**Activity it can help monitor:**

- Reads, writes, and attribute changes to sensitive files like `/etc/passwd`, `/etc/shadow`, and `/etc/sudoers`
- System calls and commands tied to privilege changes, such as `sudo`, `su`, or `execve`
- Process execution, user logins, and modifications to critical system configurations
- Detailed audit trails that support compliance reviews and incident investigations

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

Package verification tools for Debian/Ubuntu and RHEL/Fedora/Rocky that compare installed package files with recorded checksums or metadata to identify unexpected changes ([debsums Manpage](https://manpages.ubuntu.com/manpages/noble/man1/debsums.1.html)). _**Note:** On Arch Linux, `pacman -Qkk` can check installed package files against local package metadata._

**Changes they can help identify:**

- Unexpected changes to packaged system binaries or libraries
- Modifications to packaged scripts and other system files
- File corruption or differences in configuration files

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

A lightweight sandboxing tool that uses Linux namespaces to create an isolated environment for applications. It commonly runs using unprivileged user namespaces, without requiring root or a SUID binary ([GitHub](https://github.com/containers/bubblewrap) | [Arch Wiki](https://wiki.archlinux.org/title/Bubblewrap)).

**Risks it can help reduce, depending on configuration:**

- Access by untrusted or compromised applications to sensitive files, such as `~/.ssh`, `~/.gnupg`, or browser profiles
- Exposure of host files and system paths by limiting which directories are visible or writable inside the sandbox
- Network access, when the application is placed in an isolated network namespace
- Changes to host files, when writable paths are restricted and system mounts are mounted without write access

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

### Flatseal

A graphical tool for viewing and changing Flatpak application permissions ([GitHub](https://github.com/tchx84/flatseal) | [Flathub](https://flathub.org/apps/com.github.tchx84.Flatseal) | [Documentation](https://github.com/tchx84/Flatseal/blob/master/DOCUMENTATION.md)).

**Risks it can help reduce, depending on the permissions you change:**

- Unnecessary access to your home directory, host files, or sensitive folders such as `~/.ssh` and `~/.gnupg`
- Unneeded network or device access, such as webcam and microphone access
- Excessive access to D-Bus services and other application communication channels

<table>
  <tr>
    <td><img src="./misc/screenshots/flatseal_01.png"></td>
    <td><img src="./misc/screenshots/flatseal_02.png"></td>
    <td><img src="./misc/screenshots/flatseal_03.png"></td>
  </tr>
  <tr>
    <td><img src="./misc/screenshots/flatseal_04.png"></td>
    <td><img src="./misc/screenshots/flatseal_05.png"></td>
    <td><img src="./misc/screenshots/flatseal_06.png"></td>
  </tr>
</table>

```bash
# Install via Flathub
flatpak install flathub com.github.tchx84.Flatseal

# Launch Flatseal
flatpak run com.github.tchx84.Flatseal
```

### ClamUI

[ClamUI](https://clamui.com/) is an Open Source, native Linux desktop interface for the ClamAV antivirus engine ([GitHub](https://github.com/linx-systems/clamui)). It wraps your host ClamAV installation in a graphical UI without bundling its own engine or virus definitions ([Flathub](https://flathub.org/de/apps/io.github.linx_systems.ClamUI)).

**Issues it can help detect and manage:**

- Viruses, trojans, and other malware in files and directories using saved scan profiles (quick scan, full system, or custom targets)
- Suspicious files isolated in a hash verified quarantine, with optional manual VirusTotal lookups for extra analysis
- Host security gaps via integrated system security audits (checking ClamAV health, firewall status, MAC enforcement, SSH hardening, and more)
- Ongoing threats through scheduled scans, optional live scanning, and file manager integration

<table>
  <tr>
    <td><img src="./misc/screenshots/clamui_01.png"></td>
    <td><img src="./misc/screenshots/clamui_02.png"></td>
    <td><img src="./misc/screenshots/clamui_03.png"></td>
    <td><img src="./misc/screenshots/clamui_04.png"></td>
  </tr>
  <tr>
    <td><img src="./misc/screenshots/clamui_05.png"></td>
    <td><img src="./misc/screenshots/clamui_06.png"></td>
    <td><img src="./misc/screenshots/clamui_07.png"></td>
    <td><img src="./misc/screenshots/clamui_08.png"></td>
  </tr>
</table>

```bash
# Install Flatpak
sudo apt install flatpak

# Add the Flathub repository (if not already configured)
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo

# Install ClamUI via Flatpak
flatpak install flathub io.github.linx_systems.ClamUI

# Run ClamUI
flatpak run io.github.linx_systems.ClamUI

# Optional: grant Flatpak access to an additional directory for scanning
flatpak override --filesystem=/path/to/directory io.github.linx_systems.ClamUI

# Update ClamUI
flatpak update io.github.linx_systems.ClamUI
```

### Gufw

[Gufw](https://costales.github.io/projects/gufw/) is a lightweight GTK graphical frontend for UFW (Uncomplicated Firewall) ([GitHub](https://github.com/costales/gufw), [Arch Linux](https://archlinux.org/packages/extra/any/gufw/)). Written in Python, it manages local UFW policies over Netfilter (`nftables` or `iptables`) without needing to write raw firewall rules from the terminal.

**Issues it can help detect and manage:**

- Exposed local ports and unsolicited inbound traffic through default deny incoming and allow outgoing policies
- Different network trust levels using switchable firewall profiles (Home, Office, and Public)
- Service and port access control via preconfigured application rules, custom port ranges, IP filtering, and rate limiting
- Active listening sockets and open network connections shown directly in the built in listening report and event log

<table>
  <tr>
    <td><img src="./misc/screenshots/gufw_01.png"></td>
    <td><img src="./misc/screenshots/gufw_02.png"></td>
    <td><img src="./misc/screenshots/gufw_03.png"></td>
  </tr>
</table>

```bash
# Install on Debian / Ubuntu (UFW is pulled in as a dependency)
sudo apt update && sudo apt install gufw

# Install on Arch Linux (UFW is pulled in as a dependency)
sudo pacman -S gufw

# Enable and start the UFW service on Arch Linux
sudo systemctl enable --now ufw.service

# Optional: allow SSH before turning the firewall on if managing a remote host
sudo ufw allow OpenSSH

# Enable UFW and verify active rules
sudo ufw enable
sudo ufw status verbose

# Launch Gufw
gufw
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

I will keep and maintain this guide forever! [Watch it](https://github.com/ncklinux/ProtectionStack/subscription), give it a :star: and follow me.

## Powered by

<img height="33" style="margin-right: 3px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/unix/unix-original.svg" /><img height="33" style="margin-right: 3px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" /><img height="33" style="margin-right: 3px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" />
