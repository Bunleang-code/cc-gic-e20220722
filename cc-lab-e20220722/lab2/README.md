# Cloud Lab 2 Submission — Load Balancer and Auto Scaling

- **Student name:** LO BUNLEANG
- **Student ID:** e20220722
- **Learner Lab user name:** voclabs/user5624074=LO_BUNLEANG
- **Date completed:** December 3, 2026

---

This lab tested how an Application Load Balancer routes HTTP requests across two EC2 instances and how an Auto Scaling group restores capacity after Apache stops responding on one instance.

## Security groups

**LoadBalancerSecurityGroup**

![Inbound rules for LoadBalancerSecurityGroup](Images/01-sg-load-balancer.png)

**LaunchTemplateSecurityGroup**

![Inbound rules for LaunchTemplateSecurityGroup](Images/02-sg-launch-template.png)

## Target group

**LoadBalancerTargetGroup**

![LoadBalancerTargetGroup in the EC2 console](Images/03-target-group.png)

**Health checks**

![HTTP health check settings for the target group](Images/04-health-checks.png)

## Application Load Balancer

**Load balancer list**

![Application Load Balancer list](Images/05-load-balancer-list.png)

**Load balancer details**

![Configuration of MyLoadBalancer](Images/06-load-balancer-details.png)

## Launch template

**AutoScalingLaunchTemplate**

![EC2 launch template AutoScalingLaunchTemplate](Images/07-launch-template.png)

## Auto Scaling group

**Auto Scaling groups**

![Auto Scaling group list](Images/08-asg-list.png)

**Auto Scaling group details**

![Auto Scaling group details](Images/09-asg-details.png)

## Load balancing test

**First request**

![Response from the first EC2 instance](Images/10-browser-1.png)

Hostname: `ip-172-31-37-206.ec2.internal`

**Second request, different host**

![Second request](Images/11-browser-2.png)

Hostname: `ip-172-31-60-152.ec2.internal`

The two different hostnames confirm that the Application Load Balancer distributes requests between the two EC2 instances.

## Simulated application failure

**Stopping httpd**

![Stopping httpd](Images/12-stop-httpd.png)

**Target unhealthy or draining**

![Target unhealthy or draining](Images/13-target-unhealthy.png)

**New target healthy**

![New target healthy](Images/14-target-replaced.png)

**About how many minutes passed between stopping `httpd` and the new instance becoming healthy?**

The replacement process took several minutes. The Auto Scaling activity history confirmed that the failed instance was terminated and a replacement instance was successfully launched. The exact time until the new target became healthy was not recorded.

---

## Questions

### 1. Why does the page show a different host name when you refresh it?

The Application Load Balancer distributes incoming HTTP requests among healthy EC2 instances in the target group. Each instance has its own hostname. When a request is forwarded to a different instance, the displayed hostname changes.

### 2. After you stopped `httpd`, the instance was still running in EC2, but the target group marked it unhealthy. What did the health check test, and why did the instance fail it?

The health check sent HTTP requests to the root path `/` on port 80 and expected an HTTP status code of 200.

After stopping `httpd`, the Apache web server could no longer respond successfully to these requests. Therefore, the target was marked unhealthy even though the EC2 instance itself was still running.

### 3. Who replaced the failed instance: the load balancer, the target group, or the Auto Scaling group? Explain the role of each one.

The Auto Scaling group replaced the failed instance.

- **Load balancer:** Distributes incoming requests to healthy instances and performs health checks.
- **Target group:** Maintains registered instances, health check settings, and target health status.
- **Auto Scaling group:** Detects unhealthy instances through the enabled ELB health checks, terminates them, and launches replacement instances to maintain the desired capacity.

### 4. With desired 2, minimum 2 and maximum 3, how many instances run normally? In what situation could there be 3?

Normally, two EC2 instances run because the desired capacity is 2.

There could be three instances if the desired capacity is manually increased to 3 or if a configured scaling policy increases the capacity in response to increased workload.

The maximum capacity limits normal scaling to three instances.

### 5. The instances' security group allows HTTP from anywhere. How could you change it so that the instances accept HTTP only from the load balancer?

Edit the inbound rules of `LaunchTemplateSecurityGroup` and replace the HTTP source `0.0.0.0/0` with the security group ID of `LoadBalancerSecurityGroup`.

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | LoadBalancerSecurityGroup |

This prevents direct public HTTP access to the EC2 instances while allowing HTTP requests and health checks from the load balancer.

---

## Problems and how I solved them

### Problem 1: Browser connection timeout

When I opened the load balancer URL using Brave, the browser displayed `ERR_TIMED_OUT`.

I tested the same URL using the `curl` command in the Ubuntu terminal. The server returned `HTTP/1.1 200 OK`, confirming that the load balancer and Apache web server were working correctly.

I switched to another browser, and the page loaded successfully.

### Problem 2: Slow instance replacement

After stopping Apache on one instance, the replacement process took several minutes.

I checked the Auto Scaling activity history and confirmed that the unhealthy instance was successfully terminated and a replacement instance was launched.

## AI note

An AI tool helped prepare this README. It also suggested testing the load balancer URL using `curl` to determine whether the connection timeout was caused by the AWS infrastructure or the browser.

I verified this suggestion by running the command in my Ubuntu terminal. The response returned HTTP status code 200 and the hostname of an EC2 instance. This confirmed that the AWS infrastructure was accessible.

## Clean up

- [ ] `MyAutoScalingGroup` deleted and its instances terminated.
- [ ] `AutoScalingLaunchTemplate` deleted.
- [ ] `MyLoadBalancer` and `LoadBalancerTargetGroup` deleted.
- [ ] Both security groups deleted.
