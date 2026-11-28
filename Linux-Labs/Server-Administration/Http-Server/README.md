# Python HTTP Server

## Objective

Deploy and test a Python HTTP server to understand file hosting, network connectivity, listening ports, and process management.

## Tools Used

- Ubuntu Linux
- Python 3
- curl
- wget
- ss
- ps

## Practical Exercises

- Created an HTML file to host on a web server.
- Started a Python HTTP server on port 8000.
- Accessed hosted files through HTTP.
- Tested server responses using curl.
- Identified listening ports and associated processes.
- Managed the server process.
- Configured the server to listen on localhost.

## Commands Used

```bash
python3 -m http.server 8000
curl -I http://localhost:8000
ss -tulnp
ps aux | grep python
python3 -m http.server 8000 --bind 127.0.0.1
```

## Skills Developed

- Basic web server deployment
- HTTP request and response testing
- Network port inspection
- Process identification and management
- Understanding local and remote service accessibility

## Outcome

Successfully deployed, accessed, and managed a Python HTTP server while developing practical networking and Linux administration skills.
