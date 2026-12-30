---
title: "AWS cloud security lab"
summary: "A fictional retailer's AWS account, secured one layer at a time from identity to incident response."
weight: 2
---

**August – December 2026** · AWS, Terraform, Open Policy Agent, Trivy · UC Berkeley coursework

Puzzle Peace Co. is a made-up online jigsaw puzzle shop with about 40 employees. Over seven labs I secured its AWS account layer by layer, then combined the labs into one Terraform design.

[![Architecture diagram: employees sign in through IAM Identity Center to reach encrypted S3 buckets. Customers reach the storefront through an HTTPS load balancer. CloudTrail and GuardDuty feed an automated responder.](architecture.png)](architecture.png)

*Select the diagram to see it full size.*

## What I built

- **Identity:** least-privilege IAM policies for each team, with MFA and one-hour sessions through IAM Identity Center.
- **Data:** S3 buckets encrypted with their own KMS keys.
- **Network:** a VPC in three tiers. The database sits in a private subnet, and customers connect only over HTTPS.
- **Detection and response:** CloudTrail and GuardDuty findings trigger a Lambda function that responds and sends an alert.
- **Zero trust:** an Open Policy Agent policy that weighs identity, device posture and current risk.

## What I found

- One IAM policy gave away far more access than its owner needed. I narrowed it and wrote up the finding.
- A Trivy scan found 13 known vulnerabilities in the storefront's dependencies, 5 of them high severity. Upgrading brought that to zero.
