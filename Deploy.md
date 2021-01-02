Flyway lambda can either be built from source or deployed from the [project's releases](https://github.com/Geekoosh/flyway-lambda/releases).

# Deploying from releases
Each release includes the code, a compiled jar and a fat jar (flyway-x.x.x-all.jar) ready to be deployed to a lambda.
Download the latest fat jar

```
wget https://github.com/Geekoosh/flyway-lambda/releases/latest/download/flyway-all.jar
```

Since the jar is pretty big you'll need to first upload it to S3 bucket before deploying it to the lambda

```
aws s3 put-object --bucket my-lambdas --key flyway-all.jar --body ./flyway-all.jar
```

