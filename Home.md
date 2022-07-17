# Background
These pages will walk though how to set up a Wikipedia style (Media Wiki) page on Amazon Web Services (AWS).

Media wiki the organization that maintains the underlying code for Wikipedia offers the source code to anyone who wants to use it. They also package their code into docker images so people can spin up containers with minimal set up. This project takes those images and modifies them so that they can be run stateless on AWS Fargate Instances instead of being run on dedicated virtual machines.

# Setup Process
The way that Amazon structures its resources can feel a little complicated when just starting out. To help keep things clear all of the steps for setting up the resources and the wiki have been broken out into separate pages. An overall system diagram is also available here.
<br><br>

# Infrastructure Setup
System Diagram: [MediaWiki on AWS Fargate System Diagram](https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/MediaWiki-AWS-SystemDiagram.png)
<br>
* [[Create a Virtual Private Cloud (VPC)]] <br>
* [[Create Identity and Access Management (IAM) Users and Roles]] <br>
* [[Create a Simple Storage Service (S3) Bucket]] <br>
* [[Create an Elastic File Storage (EFS) Volume]] <br>
* [[Create an Amazon Relational Database Service (RDS) Database]] <br>
* [[Create an Elastic Container Registry (ECR) Repository]] <br>
* [[Installing and configuring the Amazon Command Line Interface (CLI)]] <br>
* [[Log into ECS from Docker]] <br>
* [[Upload the custom MediaWiki Image]] <br>
* [[Create an Elastic Container Service (ECS) Cluster]] <br>
* [[Create an Elastic Container Service (ECS) Task Definition]] <br>
* [[Create an Elastic Container Service (ECS) Service]] <br>
* [[Setting Up your Wiki]] <br>
* [[Uploading Wiki Configuration Files]] <br>
* [[Restarting the Elastic Container Service (ECS) Service]] <br>

