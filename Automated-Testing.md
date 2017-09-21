## How to run the tests
- Run `npm install` in Civitas root directory to make sure all the dependencies are installed
- Run `redis-server` as per normal
- Run the `gateway` service as per normal
- Run all the other services in `testing` environment:
```
 NODE_ENV=testing node index.js
```
- Inside the `server/gateway/testfile.js`, look for the following array
```
var customDir = [

];
```
it should be around line `30`

- There add the path to the test class that you want to run, if you leave that empty it will run all the tests in the `tests` directory:

```
var customDir = [
  'endpoint/user-test.js'
];
```


- Open a new terminal, navigate to the `gateway` project directory and run the following command:

```
NODE_ENV=testing node testfile.js
```

## How to generate the tests
This one is a bit tricky and you need to really focus on what you doing otherwise you will end up breaking the existing tests. 

- Navigate to the `gateway` project directory and run the following command:
```
node generateEndpointTests.js 
```

- This will go and generate the test classes based on the route definitions present in the swagger yaml file for all the routes that are present in the swagger file.
- In order to generate the tests for a specific route, in generateEndpointTests.js you need to specify the pathName inside the config, eg: pathName: ['/user/{id}'] and only the tests for that route will be generated, please note that if there are any existing tests, they will be overridden once you run the generateEndPointTest, so you should be careful to just run the tests for the routes you need.


## How to write new tests
- Always look at the existing test classes ('endpoint/user-test.js' for example) to get an idea of how tests are written.

- Here are a couple of things to keep in mind:
  - We should test the returned `status code` (`expect('status code')`)
  - We should test the response schema (`validator.validate(res.body, schema)`)
  - if it is a newly generated test class, remove all the tests for the status codes that are not relevant to the route or can not be test. For example all our routes have a `default` response schema which is for our `500` error. You should not be able to write a test that returns a `500`, if you are, then we have a problem,  go fix it !!!

 
## Configuring integration tests for a new modules
- 'New Module': Add the following config entry to `config/testing.json` in the new module:

```
  "logging" : [
    {
      "name": "file",
      "level": "debug",
      "filename": "/var/log/civitas/{new module}/application-test.log"
    }
  ],
  "mongo": {
    "database_host" : "mongodb://localhost:27017/{new module}Test",
    "options" : {
      "config":{"autoIndex": true}
    }
  }
```

- `Gateway`: Update the `mongo.database_hosts` property in `config/testing.json` to include the host entry for the new modules' testing database 

## Assertion

You can either use [chai](http://chaijs.com/) or preferably the node's built-in [assert](https://nodejs.org/api/assert.html#) library 

## Fixing failing tests

### Response
It is a good idea to check the response of the http call that was returned from the server in case of a failure.
Here is how you do it:

- Comment out the `expect('code')` function of the `api` object otherwise you will get an error before the `end()` method is called

- print the `res` and `err` parameters that are injected into the callback function passed to `end` method
```
      api.post('/v1/user')
      .set('Content-Type', 'application/json')
      .send({
        user: {
          "msisdn": "27728120157",
          "firstName" : "hossein",
          "lastName" : "shayesteh",
          "email" : "sdfsd@fsdfsdf.com"
        }
      })
      // .expect(201)
      .end(function(err, res) {
        console.log('err', err);
        if (err) return done(err);
        console.log('res.body', res.body);
        validator.validate(res.body, schema).should.be.true;
        done();
      });
```

### ZSchema validation
We use `ZSchema` to validate the responses. Here are some handy tips when it comes to fixing validation failures:

#### getLastErrors()
the first thing you should do when you get a failure is to get the errors. Here is how you do it:
- Comment out any assertions that you added on the validate.Ex:
`//assert.ok(validator.validate(res.body, schema), 'The expected schema was not returned');` or
`//validator.validate(res.body, schema).should.be.true;`

- Then add the following:
```
validator.validate(res.body, schema);
console.log('validator.errors', validator.getLastErrors());
```
- This should give you the reason why validation failed

#### Adding formats
Sometimes the validation fails becuase of the missing format (swagger patterns) that was not/could not be generated during test generation. Here is an example of the error that you will get:

```
[ { code: 'UNKNOWN_FORMAT',
    params: [ 'uuid' ],
    message: 'There is no validation function for format \'uuid\'',
    path: '#/items/properties/arCompanies/items',
    schemaId: null },
  { code: 'UNKNOWN_FORMAT',
    params: [ 'uuid' ],
    message: 'There is no validation function for format \'uuid\'',
    path: '#/items/properties/images/items',
    schemaId: null },
  { code: 'UNKNOWN_FORMAT',
    params: [ 'uuid' ],
    message: 'There is no validation function for format \'uuid\'',
    path: '#/items/properties/avatarId',
    schemaId: null } ]

```

The way that you fix it is by registering a custom format for the missing pattern:

```
  const uuidPattern = /^[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}$/;;

  /** Validates uuid */
  zSchema.registerFormat('uuid', function(val) {
    return !uuidPattern.test(val.toString());
  });
```

This must be added right in the begining of the class after all the generated formats