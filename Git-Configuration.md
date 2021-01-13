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

| Option        | Parameter     | Environment variable  | Value type | Required | Default |
| ------------------- | ------------- | -------------- | ------ | --- | -- |
| Git repo address    | gitRepository | GIT_REPOSITORY | string | Yes
| Git branch          | gitBranch     | GIT_BRANCH     | string | Yes
| Folders within repo | folders       | GIT_FOLDERS    | comma-delimited list of strings | No
| Commit to clone from| commit        |                | string | No 
| Git username        | username      | GIT_USERNAME   | string | Yes
| Git password        | password      | GIT_PASSWORD   | string | Yes
| Delete Git clone between lambda invocations | reuseRepo      |    GIT_REUSE_REPO | 0/1 or false/true | No | false
