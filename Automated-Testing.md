## How to run the tests

## How to generate the tests

## Assertion

You can either use [chai](http://chaijs.com/) or preferably the node's built-in [assert](https://nodejs.org/api/assert.html#) library 

## ZSchema
We use `ZSchema` to validate the responses. Here are some handy tips when we get validation failures:

### getLastErrors()
the first thing you should do when you get a failure is to get the errors. Here is how you do it:
- Comment out any assertions that you added on the validate.Ex:
`//assert.ok(validator.validate(res.body, schema), 'The expected schema was not returned');`
- Then add the following:
```
validator.validate(res.body, schema);
        console.log('validator.errors', validator.getLastErrors());
```
- This should give you the reason why validation failed

### Adding formats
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