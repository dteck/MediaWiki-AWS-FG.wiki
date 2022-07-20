# Getting Started
Identify and Access Management (IAM) Users and Roles define who and what services are allowed to access your resources. 

## Navigate to IAM
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/iam_01.png">
<br>

To navigate to the Identify and Access Management options use the search bar at the top of the screen and enter "IAM".
<br>
<br>
The first result will take you to the IAM overview page.
</p>
<br>

## Access Management - Users Overview
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/iam_02.png">
<br>

Navigating to the Users option on the left hand menu takes you to a list of Users for your account.
<br>
On the top right hand side of the screen there is a blue Add Users button that you can use to create new users.
<br>
<br>

Here we will create a user for using with the Amazon Web Service Command Line Interface ([AWS CLI](https://aws.amazon.com/cli/))
<br>

</p>
<br>

### Access Management - Users - Add User
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/iam_03.png">
<br>

When adding a user you will need to specify a name and what type of credential you want them to have.
<br>
<br>
Since we intend to use this user for accessing AWS by the command line we will select the <br> "**Access Key**" type. This will not allow this user to log into to the AWS webpage but will allow them to send commands from the command line.

</p>
<br>
<br>

### Access Management - Users - Attaching Permissions
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/iam_04.png">
<br>

You will need to specify what resources you want this user to be able to access. You can add the new user to groups, copy existing users permission levels, or select the access rights individually. Here I am selecting Administrator rights so that I can create and remove all resources from the command line. Note that this can be potentially dangerous and best practice is to limit the level of access to only what is strictly necessary. 
<br>
<br>

</p>
<br>

### Access Management - Users - Tags
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/iam_05.png">
<br>

You are able to attach tags to user accounts to help identify them as belonging to resources or projects. Here I am leaving the tags blank.
<br>
<br>

</p>
<br>

### Access Management - Users - Review and Create
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/iam_06.png">
<br>

You will be asked to review the options you have set before finally creating the new user. This all looks good so we go ahead and create our commandline user.
<br>
<br>

</p>
<br>
<br>
<br>
<br>
<br>
<br>

## Access Management - Roles
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/iam_08.png">
<br>

With our user created we next need to create a Role that will allow our container to access the file storage we will set up later.
<br>
<br>
To do this we use the left hand menu to navigate to **Roles**. You can think of roles as permissions that can be assigned to resources to allow them to interact with our resources. In this case we want to create a role that is able to read from a [Simple Storage System (S3) bucket](https://aws.amazon.com/s3/) 
<br>
<br>

</p>
<br>

### Access Management - Roles - Trusted Entities
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/iam_09.png">
<br>

you will be asked to select and entity type. In our case we want to have one Amazon service (Elastic Container Service) talk to another amazon service (S3) so we will select the AWS service type.
<br>
<br>

You will then be asked to select a use case. Here we want to select the option for Elastic Container Service Task. 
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

</p>
<br>

### Access Management - Roles - Add Permissions
<p align="left">
<img src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/iam_10.png">
<br>

Like with Users you will need to select the permissions you want to grant to the Role. The list is quite long so I suggest using the search bar and entering a keyword like "**S3**" to narrow the list to permissions that are relevant. Here we will select the **AmazonS3ReadOnlyAccess** permission so that we can set up our containers to read from S3 buckets.
<br>
<br>

</p>
<br>

# Next Steps
With our Users and Roles created we can now move on to creating actual resources.<br>
[[Create a Simple Storage Service (S3) Bucket]]