[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Application bootstrapping

Before running your application, `Gyraff` performs the following steps during the bootstrap process: 

1. Initialize the service container, load the application configuration and register it in the container.

2. Load and register the application's service factories in the service container.

3. Run pending migrations

4. Create a Koa application instance

5. Register the framework built-in application-level middleware

6. Look for the `ApplicationBootstrap` in the `service container` and run it if it exists 

7. Set up and register the application routes

8. Run the application 

In order to perform additional steps during the bootstrap process, for example to register your own application-level 
middleware, you should create a file in your application `src` directory and name it `bootstrap.ts` 
(or `bootstrap.js` for javascript users). The bootstrap file exports a `service factory` named `$ApplicationBootstrap` 
which returns a function with the following signature:

```typescript
function bootstrap(app: Koa): Promise<void>;
```

The framework invokes your `bootstrap` function with the Koa application instance as the first argument.

Here is an example of a bootstrap file:

```typescript
// ./src/bootstrap.ts

export function $ApplicationBootstrap(MyMiddleware: Middleware, SomeOtherDependency: DependencyInterface) {
    return async function bootstrap(app: Koa) {
        await SomeOtherDependency.doSomething();
        app.use(MyMiddleware)
    }
}
```
