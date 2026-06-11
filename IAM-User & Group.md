Here is a hands-on AWS IAM practice lab that covers **Users, Groups, Permissions, and JSON Policy Updates**.

# Lab Objective

Learn how to:

1. Create IAM Users
2. Create IAM Groups
3. Assign permissions through Groups
4. Create custom JSON policies
5. Attach policies to Users and Groups
6. Test permissions
7. Update JSON policies

---

# Scenario

Your company has three employees:

| User  | Role              |
| ----- | ----------------- |
| john  | S3 Administrator  |
| alice | EC2 Operator      |
| david | Read-Only Auditor |

Instead of assigning permissions directly to users, you will use IAM Groups.

---

# Task 1: Create IAM Users

Navigate to:

**AWS Console → IAM → Users → Create User**

Create:

* john
* alice
* david

Enable:

* AWS Management Console Access
* Auto-generated password

---

# Task 2: Create IAM Groups

Navigate to:

**IAM → User Groups → Create Group**

Create:

### Group 1

Name:

```text
S3Admins
```

### Group 2

```text
EC2Operators
```

### Group 3

```text
Auditors
```

---

# Task 3: Add Users to Groups

| User  | Group        |
| ----- | ------------ |
| john  | S3Admins     |
| alice | EC2Operators |
| david | Auditors     |

---

# Task 4: Attach AWS Managed Policies

### S3Admins

Attach:

AmazonS3FullAccess

---

### EC2Operators

Attach:

AmazonEC2FullAccess

---

### Auditors

Attach:

ReadOnlyAccess

---

# Task 5: Verify Access

Login as each user.

### john

Should be able to:

✅ Create S3 buckets

✅ Upload objects

---

### alice

Should be able to:

✅ Launch EC2

✅ Stop/Start EC2

---

### david

Should be able to:

✅ View resources

❌ Cannot create resources

---

# Task 6: Create Custom JSON Policy

Create a policy allowing access to only one S3 bucket.

Navigate:

**IAM → Policies → Create Policy → JSON**

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BucketAccess",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::company-data-bucket"
    },
    {
      "Sid": "ObjectAccess",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::company-data-bucket/*"
    }
  ]
}
```

Save policy as:

```text
CompanyBucketAccess
```

Attach it to the **S3Admins** group.

---

# Task 7: Update JSON Policy

Now management wants users to delete objects as well.

Edit the policy.

Original:

```json
"Action": [
    "s3:GetObject",
    "s3:PutObject"
]
```

Updated:

```json
"Action": [
    "s3:GetObject",
    "s3:PutObject",
    "s3:DeleteObject"
]
```

Save a new policy version.

---

# Task 8: Restrict EC2 to Start/Stop Only

Create a custom policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances",
        "ec2:DescribeInstances"
      ],
      "Resource": "*"
    }
  ]
}
```

Policy Name:

```text
EC2StartStopOnly
```

Attach to:

```text
EC2Operators
```

Remove:

```text
AmazonEC2FullAccess
```

Test with user alice.

Expected:

✅ Start EC2

✅ Stop EC2

❌ Launch EC2

❌ Terminate EC2

---

# Task 9: Explicit Deny Example

Even if a user has S3 Full Access, Deny always wins.

Policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyBucketDeletion",
      "Effect": "Deny",
      "Action": "s3:DeleteBucket",
      "Resource": "*"
    }
  ]
}
```

Attach to:

```text
S3Admins
```

Result:

❌ Cannot delete buckets

Even with S3 Full Access.

---

# Task 10: IAM Policy Simulator

Navigate:

**IAM → Policy Simulator**

Test:

* s3:GetObject
* s3:DeleteBucket
* ec2:StartInstances
* ec2:RunInstances

Verify whether actions are:

* Allowed
* Denied
* Explicitly Denied

---

# Interview Questions

### Q1: Difference between User and Group?

**User:** Individual identity.

**Group:** Collection of users with common permissions.

---

### Q2: Which is better?

Assign permissions to:

* User ❌
* Group ✅

---

### Q3: What is an IAM Policy?

A JSON document that defines permissions.

---

### Q4: What are the main policy elements?

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "*"
}
```

* Effect
* Action
* Resource

---

### Q5: Which takes precedence?

```text
Explicit Deny > Allow
```

This lab covers about 80–90% of the IAM user, group, and JSON policy tasks commonly asked in AWS Administrator, Cloud Support, and DevOps interviews.
