[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Router

The router is responsible for taking an HTTP request and decomposing it into parameters to determine the `controller 
action` to invoke. The Router implementation is based on the 
[@koa/router](https://github.com/koajs/router/blob/HEAD/API.md) router.

During the bootstrap process, the framework automatically loads the route files, from routes directory. Each route file 
defines all the routing endpoints of a given application resource (e.i. books). The routing endpoints are based on the 
path of the route file within the routes directory. For example given a route file saved under `./api/v1/books.ts`, 
all the file endpoints will be prefixed by `/api/v1/books`.


```typescript
// ./api/v1/books.ts
export function $BooksRouter(BooksController: ControllerFactoryType) {
    const controller = BooksController();
    return (router) => {
        router.get('/', controller.action('index'));
    };
}
```

## Configuration

The router does not require any specific configuration. The path of the routes directory is calculated based on 
the application base directory. The framework looks for the routes directory in the `${baseDir}/src/routes` path. 
See [System configuration](Configuration#system-configuration) for more details about the configuration of your application.

## Router API

See [@koa/router](https://github.com/koajs/router/blob/HEAD/API.md) docs.