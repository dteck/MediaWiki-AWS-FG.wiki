# Getting Started
Elastic Container Service (ECS) Services are instructions for how to take your task definitions and the underlying containers and actually deploy them. 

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

## Navigate to Task Services
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_01.png">
<br>

On the left hand menu select **Clusters** and on the right hand side of the screen you should see the cluster you created earlier. Clicking on that takes you to the Cluster overview page. where you will be able to see and create services within that cluster.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Cluster Overview
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_02.png">
<br>

The Cluster overview page shows all of the running services and tasks for the cluster as well as gives you the option to deploy new services or tasks. In our case we want to deploy a service so we will use the **Deploy** button on the Services tab 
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

### Deploy Service - Environment
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_03.png">
<br>

Amazon will already knows that you are attempting to deploy the service inside of the cluster you were reviewing so this option will be filled in for you. 
<br>
<br>

The next part of the setup allows you to specify if you want to use a Capacity strategy or use launch type.
* With a capacity provider strategy, your tasks are distributed in one or across multiple capacity providers.
* When specifying a launch type, your tasks are launched directly on either Fargate or on the Amazon EC2 instances that you have manually registered to your clusters.
<br>
<br>

for our purposes it does not make much difference so I left it as the default of Capacity Provider and then set the capacity provider to fargate. It will also ask you to set a base and weight which can be left at 0 and 1. These are used if you are using more than one capacity provider and want to balance the loads across them. 
<br>
<br>

you will also be asked what version you want to use as your launcher. This is the runtime environment for your container and unless you have a specific need I recommend leaving it as "latest"

<br>
<br>

### Deploy Service - Deployment Configuration
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_04.png">
<br>

You will now be asked about your deployment configuration we want to launch our container as a service because it will be serving pages rather than performing a single task and shutting down. We will also be asked to select the task definition we want this service to use. Which will be the definition we created earlier. We will use the latest revision of that definition and we will also name our service.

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

### Deploy Service - Number of Tasks
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_05.png">
<br>

Here we will set how many tasks we want to run as well as minimum and maximum percentages. These are used to guide things like shutting down and restarting your containers. With the default of 100 minimum you are saying you want one task to always be available and with the 200 maximum you are telling Amazon it is ok to start a second task instance and make sure it is running before shutting down the old task instance. 

<br>
<br>
<br>
<br>
<br>
<br>
<br>

### Deploy Service - Number of Tasks
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_06.png">
<br>

Here we will set how many tasks we want to run as well as minimum and maximum percentages. These are used to guide things like shutting down and restarting your containers. With the default of 100 minimum you are saying you want one task to always be available and with the 200 maximum you are telling Amazon it is ok to start a second task instance and make sure it is running before shutting down the old task instance. 

<br>
<br>
<br>
<br>
<br>
<br>