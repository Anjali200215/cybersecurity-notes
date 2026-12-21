# 🚪 Common Ports and Protocols

## What is a Port?
A port is a number that identifies a specific 
service or application on a device.

**Real life example:** If an IP address is the 
address of a building, then a port is the 
flat/room number inside it. Data needs both 
to reach the right place!

## What is a Protocol?
A protocol is a set of rules that devices follow 
to communicate with each other.

## Common Ports and Protocols

| Port | Protocol | Purpose | Secure? |
|--|--|--|--|
| 20/21 | FTP | File transfer | No |
| 22 | SSH | Secure remote login | Yes |
| 23 | Telnet | Remote login | No |
| 25 | SMTP | Sending email | No |
| 53 | DNS | Converts domain names to IP | - |
| 67/68 | DHCP | Assigns IP addresses | - |
| 80 | HTTP | Websites | No |
| 110 | POP3 | Receiving email | No |
| 143 | IMAP | Receiving email | No |
| 443 | HTTPS | Secure websites | Yes |
| 3389 | RDP | Remote desktop (Windows) | - |

## Secure vs Insecure Protocols
- **HTTP (80)** sends data in plain text. 
  **HTTPS (443)** encrypts it.
- **Telnet (23)** sends data in plain text. 
  **SSH (22)** encrypts it.
- **FTP (21)** is insecure. Use **SFTP** instead.

## What is DNS?
DNS (Domain Name System) converts website names 
into IP addresses.

**Real life example:** DNS is like the contacts 
list in your phone. You search "Mom" and it 
dials the number for you. Similarly, you type 
google.com and DNS finds its IP address.

## Why this matters for SOC Analysts
- Unusual open ports can mean a security risk
- Telnet or FTP traffic in logs is a red flag
- Many attacks target RDP (3389) and SSH (22)
- Firewall rules are written using ports
