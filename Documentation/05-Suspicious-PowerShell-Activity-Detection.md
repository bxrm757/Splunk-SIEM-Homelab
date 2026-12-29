# Suspicious PowerShell Activity Detection Using Splunk

## 1. Project Overview

This project demonstrates the configuration, collection, and analysis of Windows PowerShell security events using Splunk Enterprise Free. The objective was to simulate potentially suspicious PowerShell execution techniques, collect the resulting event logs, and investigate execution patterns using Splunk Search Processing Language (SPL).

The lab was conducted on a Windows Home operating system, which does not natively provide the Local Group Policy Editor. To accommodate this limitation, PowerShell Script Block Logging and Module Logging were configured through the Windows Registry.

Additionally, because the Splunk Add Data interface was unavailable in the lab environment, Windows event logs were exported to CSV and ingested using the Splunk Command Line Interface (CLI).

The investigation focused on identifying encoded PowerShell execution, analyzing script block activity, and examining potentially suspicious execution patterns.

### Project Objectives

- Configure PowerShell security logging through Windows Registry policies.
- Generate controlled PowerShell execution activity.
- Collect Windows PowerShell Event IDs 4103 and 4104.
- Export Windows event logs into CSV format.
- Import security telemetry into Splunk Enterprise Free.
- Develop SPL queries to identify suspicious PowerShell activity.
- Analyze event frequency and execution patterns.
- Document investigation findings and security recommendations.

---

## 2. Lab Environment and Technologies

| Component | Description |
|---|---|
| Operating System | Windows Home |
| SIEM Platform | Splunk Enterprise Free |
| Scripting Environment | Windows PowerShell 5.1 |
| Log Collection | Windows Event Viewer |
| Logging Configuration | Windows Registry |
| Data Format | CSV |
| Data Ingestion | Splunk CLI |
| Query Language | Splunk Search Processing Language |
| MITRE ATT&CK | T1059.001: PowerShell |

### Relevant Windows Event IDs

| Event ID | Description |
|---|---|
| 4103 | PowerShell Module Logging |
| 4104 | PowerShell Script Block Logging |

These events provide visibility into PowerShell execution and support investigations involving potentially suspicious scripting activity.
![PowerShell Logging Configuration](../Screenshots/05-Screenshots/05-PowerShell-Logging-Configuration.png)
### Objective

Configure Windows PowerShell logging to capture script execution details for subsequent security analysis.

Because Windows Home does not normally include the Local Group Policy Editor, logging was configured through Windows Registry policy settings.

### Script Block Logging

The following registry location was configured:

**Registry Path:**

`HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging`

**Configuration:**

`EnableScriptBlockLogging = 1`

This configuration enables PowerShell Script Block Logging, allowing Windows to record executed script blocks through Event ID 4104.

### Module Logging

PowerShell Module Logging was configured using:

**Registry Path:**

`HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging`

**Configuration:**

`EnableModuleLogging = 1`

Module logging was configured to monitor all modules using the wildcard `*`.

### Configuration Verification

Both logging configurations were verified through PowerShell registry queries.

The resulting values confirmed:

- Script Block Logging: Enabled
- Module Logging: Enabled

**Screenshot: PowerShell Logging Configuration**

*Insert screenshot showing the registry configuration and verification results.*

---

## 4. PowerShell Activity Simulation

### Objective

Generate controlled PowerShell activity to simulate execution patterns commonly investigated during endpoint security monitoring.

The simulation included normal administrative commands, Base64-encoded PowerShell execution, and execution using noninteractive parameters.

### Normal PowerShell Execution

The following command was executed to establish a baseline:

`Write-Output "PowerShell Security Monitoring Test"`

The command executed successfully and displayed the expected output.

### Encoded PowerShell Execution

A harmless PowerShell command was converted into Base64 using UTF-16LE encoding.

The encoded command was subsequently executed using the `-EncodedCommand` parameter.

**Execution Pattern:**

`powershell.exe -NoProfile -EncodedCommand $encoded`

The command executed successfully and returned:

`Splunk PowerShell Detection Lab`

Encoded PowerShell commands are not inherently malicious. However, encoding may be used to obscure command contents, making this execution pattern relevant during security investigations.

### Noninteractive PowerShell Execution

An additional command was executed using the `-NoProfile` and `-NonInteractive` parameters.

These parameters are commonly used in legitimate automation but may also appear in suspicious execution activity.

The test completed successfully and returned the expected output.

**Screenshot: PowerShell Activity Simulation**

*Insert screenshot showing the simulated execution commands and their results.*

---

## 5. Windows Event Log Collection

### Objective

Verify that Windows successfully recorded the simulated PowerShell execution activity.

Windows Event Viewer was used to inspect the following log:

**Applications and Services Logs → Microsoft → Windows → PowerShell → Operational**

### Event Verification

Event ID 4104 was successfully identified.

The recorded event contained PowerShell script block text associated with the controlled simulation.

The event included:

- Event ID
- Timestamp
- PowerShell script block text
- ScriptBlock ID
- Event source

This confirmed that the configured logging policies were functioning and recording PowerShell execution activity.

### Security Significance

PowerShell Script Block Logging provides security analysts with visibility into executed script content.

This telemetry can assist investigations involving suspicious scripts, encoded commands, and potentially unauthorized PowerShell activity.

**Screenshot: Event ID 4104 Verification**

*Insert Event Viewer screenshot showing the recorded PowerShell script block.*

---

## 6. Splunk Log Ingestion

### Objective

Import collected PowerShell event logs into Splunk Enterprise Free for centralized analysis.

### Log Export

Windows PowerShell was used to extract Event IDs 4103 and 4104 from the PowerShell Operational log.

The collected events were exported into:

**PowerShell_Events.csv**

The CSV contained the following fields:

| Field | Description |
|---|---|
| TimeCreated | Event timestamp |
| Id | Windows Event ID |
| MachineName | Source computer |
| Message | PowerShell event details |

### Splunk CLI Ingestion

Because the Splunk Add Data interface was unavailable, the Splunk CLI was used to perform a one-time ingestion of the CSV file.

The file was imported into the `main` index using the `csv` source type.

### Ingestion Verification

The initial source-filtered search returned no results because Splunk retained the complete Windows file path as the source value.

A broader search was subsequently performed to identify the indexed data.

The investigation confirmed that **94 PowerShell events** were indexed and searchable at the initial verification checkpoint.

This demonstrated that the Splunk CLI could successfully ingest Windows event data without relying on the graphical Add Data interface.

**Screenshot: Splunk Log Ingestion Verification**

*Insert screenshot showing the CSV source and indexed event count.*

---

## 7. PowerShell Detection and Analysis

### Detection 1: PowerShell Event Distribution

**Objective:** Identify the distribution of PowerShell Module Logging and Script Block Logging events.

Events were grouped by Windows Event ID using SPL.

This analysis was designed to distinguish between module activity and script block execution.

**Screenshot: PowerShell Event Distribution**

*Insert event distribution screenshot.*

### Detection 2: Encoded PowerShell Execution

**Objective:** Identify PowerShell script blocks containing encoded execution indicators.

The SPL investigation searched for references to:

- `EncodedCommand`
- `FromBase64String`

### Detection Results

The search successfully identified **one Event ID 4104** containing the following execution pattern:

`powershell.exe -NoProfile -EncodedCommand $encoded`

The result demonstrated that Splunk could identify encoded execution indicators within collected PowerShell script block telemetry.

The detected activity originated from the controlled simulation and was not evidence of an actual compromise.

**Screenshot: Encoded PowerShell Detection**

*Insert screenshot showing the successful detection and matching event.*

### Detection 3: Suspicious PowerShell Keywords

**Objective:** Search for PowerShell execution patterns that may warrant further investigation.

The detection logic examined references to:

- `Invoke-Expression`
- `DownloadString`
- `IEX`

These indicators may appear in legitimate scripts or potentially malicious activity.

**Investigation status:** Final matching-event count not yet documented.

**Screenshot: Suspicious PowerShell Keyword Analysis**

*Insert screenshot showing the search results.*

### Detection 4: PowerShell Activity Timeline

**Objective:** Examine the frequency of PowerShell script block events over time.

A five-minute time interval was used to analyze the distribution of recorded execution activity.

This approach can help identify unusual concentrations of PowerShell execution.

**Investigation status:** Timeline interpretation pending final review.

**Screenshot: PowerShell Activity Timeline**

*Insert Splunk timeline visualization.*

### Detection 5: PowerShell Command Frequency

**Objective:** Identify recurring PowerShell script blocks and examine execution frequency.

The SPL analysis grouped script block messages and calculated their occurrence counts.

A subsequent screenshot showed **98 matching events** in the search scope, with 48 distinct message groups.

Because this count differed from the earlier ingestion verification, the results should be reconciled before reporting a final dataset total.

The command frequency analysis also revealed lengthy PowerShell script blocks associated with Windows configuration activity.

These events demonstrate why security analysts must distinguish routine operating system activity from genuinely suspicious execution.

**Screenshot: PowerShell Command Frequency Analysis**

*Insert screenshot showing grouped script block activity.*

---

## 8. MITRE ATT&CK Mapping

The simulated encoded PowerShell execution was mapped to the MITRE ATT&CK framework.

| Category | Classification |
|---|---|
| Tactic | Execution |
| Technique | Command and Scripting Interpreter |
| Sub-technique | T1059.001 |
| Technology | PowerShell |

### Security Relevance

PowerShell is a legitimate Windows administration tool that can also be abused by adversaries to execute commands and scripts.

Encoded execution is one potential indicator of suspicious behavior.

However, encoded commands should be evaluated alongside additional telemetry, including process creation events, user activity, and command execution context.

The observed encoded execution was intentionally generated as part of this controlled lab.

---

## 9. Investigation Findings

The investigation demonstrated several endpoint monitoring and security analysis capabilities.

### Confirmed Findings

1. **PowerShell Logging Configuration:** Script Block Logging and Module Logging were successfully configured through Windows Registry policies.

2. **Event Collection:** Windows successfully recorded PowerShell script block execution through Event ID 4104.

3. **Security Telemetry Ingestion:** PowerShell event logs were successfully exported and ingested into Splunk Enterprise Free.

4. **Encoded Execution Detection:** Splunk identified one script block containing an encoded PowerShell execution indicator.

5. **Command Frequency Analysis:** SPL was used to group and count recorded PowerShell script block messages.

### Investigation Limitations

Several limitations were identified during the project:

- The lab relied on manually exported Windows event logs rather than continuous collection.
- The Splunk Free environment did not provide scheduled alerting.
- Script Block Logging did not provide complete visibility into every process command-line argument.
- The dataset consisted primarily of controlled simulation activity and routine system-generated events.
- The investigation did not establish malicious activity or unauthorized system access.

These limitations demonstrate the importance of correlating multiple security data sources during endpoint investigations.

---

## 10. Security Recommendations

Based on the investigation, the following security improvements are recommended.

### Enable Detailed PowerShell Logging

Organizations should consider enabling Script Block Logging to improve visibility into PowerShell execution.

### Monitor Encoded Execution

Encoded PowerShell execution should be investigated when accompanied by additional suspicious indicators.

### Implement Process Creation Monitoring

Windows Security Event ID 4688 or Sysmon Event ID 1 can provide additional visibility into PowerShell process creation and command-line arguments.

### Centralize Security Telemetry

Collecting endpoint security events within a SIEM supports investigation, correlation, and historical analysis.

### Develop Behavioral Detection Rules

Detection logic should incorporate multiple indicators rather than relying exclusively on individual keywords.

---

## 11. Conclusion

This project demonstrated the configuration and investigation of PowerShell security telemetry using Windows Home and Splunk Enterprise Free.

By configuring Windows Registry logging policies, generating controlled PowerShell activity, exporting Windows event logs, and ingesting the resulting data through the Splunk CLI, the lab established a functional endpoint monitoring workflow.

The investigation successfully identified an encoded PowerShell execution indicator through Event ID 4104 and demonstrated the use of SPL for examining script block activity.

The project strengthened practical skills in Windows security administration, endpoint logging, SIEM data ingestion, SPL development, and security event investigation.

It also highlighted the importance of distinguishing potentially suspicious execution patterns from legitimate administrative activity.

**Overall, the lab demonstrates foundational Security Operations Center (SOC) investigation techniques using a resource-constrained Windows Home and Splunk Free environment.**
