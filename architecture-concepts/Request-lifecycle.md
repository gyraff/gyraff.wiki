[Home](https://github.com/gyraff/gyraff/wiki) »  Architecture concepts » Request lifecycle

The following diagram provides an overview of a typical request lifecycle within a `Gyraff` application:

![Gyraff Request lifecycle](architecture-concepts/images/gyraff-request-lifecycle.png)

The main application layers:

* [Router](Router): Defines API endpoints exposed by the application.

* [Middleware](Middleware): Performs preprocessing/postprocessing tasks on the incoming request.

* [Controller](Controller): Validates and delegates the request payload the service layer, where the business logic takes place. Returns 
a response using the view layer.

* [Service](Service): Processes the request, performs business handling logic.

* [Model](Model): Validates and encapsulates the business entity. 

* [Repository](Repository): Provides an interface for persisting and retrieving business entities from the persistence layer.

* [Repository storage](Repository-storage): The persistence layer is the place where data store queries are built and executed using a 
storage connector.

* [Storage connector](Storage-connectors): The communicator between the storage layer and the storage backend. Executes data storage 
queries, returns raw data from the backend.

* [View](View): Validates and formats the response payload.
