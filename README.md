
# Microsoft Purview Communication Compliance – Insider Risk Detection

**Microsoft 365 Security Project | Microsoft Purview | Exchange Online | Microsoft Teams**

## Project Overview

A practical Microsoft 365 security and compliance project focused on detecting potentially risky communications across Exchange Online and Microsoft Teams.

The project uses Microsoft Purview Communication Compliance and built-in trainable classifiers to identify communications associated with money laundering and threatening behaviour. It also demonstrates least-privilege reviewer access, separation of duties and policy-based alert investigation.

### Objectives

- Configure a Microsoft Purview Communication Compliance policy.
- Monitor communications across Exchange Online and Microsoft Teams.
- Detect money laundering and threatening communications using trainable classifiers.
- Apply least-privilege access for the designated reviewer.
- Exclude the reviewer from supervised users to maintain separation of duties.
- Monitor inbound, outbound and internal communications.
- Configure a 100% review percentage for in-scope content.
- Validate detection using controlled Microsoft Teams test messages.

## Architecture

The following diagram illustrates the communication monitoring workflow, from Exchange Online and Teams through to classifier evaluation and alert investigation.

![Communication Compliance Architecture](diagrams/architecture.png)

### Architecture workflow

1. Exchange Online and Microsoft Teams provide the in-scope communication sources.
2. Microsoft Purview Communication Compliance evaluates communication content.
3. Built-in trainable classifiers identify potential money laundering and threatening communications.
4. Matching communications generate policy alerts for investigation.
5. The designated reviewer investigates alerts using least-privilege Purview role group access.

## Technologies Used

| Technology | Purpose |
| ------------------------------ | -------------------------------- |
| Microsoft Purview | Compliance and communication monitoring |
| Communication Compliance | Policy-based communication review |
| Exchange Online | Email monitoring |
| Microsoft Teams | Chat and channel monitoring |
| Trainable Classifiers | Detection of money laundering and threats |
| Microsoft Entra ID | Identity and access administration |
| Purview Role Groups | Role-based access control |
| GitHub | Source control and documentation |

## Lab Environment

The project was completed in a Microsoft 365 test environment using test identities and controlled Microsoft Teams messages.

### Policy Configuration

| Setting | Configuration |
| ------------------------------ | -------------------------------- |
| Policy Name | Exchange and Teams Communication Compliance |
| Supervised Users | All users |
| Excluded Users | Designated reviewer |
| Reviewers | Designated reviewer |
| Role Group | Communication Compliance Investigators |
| Locations | Exchange Online and Microsoft Teams |
| Communication Direction | Inbound, Outbound and Internal |
| Classifier Condition | Any of these |
| Trainable Classifiers | Threat, Money laundering |
| Review Percentage | 100% |
| Email Blast Filtering | Enabled |
| Optical Character Recognition (OCR) | Disabled |

## Project Implementation

### 1. Least-Privilege Reviewer Access

The designated reviewer was added to the built-in **Communication Compliance Investigators** role group.

This provides the permissions required to investigate communication compliance alerts and view flagged message content without granting broader Compliance Administrator or Global Administrator permissions.

The reviewer was also excluded from the policy's supervised users while remaining assigned as a reviewer, supporting separation of duties.

### 2. Communication Compliance Policy

A custom Communication Compliance policy was created within the Microsoft Purview portal.

The policy was configured to:

- Apply to all users within the organisation.
- Exclude the designated reviewer from supervision.
- Assign the designated reviewer to investigate policy matches.
- Monitor Exchange Online and Microsoft Teams.
- Evaluate inbound, outbound and internal communications.

### 3. Trainable Classifier Configuration

The policy condition was configured using:

`Content matches trainable classifiers → Any of these`

The following built-in classifiers were selected:

- **Money laundering**
- **Threat**

Using the Any of these condition ensures that communications matching either classifier can generate an alert.

### 4. Review Settings

The review percentage was configured to **100%**, ensuring all in-scope content is selected for review rather than sampled.

Email blast filtering was enabled to reduce bulk email noise, while OCR was left disabled for this lab.

## Validation and Results

The completed policy was tested using two controlled Microsoft Teams messages to validate classifier detection.

| Test Scenario | Expected Classifier | Result |
| ------------------------------ | ------------------------------ | ------------------------------ |
| Money laundering communication | Money laundering | Alert generated |
| Threatening communication | Threat | Alert generated |

Both test messages successfully generated alerts within the Microsoft Purview Communication Compliance portal.

The alerts displayed the relevant classifier, communication location and associated test user.

**View the detection results:** `screenshots/17-alerts-detection-results.png`

The results demonstrate successful detection of the two controlled test messages, rather than a measured overall classifier detection rate.

## Screenshots and Implementation Evidence

The following screenshots document the policy configuration, role assignment and validation process.

### 1. Project Requirements

Initial communication compliance requirements.

![Project Requirements](screenshots/01-task-requirements.png)

### 2. Microsoft Purview Communication Compliance

Communication Compliance overview within the Microsoft Purview portal.

![Purview Overview](screenshots/02-purview-overview.png)

### 3. Purview Role Groups

Available role groups within Microsoft Purview.

![Role Groups](screenshots/03-role-groups-overview.png)

### 4. Communication Compliance Role Groups

Review of Communication Compliance role groups and their permissions.

![Role Group Comparison](screenshots/04-cc-role-groups-least-privilege.png)

### 5. Investigator Role Assignment

Designated reviewer added to the Communication Compliance Investigators role group.

![Investigator Assignment](screenshots/05-investigator-role-assignment.png)

### 6. Policy Name and Description

Creation of the Exchange and Teams Communication Compliance policy.

![Policy Details](screenshots/06-policy-name-description.png)

### 7. Supervised Users

Policy scope configured to include all users.

![Supervised Users](screenshots/07-users-reviewers-all-users.png)

### 8. Excluded Users and Reviewers

Reviewer excluded from supervision and assigned to investigate policy matches.

![Excluded Users and Reviewers](screenshots/08-excluded-users-reviewers.png)

### 9. Communication Locations

Exchange Online and Microsoft Teams selected as monitoring locations.

![Communication Locations](screenshots/09-locations-exchange-teams.png)

### 10. Communication Directions

Inbound, outbound and internal communication directions enabled.

![Communication Directions](screenshots/10-communication-directions.png)

### 11. Trainable Classifiers

Money laundering and Threat classifiers selected within the policy conditions.

![Trainable Classifiers](screenshots/11-trainable-classifiers.png)

### 12. Review Percentage

Review percentage configured to 100%, with email blast filtering enabled.

![Review Percentage](screenshots/12-review-percentage-100.png)

### 13. Policy Review Summary

Final configuration reviewed before creating the policy.

![Policy Review Summary](screenshots/13-policy-review-summary.png)

### 14. Policy Created

Confirmation that the Communication Compliance policy was successfully created.

![Policy Created](screenshots/14-policy-created.png)

### 15. Money Laundering Test Message

Controlled Microsoft Teams test message used to validate the Money laundering classifier.

![Money Laundering Test](screenshots/15-teams-money-laundering-test.png)

### 16. Threat Test Message

Controlled Microsoft Teams test message used to validate the Threat classifier.

![Threat Test](screenshots/16-teams-threat-test.png)

### 17. Detection Results

Purview alerts showing both classifier-labelled test detections.

![Detection Results](screenshots/17-alerts-detection-results.png)

## Security Considerations

- Reviewer access is restricted through the Communication Compliance Investigators role group.
- The reviewer is excluded from the supervised user scope to support separation of duties.
- Test messages and identities should use synthetic data.
- Screenshots should be sanitised before publication to remove tenant identifiers, user names, UPNs and email addresses.
- Communication monitoring requires appropriate access controls, retention policies and governance.
- A 100% review percentage can increase reviewer workload and should be assessed before production deployment.

## Limitations and Future Improvements

The current implementation focuses on detecting money laundering and threatening communications using Microsoft's built-in trainable classifiers.

It does not currently cover:

- OCR-based detection of text embedded within images.
- Custom keyword dictionaries for organisation-specific terminology.
- Integration with Microsoft Sentinel.
- Automated alert remediation or escalation.
- Advanced alert reporting and operational metrics.
- Measurement of classifier detection and false-positive rates.

### Potential Future Improvements

- Introduce custom keyword dictionaries alongside trainable classifiers.
- Enable OCR to inspect text within images and attachments.
- Integrate Communication Compliance alerts with Microsoft Sentinel.
- Develop automated compliance reporting and dashboards.
- Evaluate alternative reviewer role groups for tighter least-privilege access.
- Introduce automated alert escalation and investigation workflows.

## Key Learning Outcomes

This project provided practical experience with:

- Microsoft Purview administration.
- Communication Compliance policy configuration.
- Exchange Online and Microsoft Teams monitoring.
- Trainable classifiers and content detection.
- Microsoft 365 security and compliance controls.
- Purview role groups and role-based access control.
- Least privilege and separation of duties.
- Communication Compliance alert investigation and validation.
- Documenting security configurations and testing evidence.

**Author:** Steven Campbell

**Focus:** Microsoft 365 Security | Microsoft Purview | Insider Risk Detection | RBAC | Compliance Monitoring
