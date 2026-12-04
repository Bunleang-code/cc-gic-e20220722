# Midterm Practical Exam — Variant 7 (Golden AMI Web Fleet with Target-Tracking Scaling)

- **Student name:** LO BUNLEANG
- **Student ID:** e20220722
- **Learner Lab user name:** voclabs/user5624074-LO_BUNLEANG
- **Date completed:** 04-12-2026

## 1. Custom VPC & Routing
![scale-vpc subnets and public route table](images/01-scale-vpc-routing.png)

## 2. Golden AMI
![alt text](images/02-golden-ami-available.png)
## 3. Launch Template
![alt text](images/03-security-groups.png)

## 4. Security Group Chaining
![app-sg allows HTTP from lb-sg only](images/04-app-sg-chained.png)

## 5. Target-Tracking Policy
![cpu50-policy on golden-asg](images/05-cpu50-policy.png)

## 6. Load Test & Scale-Out
![CPU load and AlarmHigh in alarm](images/06-load-alarm-firing.png)

![alt text](images/07-scale-out-activity.png)

## 7. Page Through the Load Balancer
![Golden AMI page through golden-alb](images/08-alb-golden-page.png)

## 8. README Question
**Started but not enabled — what happens at scale-out, and why (1–3 sentences):**
If httpd had been started but not enabled on ami-builder, Apache would not start automatically when new EC2 instances were launched during scale-out. As a result, the new instances would fail the load balancer's HTTP health checks and would not receive traffic. This is because systemctl start starts the service immediately, while systemctl enable configures it to start automatically at boot.

## Clean-Up Confirmation
- [x] `golden-asg`, `golden-lt`, `golden-alb`, `golden-tg`, AMI `golden-web-v1` (deregistered) and its snapshot, `app-sg`, `lb-sg`, `scale-igw`, and `scale-vpc` deleted.