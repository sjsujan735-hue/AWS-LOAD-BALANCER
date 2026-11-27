# AWS-LOAD-BALANCER
# EX 6B AWS LOAD BALANCER
## NAME:Sujan S
## REG NUMBER: 21222522018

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
<img width="1901" height="917" alt="Screenshot 2026-11-26 151118" src="https://github.com/user-attachments/assets/224a70de-097a-401b-a74d-ebc115b2cb8e" />
<img width="1892" height="912" alt="Screenshot 2026-11-26 151605" src="https://github.com/user-attachments/assets/57138176-63a0-41fa-99d6-4ea200e91c15" />
<img width="1888" height="902" alt="Screenshot 2026-11-26 152319" src="https://github.com/user-attachments/assets/a7f7e2db-3472-45f2-a9ec-51d97d1ad153" />
<img width="1890" height="910" alt="Screenshot 2026-11-26 152406" src="https://github.com/user-attachments/assets/68e55f3b-33bf-43a4-99d2-3beb0c0de7b8" />

  <img width="1891" height="907" alt="Screenshot 2026-11-26 153004" src="https://github.com/user-attachments/assets/39ecaa26-f769-4dc2-b5fa-a8deb1d4ab3d" />
<img width="1891" height="911" alt="Screenshot 2026-11-26 153255" src="https://github.com/user-attachments/assets/9531b111-ab89-447f-9998-d6f8f3745b9c" />
<img width="1911" height="957" alt="Screenshot 2026-11-26 153503" src="https://github.com/user-attachments/assets/007f5d24-71b7-48d2-be04-9f3bf0439fe2" />
<img width="1905" height="912" alt="Screenshot 2026-11-26 154530" src="https://github.com/user-attachments/assets/aee9afbc-3ab9-4d5f-91c1-eccd9e0a766c" />
<img width="1905" height="960" alt="Screenshot 2026-11-26 155033" src="https://github.com/user-attachments/assets/bfe0e499-c31d-4d8c-afc9-159a9e0d3f88" />





















## RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.
