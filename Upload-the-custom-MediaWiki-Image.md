# Getting Started
We have set up our container registry and connected our docker installation to it. Now we need to either pull the AWS Fargate Custom MediaWiki image from DockerHub or build it ourselves. Then upload it to our registry.

## Downloading (Pulling) from Dockerhub
To pull the image from the [DockerHub](https://hub.docker.com/r/dteck04/mediawiki-amazon) you can use the following command
```
docker pull dteck04/mediawiki-amazon
```

### Tag the Image
In order to upload the image to our container registry we need to rename it with the URI of our registry. Docker calls names Tags and you can use the following command to rename the image.
<br>
```
docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

### Example
Mark sure to use the URI of your container registry as the new image name. The tag after the colon can be anything you like I am using "Latest" as it is a common naming convention. 
<br>
```
docker tag dteck04/mediawiki-amazon:latest 6----------2.dkr.ecr.us------2.amazonaws.com/wiki:latest
```
<br>

## Build the image from source
You can get the Dockerfile and shell scripts from this GitHub repository that will allow you to build this image yourself. <br>
[MediaWiki Amazon Fargate](https://github.com/dteck/MediaWiki-AWS-FG) <br>
<br>
you can use the following command to build the image from your command prompt. As long as your working directory is the same as where you saved the Dockerfile and shell scripts. 
```
docker build -t [AWS Account ID].dkr.ecr.[Region].amazonaws.com/wiki:latest .
```

## Upload (Push) The Custom Image
To upload the image it first needs to have the name set to the URI of your container registry. Then you can use the following command to send it up to your registry.
```
docker push [AWS Account ID].dkr.ecr.[Region].amazonaws.com/wiki:latest
```



# Next Steps
Now that we have created the custom image and uploaded it to the container registry we can move on to <br>
[[Create an Elastic Container Service (ECS) Cluster]]