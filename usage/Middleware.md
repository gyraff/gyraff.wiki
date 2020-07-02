[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Middleware

A middleware is a function, in the middleware stack, that handles incoming HTTP requests, performs any action
(validation, logging, etc.) and decides either to end a request processing or to delegate it to the next middleware 
 layer by invoking the `next()` method. More details about Koa middleware can be found in the [Koa docs](https://koa.com).

Middleware can be divided into 2 categories:

* `Application-level middleware`: Middleware that is registered within the koa application instance 
(using `app.use()`) to handle all HTTP requests.

* `Route-level middleware`: Middleware that is registered for a given routing endpoints.

## Built-in middleware

The framework comes with a set of middleware that can be used in your application.

### Authentication middleware

Require an HTTP request to be authenticated. The middleware does not actually do the authentication, it just  
expects the request context (`ctx.state`) to hold the authenticated user details under the `user` key. Throws 
`AuthenticationError` exception if the request cannot be authenticated.

The mechanism of verifying HTTP requests and saving authenticated user's details in the request's context is left to you. 
The verification mechanism should be implemented using an application middleware which looks for an 
authentication token in the request, validates it and saves the authenticated user under `ctx.state.user`. 

The authentication middleware can be used as shown in the following example:

```typescript
// ./api/v1/books.ts
export function $BooksRouter(BooksController: ControllerFactoryType, RequireAuthenticationMiddleware: Middleware) {
    const controller = BooksController();
    return (router) => {
        router.post('/', RequireAuthenticationMiddleware, controller.action('createPost'));
    };
}
```
### Media type validation middleware 

This middleware enables you to filter the HTTP requests' media type (`Content-Type`) for your routing endpoints.

The middleware factory signature is:

```typescript
RequireMediaTypeMiddleware(mediaType: string): Middleware;
```

* `mediaType`: Required. The media type string, for example `application/json`.

Throws `UnsupportedMediaTypeError` if the request media type does not match the required type.

You can use the middleware in your application as shown in this example:

```typescript
// ./api/v1/books.ts
export function $BooksRouter(
    BooksController: ControllerFactoryType,
    RequireAuthenticationMiddleware: Middleware,
    RequireMediaTypeMiddleware: RequireMediaTypeMiddlewareType) {
    const controller = BooksController();
    return (router) => {
        router.post('/', RequireMediaTypeMiddleware('application/json'), RequireAuthenticationMiddleware, controller.action('createPost'));
    };
}
```

## Creating your own middleware

Middleware files live in the middleware directory (See the [application structure](Home#quickstart)) and export 
[service factories](Service-container) which are auto-loaded and registered in the service container by the framework.

In this example, the `$MyCustomMiddleware()` factory creates and returns a typical Koa middleware.

```typescript
// ./src/middleware/my-custom-middleware.ts
export function $MyCustomMiddleware(SomeDependency: SomeDependencyInterface, SomeError: HttpErrorConstructorInterface) {
    return async function myCustomMiddleware(ctx, next): Promise<void> {
            // ...
            await next();
        };
    };
}
```

### Using application-level middleware

The previous examples demonstrated how to use `route-level middleware`. 
Your `application-level middleware` can be registered by using the `app.use()` method, where `app` is the Koa 
application instance. For this reason, to access the application instance, you need to use a `bootstrap` file as 
shown in the following example:

```typescript
// ./src/bootstrap.ts

export function $ApplicationBootstrap(MyMiddleware: Middleware) {
    return async function bootstrap(app: Koa) {
        app.use(MyMiddleware)
    }
}
```

For more details about the bootstrap file see [Application bootstraping](Application-bootstrapping).
