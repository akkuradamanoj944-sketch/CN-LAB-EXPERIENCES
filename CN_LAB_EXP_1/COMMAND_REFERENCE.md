# Command Reference — CN Lab Experiment 1

Run these commands in Windows Command Prompt (CMD).

## 1. Display network configuration
```cmd
ipconfig /all
```
Shows adapter details, IPv4 address, subnet mask, default gateway, DNS servers, and physical (MAC) address.

## 2. Test default-gateway connectivity
```cmd
ping 192.168.235.239
```
Checks whether the configured gateway responds to ICMP echo requests.

## 3. Test DNS resolution
```cmd
nslookup google.com
```
Queries the configured DNS server for the IP addresses associated with `google.com`.

## 4. Trace the route
```cmd
tracert google.com
```
Displays the network hops towards the destination. A `Request timed out` at an intermediate hop does not necessarily mean the whole route failed; some routers do not respond to these probes.

## Other useful commands from the lab procedure
```cmd
ipconfig
ping 127.0.0.1
ping 8.8.8.8
ping google.com
getmac
arp -a
ipconfig /release
ipconfig /renew
```
These are included as reference commands from the lab procedure; they are not all represented by screenshots in this evidence set.
