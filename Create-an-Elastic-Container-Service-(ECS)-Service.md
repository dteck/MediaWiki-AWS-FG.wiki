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

### Deploy Service - Load Balancing
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_06.png">
<br>

If you would like you can specify a load balancer to manage traffic coming to your service. since we did not create one and we do not expect heavy traffic for this project I am going to set this to **None**
<br>
<br>

### Deploy Service - Networking
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_07.png">
<br>

Keeping with the networking we are asked to specify what Virtual Private Cloud (VPC) we want this service to operate inside of. Here we are going to select the VPC we created earlier. We will also need to specify what subnets we want to allow this service to use. Here I selected both of the public subnets that we created. 
<br>
<br>

We will also need to select a Security Group and again I am using the security group we created earlier. Otherwise traffic will not be able to reach our service without updating the rules.
<br>
<br>

The last option is to indicate that we want this service to have a public IP. This is important as this is how users will be able to reach our webpage. so we want this to be enabled. 
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

### Deploy Service - Tags
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_08.png">
<br>

As with most resources the last option is to include tags if you need to help you keep your resources organized.
<br>
<br>
<br>
<br>
<br>
<br>

### Deploy Service - Navigate to the Service
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_10-1.png">
<br>

From the cluster overview page you will now be able to see your service listed under the services tab. Clicking on this will take you to the services Overview page.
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

### Deploy Service - Service Overview
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_09.png">
<br>

On the service overview page you will be shown performance metrics for your service. We want to navigate to the **Configuration and Tasks** tab which will show us the tasks that are being run by our service.
<br>
<br>

Clicking on the running task will take you to the task overview page.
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

### Deploy Service - Task Overview
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_service_10.png">
<br>

On the task overview page you will be shown information about the status of your task, the configuration, and importantly the network information. What we want to look for is the **Public IP** which will be listed on the right hand side of the screen.
<br>
<br>

This IP address is how people will be able to connect to our wiki pages. There is also a link that will open this public IP in a new tab. Clicking on that will take us into the next section where we can configure our wiki
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Next Steps
[[Setting Up your Wiki]]