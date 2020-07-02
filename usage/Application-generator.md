[Home](https://github.com/gyraff/gyraff/wiki) »  Usage » Application generator

The application generator tool is your best friends for getting started, creating your application from scratch
, or adding a new module to your existing application.

The application generator enables your to save your time by not repeating the same stuff again and again.

## Application generator reference

`@gyraff/generator` is the application generator that you need to install globally.

```text
npm install @gyraff/generator -g
```

### Creating your application files

To create your application, switch your working directory to your `projects` directory and run

```text
gyraff application new <application name> --appLang <language name>
```

* `application name`: The name of your application in lowercase characters. For example `my-awesome-app`.

Supported arguments:

* `--appLang`: Required. This parameter tells the generator either to generate a `JavaScript` application or 
a `TypeScript` one. Possible values: `js`, `ts`

Example:

```text
gyraff application new my-awsome-app --appLang js
```  

At this point your application has been created, and its dependencies has been installed. 

The next step is to create a new application module.

### Creating a new application module

An application module is a set of files (controller, service, view, validator, repository, etc.) for a given 
application resource (for example `books`).

To create a new module, switch your location to your application directory that you just have created or created early.

```text
$ cd ./my-awesome-application
```

From the application directory you run 

```text
gyraff module new <module name> [--skipModel] [--skipController] [--skipRepository] [--skipValidator] [--skipRoutes] [--skipView]
```

* `module name`: Required.

Supported arguments:

* `--skipModel`: Optional.
* `--skipController`: Optional.
* `--skipRepository`: Optional.
* `--skipValidator`: Optional.
* `--skipRoutes`: Optional.
* `--skipView`: Optional.

Example:

```text
gyraff module new books
```
