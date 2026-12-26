# Wazuh Security Monitoring Homelab

## Project Overview

Deploying a centralized security monitoring environment using Wazuh to collect, analyze, and investigate security events across my personal Proxmox homelab and Windows endpoints.

The goal is to gain practical experience with SIEM administration, endpoint monitoring, threat detection, vulnerability assessment, and incident investigation.

## Infrastructure

- **Hypervisor:** Proxmox VE 9.3.1
- **Security Server:** Ubuntu Server 24.04.5 LTS (VM 100)
- **Allocated Resources:** 4 vCPUs, 8 GiB RAM, 80 GiB storage
- **SIEM Platform:** Wazuh 5.0.0
- **Remote Access:** Tailscale and SSH key authentication

## Wazuh Deployment

- Updated and rebooted the dedicated Ubuntu security server.
- Installed the Wazuh manager, indexer, and dashboard using the official all-in-one installation assistant.
- Verified all three Wazuh services were active.
- Configured UFW to permit HTTPS dashboard access and agent communication through the Tailscale interface.
- Successfully accessed the Wazuh dashboard remotely over the private Tailscale network.
- Secured administrator credentials using a password manager.

## Initial Agent Deployment

Deployed the first Wazuh agent to the dedicated Ubuntu Downloads VM (VM 102).

- Generated an enrollment token through the Wazuh dashboard.
- Installed Wazuh Agent 5.0.0 using the generated deployment instructions.
- Enabled and started the agent using systemd.
- Verified the endpoint appeared as **Active** in the Wazuh dashboard.
- Confirmed collection of system inventory information, including operating system, CPU, memory, and hostname.
- Verified that vulnerability detection, configuration assessment, and security classification information were populating in the dashboard.

## Current Status

**Wazuh server operational. First Linux endpoint successfully enrolled and reporting security telemetry.**

## Upcoming Work

- Deploy agents to additional Linux and Windows systems.
- Configure Sysmon and Windows Event Log collection.
- Integrate Proxmox host logging.
- Configure file integrity monitoring.
- Investigate vulnerability findings and security alerts.
- Generate controlled security events and test custom detection rules.
- Document security investigations and remediation procedures.

## Endpoint Monitoring Progress

Deployed Wazuh 5.0.0 agents across the homelab and Windows laptop.

### Active Agents

- Agent 001: Downloads VM (Ubuntu Server 24.04)
- Agent 002: Apps VM (Ubuntu Server 24.04)
- Agent 003: Wazuh Server (Ubuntu Server 24.04)
- Agent 004: Windows Laptop (Windows 11 Pro)

### Implementation

- Configured agent enrollment using certificate verification.
- Established private agent communication over Tailscale.
- Verified all four agents report Active in the Wazuh dashboard.
- Confirmed the Apps VM agent automatically restarted after a system reboot.
- Installed and verified the Windows agent service.
- Revoked an exposed enrollment token after successful registration.

### Next Steps

- Configure Sysmon and Windows security event collection.
- Deploy the agent to the Windows desktop.
- Configure Jellyfin container and Proxmox host monitoring.
- Implement file integrity monitoring and test security detections.
- Investigate vulnerability findings and document alerts.
