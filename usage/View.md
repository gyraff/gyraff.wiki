[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » View
  
The `View` is the base component you extend to create your application views in order to format and 
 validate HTTP responses using a JSON schema.

## View reference

The application view files are saved in the view directory. At the bootstrap, the framework registers all your 
views in the [service container](Service-container). 

A view is a [CFF](Composable-factory-functions) which produces view instances. The view's methods are named after the 
controller actions. In other words, for each  controller action, the view instance must have a 
method with the same name. The views are automatically invoked after dispatching a given request.

The following example shows how to create an application view:

```typescript
import { ViewFactoryType } from '../../../../../src/view/contract';
import { BooksViewInterface } from './contract';

export function $BooksView(View: ViewFactoryType) {
    return View.compose<BooksViewInterface>({
        index(data: any) {
            this.actionView(data, {
                type: 'array',
                items: {
                    type: 'object',
                    properties: {
                        id: {
                            type: 'number',
                        },
                        title: {
                            type: 'string',
                        },
                    },
                    required: ['id', 'title'],
                },
                // properties: {},
                // required: [],
                // additionalProperties: false,
            });
        },
    });
}
```

For using views within your controllers see [Controller reference](Controller).

### factory parameters

```typescript
function View(args: { ctx: Context }): viewInstance;
```

* `args.ctx`: Required. Koa request context.

### View object properties

#### viewInstance.ctx

The Koa context object.

### View object methods

#### viewInstance.actionView()

```typescript
viewInstance.actionView(data: any, schema: any, responseParams?: any, schemaValidationOptions?: any): void;
```
* `data`: required. HTTP response payload.
* `schema`: required. JSON schema definition for validating response payload. 
* `responseParams`: optional. HTTP response parameters. See [Koa response](https://koajs.com/#response) for more details.
* `schemaValidationOptions`: optional. Validator factory parameters. See [Validation reference](Validation) for more details.

`actionView()` is the method to use, from your views, in order to validates and build the response object.

#### viewInstance.renderActionView()

```typescript
viewInstance.renderActionView(responseParams: any): void;
```

* `responseParams`: required. HTTP response parameters. See [Koa response](https://koajs.com/#response) for more details.

This is a helper method that is called by `actionView()` to send the HTTP response.

#### viewInstance.renderError()

```typescript
viewInstance.renderError(err: Error): void;
```

* `err`: Required. Error object.

The errorHandler middleware uses this method to format and send an error response.
