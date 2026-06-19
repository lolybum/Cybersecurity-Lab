# SFTP Secure File Transfer Lab

## Objective
Configure SFTP using OpenSSH and verify encrypted file transfers using Wireshark.

## Evidence
- OpenSSH Server installation
- SSH service enabled and running
- SFTP connection established
- Successful authentication
- File upload using SFTP
- File verification on remote host
- Wireshark SSH capture

## Result
A secure file transfer was successfully completed using SFTP over SSH. The transferred file was encrypted during transit. Wireshark captured only encrypted SSH traffic and could not reveal usernames, passwords, commands, or file contents.

## Tools Used
- Ubuntu Linux
- OpenSSH Server
- SFTP
- Wireshark
- Git
- GitHub

## Wireshark Verification
The capture showed:
- SSH Protocol
- Encrypted Application Data
- No visible credentials
- No visible file contents

This confirms the file transfer was protected by SSH encryption.

