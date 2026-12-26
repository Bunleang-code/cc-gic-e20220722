# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** LO BUNLEANG
- **Student ID:** e20220722
- **Date completed:** December 26, 2026
- **Public estimate link:** [View AWS Estimate](https://calculator.aws/#/estimate?id=f0da3350d2695375d623d8af5871cd7959208cff)
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| **Service** | **Monthly cost (USD)** | **12-month cost (USD)** |
| :--- | ---: | ---: |
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.31 |
| Amazon RDS for MySQL | 285.07 | 3,420.84 |
| **Total** | **368.73** | **4,424.76** |

The total upfront cost is 0.00 USD.

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

### 1. Which service costs the most in your estimate? Give one reason from its configuration.

Amazon RDS for MySQL costs the most, at $285.07 per month. One reason is its Multi-AZ deployment, which requires additional database infrastructure to provide high availability and automatic failover.

### 2. Change the RDS deployment from Multi-AZ to Single-AZ (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

Changing the RDS deployment from Multi-AZ to Single-AZ reduces the monthly cost from $285.07 to $162.61, saving $122.46 per month (approximately 42.96%) or $1,469.52 per year.

However, Single-AZ does not maintain a standby database instance in another Availability Zone. Therefore, we lose the high availability, automatic failover protection, and fault tolerance provided by Multi-AZ. Database failures may result in longer downtime.

### 3. The EC2 workload uses Daily spike traffic (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

Daily spike traffic runs one instance during normal usage and adds a second instance only during peak periods. This reduces the total number of instance-hours and avoids paying for unnecessary computing resources during low-traffic periods.

### 4. Why is it useful to estimate the cost of an architecture before deploying it?

Cost estimation helps organizations plan their budgets, compare architecture options, identify expensive resources, and avoid unexpected AWS bills before deploying infrastructure.

## AI note (optional)

An AI tool suggested checking the EC2 data transfer units because the initial estimated cost was unusually high. I verified the configuration in AWS Pricing Calculator and found that the units were set to TB instead of GB. After correcting the units, the EC2 monthly cost decreased from $14,145.39 to $32.19.