# Project 3 - Nmap Reconnaissance Report

## Target: Vulnversity (TryHackMe)
## Date: April 2026
## Attacker Machine: Kali Linux
## Target IP: 10.49.155.216

## Tools Used
- Nmap 7.99
- NSE Scripts (ftp-anon, smb-vuln*, http-enum)

## Key Findings
1. CRITICAL - Unauthenticated File Upload at /internal/
2. HIGH - SMB Signing Not Required (Relay Attack possible)
3. HIGH - Apache Version Disclosure
4. HIGH - No HTTPS on web application
5. MEDIUM - Squid Proxy Misconfiguration

## Scans Performed
- Full port scan (-p-)
- Service version detection (-sV)
- FTP anonymous login test
- SMB vulnerability scan
- Web directory enumeration
