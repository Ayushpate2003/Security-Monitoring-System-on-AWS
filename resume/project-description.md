# Resume-Ready Project Description

Use the concise version below on a one-page resume. Replace placeholder links and adjust phrasing only to reflect steps you have personally completed and verified.

---

## Resume Entry

**AWS Security Monitoring System** | *AWS Secrets Manager, CloudTrail, CloudWatch, Amazon S3, Amazon SNS, IAM*  
GitHub: `https://github.com/<your-username>/aws-security-monitoring-system`

- Designed an event-driven AWS security monitoring pipeline to detect sensitive credential access in **AWS Secrets Manager** (`GetSecretValue`) and trigger automated real-time email alerts.
- Configured **AWS CloudTrail** to capture management API events, archive encrypted audit logs in **Amazon S3**, and stream JSON event data to **Amazon CloudWatch Logs** using least-privilege **IAM** roles.
- Implemented a **CloudWatch Metric Filter** and **CloudWatch Alarm** to convert matching `secretsmanager.amazonaws.com` access events into a custom metric (`SecretAccessCount`) and transition to `ALARM` state on threshold breach.
- Integrated **Amazon SNS** email notifications and documented reproducible deployment, validation, troubleshooting, and resource cleanup procedures following AWS security best practices.

---

## Security Concepts Demonstrated

- Continuous auditing and API event logging (AWS CloudTrail)
- Secrets management and access visibility (AWS Secrets Manager)
- Log ingestion, JSON pattern matching, and anomaly alerting (CloudWatch Logs, Metric Filters, Alarms)
- Decoupled incident notification (Amazon SNS)
- Least-privilege IAM design, data minimization, and credential hygiene

---

## Key Skills Demonstrated

- **Cloud Platforms:** Amazon Web Services (AWS)
- **Security & Monitoring:** CloudTrail, CloudWatch Logs, Metric Filters, CloudWatch Alarms, Secrets Manager, IAM
- **Storage & Messaging:** Amazon S3, Amazon SNS
- **Documentation & Tooling:** Technical Documentation, Architecture Diagramming (Mermaid), AWS CLI, Git/GitHub
