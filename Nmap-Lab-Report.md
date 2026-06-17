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
