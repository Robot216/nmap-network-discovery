# Nmap Network Discovery & Service Enumeration

## Overview

This project documents an authorized network discovery and service enumeration lab performed on my home network using Nmap and Windows PowerShell.

The goal was not only to identify hosts, ports, and services, but to validate Nmap's findings using endpoint evidence rather than relying solely on automated scanner results.

## Environment

* Windows 11 workstation
* Authorized home network
* Nmap 7.99
* Windows PowerShell
* Splunk Enterprise

## Objectives

* Discover active hosts on the local network
* Identify exposed TCP ports and services
* Perform safe service enumeration
* Conduct operating-system fingerprinting
* Validate scanner findings using Windows process data
* Investigate ambiguous service identification

## Investigation

### 1. Network Discovery

I identified the local `/24` network and performed host discovery:

```powershell
nmap -sn 192.168.1.0/24
```

The scan identified six active hosts on the authorized network.

### 2. Service Enumeration

I performed service/version detection against the Windows workstation:

```powershell
nmap -sV 192.168.1.74
```

Notable exposed services included:

| Port | Validated Purpose              |
| ---- | ------------------------------ |
| 135  | Windows RPC                    |
| 139  | NetBIOS                        |
| 445  | SMB                            |
| 5432 | PostgreSQL bundled with Splunk |
| 6646 | McAfee Service Host            |
| 8000 | Splunk Web                     |
| 8089 | Splunk Management Interface    |

### 3. Safe Enumeration

I used Nmap's default safe scripts and service detection against the identified ports:

```powershell
nmap -sC -sV -p 135,139,445,5432,6646,8000,8089 192.168.1.74
```

The scan identified SMB 3.1.1 with message signing enabled and required. Splunk-related headers and certificate information were also observed on the Splunk interfaces.

### 4. Endpoint Validation

Instead of treating Nmap's service labels as final conclusions, I correlated listening ports with Windows process ownership using PowerShell.

```powershell
Get-NetTCPConnection -State Listen |
Where-Object LocalPort -in 5432,6646,8000,8089,9997 |
Select-Object LocalAddress,LocalPort,OwningProcess,
@{Name="Process";Expression={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

This confirmed:

* Port `5432` → `postgres.exe`
* Port `6646` → `McSvHost.exe`
* Port `8000` → `splunkd.exe`
* Port `8089` → `splunkd.exe`
* Port `9997` → `splunkd.exe`

Further process inspection confirmed that PostgreSQL was running from the Splunk installation directory rather than being an unrelated database installation.

### 5. Investigating an Ambiguous Result

Nmap's default scan did not identify port `9997`.

I performed a targeted scan:

```powershell
nmap -sV -p 9997 192.168.1.74
```

The port was open, but Nmap could not reliably identify the application protocol.

Windows process evidence provided the stronger attribution and confirmed that the listener belonged to `splunkd`.

### 6. OS Fingerprinting

```powershell
nmap -O 192.168.1.74
```

Nmap successfully identified the host as a Windows 11 system.

## Key Findings

* Six active hosts were discovered on the authorized network.
* Windows networking and multiple Splunk-related services were exposed by the workstation.
* SMB signing was enabled and required.
* Nmap's default scan did not provide a complete inventory of listening ports.
* Automated service labels required validation using endpoint evidence.
* PowerShell process data confirmed several ambiguous Nmap findings.
* Nmap successfully fingerprinted the host as Windows 11.

## Security Analysis

This lab demonstrated why automated scanner output should be treated as an investigative lead rather than a final conclusion.

Service names based on port conventions can be incomplete or misleading. Correlating network scan results with process ownership, executable paths, application headers, and certificates provided stronger evidence about what was actually running on the system.

The lab also reinforced the importance of limiting management interfaces, SMB, and database listeners to trusted hosts and networks.

## Skills Demonstrated

* Network reconnaissance
* Asset discovery
* TCP port and service enumeration
* Nmap NSE
* OS fingerprinting
* Windows process investigation
* PowerShell
* Evidence correlation
* Technical documentation
* Security analysis

## Evidence

Screenshots demonstrating key findings will be added to this section.

## Key Takeaway

**Scanner results are the beginning of an investigation, not the end.**

The most valuable part of this lab was learning to validate automated network findings against endpoint evidence before reaching a conclusion.
