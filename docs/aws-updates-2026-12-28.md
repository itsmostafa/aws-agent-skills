# AWS documentation updates - 2026-12-28

Total updates: 25

## api-gateway

- [API Portal](https://docs.aws.amazon.com/apigateway/latest/developerguide/history.html) — published 2026-11-23T19:00:00+00:00
  
  API Portal discovers the APIs running behind API Gateway REST APIs, Application Load Balancer, and CloudFront across your AWS account or your             organization in AWS Organizations, evaluates their security posture, and lets you publish documentation portals for them.             For more information, see <a href="https://docs.aws.amazon.com/apigateway/latest/developerguide/apiportal.html">API Portal</a>.


## bedrock

- [Daybreak Red: GPT-6.2 Cyber from OpenAI is now available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-cyber-6-2-amazon-bedrock/) — published 2026-12-21T16:00:00+00:00
  
  <p>Starting today, eligible customers can access Daybreak Red: GPT-6.2 Cyber from OpenAI on Amazon Bedrock. GPT-6.2 Cyber is a part of Daybreak, the cyber defense initiative from OpenAI that gives defenders governed access to frontier AI for cybersecurity work. Daybreak Red: GPT-6.2 Cyber is built for advanced security tasks.&nbsp;</p>  <p>GPT-6.2 Cyber helps defenders determine which vulnerabilities can actually be exploited, so they can prioritize remediation. In OpenAI's November preview, GPT


## cloudwatch

- [Increased PromQL query time range and documented lookback limit](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html) — published 2026-12-24T19:00:00+00:00
  
  You can now query up to 31 days of data in a single PromQL request, up from 30           days. A query can also read up to 24 hours of data before the start of the request           window for range selectors, subqueries, and offsets. To learn more, see <a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-PromQL.html#CloudWatch-PromQL-Limits">PromQL limits and restrictions</a> in the <em>Amazon CloudWatch User Guide</em>.

- [Amazon EC2 tag fields in flow logs from telemetry rules](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/telemetry-config-rules.html) — published 2026-12-11T19:00:00+00:00
  
  Amazon CloudWatch telemetry enablement rules can now create Amazon Virtual Private Cloud (Amazon VPC) flow logs that           record the tags of the Amazon Elastic Compute Cloud (Amazon EC2) resources behind each flow. Add the           <code class="code">$<span>{</span>interface-tag}</code>, <code class="code">$<span>{</span>instance-tag}</code>, or <code class="code">$<span>{</span>asg-tag}</code>           fields (and their <code class="code">-2</code> variants) to the log format, and use th

- [CloudWatchReadOnlyAccess policy update](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html) — published 2026-11-24T19:00:00+00:00
  
  CloudWatch added the <code class="code">aidevops:ListAgentSpaces</code> permission to the <a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/managed-policies-cloudwatch.html#managed-policies-cloudwatch-CloudWatchReadOnlyAccess">CloudWatchReadOnlyAccess</a> managed policy, so that you can view the agent spaces in           AWS DevOps Agent from CloudWatch investigations when you hand off an investigation to AWS DevOps Agent. For           more information, see <a href="https:

- [CloudWatchReadOnlyAccess policy update](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html) — published 2026-11-23T19:00:00+00:00
  
  CloudWatch added the <code class="code">cloudwatch:StartMonitoringAssessment</code> permission to the           <a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/managed-policies-cloudwatch.html#managed-policies-cloudwatch-CloudWatchReadOnlyAccess">CloudWatchReadOnlyAccess</a> managed policy, so that users with this policy can           start a CloudWatch Recommendations assessment. For more information, see <a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monit

- [CloudWatchFullAccessV2 policy update](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html) — published 2026-11-23T19:00:00+00:00
  
  CloudWatch added the <code class="code">aidevops:ListAgentSpaces</code> permission to the <a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/managed-policies-cloudwatch.html#managed-policies-cloudwatch-CloudWatchFullAccessV2">CloudWatchFullAccessV2</a> managed policy, so that you can view the agent spaces in           AWS DevOps Agent from CloudWatch investigations when you hand off an investigation to AWS DevOps Agent. For           more information, see <a href="https://do

- [Increased maximum PromQL query time range](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html) — published 2026-11-19T19:00:00+00:00
  
  CloudWatch increased the maximum time range for a PromQL query from 7 days to 30 days for           all accounts. The limit description now explains how the time range is measured. For           more information, see <a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-PromQL.html#CloudWatch-PromQL-Limits">PromQL limits and restrictions</a>.

- [CloudWatchFullAccessV2 policy update](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html) — published 2026-11-18T19:00:00+00:00
  
  CloudWatch updated the <code class="code">kms:DescribeKey</code> permission in the <a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/managed-policies-cloudwatch.html#managed-policies-cloudwatch-CloudWatchFullAccessV2">CloudWatchFullAccessV2</a> managed policy so that you can also use it for requests           that CloudWatch makes on your behalf, in addition to requests from CloudWatch Logs. The permission still           applies only to keys in your own account. For more

- [OTel Container Insights changes in add-on version 7.0.0](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html) — published 2026-11-12T19:00:00+00:00
  
  Version 7.0.0 of the Amazon CloudWatch Observability Amazon EKS add-on and Helm chart removes           duplicate series, deprecated attributes, and some generated labels from OTel Container           Insights metrics. For more information, see <a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/container-insights-eks-otel.html#container-insights-eks-otel-upgrade-v7">Upgrading OTel Container Insights to version 7.0.0</a>.

- [CloudWatchInternetMonitorServiceRolePolicy policy update](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/DocumentHistory.html) — published 2026-11-11T19:00:00+00:00
  
  Internet Monitor added the <code class="code">ec2:DescribeSecondaryNetworks</code> permission to the <a href="https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-IM-permissions.html#security-iam-awsmanpol-CloudWatchInternetMonitorServiceRolePolicy">CloudWatchInternetMonitorServiceRolePolicy</a> managed policy, so that Internet Monitor can           retrieve information about Amazon EC2 secondary networks in your account and monitor internet           traffic for those resou


## dynamodb

- [Auto scaling quota guidance](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DocumentHistory.html) — published 2026-11-17T19:00:00+00:00
  
  Added information about how throughput quotas affect DynamoDB auto scaling, so you can set table and index capacity within your per-table and account-level quotas. For more information, see <a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/AutoScaling.html">Managing throughput capacity automatically with DynamoDB auto scaling</a>.

- [Secondary index quotas](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DocumentHistory.html) — published 2026-11-11T19:00:00+00:00
  
  Added information about secondary index quotas, including the maximum base table size for creating a global secondary index without additional allowlisting. For more information, see <a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ServiceQuotas.html">Quotas in Amazon DynamoDB</a>.

- [DynamoDB bulk put items is now available](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DocumentHistory.html) — published 2026-11-05T19:00:00+00:00
  
  You can now use bulk put items to load data from Amazon S3 into an existing DynamoDB                     table without consuming read or write capacity on that table. Bulk put items                     offers two performance tiers, Standard and Accelerated, to match your workload                     requirements. For more information, see <a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BulkPutItems.HowItWorks.html">DynamoDB bulk put items: how it works</a>.

- [Bulk put items CloudTrail events](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DocumentHistory.html) — published 2026-11-05T19:00:00+00:00
  
  Added information about CloudTrail logging for bulk put items operations, which                     records the <code class="code">StartBulkPutItems</code> management event and                         <code class="code">BulkPutItems</code> data service events. For more information, see                         <a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BulkPutItems.Considerations.html">Bulk put items considerations, quotas, and permissions</a>.

- [Increased vector index quota](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DocumentHistory.html) — published 2026-10-26T19:00:00+00:00
  
  Updated documentation for the per-table vector index quota, which you can now                     increase to a maximum of 20 vector indexes per table. For more information, see                         <a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ServiceQuotas.html">Quotas in                         Amazon DynamoDB</a>, <a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ddb-strands-storage.html">Using                         DynamoDB as a stora


## ec2

- [Maximum rules for security groups](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html#security-group-max-rules) — published 2026-12-18T19:00:00+00:00
  
  You can now set the maximum number of rules (MaxRules) for individual security 					groups. You can also associate security groups that have different rule limits with 					the same network interface.

- [T9g burstable performance instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/DocumentHistory.html) — published 2026-11-20T19:00:00+00:00
  
  Added documentation for T9g burstable performance instances, the latest-generation AWS Graviton5-based burstable instances. For more information, see <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-performance-instances.html">Burstable performance instances</a>, <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-credits-baseline-concepts.html">Key concepts for burstable performance instances</a>, <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGu

- [Capacity Manager supportability checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/DocumentHistory.html) — published 2026-10-28T19:00:00+00:00
  
  Updated documentation for Amazon EC2 Capacity Manager real-time supportability 					checks, fulfillment metrics, and capacity check quotas, including the 						<code class="code">--instance-requirements-with-metadata</code> attribute input. For more 					information, see <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-manager.html">EC2 Capacity 						Manager</a>.


## ecs

- [Amazon ECS-optimized Windows Server 2016 Full AMI end of support](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-optimized_windows_AMI.html#ecs-optimized-ami-variants) — published 2026-12-17T19:00:00+00:00
  
  The Amazon ECS-optimized Windows Server 2016 Full AMI reaches its end of support date on January 12, 2027. Added guidance to move container instances to the Windows Server 2025, 2022, or 2019 Amazon ECS-optimized AMIs.


## eks

- [AWS managed policy updates](https://docs.aws.amazon.com/eks/latest/userguide/security-iam-awsmanpol.html) — published 2026-12-23T19:00:00+00:00
  
  Added <code class="code">ec2:ValidateSecurityGroupQuotasForInterface</code> permission in <code class="code">AmazonEKSLoadBalancingPolicy</code>. Amazon EKS Auto Mode Controller can now validate security group quota limits while creating a load balancer and updating a security group.

- [AWS Support access to Amazon EKS cluster metadata](https://docs.aws.amazon.com/eks/latest/userguide/support-metadata-access.html) — published 2026-12-22T19:00:00+00:00
  
  Added a new page that describes the read-only Kubernetes object metadata AWS Support can access when you open an Amazon EKS support case, what AWS Support can and can’t see, and the scope and limitations.


## lambda

- [Updated durable functions read quotas](https://docs.aws.amazon.com/lambda/latest/dg/lambda-releases.html) — published 2026-11-04T19:00:00+00:00
  
  Updated documentation for the read API request quotas for Lambda durable functions. For more information, see <a href="https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html">Lambda quotas</a>.


## rds

- [Amazon RDS supports MySQL 8.4.13.R5 and 9.7.4.R3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/WhatsNew.html) — published 2026-12-16T19:00:00+00:00
  
  You can now use the RDS patch versions MySQL 8.4.13.R5 and 9.7.4.R3, which 					include the security fixes from the Oracle Critical Security Patch Update - 					November 2026. For more information, see <a href="https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MySQL.Concepts.VersionMgmt.html#MySQL.Concepts.VersionMgmt.Supported.Minor">MySQL minor versions on Amazon RDS</a>.

- [Amazon RDS reports snapshot storage charges at per-snapshot granularity](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/WhatsNew.html) — published 2026-11-01T19:00:00+00:00
  
  Amazon RDS now attributes snapshot storage charges to each snapshot individually 					in AWS Cost Explorer and your AWS Cost and Usage Report. The 					<code class="code">ResourceId</code> field shows the Amazon RDS snapshot ARN, or the Amazon RDS cluster 					snapshot ARN for Multi-AZ DB cluster snapshots. Your pricing and overall charges 					are unchanged. To group snapshot charges by instance, apply cost allocation tags to 					your snapshots. For more information, see <a href="https://docs.

