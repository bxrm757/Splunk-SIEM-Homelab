# 01 - Windows Event Log Ingestion

## Project Overview

This lab focuses on configuring Splunk Enterprise to collect and index Windows Event Logs from a Windows 11 endpoint

The purpose of this exercise is to establish a foundation for security monitoring by collecting operating system, application, and authentication-related events

## Learning Objectives

- Configure local Windows Event Log collection
- Collect Security, System, and Application logs
- Store collected events in Splunk's main index
- Verify successful log ingestion using Search Processing Language (SPL)
- Develop an understanding of SIEM data collection and indexing

### 1. Configuring Windows Event Log Collection

- Splunk provides security for organizations by providing data collection, indexing, and alerts to allow organizations to monitor systems, identify problems, and detect security threats. 

### 2. Selecting Windows Event Log Channels 

- Data summaries can be filtered based on host (hostname/IP/FQDM), sources (file path/port), & source types (classification of data)
- Filtering searches using timeframes are a best practice & allow for more efficient searches
- Fast, verbose, & smart mode searches allow for various types of searches depending on specific needs of a search
  
### 3. Configuring the Splunk Index

- Events can be used to analyze data based on information and further filter searches
- Events contain various data such as timestamps, dates, IP address, ports, source type, & data information

### 4. Verifying Successful Log Ingestion

- Wildcard & Boolean operations can be used to further filter searches to optimize efficiency and analysis of searches

## Key Takeaways

- The intro to Splunk course has provided me with a foundational understanding of Splunk's tools and resources and how they are applicable in cybersecurity. I learned how Splunk organize and processes machine generated data, the importance of log analysis, and how SPL can be used to search and investigate events. This knowledge will serve as a foundation for cultivating practical skills in security monitoring, threat detection, and incident investigation throughout my Splunk SIEM home lab. 
