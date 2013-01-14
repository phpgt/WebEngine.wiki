## Database (DDL) Naming Conventions
### Table Names
Tables should be names using CamelCase, in singular rather than plural.  For example, a table listing Company Types would be called `CompanyType`.  

If the table is part of a Table Collection and is not the main table within the collection, the table's name should be prefixed by the name of the table collection.  So for example, if the Company Type table was part of the Company table collection, its name would be `Company_CompanyType`.  

The name of the main table in the collection should match the name of the table collection (or rather the other way around - the table collection should be named after the main table) and so does not need to prefixed.  So the Company table would simply be called `Company`.