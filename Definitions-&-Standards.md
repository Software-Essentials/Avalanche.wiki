# Definitions & Standards

These are basic standards used by the Avalanche team. They are used in the framework and we recommend you use them in your project.

## Coding standards

**Examples:**

Function conventions
```
function name() {

}
```

If-statement conventions
```
if(condition) {
    
} else if(condition) {

} else {

}
```

Use consts unless you are planning on changing your variable.
```
const variableName = "value";
```

**Best practices**

Wrong:
```
doSomethingWith(getValue("value"));
```

Good:
```
const value = getValue("value");

doSomethingWith(value);
```

**store, destroy, update, show VS create, delete, edit, view**

*Use store, destroy, update, show for the backend. For example in URLs*

*Use create, delete, edit, view for the frontend. For example as a text in buttons*


## Guidelines

* We use [SemVer](http://semver.org/) as versioning format
* Function names are writen [camel case](https://en.wikipedia.org/wiki/Camel_case)
* Variable names are writen [camel case](https://en.wikipedia.org/wiki/Camel_case)
* JSON object keys are writen [camel case](https://en.wikipedia.org/wiki/Camel_case)
* Class names are writen [pascal case](http://wiki.c2.com/?PascalCase)
* Table column names are writen [snake case](https://en.wikipedia.org/wiki/Snake_case)
* Table names are writen as [singular nouns](https://www.k12reader.com/term/singular-nouns/)
* Foreign keys in database tables are usualy an integer with a length of **10**
* We use the [smartcommit](https://confluence.atlassian.com/fisheye/using-smart-commits-960155400.html) format with the issuekey followed by the time followed by the comment

**Smart commit example:**

```
AVA-1 #time 1h #comment Initial commit
```
