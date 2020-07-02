[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Repository

![Gyraff Request lifecycle](usage/images/gyraff-repository-class-diagram.png)

The repository is an abstraction layer over data access, used by a [service](Service) to save 
and retrieve its business entities (e.i models) from the data storage. Repositories allow you to separate the data 
manipulation logic from the business layer achieving loose coupling and making domain layers persistence ignorant.

The repository itself does not access data in the storage directly, instead it uses a storage layer for 
translating the abstracted queries to the storage specific queries. 

In other words, the repository provides an abstraction layer which sits between the business layer and the storage 
layer to perform operations on business entities (models).

## Repository reference

`@gyraff/repository` provides a base repository factory that you extend to create your application repositories. The 
base repository requires a [Model factory](Model) and a [Repository storage](Repository-storage). 

```typescript
function Repository(): repositoryInstance;
```

The following example shows how to create a repository:

```typescript
import { Repository, StorageInterface } from '@gyraff/repository';
import { ModelFactoryType } from '@gyraff/model';
import { BooksRepositoryInterface } from './contract';

export function $BooksRepository(
    BookModel: ModelFactoryType,
    BooksRepositoryStorage: StorageInterface,
) {
    return Repository.compose<BooksRepositoryInterface>({
        Model: BookModel,
        storage: BooksRepositoryStorage,

        // Add here additional repository methods if needed
    });
}
```

### Repository object properties

#### repositoryInstance.Model

The repository requires the model factory to create model objects from raw data that it retrieves from 
the storage layer.  

#### repositoryInstance.storage

The repository storage is required by the repository to save and query models from the storage 
backend. 

### Instance methods

#### repositoryInstance.create()
    
```typescript
create(model: ModelInterface, options?: object): Promise<ModelInterface>;
```

* `model`: Required.
* `options`: Optional.
 
Save a new model instance in the persistence (storage). Returns the created model.
 
#### repositoryInstance.createAll()

```typescript
createAll(models: ModelInterface[], options?: object): Promise<ModelInterface[]>;
```

* `models`: Required.
* `options`: Optional.

Save a set of models in the persistence. Returns the created models.
 
#### repositoryInstance.update()

```typescript
update(model: ModelInterface, options?: object): Promise<ModelInterface>;
```

* `model`: Required.
* `options`: Optional.

Update an existing model instance. Returns the updated model.

#### repositoryInstance.delete()
    
```typescript
delete(model: ModelInterface, options?: object): Promise<void>;
```
    
* `model`: Required.
* `options`: Optional.
    
Delete an existing model instance from the storage.

#### repositoryInstance.deleteAll()
    
```typescript
deleteAll(models: ModelInterface[], options?: object): Promise<void>;
```

* `models`: Required.
* `options`: Optional.

Delete a set of models.

#### repositoryInstance.findById()

```typescript
findById(id: number, filter?: object, options?: object): Promise<ModelInterface | null>;
```

* `id`: Required.
* `filter`: Optional.
* `options`: Optional.

Fetch a model instance from the storage by its ID. Returns a model instance or null if not found.

#### repositoryInstance.find()

```typescript
find(filter?: object, options?: object): Promise<ModelInterface[]>;
```

* `filter`: Required.
* `options`: Optional.

Query models by their properties (filter). Returns an array of models fulfilling the query parameters.

#### repositoryInstance.updateById()

```typescript
updateById(id: number, data?: object, options?: object): Promise<ModelInterface>;
```

* `id`: Required.
* `data`: Optional.
* `options`: Optional.

Update an existing model by its ID. Returns the updated model.

#### repositoryInstance.deleteById()

```typescript
deleteById(id: number, options?: object): Promise<void>;
```
  
* `id`: Required.
* `data`: Optional.
* `options`: Optional. 
    
Delete an existing model by its ID.

#### repositoryInstance.exists()

```typescript
exists(id: number, options?: object): Promise<boolean>;
```

* `id`: Required.
* `options`: Optional.

Returns `true` if a model exists with such ID, otherwise `false`.