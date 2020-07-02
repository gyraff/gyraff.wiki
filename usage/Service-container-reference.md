[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Service container reference

`@gyraff/injector` is the service container which implements the `singleton pattern`, meaning you can import and use 
the same single instance of `@gyraff/injector` from any place in your application. 

The framework uses `@gyraff/injector` to automatically register your application's components within the container by 
scanning module files and looking for exported `service factories`. 

`@gyraff/injector` handles the dependencies of your `service factories` and inject them when invoking the factory for 
creating a component.  

The container can be imported and used as shown in the example bellow:

```typescript
import { injector } from '@gyraff/injector';

const myService = injector.get('MyService');
```

The service container exposes the following methods:
    
### autoResolve()

```typescript
autoResolve(dir: string): void;
``` 

* `dir`: Required. 
    
Scan the provided directory for service factories and register them in the container.   

### resolve()

```typescript
resolve: (fn: any): string | null;
```

* `fn`: Required. A service factory. Do not forget that `service factories`'s name starts with a `$` sign.


Resolve dependencies of a service factory and register it within the container. 

Returns the service name which can be used as a key to get the service from the container.

Returns null if an error occurred.

### get()

```typescript
get(name: string): any;
```

* `name`: Required. Service name.

Retrieve a service by its `name` from the container. Container services are created only at the time when they are 
requested. 

Throws an `InjectorError` exception if no service exists with the given name.

### value()

```typescript
value(name: string, val: any): void;
```

* `name`: Required.
* `val`: Required.

Use the container as a key/value registry.
