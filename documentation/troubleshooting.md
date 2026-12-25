# Troubleshooting Guide

Common issues encountered when deploying the AWS Security Monitoring System and how to resolve them.

---

## 1. `GetSecretValue` Does Not Appear in CloudTrail

**Symptoms:**
- You retrieved the secret, but CloudTrail Event History or CloudWatch Logs does not show the event.

**Checks & Fixes:**
- **Wait for propagation:** CloudTrail events typically take a few minutes (occasionally up to 15 minutes) to appear in Event History and S3.
- **Confirm Read Management Events are enabled:** In your trail configuration, verify **Management events** includes **Read** events. `GetSecretValue` is a read event; write-only trails will miss it.
- **Verify AWS Region:** Ensure CloudTrail, Secrets Manager, and CloudWatch are inspected in the same `<REGION>` (unless the trail is configured as multi-region).

---

## 2. CloudWatch Log Group Receives No Events

**Symptoms:**
- CloudTrail writes to S3, but `/aws/cloudtrail/security-monitoring` is empty.

**Checks & Fixes:**
- **Check IAM role permissions:** Verify the IAM role attached to the trail allows `logs:CreateLogStream` and `logs:PutLogEvents` on the target log group ARN.
- **Check trail CloudWatch status:** On the trail details page, review the **CloudWatch Logs** delivery error indicator if present.
- **Verify log group name matches:** Confirm the trail targets the exact log group you are inspecting.

---

## 3. Metric Filter Does Not Increment `SecretAccessCount`

**Symptoms:**
- JSON `GetSecretValue` events appear in CloudWatch Logs, but the custom metric stays empty or at `0`.

**Checks & Fixes:**
- **Validate JSON filter syntax:** Use the **Test pattern** feature in the CloudWatch Logs Metric Filter wizard against a real log event.
- **Check field names and casing:**

  ```text
  { ($.eventSource = "secretsmanager.amazonaws.com") && ($.eventName = "GetSecretValue") }
  ```

- **Check secret ARN vs. secret name:** Some callers pass the full ARN in `requestParameters.secretId`, while others pass the friendly name. Using wildcards (`"*demo/security-monitoring/app-secret*"`) handles both.
- **Verify you triggered a new event:** Metric filters only evaluate **new** log events ingested after the filter was created.

---

## 4. CloudWatch Alarm Stays in `INSUFFICIENT_DATA`

**Symptoms:**
- The alarm never enters `OK` or `ALARM`.

**Checks & Fixes:**
- **Wait for the first evaluation:** After creating an alarm, it may remain in `INSUFFICIENT_DATA` until data arrives or one evaluation period passes.
- **Check Missing data treatment:** Set it to **Treat missing data as not breaching (good)** so quiet periods show `OK` rather than `INSUFFICIENT_DATA`.
- **Confirm metric namespace and name match exactly:** Verify the alarm queries `SecurityMonitoring/SecretsManager` → `SecretAccessCount`.

---

## 5. Alarm Triggers `ALARM`, but No Email Arrives

**Symptoms:**
- CloudWatch Alarm history shows an action sent to SNS, but no email reaches your inbox.

**Checks & Fixes:**
- **Confirm SNS subscription:** Check **Amazon SNS → Subscriptions**. If status is `Pending confirmation`, click the confirmation link in your email (or resend confirmation).
- **Check spam/junk folder:** AWS Notifications emails can be filtered automatically.
- **Check SNS topic access policy:** Ensure `cloudwatch.amazonaws.com` is allowed to invoke `sns:Publish` on the topic.
- **Verify alarm action trigger:** Confirm the action is configured for the **In alarm** state (not only `OK`).

---

## 6. S3 Bucket Creation or Delivery Errors

**Symptoms:**
- CloudTrail reports access denied when writing logs to S3.

**Checks & Fixes:**
- Let the CloudTrail console generate the bucket policy automatically when creating the trail, or verify the policy grants `cloudtrail.amazonaws.com` both `s3:GetBucketAcl` and `s3:PutObject` with `s3:x-amz-acl: bucket-owner-full-control`.
- Ensure the bucket region matches the trail home region when using single-region settings.
