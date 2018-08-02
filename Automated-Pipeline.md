Here is where we will document our pipeline setup. Ideally, someone with no DevOps experience can go through this page and successfully maintain our pipeline. 

# Elastic Cloud Compute (EC2)

We have a **t2.micro** virtual machine running on **AWS** that runs our entire production environment. We document its setup here:
1. In the **AWS console**, under **All Services** and **Compute** select **EC2**.
2. Under **Create Instance**, click **Launch Instance**.
3. **Step 1: Choose an Amazon Machine Image (AMI):** Select **Amazon Linux 2 AMI (HVM), SSD Volume Type**.
4. **Step 2: Choose an Instance Type:** Keep the default **t2.micro** that is **Free tier eligible**. Click **Next: Configure Instance Details**.
5. **Step 3: Configure Instance Details:** Keep default settings. Click **Next: Add Storage**.
6. **Step 4: Add Storage:** Set **Size (GiB)** to **20**. Click **Next: Add Tags**.
7. **Step 5: Add Tags:** Do nothing. Click **Next: Configure Security Group**.
8. **Step 6: Configure Security Group:** Click **Add Rule** for each of the following: 
* Type SSH, Port Range 22, Source Custom ::/0
* Type HTTP, Port Range 80, Source Custom 0.0.0.0/0
* Type HTTP, Port Range 80, Source Custom ::/0
* Type Custom TCP Rule, Port Range 8080, Source Custom 0.0.0.0/0
* Type Custom TCP Rule, Port Range 8080, Source Custom ::/0
* Type Custom TCP Rule, Port Range 4200, Source Custom 0.0.0.0/0
* Type Custom TCP Rule, Port Range 4200, Source Custom ::/0
* Type Custom TCP Rule, Port Range 8085, Source Custom 0.0.0.0/0
* Type Custom TCP Rule, Port Range 8085, Source Custom ::/0
 
# Tomcat

# Relational Data Store (RDS)

# Jenkins

# Simple Storage Service (S3)

# Java

# Maven

# Angular
swap