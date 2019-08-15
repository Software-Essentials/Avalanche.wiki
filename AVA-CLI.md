
There are two ways to call the CLI: `avalanche` or `ava`.
In the documentation below we will be using `avalanche` as the standard.


# Commands

## Initialise

```
$ avalanche init [boilerplate name]
```

This command builds the skeleton structure of your codebase. If you specify an example; the project will be initialised with example files.


## Run

```
$ avalanche run [environment name]
```

This command runs your app. If you specify an environment, it will use that environment. If you don't specify an environment the application will run with the preferred environment.


## Migrate

```
$ avalanche migrate
```
This will scan your existing models. Based on that information it will build your database and storage structures.


## Seed

```
$ avalanche seed
```
This will seed your databases and storages with records in your seed files.


## Make

```
$ avalanche make
```
This command adds a component to your project.
If you don't specify a component after 'make' you will be prompted to choose a component (view, model or controller).

```
$ avalanche make view <name>
```
```
$ avalanche make controller <name>
```
```
$ avalanche make environment <name>
```


## Routes

```
$ avalanche routes
```
Shows you all the routes in your project.


## Info

```
$ avalanche info
```
Displays information about your project.


## Version

```
$ avalanche version
```
Prints the version to the terminal.