# Module 05: Defensive Security & Incident Response

**Module dates:** 29 December 2026 – 02 January 2027  
**Focus:** Defensive security, monitoring, threat detection, and incident investigation

## 1. Introduction to Defensive Security

Defensive security is the practice of protecting systems, networks, applications, and data against unauthorized access, misuse, disruption, and compromise. It combines preventive controls, continuous monitoring, detection, response, and recovery.

### Main objectives
- Reduce the likelihood of security incidents.
- Detect suspicious activity as early as possible.
- Limit the impact and spread of an incident.
- Preserve evidence for investigation.
- Restore systems safely and improve controls after an incident.

### Defence-in-depth
Defence-in-depth uses multiple layers of security rather than depending on a single control. Examples include:
1. Physical security – protect facilities and equipment.
2. Network security – segmentation, firewalls, and secure network design.
3. Endpoint security – endpoint protection, patching, and device controls.
4. Identity security – strong authentication and least privilege.
5. Application security – secure development and vulnerability management.
6. Data security – encryption, backups, and access restrictions.
7. Monitoring – centralized logs, alerts, and incident procedures.

A weakness in one layer should not automatically expose the entire environment.

## 2. Incident Response Lifecycle

Incident response is the organized process used to prepare for, identify, manage, and learn from security incidents.

### Common lifecycle stages

**1. Preparation**
- Define an incident response policy and escalation contacts.
- Assign responsibilities to the incident response team.
- Maintain asset inventories, network diagrams, and backup plans.
- Configure logging, alerting, and secure evidence storage.
- Conduct training and tabletop exercises.

**2. Detection and analysis**
- Review alerts and relevant log sources.
- Validate whether an alert represents suspicious activity.
- Identify affected accounts, devices, applications, and data.
- Establish a timeline using timestamps and correlated events.
- Record evidence and confidence levels.

**3. Containment**
- Limit the incident's impact while preserving evidence.
- Apply approved procedures, such as isolating an affected endpoint or temporarily restricting a compromised account.
- Coordinate actions with system owners and the response lead.
- Record what was changed, by whom, and when.

**4. Eradication**
- Remove the confirmed cause of the incident.
- Address exploited weaknesses and remove unauthorized persistence.
- Reset affected credentials where appropriate.
- Verify that malicious or unauthorized activity is no longer present.

**5. Recovery**
- Restore systems from trusted sources.
- Apply patches and security configurations.
- Monitor restored systems for signs of recurring activity.
- Obtain approval from the relevant system owner before returning services to normal.

**6. Lessons learned**
- Document the timeline, impact, decisions, and outcome.
- Identify gaps in controls, monitoring, and procedures.
- Assign improvement actions with owners and deadlines.
- Update playbooks and provide further training.

### Incident documentation should include
- Incident ID and severity.
- Date/time detected and time zone.
- Reporter and assigned response owner.
- Systems and accounts potentially affected.
- Alert details and supporting evidence.
- Actions taken, approvals, and timestamps.
- Current status, impact, and lessons learned.

## 3. SIEM Fundamentals

A Security Information and Event Management (SIEM) system collects and analyzes security-related events from multiple sources. It helps analysts identify patterns that may not be visible in an individual log.

### Typical data sources
- Operating system and authentication logs.
- Endpoint detection and response (EDR) alerts.
- Firewall and network-device logs.
- DNS and proxy logs.
- Cloud service audit logs.
- Application and database logs.
- Identity and access management systems.

### Core SIEM functions
1. Log collection – ingest events from different systems.
2. Parsing and normalization – convert records into consistent fields.
3. Search and filtering – find events by time, user, host, IP, or event type.
4. Correlation – connect related events across sources.
5. Alerting – notify analysts when defined conditions are met.
6. Dashboards and reporting – summarize trends and incidents.
7. Retention – preserve logs according to policy and legal requirements.

### SIEM workflow
**Source logs → Collect → Parse/Normalize → Enrich → Correlate → Alert → Investigate → Document**

### Important considerations
- Synchronize clocks across systems.
- Protect log integrity and restrict access.
- Define retention periods.
- Tune detections to reduce false positives.
- Monitor ingestion failures and missing log sources.
- Treat an alert as an investigative lead, not automatic proof of compromise.

## 4. Security Monitoring and Log Analysis

A log is a time-stamped record of an event generated by a system, application, or device.

### Common log fields
- Timestamp
- Source system or hostname
- Username or account identifier
- Source and destination address
- Event ID or event type
- Action and result (success/failure)
- Process or application
- Severity and additional context

### Log-analysis approach
1. Define the question being investigated.
2. Select relevant systems and a suitable time range.
3. Filter events by account, host, event type, or source.
4. Sort events chronologically.
5. Compare related records from independent sources.
6. Separate observed facts from assumptions.
7. Record evidence, gaps, and next steps.

### Examples of events worth reviewing
- Repeated authentication failures.
- Successful login following unusual failures.
- Logins at unusual times or from unfamiliar locations.
- Unexpected privilege or group membership changes.
- Disabled security controls.
- Unusual process or service activity.
- Unexpected outbound connections or data transfers.
- Sudden gaps in expected log collection.

One event alone may be benign. Context, baseline behaviour, asset criticality, and corroborating evidence matter.

## 5. Event Correlation

Event correlation is the process of linking related events to understand a broader activity.

### Example
An analyst may review:
- Several failed sign-in events for one account.
- A later successful sign-in for the same account.
- A new device or session associated with that sign-in.
- An unexpected access attempt to a sensitive application.

When the events share relevant identifiers and occur within a meaningful time window, they may warrant investigation.

### Correlation concepts
- **Time window:** period in which related events are grouped.
- **Common identifier:** account, device, session, or address linking events.
- **Baseline:** normal activity used for comparison.
- **Enrichment:** adding context such as asset owner or account privilege.
- **False positive:** an alert that does not represent the suspected threat.
- **False negative:** suspicious activity that is not detected.

Correlation improves context, but analysts must validate the relationship before drawing conclusions.

## 6. Threat Detection and Indicators of Compromise

Threat detection is the process of identifying activity that may indicate a security threat.

An Indicator of Compromise (IoC) is an observable artifact associated with a possible compromise. IoCs are clues and should be assessed in context.

### Examples of IoC categories
- IP addresses or domains associated with suspicious activity.
- File hashes associated with known malicious files.
- Unexpected account or privilege changes.
- Unusual process or service execution.
- Unexpected persistence or configuration changes.
- Suspicious authentication patterns.
- Unusual network traffic patterns.

### IoC handling
1. Record where the indicator was observed.
2. Preserve the original evidence and timestamp.
3. Validate the indicator using trusted security sources and internal context.
4. Determine whether it is relevant to the environment.
5. Search authorized telemetry for related activity.
6. Escalate according to the incident response procedure.
7. Document confidence, limitations, and actions.

Avoid treating an indicator as conclusive proof without corroboration. Indicators can become outdated or be shared by legitimate services.

## 7. Endpoint Security

An endpoint is a device that connects to an organization's systems or network, such as a desktop, laptop, or server.

### Endpoint security controls
- Supported operating systems and timely security updates.
- Endpoint protection and EDR monitoring.
- Host firewall configuration.
- Least-privilege user accounts.
- Disk encryption where appropriate.
- Application control and secure configuration.
- Regular backups and recovery testing.
- Centralized logging and alert review.

### Endpoint investigation considerations
- Identify the device and its assigned owner.
- Review relevant security alerts and system events.
- Establish what changed and when.
- Preserve evidence according to policy.
- Coordinate containment with the authorized response team.
- Verify the device is safe before returning it to service.

## 8. Firewalls

A firewall enforces network traffic rules between devices or network zones.

### Common firewall types
- Network firewall – controls traffic between networks.
- Host-based firewall – controls traffic to and from an individual device.
- Next-generation firewall – may include application awareness and additional inspection capabilities.

### Firewall rule concepts
- Source and destination.
- Protocol and service.
- Direction of traffic.
- Allow or deny action.
- Rule order and logging.
- Business justification and rule owner.

### Good firewall practices
- Apply least privilege: allow only required traffic.
- Remove obsolete or duplicate rules through an approved change process.
- Log important allowed and denied traffic.
- Review rules periodically.
- Document the business purpose and owner of each rule.
- Test changes and maintain a rollback plan.

## 9. Access Control Lists (ACLs) and Access Control

An Access Control List (ACL) is a set of rules that determines which users, devices, or traffic are permitted to access a resource.

### Common access-control principles
- **Least privilege:** provide only the access required for a task.
- **Need to know:** restrict information access to legitimate business needs.
- **Separation of duties:** divide sensitive responsibilities where practical.
- **Default deny:** deny access unless it is explicitly permitted.
- **Periodic review:** remove access that is no longer required.

### ACL review checklist
- Is each rule still required?
- Is the rule limited to the correct users, systems, and resources?
- Are broad permissions justified?
- Are conflicting or obsolete rules present?
- Is there an accountable owner?
- Are changes approved and logged?

ACLs may be used in network devices, operating systems, applications, and file systems. Their exact syntax and behaviour depend on the platform.

## 10. Security Incident Investigation

A security incident investigation uses evidence to determine what happened, what may be affected, and what action is appropriate.

### Investigation process
1. Receive and record the alert.
2. Validate the alert and assess severity.
3. Identify relevant accounts, assets, and data.
4. Collect authorized logs and evidence.
5. Build a chronological event timeline.
6. Correlate events across available sources.
7. Determine scope and business impact.
8. Recommend containment, eradication, and recovery actions.
9. Escalate and communicate findings.
10. Complete the incident report and lessons learned.

### Evidence-handling principles
- Follow organizational policy and applicable law.
- Collect only what is authorized and necessary.
- Preserve original records where possible.
- Record collection time, source, and handler.
- Restrict access to evidence.
- Avoid altering original evidence.
- Document uncertainty and missing telemetry.

## 11. Alert Triage and Response Recommendations

Alert triage determines which alerts need immediate attention and what should happen next.

### Triage questions
- What detection rule generated the alert?
- Which asset and account are involved?
- Is the activity expected for this user or system?
- Is there corroborating evidence?
- Is a sensitive system or privileged account involved?
- Is the event continuing?
- What is the potential business impact?
- Who must be notified?

### Example priority model
- **Critical:** credible evidence of major compromise or serious ongoing impact. Escalate immediately under the incident plan.
- **High:** strong indicators involving important assets or privileged accounts. Prioritize prompt investigation.
- **Medium:** suspicious activity requiring further validation.
- **Low:** limited or unconfirmed activity; document and monitor according to policy.

Severity definitions should follow the organization's own incident classification policy.

### Response recommendation format
- Finding: what was observed.
- Evidence: which records support it.
- Assessment: why it matters and confidence level.
- Scope: affected or potentially affected assets.
- Recommended action: approved defensive next step.
- Owner: responsible team or role.
- Follow-up: validation and closure criteria.

## 12. Key Terms

| Term | Meaning |
|---|---|
| SIEM | Security Information and Event Management |
| SOC | Security Operations Center |
| EDR | Endpoint Detection and Response |
| IoC | Indicator of Compromise |
| ACL | Access Control List |
| IDS | Intrusion Detection System |
| IPS | Intrusion Prevention System |
| Triage | Initial assessment and prioritization of an alert |
| False positive | Alert that does not represent the suspected threat |
| Containment | Limiting an incident's impact |
| Eradication | Removing the confirmed cause of an incident |
| Recovery | Restoring systems to safe operation |

## 13. Conclusion

Defensive security depends on layered controls, reliable logging, continuous monitoring, and a disciplined incident response process. SIEM platforms and event correlation help analysts identify suspicious patterns, while endpoint security, firewalls, and access controls reduce exposure. A careful investigation must be evidence-based, documented, and followed by improvements that reduce the chance or impact of future incidents.

## 14. Further Learning and Practice

- Create a diagram of the incident response lifecycle.
- Identify the log sources available in a lab or authorized environment.
- Practice filtering and correlating fictional authentication events.
- Write a short incident report with facts, evidence, impact, and recommendations.
- Review a sample firewall or ACL policy for least-privilege principles.
- Explore SIEM concepts using a training lab or authorized demo environment.
