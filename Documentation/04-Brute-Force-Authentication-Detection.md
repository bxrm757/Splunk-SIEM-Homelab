# 04 - Brute Force Authentication Query 

## Project Overview

This section of the exercise focuses on developing a threshold-based detection query in Splunk Enterprise to identify repeated Windows Authentication failures that may indicate potential brute-force activity. 
Building on previous Windows Event Log ingestion and authentication analysis exercises, this lab demonstrates how Search Processing Language (SPL) can be used to identify suspicious authentication patterns, correlate security events, and evalute potential security threats

## Learning Objectives

- Develop a threshold-based SPL query to identify repeated Windows authentication failures
- Analyze Windows Security Event ID 4625 to identify failed logon attempts
- Understand how time-based event aggregation can support brute-force detection
- Correlate successful and failed authentication events using Windows Event IDs 4624 & 4625
- Evaluate authentication activity to distinguish potentially suspicious behavior from confirmed security incidents
- Develop practical detection engineering and security investigation skills
  
### 1. Windows Security Log Verfication

- Access Splunk Enterprise's Search & Reporting application to verify that Windows Security Event Logs were successfully ingested
- Executed an SPL query targeting the main index and WinEventLog:Security source type
- Confirmed that Windows Security events were available for searching and analysis
![Security Log Verification](../Screenshots/04-Verify-windows-security-log-collection.png)
### 2. Controlled Authentication Testing

- Performed a controlled authentication test on Windows 11 endpoint to generate failed authentication events
- Executed an SPL query targeting Windows Security Event ID 4625
- Identified four failed authentication events occurring within approximately six seconds
- Examined the timestamps, account identifiers, logon types, and source addresses associated with the events
![Failed Login Attempt](../Screenshots/04-Verify-failed-authentication-events.png)
### 3. Developing the SPL Brute Force Detection Query

- Developed a threshold-based SPL query to identify repeated failed authentication attempts
- Used the bin command to organize authentication events into five-minute intervals
- Applied the stats count command to calculate the number of failed authentication events associated with each account
- Established a detection threshold of three or more failed authentication events within a five-minute timeframe
- This detection logic was designed to identify authentication patterns requiring further security investigation
![Brute force detection SQL query events](../Screenshots/04-Brute-force-detection-query.png)
![Brute force detection SQL query statistics](../Screenshots/04-Brute-force-detection-statistics.png)
### 4. Detection Results & Analysis

- Identified three failed authentication events occurring within approximately six seconds
- The events shared the same computer account, Logon Type 2, and source address
- The observed event patter met the defined detection criteria of three failures within a five-minute interval
- The repeated authentication failures warranted additional investigation to determine their cause and security significance
![Successful Logins After Failure](../Screenshots/04-Investigate-successful-logons-after-failures.png)
### 5. Authentication Event Correlation

- Executed an SPL query targeting Windows Security Event IDs 4624 & 4625 to compare successful and failed authentication activity
- Organized authentication events chronologically to examine their sequnece
- Identified three failed interactive logons occurring within approximately six seconds
- Observed successful cached interactive and workstation unlock events approximately three seconds after the final failed authentication
- Compared authentication timestamps, account identifiers, logon types, and source addresses
- Determined that the available evidence was insufficient to establish a direct relationship that confirmed malicious activity
- Saved the findings as a report for future accessibility and proper documentation 
![Report](../Screenshots/04-Brute-force-detection-report.png)
## Key Takeaways

- Gained hands-on experience developing a threshold-based authentication detection using Splunk SPL
- Strengthened my understanding of Windows authentication events and their relevance to security monitoring
- Practiced using time-based aggregation to identify repeated authentication failures
- Developed experience correlating successful and failed authentication events to provide additional investigative context
- Learned the importance of examining security events critically rather than assuming that repeated failures automatically indicates malicious activity
- Established foundational detection engineering and SOC investigation skills that can be utilized in future exercises
