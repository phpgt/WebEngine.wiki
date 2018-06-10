The PHP.Gt command line interface makes it easy to perform common tasks when starting new projects or deploying them to servers.

All commands are made through the `gt` command:

+ `gt create ApplicationName Namespace [BluePrintName]` - create a new application named ApplicationName, using the Namespace provided, based on the [optional blueprint](blueprints).
+ `gt run` - serve the application and run a build watcher on client side files. This command is a combination of `gt serve` and `gt build`. Configured through [config.ini](configuration).
+ `gt serve [--port PORT]` - serve the application. Default port is 8080.