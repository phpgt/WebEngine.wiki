## Database (DDL) Naming Conventions
Note: 
  * PascalCase: Words are concatenated together, with each new word using a capital letter.
  * camelCase: Words are concatenated together, with each word using a capital letter EXCEPT for the first word.
In acronyms of two or fewer letters (such as ID or IO), both letters are capitalised.  For example:
  * both PascalCase and camelCase: `IDForUser`
In acronyms of three or more letters (such as HTML), only the first letter would be capitalised (subject to the camelCase rule of having a lowercase letter for the first word).  For example: 
    * PascalCase: HtmlElement
    * camelCase: htmlElement

### Table Names
Syntax: `<TableCollectionName>_<TableName>`
  * Tables should be names using PascalCase, in singular rather than plural.  For example, a table listing Company Types would be called `CompanyType`
  * If the table is part of a Table Collection and is not the main table within the collection, the table's name should be prefixed by the name of the table collection.  So for example, if the Company Type table was part of the Company table collection, its name would be `Company_CompanyType`
  * The name of the main table in the collection should match the name of the table collection (or rather the other way around - the table collection should be named after the main table) and so does not need to prefixed.  So the Company table would simply be called `Company`

### Join Table Names
Syntax: `<TableA>__<TableB>`
  * Two underscores are used to separate the names of the two tables that are being joined.  So a table joining `Company` and `Company_LegalStatus` would be called `Company__Company_LegalStatus`
  * The more significant table name would normally be listed first.  It's normally obvious which table is more significant - it's higher up the hierarchy and fewer tables away from the User table.  That said, it's not really a key decision which order to put them in!

### Column Names
Syntax: `<fieldName>`
  * Column names use camelCase.  For example: `emailAddress`
  * Columns used as foreign-key references to other tables should be prefixed with `FK_`.  For example: `FK_User.ID`

### Indexes
Syntax: `<INDEXTYPE>_<fieldName>__<secondFieldName>`
  * Index names should be formed from the type of index (e.g. UNIQUE or INDEX) followed by an underscore followed by the name of the column being indexed.  For example: `UNIQUE_emailAddress`
  * If the index applies to two columns, separate them with two underscores.  For example: `INDEX_emailAddress__telephone`

### Foreign Key Constraints
Syntax: `FK_<ThisTableName>__<OtherTableName>__<OptionalDescription>`
  * Foreign key constraint names must be unique across a database, so they start with the FK_ prefix and are formed from the two table names (separated by two underscores) and suffixed with an optional description.  For example: `FK_User__UserDetails__EmailAddressConstraint`

## Filenames

### SQL

Files are grouped into directories for each table collection, and there are three types of file:
* Action scripts - a verb describing the action or outcome affecting the database.
* Creation scripts - A numerically ordered set of deployment scripts for creating the tables.
* Insertion scripts - A numerically ordered set of data insert scripts.

Action scripts are all pascal cased, for example `GetByID`, `Create`, and are contained within the table collection of what they return. For example, `GetByID` within the `User` table collection will get a user by ID. Action scripts that refer to two tables, such as getting all 'sales' of a particular 'user' should be put into the table collection `Sale`, as that is what they are returning.

Creation scripts start with an underscore, followed by CreateTable, a hyphen, the numerical order of creation, and then another optional hyphen and description. 

Insertion scripts start with an underscore, followed by InsertData, a hyphen, the numerical order of insertion, and then another optional hyphen and description. 

For example, scripts will be run in this order:

```
_CreateTable-001-UserType.sql
_CreateTable-002-User.sql
_InsertData-001-UserType.sql
_InsertData-002-User.sql
```

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)