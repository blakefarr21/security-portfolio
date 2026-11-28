# Nginx Web Server and Firewall Configuration

## Objective

Deploy, configure, secure, and troubleshoot an Nginx web server using Linux service management and firewall tools.

## Tools Used

- Ubuntu Server
- Nginx
- systemctl
- UFW (Uncomplicated Firewall)
- curl
- ss

## Practical Exercises

- Installed and configured Nginx.
- Managed services using systemctl.
- Inspected listening ports and associated processes.
- Tested HTTP connectivity using curl.
- Checked Nginx configuration for syntax errors.
- Configured and reviewed UFW firewall rules.
- Practiced troubleshooting service and network connectivity issues.

## Commands Used

```bash
sudo apt install nginx
sudo systemctl start nginx
sudo systemctl stop nginx
systemctl status nginx
sudo nginx -t
ss -tulnp
curl -I http://localhost
sudo ufw status
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
```

## Troubleshooting Approach

1. Verify the service is running using systemctl.
2. Verify the service is listening using ss.
3. Test the server response using curl.
4. Check firewall rules using UFW.
5. Validate the Nginx configuration using nginx -t.

## Skills Developed

- Web server deployment
- Linux service management
- Host-based firewall configuration
- Network port inspection
- Service connectivity testing
- Systematic troubleshooting

## Outcome

Developed practical experience managing a Linux web server, controlling network access, and diagnosing service connectivity issues.
