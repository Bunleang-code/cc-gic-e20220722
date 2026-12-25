
# Submission — Kubernetes and Amazon EKS

- **Student name:** Lo Bunleang
- **Student ID:** e20220722
- **Learner Lab user name:** 
- **Date completed:** 25 December 2026

---

# Part 1 — Kubernetes on my computer

## 1. Local cluster

I used Minikube on Ubuntu instead of Docker Desktop to create the local Kubernetes cluster. The tickets-web deployment successfully ran three replicas.

![Local cluster with three pods](images/01-local-cluster.png)

## 2. Version 1 in the browser

![Campus Tickets v1 with my student ID](images/02-local-v1.png)

## 3. Self-healing

![The deleted pod and its replacement](images/03-self-healing.png)

## 4. Version 2 in the browser

![Campus Tickets v2 with my student ID](images/04-local-v2.png)

# Part 2 — Amazon EKS

## 5. EKS cluster

![tickets-eks, Active](images/05-eks-cluster.png)

## 6. Image in ECR

![ECR repository tickets-web with the image v2](images/06-ecr-image.png)

## 7. Nodes

![Two nodes, Ready](images/07-eks-nodes.png)

## 8. Application on AWS

- **Web address:** `http://ada0b051800d744e89ab0c99474014d1-1590087640.us-east-1.elb.amazonaws.com:8080`
- **Tested by:** Team 15
- **Game room:** Room 20
- **Tests passed:** 7 of 7

![Load balancer DNS evidence](images/08-load-balancer.png)

The screenshot shows the load balancer DNS through CloudShell. The original load balancer was removed during the cleanup test.

## 9. High availability

![Node drain test result](images/09-node-drain.png)

The application remained available during the node drain test. Kubernetes rescheduled the application pods onto the remaining node.

The screenshot provides alternative evidence from the game results because the original before-and-after terminal output was not recovered.

### Game results

| Test | Result |
|---|---|
| Online | Passed |
| Load spreading | Passed |
| Self-healing | Passed |
| Scaling | Passed |
| Update without downtime | Passed |
| Node drain | Passed |
| Cleanup | Passed |

**Total: 7/7 tests passed.**

## Files

- [app/default.conf.template](app/default.conf.template)
- [app/Dockerfile](app/Dockerfile)
- [k8s/deployment.yaml](k8s/deployment.yaml)
- [k8s/service.yaml](k8s/service.yaml)

---

## Questions

### 1. You deleted a pod and a new one appeared. Which Kubernetes object made that happen, and how did it know that a pod was missing?

The ReplicaSet, managed by the Deployment, automatically created a replacement pod. It continuously compares the actual number of pods with the desired number of replicas. When a pod was deleted, the ReplicaSet detected the difference and created a new pod to maintain the desired state.

### 2. You scaled to five pods, but after you applied version 2 there were three. Why? What should you change to keep five?

The deployment.yaml file specified `replicas: 3`. When the updated configuration was applied, Kubernetes reconciled the deployment with the desired state defined in the YAML file.

To keep five pods, change the replica count in deployment.yaml:

```yaml
spec:
  replicas: 5
```

Then apply the configuration again.

### 3. The site kept answering during the update to version 2. Explain the part of the readinessProbe in this.

The readinessProbe checks whether a container is ready to receive traffic. Kubernetes excludes pods that are not ready from normal Service traffic.

During a rolling update, the Deployment gradually replaces old pods with new ones. The readinessProbe ensures that new pods are ready before receiving requests, helping maintain application availability throughout the update.

### 4. service.yaml is the same file in both parts. What did it create on your computer, and what did it create on AWS?

On my computer, the YAML file created a Kubernetes Service of type LoadBalancer. Minikube provided local access to the application through its networking mechanisms.

On AWS, the same configuration created a Kubernetes Service and provisioned an AWS Elastic Load Balancer with an external DNS name, allowing users to access the application over the internet.

### 5. Compare EKS with the ECS service on Fargate from Lab 9. Name one thing you had to manage in this lab that Fargate managed for you, and one advantage of using Kubernetes.

With Amazon EKS, I had to configure and manage the EC2 worker node group, including the instance type and number of nodes. With ECS on Fargate, AWS manages the underlying compute infrastructure automatically.

One advantage of Kubernetes is portability. The same Kubernetes manifests can be used in a local environment and on different cloud platforms with minimal changes.

## Problems and how I solved them

### 1. Local Kubernetes environment

I used Ubuntu and Minikube instead of Docker Desktop. Minikube allowed me to create a local Kubernetes cluster and perform deployment, scaling, self-healing, rolling updates, and rollback.

### 2. Screenshots after cleanup

The game cleanup test removed the application and its load balancer before all required screenshots were saved. I used existing CloudShell and game results as alternative evidence for screenshots 08 and 09.

## AI note

I used ChatGPT to help understand Kubernetes commands, configure the local and AWS environments, and troubleshoot deployment issues.

I verified the suggestions by executing the commands, inspecting Kubernetes resources, testing the application in the browser, and completing all seven game tests.

## Clean up

- [x] Application deleted with `kubectl delete -f k8s/`, and the load balancer is gone.
- [x] Node group `tickets-nodes` deleted, then cluster `tickets-eks` deleted.
- [x] ECR repository `tickets-web` deleted.
- [x] No EC2 instance is running.
- [x] Local application deleted and the Minikube cluster stopped.
