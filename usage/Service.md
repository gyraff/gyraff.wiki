[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Service

Any request related business logic should be performed in the business layer: this layer is called a Service. 

Services are controller independent, which means that they can be used from anywhere in your application and apart 
from their main role which is the business logic handling, they need to create, manipulate and save application 
data. For this reason, the [Repository layer](Repository) is introduced for persisting application data (e.i. models).

## Creating a service

The application services are created the same way as any other components using [CFF](Composable-factory-functions). For 
managing services' dependencies, and using services in other components within the application (for example, 
 in your controller) the module file of a given service must export a [service factory](Service-container) as shown 
 in the following example: 

```typescript
import { BooksServiceInterface } from './contract';
import { ComposableFactory } from '@gyraff/factory';
import { ModelFactoryType } from '@gyraff/model';
import { BooksRepositoryFactoryType } from '../../repositories/books/contract';

export function $BooksService(
    BookModel: ModelFactoryType,
    BooksRepository: BooksRepositoryFactoryType,
) {
    const booksRepository = BooksRepository();
    return ComposableFactory<BooksServiceInterface>({
        async index(params = {}) {
            return this.booksRepository.find(params);
        },
    });
}
```
