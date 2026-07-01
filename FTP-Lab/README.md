# FTP Lab

## Executive Summary

This lab demonstrates the use of the File Transfer Protocol (FTP) to transfer files between systems and analyze FTP traffic. The objective was to understand how FTP communicates over a network and why it is considered insecure due to transmitting credentials and data in plaintext.

---

## Objective

- Configure an FTP connection.
- Transfer files between systems.
- Capture FTP traffic.
- Analyze FTP packets using Wireshark.

---

## Lab Environment

| Component | Details |
|----------|---------|
| Operating System | Kali Linux |
| Tool | FileZilla |
| Network Analyzer | Wireshark |
| Protocol | FTP |

---

## Methodology

1. Configure the FTP server.
2. Connect using an FTP client.
3. Authenticate with valid credentials.
4. Transfer one or more files.
5. Capture the network traffic using Wireshark.
6. Analyze FTP packets.

---

## Key Findings

- FTP uses TCP port 21.
- Usernames and passwords are transmitted in plaintext.
- File contents can be captured by attackers.
- FTP is not encrypted.

---

## Security Risks

- Credential theft
- Packet sniffing
- Data interception
- Unauthorized access

---

## Recommendations

- Replace FTP with SFTP or FTPS.
- Disable anonymous FTP access.
- Use strong authentication.
- Restrict access using firewalls.

---

## Skills Demonstrated

- FTP Configuration
- File Transfer
- Wireshark Analysis
- Network Troubleshooting
- Packet Inspection

---

## Screenshots

Place your screenshots in the **screenshots** folder and reference them like this:

```markdown
![FTP Connection](screenshots/ftp-connection.png)

![Wireshark FTP Capture](screenshots/ftp-capture.png)
```

---

## Conclusion

This lab demonstrated how FTP operates and highlighted its security weaknesses. Because FTP transmits credentials and data in plaintext, secure alternatives such as SFTP or FTPS should be used in production environments.
