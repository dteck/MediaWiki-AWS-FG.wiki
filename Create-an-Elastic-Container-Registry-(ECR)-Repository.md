# Getting Started
Elastic Container Registry (ECR) Repository is a service that lets you store container images inside of your AWS account. This gives your resources a place to pull these images from when starting up.

## Navigate to ECR
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/reg_01.png">
<br>

To navigate to the Elastic Container Registry options use the search bar at the top of the screen and enter "Reg".
<br>
<br>
The first result will take you to the ECR overview page.
</p>
<br>

## Create a New Repository
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/reg_02.png">
<br>

On the left hand side of the screen there is a menu item for "**Repositories**" this will take you to a list showing all repositories you have created. From the details page you will be able to **Create Repository**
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

### Create a New Repository - Settings
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/reg_03.png">
<br>

You will be asked to set the repository to either public or private. I recommend private unless you have a need for sharing your images.
<br>
<br>

You will also be asked to put in a name and it will show you the URL that will lead to your repository. 
<br>
<br>

You can also set Tag Immutability. This means that when you upload an image with the same tags it will not overwrite it.
<br>
<br>
<br>
<br>

</p>
<br>

### Create a New Repository - Scan
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/reg_04.png">
<br>

You can enable image vulnerability scanning. Amazon will check your uploaded images to make sure there are no known security issues.
<br>
<br>
<br>
<br>

</p>
<br>

### Create a New Repository - Encryption
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/reg_05.png">
<br>

You can enable image encryption to mitigate any potential leaks. The images I am creating are already sanitized and so I am not enabling this.
<br>
<br>
<br>
<br>

</p>
<br>

## Create a New Repository - List of Repositories
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/reg_06.png">
<br>

Once the repository is created you will be able to see it listed on the overview page along with the URI. You will want to make note of the URI as we will need it later for creating our services.
<br>
<br>
<br>
<br>

</p>
<br>

# Next Steps
With the Container Registry created we can move on to <br>
[[Installing and configuring the Amazon Command Line Interface (CLI)]]