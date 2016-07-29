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