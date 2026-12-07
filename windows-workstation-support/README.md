# Managing Windows Workstations & Help Desk Ticket Resolution

**Course:** CPMT 1305 · CompTIA A+ Core 2 (220-1202)  
**Lab:** 13.4 Challenge Live Lab: Manage Windows Workstations  
**Result:** 100/100 on the first attempt, with zero hints. Duration: 35 minutes and 21 seconds.

![Lab score report showing 100 out of 100](score-report.png)

[View the full detailed score report (PDF)](detailed-score-report.pdf)

## Why I did this lab

I wanted to practice taking a support request from the initial report to a verified fix. I audited one Windows system and handled three tickets in osTicket. For the VPN ticket, I checked that the remote user could reach an internal host by name and saved the result before closing the ticket.

## Configuration audit on ADMIN

I recorded Windows version 21H2 (OS build `20348.2655`), network adapter driver version `10.0.20348.2582`, and Wazuh agent version `4.9.0`. I checked that Windows Update used the **Manual** startup setting. I also verified that the Group Policy setting to prevent LAN Manager hash storage on the next password change was enabled and that the NLASVC registry value `MinimumInternetHopCount` was `4`.

## Ticket 1 · Provision the HR workstation

I claimed the ticket and used `Get-NetIPConfiguration` to check the gateway and DNS settings. I assigned `10.1.24.240/24`, with gateway `10.1.24.254` and DNS server `10.1.16.1`. I renamed the workstation `HR`, set its network profile to **Private**, and verified network discovery between HR and ADMIN. I documented the changes and closed the ticket.

## Ticket 2 · Restore remote access on HOMEPC

I imported `StructurealityEnterpriseRootCA.cer` into the local computer’s **Trusted Root Certification Authorities** store. I configured a Windows SSTP VPN connection to `vpn.structureality.com` and signed in. To check that the tunnel worked, I ran `ping dc.ad.structureality.com` and saved the output to `C:\setup\vpncheck.txt`. I documented the successful check and closed the ticket.

## Ticket 3 · Configure HOMEPC for home server use

I created a **Home server** power plan based on **High performance**, set the display timeout to 30 minutes, and disabled USB selective suspend to keep Windows from suspending idle USB devices. I recorded the settings in osTicket and closed the ticket.
