[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Storage connectors

`@gyraff/connector` provides a set of connectors for multiple storage backends in order to create a connection 
to query or save your application data.

Built-in storage connectors are:

* RedisStorageConnector, for accessing Redis using the [redis](https://github.com/NodeRedis/node-redis) driver.

* IORedisStorageConnector, using the [ioredis](https://github.com/luin/ioredis) driver.

* MongoDBStorageConnector, using the [mongodb](https://github.com/mongodb/node-mongodb-native) driver.

* SQLiteStorageConnector, using the [knex](http://knexjs.org/) query builder.

* MySQLStorageConnector, using the [knex](http://knexjs.org/) query builder.

* PostgresStorageConnector, using the [knex](http://knexjs.org/) query builder.

## Configuration

The configuration of the storage connectors is saved under the `connectors` top-level key in your application 
configuration. Each connector configuration is indexed by the name of the connector in the `connectors` object.

```typescript
interface ConfigInterface {
    connectors: {
        ConnnectorName: object;
    };
}
```

## Storage connectors reference

`@gyraff/connector` provides the base storage connector factory `StorageConnector` which is a 
[CFF](Composable-factory-functions) function that implements the `StorageConnectorInterface` contract:

```typescript
interface StorageConnectorInterface {
    config: any;
    connection: any;
    getConfig(): any;
    getConnection(): Promise<any>;
    createConnection(): Promise<any>;
}
```

The `StorageConnector` factory has the following signature:

```typescript
function StorageConnector(args: { config: any }): storageConnectorInstance;
```

* `args.config`: The connector configuration.

Returns `storageConnectorInstance` which provides the following methods:

#### storageConnectorInstance.getConfig()

Retreive the connection's configuration.

#### storageConnectorInstance.getConnection()

Return an established storage connection or create new one. 

#### storageConnectorInstance.createConnection()

Create a new storage connector connection. 

## Built-in storage connectors

`SQLiteStorageConnector`, `MySQLStorageConnector`, and `PostgresStorageConnector` are [CFF](Composable-factory-functions) 
that extend `RDMSStorageConnector`, the base factory for RDMS storage backends. 

The `RDMSStorageConnector` implements the `RDMSStorageConnectorInterface` contract.

```typescript
interface RDMSStorageConnectorInterface extends StorageConnectorInterface {
    getConnection(): Promise<Knex>;
    createConnection(): Promise<Knex>;
    getConfig(): Knex.Config;
}
```

### SQLite storage connector

```typescript
function SQLiteStorageConnector(args: { config: Knex.Config }): SQLiteStorageConnectorInstance;
```

#### Configuration

```typescript
interface ConfigInterface {
    connectors: {
        SQLiteStorageConnector: Knex.Config;
    };
}
```

See [Knex configuration](http://knexjs.org/) for more details.

Example:

```typescript
//./src/config/default.ts

export const config: ApplicationConfigInterface = {
    // ...
    connectors: {
        SQLiteStorageConnector: {
            client: 'sqlite3',
            useNullAsDefault: true,
            debug: false,
            connection: {
                filename: `${baseDir}/data/SQLiteStorage/app.db`,
            },
        },
    },
}
```

#### Usage

```typescript
import { getConnector, SQLiteStorageConnectorType } from `@gyraff/connector`;

const connector: SQLiteStorageConnectorType = getConnector('SQLiteStorageConnector');
connector.getConnection().then((connection) => {
    // ...
});
```

### MySQL storage connector

```typescript
function MySQLStorageConnector(args: { config: Knex.Config }): MySQLStorageConnectorInstance;
```

#### Configuration

```typescript
interface ConfigInterface {
    connectors: {
        MySQLStorageConnector: Knex.Config;
    };
}
```

See [Knex configuration](http://knexjs.org/) for more details.

Example:

```typescript
//./src/config/default.ts

export const config: ApplicationConfigInterface = {
    // ...
    connectors: {
        MySQLStorageConnector: {
            client: 'mysql',
            useNullAsDefault: true,
            debug: false,
            connection: {
                host : '127.0.0.1',
                user : 'your_database_user',
                password : 'your_database_password',
                database : 'your_database'
            }
        },
    },
}
```

#### Usage

```typescript
import { getConnector, MySQLStorageConnectorType } from `@gyraff/connector`;

const connector: MySQLStorageConnectorType = getConnector('MySQLStorageConnector');
connector.getConnection().then((connection) => {
    // ...
});
```

### Postgres storage connector

TBD

### Redis storage connector

`RedisStorageConnector` is a [CFF](Composable-factory-functions) that extends the base `StorageConnector` factory.

```typescript
import { ClientOpts } from 'redis';

function RedisStorageConnector(args: { config: ClientOpts }): RedisStorageConnectorInstance;
```

The `RedisStorageConnector` implements the `RedisStorageConnectorInterface` contract:

```typescript
import { ClientOpts, RedisClient } from 'redis';

export interface RedisStorageConnectorInterface extends StorageConnectorInterface {
    getConnection(): Promise<RedisClient>;
    createConnection(): Promise<RedisClient>;
    getConfig(): ClientOpts;
}
```

#### Configuration

```typescript
import { ClientOpts } from 'redis';

interface ConfigInterface {
    connectors: {
        RedisStorageConnector: ClientOpts;
    };
}
```

* Example:

```typescript
//./src/config/default.ts

export const config: ApplicationConfigInterface = {
    // ...
    connectors: {
        RedisStorageConnector: {
           host: '127.0.0.1',
           port: 6379
        },
    },
}
```

#### Usage

```typescript
import { getConnector, RedisStorageConnectorInterface } from `@gyraff/connector`;

const connector: RedisStorageConnectorInterface = getConnector('RedisStorageConnector');
connector.getConnection().then((connection) => {
    // ...
});
```

### IORedis storage connector

`RedisStorageConnector` is a [CFF](Composable-factory-functions) that extends the base `StorageConnector` factory.

```typescript
import { RedisOptions } from 'ioredis';

function IORedisStorageConnector(args: { config: RedisOptions }): IORedisStorageConnectorInstance;
```

The `IORedisStorageConnector` implements the `IORedisStorageConnectorInterface` contract:

```typescript
import { Redis, RedisOptions } from 'ioredis';

export interface IORedisStorageConnectorInterface extends StorageConnectorInterface {
    getConnection(): Promise<Redis>;
    createConnection(): Promise<Redis>;
    getConfig(): RedisOptions;
}
```

#### Configuration

```typescript
import { RedisOptions } from 'ioredis';

interface ConfigInterface {
    connectors: {
        IORedisStorageConnector: RedisOptions;
    };
}
```

* Example:

```typescript
//./src/config/default.ts

export const config: ApplicationConfigInterface = {
    // ...
    connectors: {
        IORedisStorageConnector: {
           host: '127.0.0.1',
           port: 6379
        },
    },
}
```
#### Usage

```typescript
import { getConnector, IORedisStorageConnectorInterface } from `@gyraff/connector`;

const connector: IORedisStorageConnectorInterface = getConnector('IORedisStorageConnector');
connector.getConnection().then((connection) => {
    // ...
});
```

### MongoDB storage connector

`MongoDBStorageConnector` is a [CFF](Composable-factory-functions) that extends the base `StorageConnector` factory.

```typescript
import { MongoClientOptions } from "mongodb";

function MongoDBStorageConnector(args: { config: { uri: string; options: MongoClientOptions } }): mongoDBStorageConnectorInstance;
```

The `MongoDBStorageConnector` implements the `MongoDBStorageConnectorInterface` contract:

```typescript
import { MongoClient, MongoClientOptions } from "mongodb";

interface MongoDBConfigInterface {
    uri: string;
    options: MongoClientOptions;
}

interface MongoDBStorageConnectorInterface extends StorageConnectorInterface {
    getConnection(): Promise<MongoClient>;
    createConnection(): Promise<MongoClient>;
    getConfig(): MongoDBConfigInterface;
}
```

#### Configuration

```typescript
import { MongoClientOptions } from "mongodb";

interface ConfigInterface {
    connectors: {
        MongoDBStorageConnector: {
            uri: string;
            options: MongoClientOptions;
        };
    };
}
```

* Example:

```typescript
//./src/config/default.ts

export const config: ApplicationConfigInterface = {
    // ...
    connectors: {
        MongoDBStorageConnector: {
            uri: 'mongodb://172.16.120.128',
            options: { useUnifiedTopology: true }
        }
    }
}
```
#### Usage

```typescript
import { setConfig, getConnector } from '@gyraff/connector';
import {MongoClient} from "mongodb";

const connector = getConnector('MongoDBStorageConnector');
connector.getConnection().then((connection) => {
    expect(connection instanceof MongoClient).toBe(true);
});
```

