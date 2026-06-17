# FTPS Secure File Transfer Lab

## Objective
Configure FTPS using VSFTPD and verify encrypted file transfers using Wireshark.

## Evidence
- FTPS certificate creation
- vsftpd TLS configuration
- FileZilla FTPS connection
- TLS certificate acceptance
- Successful file transfer
- Wireshark TLS capture

## Result
FTP credentials and transferred files were encrypted using TLS 1.2. Wireshark captured only encrypted application data and could not reveal usernames, passwords, or file contents.

## Tools Used
- Ubuntu Linux
- VSFTPD
- FileZilla
- Wireshark
- OpenSSL
- GitHub

## Wireshark Verification
The capture showed:
- Transport Layer Security
- TLSv1.2 Record Layer
- Application Data

This confirms the FTP session was encrypted using FTPS.
