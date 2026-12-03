# Cloud Lab 3 Submission — AWS Storage Options

- **Student name:** Lo Bunleang
- **Student ID:** e20220722
- **Learner Lab user name:** voclabs/user5624074=LO_BUNLEANG
- **Date completed:** 03 December 2026

---

This lab compared three ways to store data on AWS. I hosted a static website on S3, moved an EBS volume between two EC2 instances to check that its file persisted, and used EFS to share a file between two running instances.

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](Images/01-s3-bucket-list.png)

### Uploaded files

![Objects in the bucket](Images/02-s3-objects.png)

### Static website

![Static website in the browser](Images/03-s3-website.png)

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](Images/04-ebs-volumes.png)

### Attached volume (`lsblk`)

![Block devices on instance-1, including the attached EBS volume](Images/05-ebs-lsblk.png)

**Which device name did your volume get (`xvdf`, `nvme1n1`, ...)?**

The Backup Volume appeared as `/dev/nvme1n1` on the Ubuntu EC2 instance.

### File read on instance-2

![testfile.txt on instance-2](Images/06-ebs-second-instance.png)

---

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](Images/07-efs-file-system.png)

### File created on instance-1

![Writing the file on instance-1](Images/08-efs-write.png)

### File listed on instance-3

![Directory listing on instance-3 showing the file created on instance-1](Images/09-efs-read.png)

---

## Questions

### 1. After you turned on static website hosting, the endpoint first answered 403 Forbidden. Why, and what changed after you added the bucket policy?

Enabling static website hosting does not automatically grant public access to S3 objects. The 403 Forbidden error occurs when visitors do not have permission to read the objects.

The bucket policy granted public `s3:GetObject` permission, allowing visitors to access the HTML files through the website endpoint.

### 2. `testfile.txt` was still there after you moved Backup Volume to `instance-2`. What would have happened to a file saved on `instance-1`'s root volume after terminating `instance-1`?

With the default `DeleteOnTermination` setting enabled for the root volume, terminating `instance-1` would delete that volume and the file saved on it.

However, the Backup Volume is a separate EBS volume that can be detached and attached to another instance without losing its stored data.

### 3. Why did you run `mkfs` on `instance-1` but not on `instance-2`?

The Backup Volume was initially empty, so `mkfs` was required to create an ext4 filesystem before mounting it.

On instance-2, the volume already contained a filesystem and data. Running `mkfs` again would erase the existing filesystem and stored files.

### 4. Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?

Amazon EFS is a shared network filesystem that allows multiple EC2 instances to access the same files simultaneously using NFS.

The gp3 EBS volume used in this lab supports attachment to only one instance at a time.

EFS mount targets provide network access to the filesystem within the VPC. Having mount targets in the Availability Zones of both instances allows them to connect through their local mount targets. Instances do not strictly need to be in the exact same subnets if network connectivity and security rules permit access.

### 5. For each need, choose S3, EBS or EFS and give one reason.

| Requirement | AWS service | Reason |
|---|---|---|
| A website's images | Amazon S3 | Provides scalable object storage suitable for static website content. |
| The disk of a database server | Amazon EBS | Provides persistent, low-latency block storage for EC2 instances. |
| A folder shared by several web servers | Amazon EFS | Allows multiple EC2 instances to access a shared filesystem simultaneously. |

---

## Problems and how I solved them

### Problem 1 — S3 website returned 404 Not Found

The HTML files were uploaded inside the `aws-lab3/` folder instead of directly into the S3 bucket.

**Solution:** I uploaded `index.html` and `error.html` directly into the bucket root. After refreshing the website endpoint, the website loaded successfully.

### Problem 2 — EC2 instance launch failed

The instance launch failed because the security group `ec2instances-sg` already existed.

**Solution:** I selected the existing security group instead of creating a new one and launched the instance again.

### Problem 3 — Attach volume option was disabled

The Backup Volume was still in the Creating state.

**Solution:** I waited until the volume became Available, then attached it to instance-1 successfully.

---

## AI note

I used ChatGPT to help prepare this README and troubleshoot the S3 website error. It suggested checking whether the HTML files were stored directly in the bucket root.

I verified this by checking the S3 Objects tab, correcting the file locations, and refreshing the website endpoint. The website loaded successfully.

---

## Clean up

- [x] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] S3 bucket emptied and deleted.
