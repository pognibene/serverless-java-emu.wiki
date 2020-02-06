This tutorial will guide you through the steps to get up and running quickly.
It is based on the example code you can find in the example-serverless folder.

## Project structure
Our project will implement a REST API using serverless and Java. It will be based on Maven > 3.3.x.

### The serverless file
First, we need to create a ``serverless.yml`` file. This file will contain useful information for our API, and in our case : the definition of endpoints and their mapping to Java classes.
We won't enter in the details of the file itself - it is described on the Serverless web site. The important part for us is the ``functions`` section:
```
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
> It's important to note that the serverless file must be named serverless.yml (all in uppercase). Any other name will not be recognized.

### The pom file