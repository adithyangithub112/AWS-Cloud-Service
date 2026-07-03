# AWS Application Load Balancer (ALB)

## What is a Load Balancer?

A Load Balancer distributes incoming client requests across multiple servers to improve performance, scalability, and availability.

## Why Load Balancers are used

- Distribute traffic among multiple servers
- Prevent a single server from becoming overloaded
- Increase application availability
- Automatically route traffic away from unhealthy servers

---

# Types of AWS Load Balancers

### Application Load Balancer (ALB)

- Operates at **Layer 7 (Application Layer)**.
- Supports HTTP and HTTPS.
- Can route requests based on URL paths, host names, and HTTP headers.

### Network Load Balancer (NLB)

- Operates at **Layer 4 (Transport Layer)**.
- Supports TCP and UDP traffic.
- Designed for very high performance and low latency.

### Classic Load Balancer (CLB)

- Legacy AWS load balancer.
- Supports basic Layer 4 and Layer 7 features.
- Generally replaced by ALB and NLB for new deployments.

---

# Components Used

- Two EC2 Instances
- Apache Web Server
- Target Group
- Application Load Balancer
- Listener
- Health Checks

---

# Architecture

```
                 Internet
                      │
        Application Load Balancer
              │               │
              ▼               ▼
         EC2 Instance 1   EC2 Instance 2
           Apache            Apache
```

---

# Practical Performed

## 1. Created Two EC2 Instances

- Ubuntu Server 24.04 LTS
- Default VPC
- Public IP enabled
- HTTP and SSH enabled

---

## 2. Installed Apache

Connected to both EC2 instances and executed:

```bash
sudo apt update
sudo apt install apache2 -y
```

---

## 3. Created Different Web Pages

Server 1:

```bash
echo "<h1>Server 1</h1>" | sudo tee /var/www/html/index.html
```

Server 2:

```bash
echo "<h1>Server 2</h1>" | sudo tee /var/www/html/index.html
```

Verified that each server was accessible using its Public IP.

---

## 4. Created a Target Group

- Target Type: Instances
- Protocol: HTTP
- Port: 80
- Selected the default VPC
- Registered both EC2 instances

---

## 5. Created an Application Load Balancer

Configuration:

- Internet-facing
- HTTP Listener on Port 80
- Selected two public subnets in different Availability Zones
- Attached an appropriate Security Group
- Connected the listener to the Target Group

---

## 6. Verified Health Checks

Both EC2 instances became **Healthy** after passing the configured health checks.

---

## 7. Tested the Load Balancer

Accessed the ALB using its DNS name:

```
http://my-alb-570693204.ap-south-1.elb.amazonaws.com
```

The Application Load Balancer successfully forwarded incoming requests to the healthy EC2 instances.

---

# Advantages

- High Availability
- Fault Tolerance
- Automatic Health Monitoring
- Traffic Distribution
- Improved Scalability

---

# Conclusion

Successfully configured an Application Load Balancer to distribute HTTP requests between two EC2 instances. The ALB monitored the health of each instance and routed traffic only to healthy targets, demonstrating traffic management and high availability.
