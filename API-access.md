PHP itself has a bunch of database abstraction layers (DALs) built in. The one used internally by PHP.Gt is [PHP Data Objects](http://www.php.net/manual/en/book.pdo.php), and comes with many benefits over direct queries to the database from within PHP code.

PHP.Gt's API is a layer on top of the DAL which is what you use as an application developer to interface with a data source. The API system is intended to:

1. Abstract the database, allowing for advanced data manipulation when necessary.
2. Create a single point of access to the data via code **and** webservices.
3. Allow non-standard or external data sources to be accessed in the same abstracted way.

There are two layers with API usage within PHP.Gt. The lowest level is the physical SQL queries and procedures, which are located within the `Database` directory of your application's directory structure. The second is the `Api` class extensions, which are optional additions to your codebase when required, which are located within the `Api` directory of your application's directory structure.

Within `PageCode` and `PageTool` classes, the `$api` object is available for you to access your persistent data. The `$api` object acts as an associative array to what is referred to as **Table Collections**.

##Table Collections

A `Table Collection` is one or more SQL tables that are heavily dependant on each other, or fit into a specific category. For example, a Table Collection `Shop` - used to provide e-commerce functionality to a website - may consist of the following tables: `Shop_Product`, `Shop_Category`, `Shop_Customer`, etc.

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)