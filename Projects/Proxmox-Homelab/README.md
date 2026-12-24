# Proxmox Homelab

I built a Proxmox host on a Dell OptiPlex Micro 7010 with 32 GB of RAM and a 512 GB NVMe SSD. I set it up to run virtual machines and containers I can manage from my laptop.

## Installation and updates

- Checked Intel virtualization and VT-d in BIOS. Booted the Proxmox installer from USB and verified the target SSD by its model and capacity before installing Proxmox VE 9.3 with ext4.
- After the first update check failed, found that the Enterprise repositories were enabled without a subscription. Disabled the Proxmox and Ceph Enterprise sources, enabled the Proxmox No-Subscription source, and kept the Debian sources enabled.
- Confirmed the package refresh succeeded, installed the updates, and rebooted. Checked host uptime, the running kernel, and dashboard access after reboot.

## Networking and remote access

- Set a static LAN address on the host. The address fell inside the router’s DHCP range, so I reserved it for the Dell to prevent a second device from receiving it.
- Installed Tailscale on Proxmox and my Windows laptop. Kept the host’s existing DNS settings and left port forwarding empty.
- Switched my laptop to a cellular hotspot and signed into the Proxmox dashboard using the Dell’s Tailscale address. This verified browser access away from my home network.

## SSH login from WSL

I verified the SSH service was active on Proxmox, created a non-root Linux account, and added the public half of a passphrase-protected Ed25519 key to that account’s `authorized_keys`. The private key stayed in WSL on my laptop.

From WSL, I connected with this command using my Linux username and the Dell’s Tailscale address:

I compared the host key fingerprint saved in WSL against the one printed by the Proxmox browser shell, and they matched. This confirmed I was connecting to my own Dell and not an impostor.

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/pve_ed25519 <linux-user>@<tailscale-ip>
```

The `-i` flag selects the private key file. `IdentitiesOnly=yes` limits the keys SSH offers to those configured for the connection. After entering the key’s passphrase, I saw the Proxmox host’s Linux login banner.

Guest deployment, snapshot rollback, and backup restoration are still ahead.

## Security Monitoring VM

Created a dedicated Ubuntu Server VM to host a future Wazuh security monitoring deployment.

### Virtual machine configuration

- Ubuntu Server 24.04.5 LTS
- VM ID: 100
- Hostname: wazuh
- 4 virtual CPUs
- 8 GiB RAM
- 80 GiB thin-provisioned virtual disk
- ext4 filesystem
- VirtIO network adapter connected through vmbr0

### System administration

- Downloaded the Ubuntu installation ISO directly through Proxmox.
- Installed Ubuntu Server remotely using the Proxmox console.
- Applied system updates and rebooted the VM.
- Installed and verified the QEMU guest agent.
- Confirmed guest network information was visible in the Proxmox dashboard.
- Verified OpenSSH socket activation and TCP port 22 using systemctl and ss.

### Remote access and security hardening

- Installed Tailscale inside the VM for private remote administration.
- Generated a dedicated, passphrase-protected Ed25519 SSH key pair.
- Verified the server's SSH host fingerprint before accepting the connection.
- Configured and successfully tested public key authentication.
- Disabled SSH password authentication and direct root login.
- Validated the SSH configuration before reloading the service.
- Configured UFW to deny incoming traffic by default, allow outgoing traffic, and explicitly permit SSH through the Tailscale interface.
- Verified successful remote SSH access after applying the security settings.
- Enabled automatic VM startup in Proxmox.

The VM is operational and prepared for the upcoming Wazuh installation. Persistent LAN addressing, additional firewall verification, and centralized security monitoring remain planned tasks.
## Applications VM

Created a dedicated Ubuntu Server VM for future Docker and Nextcloud deployments.

### Virtual machine configuration

- Ubuntu Server 24.04.5 LTS
- VM ID: 101
- Hostname: apps
- 4 virtual CPUs
- 8 GiB RAM
- 80 GiB thin-provisioned virtual disk
- ext4 filesystem
- VirtIO network adapter connected through vmbr0

### System administration and security

- Reused the existing Ubuntu installation ISO.
- Installed and verified the QEMU guest agent.
- Verified SSH socket activation and listening ports using systemctl, ss and grep.
- Configured Tailscale for private remote administration.
- Generated a dedicated Ed25519 SSH key pair and retrieved the server's host fingerprint.
- Transferred the public key using ssh-copy-id and inspected the authorized_keys file.
- Disabled password authentication, keyboard-interactive authentication and direct root SSH login.
- Validated and reloaded the SSH configuration.
- Configured UFW with default incoming denial, outgoing allowance and an explicit SSH rule for the Tailscale interface.
- Verified remote SSH access after applying security configurations.
- Enabled automatic VM startup.

The base operating system is operational and prepared for future application deployments.

## Downloads VM Deployment

Deployed and configured a dedicated Ubuntu Server virtual machine to support future qBittorrent and Proton VPN deployments.

### Virtual Machine Configuration

- **VM ID:** 102
- **Hostname:** downloads
- **Operating System:** Ubuntu Server 24.04.5 LTS
- **CPU:** 2 vCPUs
- **Memory:** 4 GiB RAM
- **Storage:** 32 GiB thin-provisioned virtual disk on local-lvm
- **Filesystem:** ext4 without guest LVM
- **Networking:** VirtIO network adapter connected to vmbr0
- **Startup:** Automatic VM startup enabled

### Linux System Administration

- Installed Ubuntu Server using the existing installation ISO.
- Configured the virtual disk with an ext4 root filesystem.
- Removed the installation ISO and verified successful boot.
- Updated system packages using APT.
- Installed and verified the QEMU guest agent.
- Identified the network interface, DHCP address and default gateway using `ip addr` and `ip route`.
- Verified SSH socket activation and TCP port 22 using `systemctl`, `ss` and `grep`.

### Secure Remote Access

- Installed and configured Tailscale for private remote administration without public SSH port forwarding.
- Generated a dedicated, passphrase-protected Ed25519 SSH key pair on the administration laptop.
- Retrieved and verified the server's SSH host key fingerprint.
- Transferred the public key using `ssh-copy-id`.
- Successfully authenticated using the dedicated SSH private key.
- Disabled direct root SSH login, password authentication and keyboard-interactive authentication.
- Validated SSH configuration syntax using `sshd -t`.
- Reloaded SSH and verified effective settings using `sshd -T`.
- Confirmed SSH key authentication remained functional after hardening.

### Firewall Configuration

- Enabled UFW with default incoming denial and outgoing allowance.
- Removed a broad SSH allow rule and configured an interface-specific rule permitting TCP port 22 on `tailscale0`.
- Verified active firewall rules for IPv4 and IPv6.
- Successfully tested remote SSH connectivity after enabling UFW.

### Current Status

The Downloads VM's base operating system, remote access and initial security configuration are complete.

**Future work:**
- Configure dedicated download and media storage.
- Deploy qBittorrent with Proton VPN.
- Verify VPN isolation and traffic routing.
- Review Tailscale access policies and additional firewall restrictions.
- Configure backups and test recovery.

## Jellyfin LXC Container

Created an unprivileged Ubuntu Linux container within Proxmox to support a future Jellyfin media server deployment.

### Container Configuration

- Container ID: 103
- Hostname: jellyfin
- Operating System: Ubuntu 24.04 LTS
- CPU: 2 cores
- Memory: 2 GiB
- Swap: 512 MiB
- Root filesystem: 20 GiB on local-lvm
- Network: eth0 connected through vmbr0
- IPv4: DHCP
- Unprivileged container enabled

### Linux Administration

- Downloaded and deployed an Ubuntu LXC template.
- Verified container startup and console access.
- Identified the assigned IPv4 address, default gateway and network interface using `ip addr` and `ip route`.
- Verified connectivity to the home router and internet using `ping`.
- Created a non-root administrator account.
- Configured sudo group membership and verified administrative access.
- Configured automatic container startup.

### Current Status

The Jellyfin container's base environment is operational.

**Remaining work:**
- Configure shared media storage.
- Install and configure Jellyfin.
- Review container permissions and security.
- Configure backups and verify recovery.

## Downloads VM: Persistent Media Storage

- Added a dedicated 80 GiB thin-provisioned SCSI virtual disk to the Ubuntu Server Downloads VM (VM 102) using Proxmox `local-lvm`, separate from its 32 GiB operating-system disk.
- Used `lsblk` and filesystem inspection to distinguish the Ubuntu system disk from the additional virtual disk before making storage changes.
- Created an ext4 filesystem on the new media disk, assigned the label `media`, and mounted it at `/srv/media`.
- Used `df`, `lsblk -f`, and `findmnt` to verify filesystem capacity, device identification and the active mount.
- Configured persistent mounting by filesystem UUID in `/etc/fstab`, preserving a backup of the original configuration.
- Validated the mount configuration with `findmnt --verify --verbose`, reloaded systemd, and rebooted the VM to confirm the media disk mounted automatically.
- Successfully completed a compressed ZSTD snapshot backup of the unprivileged Jellyfin LXC container (CT 103) to local Proxmox storage; the backup task reported `TASK OK`.

**Status:** The Downloads VM's separate media disk is prepared and automatically mounted. File sharing with the Jellyfin container, application installations, off-host backups, and restore testing are planned but have not yet been completed.

## Proxmox Media Sharing, Recovery Testing, and SSH Hardening

- Integrated the Ubuntu Server Downloads VM and unprivileged Jellyfin LXC container using an NFSv4.2 read-only media share.
- Configured restricted NFS exports, source-specific UFW rules, and persistent systemd automounting for shared media access.
- Configured Proxmox startup ordering to start the Downloads VM before the Jellyfin container.
- Verified NFS connectivity and read-only access across the Downloads VM, Proxmox host, and Jellyfin container.
- Created and restored a compressed Jellyfin LXC backup into an isolated temporary container, validating account restoration and system functionality.
- Hardened Proxmox SSH authentication by disabling direct root login and password-based authentication while preserving Ed25519 key access.
- Reviewed Proxmox firewall configuration and identified remaining host firewall hardening requirements.

**Status:** NFS media sharing, remote administration, SSH hardening, and LXC backup restoration testing are complete. Scheduled backups, Proxmox firewall configuration, and full host reboot verification remain pending.

## Scheduled Backups, Firewall Hardening, and Recovery Verification

- Configured a weekly Proxmox backup job for all three Ubuntu VMs (100–102) and the Jellyfin LXC container (103).
- Used ZSTD compression, Snapshot mode, and a Sunday 3 AM schedule with retention limited to the latest backup per guest.
- Verified successful backup completion and confirmed all four archives were stored on `local` storage.
- Configured Proxmox firewall rules to permit dashboard access from the home LAN and SSH/dashboard access through Tailscale.
- Enabled the Datacenter firewall and verified that local dashboard access and SSH authentication remained functional.
- Rebooted the Proxmox host to test recovery and automatic guest startup.
- Verified all three Ubuntu VMs and the Jellyfin container returned to a running state.
- Confirmed Tailscale SSH connectivity and persistent NFS media access inside the Jellyfin container after reboot.

**Status:** Core Proxmox infrastructure, remote administration, media sharing, backup scheduling, firewall hardening, and host reboot verification are complete. Future improvements include off-device backup storage and additional recovery testing.
