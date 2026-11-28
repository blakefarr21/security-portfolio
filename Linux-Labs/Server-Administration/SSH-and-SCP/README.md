# SSH and SCP Remote Administration

## Objective

Develop practical experience with secure remote access, file transfers, and Linux server administration.

## Lab Environment

- Ubuntu Server virtual machine
- Oracle VirtualBox
- Ubuntu WSL2
- OpenSSH

## Practical Exercises

- Connected to an Ubuntu server remotely using SSH.
- Executed Linux commands through a remote terminal.
- Transferred files between Linux environments using SCP.
- Identified network interfaces and IP addresses.
- Verified network connectivity and listening ports.
- Practiced remote file and directory management.

## Commands Used

```bash
ssh user@server-ip
scp file.txt user@server-ip:/destination/
scp user@server-ip:/path/file.txt .
ip addr
ip route
ping server-ip
ss -tulnp
```

## Skills Developed

- Secure remote administration
- Encrypted file transfers
- Network connectivity troubleshooting
- IP address and interface identification
- Remote Linux file management

## Outcome

Developed practical experience accessing and administering a remote Linux server through SSH and securely transferring files between systems.
