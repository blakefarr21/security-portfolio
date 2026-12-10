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
