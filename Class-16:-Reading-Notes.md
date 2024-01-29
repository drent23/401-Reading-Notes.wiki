# Cloud Identity and Access Management (IAM) with AWS [Lessons Learned from the Capital One Data Breach (PDF)] (https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)
- IAM is an important part of IT security programs, both on-prem and in the cloud.  AWS provides several features that enable and simplify some of the components of an IAM system.

## What were the three commands used for the attack?
- The 3 commands used for this attack were as follows: 
1. "Get Credentials" which enabled attackers to gain elevated role access login credentials
2. "List Buckets" which enabled them to see the files and folders 
3. "Download Files" which enabled them to download the files, which they later posted to Slack.


## What misconfiguration of AWS components allowed the attacker to access sensitive data?
- A misconfigured Web Application Firewall, or WAF, enabled unauthorized access of an EC2 instance metadata which led to a Server-side Request Forgery, or SSRF, using that metadata.

## What are two of the AWS Governance practices that could have prevented such attack?
- Two of the AWS Governance policies that stood out the most to me were:
1. Review all access and permissions of entities/identities to data storages, like AWS S3 buckets.
2. Don't allow EC2 instances to have IAM roles that allow attaching or replacing role policies.

## Things I want to know more about
- I hope to learn a lot more about AWS in future training in order to better prepare myself to help an organization prevent these types of attacks. 