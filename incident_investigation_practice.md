# Defensive Incident Investigation – Practice Exercise

**Scenario:** A fictional organization receives an alert about unusual authentication activity involving a test account. All data below is synthetic.

## 1. Sample event records

| Time (UTC) | Source | Account | Event | Result |
|---|---|---|---|---|
| 09:02 | IDP-TEST | analyst-demo | Sign-in | Failed |
| 09:03 | IDP-TEST | analyst-demo | Sign-in | Failed |
| 09:04 | IDP-TEST | analyst-demo | Sign-in | Failed |
| 09:08 | IDP-TEST | analyst-demo | Sign-in | Successful |
| 09:10 | APP-TEST | analyst-demo | Access to test portal | Successful |
| 09:12 | IAM-TEST | analyst-demo | Group membership changed | Review required |

These events are a fictional training example. They do not establish that an account was compromised.

## 2. Initial observations

- The test account had multiple failed sign-in events.
- A successful sign-in followed the failures.
- The account then accessed a test application.
- A group-membership change was recorded and requires validation.
- The sample does not include source location, device identity, approval records, or the reason for the group change.

## 3. Investigation questions

1. Are all timestamps synchronized and in the same time zone?
2. Were the failed sign-ins expected, such as a user entering an incorrect password?
3. Was the successful sign-in made by the authorized account owner?
4. Is the device or session recognized?
5. Was the application access expected?
6. Was the group-membership change approved and requested?
7. Are there related endpoint, identity-provider, or application alerts?
8. What additional evidence is needed before classifying the event?

## 4. Assessment

**Preliminary assessment:** The sequence is suspicious enough to validate, especially the account-group change, but the supplied records are insufficient to confirm compromise.

**Evidence available:** The synthetic event sequence in the table.

**Evidence gaps:** Source context, device/session details, user confirmation, group-change request, approval trail, and correlated endpoint telemetry.

## 5. Recommended defensive response

- Follow the organization's identity-incident playbook and notify the authorized security contact.
- Validate the sign-in and group change with the account owner and system owner through approved channels.
- Review identity-provider, endpoint, and application telemetry for related events.
- If unauthorized access is confirmed or strongly suspected, apply approved account-protection and containment procedures.
- Preserve relevant logs and document each action, approval, and timestamp.
- Verify permissions and restore only the access that is approved and required.
- Continue monitoring and close the incident only after the response owner confirms the acceptance criteria.

Do not make disruptive account or system changes in a real environment unless authorized and following the incident response procedure.

## 6. Sample incident report

**Incident ID:** TRAIN-IR-001  
**Environment:** Fictional training environment  
**Category:** Identity and access activity  
**Status:** Requires validation  
**Preliminary severity:** Medium (training assessment only; apply local severity policy in real environments)

**Summary:** Multiple failed sign-in events were followed by a successful sign-in and a group-membership change for a fictional test account.

**Impact:** Unknown. The provided records do not establish unauthorized access or data exposure.

**Actions recommended:** Validate the sign-in, confirm the group-change approval, correlate identity and endpoint logs, and escalate if unauthorized activity is identified.

**Closure criteria:** Account owner and system owner validation completed; relevant logs reviewed; any unauthorized access addressed; evidence and decisions documented.

## 7. Learning outcome

This exercise demonstrates how an analyst can build a timeline, distinguish observations from conclusions, identify evidence gaps, and recommend proportionate defensive actions.
