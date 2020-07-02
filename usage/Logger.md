[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Logger

Based on `winston`, the `@gyraff/logger` provides the default logger which is used by the framework and supports 
multiple options for storing your logs.

## Using the logger

To log a message, just include the logger as a dependency of your service factory. 

```typescript
import { Logger } from 'winston';

export function $MyFactory(logger: Logger) {
  return {
    someMethod() {
        logger.info('It works!');   
    }
  }
}
```

## Configuration

Logger parameters are saved in your application's configuration file under the top-level `logger` key: 

```typescript
export const config: ApplicationConfigInterface = {
    // env: ...,
    // baseDir: ...,
    // routesDir: ...,
    // logger: ...,
    // connectors: ...,
    logger: {
        transports: [
            new transports.Console({
                level: 'silly',
                format: format.combine(
                    format.colorize(),
                    format.timestamp(),
                    format.printf(({ level, message, timestamp }) => `${timestamp} ${level}: ${message}`),
                ),
            })        
        ]
    },
};
```

* `config.logger`: Winston configuration parameters. See [Winston docs](https://github.com/winstonjs/winston#creating-your-own-logger) 
for more details.

## Logger reference

`@gyraff/logger` returns an instance of the `winston` logger. For more details see 
[Winston API reference](https://github.com/winstonjs/winston).
