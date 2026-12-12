<div align="center">

<img src="https://raw.githubusercontent.com/tandpfun/skill-icons/main/icons/AWS-Dark.svg" width="100" alt="AWS logo" />

# 🔐 AWS IAM — Hands-on Practical Implementation

### AWS Cloud Engineering & DevOps | Day 02 & Day 03

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![IAM](https://img.shields.io/badge/IAM-Security-DD344C?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![CLI](https://img.shields.io/badge/AWS_CLI-FF9900?style=for-the-badge)

![Practical](https://img.shields.io/badge/Core_Lab-Completed-success)
![Tests](https://img.shields.io/badge/Live_S3_Tests-5%2F5-success)
![Advanced](https://img.shields.io/badge/Advanced_Labs-Pending-yellow)

**Least-privilege S3 access • Temporary credentials • Live permission testing**

[📑 Contents](#contents) · [🧪 Live tests](#section-18) · [🧹 Cleanup](#section-20) · [📋 Checklist](#section-25)

</div>

---

## 🎯 Lab overview

| Attribute | Details |
|:---|:---|
| Module | AWS Identity and Access Management |
| Course | AWS Cloud Engineering & DevOps |
| Days | 02 & 03 |
| Environment | Ubuntu, AWS CLI, AWS Management Console |
| Region | `ap-southeast-2` (Sydney) |
| Core deliverable | Least-privilege S3 access using IAM roles and STS |
| Live permission tests | **5/5 passed** |
| Remaining lab resources | **0 (reported)** |

> [!IMPORTANT]
> Core practical completed. Group creation was blocked by an SCP; prefix and IP conditions were simulated only. Advanced labs remain pending. Results below are the recorded lab observations, not a fresh AWS verification.

<a id="contents"></a>

## 📑 Table of contents

| No. | Section | Status |
|:---:|:---|:---:|
| 01 | [Practical Objectives](#section-01) | 📘 Reference |
| 02 | [Overall Practical Workflow](#section-02) | 📘 Reference |
| 03 | [Practical 01 — Verify AWS Authentication](#section-03) | 🟢 Completed |
| 04 | [Practical 02 — Explore Existing IAM Resources](#section-04) | 🟢 Completed |
| 05 | [Practical 03 — Diagnose SCP AccessDenied](#section-05) | 🔴 Blocked / adapted |
| 06 | [Practical 04 — Create a Least-Privilege IAM Policy](#section-06) | 🟢 Completed |
| 07 | [Practical 05 — IAM Policy Simulator](#section-07) | 🟡 Simulation |
| 08 | [Practical 06 — S3 GetObject vs ListBucket](#section-08) | 🟢 Completed |
| 09 | [Practical 07 — Prefix-Based IAM Policy Conditions](#section-09) | 🟡 Simulation |
| 10 | [Practical 08 — IP-Based Access Control](#section-10) | 🟡 Simulation |
| 11 | [Practical 09 — Explicit Deny Overrides Allow](#section-11) | 🟡 Simulation |
| 12 | [Practical 10 — Create a Restricted IAM Role](#section-12) | 🟢 Completed |
| 13 | [Practical 11 — AWS STS AssumeRole](#section-13) | 🟢 Completed |
| 14 | [Practical 12 — Activate Temporary Credentials](#section-14) | 🟢 Completed |
| 15 | [Practical 13 — Test Unauthorized AWS Operations](#section-15) | 🟢 Completed |
| 16 | [Practical 14 — Create an Actual S3 Test Environment](#section-16) | 🟢 Completed |
| 17 | [Practical 15 — IAM Policy Versioning](#section-17) | 🟢 Completed |
| 18 | [Practical 16 — Live S3 Permission Enforcement](#section-18) | 🟢 Completed |
| 19 | [Final Implemented Architecture](#section-19) | 🟢 Completed |
| 20 | [Practical 17 — Resource Cleanup](#section-20) | 🟢 Completed |
| 21 | [Errors Encountered and Troubleshooting](#section-21) | 📘 Reference |
| 22 | [Important AWS CLI Commands — Quick Revision](#section-22) | 📘 Reference |
| 23 | [Practical Files Created](#section-23) | 📘 Reference |
| 24 | [Cost and Security Considerations](#section-24) | 📘 Reference |
| 25 | [Practical Completion Checklist](#section-25) | ⏳ Mixed |
| 26 | [Final Learning Outcome](#section-26) | 📘 Reference |

🟢 Completed · 🟡 Simulator only · 🔴 Blocked / adapted · ⏳ Pending or mixed · 📘 Reference


---

<a id="section-01"></a>

## 01. Practical Objectives

The objective of this practical is to understand how AWS manages identities, permissions and secure access to cloud resources by implementing IAM concepts in a real AWS environment.

### What we are going to implement

- Explore existing AWS IAM identities.
- Understand administrator permissions.
- Diagnose organization-level access restrictions.
- Create customer-managed IAM policies.
- Implement the principle of least privilege.
- Test IAM permissions using the Policy Simulator.
- Implement prefix-based and IP-based policy conditions.
- Understand implicit and explicit deny.
- Create a restricted IAM role.
- Configure trust and permission policies.
- Assume an IAM role using AWS STS.
- Generate and activate temporary credentials.
- Create an actual S3 bucket for permission testing.
- Update IAM policies using policy versioning.
- Verify authorized and unauthorized access.
- Safely clean up AWS resources.


[↑ Back to contents](#contents)

---

<a id="section-02"></a>

## 02. Overall Practical Workflow

```mermaid
flowchart TD
 A[Verify CLI identity] --> B[Explore IAM and administrator policy]
 B --> C[Attempt group creation]
 C --> D[SCP explicit deny]
 D --> E[Create least-privilege policy]
 E --> F[Policy Simulator]
 F --> G[Action, resource, prefix, IP and deny tests]
 G --> H[Create restricted role and trust policy]
 H --> I[Assume role with STS and activate credentials]
 I --> J[Test unauthorized operations]
 J --> K[Restore administrator and create S3 bucket]
 K --> L[Upload samples and update policy version]
 L --> M[Assume restricted role and run live S3 tests]
 M --> N[Restore administrator and clean up]
 N --> O[Verify removal]
 classDef blocked fill:#a61b29,color:#fff,stroke:#a61b29
 classDef success fill:#237a45,color:#fff,stroke:#237a45
 class D blocked
 class O success
```


[↑ Back to contents](#contents)

---

<a id="section-03"></a>

## 03. Practical 01 — Verify AWS Authentication

**Lab status:** 🟢 Completed

### 🎯 Objective

Identify which AWS identity is currently being used by the AWS CLI.

### 🔹 Steps

1. Open the Ubuntu terminal.
2. Verify that AWS CLI is installed.
3. Retrieve the currently authenticated AWS identity.
4. Identify whether the credentials belong to an IAM user or an assumed role.

### ⌨️ Important commands

```bash
aws --version

aws sts get-caller-identity
```

### 📋 Observed result

```text
Account: <ACCOUNT_ID>

ARN:
arn:aws:sts::<ACCOUNT_ID>:assumed-role/
AccountFullAccessRole/<SESSION_ID>
```

### 🔹 Understanding the result

- The CLI is successfully authenticated.
- The current identity is an assumed IAM role.
- The role name is AccountFullAccessRole.
- The session uses temporary credentials.
- The CLI is not directly operating as the root user or a conventional IAM user.

### 🔹 Flow diagram

```text
Ubuntu Terminal
       |
       v
    AWS CLI
       |
       v
AWS STS GetCallerIdentity
       |
       v
Authenticated AWS Identity
       |
       v
AccountFullAccessRole
```

### 💡 Learning outcome

Before creating or modifying AWS resources, always verify the current identity using `aws sts get-caller-identity`.


[↑ Back to contents](#contents)

---

<a id="section-04"></a>

## 04. Practical 02 — Explore Existing IAM Resources

**Lab status:** 🟢 Completed

### 🎯 Objective

Understand the IAM resources available in the AWS account.

### ⌨️ Important commands

```bash
aws iam list-users

aws iam list-groups

aws iam list-roles
```

### 🔹 Observations

| **IAM resource** | **Observed result**              |
| ---------------- | -------------------------------- |
| IAM users        | No users listed                  |
| IAM groups       | No groups listed                 |
| IAM roles        | Existing managed roles available |
| Current role     | AccountFullAccessRole            |

### 🔹 Inspect administrator permissions

```bash
aws iam list-attached-role-policies \
  --role-name AccountFullAccessRole
```

### 🔹 Observed policy

```text
AdministratorAccess
```

AdministratorAccess is an AWS-managed policy that broadly grants AWS permissions.

However, its permissions can still be restricted by other applicable controls, including Service Control Policies.

### 🔹 Inspect role configuration

```bash
aws iam get-role \
  --role-name AccountFullAccessRole
```

The role information includes:

- Role name
- Role ARN
- Role path
- Trust policy
- Session duration configuration

### 🏗️ Architecture

```text
AWS Account
     |
     +--> IAM Users
     |       No users listed
     |
     +--> IAM Groups
     |       No groups listed
     |
     +--> IAM Roles
             |
             +--> AccountFullAccessRole
                       |
                       v
                AdministratorAccess
```

### 💡 Learning outcome

An AWS account can operate using temporary role-based identities without requiring conventional IAM users.


[↑ Back to contents](#contents)

---

<a id="section-05"></a>

## 05. Practical 03 — Diagnose SCP AccessDenied

**Lab status:** 🔴 Blocked / adapted

> [!WARNING]
> Do not modify or bypass the organization SCP to complete this exercise.

### 🎯 Objective

Understand why administrator permissions do not always allow every AWS operation.

### 🔹 Attempt to create an IAM group

```bash
aws iam create-group \
  --group-name developers
```

### 📋 Observed result

```text
AccessDenied

Explicit deny in a
Service Control Policy (SCP)
```

Although the current role had AdministratorAccess, AWS rejected the operation.

### 🔹 Investigation

```bash
aws organizations describe-organization
```

The result confirmed that:

- The account belongs to an AWS Organization.
- The organization uses the ALL feature set.
- Service Control Policies are enabled.

### 🔹 What happened?

```mermaid
flowchart TD
 A[CLI request: iam:CreateGroup] --> B[AdministratorAccess: Allow]
 B --> C[Organization SCP: Explicit deny]
 C --> D[AccessDenied]
 classDef blocked fill:#a61b29,color:#fff
 class C,D blocked
```

### 🔹 Important concept

AdministratorAccess does not override an applicable explicit deny.

An SCP defines permission guardrails for applicable identities in organization member accounts. It does not independently grant permissions.

### 🔹 Solution adopted

Instead of modifying organization settings or attempting to bypass the SCP:

1. Retain the existing administrator role.
2. Avoid modifying AWS-managed account resources.
3. Create a customer-managed permission policy.
4. Create a restricted IAM role.
5. Use AWS STS to test the restricted permissions.

### 💡 Learning outcome

Cloud engineers must investigate all applicable permission controls when troubleshooting AccessDenied errors.


[↑ Back to contents](#contents)

---

<a id="section-06"></a>

## 06. Practical 04 — Create a Least-Privilege IAM Policy

**Lab status:** 🟢 Completed

### 🎯 Objective

Create a custom IAM policy that allows reading objects only from a particular S3 prefix.

### 🔹 Requirement

Assume a company stores reports and confidential employee files in an S3 bucket.

```text
example-learning-bucket
       |
       +--> reports/
       |      |
       |      +--> report1.pdf
       |
       +--> private/
              |
              +--> employee.csv
```

A developer should be allowed to read reports but should not be allowed to read private employee files, upload objects or delete objects.

### 🔹 Step 1 — Create the JSON policy

File: `s3-read-policy.json`

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::example-learning-bucket/reports/*"
        }
    ]
}
```

### 🔹 Understanding the policy

| **Element**   | **Purpose**                                |
| ------------- | ------------------------------------------ |
| Version       | IAM policy language version                |
| Statement     | Contains permission rules                  |
| Effect        | Allow or Deny                              |
| Action        | AWS operation being controlled             |
| Resource      | AWS resource affected by the rule          |
| Wildcard (\*) | Matches objects under the specified prefix |

### 🔹 Step 2 — Create the customer-managed policy

```bash
aws iam create-policy \
  --policy-name aws30-s3-read-policy \
  --policy-document file://s3-read-policy.json
```

### 📋 Observed result

- Policy successfully created.
- Initial policy version: v1.
- Policy attachment count: 0.
- Policy initially existed independently of any IAM identity.

### 🔹 Permission architecture

```text
Customer-Managed IAM Policy
            |
            v
      s3:GetObject
            |
            v
 example-learning-bucket
            |
     +------+------+
     |             |
  reports/      private/
     |             |
   ALLOW          DENY
```

### 💡 Learning outcome

Least privilege means granting only the permissions required to perform a particular task.


[↑ Back to contents](#contents)

---

<a id="section-07"></a>

## 07. Practical 05 — IAM Policy Simulator

**Lab status:** 🟡 Simulation

### 🎯 Objective

Test IAM permissions before applying them to actual AWS resources.

The IAM Policy Simulator allows us to evaluate permission policies without performing the corresponding resource operations.

### 🔹 Important command

```bash
aws iam simulate-custom-policy \
  --policy-input-list "$(cat s3-read-policy.json)" \
  --action-names s3:GetObject \
  --resource-arns \
    arn:aws:s3:::example-learning-bucket/reports/report1.pdf \
  --query 'EvaluationResults[].{Action:EvalActionName,Decision:EvalDecision}' \
  --output table
```

### 🔹 Simulation workflow

```text
Local IAM JSON Policy
          |
          v
 IAM Policy Simulator
          |
          v
Evaluate Requested Action
          |
          v
Evaluate Resource ARN
          |
          v
Evaluate Conditions (if present)
          |
          v
Permission Decision
          |
    +-----+------+
    |     |      |
 Allow  Implicit Explicit
         Deny     Deny
```

### 🔹 Test cases performed

| **Action**   | **Resource**         | **Actual result** |
| ------------ | -------------------- | ----------------- |
| GetObject    | reports/report1.pdf  | allowed           |
| GetObject    | private/employee.csv | implicitDeny      |
| PutObject    | reports/report1.pdf  | implicitDeny      |
| DeleteObject | reports/report1.pdf  | implicitDeny      |
| ListBucket   | Bucket ARN           | implicitDeny      |

### 🔹 Troubleshooting encountered

Initially, passing the JSON file directly using the `file://` form produced an InvalidInput error in this lab.

The working approach was to pass the JSON content using:

```bash
--policy-input-list "$(cat s3-read-policy.json)"
```

A later simulation involving multiple resource ARNs also returned an unexpected aggregate result. Testing each resource separately produced the expected individual decisions.

### 💡 Learning outcome

Policy simulation helps identify permission problems before deploying policies.

However, simulator results do not guarantee identical live behavior because other applicable policies and request context may affect actual authorization.


[↑ Back to contents](#contents)

---

<a id="section-08"></a>

## 08. Practical 06 — S3 GetObject vs ListBucket

**Lab status:** 🟢 Completed

### 🎯 Objective

Understand why permission to read an S3 object does not automatically allow listing bucket contents.

### 🔹 Resource distinction

```text
S3 Bucket
    |
    | Bucket-level permission
    | s3:ListBucket
    |
    +--> reports/
    |      |
    |      +--> report.txt
    |
    +--> private/
           |
           +--> employee.txt

Object-level permission:
s3:GetObject
```

### 🔹 ARN differences

| **Permission** | **Resource ARN**                                |
| -------------- | ----------------------------------------------- |
| s3:ListBucket  | arn:aws:s3:::example-learning-bucket            |
| s3:GetObject   | arn:aws:s3:::example-learning-bucket/reports/\* |

### 🔹 Observations

- GetObject allows reading a known object when its ARN is authorized.
- ListBucket allows listing objects inside a bucket.
- ListAllMyBuckets allows listing buckets owned by the account.
- These are separate permissions.
- Granting one does not automatically grant the others.

### 🔹 Result

The developer can download an authorized report if its object key is known, but cannot list all bucket contents.

This behavior was verified both through simulation and later through actual S3 operations.


[↑ Back to contents](#contents)

---

<a id="section-09"></a>

## 09. Practical 07 — Prefix-Based IAM Policy Conditions

**Lab status:** 🟡 Simulation

> [!NOTE]
> Simulator results only; this conditional policy was not deployed to the live role.

### 🎯 Objective

Allow listing objects only under the reports prefix while preventing listing other prefixes.

### 🔹 Step 1 — Create conditional policy

File: `s3-conditional-policy.json`

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowReadReports",
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::example-learning-bucket/reports/*"
        },
        {
            "Sid": "AllowListReports",
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::example-learning-bucket",
            "Condition": {
                "StringLike": {
                    "s3:prefix": "reports/*"
                }
            }
        }
    ]
}
```

### 🔹 Understanding the new elements

| **Element** | **Purpose**                                       |
| ----------- | ------------------------------------------------- |
| Sid         | Optional statement identifier                     |
| Condition   | Additional requirement for the statement to apply |
| StringLike  | String matching with wildcard support             |
| s3:prefix   | Prefix supplied in an S3 listing request          |

### 🔹 Step 2 — Simulate prefix-based access

```bash
aws iam simulate-custom-policy \
  --policy-input-list "$(cat s3-conditional-policy.json)" \
  --action-names s3:ListBucket \
  --resource-arns arn:aws:s3:::example-learning-bucket \
  --context-entries ContextKeyName=s3:prefix,ContextKeyValues=reports/,ContextKeyType=string \
  --output table
```

Repeat the simulation using `private/` as the context value.

Finally, repeat without supplying the context entries.

### 🔹 Permission evaluation flow

```text
ListBucket Request
        |
        v
Does Action Match?
        |
       YES
        |
        v
Does Resource Match?
        |
       YES
        |
        v
Does Prefix Match reports/*?
        |
   +----+----+
   |         |
  YES        NO
   |         |
 ALLOW   IMPLICIT DENY
```

### 🔹 Verified results

| **Requested prefix**   | **Actual result** |
| ---------------------- | ----------------- |
| reports/               | allowed           |
| private/               | implicitDeny      |
| Missing prefix context | implicitDeny      |

When the prefix context was omitted, the simulator reported:

```json
{
    "Decision": "implicitDeny",
    "MissingContext": [
        "s3:prefix"
    ]
}
```

### 💡 Learning outcome

IAM conditions allow permissions to depend on request attributes rather than only actions and resources.

This conditional policy was tested locally using the simulator and was not deployed to the live IAM role.


[↑ Back to contents](#contents)

---

<a id="section-10"></a>

## 10. Practical 08 — IP-Based Access Control

**Lab status:** 🟡 Simulation

> [!NOTE]
> Simulator results only; this conditional policy was not deployed to the live role.

### 🎯 Objective

Understand how AWS permissions can be restricted based on the source IP address of a request.

### 🔹 Real-world scenario

A company wants employees to download confidential reports only from an authorized office network.

```text
Authorized Office Network
      203.0.113.10
             |
             v
        IAM Policy
             |
          ALLOWED
             |
             v
         S3 Reports


Unauthorized Network
      198.51.100.20
             |
             v
        IAM Policy
             |
           DENIED
```

### 🔹 Create the IP-restricted policy

File: `s3-ip-policy.json`

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowReadFromOffice",
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::example-learning-bucket/reports/*",
            "Condition": {
                "IpAddress": {
                    "aws:SourceIp": "203.0.113.10/32"
                }
            }
        }
    ]
}
```

### 🔹 Important concepts

- IpAddress is an IAM condition operator.
- aws:SourceIp represents the source IP of a request where that context key is available.
- /32 represents exactly one IPv4 address.
- /24 represents a range of 256 IPv4 addresses.
- Example IP addresses are used instead of actual personal network addresses.

### 🔹 Simulate authorized access

```bash
aws iam simulate-custom-policy \
  --policy-input-list "$(cat s3-ip-policy.json)" \
  --action-names s3:GetObject \
  --resource-arns \
    arn:aws:s3:::example-learning-bucket/reports/report1.pdf \
  --context-entries ContextKeyName=aws:SourceIp,ContextKeyValues=203.0.113.10,ContextKeyType=ip \
  --output table
```

Repeat with `198.51.100.20` as the source IP.

### 🔹 Verified results

| **Source IP** | **Actual result** |
| ------------- | ----------------- |
| 203.0.113.10  | allowed           |
| 198.51.100.20 | implicitDeny      |

### 💡 Learning outcome

IAM policies can restrict access according to network conditions.

**Lab limitation:** IP-based access was verified using the Policy Simulator only. Actual requests from two different networks were not tested.


[↑ Back to contents](#contents)

---

<a id="section-11"></a>

## 11. Practical 09 — Explicit Deny Overrides Allow

**Lab status:** 🟡 Simulation

### 🎯 Objective

Understand IAM permission evaluation when both Allow and Deny statements match a request.

### 🔹 Create the policy

File: `s3-deny-policy.json`

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowAllObjectReads",
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::example-learning-bucket/*"
        },
        {
            "Sid": "DenyPrivateReads",
            "Effect": "Deny",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::example-learning-bucket/private/*"
        }
    ]
}
```

### 🔹 Simplified permission evaluation

```mermaid
flowchart TD
 A[AWS request] --> B{Applicable explicit deny?}
 B -->|Yes| C[Explicit deny]
 B -->|No| D{Applicable allow?}
 D -->|Yes| E[Allow]
 D -->|No| F[Implicit deny]
 classDef deny fill:#a61b29,color:#fff
 classDef allow fill:#237a45,color:#fff
 class C,F deny
 class E allow
```

This simplified diagram illustrates the fundamental decision rule. Actual AWS evaluation can also involve SCPs, permission boundaries, resource policies and session policies.

### 🔹 Test results

| **Requested resource** | **Allow matches** | **Deny matches** | **Actual result** |
| ---------------------- | ----------------- | ---------------- | ----------------- |
| reports/report1.pdf    | Yes               | No               | allowed           |
| private/employee.csv   | Yes               | Yes              | explicitDeny      |

Both resources were tested separately using the IAM Policy Simulator.

### 🔹 Important differences

| **Decision** | **Meaning**                                   |
| ------------ | --------------------------------------------- |
| allowed      | Permission is granted                         |
| implicitDeny | No applicable permission grants access        |
| explicitDeny | An applicable policy explicitly denies access |

### 💡 Learning outcome

An applicable explicit deny takes precedence over an allow.

This explains the earlier SCP-related AccessDenied error despite having AdministratorAccess.


[↑ Back to contents](#contents)

---

<a id="section-12"></a>

## 12. Practical 10 — Create a Restricted IAM Role

**Lab status:** 🟢 Completed

### 🎯 Objective

Create an IAM role that can be temporarily assumed by the existing administrator identity but has restricted S3 permissions.

### 🏗️ Architecture

```mermaid
flowchart LR
 A[AccountFullAccessRole] -->|sts:AssumeRole| B[Trust policy]
 B --> C[aws30-s3-read-role]
 C --> D[Permission policy]
 D --> E[Restricted S3 access]
```

### 🔹 Step 1 — Identify the existing IAM role ARN

```bash
aws iam get-role \
  --role-name AccountFullAccessRole \
  --query 'Role.Arn' \
  --output text
```

The existing role had the following ARN structure:

```text
arn:aws:iam::<ACCOUNT_ID>:role/managed/AccountFullAccessRole
```

An IAM role ARN is different from the ARN of an active STS assumed-role session.

### 🔹 Step 2 — Create a trust policy

File: `s3-role-trust-policy.json`

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::<ACCOUNT_ID>:role/managed/AccountFullAccessRole"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

Replace the account ID and role ARN with the actual trusted IAM role in your account.

### 🔹 Step 3 — Create the restricted IAM role

```bash
aws iam create-role \
  --role-name aws30-s3-read-role \
  --assume-role-policy-document file://s3-role-trust-policy.json \
  --max-session-duration 3600
```

### 🔹 Step 4 — Attach the previously created permission policy

```bash
aws iam attach-role-policy \
  --role-name aws30-s3-read-role \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/aws30-s3-read-policy
```

### 🔹 Step 5 — Verify attachment

```bash
aws iam list-attached-role-policies \
  --role-name aws30-s3-read-role
```

### 📋 Observed result

- Custom IAM role successfully created.
- Trust policy configured.
- Customer-managed permission policy successfully attached.
- SCP did not prevent these operations.

### 🔹 Trust policy vs permission policy

| **Trust policy**                | **Permission policy**                        |
| ------------------------------- | -------------------------------------------- |
| Defines who can assume the role | Defines what the role can do                 |
| Uses Principal                  | Identity-based policy does not use Principal |
| Uses sts:AssumeRole             | Uses actions such as s3:GetObject            |
| Controls role assumption        | Controls resource operations                 |

### 💡 Learning outcome

IAM roles provide a secure mechanism for granting temporary access without creating permanent user credentials.


[↑ Back to contents](#contents)

---

<a id="section-13"></a>

## 13. Practical 11 — AWS STS AssumeRole

**Lab status:** 🟢 Completed

### 🎯 Objective

Use AWS Security Token Service to obtain temporary credentials for the restricted IAM role.

### 🔹 STS architecture

```mermaid
flowchart TD
 A[Administrator session] -->|AssumeRole| B[AWS STS]
 B --> C[Validate trust and authorization]
 C --> D[Temporary credentials]
 D --> E[AccessKeyId]
 D --> F[SecretAccessKey]
 D --> G[SessionToken]
 D --> H[Expiration]
 E & F & G & H --> I[Restricted role session]
```

### 🔹 Step 1 — Assume the role

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::<ACCOUNT_ID>:role/aws30-s3-read-role \
  --role-session-name s3-learning \
  --duration-seconds 3600 \
  --query '{AssumedRole:AssumedRoleUser.Arn,Expiration:Credentials.Expiration}' \
  --output table
```

### 📋 Observed result

- AssumeRole succeeded.
- Temporary session was created.
- Requested session duration was one hour.
- The returned ARN identified the restricted assumed role.

The query intentionally displays only non-secret information.

### 🔹 Step 2 — Understand temporary credentials

| **Credential**  | **Purpose**                                    |
| --------------- | ---------------------------------------------- |
| AccessKeyId     | Identifies the temporary access key            |
| SecretAccessKey | Used to sign AWS API requests                  |
| SessionToken    | Identifies and validates the temporary session |
| Expiration      | Defines when the credentials expire            |

### 🔹 Important observation

Calling AssumeRole does not automatically switch the terminal to the newly generated credentials.

The credentials must be supplied to the AWS CLI or another AWS client.


[↑ Back to contents](#contents)

---

<a id="section-14"></a>

## 14. Practical 12 — Activate Temporary Credentials

**Lab status:** 🟢 Completed

### 🎯 Objective

Temporarily switch the AWS CLI from administrator permissions to restricted IAM role permissions.

### 🔹 Step 1 — Open a child Bash shell

```bash
bash
```

This isolates temporary environment variables from the original shell.

### 🔹 Step 2 — Generate and activate credentials

```bash
ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account --output text)

if CREDS=$(aws sts assume-role \
  --role-arn "arn:aws:iam::$ACCOUNT_ID:role/aws30-s3-read-role" \
  --role-session-name s3-practical \
  --duration-seconds 3600 \
  --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' \
  --output text); then

  read -r AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN <<< "$CREDS"

  export AWS_ACCESS_KEY_ID
  export AWS_SECRET_ACCESS_KEY
  export AWS_SESSION_TOKEN

  unset CREDS

  echo "Temporary credentials activated"
else
  echo "AssumeRole failed"
fi
```

### 🔹 Step 3 — Verify the new identity

```bash
aws sts get-caller-identity
```

### 📋 Observed result

```text
arn:aws:sts::<ACCOUNT_ID>:assumed-role/
aws30-s3-read-role/s3-practical
```

### 🔹 Credential switching architecture

```text
Parent Bash Shell
AccountFullAccessRole
        |
        | bash
        v
Child Bash Shell
        |
        | STS AssumeRole
        v
Temporary Environment Variables
        |
        v
aws30-s3-read-role
        |
        | exit
        v
Original Parent Shell
AccountFullAccessRole
```

### 🔹 Why use a child shell?

- Protects the original terminal environment.
- Avoids permanently changing AWS CLI configuration.
- Allows easy restoration of the original identity.
- Does not require storing credentials in a file.

### 🔹 Security precautions

- Never publish temporary credentials.
- Never commit SecretAccessKey or SessionToken to GitHub.
- Do not print credential environment variables.
- Avoid storing credentials in plaintext files.
- Verify the current identity before performing operations.


[↑ Back to contents](#contents)

---

<a id="section-15"></a>

## 15. Practical 13 — Test Unauthorized AWS Operations

**Lab status:** 🟢 Completed

### 🎯 Objective

Verify that the restricted IAM role cannot access services outside its permitted scope.

### 🔹 Commands

```bash
aws ec2 describe-instances

aws iam list-users

aws s3 ls
```

### 🔹 Results

| **Operation**      | **Required permission** | **Reported result** |
| ------------------ | ----------------------- | ------------------- |
| View EC2 instances | ec2:DescribeInstances   | Denied              |
| List IAM users     | iam:ListUsers           | Denied              |
| List S3 buckets    | s3:ListAllMyBuckets     | Denied              |

The three errors were reported during the practical, although their exact error messages were not retained.

### 🔹 Permission architecture

```text
Restricted IAM Role
         |
         +--> EC2
         |     DENIED
         |
         +--> IAM
         |     DENIED
         |
         +--> List S3 Buckets
         |     DENIED
         |
         +--> Authorized S3 Object
               ALLOWED BY POLICY
```

### 💡 Learning outcome

The restricted role does not inherit the administrator permissions of the identity that assumed it.

AccessDenied is an expected successful outcome when testing unauthorized operations.


[↑ Back to contents](#contents)

---

<a id="section-16"></a>

## 16. Practical 14 — Create an Actual S3 Test Environment

**Lab status:** 🟢 Completed

### 🎯 Objective

Create a real S3 bucket and sample objects to verify that IAM permissions are enforced during actual AWS operations.

### 🔹 Step 1 — Restore the administrator identity

```bash
exit

aws sts get-caller-identity
```

Verify that the original administrator role is active.

### 🔹 Step 2 — Check region and existing buckets

```bash
aws configure get region

aws s3 ls
```

The configured region was:

```text
ap-southeast-2
```

No existing buckets were listed before creating the lab bucket.

### 🔹 Step 3 — Create a unique S3 bucket

```bash
BUCKET="aws30-iam-lab-$(date +%s)"

aws s3api create-bucket \
  --bucket "$BUCKET" \
  --region ap-southeast-2 \
  --create-bucket-configuration LocationConstraint=ap-southeast-2
```

If the generated name is already taken, generate a different unique name.

### 🔹 Step 4 — Create sample files

```bash
echo "This is an authorized company report." > report.txt

echo "This is confidential employee information." > employee.txt
```

### 🔹 Step 5 — Upload sample files

```bash
aws s3 cp report.txt "s3://$BUCKET/reports/report.txt"

aws s3 cp employee.txt "s3://$BUCKET/private/employee.txt"
```

### 🔹 Step 6 — Verify uploaded objects

```bash
aws s3 ls "s3://$BUCKET/" --recursive
```

### 📋 Observed result

| **Object**           | **Size** |
| -------------------- | -------- |
| reports/report.txt   | 38 bytes |
| private/employee.txt | 43 bytes |
| Total                | 81 bytes |

### 🔹 S3 architecture

```text
Administrator Identity
         |
         | Upload Objects
         v
     Amazon S3
         |
         +--> reports/
         |      |
         |      +--> report.txt
         |           38 bytes
         |
         +--> private/
                |
                +--> employee.txt
                     43 bytes
```

### 💡 Learning outcome

A real cloud environment allows us to verify whether simulated permissions are enforced by AWS services.

Only dummy information was used, and no public access was enabled during the lab.


[↑ Back to contents](#contents)

---

<a id="section-17"></a>

## 17. Practical 15 — IAM Policy Versioning

**Lab status:** 🟢 Completed

### 🎯 Objective

Update the existing IAM policy to reference the actual S3 bucket without deleting and recreating the policy.

### 🔹 Problem

The original policy referenced a hypothetical bucket.

```text
arn:aws:s3:::example-learning-bucket/reports/*
```

The newly created bucket has a different name.

Therefore, the existing permission policy must be updated.

### 🔹 Policy versioning architecture

```text
aws30-s3-read-role
         |
         v
aws30-s3-read-policy
         |
    +----+----+
    |         |
Version 1   Version 2
    |         |
Example     Actual
Bucket      Bucket
    |         |
Inactive    Default
```

### 🔹 Step 1 — Create the updated policy

File: `s3-actual-read-policy.json`

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowReportsReadOnly",
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::<ACTUAL_BUCKET_NAME>/reports/*"
        }
    ]
}
```

Replace the bucket name with the actual bucket created in the previous step.

### 🔹 Step 2 — Create and activate a new policy version

```bash
aws iam create-policy-version \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/aws30-s3-read-policy \
  --policy-document file://s3-actual-read-policy.json \
  --set-as-default
```

### 🔹 Step 3 — Verify policy versions

```bash
aws iam list-policy-versions \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/aws30-s3-read-policy
```

### 📋 Observed result

| **Version** | **Default** | **Description**              |
| ----------- | ----------- | ---------------------------- |
| v1          | False       | Original hypothetical bucket |
| v2          | True        | Actual S3 bucket             |

### 🔹 Important concepts

- Customer-managed IAM policies support up to five versions.
- Only the default version is used for permission evaluation.
- Existing policy attachments automatically use the new default version.
- Older versions can be retained for rollback.
- IAM updates may require a short propagation period.

### 💡 Learning outcome

Policy versioning enables controlled permission updates without recreating IAM roles or policy attachments.


[↑ Back to contents](#contents)

---

<a id="section-18"></a>

## 18. Practical 16 — Live S3 Permission Enforcement

**Lab status:** 🟢 Completed

### 🎯 Objective

Verify that the restricted IAM role can perform only the operations explicitly granted by its permission policy.

### 🔹 Step 1 — Assume the restricted role again

Repeat the temporary credential activation process from Practical 12.

Verify the active identity:

```bash
aws sts get-caller-identity \
  --query Arn \
  --output text
```

Ensure that the ARN contains:

```text
assumed-role/aws30-s3-read-role/
```

Set the actual bucket name again inside the child shell.

### 🔹 Test 1 — Download authorized report

```bash
aws s3 cp \
  "s3://$BUCKET/reports/report.txt" \
  downloaded-report.txt
```

Verify the contents:

```bash
cat downloaded-report.txt
```

Actual result:

```text
This is an authorized company report.
```

Status: SUCCESS — Access allowed.

### 🔹 Test 2 — Download unauthorized employee file

```bash
aws s3 cp \
  "s3://$BUCKET/private/employee.txt" \
  downloaded-employee.txt
```

Actual result:

```text
403 Forbidden
HeadObject operation
```

Status: SUCCESS — Unauthorized access denied.

The AWS CLI can perform a HeadObject request before downloading an object. This request also requires appropriate object-read authorization.

### 🔹 Test 3 — Upload unauthorized object

```bash
aws s3 cp report.txt \
  "s3://$BUCKET/reports/unauthorized-upload.txt"
```

Actual result:

```text
AccessDenied

No identity-based policy allows
the s3:PutObject action.
```

Status: SUCCESS — Upload denied.

### 🔹 Test 4 — List bucket objects

```bash
aws s3 ls "s3://$BUCKET/"
```

Actual result:

```text
AccessDenied

No identity-based policy allows
the s3:ListBucket action.
```

Status: SUCCESS — Listing denied.

### 🔹 Test 5 — Delete an object

```bash
aws s3api delete-object \
  --bucket "$BUCKET" \
  --key reports/nonexistent-test.txt
```

Actual result:

```text
AccessDenied

No identity-based policy allows
the s3:DeleteObject action.
```

Status: SUCCESS — Deletion denied.

A nonexistent test object was deliberately selected to avoid accidentally deleting the authorized report.

### 🔹 Final live test results

| **Test**               | **Expected** | **Actual**    | **Status** |
| ---------------------- | ------------ | ------------- | ---------- |
| Read authorized report | Allow        | Allowed       | PASS       |
| Read private file      | Deny         | 403 Forbidden | PASS       |
| Upload object          | Deny         | AccessDenied  | PASS       |
| List objects           | Deny         | AccessDenied  | PASS       |
| Delete object          | Deny         | AccessDenied  | PASS       |

**Total tests passed: 5/5**


[↑ Back to contents](#contents)

---

<a id="section-19"></a>

## 19. Final Implemented Architecture

**Lab status:** 🟢 Completed

```mermaid
flowchart TD
 A[Ubuntu / AWS CLI] --> B[AccountFullAccessRole: AdministratorAccess subject to SCP]
 B -->|sts:AssumeRole| C[STS: temporary credentials, 1 hour]
 C --> D[aws30-s3-read-role]
 D --> E[aws30-s3-read-policy v2: GetObject reports/*]
 E --> F[Amazon S3 test bucket]
 F --> G[reports/report.txt: Read allowed]
 F --> H[private/employee.txt: Read denied]
 F --> I[Upload, list and delete denied]
 classDef allow fill:#237a45,color:#fff
 classDef deny fill:#a61b29,color:#fff
 class G allow
 class H,I deny
```

### 🔹 Complete request execution flow

```text
Developer Request
       |
       v
AWS CLI Signs API Request
       |
       v
AWS Authenticates STS Credentials
       |
       v
Identify Assumed IAM Role
       |
       v
Evaluate Applicable Policies
       |
       v
Check Action and Resource
       |
       v
Final Authorization Decision
       |
   +---+---+
   |       |
 ALLOW    DENY
   |       |
Perform   Return
Request   AccessDenied
```


[↑ Back to contents](#contents)

---

<a id="section-20"></a>

## 20. Practical 17 — Resource Cleanup

**Lab status:** 🟢 Completed

> [!CAUTION]
> Before running deletion commands, verify the account, active identity and exact lab bucket name. Replace placeholders before executing commands.

### 🎯 Objective

Remove all temporary AWS resources created during the lab to prevent unnecessary charges and unused permissions.

### 🔹 Cleanup workflow

```mermaid
flowchart TD
 A[Exit restricted shell] --> B[Verify administrator identity]
 B --> C[Delete sample objects and bucket]
 C --> D[Detach policy and delete custom role]
 D --> E[Delete non-default policy version]
 E --> F[Delete customer-managed policy]
 F --> G[Verify resources removed]
```

### 🔹 Step 1 — Restore administrator identity

```bash
exit

aws sts get-caller-identity
```

### 🔹 Step 2 — Delete S3 objects and bucket

Ensure the bucket variable refers only to the bucket created for this lab.

```bash
aws s3 rm "s3://$BUCKET/reports/report.txt"

aws s3 rm "s3://$BUCKET/private/employee.txt"

aws s3 rb "s3://$BUCKET"
```

### 🔹 Step 3 — Detach IAM policy

```bash
aws iam detach-role-policy \
  --role-name aws30-s3-read-role \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/aws30-s3-read-policy
```

### 🔹 Step 4 — Delete IAM role

```bash
aws iam delete-role \
  --role-name aws30-s3-read-role
```

### 🔹 Step 5 — Delete non-default policy version

```bash
aws iam delete-policy-version \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/aws30-s3-read-policy \
  --version-id v1
```

### 🔹 Step 6 — Delete IAM policy

```bash
aws iam delete-policy \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/aws30-s3-read-policy
```

### 🔹 Step 7 — Verify cleanup

```bash
aws s3 ls
```

Actual result: Empty output.

```bash
aws iam list-roles \
  --query "Roles[?RoleName=='aws30-s3-read-role'].RoleName"
```

Actual result:

```json
[]
```

```bash
aws iam list-policies \
  --scope Local \
  --query "Policies[?PolicyName=='aws30-s3-read-policy'].PolicyName"
```

Actual result:

```json
[]
```

### 🔹 Final cleanup status

| **Resource**                | **Status** |
| --------------------------- | ---------- |
| S3 sample objects           | Deleted    |
| S3 test bucket              | Deleted    |
| IAM role                    | Deleted    |
| Customer-managed policy     | Deleted    |
| IAM policy versions         | Deleted    |
| Restricted terminal session | Exited     |
| Administrator session       | Restored   |
| Local policy files          | Retained   |

All resources created specifically for this lab were removed.


[↑ Back to contents](#contents)

---

<a id="section-21"></a>

## 21. Errors Encountered and Troubleshooting

| **Error or observation**                               | **Cause or interpretation**                                              | **Solution**                                   |
| ------------------------------------------------------ | ------------------------------------------------------------------------ | ---------------------------------------------- |
| IAM CreateGroup AccessDenied                           | Explicit deny in SCP                                                     | Adapted lab to use IAM roles                   |
| Simulator InvalidInput                                 | Initial policy input format failed                                       | Passed JSON content using command substitution |
| Unexpected aggregate simulator result                  | Multiple-resource evaluation did not produce expected individual results | Tested each resource separately                |
| MissingContextValues                                   | Required condition context not supplied                                  | Supplied s3:prefix or aws:SourceIp             |
| EC2 UnauthorizedOperation                              | Expected missing EC2 permission                                          | Confirmed restricted access behavior           |
| S3 HeadObject 403                                      | Unauthorized object access                                               | Retained intended least-privilege restriction  |
| PutObject AccessDenied                                 | Missing upload permission                                                | Expected behavior                              |
| ListBucket AccessDenied                                | Missing bucket-listing permission                                        | Expected behavior                              |
| DeleteObject AccessDenied                              | Missing deletion permission                                              | Expected behavior                              |
| MaxSessionDuration displayed None during role creation | Creation response did not contain the queried value                      | Later verified successful one-hour STS session |

### 🔹 General AccessDenied troubleshooting workflow

```mermaid
flowchart TD
 A[AccessDenied] --> B[Verify current identity]
 B --> C[Identify action and resource ARN]
 C --> D[Check identity and resource policies]
 D --> E[Check conditions and explicit deny]
 E --> F[Check SCP, boundary and session policy]
 F --> G[Simulate where suitable]
 G --> H[Apply minimum correction]
 H --> I[Retest]
```

Never solve every permission error by blindly attaching AdministratorAccess.


[↑ Back to contents](#contents)

---

<a id="section-22"></a>

## 22. Important AWS CLI Commands — Quick Revision

| **Command**                             | **Purpose**                       |
| --------------------------------------- | --------------------------------- |
| aws sts get-caller-identity             | Verify current AWS identity       |
| aws iam list-users                      | List IAM users                    |
| aws iam list-groups                     | List IAM groups                   |
| aws iam list-roles                      | List IAM roles                    |
| aws iam get-role                        | Inspect IAM role                  |
| aws iam list-attached-role-policies     | View role policy attachments      |
| aws organizations describe-organization | Inspect organization information  |
| aws iam create-policy                   | Create customer-managed policy    |
| aws iam simulate-custom-policy          | Simulate IAM permissions          |
| aws iam create-role                     | Create IAM role                   |
| aws iam attach-role-policy              | Attach permission policy          |
| aws sts assume-role                     | Obtain temporary role credentials |
| aws iam create-policy-version           | Update managed policy             |
| aws iam list-policy-versions            | Inspect policy versions           |
| aws s3api create-bucket                 | Create S3 bucket                  |
| aws s3 cp                               | Upload or download objects        |
| aws s3 ls                               | List buckets or objects           |
| aws s3 rm                               | Delete objects                    |
| aws s3 rb                               | Delete empty bucket               |
| aws iam detach-role-policy              | Detach managed policy             |
| aws iam delete-role                     | Delete IAM role                   |
| aws iam delete-policy-version           | Delete non-default policy version |
| aws iam delete-policy                   | Delete managed policy             |


[↑ Back to contents](#contents)

---

<a id="section-23"></a>

## 23. Practical Files Created

```text
IAM Practical Files
|
+-- s3-read-policy.json
|
+-- s3-conditional-policy.json
|
+-- s3-ip-policy.json
|
+-- s3-deny-policy.json
|
+-- s3-role-trust-policy.json
|
+-- s3-actual-read-policy.json
|
+-- report.txt
|
+-- employee.txt
|
+-- downloaded-report.txt
```

### 🔹 Policy file purposes

| **File**                   | **Purpose**                                |
| -------------------------- | ------------------------------------------ |
| s3-read-policy.json        | Original least-privilege permission policy |
| s3-conditional-policy.json | Prefix-based conditions                    |
| s3-ip-policy.json          | Source IP-based conditions                 |
| s3-deny-policy.json        | Explicit deny demonstration                |
| s3-role-trust-policy.json  | Defines trusted IAM role                   |
| s3-actual-read-policy.json | Updated policy for actual S3 bucket        |

Account-specific identifiers should be replaced with placeholders before publishing these files.


[↑ Back to contents](#contents)

---

<a id="section-24"></a>

## 24. Cost and Security Considerations

| **Resource**            | **Usage**                |
| ----------------------- | ------------------------ |
| IAM roles               | No additional IAM charge |
| IAM policies            | No additional IAM charge |
| AWS STS                 | No additional STS charge |
| S3 storage              | 81 bytes during lab      |
| S3 requests             | Small number of requests |
| EC2 instances           | None created             |
| Permanent access keys   | None created             |
| Remaining lab resources | None                     |

Actual AWS billing was not checked. S3 requests and storage may consume credits or incur negligible charges.

### 🔹 Security practices followed

- Used temporary STS credentials.
- Applied least-privilege permissions.
- Did not create permanent access keys.
- Did not modify organization restrictions.
- Did not modify existing managed IAM roles.
- Used dummy data.
- Tested both authorized and unauthorized operations.
- Cleaned up temporary cloud resources.
- Retained only local learning files.


[↑ Back to contents](#contents)

---

<a id="section-25"></a>

## 25. Practical Completion Checklist

### 🔹 Completed practicals

- [x] AWS CLI authentication verification
- [x] Explore IAM users, groups and roles
- [x] Inspect AdministratorAccess
- [x] Inspect IAM role configuration
- [x] Diagnose SCP restrictions
- [x] Create customer-managed IAM policy
- [x] Implement least-privilege permissions
- [x] IAM Policy Simulator
- [x] Action-based permissions
- [x] Resource-based permissions
- [x] GetObject vs ListBucket
- [x] Prefix-based policy condition simulation
- [x] Missing condition context simulation
- [x] IP-based policy condition simulation
- [x] Implicit deny
- [x] Explicit deny
- [x] Create restricted IAM role
- [x] Configure trust policy
- [x] Attach permission policy
- [x] STS AssumeRole using CLI
- [x] Generate temporary credentials
- [x] Activate temporary credentials
- [x] Switch between IAM identities
- [x] Test unauthorized AWS operations
- [x] Create actual S3 bucket
- [x] Upload sample objects
- [x] IAM policy versioning
- [x] Live authorized S3 download
- [x] Live unauthorized S3 download
- [x] Live unauthorized S3 upload
- [x] Live unauthorized S3 listing
- [x] Live unauthorized S3 deletion
- [x] Restore administrator session
- [x] Delete AWS lab resources
- [x] Verify resource cleanup

### 🔹 Remaining advanced practicals

- [ ] Actual IP-restricted S3 testing across different networks
- [ ] Create EC2 service role
- [ ] Create and use EC2 instance profile
- [ ] Permission boundary testing
- [ ] IAM Access Analyzer
- [ ] Generate and inspect credential report
- [ ] Cross-account role assumption, if a suitable second account is available
- [ ] Publish GitHub documentation

### 🔹 Account-specific limitations

Conventional IAM group creation was blocked by the organization's SCP. No IAM user was created during the adapted lab.

The least-privilege access-control objective was achieved using a restricted IAM role instead.

Prefix-based and IP-based conditional policies were tested through simulation, not deployed to the live role.


[↑ Back to contents](#contents)

---

<a id="section-26"></a>

## 26. Final Learning Outcome

After completing this practical, I implemented a working AWS IAM least-privilege access-control system using customer-managed policies, IAM roles and AWS STS temporary credentials.

I successfully verified that a restricted IAM role could download an authorized S3 object while being prevented from accessing private objects, uploading files, listing bucket contents and deleting objects.

I also gained practical experience in troubleshooting AWS AccessDenied errors, understanding SCP restrictions, simulating IAM permissions, updating policies through versioning and securely cleaning up cloud resources.

### 🔹 Final practical results

| **Metric**                              | **Result** |
| --------------------------------------- | ---------- |
| Live S3 permission tests                | 5/5 passed |
| IAM policy versions created             | 2          |
| Permanent access keys created           | 0          |
| EC2 instances created                   | 0          |
| Remaining lab cloud resources           | 0          |
| Core IAM least-privilege implementation | Completed  |

**Status: Core IAM practical successfully completed. Advanced IAM practicals remain pending.**

[↑ Back to contents](#contents)
