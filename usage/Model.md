[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Model

A model is a business entity, let it be a user model, or a book model, which has a set of properties validated using a 
JSON schema.

Models do not interact with the storage layer (e.i database) and do not encapsulate any business handling logic. Models 
are self-validating entities which have always a valid state.

`@gyraff/model` provides the `Model` base factory which is a [CFF](Composable-factory-functions), which you extend in 
order to create your models.

Models are persisted in the storage layer by using a [repository](Repository).

_Example_

```typescript
import { Model } from '@gyraff/model';

export function $BookModel() {
    return Model.compose<{}>({
        schema: {
            type: 'object',
            properties: {
                id: { type: 'integer' },
                title: { type: 'string' },
            },
            required: ['title'],
            additionalProperties: false,
        },
    });
}
```

## Model reference

### Factory parameters

```typescript
function Model(args: { properties?: { [p: string]: any } }): modelInstance;
```

* args.properties (object): Optional. Model properties which can be set up at the model object's creation.

### Instance properties

#### modelInstance.schema

The JSON schema for validating the model properties.

#### modelInstance.properties

The properties the model. To update model properties use `set()` and `setProperty()`. To get model properties use 
`get()` and `toJSON()`.

### Instance methods

#### modelInstance.set()

```typescript
set(properties: object): void;
```

* `properties` (object): Required. A key-value object holding model properties to update.

Set up a model property or properties.

#### modelInstance.setProperty()

```typescript
setProperty(key: string, value: any): modelInstance;
```

* `key` (string): Required. Property name.
* `value` (mixed): Required. Property value.

Set up a model property. This method returns the model object on which it was called, allowing you to chain 
method calls.

#### modelInstance.getProperty()

```typescript
getProperty(key: string): any;
```

* `key` (string): Required. Property name.

Get the value of a model property.

#### modelInstance.toJSON()

```typescript
toJSON(): object;
```

Returns the model properties.