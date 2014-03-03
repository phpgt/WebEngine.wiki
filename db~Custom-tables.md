## Creating Custom Database Tables
PHP.Gt will automatically run all \_Create scripts for a particular table collection when the table collection is first accessed (e.g. `$api["Company"]->getAll();`), so long as the conventions are followed.

If there is no mysql user named Gt_<AppName>, PHP.Gt will prompt you for the mysql root password when you first access a page and will give you the option to either create the user and the schema, or provide you with the script to do so yourself.  

If the mysql user Gt_<AppName> already exists but the schema doesn't, PHP.Gt will fail with an error message (to avoid schema clashes).

### Default Schema User Password
By default the database password is generated using the AppName, hashed with the salt stored in Security.cfg.php.  This process is used to make it easy to get started developing with PHP.Gt straight away.  **BEFORE DEPLOYING TO PRODUCTION YOU SHOULD MANUALLY SET THE DATABASE PASSWORD IN Database.cfg.php** so that PHP.Gt will create the user with the correct password.

### Script naming
Syntax: `/Database/<TableCollectionName>/_Create-<xxx>-<TableName>.sql`
  * Table creation scripts (and field names, keys etc) should be created according to the [coding-guidelines](coding guidelines).
  * Table create scripts should be stored in the top-level Database folder, and organised into folders according to the names of the table collections.  For example, database scripts relating to a User might be stored in the `Database/User` folder.  NB: Subfolders are not permitted - so SQL files stored in a `Database/User/Retrieve` folder would not be found by PHP.Gt.

### Script contents
  * Scripts will be run inside the Gt_<AppName> database, so for portability should NOT contain the Schema name if it can be avoided (i.e. `CREATE TABLE 'MyTable'` instead of `CREATE TABLE 'AppName'.'MyTable'`)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)