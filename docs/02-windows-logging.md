# 02 – Windows Logging: Audit Policy, Sysmon, Wazuh Agent

Goal: DC01 sends Security, Sysmon and PowerShell logs to Wazuh.

Default Windows logging misses most of what we need, so this step matters as much as the SIEM.

## 1. Audit policy (Group Policy on DC01)

Open **Group Policy Management** → edit **Default Domain Controllers Policy** →
`Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration > Audit Policies`

| Category | Subcategory | Setting |
|---|---|---|
| Account Logon | Audit Kerberos Service Ticket Operations | Success, Failure |
| Account Logon | Audit Kerberos Authentication Service | Success, Failure |
| Account Logon | Audit Credential Validation | Success, Failure |
| Logon/Logoff | Audit Logon | Success, Failure |
| Account Management | Audit Security Group Management | Success |
| Account Management | Audit User Account Management | Success, Failure |
| Detailed Tracking | Audit Process Creation | Success |

Also enable:

- `Administrative Templates > System > Audit Process Creation > Include command line in process creation events` → **Enabled**
- `Administrative Templates > Windows Components > Windows PowerShell > Turn on PowerShell Script Block Logging` → **Enabled**

Apply and verify:

```powershell
gpupdate /force
auditpol /get /category:*
```

## 2. Sysmon

1. Download Sysmon from Microsoft Sysinternals.
2. Download a community config. Good options are **SwiftOnSecurity/sysmon-config** (simple, well-commented) or **olafhartong/sysmon-modular** (more detailed).
3. Install from an admin PowerShell in the Sysmon folder:

```powershell
.\Sysmon64.exe -accepteula -i .\sysmonconfig-export.xml
```

Check it's logging: **Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational**.

## 3. Wazuh agent

In the Wazuh dashboard: **Agents → Deploy new agent → Windows**. Enter `<WAZUH_IP>` and the agent name `DC01`, then copy the PowerShell command it generates and run it on DC01 as admin. Using the generated command means the version always matches your server.

Start it:

```powershell
NET START WazuhSvc
```

## 4. Collect Sysmon + PowerShell channels

By default the agent only reads Application/Security/System. Edit
`C:\Program Files (x86)\ossec-agent\ossec.conf` and add inside `<ossec_config>`:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>

<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Restart:

```powershell
Restart-Service -Name wazuh
```

## 5. Verify

In the dashboard, DC01 should show **Active**. Under **Threat Hunting / Events**, filter `agent.name: DC01` and confirm you see events from all three channels (`data.win.system.channel`).

📸 **Screenshot:** agent active + Sysmon events → `screenshots/02-agent-events.png`
