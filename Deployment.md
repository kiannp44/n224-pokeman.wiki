Domain: pokeman.cf
Subdomain: readme.pokeman.cf

## **1. Deployment Manager- Notes and Setup**
1. For my equipment I have decided to go with AWS and successfully created an account

## **2. Deployment Manager Notes:**
Options for deployment: 
     1. AWS
     2.Raspberry pi 400
-Deployment guide, build on wiki on github, project on issues 
-Be 4 bullets in 
-If using Rasberry Pi: Version to make sure have git, service file to make sure web server is always alive and runs
     Engine x, reverse proxy 
-Ip address separated by dots, 2^8 is 256 
-Use Cerbot to secure webpage 

## **3. AWS EC2**
Steps:
     1. Choose an Amazon machine 
          -An AMI is a template that contains the software configuration required to launch your instance.
     2: Choose an Instance Type
          -Amazon EC2 provides a wide selection of instance types optimized to fit different use cases. Free Tier Option
     3. Configure Instance Details Stick with default. 
     4. Add Storage Stick with default. 
     5. Add Tags
          -Tag your Amazon EC2 resources. 
     6. Configure Security Group
          -A security group is a set of firewall rules that control the traffic for your instance.

     7. Review Instance Launch
Before leaving ADMIN session on AWS go to EC2 running instances and find your IPV4 address.



