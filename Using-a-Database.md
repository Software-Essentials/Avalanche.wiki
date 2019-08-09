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

**Prepare your request.**
```
const query = "SELECT * FROM Post WHERE user_id = ?";
const parameters = [userID];
global.database.query(query, params, (error, rows, fields) => {
});
```

There are also a few examples available where databases are used.