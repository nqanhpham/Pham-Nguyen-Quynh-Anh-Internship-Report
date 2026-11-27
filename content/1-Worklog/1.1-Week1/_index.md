---
title: "Week 1 Worklog"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* Get to know and connect with the members of the First Cloud AI Journey.
* Learn about the internship program and the learning environment of First Cloud AI Journey.
* Understand the basic AWS and its core services.
* Explore how to use the AWS Management Console and AWS CLI.
* Practice deploying an Amazon EC2 instance and executing basic AWS management tasks.

### Tasks to be carried out this week:
| Day | Task | Start day | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Attended the internship orientation session<br>- Review the internship policies and study guidelines. | 14/9 | 14/9 | |
| 2 | - Learn the fundamentals of AWS and Cloud Computing.<br>- Explore major service categories, including Compute, Storage, Networking, and Database<br>- Document the purpose and typical use cases for each group. | 15/9 | 15/9 | https://000003.awsstudygroup.com/vi/3-prerequisite/ |
| 3 | - Create an AWS Free Tier account<br>- Explore the AWS Management Console interface<br>- Install the AWS CLI on the local machine<br>- Configure the Access Key, Secret Access Key, and Default Region<br>- Execute basic AWS CLI commands to verify the setup. | 16/9 | 16/9 | https://000003.awsstudygroup.com/vi/3-prerequisite/ |
| 4 | - Learn the fundamentals of Amazon EC2<br>- Study Instance Types, AMIs, EBS, and Elastic IP<br>- Learn how to create a Key Pair and connect to an EC2 instance via SSH. | 17/9 | 17/9 | https://000003.awsstudygroup.com/vi/3-prerequisite/ |
| 5 | - Practiced Launch an Amazon EC2 instance<br>- Configure the Security Group settings<br>- Establish an SSH connection to the EC2 instance<br>- Attach an EBS volume and verify instance operation. | 18/9 | 18/9 | https://000003.awsstudygroup.com/vi/3-prerequisite/ |


### Week 1 Achievements:

* During the first week, I got to know and connect with the members of the First Cloud AI Journey, as well as familiarized myself with the internship program and its learning environment. By attending the orientation session, I reviewed the internship policies and study guidelines to understand the program's requirements.

* Additionally, I learned the fundamentals of AWS and Cloud Computing. I explored major service categories, including Compute, Storage, Networking, and Database, and documented the purpose and typical use cases for each group. These insights helped me understand how AWS provides cloud infrastructure and services.

* Furthermore, I gained hands-on experience in deploying and managing production-ready Amazon EC2 instances:
  * Successfully created and configured EC2 instances across both Public Subnets (with public IPs for direct internet access) and Private Subnets (hidden and secure without public IPs), utilizing Amazon Linux 2023, custom AMIs, key pairs, and security groups.
  * Practiced secure shell (SSH) connections to public instances and mastered multi-hop tunneling to private instances, as well as explored modern access methods using EC2 Instance Connect Endpoints (EIC) and AWS Systems Manager Session Manager for auditing and secure management without opening inbound port 22.
  * Designed and deployed a highly available NAT Gateway associated with an Elastic IP (EIP) and configured dedicated private route tables, successfully enabling secure outbound internet access for private instances while blocking unauthorized inbound traffic.
  * Utilized AWS VPC Reachability Analyzer to statically verify network paths, security group rules, and routing configurations between public and private resources without sending live traffic.
  * Implemented Amazon CloudWatch monitoring and alerting by tracking critical metrics such as NAT Gateway packet drops, setting up SNS email alarms, analyzing VPC Flow Logs for rejected connections, and creating operational monitoring dashboards.

* By the end of the first week, I had built a starting point in AWS cloud architecture, server deployment, and network security, providing a great stepping stone for exploring more cloud services in the coming weeks.

### Summary of Theoretical Knowledge: Amazon EC2 Deployment & Production-Ready Infrastructure Management

#### Part 1: Creating EC2 Instances (EC2 Public & EC2 Private Subnet)
* **Amazon EC2 Overview:** A cloud computing service that allows the deployment of virtual servers within the AWS Cloud.
* **Deployment Architecture:**
  * **EC2 Public:** Located in a Public Subnet with an allocated Public IP, enabling direct internet access.
  * **EC2 Private:** Located in a Private Subnet without a Public IP (maximum security, isolated on the internet), handling internal traffic only.
* **Basic Configuration Steps:**
  * **AMI (Amazon Machine Image):** Select a standard operating system (e.g., Amazon Linux 2023).
  * **Instance Type:** Choose the appropriate hardware configuration (e.g., `t3.micro` / `t2.micro` within the Free Tier).
  * **Key Pair:** Create and securely store `.pem` files (for direct SSH) or `.ppk` files (for conversion tools on Windows).
  * **Security Group:** Configure firewall rules to control inbound and outbound network traffic per subnet.
  * **Status Checks:** Verify that the instance reaches `3/3 checks passed` and `Running` status before usage.

#### Part 2: Network Connectivity Testing (Basic SSH & Routing)
* **Connecting to EC2 Public:** Use Visual Studio Code (Remote - SSH extension) or a terminal with the `.pem` file via the Public IP.
* **Connecting to EC2 Private (via EC2 Public):**
  * Since the EC2 Private lacks a Public IP, transfer the key file (`.pem`) to the EC2 Public instance using the `pscp` tool.
  * From the EC2 Public terminal, grant restricted permissions to the key (`chmod 400`) and use SSH to connect to the Private IP of the EC2 Private instance.
* **Internet Testing:** Pinging the internet from the EC2 Private instance will fail at this stage since no NAT Gateway is present yet.

#### Part 3: Creating a NAT Gateway and Configuring Route Tables
* **NAT Gateway Concept:** A managed service enabling instances in a private subnet to connect to the internet (download updates, call APIs) while blocking inbound connections from the outside.
* **Associated Components:**
  * **Elastic IP (EIP):** A static IPv4 address required for the NAT Gateway to act as a public identifier on the internet.
  * **Dedicated Route Table for Private Subnet:** Routes unknown traffic (`0.0.0.0/0`) through the NAT Gateway instead of the Internet Gateway (IGW).
* **Workflow:** `EC2 Private → Private Subnet → NAT Gateway → Internet Gateway → Internet`

#### Part 4: Using Reachability Analyzer
* **Overview:** A static network configuration analysis tool in VPC used to verify connectivity between resources (e.g., from EC2 Public to EC2 Private) without sending actual packets.
* **Benefits:** Cost-effective, quick results, and detailed analysis of both Forward Paths and Reverse Paths.
* **Scope of Analysis:** Validates Security Groups, Network ACLs, Route Tables, and ENI configurations.

#### Part 5: Advanced Access Methods (EIC Endpoint & Systems Manager Session Manager)
* **EC2 Instance Connect Endpoint (EIC Endpoint):** A modern alternative to traditional bastion hosts, allowing secure connectivity to EC2 instances in private subnets via SSH/RDP without public IPs.
* **AWS Systems Manager Session Manager:**
  * **Characteristics:** Provides secure, browser-based interactive shell access without requiring SSH keys, bastion hosts, or open inbound ports (port 22) in Security Groups.
  * **Requirements:** Attach the `AmazonSSMManagedInstanceCore` IAM Role to the EC2 instances and configure VPC Endpoints (`ssm`, `ssmmessages`, `ec2messages`).
  * **Benefits:** Zero Trust security model implementation, complete session auditing history (Audit Trail) for compliance.

#### Part 6: CloudWatch Monitoring & Alerting
* **Purpose:** Monitor performance, network bandwidth, and security events across the VPC infrastructure.
* **Key Metrics:**
  * **NAT Gateway:** Track `BytesInFromDestination`, `BytesOutToDestination`, `PacketDropCount`, and `ActiveConnectionCount`.
  * **EC2 & VPC Flow Logs:** Monitor rejected traffic (`REJECT`), CPU utilization, and network states.
* **Alarms & Dashboards:**
  * Set up automated CloudWatch Alarms integrated with Amazon SNS to send email alerts during incidents (e.g., packet drop counts exceeding thresholds).
  * Build custom metrics from VPC Flow Logs to proactively detect abnormal connections or port scanning activities.

