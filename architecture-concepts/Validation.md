[Home](https://github.com/gyraff/gyraff/wiki) »  Architecture concepts » Validation

The framework uses a JSON schema based validation approach to ensure the consistency of the exchanged data between various 
application layers.

Data validation can be categorized into 3 major types:

* Request validation (input data). At the controller layer, request parameters (headers, query params, body) can be validated.

* Response validation (output data). At the view layer, response data can be validated.

* Validation of model instance properties. At the model layer, business entity properties can be validated to ensure
that they match business rules.

## Validator reference

Based on [z-schema](https://github.com/zaggino/z-schema), the `@gyraff/validator` validator is a [CFF](Composable-factory-functions) factory that produces validator instances:
 
 ```typescript
function Validator(args: { opts?: ZSchema.Options }): validatorInstance;
```

* `args.opts`: Optional. ZSchema options. See [z-schema options](https://github.com/zaggino/z-schema#options) for more
details.

### validatorInstance.validator

The actual instance of the `z-schema` validator.

### validatorInstance.validate()

```typescript
validatorInstance.validate(data: object, schema: object, throwException?: boolean): boolean;
```

* `data`: Required. Data object.
* `schema`: Required. JSON schema object.
* `throwException`: Optional. Default, true.

Validate the data against the JSON schema. 

By default, a `ValidationError` exception will be thrown if the data validation was not successful.

Returns `true` is the data has been successfully validate, otherwise returns `false` if throwing exceptions is turned 
off. 

### validatorInstance.getLastErrorDetails()

```typescript
validatorInstance.getLastErrorDetails(): ZSchema.SchemaErrorDetail[] | null;
```

Return the last error details or null if the validation was successful.

### validatorInstance.getLastError()

```typescript
validatorInstance.getLastError(): ZSchema.SchemaError | null;
```

Return the last error object or null if the validation was successful.