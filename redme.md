## Migration of Traditional Database to AWS RDS

### Introduction: 

Database migration means moving data from an old database system to a new one. Traditional databases usually require more maintenance and may not handle large amounts of data efficiently. By migrating to AWS **RDS(Relational Database Service)** organizations can use a cloud-based database that is secure, scalable, and easy to manage, with features like automatic backups and better availability.

### **ARCHITECTURE :**

![](./img/Architecture%20digram.png)

#### Project Objective :
 The objective of this project is to migrate a traditional on-premises MariaDB database to AWS RDS in order to improve scalability, availability, and security. This project helps in understanding cloud database migration, reducing manual maintenance, and using managed database services provided by AWS.

 **Technologies Used :**

* Database: MySQL / Oracle (traditional)

* Cloud Platform: AWS (RDS)

* Amazone EC2

* mysqldump

#### **Step-By-Step Implementation** :

**Step 1:** **Create AWS RDS Instance**
* 1.Login → AWS Console → EC2. 
* 2.Launch Instance → choose AMI (OS). 
* 3.Select Instance Type → t3.micro.
* 4.Configure Details → default settings are fine. 
* 5.Add Storage → default size. 
* 6.Configure Security Group →
* allow SSH (22) 
* 7.Review & Launch → create Key Pair. 
* 8.Connect → via SSH
(Linux) using public IP


![](./img/EC2%20T-DB.png)

##### Step 2 -Configure Security Groups :
 Allow EC2 to Access RDS. Check the security group which we attached, the port no for MySQL/Arora and ssh
is enable or not

* Inbound MySQL/Aurora 3306 EC2 Security Group
* Inbound SSH 22 Your IP

**Step -3:** **Install MariaDB**

* sudo yum install mariadb105-server -y 
* sudo systemctl start mariadb 
* sudo systemctl enable mariadb

**Step -4:** **Create Database and Insert Data**
* Create Database myntra; 
* Insert Data into Database: 
* Use myntra;  
create table user( id int, name varchar(100), city varchar(100), age int);  
insert into values (1, "rohan", "pune",23),(2, "sakshi", "mumbai",24),(3, 
"rahul", "pune",24);
* select * from user; 

![](./img/create%20database.png)

**Step -5 : Create AWS RDS**
* Log in to AWS Management Console.
* Navigate to RDS → Create database.
* Select your database engine (e.g., MySQL).
* Choose Standard Create, specify instance class, storage, and credentials.
* Configure VPC, Subnet, and Security Group for connectivity.
* Launch the database.

![](./img/rds.jpeg)

**Step -6 : Database Backup**
* Use mysqldump Command
* This command creates a backup of the mydatabase database by exporting all tables, data, and structure into a SQL file. This file can later be used to restore the database on another server, such as AWS RDS.

 **sudo mysqldump -u root -p mydatabase > mydatabase.sql**

 ##### Verify Dump Before Migration 
  - sudo mysql -h <endpont> -u admin -p 
  - password - show databases; 
  - use myntra; 
  - show tables; 
  - exit 

![](./img/database%20backup.png)

**Step 7 : Import (Migrate) Data into AWS RDS**

* Data Migration Command

**sudo mysql -h <ENDPOINT> -u admin -p mydatabase < mydatabase.sql**

These commands allow you to export your existing database, transfer it, and import it into AWS RDS,
completing full data migration.

* View all databases on RDS

- sudo mysql -h (endpoint) -u admin -p 

- password - show databases; 
- use myntra; - show tables; 
- select * from user;


![](./img/data%20migration.png)

![](./img/Data%20migration%20(2).png)


### Conclusion:
The traditional database migration to Amazon RDS was successfully completed and connected through an EC2 instance. This migration helps improve database performance, security, and scalability while reducing manual maintenance. By following the migration steps, the database is now running smoothly and efficiently in the AWS cloud.






