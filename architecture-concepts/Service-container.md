[Home](https://github.com/gyraff/gyraff/wiki) »  Architecture concepts » Service container

The service container is a global object in your application scope, that manages the creation of the application 
objects (services) with all of their dependencies. A service from the container's point of view, is any useful object 
that performs something in your application, it can be a controller, a model or a repository.

In fact, all the framework components, that you use in your application, are registered as container
services. So the service container also plays the role of a `Registry` for the application providing an
interface that enables you to save unique objects and retrieve them later.

The service container is also known as the dependency injection container (because it manages the dependencies of the 
registered objects).

Before actually bootstrapping your application, `Gyraff` registers first its components in
the service container to make them available for the application, after
that it registers the application services by scanning file modules and looking for exported `service factories`. 

## Service factory

The framework supports dependency injection using factories. A factory is a function that
returns an object or another function. The factory name (function name) serves as a hint to tell the container which
components need to be registered. To register a component in the service container, your application file module should
export a `service factory` which is function which name begins with a `$` sign. 

The following module exports a `service factory` named `HelloWorld` that requires the `logger` dependency. 

```typescript
export function $HelloWorld(
    logger: LoggerInterface,
) {
    return {
        sayHello() {
           logger.info('Hello world!');
        },
    };
}
```

In this example the `HelloWorld` service is used as a dependency of another service:

```typescript
export function $MyComponent(
    HelloWorld: HelloWorldInterface,
) {
    return {
        check() {
           HelloWorld.sayHello();
        },
    };
}
```

## Service container API

By design, the framework uses the service container internally and does not require you to use it explicitly in 
your application in order to register your services.

Nevertheless, if you need to use the container directly in your application, refer to [Service container reference](Service-container-reference) 
for more details.
