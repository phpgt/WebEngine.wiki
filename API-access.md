The API is a layer on top of the DAL (database access layer), intended to:

1. Abstract the database, allowing for advanced data manipulation if necessary.
2. Create a single point of access to the data via code *and* webservices.
3. Allow non-standard or external data sources to be accessed easily.

Within PageCode and PageTool classes, the $api object is available for you to query the database or other data source. The $api object acts as an associative array to what is referred to as **Table Collections**.

A Table Collection is one or more SQL tables that are heavily dependant on each other, or fit into a specific category. For example, a Table Collection "Shop" - used to provide e-commerce functionality to a website - may consist of the following tables: Shop_Item, Shop_Category, Shop_Customer, etc.

// TODO: Complete docs.

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)