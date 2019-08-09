
There are two ways to call the CLI: `avalanche` or `ava`.
In the documentation below we will be using `avalanche` as the standard.


# Commands

## Initialise

```
$ avalanche init [example name]
```

This command builds the skeleton structure of your codebase. If you specify an example; the project will be initialised with example files.


## Run

```
$ avalanche run [environment name] [-reload]
```

This command runs your app. If you specify an environment, it will use that environment. If you don't specify an environment the application will run with the preferred environment.


## Update

```
$ avalanche update
```

This command updates the framework.


## Fix

```
$ avalanche fix
```

This command clears the cache and restores the project structure. By default it will not alter any of your existing work.


## Version

```
$ avalanche version
```

Prints the version to the terminal.


## Make

**BETA FEATURE**

```
$ avalanche make view <name>
```

```
$ avalanche make controller <name>
```

```
$ avalanche make environment <name>
```

This command adds a component to your project.


## Add partials

**BETA FEATURE**

```
$ avalanche install [authentication|frontend|backend|api]
```

This command adds files to your codebase.