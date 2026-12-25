# Architecture Diagram & Component Reference

This document describes the architecture of the **AWS Security Monitoring System** and provides editable Mermaid diagrams for the end-to-end monitoring pipeline.

## Visual Architecture Diagram

![AWS Security Monitoring System Architecture](architecture.png)

## Event-Driven Pipeline (Flowchart)

```mermaid
flowchart TD
    A["AWS Secrets Manager<br/>Stores sensitive credentials"] -->|"GetSecretValue API Call"| B["AWS CloudTrail<br/>Records management events"]
    B -->|"Writes .json.gz log files"| C["Amazon S3<br/>Durable audit log archive"]
    B -->|"Streams events via IAM role"| D["Amazon CloudWatch Logs<br/>Log group ingestion"]
    D -->|"JSON filter pattern match"| E["CloudWatch Metric Filter<br/>SecretAccessCount = 1"]
    E -->|"Publishes custom metric"| F["CloudWatch Alarm<br/>Threshold >= 1"]
    F -->|"Alarm state action"| G["Amazon SNS<br/>security-monitoring-alerts"]
    G -->|"Email delivery"| H["Email Notification<br/>Security Operator"]

    style A fill:#DD344C,stroke:#ffffff,stroke-width:1px,color:#ffffff
    style B fill:#E7157B,stroke:#ffffff,stroke-width:1px,color:#ffffff
    style C fill:#3F8624,stroke:#ffffff,stroke-width:1px,color:#ffffff
    style D fill:#FF4F8B,stroke:#ffffff,stroke-width:1px,color:#ffffff
    style E fill:#8C4FFF,stroke:#ffffff,stroke-width:1px,color:#ffffff
    style F fill:#FF9900,stroke:#ffffff,stroke-width:1px,color:#111827
    style G fill:#D9A741,stroke:#ffffff,stroke-width:1px,color:#111827
    style H fill:#2563EB,stroke:#ffffff,stroke-width:1px,color:#ffffff
```

## Runtime Interaction (Sequence Diagram)

```mermaid
sequenceDiagram
    participant User as IAM User / Workload
    participant SM as AWS Secrets Manager
    participant CT as AWS CloudTrail
    participant S3 as Amazon S3 (Audit Logs)
    participant CWL as CloudWatch Logs
    participant MF as Metric Filter
    participant ALM as CloudWatch Alarm
    participant SNS as Amazon SNS
    participant Email as Operator Email

    User->>SM: GetSecretValue(secretId)
    SM-->>User: Returns secret value (not logged)
    SM->>CT: Emits management API event metadata
    CT->>S3: Archives encrypted log file (.json.gz)
    CT->>CWL: Streams JSON event to log group
    CWL->>MF: Evaluates filter pattern
    MF->>ALM: Increments SecretAccessCount (+1)
    ALM->>SNS: State ALARM (threshold >= 1)
    SNS->>Email: Sends real-time security alert email
```

## Component Responsibilities

| Stage | Service | Security / Monitoring Function |
| :--- | :--- | :--- |
| 1 | **AWS Secrets Manager** | Centralizes sensitive credentials and ensures secret retrieval occurs through audited API calls. |
| 2 | **AWS CloudTrail** | Captures API metadata (`userIdentity`, `eventName`, `eventTime`, `sourceIPAddress`, `awsRegion`) without recording plaintext secret values. |
| 3 | **Amazon S3** | Provides durable, encrypted, versioned storage for CloudTrail audit logs to support forensics and compliance. |
| 4 | **Amazon CloudWatch Logs** | Aggregates streamed CloudTrail events in a searchable log group for near-real-time evaluation. |
| 5 | **CloudWatch Metric Filter** | Converts matching JSON log entries into a quantitative custom metric (`SecretAccessCount`). |
| 6 | **CloudWatch Alarm** | Monitors metric thresholds and transitions to `ALARM` state upon secret access detection. |
| 7 | **Amazon SNS** | Decouples alert detection from notification delivery and supports fan-out to one or more subscribers. |
| 8 | **Email Notification** | Delivers timely alerts to the operator or security team for investigation. |

## Security Boundaries & Trust Controls

- **IAM Least Privilege:** CloudTrail assumes a dedicated IAM role permitted only to create log streams and put log events into the target CloudWatch log group.
- **Data Minimization:** Plaintext secrets are never written to S3, CloudWatch Logs, or SNS email messages.
- **S3 Protection:** Block Public Access, encryption at rest, and CloudTrail log file validation protect archived audit trails from unauthorized disclosure or tampering.
