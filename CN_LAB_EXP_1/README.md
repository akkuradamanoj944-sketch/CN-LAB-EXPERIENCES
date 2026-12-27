# Computer Networks Lab — Experiment 1

## Experiment title
Identify standard network hardware components such as NICs, switches, routers, and cables, and use network configuration and diagnostic commands to troubleshoot connectivity issues in a small office network.

## Student details
- **Student:** A. Manoj
- **Roll No.:** 25MVCSMR0632
- **Year / Semester:** II-II
- **Section:** E
- **Subject:** Computer Networks Lab
- **Experiment:** 1

## Objective
Identify the basic hardware components of a small office network, inspect the computer's network configuration, and use diagnostic commands to test connectivity and DNS resolution.

## Network components studied
- **NIC (Network Interface Card):** Connects a computer to a network through Ethernet or Wi-Fi and has a MAC address.
- **Switch:** Connects devices within a LAN and forwards Ethernet frames using MAC addresses.
- **Router:** Connects different networks and commonly provides the default gateway.
- **Ethernet cable:** Carries data between wired network devices; common examples are Cat5e and Cat6 with RJ-45 connectors.

## Commands evidenced in this experiment

| Command | Purpose | Evidence |
|---|---|---|
| `ipconfig /all` | Displays detailed adapter configuration, IPv4 settings, gateway, DNS and physical address | `evidence/01_ipconfig_all_part1.webp`, `evidence/02_ipconfig_all_part2.webp` |
| `ping 192.168.235.239` | Tests reachability of the configured default gateway | `evidence/03_ping_default_gateway.webp` |
| `nslookup google.com` | Queries DNS to resolve a domain name | `evidence/04_nslookup_google.webp` |
| `tracert google.com` | Displays the route towards the destination | `evidence/05_tracert_google.webp` |

## Observed results
- The active Wi-Fi adapter showed IPv4 address `192.168.235.77` and subnet mask `255.255.255.0`.
- The configured default gateway and DNS server were `192.168.235.239`.
- The gateway ping received 4 replies with 0% packet loss.
- `nslookup google.com` successfully returned IPv4 and IPv6 addresses. The DNS server was displayed as `Unknown`, but name resolution succeeded.
- `tracert google.com` completed. Some intermediate hops timed out, which can occur when network devices do not respond to traceroute probes; the trace still reached the destination.

## Project structure

```text
CN_LAB_EXP_1/
├── README.md
├── COMMAND_REFERENCE.md
├── docs/
│   └── CN_LAB_EXP_1_Lab_Record_Manoj.docx
└── evidence/
    ├── 01_ipconfig_all_part1.webp
    ├── 02_ipconfig_all_part2.webp
    ├── 03_ping_default_gateway.webp
    ├── 04_nslookup_google.webp
    └── 05_tracert_google.webp
```

## Result
The network adapter configuration was inspected, gateway connectivity was tested, DNS resolution was verified, and the route to an external domain was examined using Windows command-line tools.

## Notes
- The screenshots in `evidence/` are the actual outputs supplied for this experiment.
- The lab record in `docs/` contains the formal write-up and embedded output screenshots.
- The small-office topology and example addresses in the written procedure are illustrative; the observed adapter values are recorded separately above.
