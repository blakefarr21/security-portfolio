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


## Endpoint Monitoring and Security Assessments

Expanded the Wazuh 5.0.0 deployment to monitor my Windows and Linux systems, validate security event collection, and investigate configuration and vulnerability findings.

### Wazuh Agent Deployment

Installed and verified six Wazuh agents across the homelab:

- **Agent 001 – Downloads:** Ubuntu Server VM used for future media downloads and VPN-isolated applications.
- **Agent 002 – Apps:** Ubuntu Server VM prepared for Docker and self-hosted applications.
- **Agent 003 – Wazuh:** Local agent monitoring the Wazuh security server itself.
- **Agent 004 – Laptop:** Windows 11 endpoint collecting operating system security events and Sysmon telemetry.
- **Agent 005 – Desktop:** Windows endpoint enrolled for centralized monitoring.
- **Agent 006 – Jellyfin:** Ubuntu LXC container configured for centralized security monitoring.

Verified that all six agents were successfully enrolled in Wazuh. The desktop agent was verified Active when powered on but displayed Disconnected when the computer was off.

Confirmed the Windows agent service was running and validated private connectivity to the Wazuh server over Tailscale.

Resolved a Windows desktop connectivity issue before successfully enrolling the endpoint. Revoked the temporary enrollment tokens after registration.

#### Jellyfin Container Monitoring

Installed the Wazuh 5.0.0 Linux agent inside the Jellyfin Ubuntu LXC container (CT103).

Configured the agent to communicate with the Wazuh manager over the private LAN.

Verified that the agent service was active and that Agent 006 appeared as Active in the Wazuh dashboard.

Revoked the temporary enrollment token after successful registration.

This extended centralized security monitoring to the container environment in addition to the existing Windows and Ubuntu virtual machines.

The Jellyfin media-server application itself has not yet been deployed.

### Windows Event Monitoring with Sysmon

Installed and configured Microsoft Sysmon on my Windows laptop to collect additional endpoint activity beyond the standard Windows event logs.

Verified that Sysmon was running and that process-creation telemetry was being forwarded to Wazuh.

To test the collection pipeline, I executed `whoami.exe` on the laptop and searched for the resulting process-creation event in Wazuh Discover.

The event appeared in the dashboard, confirming that the Windows endpoint was successfully forwarding Sysmon telemetry to the Wazuh platform.

I also verified collection of **Windows Security Event ID 4624**, which records successful logon activity. The dashboard displayed successful logon events from the monitored laptop.

These tests confirmed that Windows Security and Sysmon process events were reaching Wazuh. Custom detection rules and complete alert investigations remain separate tasks.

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

### File Integrity Monitoring Investigation

Configured and tested real-time file integrity monitoring (FIM) on the Downloads Ubuntu VM.

Used the monitored `/etc/ssh` directory to generate controlled filesystem activity and verify that Wazuh detected the changes.

#### File Creation Test

Created a test file using:

```bash
sudo touch /etc/ssh/wazuh-fim-test.txt
```

Reviewed the corresponding Wazuh findings and confirmed that a file-creation event appeared with Low severity.

#### File Deletion Test

Deleted the test file using:

```bash
sudo rm /etc/ssh/wazuh-fim-test.txt
```

Verified that Wazuh detected the file deletion and displayed a Medium-severity finding.

Some findings took additional time to appear in the dashboard, so I confirmed the events rather than assuming they had been collected immediately.

**Result:** Successfully verified real-time FIM event collection and investigated file-creation and deletion findings from a monitored Linux directory.

### Failed SSH Authentication Investigation

Performed a controlled failed-authentication test on the Downloads VM to validate Linux authentication monitoring.

Attempted an SSH connection using an intentionally invalid account:

```bash
ssh -o StrictHostKeyChecking=accept-new -o BatchMode=yes invalid-test-user@127.0.0.1
```

The connection returned `Permission denied (publickey)` as expected.

Reviewed the Linux system journal and confirmed that the SSH service recorded the invalid-user attempt.

Initially had difficulty locating the corresponding event using a broad Wazuh Discover search.

Narrowed the investigation to Downloads Agent 001 using Wazuh Threat Hunting and located the authentication-failure event.

Verified the following event attributes:

- **Endpoint:** Downloads VM, Agent 001
- **Service:** `sshd`
- **Username:** `invalid-test-user`
- **Source address:** `127.0.0.1`
- **Event outcome:** Failure
- **Severity:** Low

**Result:** Confirmed that failed SSH authentication activity was recorded locally, collected by Wazuh, and available for centralized security investigation.

This demonstrated a basic SOC investigation workflow: generating a controlled event, validating its source log, locating it in the SIEM, and reviewing its security context.

### Current Monitoring Status

The Wazuh server and six enrolled endpoint agents are operational, with endpoint availability dependent on whether individual devices are powered on.

Windows Security log collection, laptop Sysmon process telemetry, Linux file integrity monitoring, failed SSH authentication investigation, vulnerability assessment, and CIS configuration assessment have been demonstrated.

**Remaining work includes:**

- Install and verify Sysmon on the Windows desktop.
- Verify additional Windows network-event telemetry.
- Reconcile outstanding Linux vulnerability findings.
- Configure Proxmox host log collection.
- Investigate controlled suspicious-process activity.
- Review relevant MITRE ATT&CK mappings.
- Create and test custom detection rules.
- Document completed investigations with sanitized screenshots on GitHub.

This work established centralized visibility across multiple operating systems and demonstrated practical security workflows, including event collection, alert investigation, file integrity monitoring, vulnerability assessment, and security configuration remediation.


### Follow-Up Linux Vulnerability Assessment

Continued investigating vulnerability findings on the Downloads Ubuntu VM after upgrading the running kernel to `6.8.0-163-generic`.

- Used `uname -r` and `dpkg -l` to verify the running kernel and identify the older `6.8.0-155-generic` package still installed.
- Reviewed 3,946 vulnerability inventory records in Wazuh, including 1,312 associated with the newer kernel image.
- Simulated package cleanup using `sudo apt -s autoremove --purge`, confirming that no packages were proposed for removal.
- Refreshed Ubuntu package information and confirmed the installed and available kernel meta-package versions were both `6.8.0-163.163`.
- Investigated an SMB-client vulnerability and used `findmnt -t cifs` to verify that no CIFS/SMB filesystems were actively mounted.

**Result:** Confirmed the Downloads VM was running the latest kernel available from its configured repositories. Retained the older kernel as a fallback rather than removing it solely to reduce vulnerability counts. Outstanding Wazuh findings still require further evaluation.

### Proxmox Host Monitoring and SSH Investigation

Extended centralized Wazuh monitoring to the Proxmox VE hypervisor running Debian 13 (Trixie).

- Verified `systemd-journald` was active and recording SSH authentication events.
- Installed Wazuh Agent 5.0.0 directly on the Proxmox host.
- Confirmed Agent 007 (`pve`) appeared as **Active** in the Wazuh dashboard.
- Verified the agent was configured to collect `journald` logs.
- Generated a controlled system log message using `logger` and confirmed it appeared locally with `journalctl`.
- Maintained existing SSH key authentication, firewall rules, and private Tailscale access.

#### Controlled SSH Authentication Investigation

Generated a failed SSH authentication attempt against the local Proxmox host using a nonexistent account:

```bash
ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new invalid-test-user@127.0.0.1
```

The attempt was rejected, and the Proxmox system journal recorded the invalid user and closed connection.

Filtered Wazuh Threat Hunting to Agent 007 and located the corresponding security event.

Verified the following attributes:

- **Endpoint:** Proxmox host, Agent 007 (`pve`)
- **Process:** `sshd-session`
- **Event dataset:** `system-auth`
- **Username:** `invalid-test-user`
- **Source address:** `127.0.0.1`
- **Event outcome:** Failure
- **Severity:** Low
- **MITRE ATT&CK classification:** TA0007, Discovery

**Result:** Successfully verified end-to-end Proxmox host log collection through `journald`, Wazuh Agent 007, and Wazuh Threat Hunting.

This completed the planned Proxmox host monitoring integration and brought the environment to seven enrolled Wazuh agents.


### Encoded PowerShell Investigation and Custom Detection Rule

Performed a controlled PowerShell execution test to investigate potentially suspicious command-line activity using Sysmon and Wazuh 5.0.0.

Generated a Base64-encoded PowerShell command that printed a harmless test message:

```powershell
$cmd = 'Write-Output "WAZUH-P5-TEST"'
$encoded = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($cmd))
powershell.exe -NoProfile -EncodedCommand $encoded
```

Confirmed that the command executed successfully and generated Sysmon Event ID 1 (Process Creation) on Windows laptop Agent 004.

Investigated the event in Wazuh Discover and verified:

- **Process:** `powershell.exe`
- **Command-line argument:** `-EncodedCommand`
- **Parent process:** `powershell.exe`
- **Event dataset:** `sysmon`
- **Event ID:** `1`
- **MITRE ATT&CK technique:** T1059.001, PowerShell

Initially, a general search did not return the event. Narrowed the investigation using the `process.command_line` field and successfully located the encoded PowerShell execution.

#### Custom Detection Rule

Created the `homelab-powershell` integration and a custom Sigma detection rule named **Encoded PowerShell Execution**.

Configured the rule to identify Sysmon process-creation events involving PowerShell with the `EncodedCommand` argument.

- **Severity:** Medium
- **Rule status:** Experimental
- **Detection conditions:** Sysmon Event ID 1, `powershell.exe`, and command line containing `EncodedCommand`

Used the Wazuh 5.0 Ruleset Management YAML Editor to configure the detection conditions.

Promoted the rule from Draft to Test and validated it using the original Sysmon event XML collected during the investigation.

**Test results:**

- 49 event fields successfully normalized.
- 1 detection rule evaluated.
- 1 rule successfully matched.
- Matched rule: **Encoded PowerShell Execution**.

After successful testing, promoted the rule to the Custom space and confirmed that it was present and Enabled.

**Result:** Successfully investigated encoded PowerShell execution, developed a custom detection rule, and verified that it matched the original event through Wazuh Log test.

Live detector configuration and verification of a newly generated security finding remain pending.

### Proxmox Host Monitoring and SSH Investigation

- Deployed Wazuh Agent 007 on the Debian 13 Proxmox host to extend monitoring beyond virtual machines.
- Configured journald collection and verified centralized logging in Wazuh.
- Generated a controlled failed SSH authentication using an invalid local username.
- Investigated the resulting event in Threat Hunting, identifying `sshd-session`, authentication failure, and associated discovery activity.

**Result:** Successfully verified centralized security monitoring of the Proxmox host and investigated an SSH authentication event.

### Windows Desktop Sysmon and Custom PowerShell Detection

- Installed Sysmon on the Windows desktop and configured the Wazuh agent to collect `Microsoft-Windows-Sysmon/Operational` events.
- Verified Sysmon Event ID 1 (Process Creation) and Event ID 3 (Network Connection) ingestion in Wazuh.
- Generated a harmless encoded PowerShell execution to simulate suspicious command-line behavior associated with MITRE ATT&CK T1059.001.
- Created the `homelab-powershell` integration and custom **Encoded PowerShell Execution** detection rule.
- Validated the rule using an original Sysmon event: 49 normalized fields, one rule evaluated, one matched.
- Promoted the rule through Draft, Test, and Custom.
- Created an active detector using `wazuh-events-v5-system-activity` with a one-minute evaluation schedule.
- Generated a fresh encoded PowerShell event on Windows desktop Agent 005 and verified a **Medium-severity finding** in Wazuh Threat Hunting.

**Result:** Developed, tested, deployed, and validated a custom detection rule from endpoint activity through a live SIEM security finding.

### Follow-Up Linux Vulnerability Assessment

- Investigated vulnerability findings affecting Downloads VM102 running Ubuntu 24.04 and kernel `6.8.0-163-generic`.
- Identified 21 Critical vulnerability records affecting the installed current-kernel package.
- Investigated CVE-2026-143346, affecting the `stmmac` Ethernet driver. Verified the VM uses `virtio_net` and found no loaded `stmmac` or `dwmac` modules, indicating low apparent exposure to that specific issue.
- Reviewed listening services, firewall rules, and NFS configuration.
- Verified UFW denies incoming traffic by default, SSH is permitted through Tailscale, and the NFS media export is restricted to its designated client with read-only access.
- Refreshed Ubuntu package information, confirmed no newer generic kernel was available, and applied available package updates.
- Verified Wazuh agent and rsyslog remained active, with no reboot required.

**Result:** Completed a risk-based vulnerability assessment using package inventory, driver verification, service exposure, and vendor patch availability. Outstanding kernel findings remain documented for reassessment when fixes become available.
