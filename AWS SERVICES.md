***#AUTO SCALING GROUP#***



1\. What is AWS Auto Scaling?

\-> AWS auto scaling automatically adjusts the capacity of resources according to the application demand.

\-> Which occurred as:

&#x20;  -> Scale Out: Increase resources when demand increases

&#x20;  -> Scale In: Decreases resources when demand decreases

\-> Main Purpose of the Auto Scaling is to maintain the availability, performance and cost efficiency.



2\. What is a Scaling Plan?

&#x20;  Scaling plan is the configuration that manages scaling instructions for multiple AWS resources, such as resources belonging to one application.

&#x20;  It helps configure scaling strategies centrally rather than managing each scalable resource independently.



3\. Important components and terminology

|Component|Meaning|
|-|-|
|Auto Scaling Group|Manages resources of EC2 instances.|
|Desired Capacity|Default No. Maintain ASG|
|Minimum Capacity|Lowest permitted for resource capacity.|
|Maximum Capacity|Highest no. possible for resource capacity.|
|CloudWatch|Monitors Metrics and provides scaling data.|
|Scaling Policy|Defines when and how capacity changes.|
|Target Policy|Maintains a selected metric near a target value.|
|Predictive Policy|Forecasts future demand using historical metrics.|
|Dynamic Scaling|Responds to current resource utilization.|
|Resource Discovery|Finds scalable resources automatically.|
|Cooldown|Allows time for pervious scaling activity to take effect.|
|Instance Warmup|Time before a newly launched instance contributes to scaling metrics.|
|Service-Linked|IAM role that allows AWS services to perform actio0ns on your behalf.|



4\. Types of Auto Scaling



A. Dynamic Scaling

\- Responds to real-time changes in workload.

\- Uses metrics such as CPU utilization and throughput.

\- Can use target tracking scaling policies.

\- Example: CPU utilization exceeds the target, so additional EC2 capacity is added.



B. Predictive Scaling

\- Uses historical workload metrics to forecast future demand.

\- Schedules scaling actions before expected traffic increases.

\- Useful for predictable traffic patterns, such as daily peak hours.

\- The guide describes analysis of up to 14 days of historical load data, with at least 24 hours required, to forecast two days ahead.



C. Scheduled Scaling

\- Changes capacity according to a predefined schedule.

\- Example: Increase capacity before business hours.



5\. Scaling Strategies



|Strategy|Target Utilization|Purpose|
|-|-|-|
|Optimize for Availability|40%|Prioritizes available capacity.|
|Balance Availability and Cost|50%|Balances performances and cost.|
|Optimize for Cost|70%|Prioritizes lower resource cost.|



6\. Practical Implementation



Prerequisites:

\- An existing EC2 Auto Scaling Group.

\- At least one EC2 instance launched in the group.

\- CloudWatch metrics enabled.

\- Appropriate IAM permissions.



1\. Open AWS Console.

2\. Search for AWS Auto Scaling.

3\. Select Scaling Plans and choose Get Started.

4\. Discover resources using:

&#x20;  - CloudFormation Stack

&#x20;  - Resource Tags

&#x20;  - EC2 Auto Scaling Groups

5\. Select the required Auto Scaling Group.

6\. Choose a scaling strategy.

7\. Configure minimum and maximum capacity.

8\. Enable Dynamic Scaling.

9\. Enable Predictive Scaling if required.

10\. Review and create the Scaling Plan.

11\. Monitor scaling activities and forecasts.

VPC