[Home](https://github.com/gyraff/gyraff/wiki) »  Configuration

To bootstrap your application, you need to provide the configuration directory from where the framework 
loads the configuration files. Each configuration file holds configuration values for an environment where 
the application is running. 

Before creating any environment file, you need first to create a default configuration file with a name 
`default.ts (.js)`. The default configuration file holds all the configuration parameters of your application and it 
is the base for your environment files. Your environment files hold only the parameters that need to be changed for 
a given environment. These values overwrite the ones from the default configuration file.

All configuration files should export the configuration under the key `config`.

Example:

Let's create a default configuration:

```typescript
// ./src/config/default.ts
export const config = {
    a: 1,
    b: {
        c: 4,
        d: {
            e: 5,
            f: 6        
        }    
    }
}
```

Overwriting `config.b.d.f` parameter value for the development environment:

```typescript
// ./src/config/development.ts
export const config = {
    b: {
        d: {
            f: 333 
        }    
    }
}
```

The resulting configuration object would be:

```typescript
{
    a: 1,
    b: {
        c: 4,
        d: {
            e: 5,
            f: 333        
        }    
    }
}
```

Configuration files are named after the environment's name which is retrieved from the `process.env.NODE_ENV` variable. 
The default environment name is `development` and the correspondent configuration file is `development.ts` 
(or `development.js`).

For some configuration parameters, values from the environment variables take precedence. Environment variables can be
stored in a `.env` file located in your application root directory.

## System configuration

### port

Optional. The HTTP port for your application to listen on. By default, 3000. 

You can also use `GYRAFF_PORT` environment variable to set up the HTTP port. 

### baseDir

Required. This is your application root directory, the place for your application files. 

The equivalent environment variable for the application base directory is `GYRAFF_BASE_DIR`.

#### Other important directories

* `src`: Source directory.By default, your application `src` directory, is located under 
`your-application-base-dir/src` folder. The framework loads your [service factories](Service-container) and registers them in the 
service container, from the `src` directory.

* `routes`: The routing directory where your save you route files. By default, the routing directory is located under 
`your-application-base-dir/src/routes` folder. See [Router](Router) for more details about route files.

* `config`: The configuration directory. By default, you save your configuration files are 
`your-application-base-dir/src/config` directory.

## Migration and seeding configuration

See [Migration and seeding](Migration-and-seeding) usage reference for more details.

## Storage connectors configuration

See [Storage connectors](Storage-connectors) usage reference for more details.

## Logging configuration

See [Logger](Logger) usage reference for more details.



