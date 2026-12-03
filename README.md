# AWS-LOAD-BALANCER
# EX 6B AWS LOAD BALANCER
## NAME: SATHISH H
## REG NUMBER: 212225240142
## AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

## ALGORITHM
### Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

### Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

### Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

### Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.

### Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.
### Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

## OUTPUT
<img width="1366" height="768" alt="Screenshot 2026-12-03 134430" src="https://github.com/user-attachments/assets/d5bd8cf4-9b67-410f-ba04-57a8edd71257" />
<img width="1366" height="768" alt="Screenshot 2026-12-03 134950" src="https://github.com/user-attachments/assets/6b69322f-0cd4-4d59-aa9f-cf0435a4060d" />
<img width="1366" height="768" alt="Screenshot 2026-12-03 135236" src="https://github.com/user-attachments/assets/90314ab9-3ba1-44ce-88fb-9ba01661fe45" />
<img width="1366" height="768" alt="Screenshot 2026-12-03 135712" src="https://github.com/user-attachments/assets/8244dc90-73b7-4672-9f83-a9b5882f5a06" />
<img width="1366" height="768" alt="Screenshot 2026-12-03 135821" src="https://github.com/user-attachments/assets/38ffa172-7f1d-441b-90ab-fbec0ecd301b" />
<img width="1366" height="768" alt="Screenshot 2026-12-03 133600" src="https://github.com/user-attachments/assets/18cb87a2-e2d6-4e1d-a350-5015dffa51b6" />
<img width="1366" height="768" alt="Screenshot 2026-12-03 133833" src="https://github.com/user-attachments/assets/72b05fad-f064-4c85-bed2-65ac99d32dc4" />
<img width="1366" height="768" alt="Screenshot 2026-12-03 133936" src="https://github.com/user-attachments/assets/bdc1d52d-5ccb-443a-8799-22ec754635fe" />
<img width="1366" height="768" alt="Screenshot 2026-12-03 133952" src="https://github.com/user-attachments/assets/9cbd6f16-917b-4827-898a-09e84e44a430" />
<img width="1366" height="768" alt="Screenshot 2026-12-03 134203" src="https://github.com/user-attachments/assets/f2bc51be-6341-4d82-99cf-b0c35b1f5c28" />

