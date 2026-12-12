<div align="center">

<img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/AWS-Dark.svg" width="100" alt="AWS logo" />

# 🔐 AWS IAM — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 02 & Day 03

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![IAM](https://img.shields.io/badge/IAM-Security-DD344C?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![CLI](https://img.shields.io/badge/AWS_CLI-FF9900?style=for-the-badge)

![Theory](https://img.shields.io/badge/Theory-Documented-success)
![Tests](https://img.shields.io/badge/Live_S3_Tests-5%2F5-success)
![Advanced](https://img.shields.io/badge/Advanced_Labs-Pending-yellow)

**From IAM fundamentals to real-world cloud security.**

[📑 Contents](#contents) · [🧪 Practical tracker](#topic-28) · [📚 References](#topic-30)

</div>

---

## 🎯 Module overview

| Attribute | Details |
|:---|:---|
| Module | AWS Identity and Access Management |
| Days | 02 & 03 |
| Priority | MUST STUDY |
| Level | Beginner → Intermediate |
| Environment | Ubuntu, AWS CLI, AWS Management Console |
| Core practical | Least-privilege S3 access |

> [!IMPORTANT]
> Theory documentation is complete; not all practical exercises are complete. Respect existing organizational SCP restrictions.

<a id="contents"></a>

## 📑 Table of contents

| No. | Topic | Lab status |
|:---:|:---|:---:|
| 01 | [Introduction to AWS IAM](#topic-01) | 🟢 |
| 02 | [Authentication and Authorization](#topic-02) | 🟢 |
| 03 | [Root User vs IAM User vs IAM Role](#topic-03) | 🟠 |
| 04 | [IAM Groups](#topic-04) | 🔴 |
| 05 | [AWS Credentials and Access Keys](#topic-05) | 🟢 |
| 06 | [IAM Policies and JSON Structure](#topic-06) | 🟢 |
| 07 | [Amazon Resource Names (ARNs)](#topic-07) | 🟢 |
| 08 | [Types of IAM Policies](#topic-08) | 🟠 |
| 09 | [Principle of Least Privilege](#topic-09) | 🟢 |
| 10 | [IAM Policy Evaluation Logic](#topic-10) | 🟢 |
| 11 | [IAM Policy Conditions](#topic-11) | 🟠 |
| 12 | [S3 Bucket-Level and Object-Level Permissions](#topic-12) | 🟢 |
| 13 | [IAM Policy Simulator](#topic-13) | 🟢 |
| 14 | [IAM Policy Versioning](#topic-14) | 🟢 |
| 15 | [MFA and IAM Password Policies](#topic-15) | 🟡 |
| 16 | [IAM Roles, Trust Policies and Permission Policies](#topic-16) | 🟢 |
| 17 | [AWS STS and Temporary Credentials](#topic-17) | 🟢 |
| 18 | [STS Session Duration and External ID](#topic-18) | 🟠 |
| 19 | [EC2 IAM Roles and Instance Profiles](#topic-19) | 🟡 |
| 20 | [Cross-Account Access](#topic-20) | ⚪ |
| 21 | [IAM Permission Boundaries](#topic-21) | 🟡 |
| 22 | [AWS Organizations and Service Control Policies (SCPs)](#topic-22) | 🟠 |
| 23 | [IAM Access Analyzer](#topic-23) | 🟡 |
| 24 | [Credential Reports, Last-Used Information and Access Key Rotation](#topic-24) | 🟡 |
| 25 | [AWS AccessDenied Troubleshooting](#topic-25) | 🟢 |
| 26 | [Complete IAM Architecture and Security Best Practices](#topic-26) | 📘 |
| 27 | [Complete Real-World IAM Case Study](#topic-27) | 📘 |
| 28 | [Theory-to-Practical Navigation](#topic-28) | 📘 |
| 29 | [IAM Module Completion Checklist](#topic-29) | 📘 |
| 30 | [Official AWS Learning References](#topic-30) | 📘 |

**Legend:** 🟢 Completed · 🟠 Partial / conceptual · 🟡 Pending · 🔴 Blocked · ⚪ Optional · 📘 Reference

---

# 📗 Day 02 — IAM Fundamentals

---

<a id="topic-01"></a>

## 01 — Introduction to AWS IAM

### 🗺️ Visual overview

```mermaid
flowchart TD
A[AWS Account] --> B[IAM]
B --> C[Users and groups]
B --> D[Roles]
E[Policies] --> C
E --> D
C --> F[Authorized AWS requests]
D --> F
```



### 📌 What is IAM?

 AWS Identity and Access Management (IAM) is a security service that controls who can access AWS resources and what operations they are allowed to perform.

IAM answers three fundamental questions: Question Example Who is accessing AWS? Developer, administrator or application What operation is requested? Read, create, update or delete Which resource is being accessed? S3 bucket, EC2 instance or database

IAM is a global AWS service and does not have an additional service charge. 

### 📌 Why do we need IAM?

 Consider a company using AWS with multiple employees.

Without proper access control, every employee could potentially access sensitive databases, delete servers or modify production infrastructure.

IAM helps organizations provide controlled access according to each employee's responsibilities. IAM architecture AWS Account | IAM | +--------+-----+------+--------+ | | | | Users Groups Roles Policies | | | | Identity Collection Temporary Permission of Users Access Rules | v AWS Resources +-------+-------+-------+ | | | | EC2 S3 RDS Lambda

Main components Component Purpose IAM User Represents an individual identity IAM Group Organizes IAM users with common permissions IAM Role Provides assumable access through temporary credentials IAM Policy Defines permission or trust rules AWS STS Issues temporary security credentials



### 📌 When to use IAM

 IAM is involved whenever a person, application or AWS service needs authorized access to AWS resources. 

### 🌍 Real-world use case

 A software company provides developers access to development servers, database administrators access to databases and security engineers access to audit logs.

Each team receives only the permissions required for its work. 

### 💡 Analogy

 IAM is like the security department of a company. Employees have identities, departments have access rules, and security guards determine which rooms each employee can enter.

> [!NOTE]
> **🧪 Practical reference:** Practical 01 and 02 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>

## 02 — Authentication and Authorization

### 🗺️ Visual overview

```mermaid
flowchart TD
A[Request] --> B{Identity verified?}
B -->|No| C[Reject]
B -->|Yes| D{Authorized?}
D -->|Yes| E[Perform operation]
D -->|No| F[AccessDenied]
```



### 📌 What are they?

 Authentication and authorization are two different stages of access control.

- Authentication: Verifies who you are.
- Authorization: Determines what you are allowed to do. How they work User / Application | v Authentication "Who are you?" | Identity verified? /\
  NO YES | | Reject v Authorization "Can you do this?" | Permission check /\
  NO YES | | AccessDenied Perform Operation

Difference Authentication Authorization Verifies identity Verifies permissions Occurs before authorization Occurs after authentication Uses passwords, MFA or credentials Uses IAM policies and other controls Determines who you are Determines what you can do



### 🌍 Real-world AWS example

 A developer successfully authenticates to AWS using temporary credentials.

The developer requests an S3 object.

AWS verifies the credentials, identifies the IAM role and evaluates whether that role has s3:GetObject permission for the requested object.

Authentication can succeed while authorization fails.

This is exactly what happened when the restricted role in our lab attempted unauthorized EC2 and IAM operations. 

### 💡 Analogy

 Showing your college ID at the entrance is authentication. Being permitted to enter a particular laboratory is authorization.

Having a valid college ID does not mean you can enter every laboratory.

> [!NOTE]
> **🧪 Practical reference:** Practical 01, 12, 13 and 16 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>

## 03 — Root User vs IAM User vs IAM Role

3.1 AWS Root User The root user is the original identity associated with an AWS account when it is created.

It has unrestricted account-level access by default, subject to applicable organizational restrictions.

Certain account-management tasks require root-user access.

Root credentials should not be used for everyday administration. 3.2 IAM User An IAM user is an identity created inside an AWS account.

It can have a console password, long-lived access keys and permissions assigned through policies.

IAM users are useful when a persistent identity is specifically required, although AWS recommends federated access and temporary credentials for most human and workload access. 3.3 IAM Role An IAM role is an assumable identity with defined permissions.

It does not have its own permanent password or long-lived access keys. Instead, authorized principals assume the role and obtain temporary credentials. Comparison Feature Root User IAM User IAM Role Purpose Account ownership Persistent identity Assumable access Created by Account registration Administrator Authorized administrator Permissions Broad account access Assigned policies Assigned policies Credentials Account credentials Password or access keys Temporary credentials Expiration Not inherently temporary Keys remain valid until disabled/deleted Session expires Daily usage Avoid Limited use cases Recommended Application usage Never Avoid where roles work Recommended

Architecture AWS Account | Root User | Account Management | +-----------+-----------+ | | IAM User IAM Role | | Persistent Identity Assumed Identity | | Long-lived Keys Temporary Credentials | | +-----------+-----------+ | IAM Policies | AWS Resources

When to use each Requirement Suitable identity Perform a root-only account task Root user Legacy application requiring a persistent identity IAM user, if alternatives are unsuitable Employee accessing AWS through federation IAM role EC2 accessing S3 IAM role Lambda accessing DynamoDB IAM role GitHub Actions deploying AWS infrastructure IAM role through OIDC



### 📌 Our practical implementation

 Our account had no conventional IAM users or groups listed.

We authenticated through the existing AccountFullAccessRole and subsequently assumed the restricted aws30-s3-read-role.

This demonstrates that an AWS environment can operate using temporary role-based access. 

### 💡 Analogy

 The root user is the building owner. An IAM user is an employee with a permanent identity card. An IAM role is a temporary access badge issued for a specific responsibility.

> [!NOTE]
> **🧪 Practical reference:** Practical 01, 02, 10 and 12 — Completed.



### 📌 Lab limitation:

 Conventional IAM user and group implementation was not performed because group creation was blocked by the SCP.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>

## 04 — IAM Groups

### 🗺️ Visual overview

```mermaid
flowchart TD
A[Read-only policy] --> B[Developers group]
B --> C[User A]
B --> D[User B]
B --> E[User C]
```



### 📌 What is an IAM group?

 An IAM group is a collection of IAM users that share common permissions.

Instead of assigning the same policy individually to every user, an administrator attaches the policy to a group. 

### 📌 Why use groups?

 Imagine an organization with 100 developers who require identical S3 permissions.

Managing 100 individual policy attachments is difficult. Groups simplify centralized permission management. How groups work AmazonS3ReadOnlyAccess | v Developers Group | +---------+---------+ | | | User A User B User C | | | +---------+---------+ | Read-only S3



### 📌 Important characteristics



- A user can belong to multiple groups.
- Groups contain IAM users, not IAM roles.
- Groups cannot contain other groups.
- Groups cannot directly authenticate to AWS.
- Group permissions contribute to the user's effective permissions.
- Applicable explicit denies still override allows. 

### 🌍 Real-world use case

 Group Responsibility Developers Development resources DatabaseAdmins Database administration SecurityTeam Security and audit operations FinanceTeam Billing-related access



### 💡 Analogy

 A group is like a college department. Students belonging to the computer science department receive common laboratory access instead of having permissions assigned individually.

> [!NOTE]
> **🧪 Practical reference:** Practical 02 and 03.

> **Lab status:** Group exploration completed. Group creation blocked by SCP; conventional user-group implementation remains unfinished.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>

## 05 — AWS Credentials and Access Keys



### 📌 What are AWS credentials?

 Credentials are security information used to authenticate an identity to AWS.

Different authentication methods use different credentials. Credential Purpose Username and password Console authentication MFA code or security key Additional identity verification Access Key ID Identifies an API access key Secret Access Key Signs AWS API requests Session Token Required for temporary STS credentials

How API authentication works Application / AWS CLI | v Access Key ID Secret Access Key Session Token (if temporary) | v Sign AWS API Request | v AWS Verifies Signature | v Identify Principal | v Evaluate Permissions

The secret access key is used to generate a cryptographic signature. It is not normally transmitted as plaintext in the signed request. Permanent vs temporary credentials Feature Long-lived access keys Temporary credentials Expiration No automatic expiration Automatically expire Session token Not required Required Rotation Must be managed New sessions issue new credentials Exposure risk Higher Reduced exposure window Recommended usage Exceptional requirements Most modern workloads

Why are permanent access keys risky? If a developer accidentally commits a secret key to GitHub, an attacker may use it to access AWS until the key is disabled or deleted.

Depending on its permissions, the attacker could access confidential information, create expensive resources or modify infrastructure.

Temporary credentials also require protection, but their validity is limited. When to use temporary credentials Use roles and temporary credentials for EC2, Lambda, Kubernetes workloads, CI/CD pipelines and federated employee access. 

### 💡 Analogy

 A permanent access key is like a duplicate house key that works until the lock is changed.

Temporary credentials are like a hotel room card that automatically expires after checkout.

> [!NOTE]
> **🧪 Practical reference:** Practical 01, 11 and 12 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>

## 06 — IAM Policies and JSON Structure



### 📌 What is an IAM policy?

 An IAM policy is a JSON document that defines access-control rules.

Policies can specify which actions are allowed or denied, which resources are affected and under which conditions the rules apply. Basic policy structure 

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReportsRead",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-bucket/reports/*"
    }
  ]
}
```



Important policy elements Element Meaning Example Version Policy language version 2012-10-17 Statement Collection of permission rules JSON array Sid Optional statement identifier AllowReportsRead Effect Whether access is allowed or denied Allow Action Operation being controlled s3:GetObject Resource Target AWS resource S3 object ARN Condition Additional requirement Source IP Principal Identity affected by a resource or trust policy IAM role ARN

Principal is not used in identity-based permission policies because the identity is determined by the policy attachment. How AWS interprets a statement IAM Policy | +----------+----------+ | | | Effect Action Resource | | | Allow GetObject reports/\* | | | +----------+----------+ | Conditions match? | v Statement applies

Understanding wildcards Expression Meaning s3:\* All S3 actions s3:GetObject One specific action "Resource: ""*""" All applicable resources reports/* Object keys beginning with reports/

Wildcards should be used carefully. Some AWS actions require Resource: "*", but resource-level restrictions should be applied wherever supported. AdministratorAccess example 

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "*",
      "Resource": "*"
    }
  ]
}
```



This broadly grants permissions but does not override applicable SCPs, permission boundaries or explicit denies. 

### 💡 Analogy

 An IAM policy is like a written permission letter stating who may perform an activity, what activity is permitted, where it is permitted and under what conditions.

> [!NOTE]
> **🧪 Practical reference:** Practical 02, 04, 07, 08 and 09 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>

## 07 — Amazon Resource Names (ARNs)



### 📌 What is an ARN?

 An Amazon Resource Name is an identifier used to uniquely reference an AWS resource within its applicable scope.

IAM policies use ARNs to identify the resources or principals to which a rule applies. General structure arn:partition:service:region:account-id:resource

Component Meaning arn Amazon Resource Name identifier partition AWS partition, such as aws service AWS service name region Resource region, when applicable account-id Owning account, when applicable resource Resource name, path or identifier

Examples Resource Example ARN IAM user arn:aws:iam::123456789012:user/developer IAM role arn:aws:iam::123456789012:role/S3ReadRole S3 bucket arn:aws:s3:::company-bucket S3 object arn:aws:s3:::company-bucket/report.txt EC2 instance arn:aws:ec2:ap-southeast-2:123456789012:instance/i-example STS session arn:aws:sts::123456789012:assumed-role/S3ReadRole/session1

Why do ARNs matter? Two resources can have similar names but belong to different services, regions or accounts.

ARNs allow IAM policies to target resources precisely.

Notice that S3 bucket ARNs and IAM role ARNs do not contain a region. IAM role ARN vs STS session ARN Permanent Role Definition arn:aws:iam::ACCOUNT:role/S3ReadRole | | AssumeRole v Temporary Role Session arn:aws:sts::ACCOUNT:assumed-role/S3ReadRole/session1

The IAM role ARN identifies the role itself. The STS ARN identifies a particular session using that role. 

### 💡 Analogy

 An ARN is like a complete postal address. A person's name alone may not uniquely identify a location, but a full address specifies the destination.

> [!NOTE]
> **🧪 Practical reference:** Practical 01, 04, 06, 10 and 11 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>

## 08 — Types of IAM Policies

IAM policies can be classified according to where they are attached and how they are managed. 8.1 Identity-based policies These policies are attached to IAM users, groups or roles.

They define what the identity can do. IAM Role | Identity-Based Policy | Allow s3:GetObject | v S3 Object

8.2 Resource-based policies These policies are attached directly to supported AWS resources.

They define which principals can access the resource and what they can do.

Examples include S3 bucket policies, SQS queue policies and IAM role trust policies. Developer Role | v S3 Bucket Policy "Is this principal allowed?" | v S3 Bucket

Comparison Identity-based policy Resource-based policy Attached to an identity Attached to a resource Defines what the identity can do Defines who can access the resource Does not contain Principal Normally specifies Principal Example: IAM role permission policy Example: S3 bucket policy

8.3 AWS-managed policies Policies created and maintained by AWS.

Examples:

- AdministratorAccess
- AmazonS3ReadOnlyAccess
- AmazonEC2ReadOnlyAccess They are convenient but may grant broader permissions than a particular workload requires. 8.4 Customer-managed policies Reusable policies created and maintained by the customer.

They allow precise control over actions, resources and conditions.

Our aws30-s3-read-policy was a customer-managed policy. 8.5 Inline policies Policies embedded directly into a single IAM user, group or role.

They maintain a one-to-one relationship with the identity and are not independently reusable.

When the identity is deleted, its inline policies are deleted with it. Policy classification IAM Policies | +-------------+-------------+ | | Identity-Based Resource-Based | | +-----+-----+ Bucket Policy | | Queue Policy Managed Inline Role Trust Policy | +--+-----------+ | | AWS-Managed Customer-Managed

Managed vs inline policies Feature AWS-managed Customer-managed Inline Maintained by AWS Customer Customer Reusable Yes Yes No Customizable No Yes Yes Customer-controlled versioning No Yes No managed-policy versions Typical use Standard access Custom reusable access Identity-specific rules

Other permission-control policies Policy Purpose Permission boundary Limits maximum identity permissions SCP Organization-level permission guardrail Session policy Restricts permissions of a temporary session

These are discussed in Day 3. 

### 💡 Analogy

 An AWS-managed policy is a standard company permission template. A customer-managed policy is a customized reusable template. An inline policy is a special permission letter attached to one employee.

> [!NOTE]
> **🧪 Practical reference:** Practical 02, 04, 10 and 15 — Completed.

Additional lab status: Inline policy creation and a standalone S3 bucket policy demonstration — Yet to finish; optional supplementary exercises.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>

## 09 — Principle of Least Privilege

### 🗺️ Visual overview

```mermaid
flowchart TD
A[Restricted role] --> B[Read reports: allowed]
A --> C[Read private: denied]
A --> D[Write or delete: denied]
```



### 📌 What is least privilege?

 Least privilege means granting an identity only the minimum permissions necessary to perform its required responsibilities. 

### 📌 Why is it important?

 Excessive permissions increase the impact of compromised credentials, accidental operations and application vulnerabilities. Real-world example A reporting application needs to download monthly reports from S3.

It does not need permission to upload objects, delete objects, create EC2 instances or manage IAM users. Reporting Application | Restricted Role | +--> Read reports/ ALLOW | +--> Read private/ DENY | +--> Upload objects DENY | +--> Delete objects DENY | +--> Create EC2 DENY



### 📌 How to implement least privilege



1. Identify the application's actual responsibilities.
2. Identify the required AWS actions.
3. Restrict permissions to specific resources.
4. Add suitable conditions where necessary.
5. Test authorized and unauthorized operations.
6. Review and remove unused permissions regularly. Broad vs least-privilege access Broad permission Least-privilege permission All AWS services Only required services All actions Required actions All resources Specific resources Larger security impact Smaller security impact



### 💡 Analogy

 A delivery employee needs access to the delivery area, not the company's finance department, server room and management office.

Giving access only to the delivery area is least privilege.

> [!NOTE]
> **🧪 Practical reference:** Practical 04, 13 and 16 — Completed. All five reported live S3 permission tests passed.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>

## 10 — IAM Policy Evaluation Logic

### 🗺️ Visual overview

```mermaid
flowchart TD
A[Request] --> B{Explicit deny?}
B -->|Yes| C[Deny]
B -->|No| D{Applicable allow within limits?}
D -->|Yes| E[Allow]
D -->|No| F[Implicit deny]
```



### 📌 What is policy evaluation?

 Policy evaluation is the process AWS uses to decide whether a requested operation should be allowed or denied. Three fundamental decisions Decision Meaning Explicit Allow An applicable policy grants permission Implicit Deny No applicable permission grants access Explicit Deny An applicable policy specifically denies access

Simplified evaluation flowchart AWS Request | v Authenticate Identity | v Gather Applicable Policies | v Applicable Explicit Deny? /\
YES NO | | DENY v Applicable Allow within required permission limits? /\
YES NO | | ALLOW IMPLICIT DENY

Rule 1 — Default deny AWS requests are denied by default unless the necessary permissions are granted. Rule 2 — Explicit allow An applicable allow can authorize an operation, provided other applicable permission controls permit it. Rule 3 — Explicit deny wins If an applicable explicit deny exists, an allow cannot override it. Example Policy A: Allow reading all S3 objects

Policy B: Deny reading private/ objects

Request Allow matches Deny matches Result Read reports/report.txt Yes No Allow Read private/employee.txt Yes Yes Explicit deny Upload report.txt No No Implicit deny

Multiple permission controls For a typical identity-based request, permissions may also be limited by: Identity-Based Permissions | Permission Boundary | Session Policy | SCP | v Effective Permissions

Resource-based policies can also grant access, with evaluation depending on the principal type and account relationship. Therefore, the complete AWS evaluation model is more nuanced than a simple intersection of every policy. 

### 📌 Our practical example

 The AccountFullAccessRole had AdministratorAccess, but iam:CreateGroup was denied by an SCP.

This proves that administrator permissions are not necessarily unlimited. 

### 💡 Analogy

 Your employee badge allows you to enter the office. However, if the security department explicitly closes a particular room, your general office access cannot override that restriction.

> [!NOTE]
> **🧪 Practical reference:** Practical 03, 05, 09 and 16 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-11"></a>

## 11 — IAM Policy Conditions



### 📌 What is a condition?

 A condition adds requirements that must be satisfied for an IAM policy statement to apply.

Instead of granting access solely based on the action and resource, IAM can also evaluate request attributes. General working AWS Request | Action matches? | Resource matches? | Condition matches? /\
YES NO | | Statement Statement applies does not apply

Common condition operators Operator Purpose StringEquals Exact string matching StringLike String matching with wildcards IpAddress IP address or network matching Bool Boolean condition DateLessThan Time-based comparison ArnEquals Exact ARN comparison

11.1 Prefix-based conditions S3 listing permissions can be restricted using the s3:prefix condition key. "Condition": { "StringLike": { "s3:prefix": "reports/\*" } }

This condition can restrict s3:ListBucket requests to the reports prefix. ListBucket Request | Check Requested Prefix | +----+------+ | | reports/ private/ | | Matches No Match | | Allow Implicit Deny\*

\*Assuming no other applicable permission grants access. 11.2 IP-based conditions IP-based conditions restrict access according to the request's source IP address where that context is available. "Condition": { "IpAddress": { "aws:SourceIp": "203.0.113.10/32" } }

CIDR Meaning /32 One IPv4 address /24 Range of 256 IPv4 addresses

The example IP address is reserved for documentation. 

### 🌍 Real-world use case

 An organization permits employees to download sensitive reports only through its authorized office network.

For requests using VPC endpoints, other context keys such as aws:SourceVpce may be more appropriate than aws:SourceIp. 11.3 Missing condition context If a required context value is absent, a normal positive condition such as StringLike may fail to match.

The allow statement then does not grant permission.

Other condition operators, including negated operators and IfExists variants, can behave differently. 

### 📌 Important distinction

 A conditional allow does not automatically deny access granted by another applicable policy.

To enforce a strict restriction across multiple permission grants, the complete policy environment must be considered. 

### 💡 Analogy

 A library membership allows you to borrow books, but a condition may specify that borrowing is permitted only during working hours or from a particular branch.

> [!NOTE]
> **🧪 Practical reference:** Practical 07 and 08.

> **Lab status:** Prefix conditions, missing context and IP-based conditions tested successfully using the simulator. Live IP testing across Wi-Fi and mobile hotspot — Yet to finish.

[↑ Back to contents](#contents)

---

<a id="topic-12"></a>

## 12 — S3 Bucket-Level and Object-Level Permissions



### 📌 What is the difference?

 Amazon S3 contains buckets, and buckets contain objects.

Different IAM actions apply to different resource types. Amazon S3 | company-bucket | <-- Bucket-Level Permissions | +-- reports/ | | | +-- report.txt | +-- private/ | +-- employee.txt

Objects use Object-Level Permissions

Common S3 permissions Action Purpose Resource type s3:ListBucket List objects inside a bucket Bucket s3:GetObject Read or download an object Object s3:PutObject Upload an object Object s3:DeleteObject Delete an object Object s3:ListAllMyBuckets List account buckets All applicable resources

ARN distinction Bucket ARN: arn:aws:s3:::company-bucket

Object ARN: arn:aws:s3:::company-bucket/reports/report.txt

Objects under reports/: arn:aws:s3:::company-bucket/reports/\*

Why can downloading work while listing fails? An application may know the exact object key.

If it has s3:GetObject, it can download the authorized object without needing s3:ListBucket. Restricted Role | +--> List bucket contents | DENIED | +--> Download known report.txt ALLOWED

This assumes other necessary permissions, such as KMS decryption for applicable encrypted objects, are also satisfied. 

### 🌍 Real-world use case

 A payroll application retrieves a known salary report without receiving permission to discover every file stored in the company's bucket. 

### 💡 Analogy

 You are permitted to collect a specific book from a library counter, but you are not permitted to browse the library's complete inventory.

> [!NOTE]
> **🧪 Practical reference:** Practical 06 and 16 — Completed through simulation and live testing.

[↑ Back to contents](#contents)

---

<a id="topic-13"></a>

## 13 — IAM Policy Simulator



### 📌 What is the IAM Policy Simulator?

 The IAM Policy Simulator is a tool for testing how permission policies evaluate particular actions, resources and supported request context.

It does not execute the actual resource operation. 

### 📌 Why use it?

 It helps identify permission errors before deploying policies to production environments. Working flow IAM JSON Policy | v Policy Simulator | +--> Requested Action | +--> Resource ARN | +--> Condition Context | v Evaluation Result | +----+--------+ | | | Allow Implicit Explicit Deny Deny

Example test matrix Action Resource Expected result GetObject reports/report.txt Allowed GetObject private/employee.txt Implicit deny PutObject reports/report.txt Implicit deny DeleteObject reports/report.txt Implicit deny ListBucket Bucket ARN Implicit deny



### 📌 When to use it

 Use the simulator when designing new policies, troubleshooting AccessDenied, testing conditions or reviewing permission changes. Limitations The simulator is not a complete substitute for live AWS testing.

Depending on the simulation mode, some resource policies, organizational controls, cross-account scenarios and actual request context may not be fully represented. 

### 💡 Analogy

 The simulator is like a driving simulator. It allows you to test decisions safely, but actual driving conditions must still be verified on the road.

> [!NOTE]
> **🧪 Practical reference:** Practical 05, 07, 08 and 09 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-14"></a>

## 14 — IAM Policy Versioning



### 📌 What is policy versioning?

 IAM customer-managed policies support multiple versions of their permission documents.

An administrator can update a policy without deleting it or recreating its attachments. 

### 📌 Why use it?

 Policy versioning supports controlled updates and rollback when a permission change causes problems. Architecture IAM Role | Customer-Managed Policy | +--------+--------+ | | Version 1 Version 2 | | Original Rules Updated Rules | | Inactive DEFAULT | v Effective Policy Rules



### 📌 Important concepts



- A customer-managed policy supports up to five versions.
- Only the default version is used for authorization.
- Changing the default version affects all identities using that policy.
- An older version can be selected for rollback.
- The default version cannot be deleted directly.
- IAM changes may require time to propagate. Policy language version vs managed-policy version Policy language version Managed-policy version 2012-10-17 v1, v2, etc. Defines JSON policy language Identifies policy revisions Usually remains unchanged Changes as revisions are created



### 📌 Our practical example

 Version 1 referenced a hypothetical S3 bucket. Version 2 referenced the actual test bucket and became the default version.

The restricted role automatically used the updated policy without requiring a new attachment. 

### 💡 Analogy

 Policy versioning is similar to Git version control. You maintain previous revisions and choose which revision should currently be active.

> [!NOTE]
> **🧪 Practical reference:** Practical 15 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-15"></a>

## 15 — MFA and IAM Password Policies

15.1 Multi-Factor Authentication (MFA) MFA requires an additional authentication factor beyond a password.

Authentication factors generally include something you know, something you possess or something you are. Why use MFA? A stolen password alone should not be sufficient to authenticate to a protected account. Working User Login | Enter Password | Verify Additional Factor | Both Checks Successful? /\
YES NO | | Access Reject Granted

Common MFA methods Method Description Authenticator application Generates temporary verification codes Security key Physical authentication device Passkey Cryptographic authentication credential Hardware TOTP token Dedicated device generating codes

Phishing-resistant methods such as supported security keys and passkeys are preferable where available. When to use MFA MFA should protect the root user, privileged administrators and human access to AWS.

Applications should generally use workload roles rather than interactive MFA. 15.2 IAM password policy An IAM password policy defines password requirements for conventional IAM users in an AWS account.

It can control minimum password length, character requirements, password reuse and expiration settings. Administrator | Account Password Policy | +--> Minimum Length +--> Character Requirements +--> Password Reuse Rules +--> Expiration Settings | v IAM User Passwords

IAM account password policies do not govern root-user passwords or passwords managed by external identity providers.

Modern security practices prioritize long, unique passwords and MFA rather than unnecessary frequent password changes. 

### 💡 Analogy

 A password is the key to your house. MFA is an additional security lock that requires another form of verification.

A password policy is the rule that determines how strong the original key must be.

> [!NOTE]
> **🧪 Practical reference:** Yet to finish. No MFA or IAM password-policy configuration was documented in Practical 01–17.

[↑ Back to contents](#contents)

---

# 📕 Day 03 — Advanced IAM

---

<a id="topic-16"></a>

## 16 — IAM Roles, Trust Policies and Permission Policies

### 🗺️ Visual overview

```mermaid
flowchart TD
A[Caller] --> B{Role assumption authorized?}
B -->|Yes| C[STS role session]
B -->|No| D[Denied]
C --> E[Permission policy evaluation]
E --> F[AWS resources]
```



### 📌 What is an IAM role?

 An IAM role is an AWS identity with a defined set of permissions that can be assumed by an authorized user, application, AWS service or another role.

Unlike a conventional IAM user, a role is not permanently associated with a particular person. 

### 📌 Why do we need roles?

 Consider an EC2 application that needs to access S3.

One approach is to create an IAM user, generate permanent access keys and store them inside the EC2 instance.

However, this creates several problems:

- Credentials may accidentally be exposed.
- Credentials must be rotated and maintained.
- Compromised keys can remain valid for a long time.
- Every application needs secure credential management. IAM roles solve these problems by providing temporary credentials. IAM role architecture Who needs AWS access? | +-----------+-----------+ | | | Human EC2 Lambda | | | +-----------+-----------+ | v IAM Role | +---------+---------+ | | Trust Policy Permission Policy | | Who can assume? What can it do? | | +---------+---------+ | v Temporary Credentials | v AWS Resources

16.1 Trust policy A trust policy defines which principals are trusted to assume a particular IAM role.

It is a resource-based policy attached to the role.

Example: 

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/AdminRole"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```



This policy identifies AdminRole as a trusted principal.

Role assumption must also satisfy other applicable authorization requirements. 16.2 Permission policy A permission policy defines what operations the role can perform after it has been assumed. 

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-bucket/reports/*"
    }
  ]
}
```



Trust policy vs permission policy Feature Trust policy Permission policy Main question Who can assume the role? What can the role do? Policy category Resource-based Identity-based Principal element Yes No Typical action sts:AssumeRole s3:GetObject Evaluated during Role assumption Resource access Purpose Control entry into the role Control operations using the role

Complete working flow Administrator Identity | | Request to assume role v Trust Policy | Is assumption authorized? /\
NO YES | | Denied v IAM Role Session | Permission Policy | +-------+-------+ | | Read S3 Delete S3 ALLOW DENY



### 📌 Important concept

 The assumed role does not automatically inherit the permissions of the identity that assumed it.

In our practical, the administrator assumed a restricted S3 role and subsequently lost the ability to perform administrator operations within that restricted session.

The original administrator session remained available separately. 

### 📌 When to use IAM

 roles Scenario Role usage EC2 accessing S3 EC2 service role Lambda accessing DynamoDB Lambda execution role Employee accessing AWS Federated role GitHub Actions deploying infrastructure OIDC-based role External account accessing resources Cross-account role Kubernetes application accessing AWS Pod-level IAM role



### 💡 Analogy

 Imagine a hospital with different employee responsibilities.

A doctor can temporarily receive a special operating-room badge.

The trust policy determines who is eligible to receive that badge. The permission policy determines which rooms and equipment the badge can access.

> [!NOTE]
> **🧪 Practical reference:** Practical 10, 11, 12 and 13 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-17"></a>

## 17 — AWS STS and Temporary Credentials

### 🗺️ Visual overview

```mermaid
flowchart TD
A[Authenticated identity] --> B[AWS STS]
B --> C[Temporary access key]
B --> D[Temporary secret key]
B --> E[Session token]
B --> F[Expiration]
```



### 📌 What is AWS STS?

 AWS Security Token Service (STS) is a service that issues temporary security credentials to authorized identities.

These credentials allow applications and users to access AWS resources for a limited duration. IAM vs STS IAM STS Defines identities and permissions Issues temporary credentials Creates and manages roles Enables temporary role sessions Defines what is permitted Provides credentials to authenticate requests Role definition persists Credentials expire

IAM defines the access rules. STS provides the temporary credentials required to use that access. How STS works Existing Authenticated Identity | | sts:AssumeRole v AWS STS | v Validate Role Assumption | Authorized? /\
NO YES | | Denied v Issue Credentials | +-----------+-----------+ | | | Access Key Secret Key Session Token | Expiration | v Temporary Role Session | v AWS Resources

Components of temporary credentials Component Purpose AccessKeyId Identifies the temporary access key SecretAccessKey Used to sign AWS requests SessionToken Validates the temporary security session Expiration Determines when credentials become invalid

All three credential values are required when manually authenticating with temporary STS credentials. Important STS operations Operation Purpose GetCallerIdentity Identify the current AWS principal AssumeRole Obtain temporary role credentials AssumeRoleWithWebIdentity Obtain credentials using a supported identity token AssumeRoleWithSAML Obtain credentials through SAML federation GetSessionToken Obtain temporary credentials in supported IAM-user scenarios

How role switching works Original Administrator Session | | AssumeRole v Restricted Session | +--> Read reports ALLOW +--> Manage IAM DENY +--> Access EC2 DENY | | Exit child shell v Original Administrator Session

Calling AssumeRole alone does not automatically replace the credentials currently used by the AWS CLI.

The returned credentials must be activated, or the CLI must be configured to assume the role automatically. 

### 🌍 Real-world use case

 A DevOps engineer needs temporary production deployment permissions.

Instead of receiving permanent administrator credentials, the engineer assumes a deployment role for a limited period.

After the session expires, those credentials can no longer authenticate new requests. 

### 💡 Analogy

 IAM defines which hotel rooms a guest may enter. STS issues a temporary hotel access card that works only until its expiration time.

> [!NOTE]
> **🧪 Practical reference:** Practical 01, 11, 12 and 13 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-18"></a>

## 18 — STS Session Duration and External ID

18.1 Session duration Session duration determines how long temporary credentials remain valid. Why limit session duration? If temporary credentials are accidentally exposed, a shorter session reduces the period during which those credentials can be misused. Session duration lifecycle 10:00 AM Assume IAM Role | v Temporary Credentials Issued | | Valid for one hour | v 11:00 AM Credentials Expire | v New authenticated requests using expired credentials fail

Important duration limits Configuration Duration Minimum AssumeRole session 15 minutes Default AssumeRole session 1 hour Default role maximum session duration 1 hour Configurable role maximum 1–12 hours Role chaining maximum 1 hour

Role chaining occurs when an existing role session assumes another role.

Our practical used an existing administrator role to assume a restricted role, making the one-hour session appropriate.

Different STS operations and AWS-managed service credential mechanisms may have different duration behavior. What happens when credentials expire? AWS rejects new requests authenticated with expired credentials.

The client must obtain a new valid session.

AWS SDK credential providers can automatically refresh credentials in supported environments.

18.2 External ID An External ID is an additional value that can be required by an IAM role trust policy during role assumption.

It is commonly used when a third-party service accesses a customer's AWS account. Why is External ID required? It helps prevent the confused deputy problem, where a trusted third-party service is manipulated into accessing another customer's resources. Real-world scenario A cloud monitoring company manages AWS accounts belonging to multiple customers. Monitoring Company | +---------+---------+ | | Customer A Customer B | | Role A Role B | | External ID A External ID B

Each customer configures their role to require the appropriate External ID supplied by the monitoring provider. Example trust-policy condition "Condition": { "StringEquals": { "sts:ExternalId": "customer-a-unique-id" } }

Working flow Third-Party Service | AssumeRole + External ID | v Customer Role Trust Policy | Correct External ID? /\
YES NO | | Assumption Denied can proceed

The External ID is not a password or secret credential. It supplements the trusted principal and other authorization requirements. When to use External ID It is especially useful when allowing a third-party SaaS provider, monitoring company or managed service provider to assume roles across multiple customer accounts. 

### 💡 Analogy

 A delivery company serves several apartments. The building security guard verifies both the delivery company's identity and the apartment-specific delivery reference before granting access.

> [!NOTE]
> **🧪 Practical reference:** Session duration — Practical 10 and 11, completed with a one-hour session.

External ID — Theory covered; practical demonstration yet to finish and optional for the current roadmap.

[↑ Back to contents](#contents)

---

<a id="topic-19"></a>

## 19 — EC2 IAM Roles and Instance Profiles

### 🗺️ Visual overview

```mermaid
flowchart TD
A[EC2 application] --> B[SDK credential provider]
B --> C[IMDSv2]
D[Instance profile] --> E[IAM role]
E --> C
B --> F[Authorized S3 request]
```



### 📌 What is an EC2 IAM role?

 An EC2 IAM role provides applications running on an EC2 instance with permissions to access other AWS services.

It eliminates the need to manually store permanent AWS access keys on the server. Without an IAM role EC2 Instance | Application | Hardcoded Access Key Hardcoded Secret Key | v Amazon S3

This approach creates credential exposure and rotation risks. With an IAM role EC2 Instance | Application / AWS SDK | Instance Metadata Service | Temporary Role Credentials | v Amazon S3



### 📌 What is an instance profile?

 An instance profile is a container used to associate an IAM role with an EC2 instance.

EC2 uses the instance profile to make role credentials available to applications running on the instance. Relationship between role and instance profile EC2 Instance | v Instance Profile | v IAM Role | +--------+--------+ | | Trust Policy Permission Policy | | EC2 Service S3 Read Access | | +--------+--------+ | v Temporary Credentials

EC2 trust policy An EC2 role must trust the EC2 service principal. 

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```



The permission policy separately defines which AWS operations the applications on EC2 can perform. Role vs instance profile IAM Role Instance Profile Defines trust and permissions Associates a role with EC2 Used by multiple AWS services Specifically used for EC2 role association Contains policy attachments Contains one IAM role Defines access Enables EC2 to use that access

The AWS console can create an instance profile automatically when creating an EC2 role. CLI-based creation may require creating the instance profile separately. How applications obtain credentials EC2 provides temporary role credentials through its Instance Metadata Service (IMDS).

AWS SDKs and the AWS CLI can retrieve and refresh these credentials automatically when using the appropriate credential provider chain.

IMDSv2 should be required wherever possible because it provides stronger protections for metadata access. What is iam:PassRole? iam:PassRole allows an authorized identity to pass an IAM role to an AWS service.

For example, an administrator launching an EC2 instance with an IAM role needs the appropriate EC2 permissions and permission to pass that role. Cloud Engineer | | Launch EC2 with IAM Role | +--> EC2 launch permission | +--> iam:PassRole | v EC2 receives associated role

Passing a role to a service is different from personally assuming the role. 

### 🌍 Real-world use case

 A company runs a backup application on EC2.

The application uploads backup files to S3 using temporary credentials supplied through its instance profile.

No permanent access keys are stored inside the application. 

### 💡 Analogy

 The IAM role is an employee's job description. The instance profile is the official assignment connecting that job description to a particular workstation.

> [!NOTE]
> **🧪 Practical reference:** Yet to finish.



### 📌 Planned lab:

 Create an EC2 service role and instance profile during IAM. Attach it to a running EC2 instance and verify automatic credentials during Day 6.

[↑ Back to contents](#contents)

---

<a id="topic-20"></a>

## 20 — Cross-Account Access



### 📌 What is cross-account access?

 Cross-account access allows an authorized identity in one AWS account to access resources or assume a role in another AWS account. Why do organizations use multiple accounts? Companies commonly separate environments to improve security, billing visibility and operational isolation. Organization | +----------+----------+ | | | Development Testing Production Account Account Account

A developer may need limited production access without having a separate permanent user in the production account. How cross-account role access works Account A — Development | Developer Role | Permission to AssumeRole | ========== Account Boundary ========== | v Account B — Production | Role Trust Policy | Production Role | Permission Policy | v Production Resources

Requirements Account Requirement Source account Appropriate permission to assume the destination role Destination account Trust policy authorizing the source principal Destination role Permission policy granting required resource access Both accounts Applicable security controls must permit the operation



### 🌍 Real-world use case

 A DevOps team operates from a centralized tooling account.

The team's CI/CD pipeline assumes deployment roles in separate development, testing and production accounts.

This avoids storing permanent credentials for every account. Cross-account access methods Method Typical use IAM role assumption Temporary access to another account Resource-based policy Direct access to supported shared resources AWS Resource Access Manager Sharing supported AWS resources



### 💡 Analogy

 An employee from one company branch visits another branch.

The employee's home branch authorizes the visit, and the destination branch issues a temporary visitor badge with limited access.

> [!NOTE]
> **🧪 Practical reference:** Yet to finish — optional, only if a suitable second AWS account is available.

Roadmap priority: Conceptual understanding is sufficient. No second account is required to complete the current IAM module.

[↑ Back to contents](#contents)

---

<a id="topic-21"></a>

## 21 — IAM Permission Boundaries

### 🗺️ Visual overview

```mermaid
flowchart TD
A[Identity policy] --> C[Effective identity permissions]
B[Permission boundary] --> C
```



### 📌 What is a permission boundary?

 A permission boundary is a managed IAM policy that defines the maximum permissions an IAM user or role can receive through its identity-based policies.

It does not independently grant permissions. Why use permission boundaries? Suppose an organization allows developers to create IAM roles for their applications.

Without restrictions, a developer might accidentally create a role with excessive permissions.

A permission boundary can limit the maximum identity-based permissions those roles receive. Working principle Identity-Based Policy Allows: EC2 S3 IAM Lambda | v Permission Boundary Allows maximum: S3 Read | v Effective Identity Permissions S3 Read Only

Example An IAM role has AdministratorAccess.

However, its permission boundary permits only s3:GetObject. Requested operation Identity policy Boundary Result Read S3 object Allow Allow Allowed\* Upload S3 object Allow Not allowed Denied Create EC2 instance Allow Not allowed Denied Create IAM user Allow Not allowed Denied

# \*Assuming no other applicable restriction prevents access. Permission calculation For ordinary identity-based permission evaluation: [ \text{Effective permissions}

\text{Identity permissions} \cap \text{Boundary permissions} ]

A boundary cannot create a permission that the identity-based policy does not grant. 

### 📌 Important characteristics



- Boundaries can be attached to IAM users and roles.
- They cannot be attached to IAM groups.
- They are implemented using managed policies.
- They limit identity-based permissions rather than granting access.
- Applicable explicit denies continue to override allows. Certain resource-based grants directly to particular principals or sessions have different evaluation behavior, so a permission boundary should not be treated as a universal restriction on every possible resource-based grant. Permission policy vs permission boundary Permission policy Permission boundary Grants or denies permissions Defines maximum identity permissions Determines allowed operations Restricts what can be granted Can grant access Cannot independently grant access Used for normal authorization Used for delegated administration and guardrails



### 🌍 Real-world use case

 A company allows development teams to create application roles, but requires every created role to have a boundary preventing access to production databases and sensitive administrative services. 

### 💡 Analogy

 Your driving licence permits you to drive certain vehicles. However, your employer may restrict company vehicle usage to a particular vehicle category.

The permission policy is your driving licence. The permission boundary is the company's maximum permitted usage.

> [!NOTE]
> **🧪 Practical reference:** Yet to finish.



### 📌 Planned lab:

 Apply a restrictive permission boundary to a disposable test identity with broad permissions and verify that unauthorized operations remain denied.

Because conventional IAM user creation may be restricted in our account, a disposable role is a suitable alternative if permitted. Existing administrator roles must not be modified.

[↑ Back to contents](#contents)

---

<a id="topic-22"></a>

## 22 — AWS Organizations and Service Control Policies (SCPs)

### 🗺️ Visual overview

```mermaid
flowchart TD
A[Organization root] --> B[Development OU]
A --> C[Production OU]
B --> D[Member account]
C --> E[Member account]
F[SCP guardrails] -.-> B
F -.-> C
```

22.1 AWS Organizations AWS Organizations is a service used to centrally manage multiple AWS accounts.

It helps organizations manage account structures, governance, consolidated billing and organizational policies. Architecture AWS Organization | Management Account | Organization Root | +------------+------------+ | | Development OU Production OU | | +----+----+ +----+----+ | | | | Dev 1 Dev 2 Prod 1 Prod 2 Account Account Account Account

Important terminology Component Meaning Management account Centrally manages the organization Member account AWS account belonging to the organization Organization root Top-level organizational container Organizational Unit (OU) Logical grouping of accounts SCP Permission guardrail for applicable member accounts

The organization root is different from an AWS account's root user.

22.2 Service Control Policies An SCP is an organizational policy that defines maximum available permissions for applicable principals in AWS Organizations member accounts.

SCPs do not independently grant permissions. Why use SCPs? Organizations need centralized security controls that individual account administrators cannot override.

For example, a company may prohibit member accounts from creating certain resources or disabling important security services. Example SCP 

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "iam:CreateGroup",
      "Resource": "*"
    }
  ]
}
```



This is an illustrative SCP matching the type of restriction encountered in our practical, not the actual organizational policy retrieved from the account. SCP evaluation AdministratorAccess | | Allow iam:CreateGroup v AWS Organization SCP | | Explicit Deny v AccessDenied



### 📌 Important characteristics



- SCPs can be applied at the organization root, OU or account level.
- Applicable SCP restrictions are inherited through the organization hierarchy.
- SCPs do not grant IAM permissions.
- They can restrict administrators and root users in member accounts.
- SCPs do not restrict principals in the management account.
- Service-linked roles are not restricted by SCPs. SCP vs permission boundary vs IAM policy Feature IAM policy Permission boundary SCP Scope Identity or resource IAM user or role Organization hierarchy Grants permissions Yes, where applicable No No Restricts permissions Yes Yes Yes Main purpose Access control Identity permission limits Central governance Managed by Authorized IAM administrators Authorized IAM administrators Organization administrators

Our actual practical experience AccountFullAccessRole | AdministratorAccess | Attempt iam:CreateGroup | v Organization-Level SCP | v AccessDenied | v Adapt Learning Lab | Create Restricted IAM Role | Implement Least Privilege | Successful S3 Access Tests

We did not attempt to bypass or modify the SCP. Instead, we used a permitted role-based approach to achieve the original learning objective. 

### 💡 Analogy

 A branch manager may have full authority within a company branch. However, company-wide rules established by headquarters still apply.

The IAM administrator is the branch manager. The SCP represents headquarters' mandatory rules.

> [!NOTE]
> **🧪 Practical reference:** Practical 03 — Completed.



### 📌 Roadmap restriction:

 Organizations and SCP implementation remain conceptual. Do not enable or modify Organizations merely to complete this course.

[↑ Back to contents](#contents)

---

<a id="topic-23"></a>

## 23 — IAM Access Analyzer



### 📌 What is IAM Access Analyzer?

 IAM Access Analyzer is an AWS security capability that helps identify unintended access, analyze permissions and improve IAM policies. 

### 📌 Why use it?

 As an AWS environment grows, manually reviewing every policy becomes difficult.

An organization may accidentally grant external access to sensitive resources or retain permissions that applications no longer need.

Access Analyzer helps identify these problems. Main capabilities Capability Purpose External access analysis Identifies supported resources accessible outside a defined zone of trust Internal access analysis Analyzes access relationships within the defined environment Unused access analysis Identifies unused roles, credentials and permissions Policy validation Checks policy grammar and security-related recommendations Policy generation Helps generate policies based on observed activity

External access analysis AWS Account | S3 Bucket | Bucket Policy | +---------+---------+ | | Internal Principal External Principal | | Expected Potential Finding | v IAM Access Analyzer

A finding indicates an access relationship that should be reviewed. It does not automatically prove that access is malicious or unintended. Unused access analysis IAM Role Permissions | +--> S3 Read Used | +--> S3 Write Unused | +--> EC2 Create Unused | v Review Unused Permissions | Remove Unnecessary Access

Unused permissions should be reviewed carefully because some legitimate operations may occur infrequently, such as disaster recovery or periodic maintenance. Policy validation Policy validation helps detect issues such as invalid actions, unsupported policy elements and potentially insecure permission configurations. Policy generation Access Analyzer can use supported CloudTrail activity information to help generate policies based on observed actions.

The generated policy must still be reviewed because historical activity may not represent every legitimate future requirement. Access Analyzer vs Policy Simulator Policy Simulator Access Analyzer Tests particular permission requests Analyzes access relationships and policies Evaluates actions and resources Identifies findings and security concerns Useful during policy development Useful for security reviews Answers whether a simulated request is allowed Helps identify excessive or unintended access



### 🌍 Real-world use case

 A security engineer discovers that a bucket policy grants access to an unexpected external AWS account.

The engineer reviews the finding, confirms whether the sharing is required and removes unnecessary access. 

### 💡 Analogy

 The Policy Simulator is like testing whether a particular key opens a door.

Access Analyzer is like a security auditor inspecting the building to identify which doors are accessible to outsiders and which keys are no longer needed.

> [!NOTE]
> **🧪 Practical reference:** Yet to finish.



### 📌 Cost consideration:

 External access analysis and standard policy validation can be used without an additional Access Analyzer charge. Other capabilities, including unused and internal access analyzers, may incur charges. Verify pricing before enabling them.

[↑ Back to contents](#contents)

---

<a id="topic-24"></a>

## 24 — Credential Reports, Last-Used Information and Access Key Rotation

24.1 IAM credential reports A credential report is an account-level report containing information about IAM user credentials and the root user's credential status. Why use credential reports? They help security administrators identify potentially insecure or outdated credentials. Information available Information Purpose User name Identify the account identity Password enabled Determine whether a password exists Password last used Review password activity Password last changed Review password age MFA active Verify MFA configuration Access key active Identify active long-lived keys Access key last rotated Review key age Access key last used Review recent key activity

Credential reports contain credential metadata, not the actual secret access keys.

They do not provide a complete inventory of temporary role sessions. Working flow AWS Account | IAM Credential Report | +--> Password Information +--> MFA Information +--> Access Key Information | v Security Review | Identify Inactive or Risky Credentials | Apply Appropriate Remediation

24.2 Last-used information IAM provides last-used information that helps administrators understand whether identities, services and permissions have been used recently. Why is it useful? Suppose an application has access to S3, EC2, IAM and Lambda but has only required S3 access during normal operation.

Last-used information can help identify candidates for permission reduction. Application Role | +--> S3 Recently Used +--> EC2 No Recent Use +--> IAM No Recent Use +--> Lambda No Recent Use | v Review Application Requirements | v Remove Unnecessary Permissions

Last-used information is evidence to support a review, not automatic proof that a permission is unnecessary.

24.3 Access key rotation Access key rotation is the process of replacing an existing long-lived access key with a new one. Why rotate keys? Rotation reduces reliance on old credentials and helps replace keys when security policies or suspected exposure require it. Safe rotation lifecycle Existing Access Key | Create Replacement Key | Update Authorized Application | Verify Application Works | Deactivate Old Key | Monitor Application | Delete Old Key

If a key is suspected to be compromised, it should be disabled or revoked promptly rather than waiting for routine rotation. Rotation vs temporary credentials Long-lived access keys Temporary credentials Require credential lifecycle management Automatically expire May require manual rotation Automatically refreshed in supported environments Greater persistent exposure risk Limited credential validity Use only where necessary Preferred for most workloads



### 🌍 Real-world use case

 A security administrator discovers an old access key belonging to an inactive application.

Before removing it, the administrator checks ownership, recent usage and application dependencies, then safely disables and deletes it if it is no longer needed. 

### 💡 Analogy

 A credential report is like an inventory of employee access cards. Last-used information shows when the cards were used, and key rotation replaces an old card with a new one.

> [!NOTE]
> **🧪 Practical reference:** Yet to finish.



### 📌 Planned lab:

 Generate and inspect the credential report and review last-used information. No permanent access keys were created during our previous practical, so unnecessary keys should not be created merely to demonstrate rotation.

[↑ Back to contents](#contents)

---

<a id="topic-25"></a>

## 25 — AWS AccessDenied Troubleshooting

### 🗺️ Visual overview

```mermaid
flowchart TD
A[Failed request] --> B[Verify identity and credentials]
B --> C[Check action and ARN]
C --> D[Review policies and conditions]
D --> E[Check SCP and boundary]
E --> F[Simulate and retest]
```



### 📌 What is AccessDenied?

 AccessDenied is an authorization error indicating that an AWS request does not satisfy the applicable permission requirements.

It does not necessarily mean that authentication failed. Common causes Cause Example Wrong identity CLI is using a restricted role Missing permission s3:PutObject not granted Incorrect resource ARN Policy references another bucket Explicit deny Policy denies access to private files SCP restriction Organization prohibits an operation Permission boundary Requested action exceeds boundary Session policy Temporary session restricts access Condition mismatch Source IP is not authorized Trust policy issue Principal cannot assume the role Expired credentials Temporary credentials are no longer valid Propagation delay Recently updated policy has not fully propagated

Expired credentials normally produce authentication-related errors such as ExpiredToken, rather than a standard authorization denial, but should still be checked during access troubleshooting. Troubleshooting flowchart AWS Operation Failed | v Verify Current Identity | v Credentials Still Valid? /\
NO YES | | Refresh Session v Identify Requested Action | v Identify Resource ARN | v Check Identity Policies | v Check Resource Policies | v Check Policy Conditions | v Check Explicit Denies | v Check SCP, Boundary and Session Policy | v Simulate Where Suitable | v Apply Minimum Correction | v Retest

Common troubleshooting scenarios Scenario Explanation Appropriate response Administrator cannot create group SCP explicitly denies operation Respect organizational restriction S3 download works but listing fails GetObject and ListBucket differ Grant listing only if required Private object download returns 403 Object access is not authorized Verify intended object permissions AssumeRole fails Trust or caller authorization problem Review both permission requirements Conditional policy fails Required context does not match Review condition values New policy references old bucket Incorrect resource ARN Update the policy Restricted role cannot create EC2 Expected least-privilege behavior No correction needed

Important engineering principle Not every AccessDenied error should be fixed.

If an unauthorized operation is intentionally denied, the security system is working correctly.

In our lab, unauthorized S3 uploads, downloads, listing and deletion were expected failures and therefore successful security tests. 

### 💡 Analogy

 If your employee card cannot open the company's confidential server room, the correct solution is not necessarily to give you a master key.

First determine whether your job actually requires that access.

> [!NOTE]
> **🧪 Practical reference:** Practical 03, 05, 07, 09, 13, 15 and 16 — Completed.

[↑ Back to contents](#contents)

---

<a id="topic-26"></a>

## 26 — Complete IAM Architecture and Security Best Practices

### 🗺️ Visual overview

```mermaid
flowchart TD
A[AccountFullAccessRole] -->|AssumeRole| B[AWS STS]
B --> C[aws30-s3-read-role]
C --> D[aws30-s3-read-policy v2]
D --> E[Reports read allowed]
D --> F[Private read and writes denied]
```

Overall IAM architecture +------------------------------------------------+ | AWS Account | | | | +------------------------------------------+ | | | Organization SCP Guardrails | | | +------------------------------------------+ | | | | Human Users Applications / Services | | | | | | +------------+-----------+ | | | | | Authentication | | | | | v | | AWS STS | | | | | Temporary Credentials | | | | | v | | IAM Role | | | | | +------------+------------+ | | | | | | | Trust Permission Permission | | Policy Policy Boundary | | | | | | | +------------+------------+ | | | | | Authorization Decision | | | | | +------+------+------+------+ | | | | | | | | | EC2 S3 RDS Lambda EKS | | | | Security Monitoring and Review | | | | Access Analyzer | CloudTrail | IAM Reports | +------------------------------------------------+

This is a conceptual architecture. Trust policies govern role assumption, while permission policies and applicable boundaries govern subsequent resource requests. Not every request requires STS or a permission boundary. Our implemented IAM architecture Ubuntu Terminal | v AWS CLI | v AccountFullAccessRole | AdministratorAccess | Subject to Organization SCP | | AssumeRole v AWS STS | Temporary Credentials | v aws30-s3-read-role | v aws30-s3-read-policy | Default Policy Version v2 | v Amazon S3 Test Bucket | +--> Read reports/ ALLOWED | +--> Read private/ DENIED | +--> Upload objects DENIED | +--> List objects DENIED | +--> Delete objects DENIED

IAM security best practices Best practice Reason Avoid everyday root-user access Protect account ownership Enable MFA for privileged human access Reduce password-related risks Prefer temporary credentials Reduce persistent credential exposure Use IAM roles for applications Avoid hardcoded access keys Apply least privilege Reduce potential security impact Restrict permissions using resource ARNs Prevent unnecessary resource access Use appropriate policy conditions Provide contextual access control Use customer-managed policies when appropriate Maintain precise reusable permissions Test permissions before deployment Reduce authorization errors Review unused permissions Reduce excessive access Respect organizational SCPs Maintain centralized governance Use permission boundaries for delegation Restrict excessive identity permissions Never commit credentials to GitHub Prevent credential exposure Review Access Analyzer findings Identify unintended access Remove unused lab resources Reduce cost and security risks

Which IAM mechanism should I use? Requirement Recommended mechanism Identify the current AWS CLI principal STS GetCallerIdentity Give common permissions to conventional IAM users IAM group Give an application temporary access IAM role Define who can assume a role Trust policy Define what an identity can do Identity-based permission policy Define who can access an S3 bucket S3 bucket policy Limit access to a specific S3 prefix Resource ARN and appropriate conditions Restrict access by source network IAM condition Give EC2 automatic AWS credentials IAM role and instance profile Allow GitHub Actions to deploy without permanent keys OIDC federation and IAM role Give another account temporary access Cross-account role Limit maximum identity-based permissions Permission boundary Enforce organization-wide restrictions SCP Test a specific permission IAM Policy Simulator Identify unintended external access IAM Access Analyzer Review old IAM user credentials Credential report Update a reusable permission policy IAM policy versioning

[↑ Back to contents](#contents)

---

# 📚 Case study and learning tracker

---

<a id="topic-27"></a>

## 27 — Complete Real-World IAM Case Study

Scenario: E-commerce company running on AWS An e-commerce company operates a website using EC2, S3, RDS and Lambda.

It has developers, administrators, security engineers and automated deployment pipelines. IAM requirements Identity Required access Developer Development infrastructure EC2 application Read product images from S3 Lambda function Process uploaded files GitHub Actions Deploy application updates Security engineer Review security configurations and logs Production administrator Temporary production management

Proposed architecture E-Commerce Company | +------------------+------------------+ | | | Developers Security Team CI/CD Pipeline | | | Developer Role Security Role Deployment Role | | | Development Audit Logs Deployment Resources and Reports Resources

```
             Production Application
                      |
            +---------+---------+
            |                   |
           EC2                Lambda
            |                   |
      EC2 IAM Role        Execution Role
            |                   |
      Read S3 Images      Process S3 Files


        Organization-Level Guardrails
                      |
                     SCP
                      |
       Restrict Prohibited Operations

```

How IAM protects this company The EC2 application receives temporary credentials through an instance profile instead of storing permanent access keys.

The GitHub Actions pipeline assumes a deployment role using OIDC federation.

Developers cannot access confidential production data unless specifically authorized.

Security engineers review credential information, logs and Access Analyzer findings.

Organizational SCPs enforce mandatory restrictions across applicable member accounts. What happens if an application is compromised? If the EC2 application has only read access to a particular S3 prefix, compromised role credentials are limited by that role's effective permissions.

The attacker should not automatically receive access to IAM administration, unrelated S3 objects or production database management.

This is the practical security benefit of least privilege. Final analogy — IAM as a company security system AWS IAM concept Real-world equivalent Root user Company owner IAM user Permanent employee identity IAM group Department IAM role Temporary job responsibility IAM policy Written access rules Trust policy Eligibility to receive an access badge Permission policy Rooms accessible with the badge AWS STS Temporary badge issuing office Session duration Badge expiration time External ID Customer-specific verification reference Instance profile Assignment of responsibilities to a workstation ARN Complete address of a room or asset MFA Additional identity verification Permission boundary Maximum authority assigned to an employee SCP Mandatory headquarters regulations Policy Simulator Testing whether a badge can open a door Access Analyzer Security auditor Credential report Employee credential inventory Least privilege Access only to required rooms Explicit deny Mandatory prohibition overriding general permission

[↑ Back to contents](#contents)

---

<a id="topic-28"></a>

## 28 — Theory-to-Practical Navigation

This section connects the complete theory module to the practical documentation without repeating implementation steps. Completed practical modules Practical Implementation Related theory 01 Verify AWS authentication Authentication, STS, credentials 02 Explore IAM resources Users, groups, roles, managed policies 03 Diagnose SCP AccessDenied Organizations, SCP, policy evaluation 04 Create least-privilege policy JSON policies, ARNs, least privilege 05 IAM Policy Simulator Permission evaluation 06 GetObject vs ListBucket S3 resource-level permissions 07 Prefix-based conditions IAM conditions 08 IP-based conditions Source IP restrictions — simulation 09 Explicit deny Policy evaluation logic 10 Create restricted role Trust and permission policies 11 AWS STS AssumeRole Temporary credentials, session duration 12 Activate temporary credentials Credential management, role switching 13 Unauthorized AWS operations Least privilege, implicit deny 14 Create S3 test environment Resource-level authorization 15 IAM policy versioning Policy updates and rollback 16 Live S3 permission enforcement Complete authorization testing 17 Resource cleanup Security and resource lifecycle

Open IAM Practical Documentation Remaining practical modules The following are proposed continuation numbers for your existing practical documentation. Practical Planned implementation Status 18 Live IP-restricted S3 access across two networks Yet to finish 19 Create EC2 IAM role and instance profile Yet to finish 20 Implement and test permission boundary Yet to finish 21 IAM Access Analyzer Yet to finish 22 Credential report and last-used review Yet to finish 23 MFA and password-policy inspection Yet to finish 24 Final IAM documentation and cleanup Yet to finish

Optional or deferred practicals Practical Reason IAM user and group creation Existing SCP restriction Cross-account role assumption Requires suitable second account External ID demonstration Conceptual understanding sufficient Inline policy creation Supplementary learning Standalone S3 bucket policy Supplementary learning Actual EC2 instance-profile usage Scheduled for Day 6 Permanent access key rotation No unnecessary keys should be created Organizations and SCP implementation Intentionally deferred

[↑ Back to contents](#contents)

---

<a id="topic-29"></a>

## 29 — IAM Module Completion Checklist

Day 2 — Theory

- [x] Introduction to IAM
- [x] Authentication and authorization
- [x] Root user, IAM users and roles
- [x] IAM groups
- [x] Credentials and access key risks
- [x] IAM policy JSON structure
- [x] Amazon Resource Names
- [x] Identity-based and resource-based policies
- [x] AWS-managed, customer-managed and inline policies
- [x] Principle of least privilege
- [x] Explicit allow, implicit deny and explicit deny
- [x] Prefix-based and IP-based conditions
- [x] S3 bucket-level and object-level permissions
- [x] IAM Policy Simulator
- [x] IAM policy versioning
- [x] MFA and password policies Day 3 — Theory
- [x] IAM roles
- [x] Trust policies and permission policies
- [x] AWS STS
- [x] Temporary security credentials
- [x] Role assumption and credential switching
- [x] Session duration
- [x] External ID
- [x] EC2 IAM roles
- [x] Instance profiles
- [x] IAM PassRole
- [x] Cross-account access
- [x] Permission boundaries
- [x] AWS Organizations
- [x] Service Control Policies
- [x] IAM Access Analyzer
- [x] Credential reports
- [x] Last-used information
- [x] Access key rotation
- [x] AccessDenied troubleshooting
- [x] IAM security best practices The checkmarks indicate that the topics are documented in this theory module, not that every topic has been independently assessed or practically implemented.

[↑ Back to contents](#contents)

---

<a id="topic-30"></a>

## 30 — Official AWS Learning References

Use these official references whenever deeper understanding is required. Topic Documentation IAM introduction 

### 📌 What is IAM?

 IAM security IAM Security Best Practices Policies IAM Policies and Permissions Evaluation logic Policy Evaluation Logic IAM roles IAM Roles STS Temporary Security Credentials Permission boundaries IAM Permission Boundaries SCPs Service Control Policies Access Analyzer IAM Access Analyzer Credential reports IAM Credential Reports EC2 roles IAM Roles for Amazon EC2 Course reference 40 Days AWS Course — GitHub



### 📌 Final Learning Outcome

 After studying this module, I should be able to:

- Explain how AWS authenticates identities and authorizes requests.
- Distinguish IAM users, groups, roles and policies.
- Read and understand IAM JSON policies.
- Design least-privilege permissions.
- Explain explicit and implicit deny.
- Understand role assumption and temporary credentials.
- Explain how EC2 applications securely obtain AWS credentials.
- Understand permission boundaries and organizational restrictions.
- Diagnose AWS AccessDenied errors systematically.
- Review IAM security using Access Analyzer and credential reports.

[↑ Back to contents](#contents)
