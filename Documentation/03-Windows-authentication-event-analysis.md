# 03 - Windows Authentication Event Analysis

## Project Overview

This lab focuses on analyzing Windows authentication events using Splunk Enterprise and Windows Security Event Logs. Building on the previous Windows Event Log Ingestion exercise, this project examines successful and failed authentication attempts through Window Event IDs 4624 & 4625. This will develop practical experience using Search Processing Language (SPL) to identify authentication events, examine relevant security information, and investigate potential authentication failures

## Learning Objectives

- Identify successful Windows authentication events using Event ID 4624
- Identify failed Windows authentication attempts using Event ID 4625
- Develop proficiency in using SPL queries to search and filter Windows Security Event Logs
- Examine authentication-related fields, including account names, logon types, and failure codes
- Interpret authentication events to distinguish routine system activity from potentially suspicious behavior
- Develop foundational security monitoring and investigation sills relevant to SOC analyst responsibilities

### 1. Successful Logon Analysis (Event ID 4624)

- Accessed Splunk's Search & Reporting application to investigate successful Windows authentication events
- Executed an SPL query targeting Windows Security Event ID 4624 within the main index
- The search returned 225 successful login events within the selected 24-hour period
- Examined how Windows records successful authentication activity through Security Event Logs
- Developed an understanding of how Event ID 4624 can support authentication monitoring and help establish a baseline of normal system activity

### 2. Failed Logon Analysis (Event ID 4625)

- During Local Event Logs configuration, the following channels were selected to collected different activity
  - Security: Records authentication attempts, account management activities, and other security related events
  - System: Records operating system activity, system errors, and service-related events
  - Application: Records application-generated events, warnings, and errors
- Collecting these channels specifically provides broader visibility into endpoint activity and supports security monitoring and troubleshooting
  
### 3. Authentication Failure Investigation
- Explain
### 4. Results & Security Findings
-Explain
## Key Takeaways
- Explain
