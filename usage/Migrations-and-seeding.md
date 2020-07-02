[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Migrations and seeding

Using migrations & seeding is the best way to go for keeping your database updated with your models that may change 
during the application's development lifecycle.

The process of running migrations along with seeding the database takes part of the application's bootstrap with the 
help of `@gyraff/migration` which is built on the top of [Knex migration](http://knexjs.org/). 

The concept behind `@gyraff/migration` is to automate the process of running migrations and seeding by using structured 
configuration which can be parsed to determine which database needs to be migrated, what connector to use in order 
to connect to, and from where the migration and seeding files can be loaded.

## Configuration

The migration and seeding parameters are saved under the top-level `migration` key in your application configuration:

```typescript
export const config: ApplicationConfigInterface = {
    // ...
    migration: {
        SQLiteStorageConnector: {
            dir: process.env.GYRAFF_SQLITE_MIGRATION_DIR || path.normalize(`${__dirname}/../../data/SQLiteStorage/migrations`),
            autoMigrate: true,
            seeds: {
                dir: process.env.GYRAFF_SQLITE_SEEDER_DIR || path.normalize(`${__dirname}/../../data/SQLiteStorage/seeds`),
                autoSeed: true,
            },
        },        
    },
}
```

* `config.migration`: The migration configuration object.

* `config.migration[connectorName]`: Required. The storage connector name.

* `config.migration[connectorName].dir`: Required. The directory where the migration files are saved. Migration files directory is 
`baseDir/data/migration`.

* `config.migration[connectorName].autoMigrate`: Required. Whether to automatically run migrations during the application's 
bootstrap. At this time, the only option to run your migrations, is set this parameter to `true`,

* `config.migration[connectorName].seeds`: Optional. Seeds parameters.

* `config.migration[connectorName].seeds.dir`: Required. The directory where the seed files are saved.

* `config.migration[connectorName].seeds.autoSeed` Required. Whether to run auto-seeding during the application's bootstrap. 
At this time, the only option for seeding your storage is set this parameter to `true`.

## Migrations and seeding reference

### Creating migration files

TBD

### Creating seed files

TBD