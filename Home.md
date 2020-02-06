# The Serverless Java emulator
If you are using the [Serverless Framework](https://serverless.com/framework/docs/getting-started/) with Java lambdas, and you are developing APIs, then you may find this set of libraries useful.
Serverless combines several AWS technologies:
* AWS API Gateway. This routes requests for specific URLs to specific handler functions or classes
* AWS Lambda. These are functions you deploy to be executed
* And additional technologies like AWS IAM, dynamodb, and so on

Normally, to test your APIs, you have to deploy them to AWS using:
``sls deploy``
This would configure AWS API Gateway, package and deploy your lambdas, setup S3 buckets and create some security policies.
This is slow and costly. Even if AWS offers a free quota, after a few thousand deployments you will start paying. It would be much better and faster if you could develop and test your APIs locally.
This is where the Serverless Java Emulator comes into play!
TODO : link to article on TDD principles
# How does it work
Assuming your serverless project is written in Java and is based on Maven (this would work also with Gradle):
* import some dependencies in your pom.xml
* import a single dependency for runtime
* setup your tests to use the emulator
* and you're good to go!

The libraries are hosted on maven central. You will need to add these dependencies:
```
<dependencies>
    <dependency>
        <groupId>com.agileandmore</groupId>
        <artifactId>com.agileandmore.slsruntime</artifactId>
        <version>1.0</version>
    </dependency>
    <dependency>
        <groupId>com.agileandmore</groupId>
        <artifactId>com.agileandmore.slsemulator</artifactId>
        <version>1.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```
# The Tutorial
You can find a complete tutorial by going to the [Tutorial page](Tutorial)

# Reference code
You can find a complete, working example in the sub folder example-serverless.