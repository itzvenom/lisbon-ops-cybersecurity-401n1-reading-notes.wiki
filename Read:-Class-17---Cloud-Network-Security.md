# Article Analysis - [What is a virtual private cloud (VPC)?](https://www.ibm.com/cloud/learn/vpc)

## What are some of the key features of the VPC model?

The VPC model offers several benefits for businesses. It provides flexibility by allowing customers to create a virtual network of the size they need and then expand or reduce it on the fly to match their current requirements. This agile infrastructure lets companies adapt quickly to changes. The VPC architecture also aims to be highly available, using redundant components and designs that keep applications and services up and running even if some failures occur.

Security is another key focus, as VPCs give customers full control over who and what can access their resources. Each VPC is isolated from other customers', protecting data and apps from unauthorized access. VPCs strive for affordability by leveraging the cost benefits of cloud computing. Businesses can save on upfront capital costs, manage resources programmatically and scale them up or down automatically.

## What are the three tiers that comprise the three-tier architecture model?

The article above describes common application architecture with three tiers: a front-end tier facing users, a middleware layer handling business logic and an underlying database tier. The presentation tier displays information to users via web interfaces. The application tier carries out the actual work like processing transactions. Lastly, the database tier stores and retrieves data needed by the applications. 

In a VPC, each tier resides in a dedicated subnet with a unique, secure IP range.

## Describe the differences between a VPC and a VPN to someone you know from your previous job.

![https://tudip.com/wp-content/uploads/2021/04/Difference_between_VPC_Peering_and_VPN_01.png](https://tudip.com/wp-content/uploads/2021/04/Difference_between_VPC_Peering_and_VPN_01.png)
_Source: tudip.com_

A VPC is like a virtual private network inside a public cloud, like Amazon Web Services. You create a VPC within AWS, and it acts as a virtual datacenter where you can launch AWS resources like EC2 instances, databases, etc. Your VPC has its own IP address range that is separate from the public internet and other VPCs. This allows you to have a private, isolated network environment within the AWS cloud.

On the other hand, a VPN stands for Virtual Private Network. It creates an encrypted tunnel between two networks, allowing them to securely communicate and operate as if they were on the same private network. One common use of a VPN is to connect your company's internal network to a remote office or an employee's home network, so that remote employees can access the company network securely.

## Things I want to know