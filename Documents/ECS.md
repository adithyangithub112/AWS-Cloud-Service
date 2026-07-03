# **Amazon Elastic Container Service (ECS)**

Amazon Elastic Container Service (ECS) is a managed container orchestration service provided by Amazon Web Services. It allows you to run, manage and scale Docker containers on AWS infrastructure without manually handling complex orchestration tools.

With ECS, you provide containerized applications, and AWS takes care of scheduling, deployment, monitoring, and maintaining availability. ECS supports two compute options:

- **EC2 Launch Type**: You manage the EC2 virtual machines that run your containers.
- **AWS Fargate Launch Type:** AWS manages the servers automatically, so you only focus on containers and application logic.

# **Core Components**

### **1. Task Definition**

A Task Definition is a JSON blueprint that defines how containers should run in Amazon ECS.

**It includes details such as:**

- Docker image to use
- CPU and memory allocation
- Port mappings
- Environment variables
- Storage configuration
- IAM role permissions

### **2. Task**

A Task is a running instance of Task Definition.

**Key Points**

- One Task Definition can create multiple Tasks
- Each Task runs one or more containers
- Tasks can run independently or as part of a Service

### **3. Service**

An ECS Service maintains the desired number of running Tasks and is commonly used for long-running applications like web servers and APIs.

**Main responsibilities:**

- Maintains desired Task count
- Replaces failed Tasks automatically
- Supports load balancing
- Enables auto scaling
- Handles rolling updates and deployments

### **4. Cluster**

An ECS Cluster is a logical group of resources where ECS Tasks and Services run.

**It provides the infrastructure where Tasks run and manages:**

- Compute resources
- Networking
- Memory allocation
- Container scheduling

**A Cluster can contain:**

- EC2 instances
- Fargate resources
- Or both together depending on the deployment setup

# **Working of ECS**

Amazon ECS works by deploying Docker containers on AWS infrastructure and automatically managing their scaling, availability, and monitoring. ECS places containers on EC2 instances or AWS Fargate and keeps the required applications running based on the defined configuration.

- **Container:** A container is a package that contains an application and its dependencies to run. Containers are independent of the operating system, making applications portable, flexible and scalable across different environments.
- **Docker: Docker** is software that facilitates and automates the installation and deployment of applications inside **Linux** containers.
- **Cluster:** A logic group of EC2 instances running as a single application.
- **Container Instance:** Each EC2 in an ECS Cluster is called a container instance.

# **Fargate vs. EC2**

AWS ECS provides two launch types for running containers: AWS Fargate and EC2 Launch Type. Fargate is serverless and managed by AWS, while EC2 gives users full control over the underlying virtual machines and configurations.

| **Feature** | **AWS Fargate** | **EC2 Launch Type** |
| --- | --- | --- |
| **Management** | AWS manages infrastructure | User manages EC2 instances |
| **Control** | Limited server control | Full server and OS control |
| **Pricing** | Pay per resource usage | Pay for EC2 instances |
| **Best For** | Web apps, microservices | Custom workloads, GPUs |
| **Maintenance** | Handled by AWS | Managed by user |
