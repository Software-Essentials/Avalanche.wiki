## `class AVADatabase`

Can be used to communicate with your database.

**List of functions:**
* **`query(query: String, parameters: Array, callback: Function)`** - Sends a query to the database.
* **`wipeAllTables(options: Object)`** - Drops all the tables in your database.
* **`createTable(name: String, columns: Array, options: Object)`** - Creates a table in your database.
* **`insertInto(name: String, data: Array, options: Object)`** - Inserts a record into your table.
* **`selectFromTable(name: String, options: Object)`** - Fetches data from your database.