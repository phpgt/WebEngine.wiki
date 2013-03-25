PHP itself has a bunch of database abstraction layers (DALs) built in. The one used internally by PHP.Gt is [PHP Data Objects](http://www.php.net/manual/en/book.pdo.php), and comes with many benefits over direct queries to the database from within PHP code.

PHP.Gt's API is a layer on top of the DAL which is what you use as an application developer to interface with a data source. The API system is intended to:

1. Abstract the database, allowing for advanced data manipulation when necessary.
2. Create a single point of access to the data via code **and** webservices.
3. Allow non-standard or external data sources to be accessed in the same abstracted way.

There are two layers with API usage within PHP.Gt. The lowest level is the physical SQL queries and procedures, which are located within the `Database` directory of your application's directory structure. The second is the `Api` class extensions, which are optional additions to your codebase when required, which are located within the `Api` directory of your application's directory structure.

Within `PageCode` and `PageTool` classes, the `$api` object is available for you to access your persistent data. The `$api` object acts as an associative array to what is referred to as **Table Collections**.

##Table Collections

A `Table Collection` is a name for one or more SQL tables that are heavily dependant on each other, or fit into a specific category. For example, a Table Collection called "Shop" - used to provide e-commerce functionality to a website - may consist of the following tables: `Shop_Product`, `Shop_Category`, `Shop_Customer`, etc.

The most minimal requirement to start using the `$api` object to interact with your database is the following:

* A named Table Collection directory, as a sub-directory of "Database".
* A table creation script for each table within the collection.
* At least one named query/procedure script within the Table Collection.

To continue with the shop example, a very basic example of the directory structure would be the following:

```
AppRoot
 - Database
    - Shop
        _CreateTable-001-Shop_Category.sql
        _CreateTable-002-Shop_Product.sql
        GetAllCategories.sql
        GetAllProductsInCategory.sql
```

PHP.Gt uses underscore-prefixed files in a Table Collection to automatically deploy the database when it is used for the first time. Files starting with an underscore should be SQL files that follow a particular set of rules as described in the [automatic deployment](missing-link) chapter. They will be executed in alphabetical order, hence the necessity of using a numbering system within the file names.

The two action queries, "GetAllCategories" and "GetAllProductsInCategory", are simply named queries that either perform an action or return a result set. In this case, their names clearly identify what it is they do.

Now the Table Collection is in place, it can be interfaced within PageCode or PageTool classes in the following way:

```php
$categoryList = $api["Shop"]->getAllCategories();

// Loop over all returned categories, assuming a field in the result is "ID".
foreach($categoryList as $category) {
    $productList = $api["Shop"]->getAllProductsInCategory(["ID" => $category["ID"]]);

    foreach($productList as $product) {
        // Do something with each product.
    }
}
```

All SQL files in a Table Collection directory contain simple, pure queries. There can be one or more queries in each SQL file, calls to stored procedures, and named placeholders for injecting variables from your code.

As an example, the `GetAllProductsInCategory.sql` file's contents is the following:

```sql
select
  ID,
  FK_Shop_Category,
  name,
  description,
  price
from
  Shop_Product
where
  FK_Shop_Category = :ID    # Named placeholder "ID", injected by PHP.
  
```

The result of calling this query with the PHP code `$productList = $api["Shop"]->getAllProductsInCategory(["ID" => $category["ID"]]);` will be a numeric-indexed array containing associative arrays with the keys "ID", "FK_Shop_Category", "name", "description", "price".

`$productList` can then be iterated over - each element in the array represents a row of the executed query.

There is also a shorthand way of accessing the _first_ element of the result set - this is by simply accessing the API result object as an associative array. This is helpful for when you only require the first result, or you know that there is only ever going to be one result returned.

For example:

```php
$productList = $api["Shop"]->getAllProductsInCategory(["ID" => $category["ID"]]);

// Assume $productList contains 5 products.

$firstProduct = $productList[0];
$firstProductName = $firstProduct["name"];

// Shorthand for accessing the first element:
$firstProductName = $productList["name"];
``` 

## The API object
The Api object, which is returned by `$api["TableCollectionName"]` extends the PHP.Gt object `Api`, but the implementation of this class is optional in applications.

Most things basic applications need can be achieved by using a single simple SQL query for each action required on the database. When the result of calling these queries through the `$api` system fully achieves the need of the application, there is no need to implement the `Api` class. 

Implementing an Api class is needed when:

* What your application needs can't be achieved in single query files (or it becomes too complex).
* When your application needs to access a non-SQL data source
* When your application needs to serve TableCollection actions via HTTP webservices (for AJAX).

> Key point: The `$api` object available in PageCode and PageTool classes is used to access Table Collections via an associative array. Table Collections consist of named "actions" as SQL files that can have their functionality extended/manipulated/filtered by Api classes *or* Api classes can implement the action themselves, without the need of SQL.

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)