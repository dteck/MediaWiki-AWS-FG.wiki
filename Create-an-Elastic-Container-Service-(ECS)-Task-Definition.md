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

## Navigate to Task Definitions
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_taskdef_01.png">
<br>

On the left hand menu below **Clusters **is an option to go to **Task Definitions**. Clicking on that takes you to the Task Definition overview page. where you will be able to see all task definitions you have created.
<br>
<br>

As well as create new task definitions using the Create button. 
</p>
<br>
<br>

### Task Definition - Name
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_taskdef_02.png">
<br>

You will be asked to name your task definition. It will have to be unique among your task definitions. You will be able to make revisions to the definition later but the name will remain the same.
<br>
<br>

</p>
<br>
<br>
<br>

### Task Definition - Container Image and Port
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_taskdef_03.png">
<br>

You will need to specify the container image you want this task to run. This is where the name and URI of our custom image is used. for MediaWiki the port you want to send requests to is port 80. This is a standard web traffic port. 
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
<br>

### Task Definition - Environmental Variables
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_taskdef_04.png">
<br>

---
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
<br>