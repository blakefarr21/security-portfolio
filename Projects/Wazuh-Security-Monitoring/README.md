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

## Endpoint Monitoring and Security Assessments

Expanded the Wazuh 5.0.0 deployment to monitor my Windows and Linux systems, validate security event collection, and investigate configuration and vulnerability findings.

### Wazuh Agent Deployment

Installed and verified five Wazuh agents across the homelab:

- **Agent 001 – Downloads:** Ubuntu Server VM used for future media downloads and VPN-isolated applications.
- **Agent 002 – Apps:** Ubuntu Server VM prepared for Docker and self-hosted applications.
- **Agent 003 – Wazuh:** Local agent monitoring the Wazuh security server itself.
- **Agent 004 – Laptop:** Windows 11 endpoint collecting operating system security events and Sysmon telemetry.
- **Agent 005 – Desktop:** Windows endpoint enrolled for centralized monitoring.

Verified that all five agents appeared as Active in the Wazuh dashboard. Confirmed the Windows agent service was running and validated private connectivity to the Wazuh server over Tailscale.

Resolved a Windows desktop connectivity issue before successfully enrolling the endpoint. Revoked the temporary enrollment tokens after registration.

### Windows Event Monitoring with Sysmon

Installed and configured Microsoft Sysmon on my Windows laptop to collect additional endpoint activity beyond the standard Windows event logs.

Verified that Sysmon was running and that process-creation telemetry was being forwarded to Wazuh.

To test the collection pipeline, I executed `whoami.exe` on the laptop and searched for the resulting process-creation event in Wazuh Discover.

The event appeared in the dashboard, confirming that the Windows endpoint was successfully forwarding Sysmon telemetry to the Wazuh platform.

I also verified collection of **Windows Security Event ID 4624**, which records successful logon activity. The dashboard displayed successful logon events from the monitored laptop.

These tests confirmed that Windows Security and Sysmon events were reaching Wazuh. Custom detection rules and complete alert investigations remain separate tasks.

### Linux Vulnerability Assessment and Kernel Updates

Reviewed vulnerability detection results for the Downloads Ubuntu Server VM through the Wazuh dashboard.

The vulnerability summary reported 49 Critical findings. Rather than treating the summary as proof of 49 independently exploitable vulnerabilities, I began investigating the underlying results.

Checked the installed and running Ubuntu kernel versions and applied available system updates.

- Previous running kernel: `6.8.0-155`
- Updated running kernel: `6.8.0-163-generic`

Rebooted the Downloads VM and confirmed that the updated kernel was running.

Verified that the Wazuh agent remained operational after the system update and reboot.

The older kernel package remained installed, and the outstanding Wazuh vulnerability findings still required reconciliation. I did not consider the findings remediated solely because the running kernel had changed.

### CIS Benchmark Assessment and SSH Configuration Hardening

Used Wazuh Configuration Assessment to investigate a failed security configuration check on the Downloads VM.

**Assessment details:**

- Benchmark: CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0
- Check ID: `35640`
- Security control: SSH configuration-file permissions
- Initial result: Failed
- Final result: **Passed**

Investigated the permissions and ownership of the OpenSSH server configuration files.

Found that the main SSH configuration and a hardening configuration file required more restrictive permissions.

Used Linux file-inspection and permission-management commands to validate and correct the configurations.

The final verified permissions were:

```text
600 root:root /etc/ssh/sshd_config
600 root:root /etc/ssh/sshd_config.d/00-hardening.conf
600 root:root /etc/ssh/sshd_config.d/50-cloud-init.conf
```

The `600` permission setting restricts file access to the owner, while `root:root` confirms root ownership.

After applying the corrections, restarted the Wazuh agent and examined its local logs in `/var/ossec/logs/ossec.log`.

Confirmed that the Security Configuration Assessment (SCA) module completed another scan.

Returned to Wazuh Configuration Assessment, selected the Downloads endpoint, and filtered the results for check ID `35640`.

**The previously failed check now reported Passed.**

This verified the remediation through the security monitoring platform rather than relying only on local file-permission output.

The result applies to the individual CIS check, not the entire benchmark.

### Current Monitoring Status

The Wazuh server and five endpoint agents are operational. Windows Security log collection, laptop Sysmon event forwarding, vulnerability assessment, and Linux CIS configuration assessment have been demonstrated.

Remaining work includes:

- Install and verify Sysmon on the Windows desktop.
- Review and reconcile outstanding Linux vulnerability findings.
- Configure file integrity monitoring.
- Collect relevant logs from the Proxmox host and Jellyfin container.
- Generate controlled security events and investigate resulting alerts.
- Develop and test custom detection rules.
- Document completed investigations and findings.

This work established centralized visibility across multiple operating systems and demonstrated a complete configuration-assessment workflow: identifying a failed security control, investigating the underlying settings, applying remediation, and verifying the result through Wazuh.
