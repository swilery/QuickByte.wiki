# Elastic Cloud Compute (EC2)

We have a **t2.micro** virtual machine running on **AWS** that runs our entire production environment. We document its setup here:
1. In the **AWS console**, under **All Services** and **Compute** select **EC2**.
2. Under **Create Instance**, click **Launch Instance**.
3. **Step 1: Choose an Amazon Machine Image (AMI):** Select **Amazon Linux 2 AMI (HVM), SSD Volume Type**.
4. **Step 2: Choose an Instance Type:** Keep the default **t2.micro** that is **Free tier eligible**. Click **Next: Configure Instance Details**.
5. **Step 3: Configure Instance Details:** Keep default settings. Click **Next: Add Storage**.
6. **Step 4: Add Storage:** Set **Size (GiB)** to **20**. Click **Next: Add Tags**.
* Key author, Value _some_value_
* Key name, Value _some_value_
7. **Step 5: Add Tags:** Click **Add Tag** for each of the following:
Click **Next: Configure Security Group**.
8. **Step 6: Configure Security Group:** Click **Add Rule** for each of the following: 
* Type SSH, Port Range 22, Source Custom ::/0
* Type HTTP, Port Range 80, Source Custom 0.0.0.0/0
* Type HTTP, Port Range 80, Source Custom ::/0
* Type Custom TCP Rule, Port Range 8080, Source Custom 0.0.0.0/0
* Type Custom TCP Rule, Port Range 8080, Source Custom ::/0
* Type Custom TCP Rule, Port Range 8085, Source Custom 0.0.0.0/0
* Type Custom TCP Rule, Port Range 8085, Source Custom ::/0

Allowing ports **8080** and **8085** allows us to access **Jenkin**'s GUI and the **Apache Tomcat** server off of the **EC2**. **0.0.0.0/0** and **::/0** opens up the **EC2** to all IPs which is playing with fire.

Click **Review and Launch**.

9. **Step 7: Review Instance Launch:** Click **Launch**.
10. **Selecting an existing key pair or create a new key pair:** Select **Create a new key pair** and give it a **Key pair name**. Click **Download Key Pair**. **Note:** This is your only chance to download the key pair, do not pass it up or you will never be able to login to your **t2.micro**. Click **Launch Instances**.
11. **Launch Status:** Click **View Instances**.

Now, to actually login to your **EC2**:

`ssh -i <key_pair>.pem ec2-user@<IPv4_Public_IP_of_ec2_instance>` 

You can view the IPv4 Public IP under **Instances** and **Description** on **AWS**. **Note:** You may have to change the permissions of your key pair to be read only and restart your personal machine.

For **Windows:** 
1. Launch **PuTTygen**.
2. Under **file -> Load private key** choose your key pair. Click **Generate**.
3. Go to town with your mouse. Click **Save private key**.
4. Launch **PuTTy**.
5. Under **Connection -> SSH** click **auth**.
6. Click **Browse** and select your private key.
7. Click **Session**.
8. In **Saved Sessions**, enter _ec2-user@<IPv4_Public_IP_of_ec2_instance>_. Click **Save**.

Now, to actually login to your **EC2**, click _ec2-user@<IPv4_Public_IP_of_ec2_instance>_, **Load**, and **Open**. You can view the IPv4 Public IP under **Instances** and **Description** on **AWS**.

## Apache Maven

For the build automation, inside your **EC2**:

`sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo`

`sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo`

`sudo yum update -y`

`sudo yum install -y apache-maven`

## Apache Tomcat

For the servlet container, inside your **EC2**:

`wget http://apache.mirrors.ionfish.org/tomcat/tomcat-8/v8.5.32/bin/apache-tomcat-8.5.32.tar.gz`

`tar -zxvf apache-tomcat-8.5.32.tar.gz`

Create an environment variable to your **Tomcat** root directory:
1. Open **.bash_profile**.
2. Enter `CATALINA_HOME=/absolute/path/to/tomcat/root/directory/`
3. Save and close **.bash_profile**.
4. Run `source .bash_profile`.

Add two manager users:
1. Open **${CATALINA_HOME}/conf/tomcat-users.xml**.
2. Right above `</tomcat-users>` add:

`<role rolename="manager-gui"/>`

`<role rolename="manager-script"/>`

`<user username="some_name" password="some_password" roles="manager-gui"/>`

`<user username="some_name" password="some_password" roles="manager-script"/>`

3. Save and close **${CATALINA_HOME}/conf/tomcat-users.xml**.

Change the port number of **Tomcat** so it will not conflict with **Jenkins**:
1. Open **${CATALINA_HOME}/conf/server.xml**.
2. At line 69, change **8080** to **8085**.
3. Save and close **${CATALINA_HOME}/conf/server.xml**.

To start **Tomcat:**

`sh ${CATALINA_HOME}/bin/startup.sh &`

## git

For the version control system, inside your **EC2**:

`sudo yum update -y`

`sudo yum install -y git`

## Java

For the runtime environment, inside your **EC2**:

`sudo yum update -y`

`sudo yum remove -y java`

`sudo yum install -y java-1.8.0-openjdk-devel`

## Jenkins

For the automation server, inside your **EC2**:

`wget https://updates.jenkins-ci.org/latest/jenkins.war`

To start **Jenkins**:

`nohup java -jar jenkins.war &`

To access **Jenkins**, browse to **http://<IPv4_Public_IP_of_ec2_instance>:8080/**. You can view the IPv4 Public IP under **Instances** and **Description** on **AWS**.

1. Paste the contents of **/var/jenkins_home/secrets/initialAdminPassword** into **Administrator password**. Click **Continue**.
2. Click **Install suggested plugins**.
3. Fill in the form for creating the first admin. Click **Save and Finish**.
4. Click **Restart**.
5. Login as the first admin.
6. Click **Manage Jenkins**
7. Click **Manage Plugins**.
8. Click **Available** and **Filter** by **Deploy to container Plugin**, **GitHub Integration Plugin**, **Maven Integration plugin**, and **Slack Notification Plugin**. Click **Install without restart**.
9. Click **Manage Jenkins**.
10. Click **Global Tool Configuration**.
11. Under **Git**, click **Add Git**. Name _some_name_, Path to Git executable _git_.
12. Click **Save**.
13. Click **Manage Jenkins**.
14. Click **Configure System**.

14.1. Browse to **Slack**.

14.2. Append **apps** after **slack.com/**.

14.3. Search for **Jenkins CI**.

14.4 Click **Add Configuration**.

14.5. Choose a channel and click **Add Jenkins CI integration**.

14.6. Copy over the **Base URL** and **Integration Token** to **Jenkins Location**. **Channel** _some_name_.

15. Go to **Jenkin**'s home.
16. Click **New Item**.
17. **Enter an item name** _some_name_, click **Maven Project** and **OK**.
18. Click your project name. 
19. Click **Configure**.
20. Under **Source Code Management**:

20.1. Paste your **GitHub** repo URL into **Repository URL**.

20.2. On **GitHub**:

20.2.1. Click **Settings**.

20.2.2. Click **Integrations & services** and **Add service**, choose **Jenkins (GitHub plugin)**.

20.2. **Add GitHub** username to **Credentials**.

20.3. **Branch Specifier** _*/master_.

21. Under **Build Triggers**, check **GitHub hook trigger for GITScm polling**.
22. Under **Build**:

22.1. **Root POM** _pom.xml_

22.2. **Goals and options** _clean package_.

23. Under **Post-build Actions**:

23.1. **WAR/EAR files** _**/*.war_.

23.2. **Context path** _your/project/root_.

23.3. Under **Containers**:

23.3.1. Click **Add Container** and choose **Tomcat 8.x**.

23.3.2. **Add** _mscript_ **Credentials**.

23.3.3. **Tomcat URL** _http://127.0.0.1:8085_.

23.4. Check all **Slack Notifications**.

24. Click **Save**.

# Relational Data Store (RDS)

We have an **Oracle 12c** on **AWS**. We document its setup here:
1. In the **AWS console**, under **All Services** and **Database** select **RDS**.
2. Click **Instances** and **Create Database**.
3. Choose **Oracle** and select **Only enable options eligible for RDS Free Usage Tier**. Click **Next**.
4. Fill in the **Settings** form. Click **Next**
5. Click **Create database**.
6. Click **View DB instance details**.
7. Get **ojdbc.jar** on **EC2**.
8. Run `mvn install:install-file -Dfile=<path/to/ojdbc7.jar> -DgroupId=com.oracle -DartifactId=ojdbc7 -Dversion=12.1.0 -Dpackaging=jar`.

We have environment variables for **RDS** access.

# Simple Storage Service (S3)

We have an *s3* on *AWS* for storing our files. We document its setup here:
1. In the **AWS console**, under **All Services** and **Storage** select **S3**.
2. Click **Create Bucket**.
3. **Bucket name** _some_name_. Click **Next**.
4. Click **Next**.
5. Click **Next**.
6. Click **Create Bucket**.
7. Click **Permissions**
8. Under **Public Access**, select **Everyone**.
9. Check **List objects** and **Write objects**. Click **Save**.
10. Browse to https://console.aws.amazon.com/iam/home?#/security_credential.
11. Click **Continue to Security Credentials**
12. Select **Access keys (access key ID and secret access key)** and click **Create New Access Key**.
13. Click **Download Key File**. **Note:** This is your only chance to download the access keys.

Add the following to **.bash_profile**:

	`export AWS_ACCESS_KEY_ID=`_AWSAccsKeyId_
	`export AWS_SECRET_ACESS_KEY=`_AWSSecretKey_
	`export AWS_DEFAULT_REGION=`_Region_

Add the following to **pom.xml**:

	<dependency>
		<groupId>com.amazonaws</groupId>
		<artifactId>aws-java-sdk</artifactId>
		<version>1.11.327</version>
	</dependency>
	<dependency>
		<groupId>commons-io</groupId>
		<artifactId>commons-io</artifactId>
		<version>2.6</version>
	</dependency>
	<!-- https://mvnrepository.com/artifact/commons-fileupload/commons-fileupload -->
	<dependency>
		<groupId>commons-fileupload</groupId>
		<artifactId>commons-fileupload</artifactId>
		<version>1.3</version>
	</dependency>

These **Maven** dependencies allow our servlets to read and write files to our **S3** bucket.

# Angular

Change line 7 of **package.json** from `"build": "ng build` to `"build": "ng build --build-optimizer --prod"`.

Add the following to **app.module.ts:**

`import { APP_BASE_HREF } from '@angular/common';`

`import { LocationStrategy, HashLocationStrategy } from '@angular/common';`


`providers: [{provide: APP_BASE_HREF, useValue : ''}, { provide: LocationStrategy, useClass: HashLocationStrategy }]`

**HashLocationStrategy** and **LocationStrategy** prevent conflicts in the URLs between Angular and the servlets.

Add the following to **pom.xml**:

	<plugin>
		<groupId>com.github.eirslett</groupId>
		<artifactId>frontend-maven-plugin</artifactId>
		<version>1.0</version>
		<configuration>
			<workingDirectory>Angular</workingDirectory>
			<installDirectory>node_modules</installDirectory>
		</configuration>
		<executions>
			<!-- This will install nodejs and npm. -->
			<execution>
				<id>install node and npm</id>
				<goals>
					<goal>install-node-and-npm</goal>
				</goals>
				<configuration>
					<nodeVersion>v8.11.3</nodeVersion>
					<npmVersion>5.6.0</npmVersion>
				</configuration>
			</execution>
			<!-- This will execute "npm install" inside "/Angular" directory. -->
			<execution>
				<id>npm install</id>
				<goals>
					<goal>npm</goal>
				</goals>
				<configuration>
					<arguments>install</arguments>
				</configuration>
			</execution>
			<!-- This will execute "npm build" inside "/Angular" directory to clean 
			     and create "/dist" directory. -->
			<execution>
				<id>npm build</id>
				<goals>
					<goal>npm</goal>
				</goals>
				<configuration>
					<arguments>run build</arguments>
				</configuration>
			</execution>
		</executions>
	</plugin>
	<!-- Plugin to copy the content of "/Angular/dist/" directory to output 
	     directory "/target/QuickByte-1.0/" -->
	<plugin>
		<groupId>org.apache.maven.plugins</groupId>
		<artifactId>maven-resources-plugin</artifactId>
		<version>2.4.2</version>
		<executions>
			<execution>
				<id>default-copy-resources</id>
				<phase>process-resources</phase>
				<goals>
					<goal>copy-resources</goal>
				</goals>
				<configuration>
					<overwrite>true</overwrite>
					<outputDirectory>
						${project.build.directory}/${project.artifactId}-${project.version}/
					</outputDirectory>
					<resources>
						<resource>
							<directory>
								${project.basedir}/Angular/dist
							</directory>
						</resource>
					</resources>
				</configuration>
			</execution>
		</executions>
	</plugin>

The above configuration came from consulting the following resources:
* http://csetutorials.com/deploy-angular-2-maven-webapp-on-tomcat.html
* https://stackoverflow.com/questions/45915379/how-to-setup-angular-4-inside-a-maven-based-java-war-project 

These **Maven** plugins allow it to automatically download **Node.js** and **npm**, install all **Angular** libraries, build the **Angular** distribution, and copies it into **webapps**.

**Note**: A **t2.micro** does not have enough virtual memory to support an **Angular** build. This can be resolved by allocating 1GB of swap space:

0. `free -m` --By default, Swap is not activated so this should show a Swap of 0.
1. `su -` --Login as the root user. You now have a lot of power, please be careful.
2. `dd if=/dev/zero of=/swapfilename bs=1024 count=1048576` --Read from **/dev/zero** and write to **/swapfilename** 1GB. 
3. `chown root:root /swapfilename` --Make the root user the owner of **/swapfilename**.
4. `chmod 0600 /swapfilename` --Change the file permissions so that only the root user can read and write to it.
5. `mkswap /swapfilename` --Turn the file into a swap area.
6. `swapon /swapfilename` --Activate the swap area.
8. `exit` --Logout of the root user.
9. `free -m` --Swap should no longer be 0.

For more information, please consult: https://www.cyberciti.biz/faq/linux-add-a-swap-file-howto/

# Tests

Add the following to **pom.xml**:

	<plugin>
		<artifactId>maven-surefire-plugin</artifactId>
		<version>2.20.1</version>
	</plugin>


This **Maven** plugin allows it to automatically run all tests in **src/test/java**.  
