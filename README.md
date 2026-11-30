# AWS Serverless Registration Form

A registration form with no servers to manage: a static HTML/JS page posts to **API Gateway**, which invokes a **Lambda** function that writes the sign-up to **DynamoDB**.

```
Browser (index.html + script.js) ──POST /register──▶ API Gateway ──▶ Lambda (Python) ──▶ DynamoDB
```

| File | Purpose |
|---|---|
| `index.html`, `style.css`, `script.js` | The form; `script.js` sends the JSON request |
| `registration-form.py` | Lambda handler that stores the item |

## Setup

### 1. Create the DynamoDB table

- Table name: `registration-table`
- Partition key: `email` (String)

### 2. Create an IAM role for Lambda

- Role name: `RegistrationFormRole`
- Permissions: write to the table (`dynamodb:PutItem` on `registration-table`) and CloudWatch Logs. Prefer a scoped policy over the `FullAccess` managed policies.

### 3. Create the Lambda function

- Name: `registration-form-function`
- Runtime: Python 3.9 or later
- Execution role: `RegistrationFormRole`
- Paste the code from `registration-form.py` and deploy.

### 4. Create the API and enable CORS

- Create a REST API in API Gateway with a `POST` method on `/register` that integrates with the Lambda function.
- Enable CORS on the resource and deploy the API to a stage.

### 5. Point the form at the API

Replace `API_INVOKE_URL` in `script.js` with your stage's invoke URL.

### 6. Test

Open `index.html`, submit the form and check that the item appears in the DynamoDB table.

## Note

This is a learning project. The handler stores the password as submitted. A real system would hash it, or hand authentication to a service such as Amazon Cognito.
