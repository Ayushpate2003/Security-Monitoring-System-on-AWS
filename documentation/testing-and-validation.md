# Testing and Validation Guide

Use this checklist to validate every stage of the AWS Security Monitoring System after deployment.

> **Evidence Policy:** Record your own test date, region, and redacted screenshots after running these tests in your AWS account. Do not mark tests as passed without observing the actual output.

---

## Test Plan Summary

| Test ID | Stage | Action | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Secrets Manager | Retrieve dummy secret value | API succeeds; secret value returned (never commit output) | Pending |
| **TC-02** | CloudTrail | Check Event History for `GetSecretValue` | Event appears with `secretsmanager.amazonaws.com` | Pending |
| **TC-03** | Amazon S3 | Inspect CloudTrail bucket prefix | Gzipped `.json.gz` audit log file is created | Pending |
| **TC-04** | CloudWatch Logs | Inspect `/aws/cloudtrail/security-monitoring` | Log stream displays JSON `GetSecretValue` event | Pending |
| **TC-05** | Metric Filter | Check `SecretAccessCount` custom metric | Datapoint `>= 1` appears after secret retrieval | Pending |
| **TC-06** | CloudWatch Alarm | Observe alarm state after metric emission | Transitions to `ALARM` within 1–2 evaluation periods | Pending |
| **TC-07** | Amazon SNS | Confirm email subscription & inbox | Subscription is `Confirmed`; alert email arrives | Pending |

---

## Step-by-Step Validation Commands

Replace `<REGION>` with your deployed AWS region.

### 1. Trigger a Secret Access Event (TC-01)

```bash
aws secretsmanager get-secret-value \
  --secret-id "demo/security-monitoring/app-secret" \
  --region "<REGION>" \
  --query "Name" \
  --output text
```

Using `--query "Name"` confirms the read succeeded **without printing the secret value** to your terminal or screenshots.

### 2. Verify CloudTrail Event History (TC-02)

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=GetSecretValue \
  --max-items 5 \
  --region "<REGION>" \
  --query "Events[].{Time:EventTime,User:Username,Source:EventSource}" \
  --output table
```

### 3. Verify CloudWatch Logs Metric Filter (TC-05)

```bash
aws logs describe-metric-filters \
  --log-group-name "/aws/cloudtrail/security-monitoring" \
  --region "<REGION>" \
  --query "metricFilters[].{Name:filterName,Pattern:filterPattern}" \
  --output table
```

### 4. Verify CloudWatch Alarm State (TC-06)

```bash
aws cloudwatch describe-alarms \
  --alarm-names "SecretsManager-Unauthorized-Access-Alarm" \
  --region "<REGION>" \
  --query "MetricAlarms[].{Name:AlarmName,State:StateValue,Reason:StateReason}" \
  --output table
```

### 5. Verify SNS Subscription Status (TC-07)

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn "arn:aws:sns:<REGION>:<AWS_ACCOUNT_ID>:security-monitoring-alerts" \
  --region "<REGION>" \
  --query "Subscriptions[].{Protocol:Protocol,Status:SubscriptionArn}" \
  --output table
```

Confirmed email subscriptions show an ARN rather than `PendingConfirmation`.

---

## Negative Test (No Alert Expected)

Wait at least one full alarm period (e.g., 5 minutes) without calling `GetSecretValue`:

- `SecretAccessCount` should remain `0` (or missing, treated as not breaching).
- The alarm should return to `OK` state automatically.
- No spurious alert email should be sent.
