The App folder has a total of 8 subfolders. Each of them has its own purpose and some are more important than others. This page will explain how this structure will contribute to your project.

# Folder structure

* **/app** - *All custom files are stored here*
* **/app/controllers** - *Controllers*
* **/app/environments** - *Environmental configuration*
* **/app/localisations** - *For your different Locale*
* **/app/public** - *Static folder. This is where you leave your assets since it will be directly accessible from your browser.*
* **/app/routes** - *routes defined in JSON files*
* **/app/templates** - *Templates*
* **/app/templates/layouts** - *Layouts*
* **/app/templates/emails** - *Emails*
* **/app/templates/partials** - *Partials*
* **/app/views** - *ViewControllers*

# Components

* Controller
* ViewController
* Environment
* Localisation
* Route
* Template

## Controller

In a Controller you can write methods that define what happens after a request is called.

A Controller is represented as a .js file. (For example: *AuthenticationController.js* or *PostController.js*)
Controller files are to be stored in the *app/controllers/* folder. You can have as many Controller files as you want.


## ViewController

A ViewController is very similar to a controller, but it used specifically for serving webpages rather than handling general requests.

A ViewController is represented as a .js file. (For example: *LoginViewController.js* or *HomeViewController.js*)
ViewController files are to be stored in the *app/views/* folder. You can have as many ViewController files as you want.


## Environment

In the Environment you can define things such as database connections, email accounts, permissions, port number, etc.

*development.environment.json*
```
{
  "title": "My App",
  "domain": "localhost",
  "host": "127.0.0.1",
  "port": 80,
  "isUsingSSL": false,
  "useWebSockets": false,
  "useMiddleware": true,
  "useEmail": false,
  "logHTTPRequestsToConsole": true,
  "database": {
    "host": "localhost",
    "user": "root",
    "password": "password",
    "database": "my_database"
  },
  "email": {
    "noreply": {
      "name": "MyApp",
      "host": "mail.example.com",
      "port": 587,
      "auth": {
        "user": "noreply@example.com",
        "pass": "password"
      }
    }
  }
}
```

The Environment is represented as a .environment.json file. (For example: *development.environment.json* or *production.environment.json*)
Environment files are to be stored in the *app/environments/* folder. You can have as many Environment files as you want. (Note: You will have to specify a preference)


## Localisation

A Localisation is for specifying different languages.

*nl_NL.json*
```
{
    "Welcome": "Welkom",
    "Welcome to the home page!": "Welkom op de hoofd pagina!",
    "Return to menu": "Terug naar menu",
    "Cancel": "Annuleren",
    "Save": "Opslaan",
    "Edit": "Wijzigen",
    "Yes": "Ja",
    "yes": "ja",
    "No": "Nee",
    "no": "nee"
}
```

A Localisation is represented as a .json file. (For example: *en_US.json*, *en_GB.json* or, *nl_NL.json*)
Localisation files are to be stored in the *app/localisations/* folder. You can have as many Localisation files as you want.


## Route

A Route defines all the different http paths of your application.

*exampleRoutes.json*
```
[
    {
        "path": "/examples/test1",
        "method": "GET",
        "controller": "ExampleController",
        "handler": "handler1"
    },
    {
        "path": "/examples/test2",
        "method": "POST",
        "controller": "ExampleController",
        "handler": "handler2"
    }
]
```

All your routes are defined in a Route file which is represented as a .json file. (For example: *authentication.json*)
Route files are to be stored in the *app/routes/* folder. You can have as many Route files as you want.


## Template

A Template holds the HTML of a page or email that needs to be used multiple times.
There are several different variants of templates. There are layouts, partials, emails. They each have their own folders. Everything else simply goes in the *app/templates/* folder

A Template is represented as a .hbs file. (For example: *advancedTable.hbs* or *default.layout.hbs*)
Template files are to be stored in the *app/templates/* folder. You can have as many Template files as you want.