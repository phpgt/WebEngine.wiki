> The Database repository is separately maintained at https://github.com/PhpGt/Database

The database layer of PHP.Gt encloses your application's database scripts within a simple and standardised interface, separating database access from your page logic.

## Connecting to a database

// TODO: config.ini and link to how to use multiple configuration files.

// TODO: create new databases with migrations (link to below section)

## Performing queries

// TODO: database property of logic class

// TODO: Call queries organised by query collection (link to below section)

// TODO: Extending queries using SqlBuilder (link to below section)

### Binding data parameters

// TODO: Bind iterable key-value pairs to named parameters or single variables to question marks within query.

// TODO: Named parameters bound using key-value pairs.

// TODO: Question marks bound in order, passed into query function as variable arguments.

// TODO: Use of `:orderBy` and `:limit`, and why these have been implemented by Gt and not PDO.

## Query collections

// TODO.

## Working with ResultSet objects

// TODO: Iterating, counting, etc.

// TODO: Casting ResultSets to custom objects (manual for now, as issue #80 is still in question form). 

## Migrations

// TODO: numbered queries

// TODO: migration integrity hashes