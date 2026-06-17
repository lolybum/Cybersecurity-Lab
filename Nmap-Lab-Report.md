# Nmap Network Scanning Lab

## Objective
Perform network discovery and service enumeration using Nmap.

## Environment
- Kali Linux
- Ubuntu Server
- Metasploitable2

## Host Discovery
Command:
nmap -sn 10.0.2.0/24

## Port Scan
Command:
nmap -sS 10.0.2.15

## Service Detection
Command:
nmap -sV 10.0.2.15

## OS Detection
Command:
sudo nmap -O 10.0.2.15

## Findings
- SSH Port 22 Open
- HTTP Port 80 Open
- FTP Port 21 Open

## Conclusion
Successfully identified active hosts, open ports, and services.

# Nmap Network Scanning Lab

## Objective
Perform host discovery, service enumeration, and operating system detection using Nmap.

## Environment

| System | IP Address |
|----------|----------|
| Ubuntu Server | 10.0.2.15 |
| Kali Linux | Scanner |

## Host Discovery

Command:

```bash
nmap -sn 10.0.2.0/24
```

Result:

- 1 active host discovered
- Ubuntu Server detected at 10.0.2.15

## Service Detection

Command:

```bash
nmap -sV 10.0.2.15
```

Results:

| Port | State | Service | Version |
|--------|--------|--------|--------|
| 21 | Open | FTP | vsftpd 3.0.5 |
| 22 | Open | SSH | OpenSSH 9.6p1 |

## OS Detection

Command:

```bash
sudo nmap -O 10.0.2.15
```

Results:

- Operating System: Linux/Unix
- Device identified as Ubuntu Server

## Findings

- FTP service is enabled on Port 21.
- SSH service is enabled on Port 22.
- Host responds to network probes.
- Ubuntu server successfully identified.

## Security Observations

- Open SSH access could be targeted by brute-force attacks.
- FTP transmits data in plaintext and should be replaced with SFTP.
- Strong passwords and firewall rules are recommended.

## Conclusion

This lab demonstrated the use of Nmap for network reconnaissance, host discovery, service detection, and operating system fingerprinting. The scan identified active services running on the Ubuntu server and highlighted potential security concerns associated with open network services.
