# SC-200 Study Guide: Microsoft Certified: Security Operations Analyst Associate

A free, open study guide for the **Microsoft Certified: Security Operations Analyst Associate (SC-200)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full free lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide), where you can read every lesson free, [practice with explained questions](https://www.savemycert.com/practice/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide) and [take timed mock exams](https://www.savemycert.com/mocks/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Manage a security operations environment](#domain-1-manage-a-security-operations-environment)
  - [Domain 2: Respond to security incidents](#domain-2-respond-to-security-incidents)
  - [Domain 3: Perform threat hunting](#domain-3-perform-threat-hunting)
- [How to study for SC-200](#how-to-study-for-sc-200)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | SC-200 |
| Level | Associate |
| Questions | 40–60 |
| Time limit | 100 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & more |
| Exam fee | $165 (US; varies by country) |
| Valid for | 1 year (free renewal) |

Exam details change. Always confirm them in the official [Microsoft SC-200 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200) from Microsoft Learn.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Manage a security operations environment](#domain-1-manage-a-security-operations-environment) | 42% | 7 |
| 2 | [Respond to security incidents](#domain-2-respond-to-security-incidents) | 37% | 4 |
| 3 | [Perform threat hunting](#domain-3-perform-threat-hunting) | 21% | 2 |

That is 3 domains and 13 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Microsoft publishes each weight as a range (for example 30–35%). The figures here fall within those ranges, adjusted to add up to 100%.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the complete, free lesson.

### Domain 1: Manage a security operations environment

**Weight: 42%.** Configuring the SOC platform: Defender XDR notifications, automated investigation and attack disruption, Defender for Endpoint settings, policies and device groups, Sentinel automation rules and playbooks, Sentinel roles, retention tiers, workbooks and SOC optimization, data connectors and ingestion, and detections in both Defender XDR and Sentinel. Official weighting 40–45%.

- [ ] **Configure automation in Microsoft Defender XDR**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026), Configure automation for Microsoft Defender XDR and Microsoft Sentinel (Defender XDR part): Configure email notifications in Microsoft Defender XDR, including incidents, actions, and threat analytics; Configure alert notifications in Microsoft Defender XDR, including tuning, suppression, and correlation; Manage automated investigation and response capabilities in Microsoft Defender XDR; Configure automatic attack disruption in Microsoft Defender XDR.
  - 📖 Lesson: [Defender XDR Automation for SC-200: Email Notifications, Alert Tuning, Correlation, AIR and Attack Disruption](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-defender-xdr-automation-attack-disruption/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: Pick the setting by its job: notifications tell people, tuning filters alerts, correlation groups them, AIR and attack disruption respond.
  - Must know: Incident notification rules set severity per service or detection source; 'Send only one notification per incident' stops per-alert emails; RBAC limits rules to the device groups the owner can manage.
- [ ] **Configure Microsoft Defender for Endpoint**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026), Configure automation for Microsoft Defender XDR and Microsoft Sentinel (Defender for Endpoint part): Configure Microsoft Defender for Endpoint advanced features; Configure rules settings in Microsoft Defender for Endpoint; Configure custom data collection in Microsoft Defender for Endpoint; Configure security policies for Microsoft Defender for Endpoint, including attack surface reduction (ASR) rules; Configure and manage device groups, permissions, and automation levels in Microsoft Defender for Endpoint.
  - 📖 Lesson: [SC-200 Configure Microsoft Defender for Endpoint: Advanced Features, ASR Rules, Device Groups and Roles](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-configure-microsoft-defender-for-endpoint/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: Indicators, ASR rules, network protection and allow or block file all need Defender Antivirus in active mode; EDR in block mode helps passive mode but enforces none of them.
  - Must know: Restrict correlation to within scoped device groups gives each local SOC its own incident, but only for alerts correlated after the change.
- [ ] **Configure automation in Microsoft Sentinel**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026), Configure automation for Microsoft Defender XDR and Microsoft Sentinel (Sentinel part): Create and configure automation rules in Microsoft Sentinel; Create and configure Microsoft Sentinel playbooks.
  - 📖 Lesson: [SC-200 Microsoft Sentinel Automation: Automation Rules and Playbooks](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-microsoft-sentinel-automation-rules-playbooks/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: Use an automation rule's native actions (owner, status, severity, tags, tasks) before reaching for a playbook; playbooks are Logic Apps workflows with run charges.
  - Must know: The alert trigger offers only Run playbook and is the choice when an analytics rule doesn't create incidents; the rule's trigger must match the playbook's trigger.
- [ ] **Configure the Microsoft Sentinel SIEM and platform**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026): Specify Microsoft Sentinel roles; Manage data retention for XDR and Microsoft Sentinel tables, including Analytics, Data lake, and XDR tiers; Create and configure Microsoft Sentinel workbooks; Optimize the Microsoft Sentinel platform, including SOC optimization recommendations.
  - 📖 Lesson: [SC-200 Microsoft Sentinel Platform: Roles, Data Tiers, Retention, Workbooks and SOC Optimization](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-microsoft-sentinel-roles-retention-workbooks/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: Sentinel roles are cumulative: Reader views, Responder adds incident management, Contributor adds creating content and installing Content hub solutions.
  - Must know: Reader or Responder plus Workbook Contributor lets someone save workbooks without other write rights; guests who assign incidents also need Entra Directory Readers.
- [ ] **Ingest Windows security events into Microsoft Sentinel**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026), Ingest data into the Microsoft Sentinel SIEM and platform (first part): Select data connectors based on data source requirements, including Windows logs and security events; Configure collection of Windows Security events by using Windows Security Events via AMA, including data collection rules; Plan and configure collection of Windows Security events by using Windows Event Forwarding (WEF).
  - 📖 Lesson: [SC-200 Windows Security Events in Microsoft Sentinel: AMA, DCRs and WEF](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-ingest-windows-security-events-sentinel/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: Windows Security Events via AMA writes to SecurityEvent, the table built-in Windows security rules query; Windows Forwarded Events via AMA writes to WindowsEvent.
  - Must know: The Log Analytics agent (MMA) is retired; the Security Events via Legacy Agent connector is replaced by Windows Security Events via AMA.
- [ ] **Ingest Syslog, CEF, Azure activity, threat indicators and custom logs**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026), Ingest data into the Microsoft Sentinel SIEM and platform (second part): Plan and configure Syslog via AMA and Common Event Format (CEF) via AMA connectors; Configure collection of Azure activity logs by using Azure Policy and resource diagnostic settings; Ingest threat indicators into Microsoft Sentinel; Create custom log tables in the workspace to store ingested data.
  - 📖 Lesson: [SC-200 Sentinel Data Ingestion: Syslog, CEF, Azure Activity, Threat Intelligence and Custom Logs](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-sentinel-syslog-cef-threat-intelligence-custom-logs/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: CEF via AMA parses CEF into CommonSecurityLog; Syslog via AMA stores plain syslog as text in the Syslog table.
  - Must know: A forwarder must be an Azure VM or an Azure Arc-enabled server, and you must run Forwarder_AMA_installer.py so it listens on port 514 (UDP and TCP); the daemon hands off to AMA on local TCP 28330.
- [ ] **Configure detections**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026): Create custom detection rules by using Advanced Hunting in Microsoft Defender XDR; Manage custom detection rules in Microsoft Defender XDR; Configure and manage analytics rules in Microsoft Sentinel SIEM, including scheduled, near-real time (NRT), threat intelligence, and machine learning; Analyze attack vector coverage by using the MITRE ATT&CK matrix; Configure anomalies in Microsoft Sentinel.
  - 📖 Lesson: [SC-200 Configure Detections: Defender XDR Custom Detections, Sentinel Analytics Rules, MITRE ATT&CK and Anomalies](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-custom-detections-sentinel-analytics-rules/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: Custom detection queries return Timestamp (or TimeGenerated); on Defender for Endpoint tables also DeviceId and ReportId, kept through aggregations with arg_max.
  - Must know: Fixed custom detection frequencies have fixed lookbacks: 24 h → 30 days, 12 h → 48 h, 3 h → 12 h, 1 h → 4 h; Custom (run every 5 minutes to 14 days, with a separately configured lookback) is only for Sentinel-only data.

### Domain 2: Respond to security incidents

**Weight: 37%.** Investigating and remediating alerts and incidents across Defender for Office 365, Purview, Defender for Cloud, Defender for Cloud Apps, Entra ID, Defender for Identity and Sentinel; agentic AI with Security Copilot; multi-stage attacks and case management; Defender for Endpoint device response; and Microsoft 365 investigation with Purview Audit, Content search and Graph activity logs. Official weighting 35–40%.

- [ ] **Investigate and remediate alerts from Microsoft Defender workloads, Purview and Entra ID**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026), Respond to alerts and incidents in Microsoft Defender XDR (first part): Investigate and remediate threats by using Microsoft Defender for Office 365, including automatic attack disruption; Investigate and remediate threats or compromised entities identified by Microsoft Purview; Investigate and remediate alerts and incidents identified by Microsoft Defender for Cloud workload protections; Investigate and remediate security risks identified by Microsoft Defender for Cloud Apps; Investigate and remediate compromised identities that are identified by Microsoft Entra ID; Investigate and remediate security alerts from Microsoft Defender for Identity.
  - 📖 Lesson: [Investigating and Remediating Defender XDR Alerts for SC-200: Office 365, Purview, Defender for Cloud, Cloud Apps, Entra ID and Defender for Identity](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-investigate-defender-purview-entra-alerts/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: Soft delete hides a message from every folder but stays recoverable by the user; hard delete leaves only admin recovery. Without Search and Purge, add to remediation and approve on the Action center Pending tab.
  - Must know: AIR in Defender for Office 365 Plan 2 starts from the default alert policies; disabling or replacing one with a custom copy stops its investigations, while built-in tuning rules don't.
- [ ] **Investigate Sentinel incidents, complex attacks and cases, including with Security Copilot**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026), Respond to alerts and incidents in Microsoft Defender XDR (second part): Investigate and remediate alerts and incidents identified by Microsoft Sentinel; Investigate incidents by using agentic AI, including embedded Microsoft Security Copilot; Investigate complex attacks, such as multi-stage, multi-domain, and lateral movement; Manage security incidents by using case management.
  - 📖 Lesson: [SC-200 Sentinel Incidents, Security Copilot, Multistage Attacks and Case Management](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-sentinel-incidents-copilot-complex-attacks-cases/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: Onboarded Sentinel incidents are worked in Investigation & response > Incidents & alerts > Incidents; Azure portal support for Sentinel ends after March 31, 2027.
  - Must know: Microsoft incident creation rules don't work in the Defender portal: use alert tuning or automation rules, and don't key automation on incident titles once Defender XDR names incidents.
- [ ] **Respond to alerts and incidents in Microsoft Defender for Endpoint**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026): Investigate device timelines; Perform actions on the device, including live response and collecting investigation packages; Perform evidence and entity investigation; Investigate and remediate incidents identified by automatic attack disruption.
  - 📖 Lesson: [SC-200 Defender for Endpoint Response: Device Timelines, Live Response, Isolation and Attack Disruption](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-defender-for-endpoint-device-response-live-response/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: The device timeline shows 30 days by default, but a detailed export covers at most seven days; flag events and use the Flagged events filter to isolate an attack chain.
  - Must know: Hunt for related events opens advanced hunting around one event on the same device; from a technique entry it returns related events but not the technique itself.
- [ ] **Investigate Microsoft 365 activities to identify threats**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026): Investigate threats by using Microsoft Purview Audit; Investigate threats by using Content search in Microsoft Purview eDiscovery; Investigate threats by using Microsoft Graph activity logs.
  - 📖 Lesson: [SC-200 Microsoft 365 Investigations: Purview Audit, Content Search and Graph Activity Logs](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-purview-audit-content-search-graph-activity-logs/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: Audit records activity, Content search finds content, Graph activity logs record Graph API calls: match the tool to the question.
  - Must know: View-Only Audit Logs is least privilege for audit search; assign it in the Exchange admin center too for Search-UnifiedAuditLog.

### Domain 3: Perform threat hunting

**Weight: 21%.** Hunting with KQL: choosing tables and writing Advanced Hunting queries, interpreting threat analytics, hunting graphs and blast radius, Sentinel Graph entity relationships, Sentinel hunting queries, KQL jobs and summary rules in the data lake, and notebooks connected to the Sentinel MCP Server. Official weighting 20–25%.

- [ ] **Detect threats by using Microsoft Defender XDR**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026): Identify the appropriate table to use in a KQL query; Identify threats by using Kusto Query Language (KQL); Create Advanced Hunting queries; Interpret threat analytics in Microsoft Defender XDR; Create hunting graphs, including blast radius; Analyze relationships between entities by using Sentinel Graph.
  - 📖 Lesson: [Detecting Threats with Microsoft Defender XDR for SC-200: Advanced Hunting Tables, KQL, Threat Analytics, Hunting Graphs and Sentinel Graph](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-defender-xdr-advanced-hunting-kql-threat-analytics/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: Pick the table by the event: DeviceProcessEvents for launches, DeviceRegistryEvents for registry writes, DeviceLogonEvents for device sign-ins (including local accounts), IdentityLogonEvents for AD authentication on domain controllers.
  - Must know: IdentityQueryEvents is reading AD objects; IdentityDirectoryEvents is changing them; IdentityInfo holds account attributes such as Department.
- [ ] **Detect threats by using the Microsoft Sentinel platform**
  <br>Skills outline section (SC-200, skills measured as of October 21, 2026): Create and monitor hunting queries; Create and manage KQL jobs in Data lake; Create and manage Summary rule tables for querying; Hunt for threats by using Notebooks, including connection to the Sentinel MCP Server.
  - 📖 Lesson: [Detecting Threats on the Microsoft Sentinel Platform for SC-200: Hunting Queries, Bookmarks, Hunts, KQL Jobs, Summary Rules, Notebooks and the MCP Server](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-sentinel-hunting-queries-kql-jobs-summary-rules/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
  - Must know: N/A on the Hunting page means the query's data source isn't connected; 0 means it ran and found nothing.
  - Must know: Results delta and delta percentage always compare the last 24 hours with the 24 to 48 hours before; sort by percentage to surface small queries that suddenly multiplied.

## How to study for SC-200

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. Every lesson is free on the [SC-200 revision notes](https://www.savemycert.com/revision/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide).
2. **Practice straight after reading.** Answer [SC-200 practice questions](https://www.savemycert.com/practice/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [SC-200 mock exam](https://www.savemycert.com/mocks/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)** under the real time limit. Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [SC-200 cheat sheet](https://www.savemycert.com/cheat-sheet/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked SC-200 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Microsoft SC-200 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200): the official source (Microsoft Learn)
- [SC-200 certification overview](https://www.savemycert.com/certifications/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)
- [SC-200 revision notes](https://www.savemycert.com/revision/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide): every lesson, free to read
- [SC-200 practice questions](https://www.savemycert.com/practice/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide): with an explanation on every option
- [SC-200 mock exams](https://www.savemycert.com/mocks/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide): full-length and timed
- [SC-200 cheat sheet](https://www.savemycert.com/cheat-sheet/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Microsoft Learn. Microsoft Certified: Security Operations Analyst Associate and SC-200 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
