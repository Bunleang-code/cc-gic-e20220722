# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** LO BUNLEANG
- **Student ID:** e20220722
- **Learner Lab user name:** voclabs/user5624074=LO_BUNLEANG
- **Bucket name:** my-bucket-065311518014
- **Date completed:** 16 December 2026

---

## Files sorted by type



**Which files did you upload, and which folders did the function create?**

I uploaded a JPEG image to the S3 bucket. The Lambda function detected the `.jpeg` extension, automatically created the `jpeg/` prefix, copied the file into it, and deleted the original object from the bucket root.
![Uploaded file moved into its type folder](images/01-s3-organized.png)

## CloudWatch logs



The Lambda function executed successfully and generated the following output in Amazon CloudWatch Logs:

`We have 1 jpeg file(s).`
![CloudWatch log events](images/02-cloudwatch-logs.png)

The execution duration was 475.19 ms, and the maximum memory used was 93 MB out of 128 MB.

## Function code

My function code is in [lambda_function.py](lambda_function.py).
---

## Questions

### 1. Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.

1. The user uploads a file to Amazon S3.
2. Amazon S3 generates a PUT event.
3. The configured S3 trigger invokes AWS Lambda.
4. AWS Lambda uses the IAM execution role (`LabRole`) to access the S3 bucket.
5. The Python function extracts the file extension.
6. The function copies the file into its corresponding type folder and deletes the original object.
7. The function counts the files in each folder.
8. The function prints the results, which are recorded in Amazon CloudWatch Logs.

### 2. Why was the trigger limited to PUT events? What would happen with All object create events?

The trigger was limited to PUT events to prevent recursive invocation.

The Lambda function copies objects within the same S3 bucket. If all object creation events were enabled, the copy operation would trigger the Lambda function again, potentially causing repeated executions, errors, retries, and unnecessary costs.

Using only PUT events ensures that normal uploads trigger the function, but its copy operations do not.

### 3. The function uses LabRole. Which two permissions does this role need for the function to work?

- **Amazon S3 access:** Permission to read, copy, delete, and list objects in the bucket.
- **Amazon CloudWatch Logs access:** Permission to create log groups and streams and write log events.

### 4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

AWS Lambda manages the underlying servers and executes the function automatically when an event occurs.

Users pay for the number of function requests and the compute duration based on the allocated memory. There is no need to provision or maintain a server.

## Problems and how I solved them

When creating the Lambda function, I encountered an `iam:CreateRole` permission error because AWS Academy Learner Lab does not allow me to create a new IAM role.

I solved the problem by enabling the custom execution role option and selecting the existing `LabRole`. After that, the Lambda function was created successfully.

## AI note

ChatGPT suggested using the existing `LabRole` instead of creating a new IAM role. I verified this suggestion by successfully creating the Lambda function, uploading a JPEG file, and checking the execution results in CloudWatch Logs.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
