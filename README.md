\# **CYBER SECURITY INTERNSHIP TASK 4 **



\# Setup and Use a Firewall on Windows



\---



\## Objective



The objective of this task was to configure Windows Defender Firewall by creating and testing a basic inbound firewall rule to block network traffic on Telnet port (TCP 23). The rule was later removed to restore the original firewall configuration.



\---



\## Tool Used



\- Windows Defender Firewall with Advanced Security

\- Windows 11

\- GitHub



\---



\## Procedure



\### Step 1



Opened Windows Defender Firewall with Advanced Security using:



```



wf.msc



```



\---



\### Step 2



Reviewed the existing inbound firewall rules.



\---



\### Step 3



Created a new inbound firewall rule.



Configuration:



\- Rule Type: Port

\- Protocol: TCP

\- Port Number: 23

\- Action: Block the Connection

\- Profiles: Domain, Private, Public

\- Rule Name: Block Telnet Port 23



\---



\### Step 4



Verified that the firewall rule appeared under Inbound Rules.



\---



\### Step 5



Deleted the test rule to restore the firewall to its original configuration.



\---



\## Why Port 23?



Port 23 is used by the Telnet protocol, which transmits usernames and passwords in plain text without encryption. Blocking this port helps prevent insecure remote access.



\---



\## How Firewalls Filter Traffic



A firewall monitors incoming and outgoing network traffic and applies predefined security rules to allow or block connections based on ports, protocols, applications, or IP addresses.



\---



\## Outcome



Successfully configured and tested a Windows Defender Firewall inbound rule to block TCP Port 23 (Telnet). After verification, the rule was removed to restore the original firewall configuration. This task provided practical experience in firewall management and network traffic filtering.



