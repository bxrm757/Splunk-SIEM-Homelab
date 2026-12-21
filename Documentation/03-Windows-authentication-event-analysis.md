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
![Successful Login Search](../Screenshots/03-Successful-Logins-Search.png)
### 2. Failed Logon Analysis (Event ID 4625)

- Performed a controlled authentication test to generate a failed logon event for analysis
- Executed an additional SPL query targeting Windows Security Event ID 4625 to identify failed authenticaiton attempts
- This search returned a single Event ID 4625 record
- Used SPL's table command to organize authentication-related fields, including timestamps, accounts names, logon types, failure reasons, & source addresses
- Gained experience identify8ing authentication failures and examining the information available for security investigations
![Failed Login Search](../Screenshots/03-Failed-Logins-Search.png)
### 3. Authentication Failure Investigation

- Expanded the Event ID 4625 record to examine detailed authentication information
- Identified Logon Type 2, indicating an interactive authentication attempt
- Examined the source IP address 127.0.0.1, which represents the local loopback interface
- Account name ending in $ indicating a Windows computer account
- Status code 0xC000006D indicates a general authentication failure
- Was able to search, identify, and evaluate the failed login attempt using various information from the event information
![Failed Login Attempt Investigation](../Screenshots/03-Failed-Login-Investigation.png)
### 4. Results & Security Findings

- Successfully identified and analyzed Windows Security Event IDs 4624 & 4625 using Splunk Enterprise
- Retrieved 225 successful authentication events and subsequently identified one failed authentication event
- Performed an in-depth investigation of the failed login attempt by expanding the Event ID 4625 record to examine details
- Recognized that an authentication failure does not automatically indicate malicious activity and requires additional context before drawing conclusions
  
## Key Takeaways
- Gained hands-on experience analyzing Windows authentication events using Splunk Enterprise and Search Processing Language (SPL)
- Developed an understanding of Windows Security Event IDs 4624 & 4625and their importance in security monitoring
- Practiced using SPL queries to search, filter, and organize authentication-related event data
- Learned how to interpret authentication fields, including logon types, account names, source IP addresses, and failure codes
- Strengthened investigative skills by examining a failed authentication event and evaluating its potential security implications
- Recognized the importance of analyzing security events within context rather than assuming that every authentication failure indicates malicious activity
