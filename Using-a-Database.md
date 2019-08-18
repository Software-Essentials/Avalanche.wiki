Using Databases is very easy. The `database` is accessible from anywhere because it is part of the `global` hash. so using `global.database.query(query, parameters, callback)` would be an example of how to use it.

# Using a database

**Make sure you have configured your `Environment` properly.**
```
"database": {
  "host": "localhost",
  "user": "root",
  "password": "password",
  "database": "my_database"
}
```

**Fetch data with the model.**
in this example we assume you have already created a model named "Post" in your models folder.
```
const Post = require("app/models/Post.js");

const onSuccess = ({results}) => {
  console.log("Results from model: ", results);
}
const onFailure = ({error}) => {
  console.log("Failed to fetch: ", error.message);
}
Post.all({onSuccess, onFailure});
```

**Manually query the database.**
```
const query = "SELECT * FROM Post WHERE user_id = ?";
const parameters = [userID];
global.database.query(query, params, (error, results, fields) => {
  if (error) {
    console.log("Failed to fetch: ", error.message);
  } else {
    console.log("Results from query: ", results);
  }
});
```

There are also a few examples available where databases are used.