---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Learn about the role of AWS Identity and Access Management (IAM) in managing users and permissions.
* Explore the core components of IAM, including Users, Groups, Roles, and Policies.
* Practice creating and managing IAM resources on AWS.
* Understand basic AWS security best practices for identity and access management.

### Tasks to be carried out this week:
| Day | Task | Start day | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Reviewed AWS CLI and Amazon EC2 concepts from Week 1<br>- Studied the fundamentals of AWS IAM and its role in cloud resource security. | 21/09 | 21/09 | https://000004.awsstudygroup.com/vi/1-introduce/ |
| 2 | - Learned the main IAM components, including Users, Groups, Roles, and Policies<br>- Studied the Principle of Least Privilege and its importance in cloud security. | 22/09 | 22/09 | https://000004.awsstudygroup.com/vi/2-prerequiste/ |
| 3 | - Created IAM Users and IAM Groups<br>- Attached Policies to Users and Groups<br>- Verified the permissions assigned to each account. | 23/09 | 23/09 | https://000004.awsstudygroup.com/vi/1-introduce/ |
| 4 | - Learned about Multi-Factor Authentication (MFA)<br>- Learned how Access Keys are managed and secured<br>- Practiced setting up MFA for an AWS account. | 24/09 | 24/09 | https://000004.awsstudygroup.com/vi/1-introduce/ |
| 5 | - Created and tested IAM Roles<br>- Practiced assigning permissions between AWS services using IAM Roles<br>- Reviewed the week’s exercises and summarized the knowledge learned. | 25/09 | 25/09 | https://000004.awsstudygroup.com/vi/1-introduce/ |


### Week 2 Achievements:

* Understood the core concepts of Amazon EC2 as a fundamental cloud server service, including selecting appropriate Instance Types (such as T, M, and R series) based on workload requirements for CPU, memory, networking, and EBS storage.

* Practiced configuring and securing EC2 environments:
  * Utilized Amazon Machine Images (AMIs) as templates for deploying operating systems and software.
  * Managed Key Pairs (Public and Private keys) to secure remote access to instances.
  * Created and handled EBS Snapshots for effective data backup and recovery.

* Deepened understanding of AWS Identity and Access Management (IAM) and its role in controlling access to AWS resources, emphasizing the Principle of Least Privilege to enhance overall system security.

* Learned the functions and purposes of the main IAM components:
  * IAM Users and IAM Groups for organizing and identifying user accounts, and managing permissions collectively.
  * IAM Roles for assigning secure, temporary permissions between AWS services without long-term credentials.
  * IAM Policies defined as JSON documents to explicitly allow or restrict operational permissions.

* Successfully created, configured, managed, and tested:
  * IAM Users and Groups with appropriate Policies attached to verify and restrict operational permissions across different accounts.
  * IAM Roles for assigning permissions between AWS services.

* Gained hands-on experience with account and CLI security:
  * Practiced enabling Multi-Factor Authentication (MFA) to reinforce account security and protect against unauthorized access.
  * Understood how Access Keys are managed, rotated, and secured when interacting with AWS via the AWS CLI.

* Reviewed and consolidated all exercises and learning activities for the week, and by the end of the second week became comfortable with core cloud security and access management fundamentals using both the AWS Management Console and the AWS CLI, establishing a solid foundation for upcoming infrastructure and application deployment topics.


### Summary of Theoretical Knowledge: AWS IAM & Secure Access Management

#### Part 1: Overview of AWS Identity and Access Management (IAM)
* **IAM Overview:** A core web service that enables administrators to securely control access to AWS resources and services.
* **Core Security Principles:**
  * **Principle of Least Privilege (PoLP):** Granting only the permissions necessary to perform specific tasks, minimizing security risks and potential attack surfaces.
  * **Zero Trust Model:** Verifying every request and ensuring strict authorization before granting access to resources.
* **Key Benefits:** Centralized management of user identities, fine-grained access control, and secure credential handling across cloud environments.

#### Part 2: Core IAM Components and JSON Policies
* **IAM Users:** Permanent identity entities created for individuals or applications to interact with AWS resources.
* **IAM Groups:** Logical collections of IAM users used to assign and manage permissions collectively.
* **IAM Roles:** Secure, temporary identities with assigned permissions that can be assumed by trusted users, applications, or AWS services (such as EC2).
* **IAM Policies:** JSON-formatted documents that explicitly define permissions (Allow or Deny) for specific actions, resources, and conditions.
* **Policy Types:** Categorized into Managed Policies (AWS-managed or Customer-managed) and Inline Policies directly embedded into a single user, group, or role.

#### Part 3: Account Security and Multi-Factor Authentication (MFA)
* **MFA Concept:** An advanced security mechanism requiring users to provide two or more verification factors to gain access to an AWS account.
* **Enforcement & Best Practices:**
  * Enforcing MFA for root accounts and administrative users to protect against credential compromise.
  * Utilizing virtual MFA devices (e.g., Google Authenticator, Authy) or hardware tokens.
* **Access Keys Management:** Secure generation, rotation, and usage of Access Keys (Access Key ID and Secret Access Key) when interacting with AWS via the AWS CLI, ensuring they are never exposed publicly.

#### Part 4: IAM Roles and Inter-Service Permissions
* **Role Delegation:** Using IAM Roles to allow AWS services or cross-account users to securely access resources without sharing long-term credentials.
* **Trust Policies & Permission Policies:** An IAM Role requires both a trust relationship policy (specifying who can assume the role) and permission policies (specifying what actions are allowed).
* **Practical Application:** Assigning IAM Roles (such as AmazonSSMManagedInstanceCore) to Amazon EC2 instances to enable secure operational management and communication with AWS APIs.

#### Part 5: AWS CLI and Management Console Integration with IAM
* **AWS Management Console Access:** Managing user credentials, generating login passwords, and configuring access policies visually via a web-based dashboard.
* **AWS CLI Configuration:** Using `aws configure` to manage security credentials locally and execute programmatic commands securely under defined IAM user or role permissions.
* **Credential Auditing:** Regularly auditing account permissions, active access keys, and policy attachments to maintain compliance and robust cloud security posture.