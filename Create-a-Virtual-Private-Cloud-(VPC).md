# Getting Started
Virtual Private Cloud (VPC) is a service that lets you launch AWS resources in a logically isolated virtual network that you define

## Navigate to VPC
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_01.png">
<br>

To navigate to the Virtual Private Cloud networking options use the search bar at the top of the screen and enter "VPC".
<br>
<br>
The first result will take you to the VPC overview page.
</p>
<br>

## Create a new VPC
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_02.png">
<br>

At the top of the overview page use the "Create VPC" button to start creating a new Virtual Private Cloud.
</p>
<br>
<br>

### Create a new VPC - Settings 1
<p align="left">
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
</p>
<br>
<br>

### Create a new VPC - Settings 2
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_04.png">
<br>

The next question asks you to select how many [Availability Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html?icmpid=docs_ec2_console#concepts-regions-availability-zones:~:text=Availability%20Zones-,Each,-Region%20has%20multiple) you would like included in this VPC. Availability zones are physically separated data centers in a region. Operating across multiple availability zones allows your services to recover from outages at any one datacenter.
<br>
<br>

You will then be asked how many subnets you would like to create in each of these availability zones. You can select this number for both a set of public subnets (allows public traffic) and private subnets (only allows internal traffic).
<br>
<br>

You will also be able to create [Network Address Translation (NAT) gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) for the private subnets. You can use a NAT gateways to allow instances in private subnets connect to services outside your VPC but external services wont be able to initiate connections with those instances
<br>
<br>

You can also create [VPC Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html?ref=wellarchitected#:~:text=VPC%20endpoints-,A,-service%20consumer%20creates) which are resources that allow you to connect your VPC to other AWS services using private IP addresses. By default an S3 endpoint is created and I recommend leaving this option set unless you have a specific need to change it.
<br>
<br>
The last options are for Domain Name systems (DNS). They are enabled by default and they allow AWS to assign names to the IP addresses of your resources and direct traffic using those names. I recommend leaving these enabled unless you have a specific need to disable them.
</p>
<br>
<br>

### Create a new VPC - Map of Resources
<p align="left">
<img src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_05.png">
<br>

The right hand side of the screen will show you a map of the VPC and its resources you are creating as you select your options. This is just to help you visualize and understand the structure of your VPC. with all of your options set and this map showing your layout you can click the Create VPC buttn at the bottom of the page.
</p>

## VPC Overview
<p align="left">
<img src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_06.png">
<br>

With the VPC created you can now go to the VPC overview page and see a list of the resources available to you.
<br>
<br>

For the next steps we will focus on the Network Access Control Lists (ACLs) and the Security Groups.
</p>
<br>

## Network ACL
<p align="left">
<img src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_acl_01.png">
<br>

From the Network ACL details page you can see the list of rules for what is and is not allowed to access your VPC. By default all traffic is blocked. To update this to allow all traffic (shown here) we need to edit the Inbound and Outbound rules.
</p>
<br>
<br>


### Network ACL - Update Inbound and Outbound Rules
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_acl_02.png">
<br>

To edit the rules use the Actions button in the top right corner of the screen. It will show a dropdown menu with options for editing the Inbound and Outbound rules.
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

### Network ACL - Adding and Removing Rules
<p align="left">
<img src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_acl_03.png">
<br>

To add a new rule use the **Add New Rule** button at the bottom of the page. <br><br>
You will then need to fill in the following options
* Type: **All Traffic**
* Source: **0.0.0.0/0**
* allow/deny: **Allow**
<br>

This tells the Access control list that you want to allow all traffic types from anywhere on the internet to talk to your resources inside of the VPC. Don't let this scare you as you will still be able to filter out traffic using your security groups which will be much more restrictive.
</p>
<br>

## Security Groups
<p align="left">
<img src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_sg_01.png">
<br>

For our security groups we will want to again edit our Inbound and Outbound rules but here we will only want to allow 
* HTTP (port 80) from anywhere (0.0.0.0/0)
* HTTPS (port 443) from anywhere (0.0.0.0/0)
* MYSQL/Aurora (port 3306) originating from inside the security group ([security group name])

</p>

### Security Groups - Edit Rules
<p align="left">
<img align="left" src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_sg_02.png">
<br>

Like the ACL pages the Inbound and Outbound rules can be edited by using the **Action **button in the top right corner.

</p>

<br>
<br>
<br>
<br>
<br>
<br>

### Security Groups - Add Rules
<p align="left">
<img src="https://raw.githubusercontent.com/dteck/MediaWiki-AWS-FG/main/github_wiki_images/vpc_sg_03.png">
<br>

Here again you can use the Add Rule button in the bottom left and you will need to fill in
* **Type**: The type of traffic you want to allow (HTTP, HTTPS, MYSQL)
* **Source**: Where the traffic is coming from (0.0.0.0/0 and the Security Group itself)

# Next Steps
With these networking resources created and the ACL and Security Group permission set you can now move on to <br>
[[Create Identity and Access Management (IAM) Users and Roles]]