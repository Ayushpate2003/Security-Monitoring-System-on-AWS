# Implementation Guide — AWS Security Monitoring System

This guide walks through deploying the monitoring pipeline in your own AWS account using dummy values and placeholder identifiers.

> **Cost Warning:** Some services used below (Secrets Manager, S3 storage, CloudWatch Logs/Alarms, additional CloudTrail trails) can incur AWS charges outside the Free Tier. Delete all test resources when finished.

---

## Prerequisites

- An AWS account with permissions to manage Secrets Manager, CloudTrail, S3, CloudWatch, SNS, and IAM.
- AWS CLI v2 installed and configured (optional, for CLI-based verification).
- A dedicated AWS region `<REGION>` (e.g., `us-east-1`) used consistently across all resources.
- An email address you can access to confirm the SNS subscription (do **not** commit your real email address to Git).

---

## Step 1: Create a Secret in AWS Secrets Manager

1. Open the **AWS Secrets Manager** console in `<REGION>`.
2. Choose **Store a new secret**.
3. Select **Other type of secret**.
4. Add dummy key-value pairs only, for example:
   - Key: `api_key` | Value: `dummy-placeholder-value-do-not-use`
5. Name the secret: `demo/security-monitoring/app-secret`.
6. Keep default automatic rotation disabled for this lab and click **Store**.

![AWS Secrets Manager — Reference Screenshot](../screenshots/secrets-manager.png)

---

## Step 2: Create a CloudTrail Trail with S3 Storage

1. Open the **AWS CloudTrail** console in `<REGION>`.
2. Choose **Trails** → **Create trail**.
3. Configure:
   - **Trail name:** `security-monitoring-trail`
   - **Storage location:** Create new S3 bucket (e.g., `<UNIQUE_BUCKET_PREFIX>-cloudtrail-logs-<REGION>`).
   - **Log file SSE-KMS encryption:** Optional for lab; recommended for production.
   - **Log file validation:** **Enabled**.
4. Under **CloudWatch Logs**, check **Enabled**:
   - **Log group:** Create new → `/aws/cloudtrail/security-monitoring`.
   - **IAM Role:** Create new → `CloudTrail_CloudWatchLogs_Role_SecMon`.
5. Under **Choose log events**, select **Management events** and ensure **Read** and **Write** are both checked (`GetSecretValue` is a **Read** management event).
6. Review settings and choose **Create trail**.

![CloudTrail Configuration — Reference Screenshot](../screenshots/cloudtrail-configuration.png)

---

## Step 3: Trigger and Inspect a Baseline CloudTrail Event

1. Return to **AWS Secrets Manager**, open `demo/security-monitoring/app-secret`, and click **Retrieve secret value** (or run the AWS CLI command in [`testing-and-validation.md`](testing-and-validation.md)).
2. Open **AWS CloudTrail** → **Event history**.
3. Filter by **Event name** = `GetSecretValue`.
4. Confirm an event appears with `eventSource`: `secretsmanager.amazonaws.com` (may take a few minutes to appear).

![CloudTrail Event History — Reference Screenshot](../screenshots/cloudtrail-events.png)

---

## Step 4: Verify CloudWatch Logs Ingestion

1. Open **Amazon CloudWatch** → **Logs** → **Log groups**.
2. Open `/aws/cloudtrail/security-monitoring`.
3. Select the latest log stream and verify JSON CloudTrail events are arriving.

![CloudWatch Logs — Reference Screenshot](../screenshots/cloudwatch-logs.png)

---

## Step 5: Create a CloudWatch Metric Filter

1. Inside `/aws/cloudtrail/security-monitoring`, open the **Metric filters** tab and choose **Create metric filter**.
2. Enter the **Filter pattern**:

   ```text
   { ($.eventSource = "secretsmanager.amazonaws.com") && ($.eventName = "GetSecretValue") }
   ```

   *(Optional: narrow to the demo secret by adding `&& ($.requestParameters.secretId = "*demo/security-monitoring/app-secret*")`.)*

3. Click **Next** and configure:
   - **Filter name:** `SecretsManagerGetSecretValueFilter`
   - **Metric namespace:** `SecurityMonitoring/SecretsManager`
   - **Metric name:** `SecretAccessCount`
   - **Metric value:** `1`
   - **Default value:** `0`
4. Review and choose **Create metric filter**.

![CloudWatch Metric Filter — Reference Screenshot](../screenshots/metric-filter.png)

---

## Step 6: Create an Amazon SNS Topic and Email Subscription

1. Open **Amazon SNS** → **Topics** → **Create topic**.
2. Select **Standard** and name it `security-monitoring-alerts`.
3. Click **Create topic**.
4. Inside the topic, choose **Create subscription**:
   - **Protocol:** `Email`
   - **Endpoint:** Your notification email address (placeholder: `security-alerts@example.com`).
5. Click **Create subscription**.
6. Open your email inbox and click **Confirm subscription** in the AWS Notifications message.

---

## Step 7: Create a CloudWatch Alarm

1. Open **Amazon CloudWatch** → **Alarms** → **All alarms** → **Create alarm**.
2. Choose **Select metric** → `SecurityMonitoring/SecretsManager` → `SecretAccessCount`.
3. Configure conditions:
   - **Statistic:** `Sum`
   - **Period:** `5 minutes` (or `1 minute`)
   - **Threshold type:** `Static`
   - **Whenever SecretAccessCount is...:** `Greater/Equal` (`>=`) `1`
   - **Additional configuration → Missing data treatment:** `Treat missing data as not breaching (good)`
4. Under **Notification**:
   - **Alarm state trigger:** `In alarm`
   - **Select an existing SNS topic:** `security-monitoring-alerts`
5. Name the alarm `SecretsManager-Unauthorized-Access-Alarm` and choose **Create alarm**.

![CloudWatch Alarm — Reference Screenshot](../screenshots/cloudwatch-alarm.png)

---

## Step 8: Test End-to-End Alerting

Follow the verification steps in [`testing-and-validation.md`](testing-and-validation.md) to trigger a new `GetSecretValue` event, confirm the alarm transitions to `ALARM`, and verify email delivery.

![SNS Email Alert — Reference Screenshot](../screenshots/sns-email-alert.png)

---

## Step 9: Resource Cleanup

When you have finished testing and capturing screenshots:

1. Delete the CloudWatch Alarm (`SecretsManager-Unauthorized-Access-Alarm`).
2. Delete the CloudWatch Metric Filter and Log Group (`/aws/cloudtrail/security-monitoring`).
3. Delete the SNS subscription and topic (`security-monitoring-alerts`).
4. Delete the CloudTrail trail (`security-monitoring-trail`).
5. Empty and delete the S3 audit log bucket.
6. Delete the Secrets Manager secret (`demo/security-monitoring/app-secret`).
7. Delete the IAM role (`CloudTrail_CloudWatchLogs_Role_SecMon`) if no longer needed.
