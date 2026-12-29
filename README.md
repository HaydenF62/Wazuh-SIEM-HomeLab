# Wazuh SIEM Home Lab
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


I then added the Documents folder to the agent's 'ossec.conf' file with real-time monitoring, so changes are immediately reported instead of waiting for the 12-hour scheduled scan.

<img src="Screenshots/Configure_Screenshot.png" alt="Config settings showing enabled real-time monitoring for the vboxuser Documents folder">


To test the configuration, I created, edited, and deleted `test doc.txt` in the Documents folder. Wazuh raised an alert for each action, shown below.

<img src="Screenshots/Alerts_for_File_Integrity.png" alt="Alert Dashboard showing 'test doc.txt' being created, modified, and deleted">

| Action | Rule ID | Level |
|---|---|---|
| File added | 554 | 5 |
| File modified | 550 | 7 |
| File deleted | 553 | 7 |

## Detections

I wrote two custom rules in `local_rules.xml` on the Ubuntu VM.

### Rule 100101: Unauthorized User Creation

**What it detects:** A new user created by any account other than `vboxuser` (event 4720).

**MITRE ATT&CK:** T1136 (Create Account)

**How I tested it:** 
1. Created a second account on the Windows Server 2022 VM and added it to the **Administrators** group so it could have account creation privileges.
2. Signed in to second account and created a test user.
3. Confirmed rule 100101 alert fired in Wazuh dashboard.
4. Deleted the test user and removed the second account from the **Administrators** group.

```xml
<group name="windows,security,">
  <rule id="100101" level="8">
    <if_sid>60109</if_sid>
    <field name="win.system.eventID">^4720$</field>
    <field name="win.eventdata.subjectUserName" negate="yes">^vboxuser$</field>
    <description>New User Created From Unauthorized Account</description>
    <mitre>
      <id>T1136</id>
    </mitre>
  </rule>
</group>
```

<img src="Screenshots/New_User_Created_Alert.png" alt="Alert Dashboard showing a new user created by an unauthorized account on Windows Server 2022">

### Rule 100102: Repeated Failed Sign-ons

**What it detects:** Five failed sign-ons within 2 minutes (event 4625)

**MITRE ATT&CK:** T1110 (Brute Force)

**How I tested it:**
1. Loaded Windows Server 2022 VM to sign-on window.
2. Incorrectly typed my password in 5 times within 2 minutes.
3. Confirmed rule 100102 fired in Wazuh dashboard.
4. Repeated steps 1-3 for my Windows 10 agent.

```xml
<group name="windows,security,">
  <rule id="100102" level="10" frequency="5" timeframe="120">
    <if_matched_sid>60122</if_matched_sid>
    <field name="win.system.eventID">^4625$</field>
    <description>Multiple Failures Of Account Sign-on</description>
    <mitre>
      <id>T1110</id>
    </mitre>
  </rule>
</group>
```

<img src="Screenshots/Failed_Sign-on_Dashboard.png" alt="Alert Dashboard showing repeated failed sign-ons followed by rule 100102 on Windows Server 2022 and Windows 10 Desktop">

## Troubleshooting

**Server agent would not connect:** Switching the VMs to bridged networking fixed it.

**Manager VM was slow and froze:** Giving the Ubuntu VM that runs the Wazuh manager more CPU cores and memory helped with this issue.

## What I Learned

- How custom rules build on Wazuh's built-in rules. One of the rules adds a check for who created the account and the other counts frequent failed sign-ons.
- How to use frequency and timeframe in a rule, so repeated failed sign-ons within 120 seconds raise one higher-level alert instead of only separate low-level ones.
- How real-time monitoring reports file changes immediately instead of waiting for the scheduled scan.
- How bridged networking puts VMs on the same network, which allows my agents and manager to reach each other.

