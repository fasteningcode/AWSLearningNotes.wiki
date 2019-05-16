Key services 

# Application Load Balancer 
		- under the elastic load balancer service 
		- why use ? 
			- host micro services in containers and route using a single application load balancer 
		-listeners : is a process that checks for connection requests using the protocol and port, rules determine how the load balancer routes requests 
		-Target : is a destination for traffic based on the established listener rule
		-Target Group : each target group routes requests to one or more registered targets using the protocol and port number specified. a target can be registered with multiple target groups. health checks can be configured on a per target group basis.
		
		- creating a load balancer 
			- Load Balancers > Create Load Balancer > Application Load Balancer > Create > name = alb-test > add lister http 80 & 442 > click next > configure security group > configure routing >  name = demo1
			> register targets > add instances - add to registered > review > 
			
		- create another target group 
			- Target groups > create target group > 
		- changing the lister 443 to demo2 
			- view / edit rules under listeners
				- edit and change demo1 to demo2
	
# Auto Scaling
		- to ensure that correct number od ec2 instances are available to handle the load of your application.
		- will auto scale depending in the requests 
		- Scaling : in/out - depending on conditions like CPU utilization / time etc 
		- Components of auto-scaling 
			- Launch Configuration : what (which AMI(amazon machine group),Instance Type, Security Groups, Roles )
			- Auto Scaling Group  : where (VPC, Load Balancer, Max/min Instances, )
			- Auto Scaling Policy  : when (scheduled / on-demand, scale in/out policy)
			eg CPU Utilization >=80
		- Auto Scaling > Auto Scaling Groups > create auto scaling group > GetStarted 
		> choose AMI > Choose launch configuration > Give name, > next > next configure security group > Review > Create Launch configuration > choose the existing launch configuration(ec2-demo)
		- It will take automatically to auto scaling group 
			- specify the group name , group size eg : 2 > next Configure Scaling policies > choose subnet > click configure scaling policies > click next : configure notifications > next : configure tags > review > create auto scaling group.
	
# Route 53
		- DNS service - to route end users to end points. these end points could be an application. 
		- eg : when you type fasteningcode.com on browser (client)> it's taken to ISP > Amazon Route 53 and > it will return the IP back to the client.  
		- how to use 
			- use the existing ec2 instance and copy the IP address.
			- route 53 > created hosted zone > enter the domain name> create > then the hosted name will be created.
			- Click create record set > name = www, value = ip of the ec2 instance. > then choose the policy = Simple 
			- just type nslookup fasteningcode.com in PS then it will return ip of the ec2 instance. 
			- so DNS resolution can be done on basis of simple routing strategy or based on Geo-Location / failover / weighted round robin / latency based / multi-value answer. 
	
# RDS(Relational Database Service)
		- challenges of RDS
			- Server maintenance and energy foot print
			- s/w install and patches 
			- db backups and availability 
			- limits on scalability 
			- data security 
			- os install and patches
		- basic building block is DB instance - isolated DB environment than can contain multiple user created databases.
	
# AWS Lambda 
		- event driver server-less computing platform
	
# AWS Elastic Beanstalk
		- is an easy to use service for deploying and scaling web apps and services. 
		- platform as a service
		- allows quick deployment of application
		- reduces mgmnt complexity 
		- create app > upload version > launch env > manage env > upload version
		- how to ? 
			- Elastic Beanstalk > Create a web app > fill in details 
	
# SNS (Simple Notification Service)
		- Flexible, fully mangaged pub / sub messaging and mobile communication service. 
		- co-ordinates the delivery of messages to subscribing end points and clients.
		- easy to setup, operate and send reliable communications. 
		- decouple and scale micro-services, distributed systems and server-less applications. 
		- SNS can notify - AWS Lambda / HTTP/s / Amazon SQS 
		- SNS mobile notifications can notify subscribers like Baidu, ADM, APNS etc. 
		- Get started 
			- SNS > Create a topic name > policy : everyone , subscribe : everyone 
			- creating topic won't be enough, need a subscription service 
			- create subscription >  Protocol - Email , endpoint - aadhi@fasteningcode.com > click create subscription
			- then confirm the email 
		- usage 
			- s3 bucket > select amazing-bucket-name > click properties > events > name = SNSdemo, select events eg : all objects create events , Send to - SNS Topic, SNS = SNS demo then click save. 
			- it can be tested by creating a file / folder in the s3 bucket. 
	
# Cloud Watch
		- monitors the AWS resources and applications.
			- collect & track metrics 
			- collect & monitor log files 
			- set alarms 
			- automatically reacts to changes 
		- eg : can monitor - CPU utilization, Status check failes , page view count etc. 
		- cloud watch can send SNS Email notification / Auto Scaling. 
		- use cases : take a snapshot of an EBS volume on a schedule / log s3 object level operations using cloudwatch events. 
		- components 
			- metrics - data about the performance of the systems. 
			- alarms - watches a single metric. performs one or more actions
			- events - near real-time stream of system events that describe changes in AWS resources. 
			- logs - monitors & troubleshoot systems and applications using existing log files. 
			- dashboards 
	
# Cloud front
		- is a CDN that delivers data, videos, apps & API's to customers globally with low latency, high transfer speeds. 
		- integrated with AWS , S3, Load Balancing / EC2 instances. 
		- Getting Started 
		- CDN > Create Distribution > Web > 
		- use cases 
			- static assets caching
			- live & on-demand video streaming
			- security & DDoS protection
			- dynamic & customized content
			- API accelaration 
			- software distribution
		- eg :US - Singapore server - latency ~ 400 ms, but when Cloud front enables ~ <100ms.
		
# Cloud formation
		- can create dev stack / prod stack using cloud formation
		- Infrastructure as code
		- simplifies the task of repeatedly and predictably creating groups of related resources that power your applications. 
		- fully managed service. can create, update & delete resources in stacks. 
		- template file ? is a text file in JSON or YAML forma, with resources to provision & self-documenting environment. 
		- Get Started ? 
			- Cloud Formation > create stack > then click design template > then add ec2:vpc > then add cidrBlock to properties > then click the create stack icon. 
				{
					"Resources": {
						"EC2VPC54ETY": {
							"Type": "AWS::EC2::VPC",
							"Properties": {"CidrBlock" :"10.0.0.0/16" }
						}
					}
				}
			- then click next > name = VPC2, click next > click next > then click create then it will be showed on cloud formation
			- to see that on vpc > search and click VPC > 
			
			
	
		
		
		
		
		
		
			
		
			
			