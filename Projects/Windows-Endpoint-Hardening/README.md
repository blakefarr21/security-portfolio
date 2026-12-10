# Windows Endpoint Hardening

I reviewed and hardened my Windows desktop and laptop before using them to manage my homelab. I focused on disk encryption, endpoint protection, firewall rules, and Windows Security logging.

## What I configured and verified

- **BitLocker and Secure Boot.** Verified 100% encryption and **Protection On** on both systems. Confirmed Secure Boot on both, checked the laptop’s TPM, and verified that the desktop used a TPM key protector.
- **Microsoft Defender.** Verified real-time protection and Controlled Folder Access on the desktop. Checked Defender’s exclusion list and found no entries.
- **Windows Defender Firewall.** Verified that the desktop’s Domain, Private, and Public profiles were enabled. Reviewed enabled inbound allow rules to identify application and service exceptions.
- **Updates and system review.** Checked Windows Update and reviewed startup apps and running services on the desktop.

## Windows Security logging

- Configured auditing for process creation, security system extensions such as service installations, and firewall rule changes on both systems.
- Verified both successful and failed logon auditing on the desktop and configured its Security log to hold up to 128 MB. The log is under **Event Viewer → Windows Logs → Security**.

Reviewing the firewall rules established which inbound connections the policy allows. Checking actual network reachability requires testing listening services from another device. Event generation and forwarding to Wazuh are part of the separate monitoring setup.
