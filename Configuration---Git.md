Flyway Lambda

## AWS Secret Manager
1. Create a secret in AWS Secret Manager and set its value to a JSON of the following format:
```
{"username": "[Git user]", "password": "[Git password]"}
```

2. Create a lambda environment variable `GIT_SECRET` with either the secret name or secret ARN

3. Add permissions to access the secret to the lambda execution IAM role 

```
{
  "Effect": "Allow",
  "Action": [
     "secretsmanager:DescribeSecret",
     "secretsmanager:GetSecretValue"
  ],
  "Resource": "[secret ARN or *]"
}
```

