# CN Lab Experiment 3 — UDP Client–Server Application

## Aim
Develop a connectionless client-server application using Python UDP sockets to exchange messages between a client and a server, simulating simple real-time communication.

## Project structure

```text
CN_LAB_EXP_3_UDP_Client_Server/
├── udp_server.py
├── udp_client.py
├── CN_LAB_EXP_3_Lab_Record.docx
├── README.md
└── screenshots/
    ├── 01_UDP_Server_Output.webp
    └── 02_UDP_Client_Output.webp
```

## Requirements
- Python 3
- Two terminal windows
- No third-party packages required (`socket` is part of Python's standard library).

## Run on Windows

1. Open Command Prompt or PowerShell in this project folder.
2. In the first terminal, start the server:

   ```bash
   python udp_server.py
   ```

3. Keep the server running.
4. Open a second terminal in the same folder and start the client:

   ```bash
   python udp_client.py
   ```

5. Enter a message, for example `Hello Server`.
6. The server displays the received message and the client's address. The client displays the server's acknowledgement.
7. Enter `exit` in the client to stop it.

## Important socket operations
- `socket.socket(AF_INET, SOCK_DGRAM)` creates an IPv4 UDP socket.
- `bind()` assigns the server socket to `127.0.0.1:12345`.
- `recvfrom(1024)` receives a datagram and returns both the data and sender address.
- `sendto()` sends a datagram to the specified address.
- Unlike TCP, UDP does not establish a connection before sending data. It does not guarantee delivery, ordering, or duplicate protection.

## Demonstrated output
The screenshots in `screenshots/` are the supplied terminal evidence:
- Server: received `Hello Server` and `Player 1 moved to position 10, 20`, and displayed the client address.
- Client: sent both messages, received server acknowledgements, and exited using `exit`.

## Notes
- `127.0.0.1` is the loopback address, so this demonstration runs client and server on the same computer.
- The acknowledgement is a simple fixed response. The server prints each received message but does not implement game-state logic; the player-position text is an example message.
- UDP is connectionless and best-effort. A successful local demonstration does not mean UDP guarantees delivery in all networks.
