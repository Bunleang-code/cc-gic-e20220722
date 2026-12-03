# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

- **Student name:** LO BUNLEANG
- **Student ID:** e20220722
- **Learner Lab user name:** user5624074=LO_BUNLEANG
- **Bucket name:** clab-datastore-e20220722
- **Date completed:** December 3, 2026

---

## 1. Bucket

Created an Amazon S3 bucket named `clab-datastore-e20220722` in the US East (N. Virginia) region (`us-east-1`).

![Bucket list](images/01-bucket.png)

## 2. Object ownership

Configured Object Ownership as **Bucket owner preferred** with ACLs enabled.

![Object Ownership](images/02-object-ownership.png)

## 3. Public access policy

Configured a bucket policy to allow public read access only to objects inside the `public/` folder.

![Bucket policy](images/03a-bucket-policy.png)

### Public object

![Public object loaded in the browser](images/03b-public-object.png)

### Private object

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json).

The following line limits public access to the `public/` folder:

```json
"Resource": "arn:aws:s3:::clab-datastore-e20220722/public/*"
```

The `public/*` suffix restricts public read permission to objects inside the `public/` prefix. Objects outside this prefix are not granted public access by this policy.

## 4. Versioning

Enabled bucket versioning to preserve previous versions of objects when they are modified or overwritten.

![Versioning enabled](images/04-versioning.png)

## 5. Lifecycle rule

Created and enabled the following lifecycle rule:

| Configuration | Value |
|---|---|
| Rule name | transition-old-versions |
| Status | Enabled |
| Scope | Entire bucket |
| Action | Transition noncurrent versions |
| Storage class | S3 Standard-IA |
| Transition period | 30 days |
| Expiration | None |

![Lifecycle rule](images/05-lifecycle.png)

---

## Questions

### 1. You turned off parts of Block Public Access for this bucket. Why was that needed, and why is it still safe for the objects outside public/?

It was necessary to allow public read access through the bucket policy. Objects outside `public/` remain private because the policy grants `s3:GetObject` permission only to objects under `public/*`, provided no other policy or ACL grants public access.

### 2. What is a noncurrent version? Give an example from your own test.

A noncurrent version is a previous version of an object that is no longer the latest version.

For example, uploading an updated `public/index.html` after enabling versioning makes the original file a noncurrent version while the updated file becomes the current version.

### 3. Why move noncurrent versions to S3 Standard-IA instead of deleting them?

S3 Standard-IA provides lower storage costs for infrequently accessed objects while preserving previous versions for recovery, backup, and auditing.

## Problems and how I solved them

Initially, the AWS Management Console displayed an IAM permission error when accessing the lifecycle configuration. Later, I successfully created the lifecycle rule and verified that it was enabled with a 30-day transition period.

## AI note

I used ChatGPT to help configure the bucket policy and lifecycle rule. I verified the lifecycle configuration in the AWS Management Console by checking the rule status, scope, storage class, and transition period.

## Clean up

- [x] All object versions deleted and the bucket deleted.
