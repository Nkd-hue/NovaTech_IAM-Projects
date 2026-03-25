# NovaTech_IAM-Projects
Hands on IAM home lab simulating real enterprise environments
# Project 1A — Fine-Grained Password Policy

## Business Problem
Manual password policies apply the same rules to everyone.
Privileged accounts need stricter controls than standard users
because they are higher-value targets.

## What I Built
- PSO_PrivilegedAccounts: precedence 1, 16-char min, lockout after 3 attempts
- PSO_StandardUsers: precedence 10, 10-char min, lockout after 5 attempts

## Tools Used
- Active Directory Administrative Center (ADAC)
- Windows Server 2022
- PowerShell — Get-ADUserResultantPasswordPolicy

## What This Looks Like in Production
PSOs would be applied separately to service accounts,
admin accounts, and break-glass accounts — each calibrated
to their risk level.
