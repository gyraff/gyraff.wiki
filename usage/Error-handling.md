[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Error handling

As a standard practice, to tell that something went wrong during the execution of an 
operation, throwing errors is the preferable way to send a feedback to the caller.

Errors can be divided into 2 types: 

* Applications errors, errors that you throw from various places within your application.

* Any other errors (JavaScript runtime errors, unexpected errors, `node_modules` errors,
 etc.)

`@gyraff/error` provides the `ApplicationError` class which is the base class for your application errors.

The framework has an error handler middleware that catches thrown errors during the handling of 
an HTTP request and formats a proper response for the client based on the parameters of the error. 

The parameters of an `ApplicationError` instance are: `name`, `message`, `details` and `stack`. 
By default, application errors produce an `Internal Server Error` HTTP response (500).

For creating customized HTTP errors, `@gyraff/error` provides the `HTTPError` class which extends the 
`ApplicationError` class and provide a one more parameter named `httpStatusCode` for holding the HTTP status code.

Built-in HTTP errors that you can use in your application are:

* AuthenticationError 
* BadRequestError
* ForbiddenError
* InternalServerError
* NotAcceptableError
* PayloadTooLargeError
* TooManyRequestsError
* UnprocessableEntityError
* UnsupportedMediaTypeError

You can create your own HTTP errors by extending the base `HttpError` class as shown in this example: 

```typescript
import { HttpError, HttpErrorParamsType } from '@gyraff/error';

export function $CustomHTTPError() {
    return class CustomHTTPError extends HttpError {
        constructor(params: HttpErrorParamsType) {
            super(params, {
                message: 'CUSTOM_HTTP_ERROR',
                httpStatusCode: 401,
            });
        }
    };
}
```

Application errors can be created the same way by extending the `ApplicationError` class:

```typescript
import { ApplicationError, ApplicationErrorParamsType } from '@gyraff/error';

export function $CustomApplicationError() {
    return class CustomApplicationError extends ApplicationError {
        constructor(params: ApplicationErrorParamsType) {
            super(params, {
                message: 'CUSTOM_APPLICATION_ERROR',
            });
        }
    };
}
```

During the bootstrap process, the framework registers your application errors in the service container and 
automatically inject them in your `service factories` as shown in the example bellow:

```typescript
import { HttpErrorConstructorInterface } from '@gyraff/error';

export function $MyService(CustomHTTPError: HttpErrorConstructorInterface) {
  return {
      async someMethod() {
          // ...

          throw new CustomHTTPError({
             message: 'A_MESSAGE',
             details: {
                key: 'value',
                // ...         
             },          
          })
      }   
  }
}
```

## ApplicationError prototype

#### ApplicationError.prototype.name
 
Error name.
 
#### ApplicationError.prototype.message

Error messages.

#### ApplicationError.prototype.details

You can populate the `details` object with any useful information about the error.

#### ApplicationError.prototype.stack

Error stack.

### Class methods

#### ApplicationError.prototype.toJSON()

Returns an object with error properties.

#### ApplicationError.prototype.toString()

Returns serialized error object. 