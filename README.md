# AWS Security Monitoring System

[![AWS](https://img.shields.io/badge/AWS-Cloud%20Security-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![CloudTrail](https://img.shields.io/badge/AWS-CloudTrail-E7157B?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudtrail/)
[![CloudWatch](https://img.shields.io/badge/AWS-CloudWatch-FF4F8B?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudwatch/)
[![Secrets Manager](https://img.shields.io/badge/AWS-Secrets%20Manager-DD344C?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/secrets-manager/)
[![Amazon SNS](https://img.shields.io/badge/Amazon-SNS-D9A741?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/sns/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

![AWS Security Monitoring System Banner](screenshots/project-banner.png)

> **Event-driven AWS cloud security monitoring pipeline that detects access to sensitive secrets in AWS Secrets Manager and delivers automated real-time email alerts using CloudTrail, CloudWatch Logs, Metric Filters, CloudWatch Alarms, and Amazon SNS.**

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Architecture](#architecture)
  - [Architecture Diagram (Image)](#architecture-diagram-image)
  - [Architecture Diagram (Editable Mermaid)](#architecture-diagram-editable-mermaid)
  - [Pipeline Walkthrough](#pipeline-walkthrough)
- [AWS Services and Technologies Used](#aws-services-and-technologies-used)
- [Repository Structure](#repository-structure)
- [Implementation Steps](#implementation-steps)
- [AWS Configuration Details](#aws-configuration-details)
- [CloudTrail Event Monitoring](#cloudtrail-event-monitoring)
- [CloudWatch Logs and Metric Filters](#cloudwatch-logs-and-metric-filters)
- [CloudWatch Alarm Configuration](#cloudwatch-alarm-configuration)
- [SNS Email Notification Setup](#sns-email-notification-setup)
- [Testing and Validation](#testing-and-validation)
- [Troubleshooting](#troubleshooting)
- [Security Best Practices](#security-best-practices)
- [Cost Considerations and Cleanup](#cost-considerations-and-cleanup)
- [Screenshot Walkthrough](#screenshot-walkthrough)
- [Key Learnings](#key-learnings)
- [Future Improvements](#future-improvements)
- [Project Author](#project-author)
- [Reference Resources](#reference-resources)
- [License](#license)

---

## Project Overview

This repository documents the design, configuration, and validation workflow for an **AWS Security Monitoring System** based on the [NextWork "Build a Security Monitoring System" project](https://nextwork.ai/projects/a6948fcf-cdce-53e8-9037-892917ce7585?track=high).

The system establishes continuous auditing and automated alerting around sensitive credentials stored in **AWS Secrets Manager**. Whenever an identity accesses a secret value (`GetSecretValue`), **AWS CloudTrail** records the API call, archives the audit log in **Amazon S3**, and streams events to **Amazon CloudWatch Logs**. A **CloudWatch Metric Filter** matches the secret access pattern, increments a custom metric, and triggers a **CloudWatch Alarm** that publishes an alert to an **Amazon SNS** topic for email delivery.

> **Reference Screenshots:** The walkthrough screenshots in `screenshots/` are sourced from the public [NextWork "Build a Security Monitoring System" guide](https://nextwork.ai/projects/a6948fcf-cdce-53e8-9037-892917ce7585?track=high) for documentation illustration. Before publishing as personal deployment proof, consider replacing them with redacted captures from your own AWS account.

---

## Problem Statement

Modern cloud workloads store sensitive credentials—database passwords, API keys, OAuth tokens, and third-party service secrets—in centralized vaults like AWS Secrets Manager. Without proactive monitoring:

- **Delayed detection:** Unauthorized or unexpected `GetSecretValue` calls can go unnoticed until a downstream breach occurs.
- **Audit blind spots:** Relying solely on manual CloudTrail Event History reviews does not provide automated, near-real-time alerting.
- **High blast radius:** Compromised IAM principals accessing production secrets can pivot rapidly across cloud resources if security teams are not notified immediately.

---

## Project Objectives

- Store a sample credential securely in **AWS Secrets Manager** using dummy values.
- Configure **AWS CloudTrail** to capture management API events and persist immutable audit logs to **Amazon S3**.
- Stream CloudTrail logs into **Amazon CloudWatch Logs** for real-time pattern matching.
- Define a **CloudWatch Metric Filter** targeting `secretsmanager.amazonaws.com` and the `GetSecretValue` API action.
- Create a **CloudWatch Alarm** that transitions to `ALARM` state when secret access is detected.
- Configure an **Amazon SNS** topic with a confirmed email subscription to send automated security notifications.
- Document reproducible testing, validation, troubleshooting, and resource cleanup procedures.

---

## Architecture

### Architecture Diagram (Image)

![AWS Security Monitoring System Architecture](architecture/architecture.png)

### Architecture Diagram (Editable Mermaid)

```mermaid
flowchart TD
    A["AWS Secrets Manager<br/>(Stores Sensitive Credentials)"] -->|"GetSecretValue API Event"| B["AWS CloudTrail<br/>(Audits Management Events)"]
    B -->|"Archives Log Files (.json.gz)"| C["Amazon S3<br/>(Audit Log Storage)"]
    B -->|"Streams Real-Time Logs"| D["Amazon CloudWatch Logs<br/>(Centralized Log Group)"]
    D -->|"Evaluates JSON Pattern"| E["CloudWatch Metric Filter<br/>(SecretAccessCount)"]
    E -->|"Publishes Custom Metric"| F["CloudWatch Alarm<br/>(Threshold >= 1)"]
    F -->|"Triggers on ALARM State"| G["Amazon SNS<br/>(Security Alert Topic)"]
    G -->|"Delivers Notification"| H["Email Notification<br/>(Security Team / Operator)"]

    style A fill:#DD344C,stroke:#ffffff,stroke-width:1px,color:#ffffff
    style B fill:#E7157B,stroke:#ffffff,stroke-width:1px,color:#ffffff
    style C fill:#3F8624,stroke:#ffffff,stroke-width:1px,color:#ffffff
    style D fill:#FF4F8B,stroke:#ffffff,stroke-width:1px,color:#ffffff
    style E fill:#8C4FFF,stroke:#ffffff,stroke-width:1px,color:#ffffff
    style F fill:#FF9900,stroke:#ffffff,stroke-width:1px,color:#111827
    style G fill:#D9A741,stroke:#ffffff,stroke-width:1px,color:#111827
    style H fill:#2563EB,stroke:#ffffff,stroke-width:1px,color:#ffffff
```

For an extended architecture breakdown and data-flow sequence diagram, see [`architecture/architecture-diagram.md`](architecture/architecture-diagram.md).

### Pipeline Walkthrough

1. **AWS Secrets Manager** holds the monitored secret (e.g., dummy API key or database credential).
2. **AWS CloudTrail** records API management events, including `GetSecretValue`, along with caller identity, timestamp, source IP, and region.
3. **Amazon S3** stores the durable, gzipped CloudTrail log archive for long-term auditing and compliance review.
4. **Amazon CloudWatch Logs** receives streamed CloudTrail events so they can be queried and filtered in near real time.
5. **CloudWatch Metric Filter** parses each JSON log event and emits a custom metric value of `1` whenever a secret read event matches.
6. **CloudWatch Alarm** evaluates the custom metric and enters the `ALARM` state when the threshold (`>= 1` within the evaluation period) is breached.
7. **Amazon SNS** receives the alarm notification action and fans it out to subscribed endpoints.
8. **Email Notification** alerts the security operator so they can inspect the event details in CloudTrail.

---

## AWS Services and Technologies Used

| Service / Technology | Role in This Project |
| :--- | :--- |
| **AWS Secrets Manager** | Stores sensitive test credentials and generates auditable access events (`GetSecretValue`). |
| **AWS CloudTrail** | Captures AWS API activity and writes structured audit trails to S3 and CloudWatch Logs. |
| **Amazon S3** | Provides durable object storage for archived CloudTrail log files. |
| **Amazon CloudWatch Logs** | Ingests streamed CloudTrail JSON log events for near-real-time monitoring and filtering. |
| **CloudWatch Metric Filter** | Translates matching JSON log events into a custom numerical CloudWatch metric. |
| **CloudWatch Alarm** | Monitors the custom metric threshold and triggers automated alert actions. |
| **Amazon SNS** | Publishes alarm notifications to confirmed email subscribers. |
| **AWS IAM** | Grants CloudTrail least-privilege permission to write logs to S3 and CloudWatch Logs. |
| **Mermaid / Markdown** | Documents editable architecture diagrams and reproducible runbooks. |

---

## Repository Structure

```text
aws-security-monitoring-system/
├── README.md
├── LICENSE
├── .gitignore
├── architecture/
│   ├── architecture-diagram.md
│   └── architecture.png
├── screenshots/
│   ├── project-banner.png
│   ├── secrets-manager.png
│   ├── cloudtrail-configuration.png
│   ├── cloudtrail-events.png
│   ├── cloudwatch-logs.png
│   ├── metric-filter.png
│   ├── cloudwatch-alarm.png
│   └── sns-email-alert.png
├── documentation/
│   ├── implementation-guide.md
│   ├── testing-and-validation.md
│   └── troubleshooting.md
└── resume/
    └── project-description.md
```

---

## Implementation Steps

A full step-by-step runbook is available in [`documentation/implementation-guide.md`](documentation/implementation-guide.md). High-level stages:

1. **Create a Secret in AWS Secrets Manager** using non-sensitive dummy key-value pairs.
2. **Create a CloudTrail Trail** with management events enabled, storing logs in a dedicated S3 bucket.
3. **Verify Baseline Event Capture** by retrieving the secret once and checking CloudTrail Event History.
4. **Enable CloudWatch Logs Integration** on the trail using a dedicated CloudWatch Log Group and IAM role.
5. **Create a CloudWatch Metric Filter** on the log group to detect `GetSecretValue` events.
6. **Create an Amazon SNS Topic & Email Subscription** and confirm the subscription email.
7. **Configure a CloudWatch Alarm** tied to the metric filter and routed to the SNS topic.
8. **Trigger & Validate Alerts** by retrieving the secret again and confirming alarm state + email delivery.
9. **Clean Up Resources** after verification to avoid ongoing AWS charges.

---

## AWS Configuration Details

Use placeholder naming conventions when deploying to your own account (replace `<...>` values with your own):

| Component | Recommended Naming / Setting |
| :--- | :--- |
| **AWS Region** | `<REGION>` (e.g., `us-east-1`) |
| **Secret Name** | `demo/security-monitoring/app-secret` (dummy values only) |
| **CloudTrail Trail Name** | `security-monitoring-trail` |
| **S3 Bucket Name** | `<UNIQUE_BUCKET_PREFIX>-cloudtrail-logs-<REGION>` |
| **CloudWatch Log Group** | `/aws/cloudtrail/security-monitoring` |
| **IAM Role for CloudTrail → CloudWatch** | `CloudTrail_CloudWatchLogs_Role_SecMon` (auto-created or least-privilege) |
| **Metric Namespace** | `SecurityMonitoring/SecretsManager` |
| **Metric Name** | `SecretAccessCount` |
| **Metric Value** | `1` (Default value: `0` or omitted) |
| **CloudWatch Alarm Name** | `SecretsManager-Unauthorized-Access-Alarm` |
| **SNS Topic Name** | `security-monitoring-alerts` |
| **SNS Subscription** | Email (`security-alerts@example.com` — confirm via inbox link) |

---

## CloudTrail Event Monitoring

CloudTrail records management events for AWS Secrets Manager in JSON format. Below is a **sanitized example** event structure using dummy values (no real account IDs, keys, or secret values):

```json
{
  "eventVersion": "1.09",
  "userIdentity": {
    "type": "IAMUser",
    "principalId": "EXAMPLEPRINCIPALID",
    "arn": "arn:aws:iam::<AWS_ACCOUNT_ID>:user/demo-security-user",
    "accountId": "<AWS_ACCOUNT_ID>",
    "userName": "demo-security-user"
  },
  "eventTime": "2026-01-01T12:00:00Z",
  "eventSource": "secretsmanager.amazonaws.com",
  "eventName": "GetSecretValue",
  "awsRegion": "<REGION>",
  "sourceIPAddress": "203.0.113.10",
  "requestParameters": {
    "secretId": "demo/security-monitoring/app-secret"
  },
  "responseElements": null
}
```

> **Note:** CloudTrail never logs the plaintext secret value itself—only metadata about who requested it, when, and from which source IP.

---

## CloudWatch Logs and Metric Filters

After CloudTrail streams logs to `/aws/cloudtrail/security-monitoring`, configure a **Metric Filter** to isolate secret access events.

**Example Filter Pattern (all `GetSecretValue` events):**

```text
{ ($.eventSource = "secretsmanager.amazonaws.com") && ($.eventName = "GetSecretValue") }
```

**Scoped Filter Pattern (specific secret only):**

```text
{ ($.eventSource = "secretsmanager.amazonaws.com") && ($.eventName = "GetSecretValue") && ($.requestParameters.secretId = "*demo/security-monitoring/app-secret*") }
```

**Metric Details:**
- **Filter name:** `SecretsManagerGetSecretValueFilter`
- **Metric namespace:** `SecurityMonitoring/SecretsManager`
- **Metric name:** `SecretAccessCount`
- **Metric value:** `1`
- **Default value:** `0`

---

## CloudWatch Alarm Configuration

Configure a CloudWatch Alarm on the custom metric to trigger immediately when a secret read is detected:

| Alarm Parameter | Recommended Value |
| :--- | :--- |
| **Metric** | `SecurityMonitoring/SecretsManager` → `SecretAccessCount` |
| **Statistic** | `Sum` |
| **Period** | `5 minutes` (or `1 minute` for faster detection) |
| **Threshold type** | `Static` |
| **Condition** | `Greater/Equal` (`>=`) |
| **Threshold value** | `1` |
| **Datapoints to alarm** | `1 out of 1` |
| **Missing data treatment** | `Treat missing data as not breaching (good)` |
| **Alarm state trigger** | `In alarm` |
| **SNS Action** | Send notification to `security-monitoring-alerts` |

---

## SNS Email Notification Setup

1. Create a **Standard** SNS topic named `security-monitoring-alerts`.
2. Add a subscription with protocol **Email** and your operator address (e.g., `security-alerts@example.com` as a placeholder; never commit personal email addresses).
3. Open your inbox and click **Confirm subscription**—notifications will **not** be delivered while status remains `Pending confirmation`.
4. Ensure the SNS topic policy permits CloudWatch Alarms (`cloudwatch.amazonaws.com`) to publish (configured automatically when attaching the topic in the CloudWatch Alarm wizard).

---

## Testing and Validation

Detailed test cases and CLI verification commands are documented in [`documentation/testing-and-validation.md`](documentation/testing-and-validation.md).

Quick verification command using the AWS CLI (with dummy placeholders):

```bash
aws secretsmanager get-secret-value \
  --secret-id "demo/security-monitoring/app-secret" \
  --region "<REGION>"
```

Expected pipeline validation sequence:
1. Secret retrieval succeeds (do **not** paste or commit the returned `SecretString`).
2. CloudTrail Event History displays `GetSecretValue` within a few minutes.
3. CloudWatch Logs log stream receives the matching JSON event.
4. `SecretAccessCount` increments to `>= 1`.
5. CloudWatch Alarm transitions from `OK` (or `Insufficient data`) to `ALARM`.
6. Confirmed SNS email subscriber receives the alert notification email.

---

## Troubleshooting

Common issues—such as delayed CloudTrail delivery, unmatched metric filter syntax, missing IAM permissions, unconfirmed SNS subscriptions, and S3 bucket policy errors—are documented in [`documentation/troubleshooting.md`](documentation/troubleshooting.md).

---

## Security Best Practices

- **Never hardcode or commit credentials:** Keep access keys, secret values, `.env` files, and account IDs out of Git.
- **Follow least privilege:** Restrict IAM permissions for both Secrets Manager access and CloudTrail log delivery.
- **Protect S3 audit logs:** Enable S3 Block Public Access, default encryption (SSE-S3 or SSE-KMS), versioning, and CloudTrail log file validation.
- **Sanitize screenshots:** Blur or redact AWS Account IDs, ARNs, email addresses, IP addresses, and secret values before uploading images to GitHub.
- **Scope alerts carefully:** Start with `GetSecretValue` on critical secrets to reduce alert fatigue while maintaining visibility.

---

## Cost Considerations and Cleanup

Running this project may incur **small AWS charges** outside Free Tier allowances, including:
- **AWS Secrets Manager:** Per-secret monthly fee plus API call pricing.
- **Amazon S3:** Storage and PUT request charges for archived CloudTrail logs.
- **Amazon CloudWatch:** Log ingestion/storage, custom metrics, and alarm charges.
- **AWS CloudTrail:** First trail management events are generally free in a region; additional trails or data events incur charges.
- **Amazon SNS:** Email notifications above free tier thresholds.

**Recommended cleanup after completing and screenshotting the project:**
1. Delete the CloudWatch Alarm and Metric Filter / Log Group.
2. Delete the SNS subscription and topic.
3. Stop and delete the CloudTrail trail.
4. Empty and delete the S3 audit log bucket.
5. Schedule deletion of the Secrets Manager secret (minimum 7-day recovery window, or immediate via CLI only for dummy test secrets).

---

## Screenshot Walkthrough

> **Attribution:** The console screenshots below are sourced from the public [NextWork "Build a Security Monitoring System" reference project](https://nextwork.ai/projects/a6948fcf-cdce-53e8-9037-892917ce7585?track=high). They illustrate each stage of the monitoring pipeline; replace them with your own redacted AWS Console captures after running the lab in your personal account.

### 1. AWS Secrets Manager
![Secrets Manager Configuration](screenshots/secrets-manager.png)

### 2. CloudTrail & CloudWatch Logs Configuration
![CloudTrail Configuration](screenshots/cloudtrail-configuration.png)

### 3. CloudTrail Event History (`GetSecretValue`)
![CloudTrail GetSecretValue Events](screenshots/cloudtrail-events.png)

### 4. CloudWatch Logs Group
![CloudWatch Logs](screenshots/cloudwatch-logs.png)

### 5. CloudWatch Metric Filter
![CloudWatch Metric Filter](screenshots/metric-filter.png)

### 6. CloudWatch Alarm (`ALARM` State)
![CloudWatch Alarm in ALARM State](screenshots/cloudwatch-alarm.png)

### 7. Amazon SNS Email Alert
![SNS Email Alert Notification](screenshots/sns-email-alert.png)

---

## Key Learnings

- Designing an event-driven monitoring pipeline on AWS without deploying persistent servers.
- Understanding how CloudTrail separates management events from secret payload values for security.
- Writing JSON-based CloudWatch metric filter patterns to convert raw audit logs into actionable metrics.
- Connecting CloudWatch Alarms to Amazon SNS topics for automated incident notification.
- Applying credential hygiene and least-privilege IAM design when working with Secrets Manager.

---

## Future Improvements

- **Infrastructure as Code (IaC):** Provision the entire stack using Terraform or AWS CloudFormation for one-command deployment and teardown.
- **Multi-event coverage:** Monitor additional sensitive API actions (`PutSecretValue`, `DeleteSecret`, `UpdateSecret`, `GetSecretValue` failures).
- **Rich alert formatting:** Route CloudWatch Alarms through Amazon EventBridge and AWS Lambda to send human-readable alerts with caller ARN, IP, and secret name (e.g., to Slack or Microsoft Teams).
- **Automated remediation:** Trigger optional response workflows for repeated unauthorized access attempts.
- **Centralized SIEM integration:** Forward CloudTrail logs to Amazon Security Lake or an external SIEM for cross-account correlation.

---

## Project Author

- **Author:** `<Your Name>`
- **Role / Focus:** Cloud Security & AWS Architecture
- **GitHub:** `https://github.com/<your-username>`
- **LinkedIn:** `https://www.linkedin.com/in/<your-profile>`

*(Replace the placeholders above with your personal profile links before publishing.)*

---

## Reference Resources

- [NextWork — Build a Security Monitoring System](https://nextwork.ai/projects/a6948fcf-cdce-53e8-9037-892917ce7585?track=high)
- [AWS Secrets Manager Documentation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [Monitoring CloudTrail Log Files with Amazon CloudWatch Logs](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/monitor-cloudtrail-log-files-with-cloudwatch-logs.html)
- [Amazon CloudWatch Metric Filter Syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntax.html)
- [Amazon SNS Email Notifications](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html)

---

## License

This project is licensed under the [MIT License](LICENSE).
