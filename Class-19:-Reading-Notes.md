# Cloud Detective Controls [What is Amazon GuardDuty?] (https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) [Threat Detection on AWS: An Introduction to Amazon GuardDuty] (https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)
- Implementing detective devices and controls that monitor resources serves to enhance the management of networks, especially in the cloud. GuardDuty is an AWS tool that manages threat detection to help protect AWS environments.

## What are some of the IoCs that GuardDuty can detect?
- Some of the Indicators of Compromise, or IoCs, that GuardDuty detects include anomalies like escalation of privileges; use of exposed credentials; communication with malicious IP addresses, domains, presence of malware on your Amazon EC2 instances and container workloads; and discovery of unusual patterns of login events on your database. (Source: https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

## What are some of the data sources which GuardDuty can use?
- GuardDuty uses data sources such as AWS CloudTrail management events, AWS CloudTrail event logs, VPC flow logs (from Amazon EC2 instances), DNS logs, Kubernetes audit logs, RDS login activity, S3 logs, EBS volumes, Runtime monitoring, and Lambda network activity logs. (Source: https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

## How does GuardDuty use access behavior to spot potential malicious activity?
- GuardDuty monitors access behavior for signs of compromise, such as unauthorized infrastructure deployments, like instances deployed in a region that hasn't been used before or unusual API calls like a password policy change to reduce password strength. (Source: https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

## Things I want to know more about
- I'm looking forward to learning more and getting some hands-on practice with GuardDuty. 