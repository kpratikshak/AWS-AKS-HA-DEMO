# 3tier App Deployment AWS

## Introduction
### In this project, I developed a highly available, multi-tier, and fault-tolerant web application on AWS, focusing on uptime, scalability, and security - making it suitable for production use. This experience allowed me to work hands-on with essential AWS services, like Amazon VPC, Amazon EC2, Amazon Aurora, and Amazon S3, to build an architecture that provides high performance, resilience, and cost efficiency.

## Tech Stack
* **Amazon VPC**: Provides network isolation, enabling private and public subnets to securely route traffic between the internet and internal services.
* **Amazon EC2**: Hosts web and application server instances, with auto-scaling groups to dynamically adjust resources as traffic demands change.
* **Load Balancer**: Manages incoming requests and distributes them to healthy EC2 instances across different availability zones, ensuring high availability.
* **Amazon Aurora**: A managed relational database that automatically replicates data and performs failovers, providing a resilient storage solution.
* **Amazon S3**: Stores and delivers static content like images, CSS, and JavaScript files, reducing load on EC2 instances and improving performance.

## Architecture Diagram

### Below is a high-level overview of the architecture used:

![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/1.Architecture.jpg?raw=true)

### Step-by-Step Implementation

### Create a VPC 
* VPC and more
* Auto-Generate = 3-Tier
* CIDR =  192.168.0.0/16
* Tenancy = Default
* AZ = 2
* 2 Public Subnets
* 4 Private Subnets
* 1 NAT - In 1 AZ
* VPC Endpoint - None
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/3.Create%20VPC.png?raw=true)
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/4.AZ's.png?raw=true)
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/5.NAT%20&%20DNS%20options.png?raw=true)
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/6.VPC%20workflow.png?raw=true)
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/7.DNS%20&%20CIDR.png?raw=true)

## Create Security Groups = (1 Web ALB(external), 1 WebServer, 1 App ALB(Internal), 1 App Server, 1DB)

### Create WebALB-SG - Inbound http, https ,  Anywhere 0.0.0.0/0
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/8.Create%20WebALB-SG.png?raw=true)
### Create Web-SG - Inbound http, https , custom = Allow from WebALB-SG or 192.168.0.0/16
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/9.Create%20Web-SG.png?raw=true)
### Create AppALB-SG - Inbound http, https , custom = Allow from Web-SG or 192.168.0.0/16 same as WebALB-SG
### Create App-SG - Inbound custom TCP Port 4000 ,  custom = Allow from AppALB-SG or 192.168.0.0/16  
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/10.App-SG.png?raw=true)
### Create Database-SG - Inbound MySQL, Custom  = Allow from App-SG or 192.168.0.0/16. we are giving access to entire vpc traffic
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/11.Create%20Database-SG.png?raw=true)

## Create a S3 Private Bucket (3-tier-privatebkt-007) and upload the Code including application-code folder and install.sh
### 2 Places need code modification  
### 1 - App-Tier - DbConfig.js - Update RDS Creds
### 2 - Web-Tier - nginx.conf - Update Internal Load Balancer DNSName
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/12.Create%20S3%20Bucket.png?raw=true)
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/13.Upload%20Files%20to%20S3%20Bucket.png?raw=true)

## Create a IAM ROLE and later we attach to the EC2 instance
### TO connect to Private App Server, we need Bastion. Instead we use SSM to connect directly from internet for that we create ROLE
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/14.IAM--Role.png?raw=true)
### Trusted Entity = EC2
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/15.IAM%20Role%20TE--EC2.png?raw=true)
### Permissions = AmazonEC2RoleforSSM / Admin
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/16.IAM%20Role%20Permissions--Admin.png?raw=true)
### Name = 3-Tier
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/17.Role--Name.png?raw=true)

## As we created a new VPC, we need to create a DB under this VPC. But this new VPC doesn't have any DB Subnet Group for Subnets.
### Create Subnet Group first
### Name = tier-Subnet-Group
### Description = tier-Subnet-Group
### VPC = 3-Tier-VPC
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/18.Create%20Subnet%20group%20from%20RDS.png?raw=true)
### AZ = 1a and 1b
### Subnets = DB1 and DB2
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/19.select%20AZ's%20&%20DB%20subnets.png?raw=true)

## Create RDS DB instance - MySQL
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/20.Create%20DB--Standard--MySQL.png?raw=true)
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/21.Select%20Free-Tier.png?raw=true)
### DB identifier = my3tierdb
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/22.DB%20Identifier%20Name%20&%20Credentials(Username%20&%20Password).png?raw=true)
### VPC = 3-Tier-VPC
### SG = Database-SG
### DB Subnet Group = tier-Subnet-Group
### Public Access = NO
### Security Group = Database-SG
### Sample DB = NO
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/23.Select%203-Tier-VPC.png?raw=true)
* Endpoint = my3tierdb.cpswuuaywvki.ap-south-1.rds.amazonaws.com
* Username = admin
* Password = Sunny12345
### Update credentials in App-Tier folder -  DbConfig.js
* upload this back to S3 bucket

## Create Application Tier Resources(App-Server) Including Internal Load Balancer
### Launch Amazon Linux 2 / 2023 - App-Server
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/24.Launch%20EC2%20instance%20with%20Amazon%20Linux.png?raw=true)
### Instance Type = t2.micro
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/25.Instance%20type%20&%20Key%20pair.png?raw=true)
### VPC = 3-tier-vpc-project
### Subnet = APP1
### Public IP = Disable
### Security Group = App-SG
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/26.Network%20settings.png?raw=true)
### Instance Profile = 3-Tier
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/27.From%20Additional%20details%20select%20IAM%20Role--%203-Tier.png?raw=true)

## TO connect to App Server which is in Private Subnet, we need Bastion/Jump Server. Instead now, we use SSM to connect directly to App Server or use VPC EC2 Endpoints
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/28.Use%20connect%20to%20go%20to%20Session%20Manager.png?raw=true)
### Connect to this instance using Session Manager and setup Nodejs Application
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/29.Click%20connect%20to%20access%20Session%20Manager.png?raw=true)

    sudo -s
    cd /home/ec2-user
    sudo dnf install -y mariadb105

![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/30.Install%20MySQL%20Client.png?raw=true)
### Connect to the RDS database and create databases
* mysql -h my3tierdb.cpswuuaywvki.ap-south-1.rds.amazonaws.com -u admin -p
* pwd: root123456

      CREATE DATABASE webappdb;
      SHOW DATABASES;
      USE webappdb;

      CREATE TABLE IF NOT EXISTS transactions(
        id INT NOT NULL AUTO_INCREMENT,
        amount DECIMAL(10,2),
        description VARCHAR(100),
        PRIMARY KEY(id)
      );

      SHOW TABLES;
      INSERT INTO transactions (amount, description) VALUES ('400', 'awsbill');
      SELECT * FROM transactions;

      exit

![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/31.Create%20Database,Table%20&%20Insert.png?raw=true)
## Install and Configure Node.js and PM2 [PM - process manager]

    curl -o- https://raw.githubusercontent.com/ReyazShaik/3tier-app-deployment-aws/main/install.sh | bash 
    
    source ~/.bashrc
    
    nvm install 16
    
    nvm use 16
    
    npm install -g pm2
    
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/32.Install%20and%20Configure%20Node.js%20and%20PM2.png?raw=true)

## Download application code from S3 and start the application:

    aws s3 cp s3://3-tier-privatebkt-007/application-code/app-tier/ app-tier --recursive
    
    cd app-tier

![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/33.Download%20application%20code%20from%20S3.png?raw=true)

    npm install
    
    pm2 start index.js
    
    pm2 status
    
    pm2 list
    
    pm2 logs
    
    pm2 startup

![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/34.start%20the%20application.png?raw=true)

    curl http://localhost:4000/health   [This should respond with "This is the health check"]
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/35.Health%20check.png?raw=true)

## Create now internal load balancer and target group
### Create target group
### Target Type = Instance
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/36.Target%20Group--Instances.png?raw=true)
### Target Group Name = App-TG
### Protocol = http, port = 4000
### VPC = 3-Tier-vpc
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/37.TG%20Name,port%20number%20&%20select%20VPC.png?raw=true)
### Health Check = /health  [curl http://localhost:4000/health as application is using /health for health check]
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/38.TG%20Health%20checks--Next.png?raw=true)
### Select App-Server
### Create Target Group
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/39.Click%20Create%20TG.png?raw=true)

### Now Create ALB
### Name = app-internal-alb
### Scheme = Internal
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/40.Create%20Load%20Balancer--Name%20&%20Scheme.png?raw=true)
### VPC = 3-Tier-vpc
### AZ = 1a = APP1
### AZ = 1b = APP2
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/41.Selecting%20VPC%20&%20AZ's.png?raw=true)
### Security Group = AppALB-SG
### Protocol http = 80 = Select target group = App-TG
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/42.Select%20Security%20group%20&%20target%20group.png?raw=true)
## After Internal ALB is created , update nginx.conf in application-code

        location /api/ {
            proxy_pass http://internal-app-internal-alb-2116059746.ap-south-1.elb.amazonaws.com:80/;
        }

### Upload it back to S3 .

## Web Tier Installation. Install Node.js and Nginx on the web tier:
### Launch Amazon Linux / 2023 Instance
### Name = Web-Server
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/43.Launch%20EC2%20web-server%20with%20Amazon%20Linux.png?raw=true)
### VPC = 3-Tier-vpc
### Subnet = public1
### Auto Public IP = Enable
### Security Group = Web-SG
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/44.Network%20settings.png?raw=true)
### Instance role = 3-Tier

## Connect to this instance with session manager 

    sudo -s
    cd /home/ec2-user/

    curl -o- https://raw.githubusercontent.com/ReyazShaik/3tier-app-deployment-aws/main/install.sh | bash
    source ~/.bashrc
    nvm install 16

    aws s3 cp s3://3-tier-privatebkt-007/application-code/web-tier/ web-tier --recursive

    cd web-tier/
    npm install
    npm run build

    sudo dnf install -y nginx

### Update Nginx configuration:

    cd /etc/nginx

    ls

    sudo rm nginx.conf   [Remove the default file and download our nginx.conf from S3 where it has our own configuration]

    sudo aws s3 cp s3://3-tier-privatebkt-007/application-code/nginx.conf .

    sudo systemctl restart nginx

    chmod -R 755 /home/ec2-user

    sudo chkconfig nginx on

## Create a External Load Balancer with TargetGroup

### Create target group
### Target Type = Instance
### Target Group Name = Web-TG
### Protocol = http, port = 80
### VPC = 3-Tier-vpc
### Health Check = /
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/45.Create%20Web-TG%20Target%20group%20&%20select%20VPC.png?raw=true)
### Select Web-Server
### Create Target Group
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/46.Click%20create%20Target%20group.png?raw=true)

## Create a Internet facing load balancer

### Name = app-external-alb
### Scheme = internet
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/47.Create%20external%20loadbalancer.png?raw=true)
### VPC = 3-tier-vpc-project
### AZ = 1a = Public1
### AZ = 1b = Public2
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/48.VPC%20&%20AZ's.png?raw=true)
### Security Group = WebALB-SG
### Protocol http = 80 = Select target group = Web-TG
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/49.SG%20&%20TG.png?raw=true)
### Copy DNS name from app-external-ALB and Place it on Another Browser/Incognito Tab,if the Browser gives error Continue ti Site.
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/50.Copy%20DNS%20Name.png?raw=true)
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/51.Checking%20DNS%20name%20though%20browser.png?raw=true)
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/52.Click%20Continue%20to%20site.png?raw=true)
### Successfully Deployed the Application
![](https://github.com/YenumulaDavidson/3tier-App-Deployment-AWS/blob/main/3tier-app-deployment-aws-Project-IMAGES/53.Project%20view.png?raw=true)


