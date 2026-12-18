# AWS Elasticity, Scalability and CloudWatch

## 1. Scalability

Scalability is the ability of a system to handle increasing workloads by increasing its resources.

Example: Increasing server capacity when the number of website users grows.

## 2. Elasticity

Elasticity is the ability to automatically increase or decrease resources according to demand.

Example: Adding servers during peak traffic and removing unnecessary servers when traffic decreases.

## 3. Amazon CloudWatch

Amazon CloudWatch is an AWS monitoring service used to monitor cloud resources and applications.

It collects metrics, logs and events to help understand system performance.

## 4. CloudWatch Metrics

Metrics are numerical measurements that help monitor resource performance.

Examples:
- CPU Utilization
- Network In
- Network Out
- Request Count

## 5. Practical Scenario

Consider an e-commerce website that experiences increased traffic during a sale.

1. CloudWatch monitors the server metrics.
2. A CloudWatch alarm detects when CPU utilization crosses a configured threshold.
3. EC2 Auto Scaling responds according to its scaling policy.
4. Additional EC2 instances are launched to handle increased traffic.
5. When traffic decreases, instances can be removed.

## Key Takeaway

CloudWatch helps monitor AWS resources, metrics help measure performance, and EC2 Auto Scaling helps adjust computing capacity according to workload demand.

These concepts are important for building scalable and elastic cloud applications.

*Part of my Cloud Engineering learning journey.*
