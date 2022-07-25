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

Here you can add environmental Variables individually or by uploading an environment file. The custom image I created requires three variables to be set.
* S3_CONFIG_BUCKET - This should be set to the name of the S3 bucket you created earlier to hold your configuration files

* S3_CONFIG_FILE - This should be the name of the MediaWiki configuration file that we will generate during setup. The default name is LocalSettings.php

* S3_LOGO_FILE - This should be the name of the PNG image you want to use as the logo that appears in the upper left hand corner of every wiki page (size should be 135x135 pixels) 

<br>
<br>

### Task Definition - Application Environment
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_taskdef_05.png">
<br>

Here you can set the application environment which in our case will be Amazon Fargate as we want this to run on a fully managed serverless infrastructure. 
<br>
<br>

We want the container to run on Linux and x64 and unless you have a specific reason to change this I recommend leaving it as is. 
<br>
<br>

finally you specify the number of virtual Processors the container will use as well as how much ram to allocate for the containers. Since this is fairly lightweight and I don't expect too much traffic to a single container I am selecting a single CPU with 2GB of ram. 
</p>
<br>
<br>
<br>
<br>

### Task Definition - Container Size and Task Roles
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_taskdef_06.png">
<br>

If you were running a service that used more than one container you could specify how you want the resources allocated across the containers. But since we are only using one I am passing over this option.
<br>
<br>

What we do want to make sure to do is to select the IAM role we created earlier for our **Task Role**. The task role will attach our IAM role to the container allowing it to access our S3 bucket that will hold our configuration files.
<br>
<br>

The Network mode will not be available to select if you are using Fargate to run the container. It will be locked to AWSVPC
</p>
<br>
<br>
<br>
<br>
<br>

### Task Definition - Storage
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_taskdef_07.png">
<br>

Here you will be asked how much storage you want the container to have. By default each container gets 21Gb of ephemeral storage. That means that once the container resets anything saved to it disappears. That is not how we want our uploaded files to operate so we need to attach the Elastic File system we created earlier. You can use the Add volume button to open the options for attaching the EFS. 
<br>
<br>

You will want to select **Bind Mount** as the volume type and then enter the name of the File system you created earlier. In my case I names it **Wiki-Images**. 
<br>
<br>

With the mounting type and name of the EFS set we need to tell Amazon where to attach it inside of our container. This is called a Mounting point. We tell it the Container we want this volume attached to Here is it the one container we specified above called wiki. We tell it that we want to attach the one volume we just named called Wiki-Images (called Source volume). Next we need to give it a path inside of our container to attach to. This is specified in the custom image as "**/var/www/html/imagesLink**" so be sure to mount to that location (called Container Path) . Finally we need to tell Amazon that this is **NOT **read only. We want to be able to read and write to this volume. 
</p>
<br>
<br>


### Task Definition - Monitoring
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_taskdef_08.png">
<br>

Here Amazon offers us a way to monitor our tasks with several different services and logging levels. There may be additional costs for enabling the logging but I do still recommend it as it will help in identifying any errors that may occur later.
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
<br>
<br>
<br>
<br>
<br>
<br>

### Task Definition - Tags
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/ecs_taskdef_09.png">
<br>
As always you are able to add tags to this resource to help you identify it if you are setting up large numbers of resources.
<br>
<br>
</p>

# Next Steps
With our Task Definition created we can move on to <br>
[[Create an Elastic Container Service (ECS) Service]]