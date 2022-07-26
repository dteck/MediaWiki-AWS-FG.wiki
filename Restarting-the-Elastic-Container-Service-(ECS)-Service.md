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

## Navigate to the Service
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

## Edit the Service
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_restart_01.png">
<br>

From the Service overview page we want to use the **Edit Service** button in the top right to tell Amazon we want to update our service.
<br>
<br>
<br>
<br>
<br>

## Edit the Service - Force Redeployment
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_restart_02.png">
<br>

Here we will be given options to change hose the service is delivered. We do not want to make any changes to this. We simply want to open the **Deployment Options** menu and select **Force New Deployment**. With this selected pressing the Update button at the bottom of the page will cause amazon to restart our service and our containers. 
<br>
<br>

Since we have now uploaded our configuration files the container should read them from our S3 bucket and instead of displaying a setup page when visiting the public URL there should be either a Login page if you set the wiki to private or the welcome page for your new wiki. 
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

## Landing Page
This is the page you should see (only with your logo) if you have set the wiki to private <br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/new_wiki1.png?raw=true" width="321" height="296">
<br>
<br>
This is the page you should see (only with your logo) once you have logged into your private wiki or if your page is public <br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/new_wiki2.png?raw=true" width="414" height="311">

## Home
[[Home]]