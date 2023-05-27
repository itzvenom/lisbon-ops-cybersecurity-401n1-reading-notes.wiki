![https://www.bluematador.com/hs-fs/hubfs/blog/new/How-Amazon-CloudWatch-Works.png?width=604&name=How-Amazon-CloudWatch-Works.png](https://www.bluematador.com/hs-fs/hubfs/blog/new/How-Amazon-CloudWatch-Works.png?width=604&name=How-Amazon-CloudWatch-Works.png)

_Source: bluematador.com_

## Explain CloudWatch Events to a non-technical friend.

CloudWatch events are like birthdays from your friends that you insert into a calendar so you can keep track of it.
It allows you to setup "triggers" based on events that happen in your AWS environment. For example, when a new EC2 instance launches, or an S3 bucket gets an object uploaded, a new IAM role etc. When those events happen, CloudWatch can trigger other actions like start a Lambda function, notify someone by email, change a resource's state, etc. It helps automate actions based on events in your AWS resources.

## What do CloudWatch Logs helps us achieve?

CloudWatch is a log viewer and storage system. All your AWS resources that produce logs (EC2 instances, Lambda functions, APIs, etc) can stream their logs to CloudWatch Logs. This gives you a central place to view and analyse all the application and resource logs.
It helps with troubleshooting, monitoring, and security when you have all your log data in one place.

## What capabilities does CloudWatch Anomaly detection have?

It can actually detect abnormal behaviour in your log data and metrics. It uses machine learning to establish a "normal" baseline, and then detects when that baseline changes in a way that indicates an anomaly or issue. This helps identify problems and issues faster than if you were manually reviewing logs and metrics. It's a form of automated problem detection.

## Things I want to know more about