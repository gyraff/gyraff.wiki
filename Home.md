**Gyraff** is a lightweight TypeScript/JavaScript web framework, based on [Koa](https://koajs.com/), that follows key 
principles of software development (SOLID, Least Astonishment, DRY, KISS, etc.) with the aim of enabling you to: 

  * Quickly develop maintainable complex backend applications.
    
  * Enforce consistency at different application layers by using JSON Schemas.
    
  * Separate the application data from the business logic with the help of services, repositories, models and 
  connectors, making the integration with various databases and external web services clean and hassle free.
    
  * Improve your code quality by offering first class support for TypeScript.

## Quickstart

The application structure is an important part of its architecture. The framework's goal is to create a clean and 
a maintainable code. The application files and folders are structured and organized in a way that reflects their 
role within the application.

The application structure looks like:

```text
project-name/
    src/
        controllers/
        models/
        services/
        repositories/
        validators/
        views/
        routes/
        middleware/
            app/
            routes/
        config/
    tests/
    data/
        logs/
    docs/
```

The framework comes with a generator which creates a new project from scratch. The generator helps you to save time 
by not repeating the same stuff again and again. Also it is a way to keep you focused on your priority tasks without 
distracting you by creating project's files and directories.  

First install the generator globally:

```text
npm install @gyraff/generator -g 
```

Then create a new `Gyraff` application, let'a call it `books-shop`:  

```text
cd /project/directory
gyraff application new books-shop --appLang ts
```

* `--appLang`: Use `ts` if you are working on a TypeScript project, otherwise `js` to create a JavaScript application.

At this point, the necessary files and folder of our new application are created.

The next step is to create a new application module. An application module is a set of a controller, a service, 
a validator, a view, a repository etc.

Let's create a new module called `books`:

```text
$ cd /project/directory/books-shop
$ gyraff module new books
```

Now you should take a look at the created files and make any required changes to match your application requirements.

See [Application generator](Application-generator) for more details. 
