---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Learn the fundamentals of Amazon Virtual Private Cloud (VPC).
* Understand how networking works within the AWS environment.
* Learn how to create and configure a custom VPC.
* Practice deploying AWS resources inside a VPC.

### Tasks to be carried out this week:
| Day | Task | Start day | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Reviewed the core IAM concepts covered during Week 2.<br>- Explored the foundational concepts of Amazon VPC and cloud networking principles.<br>- Studied CIDR blocks, IPv4 addressing structures, and VPC architectural design. | 28/09 | 28/09 | https://000011.awsstudygroup.com/vi/1-introduce/ |
| 3 | - Reviewed the IAM concepts from Week 2.<br>- Learned the basics of Amazon VPC and cloud networking.<br>- Understood CIDR blocks, IP addresses, and VPC layout. | 29/09 | 29/09 | https://000011.awsstudygroup.com/vi/3-createvpc/ |
| 4 | - Created and set up an Internet Gateway.<br>- Connected Route Tables to Subnets.<br>- Tested internet access from the Public Subnet. | 30/09 | 30/09 | https://000011.awsstudygroup.com/vi/4-creategateway/ |
| 5 | - Created an EC2 instance in the custom VPC.<br>- Set up Security Groups and Network ACLs.<br>- Tested SSH connection to the EC2 instance. | 01/10 | 01/10 | https://000011.awsstudygroup.com/vi/5-launchinstance/ |
| 6 | - Checked the VPC architecture built during the week.<br>- Fixed any network issues that came up.<br>- Completed the lab exercise and summarized what was learned. | 02/10 | 02/10 | https://000011.awsstudygroup.com/vi/6-cleanup/ |


### Week 3 Achievements:

* Understood the purpose of Amazon Virtual Private Cloud (VPC) and how it helps build secure, isolated cloud networks.

* Learned the functions and purposes of the main VPC components, including:
  * VPC and Subnets for creating isolated cloud environments and dividing network traffic into Public and Private segments.
  * Route Tables and Internet Gateway for directing traffic and enabling internet access for resources in the Public Subnet.
  * Security Groups and Network ACLs acting as firewalls to control inbound and outbound traffic at both the instance and subnet levels.

* Successfully created a custom VPC, configured both Public and Private Subnets, and set up an Internet Gateway and Route Tables.

* Launched an EC2 instance inside the custom VPC and tested network connectivity through secure SSH connections, including troubleshooting network issues and verifying overall architecture setup.

* Learned the basic differences between Security Groups and Network ACLs, understood how different networking parts work together to let AWS resources communicate securely, and completed all practical VPC exercises.

* By the end of the third week, I had become comfortable with core cloud networking fundamentals using the AWS Management Console, establishing a solid foundation for upcoming storage and infrastructure topics.