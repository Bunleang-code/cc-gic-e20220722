# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** YOUR_NAME
- **Student ID:** e20220722
- **Learner Lab user name:** YOUR_LAB_USERNAME
- **Date completed:** 30 November 2026

## 1. Security Group Rules

Rules for `aws-database-options-security-group`. Inbound traffic is allowed on SSH port 22 and custom TCP ports 8000 and 5173.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

Public access settings and bucket policy for `clab-imagestore-e20220722`, which stores uploaded media.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

The `aws-dbo-sql` instance status and endpoint.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster status and its writer and reader endpoints.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table status and its String partition key, `post_id`.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

Application startup in the EC2 terminal.

![Application started in the terminal](images/07-app-start.png)

The application opened in the browser at `http://<Public_IP_of_EC2>:5173`.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

A collage of the EC2 instance, security group, RDS instance, Aurora cluster, DynamoDB table, and S3 bucket.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The application reached the home page after login. The sample post did not appear after submission.

![Application home page after login](images/10-signup-post.png)

## Errors and troubleshooting

The Create Post form closed after submission, but the post did not appear on the home page. The cause remained unresolved during testing.

## Questions

1. **Which instance answers the Aurora reader endpoint when there are no Aurora Replicas, and why does login still work?**  
   The primary writer instance serves the reader endpoint. It handles both writes and reads, so signup can insert the user and login can look up that same record.

2. **What do `user_post` and `posts` store, and how does `/get_posts` join them?**  
   The RDS `user_post` table maps each post ID to its author's username. DynamoDB stores the title, content, and optional media URL under that post ID. The application reads the mappings from RDS, fetches the corresponding DynamoDB items by `post_id`, and combines the results.

3. **What happens if a user posts twice in the same second or at the same time on different days?**  
   The username and `%H:%M:%S` produce the same ID in both cases because the ID omits the date. The duplicate primary key causes the second RDS insert to fail before the application writes to DynamoDB.

4. **Why does the lab store post content in DynamoDB?**  
   DynamoDB lets each post have flexible attributes, such as an optional media URL. RDS holds the structured association between each post ID and its author.

5. **What is one risk of storing plaintext passwords and one risk of public S3 reads?**  
   Anyone who gains access to the user table can read the original passwords. Anyone with a public object's URL can access the uploaded content without signing in.

## Clean up

- [x] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [x] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [x] S3 bucket emptied and deleted.
- [x] DynamoDB table `posts` deleted.
