# SC-200 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: Security Operations Analyst Associate (SC-200)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [SC-200 practice questions](https://www.savemycert.com/practice/security-operations-analyst-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide) on SaveMyCert.

## Question 1

*Manage a security operations environment*

**A SOC lead wants the on-call analysts emailed about high-severity incidents in Microsoft Defender XDR. Large incidents often collect dozens of alerts, and the analysts complain that they get a separate email every time a new alert joins an incident they already know about. What should the lead configure?** Choose one.

- **a.** An incident notification rule for High severity with one notification per incident selected
- **b.** An action notification rule for automated actions with the Completed status selected
- **c.** An incident notification rule for High severity with the tenant-specific portal link included
- **d.** An alert tuning rule that resolves Low and Medium alerts in the server device groups

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Incident notification rules filter by alert severity, and the 'Send only one notification per incident' option stops a new email for every alert that joins the same incident.
- **b** ❌ Action notification rules email about response actions, not about new incidents, so analysts would miss incidents with no actions.
- **c** ❌ The tenant-specific portal link only adds a link with the tenant ID to the email; it doesn't reduce the number of emails per incident.
- **d** ❌ Alert tuning changes which alerts reach the queue; it doesn't control how many incident emails are sent, and resolving alerts loses real detections.

**The concept.** Incident email notification rules in Defender XDR are filtered by severity, source and device group, and can send one email per incident.

**Why this is correct.** The requirement is high-severity incidents only, with no repeat email for each new alert in the same incident. Both are settings of an incident notification rule (Settings > Microsoft Defender XDR > Email notifications > Incidents): the Alert severity filter and 'Send only one notification per incident'. The portal-link option changes the email content, action rules cover a different event, and alert tuning hides or resolves alerts rather than controlling notifications.

**How to reason it out**

1. Identify the event to notify on: new or updated incidents.
2. Pick the Incidents tab of Email notifications, not Actions or Threat analytics.
3. Set Alert severity to High and select 'Send only one notification per incident'.

> **Exam tip:** Too many incident emails: select 'Send only one notification per incident' on the incident notification rule.

</details>

📖 Learn this topic: [Defender XDR Automation for SC-200: Email Notifications, Alert Tuning, Correlation, AIR and Attack Disruption](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-defender-xdr-automation-attack-disruption/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 2

*Manage a security operations environment*

**Contoso has activated Microsoft Defender XDR Unified RBAC. A regional analyst holds the Manage security settings permission, but her role is scoped to the device groups for the EU offices only. She creates an incident notification rule and selects All device groups as its scope. Which incidents will the rule notify her about?** Choose one.

- **a.** Incidents from every device group, as the rule scope selects
- **b.** Incidents from every device group, with the device details redacted
- **c.** No incidents, because the rule needs the Global Administrator role
- **d.** Incidents from the EU device groups, and none from other groups

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Notification rules aren't evaluated tenant-wide for a scoped user; RBAC limits them to the device groups the user can manage.
- **b** ❌ Defender doesn't send redacted emails for out-of-scope groups; those incidents simply don't reach her.
- **c** ❌ Saving a notification rule doesn't need Global Administrator; the Manage security settings permission is enough.
- **d** ✅ With RBAC in use, a user can only create, edit, delete and receive notifications based on device groups they are allowed to manage.

**The concept.** Email notification rules respect RBAC device-group scoping.

**Why this is correct.** Configuring email notifications needs the Manage security settings permission (Security Administrator or higher with basic permissions). When role-based access control is in use, a user can create, edit, delete and receive notifications only for the device groups they are allowed to manage. Selecting All device groups doesn't widen her scope: she gets notifications for the EU groups only. She can save the rule, so the claim that Global Administrator is required is wrong.

**How to reason it out**

1. Note that she has Manage security settings, so she can create the rule.
2. Recall that RBAC scoping also applies to which notifications a user receives.
3. Conclude that the rule covers only her EU device groups.

> **Exam tip:** Notification rules never reach past the device groups the rule owner is allowed to manage.

</details>

📖 Learn this topic: [Defender XDR Automation for SC-200: Email Notifications, Alert Tuning, Correlation, AIR and Attack Disruption](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-defender-xdr-automation-attack-disruption/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 3

*Manage a security operations environment*

**A security manager wants an email whenever an isolation started automatically by Microsoft Defender XDR, such as by automatic attack disruption, doesn't succeed. Isolations that analysts start by hand, and isolations that work, must not send email. Which two settings should the manager choose in the notification rule? (Select TWO.)** Choose 2.

- **a.** Action source set to Manual
- **b.** Action status set to Failed
- **c.** Action source set to Automated
- **d.** Alert severity set to High on the Incidents tab
- **e.** Action status set to Completed

<details>
<summary>Show answer and explanation</summary>

**Answer: b, c**

- **a** ❌ Manual covers isolations that analysts start themselves, which the manager explicitly excludes.
- **b** ✅ The Action status field lets the rule fire only for failed actions, so successful isolations send nothing.
- **c** ✅ Automated response actions include automatic attack disruption and automated investigation and response, which is what the manager wants.
- **d** ❌ The Incidents tab notifies about incidents, not about the outcome of response actions.
- **e** ❌ Completed would email about isolations that worked, which the manager doesn't want.

**The concept.** Action notification rules (Email notifications > Actions) filter by action source, action, device group and status.

**Why this is correct.** Response-action notifications are configured on the Actions tab of Email notifications. Under Action source you choose manual, automated or both; automated covers automatic attack disruption and automated investigation and response. Under Action status you choose completed, failed or both. Automated plus Failed, with Isolate device in the action list, matches the requirement exactly.

**How to reason it out**

1. Pick the Actions tab: the event is a response action, not an incident.
2. Choose the action source: automated only.
3. Choose the action status: failed only.

> **Exam tip:** Action notifications: choose the source (manual/automated) and the status (completed/failed).

</details>

📖 Learn this topic: [Defender XDR Automation for SC-200: Email Notifications, Alert Tuning, Correlation, AIR and Attack Disruption](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-defender-xdr-automation-attack-disruption/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 4

*Manage a security operations environment*

**A company uses one Microsoft Defender tenant with device groups per region. Each region's analysts must keep access to only their own region's devices. When one attack touches devices in both the Europe and Asia groups, the merged incident is visible only to the global team, so regional analysts can't work it. What should you configure?** Choose one.

- **a.** Move the regional device groups to the top of the rank order
- **b.** Assign each regional user group to the other regions' device groups
- **c.** Turn on Hide potential duplicate device records for the tenant
- **d.** Turn on Restrict correlation to within scoped device groups

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Rank decides which group a device joins when it matches several rules; it has no effect on incident correlation or visibility.
- **b** ❌ This would let regional analysts work the merged incident, but it gives them access to other regions' devices, which the stated requirement rules out.
- **c** ❌ This hides duplicate device entries in the inventory; it doesn't change how alerts are grouped into incidents.
- **d** ✅ With this advanced feature on, alerts from different device groups are no longer merged into one incident, so each regional team gets an incident it can access and act on.

**The concept.** Restrict correlation to within scoped device groups is a Defender for Endpoint advanced feature that stops alerts from separate device groups being merged into one incident.

**Why this is correct.** The regional teams lack access because the incident contains alerts from a device group they can't see. Turning on Restrict correlation to within scoped device groups makes correlation stay inside each device group, so each region gets its own incident. Granting every team access to every group would also make the incident workable, but it breaks the regional scoping. Duplicate-record hiding and group rank don't affect correlation.

**How to reason it out**

1. Identify why the analysts are blocked: the incident spans device groups they can't access.
2. Recall the advanced feature that keeps correlation inside a device group.
3. Reject options that widen access instead of changing correlation.
4. Note that the setting affects future correlations only.

> **Exam tip:** Local SOCs blocked by cross-group incidents: restrict correlation to scoped device groups (at the cost of one big incident for the global SOC).

</details>

📖 Learn this topic: [SC-200 Configure Microsoft Defender for Endpoint: Advanced Features, ASR Rules, Device Groups and Roles](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-configure-microsoft-defender-for-endpoint/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 5

*Manage a security operations environment*

**A SOC uses Microsoft Sentinel. Every new incident generated by the 'Impossible travel' analytics rule must be assigned to the identity team lead and moved from New to Active as soon as it appears. The team wants no extra Azure Logic Apps cost for this. What should you configure?** Choose one.

- **a.** A playbook on the Microsoft Sentinel incident trigger that calls the Update incident action
- **b.** An automation rule on When incident is created with Assign owner and Change status actions
- **c.** An automation rule on When incident is updated with Assign owner and Change status actions
- **d.** An automation rule on When alert is created with Assign owner and Change status actions

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ This works, but a playbook is a Logic Apps workflow with its own run charges, which the requirement rules out when built-in actions already do the job.
- **b** ✅ Assigning an owner and changing status are built-in automation rule actions, so no Logic Apps workflow (and no Logic Apps cost) is involved, and the create trigger fires as the incident appears.
- **c** ❌ The update trigger fires when an existing incident changes, not when it is first created, so new incidents would wait for some later change.
- **d** ❌ Rules on the alert trigger offer only the Run playbook action, and alerts have no owner or incident status to set.

**The concept.** Automation rules handle simple incident triage (owner, status, severity, tags, tasks) without a playbook.

**Why this is correct.** The requirement is triage of new incidents with no Logic Apps cost. Automation rules include Assign owner and Change status as native actions, and the When incident is created trigger runs them the moment the incident exists. A playbook can do the same through Update incident but adds a Logic Apps workflow. The alert trigger supports only Run playbook, and the update trigger misses the creation event.

**How to reason it out**

1. Identify the event: a new incident appears.
2. Pick the trigger that matches it: When incident is created.
3. Check whether a built-in action covers the work: owner and status are native.
4. Reserve playbooks for logic the built-in actions can't express.

> **Exam tip:** Built-in actions first: owner, status, severity, tags and tasks need an automation rule, not a playbook.

</details>

📖 Learn this topic: [SC-200 Microsoft Sentinel Automation: Automation Rules and Playbooks](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-microsoft-sentinel-automation-rules-playbooks/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 6

*Manage a security operations environment*

**Tier 1 analysts at Fabrikam triage incidents in Microsoft Sentinel. They must change incident status, assign owners and add comments, but they must not create or edit analytics rules, workbooks or Content hub solutions. You will assign one built-in role on the Sentinel resource group and must follow least privilege. Which role should you assign?** Choose one.

- **a.** Microsoft Sentinel Responder
- **b.** Microsoft Sentinel Contributor
- **c.** Microsoft Sentinel Reader
- **d.** Microsoft Sentinel Playbook Operator

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Responder adds incident management (status, owner, comments) to the Reader permissions and nothing more, so it fits triage without content-editing rights.
- **b** ❌ Contributor manages incidents too, but it also creates and edits analytics rules and installs Content hub solutions, which the analysts must not do.
- **c** ❌ Reader can view data, incidents and workbooks but can't change an incident's status, owner or comments.
- **d** ❌ Playbook Operator lists, views and manually runs playbooks; it grants no incident management.

**The concept.** The three core Microsoft Sentinel roles are cumulative: Reader views, Responder also manages incidents, Contributor also creates and edits content.

**Why this is correct.** Changing status, assigning owners and commenting are incident management, which starts at Microsoft Sentinel Responder. Reader stops at viewing. Contributor would work, but it adds analytics rule, workbook and Content hub rights the analysts are explicitly denied, so it breaks least privilege. Playbook Operator is about running playbooks, not incidents.

**How to reason it out**

1. List the actions required: incident status, owner, comments.
2. Map them to the lowest role that includes incident management: Responder.
3. Check the forbidden actions: content editing belongs to Contributor.
4. Assign Responder at the Sentinel resource group.

> **Exam tip:** Read = Reader, manage incidents = Responder, build content = Contributor.

</details>

📖 Learn this topic: [SC-200 Microsoft Sentinel Platform: Roles, Data Tiers, Retention, Workbooks and SOC Optimization](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-microsoft-sentinel-roles-retention-workbooks/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 7

*Manage a security operations environment*

**A company runs 60 Windows Server virtual machines in Azure. The SOC wants their Security log events (sign-ins, process creation, group changes) in its Microsoft Sentinel workspace, stored in the table that the built-in Windows security analytics rules query. Which data connector should you use?** Choose one.

- **a.** Windows Forwarded Events via AMA
- **b.** Windows Firewall Events via AMA
- **c.** Security Events via Legacy Agent
- **d.** Windows Security Events via AMA

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This connector collects events forwarded to a Windows Event Collector and writes them to WindowsEvent, so rules written for SecurityEvent don't match them.
- **b** ❌ This connector collects Windows Defender Firewall logs, not the Security event log.
- **c** ❌ This connector depends on the Log Analytics agent (MMA), which is retired; new collection uses the Azure Monitor Agent.
- **d** ✅ This connector uses the Azure Monitor Agent and a data collection rule and writes to the SecurityEvent table, which the built-in Windows security rules query.

**The concept.** Choosing the Sentinel connector for Windows Security log events.

**Why this is correct.** Windows Security Events via AMA is the connector for the Security event log on Azure VMs and Arc-enabled servers. It deploys the Azure Monitor Agent through a data collection rule and lands events in SecurityEvent, the table most built-in Windows security content queries. The forwarded-events connector lands in WindowsEvent, the legacy connector relies on the retired MMA, and the firewall connector collects a different log.

**How to reason it out**

1. Identify the source: the Security event log on each server.
2. Identify the required destination table: SecurityEvent.
3. Pick the AMA-based connector that writes there.
4. Discard options tied to the retired agent or other logs.

> **Exam tip:** Security log on the server itself → Windows Security Events via AMA → SecurityEvent table.

</details>

📖 Learn this topic: [SC-200 Windows Security Events in Microsoft Sentinel: AMA, DCRs and WEF](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-ingest-windows-security-events-sentinel/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 8

*Manage a security operations environment*

**A company's perimeter firewalls emit messages with a header that names the device vendor, product and event class, followed by key=value extensions. The SOC wants these events in Microsoft Sentinel with fields such as DeviceVendor, SourceIP and DestinationPort already split into columns. Which data connector should you configure on the Linux forwarder?** Choose one.

- **a.** The Syslog via AMA connector with default settings
- **b.** The Common Event Format (CEF) via AMA connector
- **c.** The Custom Logs via AMA connector and a new table
- **d.** The Windows Security Events via AMA connector

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Syslog via AMA writes to the Syslog table, which keeps the CEF payload as one SyslogMessage string instead of separate fields.
- **b** ✅ CEF via AMA parses the CEF header and extensions into the CommonSecurityLog table, where DeviceVendor, SourceIP and DestinationPort are columns.
- **c** ❌ Custom Logs via AMA is for text-file logs; it would store raw lines in a _CL table and leave the parsing to you.
- **d** ❌ This connector collects Windows Security event log channels into SecurityEvent; it doesn't accept syslog messages from network appliances.

**The concept.** CEF is a syslog-carried format that Sentinel parses into CommonSecurityLog when it is collected by the CEF via AMA connector.

**Why this is correct.** The message description (vendor/product/event class header plus key=value extensions) is Common Event Format. The CEF via AMA connector installs the Azure Monitor Agent with a DCR whose stream is Microsoft-CommonSecurityLog, so the fields land as columns. Syslog via AMA would store the same message as text in the Syslog table.

**How to reason it out**

1. Recognise the message shape: a CEF header and extensions.
2. Match the format to its connector: CEF via AMA.
3. Know the destination: CommonSecurityLog has the parsed columns.

> **Exam tip:** CEF messages go through CEF via AMA into CommonSecurityLog; plain syslog goes through Syslog via AMA into Syslog.

</details>

📖 Learn this topic: [SC-200 Sentinel Data Ingestion: Syslog, CEF, Azure Activity, Threat Intelligence and Custom Logs](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-sentinel-syslog-cef-threat-intelligence-custom-logs/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 9

*Respond to security incidents*

**A phishing message was delivered to 300 mailboxes. The SOC wants the messages out of every visible mail folder, including Deleted Items, but users must still be able to recover a message themselves if the verdict turns out to be wrong. Which Threat Explorer action should the analyst take?** Choose one.

- **a.** Soft delete
- **b.** Move to deleted items
- **c.** Hard delete
- **d.** Move to junk folder

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Soft delete moves the message to the Recoverable Items\Deletions folder: it leaves the folders users browse and stays recoverable by the user and admins.
- **b** ❌ The message would still sit in the user's Deleted Items folder, which the requirement says must be emptied of it.
- **c** ❌ Hard delete purges the message; only admins can bring it back through single-item recovery, so users can't recover it themselves.
- **d** ❌ Junk Email is a visible folder, so users could still open the phishing message.

**The concept.** Defender for Office 365 email remediation actions differ in where the message ends up and who can recover it.

**Why this is correct.** Soft delete moves a message to Recoverable Items\Deletions, out of every folder the user browses, and the user or an admin can still recover it. Hard delete purges it, leaving only admin single-item recovery. Move to deleted items and Move to junk folder keep the message in a folder the user can open.

**How to reason it out**

1. List the requirement: no visible folder, user-recoverable.
2. Rule out actions that leave the message in Inbox, Junk or Deleted Items.
3. Choose between soft and hard delete by who can recover the message.

> **Exam tip:** Out of sight but user-recoverable = soft delete; gone except for admin recovery = hard delete.

</details>

📖 Learn this topic: [Investigating and Remediating Defender XDR Alerts for SC-200: Office 365, Purview, Defender for Cloud, Cloud Apps, Entra ID and Defender for Identity](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-investigate-defender-purview-entra-alerts/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 10

*Respond to security incidents*

**A Tier 1 analyst with the Security Operator role finds a malicious campaign in Threat Explorer and wants to remediate it. The analyst doesn't hold the Search and Purge role, and company policy says a Tier 2 lead must sign off every mailbox deletion. How should the remediation reach the lead?** Choose one.

- **a.** The analyst adds the messages to a remediation, and the lead approves it on the Action center Pending tab
- **b.** The analyst soft deletes the messages, and the lead reviews them on the Action center History tab
- **c.** The analyst submits the messages to Microsoft, and the lead approves them on the Submissions page
- **d.** The analyst starts an automated investigation, and the lead approves it on the Investigations page

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is the two-step approval flow: messages go into a remediation container and someone with Search and Purge approves it from Pending.
- **b** ❌ Without Search and Purge the analyst can't execute the deletion directly, and History shows completed actions rather than waiting for sign-off.
- **c** ❌ Submissions send samples to Microsoft for analysis; they don't create a deletion that a lead approves.
- **d** ❌ An automated investigation isn't needed here; the manual remediation the analyst created is approved in the Action center, not from the Investigations list.

**The concept.** Manual email remediation supports direct approval and two-step approval.

**Why this is correct.** People without the right permissions, or who need sign-off, use 'add to remediation'. The targeted emails go into a remediation container that appears on the Action center Pending tab; a second person who holds the Search and Purge role approves it, and the action then moves to History. Submissions and automated investigations are different workflows.

**How to reason it out**

1. Note that the analyst can't approve deletions (no Search and Purge).
2. Recall the two-step approval: add to remediation, then approve.
3. Find where pending manual remediations wait: Action center > Pending.

> **Exam tip:** No Search and Purge, or sign-off required: add to remediation, then approve from the Action center Pending tab.

</details>

📖 Learn this topic: [Investigating and Remediating Defender XDR Alerts for SC-200: Office 365, Purview, Defender for Cloud, Cloud Apps, Entra ID and Defender for Identity](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-investigate-defender-purview-entra-alerts/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 11

*Respond to security incidents*

**A company licensed for Microsoft Defender for Office 365 Plan 1 wants to see which users clicked a phishing URL after the message was delivered, and to group related messages into campaigns. What does the SOC need?** Choose one.

- **a.** The Malware view in Real-time detections, with the delivery location filter set to Inbox
- **b.** Defender for Office 365 Plan 1 with Safe Links click tracking turned on for recipients
- **c.** Defender for Office 365 Plan 2, which adds Threat Explorer and its extra views
- **d.** The Phish view in Real-time detections, filtered on the clicked URL and campaign

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The Malware view lists malware detections at delivery; it doesn't show clicks or campaigns.
- **b** ❌ Safe Links is already part of Plan 1, but the click and campaign views needed for the investigation are only in Threat Explorer.
- **c** ✅ URL clicks and Campaigns are Threat Explorer views, and Threat Explorer comes with Plan 2.
- **d** ❌ Real-time detections (Plan 1) shows detections at delivery time and has no URL clicks or Campaigns view.

**The concept.** Real-time detections (Plan 1) and Threat Explorer (Plan 2) share views, but Threat Explorer adds more.

**Why this is correct.** Threat Explorer has every capability of Real-time detections plus more views, filters and actions. The URL clicks and Campaigns views exist only in Threat Explorer, and Real-time detections shows detections at delivery time only, not post-delivery activity such as clicks. Threat Explorer requires Defender for Office 365 Plan 2.

**How to reason it out**

1. Identify the data needed: post-delivery clicks and campaigns.
2. Recall which tool has the URL clicks and Campaigns views.
3. Map the tool to its license: Threat Explorer = Plan 2.

> **Exam tip:** Clicks, campaigns and post-delivery activity live in Threat Explorer, which needs Defender for Office 365 Plan 2.

</details>

📖 Learn this topic: [Investigating and Remediating Defender XDR Alerts for SC-200: Office 365, Purview, Defender for Cloud, Cloud Apps, Entra ID and Defender for Identity](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-investigate-defender-purview-entra-alerts/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 12

*Respond to security incidents*

**Contoso onboarded its Microsoft Sentinel workspace to the Microsoft Defender portal last month. A new analyst asks where to triage the incidents that Contoso's scheduled analytics rules create, now that the team no longer opens Sentinel in the Azure portal. Where should the analyst work?** Choose one.

- **a.** Investigation & response > Hunting > Custom detection rules
- **b.** Investigation & response > Hunting > Advanced hunting
- **c.** Investigation & response > Incidents & alerts > Incidents
- **d.** Microsoft Sentinel > Threat management > Incidents

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Custom detection rules is where detections are written and managed; the incidents they raise are triaged elsewhere.
- **b** ❌ Advanced hunting is where the Azure portal's Logs page moved; it runs queries rather than hosting the incident queue.
- **c** ✅ After onboarding, Microsoft Sentinel incidents join the unified incident queue together with Defender XDR incidents.
- **d** ❌ The Sentinel section's Threat management group holds tools such as workbooks and hunting; after onboarding, Sentinel's Incidents page maps to the unified queue under Investigation & response.

**The concept.** In the Defender portal, Sentinel incidents are worked in the unified incident queue.

**Why this is correct.** Once a workspace is onboarded, the Azure portal's Incidents page maps to Investigation & response > Incidents & alerts > Incidents in the Defender portal. Sentinel and Defender XDR incidents share one queue, are enriched with Defender signals, and open into the same attack story and entity pages. The Microsoft Sentinel section keeps tools such as workbooks and hunting under Threat management, but no separate incident queue.

**How to reason it out**

1. Note that the workspace is onboarded to the Defender portal.
2. Recall that the Azure portal's Incidents page maps to the unified queue.
3. Open Investigation & response > Incidents & alerts > Incidents.

> **Exam tip:** Onboarded to Defender? Sentinel incidents live in the one unified Incidents queue.

</details>

📖 Learn this topic: [SC-200 Sentinel Incidents, Security Copilot, Multistage Attacks and Case Management](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-sentinel-incidents-copilot-complex-attacks-cases/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 13

*Respond to security incidents*

**While reviewing two weeks of activity on a compromised laptop's device timeline, an analyst finds about a dozen events that make up the attack chain. She wants to come back later, see only those events in the timeline and export them for the incident report. What should she do?** Choose one.

- **a.** Switch the Data type filter to Techniques, then export
- **b.** Flag each event, then turn on the Flagged events filter
- **c.** Select Hunt for related events on each, then save each query
- **d.** Add a device tag, then filter the timeline by that tag

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The Techniques data type shows MITRE ATT&CK technique entries, not the specific events she picked.
- **b** ✅ Event flags mark timeline events for follow-up; the Flagged events filter then shows only them, and you can sort, filter and export them.
- **c** ❌ Hunt for related events opens an advanced hunting query around one event; it doesn't mark events inside the timeline.
- **d** ❌ Device tags group devices, not individual events, so a tag can't isolate a dozen events inside one timeline.

**The concept.** Event flags in the Defender for Endpoint device timeline.

**Why this is correct.** The device timeline lets an analyst flag any event with the flag icon. Turning on Flagged events under Filters then shows only the flagged events, which can be sorted, filtered and exported, which is how analysts build a clean breach timeline. Device tags work at device level, Hunt for related events leaves the timeline for advanced hunting, and the Techniques data type shows technique entries rather than chosen events.

**How to reason it out**

1. Note the need: mark specific events inside one device's timeline.
2. Recall that the timeline has a per-event flag column.
3. Use the Flagged events filter to show only those events, then export them.

> **Exam tip:** Build a breach timeline by flagging events and filtering on Flagged events.

</details>

📖 Learn this topic: [SC-200 Defender for Endpoint Response: Device Timelines, Live Response, Isolation and Attack Disruption](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-defender-for-endpoint-device-response-live-response/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 14

*Respond to security incidents*

**Fabrikam is onboarding three SOC analysts who will search the Microsoft Purview audit log during investigations and export the results to CSV. Fabrikam applies least privilege: the analysts must not be able to change how the audit log is configured. Which role should you assign to the analysts in the Microsoft Purview portal?** Choose one.

- **a.** View-Only Audit Logs
- **b.** View-Only Case
- **c.** Audit Logs
- **d.** View-Only Retention Management

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ View-Only Audit Logs is enough to run audit searches and export the results, with no rights to change audit configuration.
- **b** ❌ View-Only Case lets the holder view eDiscovery cases they are a member of; it does not grant audit log search.
- **c** ❌ Audit Logs lets the holder search the audit log, but it also carries audit management rights, which is more than the analysts need.
- **d** ❌ View-Only Retention Management lets the holder view retention policies and labels; it does not include searching the audit log.

**The concept.** Searching the unified audit log needs the Audit Logs or View-Only Audit Logs role.

**Why this is correct.** Microsoft Learn states that searching the audit log in the Microsoft Purview portal requires the Audit Logs or View-Only Audit Logs role (or a custom role group that contains one of them). Both allow searching and exporting; the view-only variant omits the right to turn auditing on or off, so it satisfies least privilege. View-Only Retention Management covers retention policies and View-Only Case covers eDiscovery cases, so neither can search the audit log, view-only or not.

**How to reason it out**

1. Identify the task: search and export audit records only.
2. Find the roles that grant audit search at all: Audit Logs and View-Only Audit Logs.
3. Discard view-only roles from other solutions, which can't search the audit log.
4. Apply least privilege and choose the view-only audit role.

> **Exam tip:** Search-only audit access = View-Only Audit Logs.

</details>

📖 Learn this topic: [SC-200 Microsoft 365 Investigations: Purview Audit, Content Search and Graph Activity Logs](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-purview-audit-content-search-graph-activity-logs/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 15

*Respond to security incidents*

**A phishing campaign keeps arriving from one external domain. The SOC wants Microsoft to analyse a sample, and every future message from that domain blocked until an analyst removes the block by hand. What should the analyst do on the Submissions page?** Choose one.

- **a.** Submit the message as should have been blocked, choose a specific removal date of 90 days from today, and block the domain
- **b.** Submit the message as should have been blocked, choose to block the sender's domain, and set the entry to Never expire
- **c.** Submit the message as should have been blocked, choose to block the URLs in it, and set the entry to Never expire
- **d.** Submit the message as should have been blocked, choose to block the sender's domain, and keep the default expiry

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A specific date can be at most 30 days from today, and a dated entry still expires without anyone removing it.
- **b** ✅ The submission sends the sample to Microsoft, the block option creates a Tenant Allow/Block List entry, and Never expire keeps it until removed.
- **c** ❌ An email submission offers only a sender or domain block; blocking a URL takes a separate URL submission, and it would still let new messages from the domain with different links arrive.
- **d** ❌ The default for the block entry is 30 days, so the block would lift on its own.

**The concept.** Admin submissions can create Tenant Allow/Block List block entries with a chosen lifetime.

**Why this is correct.** When you submit a message as 'Should have been blocked', you can select 'Block all emails from this sender or domain', which creates a block entry in the Tenant Allow/Block List. 'Remove block entry after' defaults to 30 days and also offers Never expire or a specific date of up to 30 days. Only Never expire keeps the block until someone removes it, and a domain block (not a URL block) covers every message from the domain.

**How to reason it out**

1. Pick the submission type: should have been blocked.
2. Pick what to block: the sender's domain, not the URL.
3. Pick the lifetime: the default is 30 days, so choose Never expire.

> **Exam tip:** Block from a submission: the entry defaults to 30 days; choose Never expire for a block that stays until removed.

</details>

📖 Learn this topic: [Investigating and Remediating Defender XDR Alerts for SC-200: Office 365, Purview, Defender for Cloud, Cloud Apps, Entra ID and Defender for Identity](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-investigate-defender-purview-entra-alerts/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 16

*Respond to security incidents*

**Before onboarding to the Microsoft Defender portal, a SOC used Microsoft incident creation rules in Microsoft Sentinel so that low-severity Microsoft Defender for Identity alerts never became incidents they had to work. After onboarding, those rules no longer apply. The SOC wants the same outcome without writing new detections. Which two methods should the SOC use? (Select TWO.)** Choose 2.

- **a.** Alert tuning rules in the Defender portal that match those alerts
- **b.** Automation rules that close incidents containing only those alerts
- **c.** Source-signal exclusions on the Advanced multistage attack detection rule
- **d.** Microsoft incident creation rules re-created in the Defender portal
- **e.** Data collection rule transformations that drop rows from SecurityAlert

<details>
<summary>Show answer and explanation</summary>

**Answer: a, b**

- **a** ✅ Microsoft recommends alert tuning in the Defender portal to keep the alert filtering that incident creation rules used to provide.
- **b** ✅ Automation rules can suppress or close the incidents you don't want, which is the other documented replacement.
- **c** ❌ That is the Fusion rule, which is disabled after onboarding and never filtered single-product alerts anyway.
- **d** ❌ Microsoft incident creation rules aren't supported in the Defender portal, which has its own incident creation engine.
- **e** ❌ Defender XDR alerts and incidents don't arrive through a data collection rule, so a transformation can't stop the incidents.

**The concept.** Replacing Microsoft incident creation rules after onboarding to the Defender portal.

**Why this is correct.** To avoid duplicate incidents, the Microsoft incident creation rules setting is turned off for Defender XDR-integrated products, and these rules aren't supported in the Defender portal at all. Microsoft documents two ways to keep their filtering: alert tuning in the Defender portal and Sentinel automation rules that suppress or close unwanted incidents. Fusion is disabled after onboarding, and a DCR transformation doesn't sit in the path of Defender XDR alerts.

**How to reason it out**

1. Recognise that incident creation rules stop working in the Defender portal.
2. List the documented replacements for their filtering role.
3. Choose alert tuning and automation rules that close the incidents.

> **Exam tip:** Lost your incident creation rules? Filter with alert tuning, or close the incidents with automation rules.

</details>

📖 Learn this topic: [SC-200 Sentinel Incidents, Security Copilot, Multistage Attacks and Case Management](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-sentinel-incidents-copilot-complex-attacks-cases/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 17

*Perform threat hunting*

**A Fabrikam analyst reads a report that attackers run certutil.exe with the -urlcache switch to download payloads. She wants every launch of certutil.exe on onboarded Windows devices in the last seven days, with the full command line of each launch. Which advanced hunting table should she query?** Choose one.

- **a.** DeviceEvents
- **b.** DeviceFileEvents
- **c.** DeviceImageLoadEvents
- **d.** DeviceProcessEvents

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This table mixes many event types raised by security controls such as Defender Antivirus and exploit protection; it isn't the process-creation log.
- **b** ❌ This table records file creation and modification, so it could show the downloaded payload but not each launch of the tool with its arguments.
- **c** ❌ This table records DLL loads into processes, not process launches and their command lines.
- **d** ✅ Process creation events land here, with FileName and ProcessCommandLine for every launch.

**The concept.** Each Defender for Endpoint event family has its own table; process creation is in DeviceProcessEvents.

**Why this is correct.** A process launch, its arguments (ProcessCommandLine) and its parent (the InitiatingProcess columns) are written to DeviceProcessEvents. DeviceFileEvents would show what certutil wrote to disk, DeviceImageLoadEvents which DLLs it loaded, and DeviceEvents holds miscellaneous security-control events, but none of them gives one row per launch with the command line.

**How to reason it out**

1. Name the activity: a program being started.
2. Map program starts to the process-creation table.
3. Filter FileName for certutil.exe and read ProcessCommandLine.

> **Exam tip:** Something was started? DeviceProcessEvents. Something was written? DeviceFileEvents.

</details>

📖 Learn this topic: [Detecting Threats with Microsoft Defender XDR for SC-200: Advanced Hunting Tables, KQL, Threat Analytics, Hunting Graphs and Sentinel Graph](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-defender-xdr-advanced-hunting-kql-threat-analytics/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 18

*Perform threat hunting*

**Contoso suspects that malware on several devices persists by adding a value under the HKLM Run key. The malware writes the value directly through Windows APIs instead of launching reg.exe. Which query returns these writes?** Choose one.

- **a.** ```kql
DeviceEvents
| where ActionType == "RegistryValueSet"
| where RegistryKey endswith @"\CurrentVersion\Run"
```
- **b.** ```kql
DeviceFileEvents
| where ActionType == "FileModified"
| where FolderPath endswith @"\CurrentVersion\Run"
```
- **c.** ```kql
DeviceRegistryEvents
| where ActionType == "RegistryValueSet"
| where RegistryKey endswith @"\CurrentVersion\Run"
```
- **d.** ```kql
DeviceProcessEvents
| where FileName =~ "reg.exe"
| where ProcessCommandLine contains @"CurrentVersion\Run"
```

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ RegistryValueSet isn't one of the action types in DeviceEvents; registry creation and modification have their own table.
- **b** ❌ A registry key isn't a file system path; DeviceFileEvents never records registry values.
- **c** ✅ Registry writes made by any process, through an API or a tool, are recorded in DeviceRegistryEvents with the RegistryValueSet action type.
- **d** ❌ This only catches writes made by launching reg.exe; the stem says the malware writes the value through Windows APIs, so no reg.exe process exists.

**The concept.** Registry changes are hunted in DeviceRegistryEvents, whichever process makes them.

**Why this is correct.** DeviceRegistryEvents records the creation and modification of registry entries, with ActionType values such as RegistryValueSet and columns such as RegistryKey, RegistryValueName and RegistryValueData. Because the event comes from the sensor watching the registry, it is logged whether the change came from reg.exe, PowerShell or a direct API call. Searching reg.exe command lines misses API writes, and the file and miscellaneous tables don't hold this action type.

**How to reason it out**

1. Notice the constraint: the value is written without reg.exe.
2. Rule out anything that depends on a process command line.
3. Pick the table built for registry entries and filter on RegistryValueSet and the Run key.

> **Exam tip:** Registry persistence lives in DeviceRegistryEvents, not in the command line of reg.exe.

</details>

📖 Learn this topic: [Detecting Threats with Microsoft Defender XDR for SC-200: Advanced Hunting Tables, KQL, Threat Analytics, Hunting Graphs and Sentinel Graph](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-defender-xdr-advanced-hunting-kql-threat-analytics/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 19

*Perform threat hunting*

**After installing several Content hub solutions, a Contoso analyst opens the Hunting page for Microsoft Sentinel in the Defender portal and selects Run all queries. About a third of the queries show N/A in the Results column instead of a number. What does N/A indicate for those queries?** Choose one.

- **a.** The query ran successfully but returned zero matching rows
- **b.** The query hit its time limit before it could finish running
- **c.** The query was installed by a solution that has since been updated
- **d.** The query needs a data source that the workspace doesn't receive

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A query that runs and matches nothing shows a result of 0, not N/A.
- **b** ❌ A timeout isn't what N/A reports; N/A is about the query having no data to run against.
- **c** ❌ Solution updates change the query content; they don't turn the result into N/A.
- **d** ✅ N/A marks queries that aren't active in the environment; the info icon next to it lists the data sources the query needs.

**The concept.** N/A in the hunting Results column means the query isn't active because its data sources aren't connected.

**Why this is correct.** Hunting queries ship with solutions whether or not you ingest the tables they read. After a run, the Results filter lets you select N/A to see queries that aren't active in your environment, and hovering over the info icon shows which data sources would make them active. A zero is a real run with no matches, which is a different signal.

**How to reason it out**

1. Run all queries and read the Results column.
2. Separate 0 (ran, no matches) from N/A (couldn't run against your data).
3. Use the info icon on N/A to see the connector or table the query needs.

> **Exam tip:** N/A = missing data source; 0 = ran clean.

</details>

📖 Learn this topic: [Detecting Threats on the Microsoft Sentinel Platform for SC-200: Hunting Queries, Bookmarks, Hunts, KQL Jobs, Summary Rules, Notebooks and the MCP Server](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-sentinel-hunting-queries-kql-jobs-summary-rules/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

## Question 20

*Perform threat hunting*

**After a credential-phishing campaign, an analyst at Northwind must list which recipients selected the link in the message and whether Safe Links let each of them continue to the site. Which table records this?** Choose one.

- **a.** EmailPostDeliveryEvents
- **b.** UrlClickEvents
- **c.** EmailUrlInfo
- **d.** EmailEvents

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ This table records actions taken on messages after delivery, such as zero-hour auto purge, not user clicks.
- **b** ✅ Safe Links clicks from email, Teams and Office apps are recorded here, including whether the click was allowed or blocked.
- **c** ❌ This table lists the URLs found in messages; it says nothing about whether anyone selected them.
- **d** ❌ This table records delivery and blocking at the time of delivery, not what a recipient did with a link afterwards.

**The concept.** Clicks on Safe Links-wrapped URLs are logged in UrlClickEvents.

**Why this is correct.** UrlClickEvents holds one row per Safe Links click, with the URL, the user, the NetworkMessageId of the message and an ActionType showing whether the click was allowed or blocked. EmailUrlInfo only says which URLs a message contained, and EmailEvents and EmailPostDeliveryEvents describe the message, not the recipient's behaviour.

**How to reason it out**

1. Separate 'the message contained a link' from 'a user selected it'.
2. Recall that Safe Links click verdicts have their own table.
3. Query UrlClickEvents and join to EmailEvents on NetworkMessageId if you need message details.

> **Exam tip:** Link in a message: EmailUrlInfo. Someone selected it: UrlClickEvents.

</details>

📖 Learn this topic: [Detecting Threats with Microsoft Defender XDR for SC-200: Advanced Hunting Tables, KQL, Threat Analytics, Hunting Graphs and Sentinel Graph](https://www.savemycert.com/revision/security-operations-analyst-associate/sc-200-defender-xdr-advanced-hunting-kql-threat-analytics/?utm_source=github&utm_medium=readme&utm_campaign=sc-200-study-guide)

---

[← Back to the SC-200 study guide](README.md)
