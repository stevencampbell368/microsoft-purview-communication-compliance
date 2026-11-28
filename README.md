# Microsoft Purview Communication Compliance – Insider Risk Detection

**Microsoft 365 Security Project | Microsoft Purview | Exchange Online | Microsoft Teams**

## Project Overview

A practical Microsoft 365 security and compliance project focused on identifying potentially risky communications across Exchange Online and Microsoft Teams.

The project uses Microsoft Purview Communication Compliance and built-in trainable classifiers to identify communications associated with money laundering and threatening behaviour. It also demonstrates least-privilege reviewer access, separation of duties and policy-based alert investigation.

This is a lab implementation of **Communication Compliance**. It is not a configuration of the separate Microsoft Purview Insider Risk Management solution.

### Objectives

- Configure a Microsoft Purview Communication Compliance policy.
- Monitor communications across Exchange Online and Microsoft Teams.
- Use trainable classifiers for Money laundering and Threat.
- Apply least-privilege access for the designated reviewer.
- Exclude the reviewer from the supervised user scope to support separation of duties.
- Monitor inbound, outbound and internal communications.
- Set the review percentage to 100% for content matching the policy conditions.
- Validate the configuration using controlled Microsoft Teams test messages.

## Architecture

The diagram shows the communication sources, policy evaluation, classifier conditions, alert generation and reviewer workflow.

![Microsoft Purview Communication Compliance Architecture](Diagrams/architecture.png)

**Editable diagram:** [Open the draw.io source](Diagrams/purview-communication-compliance-architecture.drawio).

### Architecture workflow

1. Exchange Online and Microsoft Teams provide the communication sources in scope.
2. Microsoft Purview Communication Compliance evaluates communications against the configured policy.
3. The policy checks content against the built-in Money laundering and Threat trainable classifiers using **Any of these** logic.
4. Communications matching either selected classifier can generate policy alerts.
5. The designated reviewer investigates the alerts using the Communication Compliance Investigators role group.
6. The reviewer is excluded from the supervised user scope to support separation of duties.

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Purview | Compliance and communication monitoring |
| Communication Compliance | Policy-based communication review and alert investigation |
| Exchange Online | Email communication source |
| Microsoft Teams | Chat and channel communication source |
| Trainable Classifiers | Identification of potential money laundering and threatening communications |
| Microsoft Entra ID | User identity and access administration |
| Purview Role Groups | Role-based access control (RBAC) |
| GitHub | Source control and project documentation |
| diagrams.net (draw.io) | Architecture diagram |

## Lab Environment

The project was completed using the **Microsoft Applied Skills hands-on lab**, which provides a dedicated Microsoft 365 sandbox environment for practical exercises. The lab supplied the tenant and test identities used to configure the policy and send controlled Microsoft Teams test messages. The names, accounts and tenant details visible in the screenshots belong to this provided lab environment rather than a production organisation.

The policy was configured as follows:

| Setting | Configuration |
|---|---|
| Policy name | Exchange and Teams Communication Compliance |
| Supervised users | All users |
| Excluded users | Designated reviewer |
| Reviewers | Designated reviewer |
| Role group | Communication Compliance Investigators |
| Locations | Exchange Online and Microsoft Teams |
| Communication direction | Inbound, Outbound and Internal |
| Classifier condition | Content matches trainable classifiers – Any of these |
| Trainable classifiers | Threat, Money laundering |
| Review percentage | 100% |
| Email blast filtering | Enabled |
| Optical Character Recognition (OCR) | Disabled |
| Viva Engage | Not selected |

## Project Implementation

### 1. Least-Privilege Reviewer Access

The designated reviewer was added to the built-in **Communication Compliance Investigators** role group.

This role group was selected because the reviewer needed to investigate alerts and view the flagged communication content. The intention was to avoid granting broader Compliance Administrator or Global Administrator permissions.

The reviewer was also excluded from the policy's supervised user scope while remaining assigned as a reviewer. This supports separation of duties and avoids the reviewer being supervised by the same policy they investigate.

### 2. Communication Compliance Policy

A custom Communication Compliance policy was created in the Microsoft Purview portal.

The policy was configured to:

- Apply to all users in the lab organisation.
- Exclude the designated reviewer from supervision.
- Assign the designated reviewer to investigate policy matches.
- Monitor Exchange Online and Microsoft Teams.
- Include inbound, outbound and internal communications.

### 3. Trainable Classifier Configuration

The policy condition was configured as:

`Content matches trainable classifiers → Any of these`

The following built-in classifiers were selected:

- **Money laundering**
- **Threat**

The **Any of these** condition means that a match to either selected classifier can satisfy the policy condition and generate an alert.

### 4. Review Settings

The review percentage was set to **100%** so that all content matching the policy conditions is selected for review rather than a sample.

Email blast filtering was enabled to reduce bulk email noise. OCR was disabled for this lab.

> **Important:** A 100% review percentage does not guarantee that every harmful communication will be identified. It controls the proportion of content matching the policy conditions that is selected for review; classifier performance and policy scope still affect what is detected.

## Validation and Results

The policy was validated using two controlled Microsoft Teams test messages.

| Test scenario | Expected classifier | Observed result |
|---|---|---|
| Controlled money-laundering scenario | Money laundering | Alert generated |
| Controlled threatening-message scenario | Threat | Alert generated |

Both controlled test messages generated alerts in Microsoft Purview Communication Compliance. The alerts showed the associated classifier and Microsoft Teams as the communication location.

![Communication Compliance alert results](Screenshots/17-alerts-detection-results.png)

These tests demonstrate that the two sample messages generated the expected classifier-labelled alerts in this lab. They do not establish a general detection rate, prove that all harmful communications will be detected or measure false-positive performance.

## Screenshots and Implementation Evidence

The following evidence documents the requirements, role configuration, policy creation and validation process. The screenshots were captured in the Microsoft Applied Skills sandbox lab and show its provided test tenant and identities.

### 1. Project Requirements

Initial communication compliance requirements.

![Project Requirements](Screenshots/01-task-requirements.png)

### 2. Microsoft Purview Communication Compliance

Communication Compliance overview in the Microsoft Purview portal.

![Purview Overview](Screenshots/02-purview-overview.png)

### 3. Purview Role Groups

Available role groups in Microsoft Purview.

![Purview Role Groups](Screenshots/03-role-groups-overview.png)

### 4. Communication Compliance Role Groups

Filtered view of the Communication Compliance role groups, including the Investigators role group.

![Communication Compliance Role Groups](Screenshots/04-cc-role-groups-least-privilege.png)

### 5. Investigator Role Assignment

Confirmation of the designated reviewer’s membership in the Communication Compliance Investigators role group.

![Investigator Role Assignment](Screenshots/05-investigator-role-assignment.png)

### 6. Policy Name and Description

Policy name and description entered in the policy creation wizard.

![Policy Name and Description](Screenshots/06-policy-name-description.png)

### 7. Supervised Users

All users selected as the supervised user scope.

![Supervised Users](Screenshots/07-users-reviewers-all-users.png)

### 8. Excluded Users and Reviewers

The designated reviewer excluded from supervision and assigned as a reviewer.

![Excluded Users and Reviewers](Screenshots/08-excluded-users-reviewers.png)

### 9. Communication Locations

Exchange Online and Microsoft Teams selected as communication locations.

![Communication Locations](Screenshots/09-locations-exchange-teams.png)

### 10. Communication Directions

Inbound, outbound and internal communication directions selected.

![Communication Directions](Screenshots/10-communication-directions.png)

### 11. Trainable Classifiers

Threat and Money laundering selected using the **Any of these** condition.

![Trainable Classifiers](Screenshots/11-trainable-classifiers.png)

### 12. Review Percentage

Review percentage set to 100%, with email blast filtering enabled and OCR disabled.

![Review Percentage](Screenshots/12-review-percentage-100.png)

### 13. Policy Review Summary

Final policy configuration reviewed before creation.

![Policy Review Summary](Screenshots/13-policy-review-summary.png)

### 14. Policy Created

Microsoft Purview confirmation that the policy was created.

![Policy Created](Screenshots/14-policy-created.png)

### 15. Money Laundering Test Message

Controlled Microsoft Teams test message for the Money laundering classifier. The published screenshot should use synthetic or redacted message content.

![Money Laundering Test](Screenshots/15-teams-money-laundering-test.png)

### 16. Threat Test Message

Controlled Microsoft Teams test message for the Threat classifier. The published screenshot should use synthetic or redacted message content.

![Threat Test](Screenshots/16-teams-threat-test.png)

### 17. Detection Results

Purview alerts showing the two classifier-labelled test detections.

![Detection Results](Screenshots/17-alerts-detection-results.png)

## Security Considerations

- Reviewer access is restricted through the Communication Compliance Investigators role group.
- The reviewer is excluded from the supervised user scope to support separation of duties.
- Test messages should use synthetic data and must not contain real personal or confidential information.
- The screenshots document a Microsoft Applied Skills sandbox lab and its provided test identities, rather than a production organisation.
- Do not publish credentials, access tokens, private keys or any personal or confidential information. Confirm that screenshots contain only lab-provided test data before publishing.
- Communication monitoring should be implemented with appropriate organisational governance, access controls and privacy considerations.
- A 100% review percentage can increase reviewer workload and should be assessed before any production deployment.

## Limitations and Future Improvements

This lab focuses on the built-in Money laundering and Threat trainable classifiers within a Communication Compliance policy.

The current implementation does not demonstrate:

- OCR-based detection of text embedded in images.
- Custom keyword dictionaries for organisation-specific terminology.
- Integration of Communication Compliance alerts with Microsoft Sentinel.
- Automated alert remediation or escalation.
- Measured classifier precision, recall or false-positive rates.
- Production-scale alert volumes or reviewer workload.

### Potential Future Improvements

- Introduce custom keyword dictionaries alongside trainable classifiers.
- Enable and test OCR for supported image content.
- Investigate options for integrating relevant compliance activity with Microsoft Sentinel.
- Develop compliance reporting and operational dashboards.
- Assess whether the Communication Compliance Analysts role group is sufficient for a reviewer who does not need to view message content.
- Develop a documented alert escalation and investigation workflow.

## Key Learning Outcomes

This project provided practical experience with:

- Microsoft Purview administration.
- Communication Compliance policy configuration.
- Exchange Online and Microsoft Teams monitoring.
- Trainable classifiers and content-based detection.
- Microsoft 365 security and compliance controls.
- Purview role groups and role-based access control.
- Least privilege and separation of duties.
- Communication Compliance alert investigation and validation.
- Documenting security configurations and testing evidence.

**Author:** Steven Campbell

**Focus:** Microsoft 365 Security | Microsoft Purview | Insider Risk Detection | RBAC | Compliance Monitoring
