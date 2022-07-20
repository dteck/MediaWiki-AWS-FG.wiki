# Getting Started
Elastic File System (EFS) is a service that lets you store files in a file system that mimics a computer hard drive. The benefit for us is that these can be attached to containers and mimic volumes on the machine. Other storage solutions like S3 buckets cannot be directly attached to our containers.

## Navigate to EFS
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/efs_01.png">
<br>

To navigate to the Virtual Elastic File System options use the search bar at the top of the screen and enter "EFS".
<br>
<br>
The first result will take you to the EFS overview page.
</p>
<br>

## EFS - Add File System
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/efs_02.png">
<br>

The overview page will show any file systems that you have already created. We will want to create a new file system and we can do that by using the "**Create File System**" button on the top right.
<br>
<br>

</p>
<br>
<br>
<br>

### EFS - Add File System - Options
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/efs_03.png">
<br>

You will need to provide a name for you new file system as well as select the Virtual Private Network (VPC) you want it to operate inside of.
<br>
<br>
There will also be a question of how redundant you want your files to be. Using the default of **Standard** means that your files are stored in multiple datacenters in a single region. While the **One Zone** options means that your files live in a single data center. I am going to recommend using standard unless you have a reason to reduce costs or are note concerned with the increased risk of file loss.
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



# Next Steps
With our Elastic File System created we can now move on to <br>
[[Create an Amazon Relational Database Service (RDS) Database]]