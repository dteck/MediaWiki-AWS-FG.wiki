# Getting Started
Elastic Container Service (ECS) Clusters are how the container service separates projects and are necessary for launching services and tasks.

## Navigate to ECS
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_01.png">
<br>

To navigate to the Elastic Container Service (ECS) options use the search bar at the top of the screen and enter "ECS".
<br>
<br>
The first result will take you to the ECS overview page.
</p>
<br>

## Overview
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_02.png">
<br>

The overview page will show any clusters you have already created as well as give you the option to create new clusters.
<br>
<br>

</p>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

### Create Cluster - Name
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_03.png">
<br>

The overview page will show any clusters you have already created as well as give you the option to create new clusters.
<br>
<br>

</p>
<br>
<br>

### Create Cluster - Networking
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_04.png">
<br>

You will need to select the Virtual Private Cloud (VPC) you want your containers to operate in. As well as select what subnets the cluster is allowed to operate inside of. Here I am selecting the VPC we set up earlier and all of the public subnets for that VPC. 
<br>
<br>

</p>
<br>
<br>
<br>
<br>
<br>

### Create Cluster - Infrastructure
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_05.png">
<br>

The Elastic Container Service is able to launce containers in several different ways. you can launch them serverless (you don't manage the underlying host, Amazon does), you can run them on dedicated Virtual Machines (EC2 Instances), or you can specify your own external instances. 
<br>
<br>

I am going to be using the Serverless (Fargate) launch type because our images are configured to run statelessly meaning that all data is stored externally and they do not require the persistence you can get from using Virtual Machines. 

</p>
<br>

### Create Cluster - Monitoring
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_06.png">
<br>

You can enable monitoring for your cluster which will give you more detail about their operation. Since this is a non critical system we will not be enabling this. However it can be helpful for debugging.
<br>
<br>

</p>
<br>
<br>

### Create Cluster - Tags
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_07.png">
<br>

Here you can add tags to help group your cluster with other resources if you like.
<br>
<br>

</p>
<br>
<br>

# Next Steps
With our container service cluster created we can move on to <br>
[[Create an Elastic Container Service (ECS) Task Definition]]