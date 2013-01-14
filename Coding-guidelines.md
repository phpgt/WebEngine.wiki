## Database (DDL) Naming Conventions
Note: 
  * PascalCase: Words are concatenated together, with each new word using a capital letter.
  * camelCase: Words are concatenated together, with each word using a capital letter EXCEPT for the first word.
In acronyms of two or fewer letters (such as ID or IO), both letters are capitalised.  For example:
  * both PascalCase and camelCase: `IDForUser`.
In acronyms of three or more letters (such as HTML), only the first letter would be capitalised (subject to the camelCase rule of having a lowercase letter for the first word).  For example: 
  * PascalCase: HtmlElement
  * camelCase: htmlElement

### Table Names
Syntax: `<TableCollectionName>_<TableName>
  * Tables should be names using PascalCase, in singular rather than plural.  For example, a table listing Company Types would be called `CompanyType`.  
  * If the table is part of a Table Collection and is not the main table within the collection, the table's name should be prefixed by the name of the table collection.  So for example, if the Company Type table was part of the Company table collection, its name would be `Company_CompanyType`.  
  * The name of the main table in the collection should match the name of the table collection (or rather the other way around - the table collection should be named after the main table) and so does not need to prefixed.  So the Company table would simply be called `Company`.

### Column Names
Syntax: <fieldName>
  * Column names use camelCase.  For example: `emailAddress`
  * Columns used as foreign-key references to other tables should be prefixed with `FK_`.  For example: `FK_User.ID`

### Indexes
Syntax: <INDEXTYPE>_<fieldName>__<secondFieldName>
  * Index names should be formed from the type of index (e.g. UNIQUE or INDEX) followed by an underscore followed by the name of the column being indexed.  For example: `UNIQUE_emailAddress`
  * If the index applies to two columns, separate them with two underscores.  For example: `INDEX_emailAddress__telephone`

## Foreign Key Constraints
Syntax: FK_<ThisTableName>__<OtherTableName>__<OptionalDescription>
  * Foreign key constraint names must be unique across a database, so they start with the FK_ prefix and are formed from the two table names (separated by two underscores) and suffixed with an optional description.  For example: `FK_User__UserDetails__EmailAddressConstraint`