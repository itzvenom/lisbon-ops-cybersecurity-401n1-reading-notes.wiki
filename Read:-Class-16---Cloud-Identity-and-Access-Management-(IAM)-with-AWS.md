# [Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)

## What were the three commands used for the attack?

The attacker used the following three AWS CLI commands:

- http://169.254.169.254/iam/security-credentials/*****-WAF-Role -
This API call was used to get the temporary credentials for the compromised IAM role, which then enabled access to the S3 buckets.

- aws s3 ls -
This command was used to list all the S3 buckets that the compromised IAM role had access to.

- aws s3 sync s3://somebucket -
This command was used to download all the contents from one of the accessible S3 buckets.

## What misconfiguration of AWS components allowed the attacker to access sensitive data?

According to page 9, the Financial Institution intrusion resulted from a flawed configuration performed as part of the bank’s security responsibilities and discrete from the underlying AWS-secured infrastructure. Moreover, the Financial Institution's security team was not aware of unauthorized identities and credentials used to access the AWS Management Console. This lack of awareness allowed the hacker to enter the environment. Therefore, it was a misconfiguration and lack of awareness that allowed the attacker to access sensitive data.

A misconfigured Web Application Firewall (WAF) that allowed the attacker to make API calls to the EC2 instance metadata service and obtain temporary credentials for an IAM role with excessive permissions.

This IAM role then gave the attacker access to S3 buckets containing the sensitive data that was compromised.

The main takeaway is that proper configuration of AWS WAF and restricting permissions of IAM roles are critical to prevent these types of breaches. Excessive permissions and misconfigurations, even if resources are not publicly exposed, can still be exploited.

## What are two of the AWS Governance practices that could have prevented such attack?

According to page 7, two AWS governance practices that could have prevented such attacks could be:

Review all access paths and permissions from identities to data storages. Use CIEM solutions to automate the detection of over-privileged identities and over-exposed data.

This could have prevented the attack by identifying the misconfigured WAF that gave the attacker access to the EC2 instance metadata and the IAM role with excessive permissions. CIEM solutions would routinely scan the AWS environment and flag any issues like this for remediation.

Ensure each application, EC2 instance, or autoscaling group has its own IAM role. Do not share roles across unrelated applications.

This could have prevented the attack by not giving the WAF role excessive permissions to list and sync S3 buckets, which it did not require for its normal functions. By ensuring each resource has its own least privileged role, any compromise would have limited impact.


## Things I want to know more about