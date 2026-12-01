# Practice 8 – Observability, Operations and Cost

**Student:** Alikhan Alybayev  
**University:** Kazakh-British Technical University  
**Course:** Cloud Application Development  
**AWS Region:** Europe (Stockholm) – eu-north-1  

## 1. Objective

The objective of this practice is to configure AWS monitoring,
logging, alerting, distributed tracing, and cost management
using Amazon CloudWatch, AWS Lambda, Amazon SNS, AWS X-Ray,
and AWS Budgets.

## 2. Custom CloudWatch Metric

A custom metric was published using the AWS CLI.

Configuration:

- Namespace: CourseProject/Orders
- Metric name: OrdersPlaced
- Unit: Count
- Value: 1
- Dimension 1: Stage=prod
- Dimension 2: Route=/orders

Command:

```bash
aws cloudwatch put-metric-data \
  --namespace CourseProject/Orders \
  --metric-name OrdersPlaced \
  --unit Count \
  --value 1 \
  --dimensions Stage=prod,Route=/orders
```

Result: The custom metric was successfully displayed
in Amazon CloudWatch.

## 3. CloudWatch Logs Insights

A Lambda function named Practice8Test was created
using the Node.js runtime.

Log group:

`/aws/lambda/Practice8Test`

The function generates structured JSON logs for
successful executions and intentional test errors.

Logs Insights query for analyzing errors by type:

```sql
fields @timestamp, @message
| parse @message /"errorType"\s*:\s*"(?<type>[^"]+)"/
| filter ispresent(type)
| stats count(*) as errorCount by type
| sort errorCount desc
```

The query groups application errors by their type
and calculates the number of occurrences.

## 4. CloudWatch Alarm and SNS Notification

A CloudWatch alarm was created to monitor Lambda errors.

Configuration:

- Alarm name: Practice8-Lambda-Errors-Alarm
- Namespace: AWS/Lambda
- Function: Practice8Test
- Metric: Errors
- Statistic: Sum
- Period: 1 minute
- Threshold: Greater than 0
- Datapoints to alarm: 1 out of 1
- Notification service: Amazon SNS

The following test event was used to generate
an intentional Lambda error:

```json
{
    "forceError": true
}
```

Result: The CloudWatch alarm successfully transitioned
to the ALARM state.

After testing, the Lambda function was executed
with the following event:

```json
{
    "forceError": false
}
```

This allowed the function to execute successfully again.

## 5. CloudWatch Dashboard

Dashboard name: Practice8-Dashboard

The dashboard contains five monitoring widgets:

| Category | Metric |
|---|---|
| Traffic | Invocations |
| Errors | Errors |
| Latency | Duration |
| Saturation | ConcurrentExecutions |
| Alarm | Practice8-Lambda-Errors-Alarm |

The dashboard provides a centralized view of
Lambda performance, errors, traffic, and resource usage.

Dashboard configuration file: `dashboard.json`

## 6. AWS X-Ray Tracing

Lambda service tracing was enabled for Practice8Test.

The Lambda function was invoked multiple times
to generate trace data.

The Trace Map displayed the following three nodes:

1. Client
2. Practice8Test – Lambda Context
3. Practice8Test – Lambda Function

Result: AWS X-Ray successfully collected traces
and displayed the request execution path.

The Client node represents the request source,
rather than a separate AWS service.

## 7. AWS Cost Budget

A monthly cost budget was successfully created
using AWS Budgets.

Configuration:

- Budget name: Practice8-Monthly-Budget
- Budget type: Cost budget
- Period: Monthly
- Budget amount: 10 USD
- Scope: All AWS services
- Alert 1: Actual cost exceeds 50% (5 USD)
- Alert 2: Actual cost exceeds 100% (10 USD)
- Email verification: Verified
- Budget health status: Healthy

Result: The budget and both cost alert thresholds
were successfully configured.

## 8. Cleanup

The following cleanup actions are required:

- Set CloudWatch log retention to 14 days.
- Remove any temporary 100% sampling rules, if created.
- Remove unnecessary dashboards, if created.
- Preserve the required screenshots and dashboard JSON.

## 9. Evidence

The following files provide evidence of the practice:

- Custom metric screenshot
- Logs Insights query screenshot
- CloudWatch alarm in ALARM state screenshot
- SNS subscription confirmation screenshot
- CloudWatch dashboard screenshot
- AWS X-Ray Trace Map screenshot
- Individual trace details screenshot
- AWS Budget configuration screenshot
- dashboard.json

## 10. Conclusion

During this practice, I configured AWS observability
and cost management tools.

I published a custom CloudWatch metric, configured
Lambda logging, tested an error alarm, created a
monitoring dashboard, enabled AWS X-Ray tracing,
and configured a monthly cost budget.

This practice helped me understand how AWS services
can be monitored, how application errors can be
detected, and how cloud costs can be controlled
through budget notifications.