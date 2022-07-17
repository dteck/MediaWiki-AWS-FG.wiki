# Getting Started
Virtual Private Cloud (VPC) is a service that lets you launch AWS resources in a logically isolated virtual network that you define

## Navigate to VPC
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_01.png">

<br>
To navigate to the Virtual Private Cloud networking options use the search bar at the top of the screen and enter "VPC".
<br>
<br>
The first result will take you to the VPC overview page.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Create a new VPC
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_02.png">

<br>
At the top of the overview page use the "Create VPC" button to start creating a new Virtual Private Cloud.
<br>
<br>
<br>
<br>
<br>
<br>

### Create a new VPC - Settings 1
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_03.png">

<br>

The setup will ask if you want to create just the "VPC Only" or the "VPC and More". <br>
You will want to select "VPC and more" because this will also generate subnets, regions, and an internet gateway. All of these will be required hold our resources and allow traffic to reach them.
<br>
<br>

Next you will be asked to name your VPC with a tag and if you want this tag to be used across all of the resources it creates. I recommend using the auto generate options as it will create a uniform name for the resources in this VPC. 
<br>
<br>

You will then be asked what Internet Protocol range you want to use for this VPC. This is defined using a [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) (Classless Inter-Domain Routing) range. A default will be provided and I reccomedn using this default unless you have a specific reason to adjust this.
<br>
<br>

You will also be asked if you want to include IPv6 blocks. For our purposes this is not necessary and again I would not recommend enabling this unless you have a specific need. 
<br>
<br>

Next you will be asked if you want this VPC to run alongside other VPCs (default) or if you want it to be run on hardware dedicated to you alone (dedicated). I recommend using the default value unless you have a need for dedicated hardware.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

 ### Create a new VPC - Settings 2
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_04.png">

<br>

The next question asks you to select how many [Availability Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html?icmpid=docs_ec2_console#concepts-regions-availability-zones:~:text=Availability%20Zones-,Each,-Region%20has%20multiple) you would like included in this VPC. Availability zones are physically separated data centers in a region. Operating across multiple availability zones allows your services to recover from outages at any one datacenter.
<br>
<br>

You will then be asked how many subnets you would like to create in each of these availability zones. You can select this number for both a set of public subnets (allows public traffic) and private subnets (only allows internal traffic).
<br>
<br>

