# pricing
	- full upfront - more discounts 
	- partial upfront - less discounts
	- no upfront - lesser upfronts 
	
	pay for
		- compute capacity
		- storage 
		- outbound data transfers
	no pay for 
		- inbound data transfers
		
## EC2 instances 
	- On demand instances 
		- compute capacity by the hour and second
		- min 60 secs
	- reserved instances 
		- low / no-upfront payment instances reserved
		- discount on hourly charge for that instance
	- spot instance
		- bid for unused amazon ec2 capacity.
	other considerations 
		- number of instances 
			- provisions multiple instances to handle peak loads 
		- load balancing 
			- use elastic load balancing to distribute traffic
			- monthly cost based on 
				- hours load balancer runs 
				- data load balancer processes

## S3 - pricing based on
	- requests 
		- number of requests 
		- type of requests - different rates for GET requests 
	- Data transfers
		- amount of data transferred out of the amazon s3 region

## EBS
	- volumes : all types charged by the amount provisioned per month. 
	- IOPS : 
		- General Purpose (SSD) : included in price
		- magnetic : charged by number of requests 
		- provisioned IOPS(SSD) : charged by the amount you provision in IOPS.
		
## RDS 
	- clock-hour billing :  resources incur charge when running
	- db characteristics : engine, size & memory class impacts cost.
	- db purchase type : 
		- on-demand db instances are charged by the hour
		- reserved db instances require up-front payment for db instances reserved
		- provision multiple DB instances to handle peak loads. 
		
	provisioned storage
		- no charge for backup storage of up to 100% of db storage.
		- backup storage for terminated db instances billed at GB/month
	Additional storage : backup storage in addition to provisioned storage billed at GB/month.
	
## cloudfront
	- pricing varies across geographic regions
	- based on : requests / data transfer out




	