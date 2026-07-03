# **Introduction to Amazon Web Services**

Amazon Web Services (AWS) is the world's most comprehensive and broadly adopted cloud platform. Since its launch in 2006, AWS has revolutionized how individuals, companies and governments access technology services.

- Access computing power, storage, and databases on-demand
- Eliminate the need to buy, own, and maintain physical data centers
- Pay only for what you use (pay-as-you-go model)
- Flexible scaling based on business needs

# **AWS Global Infrastructure**

Understanding AWS global infrastructure is essential for architecting resilient, low-latency applications.

### **Regions**

- Physical locations worldwide where AWS clusters data centers
- Examples: us-east-1 (N. Virginia), ap-south-1 (Mumbai)
- Optimize latency by choosing regions close to your users
- Minimize costs (pricing varies by region)
- Meet data sovereignty and compliance requirements

### **Availability Zones (AZs)**

- Multiple isolated locations within each region
- Each AZ contains one or more discrete data centers with redundant power, networking, and connectivity
- Ensures high availability and disaster recovery
- Prevents single points of failure

### **Edge Locations**

- Smaller data centers in major cities worldwide
- Used by Amazon CloudFront (CDN) to cache content closer to end-users
- Reduces latency for faster content delivery

# **Shared Responsibility Model**

Security is AWS's top priority, with responsibilities divided between AWS and customers.

### **AWS Responsibility (Security OF the Cloud)**

- Protects cloud infrastructure, hardware, software, networking, and facilities
- Ensures data center security and compliance

### **Your Responsibility (Security IN the Cloud)**

- Encrypt your data
- Configure network security (firewalls)
- Manage identity and access (IAM)
- Patch operating systems
- Implement application-level security
