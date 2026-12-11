# ProtectionStack

A practical guide to building a Linux host protection stack, covering malware scanning, auditing, tuning, and sandboxing.

## Motivation

Too many GNU/Linux users install UFW and ClamAV and stop there, mistaking a basic firewall and a single signature-based scanner for complete security. This false sense of security leaves massive blind spots in system integrity, kernel hardening, and application isolation. True host protection requires defense in depth, layering complementary tools and cross-checking your system from multiple angles rather than relying on a single, standalone solution. This guide was created to bridge that gap by walking through a practical, multi-tool security stack across malware scanning, auditing, tuning, and sandboxing, spotlighting both established utilities and powerful tools that most users and admins never use.

## Tools

### UFW

[UFW](https://launchpad.net/ufw) is a frontend for managing Linux firewall rules (`iptables`/`nftables`) to control incoming and outgoing network traffic.

```bash
# Install on Ubuntu/Debian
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
