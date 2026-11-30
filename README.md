# Cybersecurity-Threat-Analysis

## Executive summary

This project examines a fictional organisation’s employee accounts, login activity, IP reputation, devices, and security alerts using a MySQL-oriented dataset. The supplied data records **238 login attempts** between **1 and 30 September 2026**: **159 successful (66.8%)** and **79 failed (33.2%)**.

Several records warrant investigation: 42 login attempts came from IP addresses labelled high risk, including two successful attempts; an inactive employee account had login activity; and six High or Critical alerts remain open or under investigation. These are **indicators for follow-up, not confirmation of a cyberattack or account compromise**.

> **Evidence note:** The supplied PDF is the project brief, while the ZIP contains source CSVs. No SQL scripts, saved query results, or completed findings report were included. Counts and percentages in this report are independently aggregated from the CSV data and should not be attributed to submitted SQL query outputs.

## Project scope and data

The project brief describes an investigation of login outcomes and timing, employee and device patterns, IP reputation, and security alerts. The ZIP contains five data tables:

| Dataset | Records | Purpose |
|---|---:|---|
| `employees.csv` | 18 | Employee, department, role, and employment status |
| `devices.csv` | 20 | Devices associated with employees |
| `login_logs.csv` | 238 | Login attempts, outcomes, timestamps, devices, and IP addresses |
| `ip_reputation.csv` | 12 | IP risk labels, countries, and reputation notes |
| `security_alerts.csv` | 15 | Alert severity, status, type, and timestamps |

The ZIP README describes this as fictional training data and cautions that high-risk labels are investigation indicators, not proof of an attack.

## Aggregate results

| Measure | Result | Interpretation |
|---|---:|---|
| Login attempts | 238 | Recorded from 1–30 September 2026 |
| Successful logins | 159 (66.8%) | More attempts succeeded than failed |
| Failed logins | 79 (33.2%) | Approximately one-third of recorded attempts failed |
| Employee accounts | 18 | 17 active and 1 inactive in the employee table |
| Devices | 20 | Employees 1002 and 1006 each have two devices represented in login activity |
| Security alerts | 15 | 5 Critical, 4 High, 3 Medium, and 3 Low |
| Alert status | 7 resolved; 8 open or investigating | Six of the unresolved alerts are High or Critical |
| High-risk IP activity | 42 attempts: 40 failed and 2 successful | Risk labels identify events to review; they do not establish malicious activity |
| Data quality | 1 login with a blank IP address | Login ID 239 cannot be matched to IP reputation data |

## Login outcomes by department

| Department | Attempts | Failed | Failure rate |
|---|---:|---:|---:|
| Finance | 47 | 23 | **48.9%** |
| HR | 45 | 18 | **40.0%** |
| IT | 58 | 21 | **36.2%** |
| Sales | 39 | 12 | **30.8%** |
| Operations | 33 | 4 | **12.1%** |
| Marketing | 16 | 1 | **6.2%** |
| **Overall** | **238** | **79** | **33.2%** |

Finance has the highest observed failure rate, followed by HR and IT. Department rates are descriptive: the files provide no context about expected login volume, user behavior, or department-specific systems that could explain the differences.

## Key findings

1. **High-risk IPs were associated with successful logins.** Two successful events match IPs labelled High Risk in the reputation table: login **181** for employee **1001** and login **193** for employee **1005**. Both should be checked against authentication and endpoint evidence. The available records do not show whether the activity was authorised.

2. **An inactive account has recorded login activity.** Employee **1017** is marked inactive, yet the logs show both successful and failed attempts for that account during September. Multiple failed attempts came from `185.220.101.7`, which is labelled High Risk. This merits prompt account-status and access review.

3. **Six High or Critical alerts remain unresolved.** Alert IDs **5001, 5002, 5004, 5007, 5009, and 5015** have Open or Investigating status. They concern Finance, HR, and IT accounts; two relate to employee 1017, and alert 5009 describes a successful login from a high-risk IP.

4. **Finance has the highest departmental failure rate.** Finance recorded 23 failed attempts out of 47 (48.9%), compared with the overall rate of 33.2%. HR and IT also exceed the overall rate. These counts identify where to begin review, but do not establish the cause of the failures.

5. **Failed attempts are concentrated among a small number of accounts.** Employees **1001** and **1011** have 12 failed attempts each, followed by employee **1005** with 10. Check these patterns alongside the related alert records and successful logins.

6. **The source data has a material gap for one login.** Login **239** has a blank IP address, preventing comparison with the IP reputation table. The README also notes that some data-quality issues are intentionally included in the training dataset.

## Recommendations

1. **Triage the six unresolved High/Critical alerts** (5001, 5002, 5004, 5007, 5009, 5015). Validate the associated account and event with the relevant employee, authentication records, and endpoint telemetry. Record the decision and resolution timestamp for each alert.

2. **Review successful high-risk-IP logins 181 and 193.** Correlate the IP and timestamp with identity-provider and endpoint records, confirm whether the users recognise the activity, and take account-protection steps if corroborating evidence supports them.

3. **Verify and restrict employee 1017’s account as appropriate.** Confirm whether the account should remain disabled, investigate the successful logins and repeated failed attempts, and review the two unresolved alerts (5004 and 5015).

4. **Examine repeat failures in Finance, HR, and IT**, starting with employees 1001, 1011, and 1005. Compare individual events with known user behavior and alerts before concluding whether the activity reflects user error, a process issue, or suspicious access attempts.

5. **Improve data completeness and alert reporting.** Resolve the missing IP on login 239 where source records permit, and report Open and Investigating alerts separately from Resolved alerts. Add documented definitions for working hours and reporting periods before using time-of-day or trend metrics to guide action.

## Limitations and metrics not established

- No SQL scripts, query outputs, or completed findings report were supplied. The figures here were calculated from the CSV data, not verified against the project team’s SQL execution.
- The project brief asks about weekday/hour patterns and changes over time. Those analyses are not included as saved project results; the period and login timestamps alone do not supply a defined baseline or validated trend interpretation.
- The brief does not define normal working hours, so this report does not classify logins as being inside or outside working hours.
- IP reputation labels are provided in the dataset but do not independently prove malicious intent or compromise.
- The alert records show statuses and timestamps, but no service target or investigation notes are provided to assess response performance or explain alert outcomes.
- One login has no IP address, limiting IP-based analysis for that event.

## Source files

- `October Intern - Group A file.pdf` — project brief and investigation questions.
- `October Intern - Group A.zip` — source CSV tables and README.

