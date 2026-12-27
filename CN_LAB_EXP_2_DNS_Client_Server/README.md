# CN Lab Experiment 2 — DNS Client–Server Application

## Aim
Develop a DNS-based client-server application using Python socket programming. The client sends a domain name to the server; the server resolves it into IPv4 address(es) and returns the result.

## Project files

```text
CN_LAB_EXP_2_DNS_Client_Server/
├── DNS_SERVER.py
├── DNS_CLIENT.py
├── CN_LAB_EXP_2_Lab_Record.docx
├── README.md
└── screenshots/
    ├── 01_DNS_Server_Output.webp
    └── 02_DNS_Client_Output.webp
```

## Requirements
- Python 3
- Network connectivity for DNS resolution
- No third-party Python packages are required (`socket` is part of Python's standard library).

## How to run (Windows)

1. Open Command Prompt or PowerShell in this project folder.
2. Start the server in the first terminal:

   ```bash
   python DNS_SERVER.py
   ```

3. Keep the server running. Open a second terminal in the same folder.
4. Start the client:

   ```bash
   python DNS_CLIENT.py
   ```

5. Enter a domain name when prompted, for example:

   ```text
   www.google.com
   ```

6. Observe the returned IPv4 address list in the client terminal and the received query/response in the server terminal.

## How it works
- `socket.socket(AF_INET, SOCK_STREAM)` creates an IPv4 TCP socket.
- `bind()` attaches the server socket to `127.0.0.1:5000`.
- `listen(5)` makes the server wait for incoming connections.
- `accept()` accepts a client connection.
- The client uses `connect()` to connect to the server.
- `sendall()` sends the domain name to the server.
- `recv()` receives the DNS resolution response.
- `socket.gethostbyname_ex(domain)` resolves the hostname to IPv4 addresses.
- Both sides close their client connection after the exchange.

## Evidence
The `screenshots/` folder contains the submitted server and client terminal-output screenshots. The original lab record is also included.

## Notes
- This project uses `127.0.0.1`, so the client and server are intended to run on the same computer.
- The server resolves names using the operating system's configured DNS resolver; this is a DNS lookup service over a custom TCP socket protocol, not a full authoritative DNS server implementing the DNS wire format.
- IP addresses returned by public domains can change over time. The screenshots document the run performed for this lab; later runs may return different addresses.
- The Python source files are transcribed from the submitted lab record. Run them locally before submission if your instructor requires a fresh execution on your own machine.
