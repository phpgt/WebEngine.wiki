Whether you are interacting with an SQL database or simply storing data in a CSV file, there needs to be a well-defined protocol for doing so. That's where the API system comes in; here an API is a rest-like interface that is used to contain and organise the data access side to your applications.

An API in your application is a set of Logic files used to standardise data manipulation for your application's internal code, and your application's external web services. The code that drives your application's API can be SQL for performing queries directly in your database of choice, or PHP to interface with one of many no-SQL storage mechanisms (or one of your own).

Just like your application's pages have a View (the HTML) and Logic, your application's API has a View (the JSON or XML response) and Logic (the SQL or PHP code that interfaces with the data).

Components of an API
====================

An API consists of the following chain of objects within the `\Gt\Api` namespace:

* `Accessor` - the object interfaced from within the Page Logic via `$this->api`
* `Component` - 
* `Endpoint` - 
* `Payload` - 

Creating an API
===============

Within your application's `src/` directory, the `Api/` directory acts as the base directory for storing all API scripts. Within the API base directory should be a version subdirectory used for maintaining multiple versions of all API scripts.

Using an API
============

###Notes

`$this->api->shop->category->listItems()` references one of the following files:

* `src/Api/v1/Shop/Category/listItems.sql` for raw SQL response

Or for interacting with another API mechanism (CSV, mongo, Google Sheets, etc):

* `src/Api/v1/Shop/Category/listItems.php`
* `src/Api/v1/Shop/Category.php` - `Category::listItems()`