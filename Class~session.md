The PHP session can become littered with variables if not carefully managed.  As PHP.Gt uses the session to manage the `User` PageTool and various Auth related variables, it's not advisable to empty the session on user-logout by simply calling `session_destroy()`.

PHP.Gt has a utility class to help you to manage and structure your application's session variables, and a straightforward way of clearing them (on logout for example).

## The `Session` class
The class is very straightforward to use and always accessed statically.  It implements a hierarchy that's analogous to php namespaces.

### Setting variables
You should store your application variables under a top-level key.  For example:
```php
Session::set("MyTestApp.variable1", "value1");
```
### Accessing variables
You then access the variable the same way:
```php
Session::get("MyTestApp.variable1");
```
### Deleting variables:
You can delete all of them in one go at logout or remove specific variables:
```php
Session::delete("MyTestApp");
// or
Session::delete("MyTestApp.variable1");
```
### Checking if variables exist:
The exists method will check to see if a key exists:
```php
Session::exists("MyTestApp.variable1");
```
## Grouping variables under a hierarchy
If you have functional areas within your application you might want to group them together:
```php
Session::set("MyTestApp.area1.variable1", "value1");
Session::set("MyTestApp.area1.variable2", "value2");
Session::set("MyTestApp.area2.variable1", "value3");
```
The Session class methods then provide some useful additional features, aligned to your tree structure:
```php
Session::get("MyTestApp.area1");
```
would return an array of all of the variables under area1 (so `[ "variable1" => "value1", "varaible2" => "value2" ]` in this case).  You can still access the variables directly of course by accessing using the fully qualified name:
```php
Session::get("MyTestApp.area1.variable1");
```
You can use the delete method to "prune the tree" - removing all `MyTestApp.area1` variables in one go without touching those in area2:
```php
Session::delete("MyTestApp.area1");
```