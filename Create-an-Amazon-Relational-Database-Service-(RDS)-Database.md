# Getting Started
Relational Database Service (RDS) is a service that lets you run databases on AWS using a variety of database types and management systems. For our purposes we will be using a MySQL instance.

## Navigate to RDS
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_01.png">
<br>

To navigate to the Relational Database Service options use the search bar at the top of the screen and enter "RDS".
<br>
<br>
The first result will take you to the RDS overview page.
</p>
<br>

## Create a Database
<p align="left">
<img src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_02.png">
<br>

The overview page will show you how many if any instances you have running for the various databases offered.
<br>
<br>
Underneath the Resources list you can find the **Create Database** button 
</p>
<br>

### Create a Database - Standard / Easy
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_03.png">
<br>

The first option you are given is to follow the standard or Easy setup for your database. I am going to walk though the standard options but the Easy setup will simply make some decisions on deployment for you.
<br>
<br>

</p>
<br>

### Create a Database - DB engine
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_04.png">
<br>

You will need to select what type of relational Database you want to run and the engine behind it. For our purposes we will use a MySQL database as it is explicitly supported by MediaWiki. you will also be able to select from several available version if you have a preference or a support limitation.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Templates
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_05.png">
<br>

Amazon offers a few deployment templates that you can choose from. These will select some standard deployment options (you can change them as you go through the rest of the setup). Here I am selecting "**Production**" which will attempt to set higher system specs for the underlying database machine as well as higher levels of redundancy. We will be adjusting these to match our use case as we complete the setup.
<br>
<br>

</p>
<br>

### Create a Database - Availability
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_06.png">
<br>

As mentioned above here you can set the redundancy for this database by deploying across multiple availability zones or running a single instance. Here I am choosing to run a single instance as the use case for this DB is not mission critical and downtime would not be detrimental. 
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Settings
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_07.png">
<br>

Here you will be asked to name your database instance as well as set the Administrator username and password. 
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


</p>
<br>

### Create a Database - Instance Specs
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_08.png">
<br>

This is where you set the underlying hardware that will run your database. The template will attempt to set this to a dedicated 4vCPUs and 8GiB of RAM. That would be way more power that we need for our small database that will be serving text. So we can scale that down to a small burstable class which will idle the machine when not in use and then elastically expand its resources as needed to meet demand. 
<br>
<br>
<br>

</p>
<br>

### Create a Database - Storage
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_09.png">
<br>

We will also need to set the storage type and size. You can select solid state drives for higher performance but here we will use magnetic storage and select a small size because again we expect our database to store a small to moderate amount of text and the added latency of magnetic storage is not an issue for us. 
<br>
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Connectivity
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_10.png">
<br>

Here we need to select the VPC and subnet we want to operate this database in. We will select the VPC and group of subnets we created earlier. There is a warning indicating that if we select the wrong VCP we will have to tear this instance down and rebuild a new one to correct that mistake so make this selection carefully. 
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Public Access
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_11.png">
<br>

Much like the S3 storage the default options do not allow public access to your database. We will keep public access disabled because we will be able to connect to our database with other resources we create in our VPC later.
<br>
<br>

You will also need to select the security group you want this to database to operate inside of. Here we will select the security group we created and established our rules for earlier.
<br>
<br>

you are also able to select a specific availability zone if you like. I am leaving it as no preference as either of the availability zones should work just as well for us.
<br>
<br>

The last option is one that lets you specify the port you want the database to run on. I am leaving it as the default of 3306 because this is is what we explicitly allowed in our security group rules. If you have a specific need to change it do not forget to update your security group rules as well. 

</p>
<br>

### Create a Database - Authentication
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_12.png">
<br>

Here you can select how you want your services to authenticate with the database. I am using the default of Password authentication because this is how Mediawiki understands accessing the databases.
<br>
<br>
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Initial DB Name
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_13.png">
<br>

You are able to specify a new Database name and AWS will create a blank DB on this server during setup. If you leave it blank then AWS will not create a new database on the server. We do not need to fill this in as the MediaWiki setup utility will create our database and tables.
<br>
<br>

There is also the option to set the database parameters using default lists. I again left this at the suggested values.
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Backups
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_14.png">
<br>

By default your databases will be backed up. You are able to disable this if you would like but it is not recommended. You are able to set the number of dats worth of backups to keep. Set a backup window to schedule the process outside of your busy times. And you can tell the system to copy any tags to the backups to help you stay organized.
<br>
<br>
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Encryption 
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_15.png">
<br>

Your databases are encrypted by default and you can disable this if you have some need to store it plain. You can also provide your own encryption key or allow Amazon to manage it for you. Here I am lettings Amazon manage the encryption keys for me. 
<br>
<br>
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Logging
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_16.png">
<br>

You can enable or disable logging to monitor your database resource usage as well as logs for auditing, errors, general information, and reports on queries that take excess time. Since this is not critical infrastructure I am leaving the logs minimal. 
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Maintenance 
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_17.png">
<br>

Since the database is "Managed" by Amazon they will perform maintenance for you. You can allow them to roll up minor versions of your database engine as well as set a maintenance window to avoid down time during peak usage times. 
<br>
<br>
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Deletion Protection
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_18.png">
<br>

With this enabled you will not be able to accidentally delete your database without going into the web portal and disabling deletion protection. This is enabled by default for "production" templates. It is also helpful if you will be managing your infrastructure with code. 
<br>
<br>
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Cost Estimate
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_19.png">
<br>

Amazon will look at the options you have selected and give you an estimate of the cost top operate this database for a month. You can use this to help adjust settings if you have budget constraints.
<br>
<br>
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Overview
<p align="left">
<img src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_20.png">
<br>

After a few minutes your Database will be ready and it will appear in the list of DB Instances.
<br>
<br>
<br>
<br>
<br>
<br>

</p>
<br>

### Create a Database - Instance Details
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/rds_21.png">
<br>

Going to the details page for your Database instance you will see a section called **Connectivity and Security**. 
<br>
In this section there is an Endpoint listed. You will want to keep this URL in mind as we will need it later when setting up the MediaWiki instance.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

</p>
<br>

# Next Steps
With the Database created we can move on to<br>
[[Create an Elastic Container Registry (ECR) Repository]]