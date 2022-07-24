# Getting Started
We need to connect our docker installation to our elastic container registry so that we can upload our custom images to it.
<br>
<br>

## Get and Install Docker
Use this link to get the latest version of Docker and follow its Installation Instructions.  <br>
[Get Docker](https://docs.docker.com/get-docker/)
<br>
<br>

## Login Command
Use the following command to have the AWS command line interface retrieve your ECR key and send it to the login command for docker.
```
aws ecr get-login-password --region region | docker login --username AWS --password-stdin [AWS Account ID].dkr.ecr.[Region].amazonaws.com
```
Note that you want to replace the "**AWS Account ID**" with your account ID and the "**Region**" with the region your ECR is located in. This is the URI that we copied earlier when setting up the ECR
<br>
<br>

### Example Output
```
C:\>aws ecr get-login-password | docker login --username AWS --password-stdin 6-------2.dkr.ecr.us-east-2.amazonaws.com/wiki
Login Succeeded

Logging in with your password grants your terminal complete access to your account.
For better security, log in with a limited-privilege personal access token. Learn more at https://docs.docker.com/go/access-tokens/
```
<br>
<br>


# Next Steps
Now that you have the Docker connected to your container registry you can move on to <br>
[[Upload the custom MediaWiki Image]]