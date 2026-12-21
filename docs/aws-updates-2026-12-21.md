# AWS documentation updates - 2026-12-21

Total updates: 24

## api-gateway

- [API Portal](https://docs.aws.amazon.com/apigateway/latest/developerguide/history.html) — published 2026-11-23T19:00:00+00:00
  
  API Portal discovers the APIs running behind API Gateway REST APIs, Application Load Balancer, and CloudFront across your AWS account or your             organization in AWS Organizations, evaluates their security posture, and lets you publish documentation portals for them.             For more information, see <a href="https://docs.aws.amazon.com/apigateway/latest/developerguide/apiportal.html">API Portal</a>.


## bedrock

- [Amazon Bedrock now supports Claude Haiku 5.5 through India geographic cross-Region inference](https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-claude-haiku-india-cris/) — published 2026-12-15T08:00:00+00:00
  
  <p>Amazon Bedrock now offers Claude Haiku 5.5 through India geographic cross-Region inference in the Asia Pacific (Mumbai) and Asia Pacific (Hyderabad) Regions. With India geographic cross-Region inference, inference requests are processed within India, helping customers in regulated industries and the public sector meet data residency requirements.</p> <p>Claude Haiku 5.5 is designed for fast, cost-effective performance in high-volume applications, including customer service, content moderation

- [OpenAI GPT-6.3 Astra is generally available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-gpt-6-3-astra-on-amazon-bedrock/) — published 2026-12-11T18:54:00+00:00
  
  <p>Today, AWS announces the general availability of OpenAI GPT-6.3 Astra, the new flagship model for complex coding, visual design, and professional work, on Amazon Bedrock. The successor to GPT-6.2 Astra, it's smarter, faster, and designed to carry context across revisions, collaborate with less direction, and complete more challenging professional work across coding, visual design, engineering, finance, legal, tax, and data analysis workflows. </p>  <p>Use GPT-6.3 Astra for demanding projects


## cloudformation

- [Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/) — published 2026-12-11T16:56:00+00:00
  
  <p><a href="https://aws.amazon.com/rds/aurora/dsql/">Amazon Aurora DSQL</a> now supports AWS CloudFormation for change data capture (CDC) streams. With the new AWS::DSQL::Stream resource, you can manage CDC streams as code, in the same stack as your cluster and its Kinesis target.</p>  <p>A CDC stream delivers committed changes to a Kinesis data stream in your account, as one JSON record for each row with a net change. Using a CloudFormation template, you can pass the Aurora DSQL stream ARN and


## cloudwatch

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

- [T9g burstable performance instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/DocumentHistory.html) — published 2026-11-20T19:00:00+00:00
  
  Added documentation for T9g burstable performance instances, the latest-generation AWS Graviton5-based burstable instances. For more information, see <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-performance-instances.html">Burstable performance instances</a>, <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-credits-baseline-concepts.html">Key concepts for burstable performance instances</a>, <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGu

- [Capacity Manager supportability checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/DocumentHistory.html) — published 2026-10-28T19:00:00+00:00
  
  Updated documentation for Amazon EC2 Capacity Manager real-time supportability 					checks, fulfillment metrics, and capacity check quotas, including the 						<code class="code">--instance-requirements-with-metadata</code> attribute input. For more 					information, see <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-manager.html">EC2 Capacity 						Manager</a>.


## ecs

- [Amazon ECS-optimized Windows Server 2016 Full AMI end of support](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-optimized_windows_AMI.html#ecs-optimized-ami-variants) — published 2026-12-17T19:00:00+00:00
  
  The Amazon ECS-optimized Windows Server 2016 Full AMI reaches its end of support date on January 12, 2027. Added guidance to move container instances to the Windows Server 2025, 2022, or 2019 Amazon ECS-optimized AMIs.


## eventbridge

- [Amazon EKS now publishes cluster lifecycle events to Amazon EventBridge](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-eks-event-notifications-eventbridge/) — published 2026-12-14T22:30:00+00:00
  
  <p><a href="https://aws.amazon.com/eks/">Amazon Elastic Kubernetes Service (Amazon EKS)</a> now publishes events to Amazon EventBridge when you create, update, or delete a cluster, and when Amazon EKS updates your cluster’s platform version or automatically upgrades its Kubernetes version. These events help cluster administrators and platform teams monitor cluster changes, alert the right owners, and respond automatically, without polling Amazon EKS APIs.</p>  <p>As part of managing your cluster


## lambda

- [Updated durable functions read quotas](https://docs.aws.amazon.com/lambda/latest/dg/lambda-releases.html) — published 2026-11-04T19:00:00+00:00
  
  Updated documentation for the read API request quotas for Lambda durable functions. For more information, see <a href="https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html">Lambda quotas</a>.


## rds

- [Amazon RDS supports MySQL 8.4.13.R5 and 9.7.4.R3](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/WhatsNew.html) — published 2026-12-16T19:00:00+00:00
  
  You can now use the RDS patch versions MySQL 8.4.13.R5 and 9.7.4.R3, which 					include the security fixes from the Oracle Critical Security Patch Update - 					November 2026. For more information, see <a href="https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MySQL.Concepts.VersionMgmt.html#MySQL.Concepts.VersionMgmt.Supported.Minor">MySQL minor versions on Amazon RDS</a>.

- [Amazon RDS reports snapshot storage charges at per-snapshot granularity](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/WhatsNew.html) — published 2026-11-01T19:00:00+00:00
  
  Amazon RDS now attributes snapshot storage charges to each snapshot individually 					in AWS Cost Explorer and your AWS Cost and Usage Report. The 					<code class="code">ResourceId</code> field shows the Amazon RDS snapshot ARN, or the Amazon RDS cluster 					snapshot ARN for Multi-AZ DB cluster snapshots. Your pricing and overall charges 					are unchanged. To group snapshot charges by instance, apply cost allocation tags to 					your snapshots. For more information, see <a href="https://docs.

