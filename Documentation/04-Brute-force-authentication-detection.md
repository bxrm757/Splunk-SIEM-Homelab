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
  
### 3. Developing the SPL Brute Force Detection Query

### 4. Detection Results & Analysis

### 5. Authentication Event Correlation

## Key Takeaways
