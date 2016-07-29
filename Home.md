Welcome to the spark-dynamodb wiki!

# Testing

To test the DynamoDB data source we depend on a [local DynamoDB](http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html) server. You must manually download the local DynamoDB server and start with:

```bash
# Start a local DynamoDB server process that listens on port 8000.
java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -inMemory
```

Run tests as usual from the command-line with maven:

```bash
mvn test
```

Run tests within your IDE as appropriate for the tool. Note you will need to export the following two environment variables in your run configuration for tests to pass.

```bash
AWS_ACCESS_KEY_ID=test_aws_access_key_id
AWS_SECRET_ACCESS_KEY=test_aws_secret_access_key
```

For example, in IntelliJ you can edit the run configuration and set environment variables.

[[intellij-test-config.png]]