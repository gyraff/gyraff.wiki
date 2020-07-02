[Home](https://github.com/gyraff/gyraff/wiki) » Usage » Repository storage 

By design, the repository is storage agnostic. To save or retrieve persisted models from the storage backend 
(e.i. database), the repository uses a repository storage which implements the `StorageInterface` contract. The 
repository storage builds and execute queries specific to the storage backend using 
a [storage connector](Storage-connectors). 

The framework comes with a set of repository storage items: 

* SQLiteStorage 
* MySQLStorage
* RedisStorage
* IORedisStorage

## Repository storage reference

The `StorageInterface` contract defines the minimal set of methods that a repository storage must implement.

#### create()

```typescript
create(data: object, options?: object): Promise<object | number>;
```

* `data`: Required. 
* `options`: Optional.

Save the data to the storage.

#### createAll()

```typescript
createAll(data: object[], options?: object): Promise<object[]>;
```

* `data`: Required.
* `options`: Optional.

Save an array of data to the storage.

#### update()

```typescript
update(data: object, options?: object): Promise<object>;
```

* `data`: Required.
* `options`: Optional.

Update the data in the storage.

#### delete()

```typescript
delete(data: object, options?: object): Promise<void>;
```

* `data`: Required.
* `options`: Optional.

Delete the data from the storage. 

#### deleteAll()

```typescript
deleteAll(data: object[], options?: object): Promise<void>;
```

* `data`: Required.
* `options`: Optional.

Remove all items of the data array from the storage.

#### deleteById()

```typescript
deleteById(id: number, options?: object): Promise<void>;
```

* `id`: Required.
* `options`: Optional.

Remove data matching the provided `id` from storage.

#### deleteByIds()

```typescript
deleteByIds(ids: number[], options?: object): Promise<void>;
```

* `ids`: Required.
* `options`: Optional.

Remove data matching the array of `ids` from storage.

#### find()

```typescript
find(filter: any, options?: object): Promise<object[]>;
```

* `filter`: Required.
* `options`: Optional.

Find records.

#### findById()

```typescript
findById(id: number, options?: object): Promise<object | null>;
```

* `id`: Required.
* `options`: Optional.

Find data by its `id`.

#### count()

```typescript
count(where: object, options?: object): Promise<number>;
```

* `where`: Required.
* `options`: Optional.

#### exists()

```typescript
exists(id: number, options?: object): Promise<boolean>;
```

* `id`: Required.
* `options`: Optional.

Returns `true` if a data in the storage matches the given `id`, otherwise `false`.

## Built-in repository storage 

Built-in repository storage factories, which are [CFF](Composable-factory-functions), implement the `StorageInterface`
contract. Each repository storage defines its own factory arguments in order to initialize and return an instance of the 
`StorageInterface`:

### SQLite repository storage:

```typescript
function SQLiteStorage(params: SQLiteStorageFactoryInitParamsType): repositoryStorageInstance;
```

where `SQLiteStorageFactoryInitParamsType` is defined as:

```typescript
type SQLiteStorageFactoryInitParamsType = {
    tableName: string;
    storageConnector: SQLiteStorageConnectorType;
};
```

* Usage example:

```typescript
import { SQLiteStorage } from '@gyraff/repository';
import { getConnector, SQLiteStorageConnectorType } from '@gyraff/connector';
import { ApplicationConfigInterface } from '@gyraff/core';

export function $booksRepositoryStorage(config: ApplicationConfigInterface) {
    const storageConnector: SQLiteStorageConnectorType = getConnector('SQLiteStorageConnector');
    return SQLiteStorage({
        tableName: 'books',
        storageConnector,
    });
}
```

### MySQL repository storage

```typescript
function MySQLStorage(params: MySQLStorageFactoryInitParamsType): repositoryStorageInstance;
```

where `MySQLStorageFactoryInitParamsType` is defined as:

```typescript
type SQLiteStorageFactoryInitParamsType = {
    tableName: string;
    storageConnector: MySQLStorageConnectorType;
};
```

* Usage example:

```typescript
import { MySQLStorage } from '@gyraff/repository';
import { getConnector, MySQLStorageConnectorType } from '@gyraff/connector';
import { ApplicationConfigInterface } from '@gyraff/core';

export function $booksRepositoryStorage(config: ApplicationConfigInterface) {
    const storageConnector: MySQLStorageConnectorType = getConnector('MySQLStorageConnector');
    return MySQLStorage({
        tableName: 'books',
        storageConnector,
    });
}
```

### Postgres repository storage

TBD

### Redis repository storage

TBD

### IORedis repository storage

TBD

## Adding a new repository storage

To create a new repository storage, you have to create a CFF factory that implements the 
`StorageInterface` contract. In addition to that, you need to create a storage connector for your storage backend. 
