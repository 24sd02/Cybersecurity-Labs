# Setting Up Windows Workstations & Help Desk Ticket Resolution

**Course:** CPMT 1305 · CompTIA A+ Core 2 (220-1202)  
**Lab:** 13.5 Challenge Live Lab: Set Up Windows Workstations  
**Result:** 98/100 in 56 minutes and 9 seconds. I used zero hints and claimed and closed all four tickets in osTicket.

![Lab score report showing 98 out of 100](./score-report.png)

[View the full detailed score report (PDF)](./detailed-score-report.pdf)

## Why I did this lab

I wanted to practice taking a workstation from a help desk request to a setup the user could actually use. That meant checking the result from the user's side, whether that was opening an email profile, finding project files on a backup drive, or seeing a workstation report to the monitoring dashboard.

## 1. Set up Rene's desktop on HR · 25/25

I claimed the ticket on ADMIN and worked on HR. I disabled the CD/DVD drive in Device Manager and used `Add-LocalGroupMember` to add Rene to the local Administrators group as requested in the lab. I signed in as Rene, configured the corporate email account in Thunderbird, documented the changes, and closed the ticket.

## 2. Set up backup storage on LAPTOP · 23/25

I used Disk Management to initialize the secondary disk and format an NTFS volume labeled BACKUP with drive letter B:. In Sam's Documents folder, I organized PRIVATE and WORK, placed the WEBSITE PROJECT files under WORK, and copied both folders to the backup drive.

The first evaluation accepted the drive format and ticket closure but flagged the folder layout. I corrected it and checked again. The final evaluation passed the directory, file placement, and disk-to-disk copy checks. The retry cost the two first-attempt points. Seeing B: in File Explorer was one check. Verifying what was inside it was a separate step.

## 3. Verify Windows and the file system on LAPTOP · 25/25

From an elevated prompt, I ran `chkdsk C:` and saved its output to `C:\SETUP\diskcheck.txt`. I also ran `sfc /scannow`. CHKDSK checked the volume's file system, while SFC checked protected Windows files. I documented the checks and closed the ticket. The grader confirmed both checks ran.

## 4. Deploy the Wazuh monitoring agent on PC · 25/25

I followed the osTicket knowledge base guide and installed `wazuh-agent-4.9.0-1.msi` with PowerShell and Windows Installer. I configured the agent to report to `10.1.16.242`, added the `Microsoft-Windows-Windows Defender/Operational` event channel to `ossec.conf`, and restarted `WazuhSvc`. I checked the Wazuh dashboard for PC's active status, documented the result, and closed the ticket.
