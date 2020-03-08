This tutorial will guide you through the steps to get up and running quickly.
It is based on the example code you can find in the [example-serverless](https://github.com/pognibene/serverless-java-emu/tree/master/example-serverless) folder.

## Project structure
Our project will implement a REST API using serverless and Java. It will be based on Maven > 3.3.x.

### The serverless file
First, we need to create a ``serverless.yml`` file. This file will contain useful information for our API, and in our case : the definition of endpoints and their mapping to Java classes.
We won't enter in the details of the file itself - it is described on the [Serverless Web site](https://serverless.com/framework/docs/). The important part for us is the ``functions`` section:
```yaml
service: user-api

provider:
  name: aws
  runtime: java8
  stage: ${opt:stage, 'dev'}
  region: ap-southeast-1
    
package:
  artifact: target/user-api-1.0-SNAPSHOT.jar

functions:
  createUser:
    handler: com.agileandmore.examples.handler.CreateUserHandler
    events:
      - http:
          path: api/v1/users
          method: post
          cors: true
  deleteUser:
    handler: com.agileandmore.examples.handler.DeleteUserHandler
    events:
      - http:
          path: api/v1/users/{mobile}
          method: delete
          cors: true
  findUserByPhone:
    handler: com.agileandmore.examples.handler.FindUserByPhoneHandler
    events:
      - http:
          path: api/v1/users/{mobile}
          method: get
          cors: true
  updateUserByPhone:
    handler: com.agileandmore.examples.handler.UpdateUserByPhoneHandler
    events:
      - http:
          path: api/v1/users/{mobile}
          method: put
          cors: true
```
We can see that for each lambda function, we must define:
* a function name
* a handler class. The fully scoped name must be given here. There's no need to specify the operation to call, as by convention it's always ``handleRequest``.
* an http event (for the APIs - we don't use the other types of event in the testing framework)
* a path to trigger the event. This path can contain path parameters between {} (only one parameter per path section)
* an http method
* an optional cors parameter. If you deploy your APIs to be consumed by any kind of consumer (mobile, web, any) then you should activate cors

All this information is going to be read by the serverless emulation to route requests to classes in local tests. Basically, we are reproducing the routing functionality of AWS API Gateway, as well as the run time environment of AWS lambda.
> It's important to note that the serverless file must be named serverless.yml (all in lowercase). Any other name will not be recognized.

### The pom file
The first part pom.xml to build this project is here:
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.agileandmore</groupId>
    <artifactId>user-api</artifactId>
    <version>1.0-SNAPSHOT</version>
    <name>user-api</name>
    
    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <!-- compile & runtime dependencies -->
        <dependency>
            <groupId>com.agileandmore</groupId>
            <artifactId>com.agileandmore.slsruntime</artifactId>
            <version>1.0</version>
        </dependency>
        
        <dependency>
            <groupId>com.amazonaws</groupId>
            <artifactId>aws-lambda-java-core</artifactId>
            <version>1.2.0</version>
            <scope>compile</scope>
        </dependency>
        
        <!-- test dependencies -->
        <dependency>
            <groupId>com.agileandmore</groupId>
            <artifactId>com.agileandmore.slsemulator</artifactId>
            <version>1.2</version>
            <scope>test</scope>
        </dependency>
```
In the pom file, 2 dependencies are required:
* ``com.agileandmore.slsemulator``. This contains the emulator itself.
* ``com.agileandmore.slsruntime``. This very small package contains a few classes used both for tests and at runtime.
In addition to these dependencies, you'll need ``aws-lambda-java-core`` as you wish to create Java lambdas ;-)

Here's the second part of the pom file:
```xml
 <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.13</version>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>org.assertj</groupId>
            <artifactId>assertj-core</artifactId>
            <version>3.15.0</version>
            <scope>test</scope>
        </dependency>
        
        <dependency>
            <groupId>io.rest-assured</groupId>
            <artifactId>rest-assured</artifactId>
            <version>4.2.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>

            <!-- Using the Apache Maven Shade plugin to package the jar "This plugin 
            provides the capability to package the artifact in an uber-jar, including 
            its dependencies and to shade - i.e. rename - the packages of some of the 
            dependencies." Link: https://maven.apache.org/plugins/maven-shade-plugin/ -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.0.0</version>
                <configuration>
                    <createDependencyReducedPom>false</createDependencyReducedPom>
                </configuration>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <minimizeJar>false</minimizeJar>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```
We use junit to write our test cases and rest-assured to exchange with our API. We also configure the maven shade plugin to create a fat jar that can be deployed on AWS Lambda.

This is a minimal, working setup.
### An example handler
```java
package com.agileandmore.examples.handler;

import com.agileandmore.slsruntime.ApiGatewayResponse;
import com.amazonaws.services.lambda.runtime.Context;
import com.amazonaws.services.lambda.runtime.RequestHandler;
import java.util.Map;

public class FindUserByPhoneHandler implements RequestHandler<Map<String, Object>, ApiGatewayResponse> {

    @Override
    public ApiGatewayResponse handleRequest(Map<String, Object> i, Context cntxt) {
        
        User user = new User();
        user.setFirstName("My First Name");
        user.setLastName("My Last Name");
        return ApiGatewayResponse.builder()
                .setStatusCode(200)
                .setObjectBody(user)
                .build();
    }
}
```
Handlers must implement the interface `com.amazonaws.services.lambda.runtime.RequestHandler` which is part of the AWS Java Lambda SDK.
> NOTE : while the Java SDK for Lambda does support using POJOs for the input and output types of a lambda, this is not supported yet by SAJ. The main reason is that when using POJOs, any validation error when marshaling JSON into Java will lead to a rather cryptic error message generated by Jackson. If you want full control on the format of your errors, a POJO is not the best option, at least not for the output. Another reason is that often you would like the same handler to return different types of objects depending on the situation - for example,a User if everything is OK but an Error if something went wrong.

Your handler *must* return an object of class `com.agileandmore.slsruntime.ApiGatewayResponse`. This type is a wrapper that will allow the API gateway emulator to build a proper response. Your handler also *must* be parameterized exactly like in this example. This means you have to extract a message body from input for example (please refer to the AWS documentation to understand how to do this).
### Writing tests
The SAJ tool foundation is that one should merge the concept of unit test and integration test, when writing micro services. As such, we use a unit testing framework to write the tests (junit) but we actually call the API through an HTTP call (using rest-assured). Of course, you are free to use other libraries!

A test class will look like this (parts omitted for clarity):
```java
public class UserTest {

    static SlsEmulator emulator = null;
```
We declare an SlsEmulator reference here, which is going to emulate AWS API Gateway and AWS Lambda when running the tests.
```java
    @BeforeClass
    public static void setUpClass() {
        emulator = new SlsEmulator();
        String endpointUrl = System.getProperty("endpoint.url");
        if (endpointUrl == null) {
            endpointUrl = "http://localhost:7070";
        }
        RestAssured.baseURI = endpointUrl;
        RestAssured.urlEncodingEnabled = true;
    }
```
We need, before starting each test class, to actually create and start the API gateway emulator. Just creating a new instance of `SlsEmulator` is enough.
> By default, the emulator starts on port 7070. It's possible to override this value by setting the Java property `endpoint.url`, either in the `pom.xml` file, or on the command line with `-Dendpoint.url=http://localhost:my_custom_port`. This is mostly useful if you are running multiple CI builds at the same time, and want to avoid port conflicts.

We also configure our http REST client library - rest assured - by picking the base URL for the endpoints. If we don't do this, we would have to write the complete URL in each test, which works, but is going to fail if we want to run the *same tests* in deployed mode - something we can happily do with SAJ.
```java
    @AfterClass
    public static void tearDownClass() {
        emulator.stop();
    }
```
After all tests in the test class have been run, we shutdown the emulator.
```java
    @Test
    public void should_create_user() {

        User user = new User();
        user.setFirstName("firstName");
        user.setLastName("lastName");

        // call the API. This is going through the serverless emulation if run locally.
        given().contentType("application/json").body(user)
                .when().post("/api/v1/users")
                .then().statusCode(201);

        // in a real test you would have assertions here
        // depends if the operation returns a body or not
    }
```
A very simple test. Worth noting is that, even though this is a Junit test, we actually call our API using an HTTP call, so we go through all the layers, including API Gateway, Lambda, our code, and so on. However, we can still compute code coverage and fuse together the concepts of unit test and integration test. (Please see the article TBD for the underlying principles and a few thoughts on software quality).
### Running tests locally
All you need to do to test your lambda based API now is:
```shell
mvn test
```
You should see this type of output:
```
-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running com.agileandmore.examples.handler.UserTest
févr. 09, 2020 11:50:34 AM com.agileandmore.slsemulator.SlsEmulator <init>
INFOS: Running API Gateway emulation on port : 7070
févr. 09, 2020 11:50:36 AM sun.net.httpserver.ExchangeImpl sendResponseHeaders
AVERTISSEMENT: sendResponseHeaders: rCode = 204: forcing contentLen = -1
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.72 sec

Results :

Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
```
> You can also run tests from your IDE if you are not a fan of the command line. It's also possible to use the built-in code coverage functionality of the IDE to check how well you test your lambdas code - something which is not possible with standard integration testing, where the code to test executes in separate, remote process.
### Running tests in deployed mode
With SAJ, you can run the exact same tests locally (where you can also add code coverage) and with a deployed configuration. To deploy your API, you'll need first to install the serverless framework:
```shell
npm i serverless
```
Then you can deploy your service:
```shell
sls deploy
```
And finally, you can run your tests, with a twist : you need to provide the URL where your API is deployed, otherwise the API emulator is going to start on localhost:7070.

One way to do this is to use a specific profile for end to end testing:
```
<profiles>
        <profile>
            <id>end-to-end-test</id>
            <properties>
                <endpoint.url>https://my-url/user-api</endpoint.url>
            </properties>
        </profile>
</profiles>
```
And you would then run your tests with:
```shell
mvn test -P end-to-end-test
```
Another way is to pass a variable to your build:
```shell
mvn test -Dendpoint.url=https://my-url/user-api
```
This is more flexible if you have multiple deployments of the same API.
> When testing with a deployed API, it's not possible to get a code coverage report, as we can't access the code running in the lambda runtime.

### Running tests with the serverless-domain-manager plugin
The serverless domain manager plugin allows to use a fixed domain name to run APIs instead of a generated one.
To use this plugin, additional sections must be present in your serverless.yml file:
```yaml
plugins:
  - serverless-domain-manager
custom:
  domains:
    prod: prod.foo.com
    dev: dev.foo.com
    ci: ci.foo.com
    demo: demo.foo.com
    preprod: foo.com
  customDomain:
    domainName: ${self:custom.domains.${self:provider.stage}}
    basePath: "users"
    stage: ${self:provider.stage}
    createRoute53Record: true
    endpointType: "regional"
```
The important part for us is the *custom.customDomain.basePath* value. When you deploy an API with serverless, this base path is going to be appended to the base URL to reach the endpoint. When you run your API locally using the SLS emulator, the basePath (if it exists) is extracted and stored in the SlsEmulator instance.
Typically, you will retrieve this value to set the base URL in your tests like this:
```java
public class UserTest {

    static SlsEmulator emulator = null;
    @BeforeClass
    public static void setUpClass() {
        emulator = new SlsEmulator();
        String basePath = emulator.getBasePath();
        String endpointUrl = System.getProperty("endpoint.url");
        if (endpointUrl == null) {
            endpointUrl = "http://localhost:7070";
            if (basePath.length() > 0) {
                endpointUrl += "/" + basePath;
            }
        }

        RestAssured.baseURI = endpointUrl;
        RestAssured.urlEncodingEnabled = true;
    }
...
```
For a complete example, please see this [example code](https://github.com/pognibene/serverless-java-emu/tree/master/example-serverless-domain).
