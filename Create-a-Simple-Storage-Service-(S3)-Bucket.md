# Getting Started
Simple Storage Service (S3) is a service that lets you hold files in AWS that can either be used by other resource in your cloud or made public and accessed from anywhere on the web. We will be using it to hold configuration files that our containers will load when they start up. The files and the S3 buckets will be private and only accessible by our containers in our cloud. 

## Navigate to S3
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/s3_01.png">
<br>

To navigate to the Simple Storage Service options use the search bar at the top of the screen and enter "S3".
<br>
<br>
The first result will take you to the S3 overview page.
</p>
<br>
<br>
<br>

## S3 - Add Bucket
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/s3_02.png">
<br>

The overview page will show any file storage "buckets" you have created. since we want to keep our configuration files separate from any other files we will cerate a new bucket. 
<br>
<br>

</p>
<br>
<br>
<br>

### S3 - Add Bucket - Name and Region
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/s3_03.png">
<br>

You will be asked to add a name for your bucket. This name needs to be unique across AWS S3.
<br>
<br>

You will also be asked to select a region. It is important to put this in the same region you will be running your containers so you minimize any latency as well as avoid paying for data movement between regions.
<br>
<br>

</p>
<br>
<br>
<br>
<br>

### S3 - Add Bucket - Object Ownership
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/s3_04.png">
<br>

You can create buckets that are shared across multiple AWS accounts. And require specific Access Control Lists. We will be disabling ACLs for our bucket since we intend to only have our own services use this storage.
<br>
<br>

</p>
<br>

### S3 - Add Bucket - Public Access
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/s3_05.png">
<br>

By default all buckets have public access disabled. We will keep this access disabled as we do not want any of the configuration files to be accessed publicly.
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

### S3 - Add Bucket - Versioning
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/s3_06.png">
<br>

Here we will disable versioning. Because if we update the configuration files we do not want old versions saved in the bucket that may either cause confusion or hold credentials.
<br>
<br>

</p>
<br>

### S3 - Add Bucket - Tags
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/s3_07.png">
<br>

You can add tags to identify resources that belong together. Here I am leaving this blank
<br>
<br>

</p>
<br>
<br>
<br>

### S3 - Add Bucket - Encryption
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/s3_08.png">
<br>

Here you can select if you would like the objects in the bucket to be encrypted when stored. I recommend enabling this options unless you have a specific reason not to.
<br>
<br>

</p>
<br>

### S3 - Add Bucket - Object Lock
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/s3_09.png">
<br>

You can enable Object Locking which means once it is written it cannot be deleted for a specified or indefinite amount of time. We do not want to use this for our purposes.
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

# Next Steps
With our S3 bucket now created we can move on to <br>
[[Create an Elastic File Storage (EFS) Volume]]