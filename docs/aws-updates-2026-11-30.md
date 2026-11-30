# AWS documentation updates - 2026-11-30

Total updates: 21

## api-gateway

- [API Portal](https://docs.aws.amazon.com/apigateway/latest/developerguide/history.html) — published 2026-11-23T19:00:00+00:00
  
  API Portal discovers the APIs running behind API Gateway REST APIs, Application Load Balancer, and CloudFront across your AWS account or your             organization in AWS Organizations, evaluates their security posture, and lets you publish documentation portals for them.             For more information, see <a href="https://docs.aws.amazon.com/apigateway/latest/developerguide/apiportal.html">API Portal</a>.


## bedrock

- [Amazon Bedrock Guardrails announces stateful guardrails in gated preview](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/) — published 2026-11-29T17:00:00+00:00
  
  <p>Amazon Bedrock Guardrails now offers stateful guardrails in gated preview for multi-turn chat assistants and AI agents. Stateful guardrails evaluate each request with the application’s system prompt and the relevant session history, not only the current message. Your application sends its system prompt and the earlier turns. Amazon Bedrock Guardrails selects the context that matters for each turn.&nbsp;<br /> The preview includes two checks on the InvokeGuardrailChecks API. Stateful Prompt at

- [Amazon Bedrock AgentCore Runtime adds x86 support](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-x86-support/) — published 2026-11-29T16:00:00+00:00
  
  <p>Today, Amazon Bedrock AgentCore Runtime v2 supports agents built for x86 (x86_64). Until now, agents on Runtime had to run on ARM64, so teams whose agents depend on x86-native code (such as compiled libraries, vendor binaries, or tools with no ARM64 build) had to cross-compile and re-validate their images before deploying. Those agents now run unchanged, with the same hardware-isolated microVM sessions and consistent cold-start times as other Runtime v2 agents.</p>  <p>Runtime v2 also gives a

- [Amazon Bedrock adds bedrock-runtime endpoint support for OpenAI Daybreak Red in AWS GovCloud (US)](https://aws.amazon.com/about-aws/whats-new/2026/11/gpt-daybreak-red-runtime-govcloud/) — published 2026-11-24T21:27:00+00:00
  
  <p>Eligible customers can now access OpenAI’s specialized cybersecurity models Daybreak Red: GPT-5.6 Cyber through the bedrock-runtime endpoint on Amazon Bedrock in AWS GovCloud (US).<br /> <br /> Daybreak Red is designed for advanced, authorized tasks such as vulnerability research, exploit reproduction, and mitigation development. For these tasks, a lower refusal threshold, matched by stronger identity verification, monitoring, and access controls, improves the speed and depth of an investigat

- [AWS WAF announces automated discovery and protection for LLM, MCP, and A2A endpoints using Amazon Bedrock Guardrails](https://aws.amazon.com/about-aws/whats-new/2026/11/waf-ai-endpoint-discovery-protection/) — published 2026-11-23T18:47:00+00:00
  
  <p>Automated AI endpoint discovery and protection are now generally available, enabling you to discover language model (LLM), Model Context Protocol (MCP), and Agent2Agent (A2A) endpoints behind Amazon API Gateway, Application Load Balancers, and Amazon CloudFront across your AWS Organization and protect them using AWS WAF.</p>  <p>Discovery is available through the new API Gateway API Portal, which recognizes the AI endpoints among the APIs it discovers automatically from traffic logs and servi


## cloudformation

- [AWS CloudFormation and CDK expand AWS-managed proactive controls for data protection and business continuity](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/) — published 2026-11-30T06:00:00+00:00
  
  <p>AWS CloudFormation and AWS CDK now support 88 new AWS-managed proactive controls for data protection and business continuity. The controls help your developers and AI agents that deploy with CloudFormation and AWS CDK prevent common deployment mistakes, such as deleting data or disrupting a running application. AWS already offers proactive controls that you can enable to check security and compliance requirements. The new controls are built from the checks AWS runs on its own infrastructure a


## cloudwatch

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


## lambda

- [Updated durable functions read quotas](https://docs.aws.amazon.com/lambda/latest/dg/lambda-releases.html) — published 2026-11-04T19:00:00+00:00
  
  Updated documentation for the read API request quotas for Lambda durable functions. For more information, see <a href="https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html">Lambda quotas</a>.


## rds

- [Amazon RDS reports snapshot storage charges at per-snapshot granularity](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/WhatsNew.html) — published 2026-11-01T19:00:00+00:00
  
  Amazon RDS now attributes snapshot storage charges to each snapshot individually 					in AWS Cost Explorer and your AWS Cost and Usage Report. The 					<code class="code">ResourceId</code> field shows the Amazon RDS snapshot ARN, or the Amazon RDS cluster 					snapshot ARN for Multi-AZ DB cluster snapshots. Your pricing and overall charges 					are unchanged. To group snapshot charges by instance, apply cost allocation tags to 					your snapshots. For more information, see <a href="https://docs.

