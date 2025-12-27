# AWS_Three_Tier_Web_Architecture

AWS Three Tier Web Architecture(Web Tier - App Tier - Database Tier)
![alt text](image.png)

```
In this architecture, a public-facing Application Load Balancer forwards client traffic to our web tier EC2 instances. 
The web tier is running Nginx webservers that are configured to serve a React.js website and redirects our API calls to the application tier’s internal facing load balancer. 
The internal facing load balancer then forwards that traffic to the application tier, which is written in Node.js. 
The application tier manipulates data in an Aurora MySQL multi-AZ database and returns it to our web tier. 
Load balancing, health checks and autoscaling groups are created at each layer to maintain the availability of this architecture.

```
## Setup

```
Downloading the code from Github and upload it to S3 so our instances can access it. 
I will also create an AWS Identity and Access Management EC2 role so I can use AWS Systems Manager Session Manager to connect to my instances securely and without needing to create SSH key pairs.
```
- Code from Github

```sh
git clone https://github.com/aws-samples/aws-three-tier-web-architecture-workshop.git
```

- S3 Bucket Creation
    - Navigate to the S3 service in the AWS console and create a new S3 bucket.

- IAM EC2 Instance Role Creation (t01_AM_EC2_Role)
    - Navigate to the IAM dashboard in the AWS console and create an EC2 role.
        - Add permissions
            - AmazonSSMManagedInstanceCore
            - AmazonS3ReadOnlyAccess
            - 


## Networking and Security

```
I will be building out the VPC networking components as well as security groups that will add a layer of protection around my EC2 instances, Aurora databases, and Elastic Load Balancers.
```
- Create an isolated network with the following components:
    - VPC
        - t01-3-tier
    - Subnets
        t01-public-web-subnet-az-1
        t01-public-web-subnet-az-2
        t01-private-app-subnet-az-1
        t01-private-app-subnet-az-2
        t01-private-db-subnet-az-1
        t01-private-db-subnet-az-2
    - Route Tables
        - Public route table
            - Destination: "0.0.0.0"
            - Target: "t01 IGW"
                - Associate public web subnet az1 and az2
        - private rt az1
            - Destination: "0.0.0.0"
            - Target: "t01 NGW"
                - Associate private app subnet az1
        - private rt az2
            - Destination: "0.0.0.0"
            - Target: "t01 NGW"
                - Associate private app subnet az2
    - Internet Gateway
        - t02-igw
        - Attached t01 IGW to t01 VPC
    - NAT gateway
        -t01-nat-gw-az-1
    - Security Groups
        - t01 Internet facing SG
        - t01 Web tier SG
        - t01 Internal LB SG
        - t01 App Tier SG
        - t01 DB SG


## Database Deployment

- Deploying the database layer of the three tier architecture.

    - Aurora and RDS:
        - Subnet Groups

    - Multi-AZ Database

database-1.cluster-c7oescqy4eh4.us-east-2.rds.amazonaws.com

## App Tier Instance Deployment

```
Create an EC2 instance for our app layer and make all necessary software configurations so that the app can run. 
The app layer consists of a Node.js application that will run on port 4000. 
I will also configure our database with some data and tables.
```

- Create App Tier Instance
- Configure Software Stack
- Configure Database Schema
- Test DB connectivity

    - App tier instance deployment
    - Connect to Instance via session manager and 
```sh
h-5.2$ sudo -su ec2-user

[ec2-user@ip-192-168-3-66 bin]$ ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=116 time=8.82 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=116 time=8.48 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=116 time=8.47 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=116 time=8.53 ms
64 bytes from 8.8.8.8: icmp_seq=5 ttl=116 time=8.58 ms
64 bytes from 8.8.8.8: icmp_seq=6 ttl=116 time=8.45 ms
64 bytes from 8.8.8.8: icmp_seq=7 ttl=116 time=8.47 ms
64 bytes from 8.8.8.8: icmp_seq=8 ttl=116 time=8.47 ms
64 bytes from 8.8.8.8: icmp_seq=9 ttl=116 time=8.53 ms
64 bytes from 8.8.8.8: icmp_seq=10 ttl=116 time=8.52 ms
^C
--- 8.8.8.8 ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9015ms
rtt min/avg/max/mdev = 8.445/8.530/8.821/0.103 ms
[ec2-user@ip-192-168-3-66 bin]$
```

    - Configure Database

```sh
# Start by downloading the MySQL CLI:
sudo yum install mysql -y
sudo dnf install https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm -y
sudo dnf install mysql-community-client -y
sudo dnf install mysql-community-client --nogpgcheck -y
```

    - Initiate your DB connection with your Aurora RDS writer endpoint


```sh
mysql -h CHANGE-TO-YOUR-RDS-ENDPOINT -u CHANGE-TO-USER-NAME -p
mysql -h database-1.cluster-c7oescqy4eh4.us-east-2.rds.amazonaws.com -u admin -p

[ec2-user@ip-192-168-3-66 bin]$ mysql -h database-1.cluster-c7oescqy4eh4.us-east-2.rds.amazonaws.com -u admin -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 612
Server version: 8.0.39 8bc99e28

Copyright (c) 2000, 2025, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> CREATE DATABASE webappdb;
Query OK, 1 row affected (0.01 sec)

mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| webappdb           |
+--------------------+
5 rows in set (0.00 sec)

mysql> USE webappdb;
Database changed
mysql> CREATE TABLE IF NOT EXISTS transactions(id INT NOT NULL
    -> AUTO_INCREMENT, amount DECIMAL(10,2), description
    -> VARCHAR(100), PRIMARY KEY(id));
Query OK, 0 rows affected (0.01 sec)

mysql> SHOW TABLES;
+--------------------+
| Tables_in_webappdb |
+--------------------+
| transactions       |
+--------------------+
1 row in set (0.00 sec)

mysql> INSERT INTO transactions (amount,description) VALUES ('400','groceries');
Query OK, 1 row affected (0.01 sec)

mysql> SELECT * FROM transactions;
+----+--------+-------------+
| id | amount | description |
+----+--------+-------------+
|  1 | 400.00 | groceries   |
+----+--------+-------------+
1 row in set (0.00 sec)

mysql>
```

## Configure App Instance

```sh
# Go back to your SSM session. Now we need to install all of the necessary components to run our backend application. Start by installing NVM (node version manager).
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
source ~/.bashrc

# Next, install a compatible version of Node.js and make sure it's being used
nvm install 16
nvm use 16

# PM2 is a daemon process manager that will keep our node.js app running when we exit the instance or if it is rebooted. Install that as well.
npm install -g pm2   

# Now we need to download our code from our s3 buckets onto our instance. In the command below, replace BUCKET_NAME with the name of the bucket you uploaded the app-tier folder to:
cd ~/
aws s3 cp s3://tchatuabucket12262025/app-tier/ app-tier --recursive

# Navigate to the app directory, install dependencies, and start the app with pm2.
cd ~/app-tier
npm install
pm2 start index.js

# To make sure the app is running correctly run the following:
pm2 list
┌────┬──────────┬─────────────┬─────────┬─────────┬──────────┬────────┬──────┬───────────┬──────────┬──────────┬──────────┬──────────┐
│ id │ name     │ namespace   │ version │ mode    │ pid      │ uptime │ ↺    │ status    │ cpu      │ mem      │ user     │ watching │
├────┼──────────┼─────────────┼─────────┼─────────┼──────────┼────────┼──────┼───────────┼──────────┼──────────┼──────────┼──────────┤
│ 0  │ index    │ default     │ 1.0.0   │ fork    │ 30050    │ 31s    │ 0    │ online    │ 0%       │ 52.1mb   │ ec2-user │ disabled │
└────┴──────────┴─────────────┴─────────┴─────────┴──────────┴────────┴──────┴───────────┴──────────┴──────────┴──────────┴──────────┘

# Right now, pm2 is just making sure our app stays running when we leave the SSM session. However, if the server is interrupted for some reason, we still want the app to start and keep running. This is also important for the AMI we will create:
pm2 startup

pm2 save
[PM2] Saving current process list...
[PM2] Successfully saved in /home/ec2-user/.pm2/dump.pm2
[ec2-user@ip-192-168-3-66 app-tier]$
```

## Test App Tier

- To hit out health check endpoint, copy this command into your SSM terminal. This is our simple health check endpoint that tells us if the app is simply running.

```sh
curl http://localhost:4000/health
"This is the health check"
```

- Next, test your database connection. You can do that by hitting the following endpoint locally:

```sh
curl http://localhost:4000/transaction
{"result":[{"id":1,"amount":400,"description":"groceries"}]}
```

## Internal Load Balancing and Auto Scaling
- create an Amazon Machine Image (AMI) of the app tier instance we just created, 
- and use that to set up autoscaling with a load balancer in order to make this tier highly available. 
    - Create an AMI of our App Tier
    - Create a Launch Template
    - Configure Autoscaling
    - Deploy Internal Load Balancer

## Web Tier Instance Deployment

- I will deploy an EC2 instance for the web tier and make all necessary software configurations for the NGINX web server and React.js website
    - Update NGINX Configuration Files
    - Create Web Tier Instance
    - Configure Software Stack

    - Update Config File

## Web Instance Deployment


```sh
sudo -su ec2-user
ping 8.8.8.8

# We now need to install all of the necessary components needed to run our front-end application. Again, start by installing NVM and node :
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
source ~/.bashrc
nvm install 16
nvm use 16

# Now we need to download our web tier code from our s3 bucket:
cd ~/
aws s3 cp s3://tchatuabucket12262025/web-tier/ web-tier --recursive

# Navigate to the web-layer folder and create the build folder for the react app so we can serve our code:
cd ~/web-tier
npm install 
npm run build

# NGINX can be used for different use cases like load balancing, content caching etc, 
# but i will be using it as a web server that i will configure to serve our application on port 80, 
# as well as help direct our API calls to the internal load balancer.
sudo dnf install nginx -y

# Start & enable Nginx
sudo systemctl start nginx
sudo systemctl enable nginx
systemctl status nginx


# i will now have to configure NGINX. 
# Navigate to the Nginx configuration file with the following commands and list the files in the directory:
cd /etc/nginx
sudo mv nginx.conf nginx_arch.conf_arch
sudo aws s3 cp s3://tchatuabucket12262025/nginx.conf .

# Then, restart Nginx with the following command:
sudo service nginx restart

# To make sure Nginx has permission to access our files execute this command:
chmod -R 755 /home/ec2-user

# And then to make sure the service starts on boot, run this command:
sudo chkconfig nginx on
```

- http://3.137.217.97/#/db
![alt text](image-1.png)


## External Load Balancer and Auto Scaling

```
I will create an Amazon Machine Image (AMI) of the web tier instance we just created, 
and use that to set up autoscaling with an external facing load balancer in order to make this tier highly available
```
- Create an AMI of our Web Tier
- Create a Launch Template
- Configure Auto Scaling
- Deploy External Load Balancer


    - Web Tier AMI
    



















