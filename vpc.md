\# Setup Instructions

# Three-Tier Architecture



Clone the Git Repository

Download the code from the Git repository:



git clone https://github.com/avizway1/aws\_3tier\_architecture.git



DB name:My3tierprojectDB

username : admin

password : karthi1995



Endpoint

my3tierprojectdb.cmp4caumol5r.us-east-1.rds.amazonaws.com



App Server Setup: Launch an ec2 instance in APP subnet of Custom VPC

Install MySQL

Step 1:

Install the MySQL repository RPM package:

sudo dnf install https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm -y





Step 2: Install the MySQL Server

Import the MySQL GPG key (optional, usually handled by the RPM but good practice):



sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2023

Step 3:

Install the MySQL server:

sudo dnf install mysql-community-server -y

step 4:

Configure MySQL Database

Connect to the database and perform basic configuration: Replace below info with your DB information

mysql -h my3tierprojectdb.cmp4caumol5r.us-east-1.rds.amazonaws.com -u admin -p



step 5:

In the MySQL shell, execute the following commands:



CREATE DATABASE webappdb;



SHOW DATABASES;



USE webappdb;



CREATE TABLE IF NOT EXISTS transactions(

  id INT NOT NULL AUTO\_INCREMENT,

  amount DECIMAL(10,2),

  description VARCHAR(100),

  PRIMARY KEY(id)

);



SHOW TABLES;



INSERT INTO transactions (amount, description) VALUES ('400', 'groceries');



SELECT \* FROM transactions;

Install and Configure Node.js and PM2

Install Node.js and PM2:

curl -o- https://raw.githubusercontent.com/avizway1/aws\_3tier\_architecture/main/install.sh | bash

source ~/.bashrc



nvm install 16

nvm use 16



npm install -g pm2



Download application code from S3 and start the application:



cd ~/



change s3bucket your s3 name:

aws s3 cp s3://three3-tier-project/application-code/app-tier/ app-tier --recursive



cd ~/app-tier

npm install

pm2 start index.js



pm2 status

pm2 list

pm2 logs

pm2 startup

pm2 save



Verify that the application is running by executing:



curl http://localhost:4000/health



Web Tier Setup: Launch EC2 Instance in Web Subnets we have created in Custom VPC

Web Tier Installation.



Install Node.js and Nginx on the web tier:



curl -o- https://raw.githubusercontent.com/avizway1/aws\_3tier\_architecture/main/install.sh | bash

source ~/.bashrc

nvm install 16

nvm use 16



cd ~/



change s3bucket your s3 name:

aws s3 cp s3://three3-tier-project/application-code/web-tier/ web-tier --recursive



cd ~/web-tier

npm install

npm run build



sudo dnf install nginx -y



Update Nginx configuration:



cd /etc/nginx

ls



sudo rm nginx.conf

sudo aws s3 cp s3://three3-tier-project/application-code/nginx.conf .



sudo service nginx restart



chmod -R 755 /home/ec2-user



sudo chkconfig nginx on



\## Generate an ACM certificate and Add A record with CNAME record then you can access application with domain name securely with "https" protocol.

