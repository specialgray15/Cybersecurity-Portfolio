# Splunk Security Log Analysis

**Platform:** TryHackMe – Splunk: Exploring SPL  
**Date Completed:** November 29, 2026  
**Status:** Completed – 100% (8/8 Tasks)  
**Difficulty:** Beginner

## Project Overview

Completed a guided, hands-on security log analysis lab using Splunk Enterprise and Search Processing Language (SPL). The exercise focused on analyzing Windows event logs, investigating process activity, identifying unusual VPN login behavior, and prioritizing potential security threats.

## Tools Used

- Splunk Enterprise
- Search Processing Language (SPL)
- Windows Event Logs
- Sysmon Logs
- VPN Logs
- IP Geolocation

## Investigation Methodology

1. Queried and analyzed 12,256 Windows log events.
2. Filtered events using IP addresses, destination ports, event IDs, and time ranges.
3. Examined source and target process activity.
4. Constructed timelines using process creation logs.
5. Used lookup tables to identify programs with elevated risk scores.
6. Analyzed VPN authentication activity to identify unusual login locations and times.

## SPL Commands Practiced

| Command | Purpose |
|---|---|
| fields | Retain relevant fields |
| table | Organize results into columns |
| top | Identify frequently occurring values |
| stats | Calculate and summarize data |
| reverse | Reverse the order of results |
| regex | Filter results using text patterns |
| iplocation | Identify geographic information associated with IP addresses |
| lookup | Enrich events with additional information |
| sort | Organize results by specified values |
| eval | Calculate and create fields |
| where | Filter results based on conditions |
| eventstats | Calculate statistics while retaining individual events |

## Key Findings

- Identified successful Windows logon events using Event ID 4624.
- Identified frequently occurring source process IDs.
- Investigated process execution and command-line activity.
- Identified anomalous VPN authentication locations.
- Identified an unusual VPN login occurring at 3:17 AM.
- Applied statistical analysis to identify deviations from normal user behavior.

## Skills Developed

- Security Information and Event Management (SIEM)
- Security Log Analysis
- SPL Query Construction
- Anomaly Detection
- User Behavior Analysis
- Process Activity Investigation
- Threat Detection
- Security Data Analysis

## Lessons Learned

This exercise demonstrated how security analysts transform raw event logs into actionable investigative findings. It reinforced the importance of establishing normal behavioral patterns, identifying deviations, and investigating suspicious activity before determining whether a threat exists.

The
