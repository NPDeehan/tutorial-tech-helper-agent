# Tech Helper Agent - Camunda 8 AI Agent Tutorial

This project demonstrates how to integrate AI Agent features into a Camunda 8 process using AWS Bedrock and Claude Sonnet. The process creates an basic tech  agent that can answer queries about technology topics and provide interactive responses.

![img](./img/ProcessOperate.png)

## What the Process Does

The **Tech Helper Agent** process is a Camunda 8 BPMN workflow that implements an AI-powered customer support system with the following capabilities:

### Process Flow

1. **Query Asked** - The process starts when a user submits a technical question
2. **Tech Helper Agent** - An AI agent (Claude Sonnet via AWS Bedrock) processes the query using:
   - **Built-in AI Knowledge** - The agent has extensive domain knowledge about technology topics
   - **External Tools** - Access to REST APIs for real-time data retrieval
   - **Interactive Forms** - User task for displaying formatted responses
3. **Query Answered** - The process completes after providing a comprehensive response

### AI Agent Features

- **Provider**: AWS Bedrock with Claude Sonnet 4 model (`us.anthropic.claude-sonnet-4-20250514-v1:0`)
- **Memory**: In-process storage with 20-message context window
- **Limits**: Maximum 10 model calls per process instance
- **Tool Integration**: Two integrated tools for enhanced functionality

### Available Tools

1. **Get List of Tech Stuff** - HTTP connector that retrieves technology product data from `https://api.restful-api.dev/objects`
2. **Show Response to Query** - User task that formats and displays the AI response in markdown format to the user

### Key Capabilities

- Handles a wide variety of customer technical requests
- Prefers using provided tools over guessing answers
- Can call the same tool multiple times with different parameters
- Provides reasoning wrapped in structured XML thinking tags
- Includes conversation memory for context-aware responses
- Formats responses in user-friendly markdown

## Required Secrets Configuration

The process requires AWS Bedrock credentials to function. You need to create the following secrets in your Camunda 8 environment:

### AWS Bedrock Secrets

- `AWS_REGION` - The AWS region where Bedrock is available (e.g., `us-east-1`, `us-west-2`)
- `AWS_ACCESS_KEY` - Your AWS IAM access key with Bedrock permissions
- `AWS_SECRET_KEY` - Your AWS IAM secret access key

### How to Create AWS Secrets

#### 1. Set up AWS IAM User

1. Go to AWS IAM Console
2. Create a new user or use an existing one
3. Attach the following policy to grant Bedrock access:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream"
            ],
            "Resource": [
                "arn:aws:bedrock:*::foundation-model/anthropic.claude-*"
            ]
        }
    ]
}
```

#### 2. Generate Access Keys

1. In IAM, go to your user's "Security credentials" tab
2. Click "Create access key"
3. Choose "Application running outside AWS"
4. Save the Access Key ID and Secret Access Key

#### 3. Enable Claude Sonnet Model

1. Go to AWS Bedrock Console
2. Navigate to "Model access" in the left sidebar
3. Click "Request model access"
4. Enable "Claude 3.5 Sonnet v2" or the specific Claude Sonnet model version
5. Wait for approval (usually immediate for most regions)

#### 4. Add Secrets to Camunda 8

1. In Camunda 8 Console, go to your cluster
2. Navigate to "Settings" → "Secrets"
3. Create the following secrets:
   - **Name**: `AWS_REGION`, **Value**: Your AWS region (e.g., `us-east-1`)
   - **Name**: `AWS_ACCESS_KEY`, **Value**: Your AWS access key ID
   - **Name**: `AWS_SECRET_KEY`, **Value**: Your AWS secret access key

## Deploying to Camunda 8 SaaS

### Prerequisites

- Camunda 8 SaaS account with AI Agent features enabled
- AWS account with Bedrock access
- Camunda Modeler or Camunda 8 Console access

### Deployment Steps

#### Option 1: Deploy via Camunda Modeler

1. **Install Camunda Modeler**
   - Download from [https://camunda.com/download/modeler/](https://camunda.com/download/modeler/)
   - Install and launch the application

2. **Configure Connection**
   - Go to "Window" → "Preferences" → "Camunda 8"
   - Set your cluster endpoint and credentials
   - Test the connection

3. **Open and Deploy**
   - Open `Tech Helper Agent.bpmn` in Camunda Modeler
   - Click the "Deploy" button in the toolbar
   - Select your target cluster
   - Confirm deployment

#### Option 2: Deploy via Camunda 8 Console

1. **Access Console**
   - Log into your Camunda 8 Console
   - Navigate to your cluster

2. **Upload Process**
   - Go to "Processes" section
   - Click "Deploy Process"
   - Upload the `Tech Helper Agent.bpmn` file
   - Confirm deployment

#### Option 3: Deploy via Desktop Modeler

1. **Open Web Modeler**
   - Access Camunda 8 Web Modeler from your console
   - Create a new BPMN diagram or import existing

2. **Import Process**
   - Copy the contents of `Tech Helper Agent.bpmn`
   - Paste into Web Modeler
   - Save and deploy directly from the interface

### Verification

1. **Check Deployment Status**
   - In Camunda 8 Console, verify the process appears in "Processes"
   - Ensure status shows as "Deployed"

2. **Create Form**
   - Navigate to "Forms" in Camunda 8 Console
   - The process references form ID `show-response-to-query-0peqmbf`
   - Either upload the existing form file or create a new form with:
     - Form ID: `show-response-to-query-0peqmbf`
     - Fields for displaying `resultOfQuery` and capturing `responseFromUser`

3. **Test the Process**
   - Start a new process instance
   - Provide a test query in the `request` variable
   - Monitor execution in Operate

### Troubleshooting

- **AWS Credentials**: Ensure secrets are correctly configured and IAM user has Bedrock permissions
- **Model Access**: Verify Claude Sonnet model is enabled in your AWS region
- **Form Issues**: Check that the form ID matches the BPMN reference
- **Tool Errors**: Verify the external API endpoint `https://api.restful-api.dev/objects` is accessible

## Usage Example

1. Start a process instance with variable: `request = "What are the latest mobile phones available?"`
2. The AI agent will use the REST API tool to fetch device information
3. Response will be formatted and displayed via the user task form
4. User can provide feedback through the form interaction

This process showcases the power of combining Camunda's workflow orchestration with AI agents for intelligent, tool-enabled automation.
