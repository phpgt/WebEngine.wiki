Whether you are interacting with an SQL database or simply storing data in a CSV file, there needs to be a well-defined protocol for doing so. That's where the API system comes in.

An API in your application is a set of Logic files used to standardise data manipulation for your application's internal code, and your application's external web services. The code that drives your application's API can be SQL for performing queries directly in your database of choice, or PHP to interface with one of many no-SQL storage mechanisms (or one of your own).

Just like your application's pages have a View (the HTML) and Logic, your application's API has a View (the JSON or XML response) and Logic (the SQL or PHP code that interfaces with the data).

###Notes

`$this->api->shop->category->listItems()` references one of the following files:

* `src/Api/v1/Shop/Category/listItems.sql` for raw SQL response

Or for interacting with another API mechanism (CSV, mongo, Google Sheets, etc):

* `src/Api/v1/Shop/Category/listItems.php`
* `src/Api/v1/Shop/Category.php` - `Category::listItems()`