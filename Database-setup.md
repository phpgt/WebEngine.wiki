SQLite is a very good starting database for many projects, and it can cope with more real traffic than people often expect. For one application on one server, it is often entirely enough.

Sometimes a dedicated database server makes more sense. Common examples include several application servers sharing one data store, heavier write concurrency, or operational requirements such as managed backups and external reporting tools.

Choose the database based on the application's needs, the deployment shape, and the team's familiarity.

## Connection setup

Database connection details live in the `[database]` section of config. The key settings are the driver, schema, host, port, username, and password.

Those values are often different between local development and production, which is exactly what the configuration layering is for.

## Initialising schema and data

At the start of a project, you need a repeatable way to create the schema. In WebEngine that usually means migrations rather than ad hoc SQL run by hand on whichever machine you happen to be using at the time.

Keep the schema history explicit and repeatable so a new environment can be brought up cleanly.

## Local vs, production concerns

Local development usually cares about convenience. Production cares about credentials, backups, permissions, connection stability, and sometimes managed database infrastructure.

Those are not separate concerns forever. It is worth thinking about them while the project is still small, even if the local database is only SQLite for now.

*****

Let's move on to [[client-side compilation]].
