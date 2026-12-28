# Wazuh SIEM HomeLab
VirtualBox Lab where I use Wazuh to monitor Windows Machines and create custom detection rules. I built this lab to give me hands-on practice with SOC basics, troubleshoot problems to gain a better understanding, and to utilize what I have learned in my courses. It runs in VirtualBox with Wazuh on an Ubuntu VM collecting logs from Windows Server 2022 and Windows 10 VMs. I enabled file integrity monitoring, and wrote custom rules for new user creation by unauthorized accounts and repeated failed sign-ons. This write-up covers my setup, how the detections work, the problems I solved along the way, and what I learned.

## Lab Setup

| Machine | Role | Resources / Network |
|---|---|---|
| Windows 11 host | Runs VirtualBox | 8 cores, 32 GB RAM |
| Ubuntu VM | Wazuh manager and dashboard | 4 cores, 8 GB RAM, Bridged |
| Windows Server 2022 VM | Wazuh agent | 4 cores, 8 GB RAM, Bridged |
| Windows 10 | Wazuh agent | 4 cores, 8 GB RAM, Bridged |

## File Integrity Monitoring

I configured Wazuh to monitor the Documents folder on Windows Server 2022, then created, edited and deleted `test doc.txt` to confirm each change raised an alert.


I then added the Documents folder was added to the agent's 'ossec.conf' file with real-time monitoring, so changes are immediately reported instead of waiting for the 12-hour scheduled scan.

<img src="Screenshots/Configure_Screenshot.png" alt="Config settings showing enabled real-time monitoring for the vboxuser Documents folder">


To test the configuration, I created, edited, and deleted `test doc.txt` in the Documents folder. Wazuh raised an alert for each action, shown below.

<img src="Screenshots/Alerts_for_File_Integrity.png" alt="Alert Dashboard showing 'test doc.txt' being created, modified, and deleted">

| Action | Rule ID | Level |
|---|---|---|
| File added | 554 | 5 |
| File modified | 550 | 7 |
| File deleted | 553 | 7 |
