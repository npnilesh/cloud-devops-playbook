# Lambda Billing Control: Automated Function Pause via Concurrency Settings

**Date**: May 18, 2025

## Automating AWS Lambda Cost Control with Budget Alerts + IAM Access Best Practices

Cloud costs out of control—fast. Especially during development or testing phases, it’s easy to trigger unintended Lambda executions that rack up thousands in charges before anyone notices. This post introduces a **two-part architecture** to proactively control costs and limit developer permissions without pointing fingers.

### ✅ Goal:
* Automatically **pause Lambda functions** when budget thresholds are exceeded.
* Implement **secure IAM access controls** to limit potential misuse or mistakes.

---

## ⚙️ Part 1: Lambda Billing Control Architecture

![Architecture](assets_lambda/image_2_1.png)

### 💡 Problem:
You deploy several Lambda functions for a project. A test or loop causes continuous invocation. Since no alerting or throttling is configured, AWS bills start increasing silently. This is common in dev environments where cost-monitoring is often an afterthought.

### 🛠️ Solution: Auto-Throttle Lambda with AWS Budget Alerts
When your budget exceeds a limit, automatically pause the backend Lambda functions using **Reserved Concurrency = 0**, which blocks all invocations.

### 🔄 How It Works:
**Step-by-Step Flow:**
1. **AWS Budgets** triggers an alert when the cost threshold is breached.
2. **Amazon SNS** sends the notification to a subscriber Lambda function.
3. **Lambda (Cost Controller)** receives this message and calls `PutFunctionConcurrency` to set the target Lambda function’s **reserved concurrency to zero**, preventing further execution.
4. Execution details are logged in **Amazon CloudWatch Logs** for transparency.

---

## 🔧 Setup Instructions

### ✅ Step 1: Target Lambda Functions
Identify the current Lambda functions used for the development environment that you plan to stop.

### ✅ Step 2: IAM Permissions
Attach this inline policy to the Lambda’s execution IAM Role.
Create the `lambda-cost-controller-Policy` and attach it to the `lambda-cost-controller-Role`.
```json
{
 "Version": "2012-10-17",
 "Statement": [
  {
   "Effect": "Allow",
   "Action": "lambda:PutFunctionConcurrency",
   "Resource": [
    "arn:aws:lambda:eu-north-1:YOUR_ACCOUNT_ID:function:authLambda",
    "arn:aws:lambda:eu-north-1:YOUR_ACCOUNT_ID:function:paymentLambda",
    "arn:aws:lambda:eu-north-1:YOUR_ACCOUNT_ID:function:emailLambda",
    "arn:aws:lambda:eu-north-1:YOUR_ACCOUNT_ID:function:orderLambda"
   ]
  },
  {
   "Effect": "Allow",
   "Action": [
    "logs:CreateLogGroup",
    "logs:CreateLogStream",
    "logs:PutLogEvents"
   ],
   "Resource": "*"
  }
 ]
}
```

### ✅ Step 3: Create lambda-cost-controller

![Create Function 1](assets_lambda/image_3_1.png)
![Create Function 2](assets_lambda/image_3_2.png)

* Go to **Lambda → Create function**
* **Runtime**: Python (3.9)
* **Name**: `lambda-cost-controller`
* **Attach an IAM Role**: `lambda-cost-controller-Role`
* **Deploy Lambda Code** (Python 3.9):

```python
import json
import boto3

lambda_client = boto3.client('lambda')

def lambda_handler(event, context):
    # List of Lambda functions to disable
    target_functions = [
        'authLambda',
        'paymentLambda',
        'emailLambda',
        'orderLambda'
    ]
    
    print(f"Received event: {json.dumps(event)}")
    results = []
    
    for function_name in target_functions:
        try:
            lambda_client.put_function_concurrency(
                FunctionName=function_name,
                ReservedConcurrentExecutions=0
            )
            msg = f"Disabled Lambda function: {function_name}"
            print(msg)
            results.append(msg)
        except Exception as e:
            err = f"Error disabling {function_name}: {e}"
            print(err)
            results.append(err)
            
    return {
        'statusCode': 200,
        'body': json.dumps(results)
    }
```

### ✅ Step 4: Create SNS Topic

![SNS Topic](assets_lambda/image_6_1.png)

* Go to **Amazon SNS → Create topic**
* **Type**: Standard
* **Name**: `lambda-cost-alert-topic`
* Subscribe the target Lambda (`lambda-cost-controller`) function to this topic.
* Verify that the **SNS topic trigger** is correctly configured for the `lambda-cost-controller` function in the Lambda console.

### ✅ Step 5: Test It

![Test Run](assets_lambda/image_7_3.png)

Since it’s not possible to test using AWS Budgets in a post-view scenario, we can instead send a test message to the SNS topic to trigger the `lambda-cost-controller` Lambda function. Then, we verify the execution by checking the CloudWatch logs and ensure that the target Lambda function's concurrency is set to 0.
* Go to **SNS Console → `lambda-cost-alert-topic` → Publish Message**
* Use a test message and confirm your target Lambda now shows **Reserved concurrency = 0**.

---

## 🔒 Part 2: IAM Best Practices for Development Environments

### 💡 Problem:
You’ve granted developers full Lambda access (including access/secret keys and console access). If Lambda functions are triggered incorrectly or maliciously, it could result in massive costs. In one case, thousands of executions were triggered programmatically using function ARNs via local scripts, without visibility.

### 🛡️ Solution: Secure IAM Access Control Architecture
* **MFA for IAM Users**: Mandatory for all user access to AWS Console.
* **Source IP Whitelisting**: Only allow access from specific office/public IPs.
* **Least Privilege Permissions**: Grant only required permissions per user/role.
* **Logging & Monitoring**: Enable CloudTrail + CloudWatch Alerts for suspicious access patterns.

### 📝 Example: IAM Policy with IP Lock + MFA
```json
{
 "Version": "2012-10-17",
 "Statement": [
  {
   "Sid": "SecureAccess",
   "Effect": "Allow",
   "Action": "lambda:*",
   "Resource": "*",
   "Condition": {
    "Bool": { "aws:MultiFactorAuthPresent": "true" },
    "IpAddress": { "aws:SourceIp": "203.0.113.0/24" } // Replace with your IP
   }
  }
 ]
}
```

---

## 🎓 Lessons Learned
* Never provide full Lambda or Cloud credentials without layered access controls.
* Even in development, cost management and IAM security are equally important.
* Automation (budget triggers) + security (IAM) = Safe DevOps

## ✅ Summary
* **Billing Control Architecture**: Automatically pause Lambdas if cost exceeds limit.
* **IAM Protection Architecture**: Prevent unauthorized access and reduce damage risk.
