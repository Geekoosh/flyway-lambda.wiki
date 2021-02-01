The most basic flyway lambda execution is:

```
aws lambda invoke --function-name FlywayLambda response.json
```
Note: the above execution is possible when you set Git/S3, RDS, and Flyway configuration via environment variables

Flyway lambda allows overriding defaults and environment variables at lambda execution using the execution payload.

```
aws lambda invoke --function-name FlywayLambda --payload '{ "flywayRequest": {"flywayMethod": "baseline", "baselineVersion": "1.1"} }' response.json
```

Payload fields and thier options:

| Option              | Field  | Parameters|
| ------------------- | ------------ | ------------- | -------------- | ------ | --- | -- |
| Git options    | gitRequest | [Git Configuration](https://github.com/Geekoosh/flyway-lambda/wiki/Git-Configuration)| 
| S3 options    | s3Request | [S3 Configuration](https://github.com/Geekoosh/flyway-lambda/wiki/S3-Configuration)| 
| RDS options    | dbRequest | [RDS Configuration](https://github.com/Geekoosh/flyway-lambda/wiki/RDS-Configuration)| 
| Flyway options    | flywayRequest | [Flyway Configuration](https://github.com/Geekoosh/flyway-lambda/wiki/Flyway-Configuration)| 
