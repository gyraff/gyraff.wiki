[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Controller

Instead of writing requests' handling logic in the route declaration itself, you should create a controller for 
that. This way, you move the handling logic from the routing layer to the controller layer 
(separation of concerns). 

A controller action is a controller method that handles HTTP requests. Each controller action maps to an API endpoint.

Controller actions perform 2 tasks: 
  
  * Handling the business logic of a given HTTP request, using [the business layer](Service).
    
  * Returning a formatted HTTP response to the client with the help of the [the presentation layer](View) (the view). 
  
In fact, the controller action sits between the business layer, and the presentation layer. 

For a given API endpoint, involved methods from various layers should have the same name. For example, 
the `get /books` endpoint should call the `booksController.index()` from the controller layer, which in turn should 
call the `booksService.index()` from the service layer, and so on.

Being based on JSON schema, the data validation has been taken seriously at the controller's level. The process of 
validating the request data by setting up a [request validator](#controller-object-properties) or validating the response 
data using a [controller view](View) is flexible and automated. 

## Controller reference

To create your controllers, you should extend the `Controller` base controller factory which is a [CFF](Composable-factory-functions).

The base controller factory has the following signature:

```typescript
function Controller(): controllerInstance;
```

* `controllerInstance`: Controller instance.

The `Controller` implements the `ControllerInterface` contract:

```typescript
interface ControllerInterface {
    requireValidation: boolean;
    Validator?: ControllerValidatorFactoryType;
    View: ViewFactoryType;
    init(): void;
}
```

* `requireValidation`: Optional. See [controllerInstance.requireValidation](#controllerinstancerequirevalidation).
* `Validator`: Required. See [controllerInstance.Validator](#controllerinstancevalidator).
* `View`: Required. See [controllerInstance.View](#controllerinstanceview).
* `init()`: Optional. Initialization function.

This example shows how to create a controller:

```typescript
export function $BooksController(
    Controller: ControllerFactoryType,
    BooksService: BooksServiceFactoryType,
    BooksView: BooksViewFactoryType,
) {
    return Controller.compose<BooksControllerInterface>({
        booksService: null,
        View: BooksView,
        init() {
            this.booksService = BooksService();
        },
        async index(ctx: Context) {
            return this.booksService?.index(ctx.request.query);
        },
    });
}
```

Note that the `index()` action returns data from the `booksService`. By default, controller actions always return 
data to be rendered by the controller's view.

The base controller automatically invokes the controller's view to validate and render the response data. For any reason, 
if you need to handle the response manually, for a given routing endpoint instead of calling `controller.action('name')`
for handling the request, you can use your controller action directly as shown in the example bellow.

Route file:

```typescript
// ./src/routes/api/v1/books.ts

export function $BooksRouter(BooksController: BooksControllerFactoryType) {
    const controller = BooksController();
    return function booksRouter(router: Router) {
        router.get('/', controller.index); // instead of router.get('/', controller.action('index'));
    }
}
```

Controller file:

```typescript
// ./src/controllers/books.ts

Controller.compose<BooksControllerInterface>({
    // ...
    async index(ctx: Context) {
        const data = this.booksService?.index(ctx.request.query);
        // ...
        ctx.body = { data };
    },
});
```

### Controller instance properties

#### controllerInstance.requireValidation

A boolean for telling whether to require the request data validation. By default, it is true, and an exception 
will be thrown if the request validator has not been provided or if the validation method with the same  
as the controller action is missing. As a security measure, user input data should always be validated. 

#### controllerInstance.Validator

The validator factory. Optional if `controllerInstance.requireValidation` is false. `@gyraff/validator` is the base 
component for your controller validators. Request validators are saved in the validators directory. At the bootstrap 
stage, the framework loads and registers them in the [service container](Service-container). Each validator method must be mapped 
to a controller action and have the same name. 

The following example demonstrates how to create a request validator:

```typescript
import { Validator } from '@gyraff/validator';
import { BooksValidatorInterface } from './contract';
import { HttpErrorConstructorInterface } from '@gyraff/error';

export function $BooksValidator(UnprocessableEntityError: HttpErrorConstructorInterface) {
    return Validator.compose<BooksValidatorInterface>({
        index(ctx) {
            const data = ctx.request.query;
            const valid = this.validate(data, {
                type: 'object',
                properties: {
                    id: { number: 'string' },
                    title: { type: 'string' },
                },
                // required: [],
                additionalProperties: false,
            }, false);
            if (!valid) {
                const details = this.getLastErrorDetails();
                throw new UnprocessableEntityError({ details });
            }
        },
    });
}
```

When composing your controller, you provide your validator as a controller property as shown in the example bellow:

```typescript
import { ControllerFactoryType } from '../../../../../src/controller/contract';
import { Context } from 'koa';
import { BooksServiceFactoryType } from '../../services/books/contract';
import { BooksControllerInterface } from './contract';
import { BooksViewFactoryType } from '../../views/books/contract';
import { BooksValidatorFactoryType } from '../../validators/books/contract';


export function $BooksController(
    Controller: ControllerFactoryType,
    BooksService: BooksServiceFactoryType,
    BooksView: BooksViewFactoryType,
    BooksValidator: BooksValidatorFactoryType,
) {
    return Controller.compose<BooksControllerInterface>({
        booksService: null,
        Validator: BooksValidator,
        View: BooksView,
        init() {
            this.booksService = BooksService();
        },
        async index(ctx: Context) {
            return this.booksService?.index(ctx.request.query);
        },
    });
}
```

#### controllerInstance.View

The view factory. The controller action dispatcher fires controller actions and creates a view 
instance for each request, which is bound to the request's context.

To render a response, the dispatcher takes the data returned from a controller action, and 
transparently invokes a method, with the same name as the controller action, from the view instance.

See [View reference](View) for more details about how to create your controller views. 

### Controller instance methods

The base controller does not expose any public method. 


