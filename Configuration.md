Configuration files are used to store data that can change between environments, such as database connection details, API keys, timezone information, and so on. It is common practice to have different configuration values based on the environment where the application is running.

All configuration files for WebEngine applications are stored in the project's root directory as `.ini` files, and a default config is supplied by WebEngine to set all config values to meaningful defaults.

Configuration override order
----------------------------

Multiple config files can exist which introduce new config values or override existing values. All values can also be overridden by setting environment variables on the server.

The following order is used to override configuration values:

+ The WebEngine default config: `/vendor/phpgt/webengine/config.default.ini`
+ The project's default config: `config.ini`
+ Development config: `config.dev.ini`
+ Deployment config: `config.deploy.ini`
+ Production config: `config.prod.ini`
+ Environment variables

Configuration file contents
---------------------------

The ini file format that WebEngine uses is the default format understood by [PHP's `parse_ini_file` function][parse-ini-file].

Environment variables
---------------------

// Use underscore to separate sections.

Accessing configuration variables
---------------------------------

Throughout WebEngine, global variables are not permitted. Config values can usually be seen as global state, meaning that they can be read from anywhere in your code (or your code's dependencies). Rather than passing around important API keys and database passwords to every class in the application, a single instance of the `Config` class is passed to your [[Page Logic]] entrypoint, allowing you to decide which classes of the application get passed the configuration, and which sections of the configuration they have access to.

From within a Logic class, `$this->config` is set to an instance of the `Config` object. The config object has two mechanisms for retrieving config data: `get` and `getSection`. Both functions retrieve the pre-parsed and overridden values.

### `Config::get`

The `get` method allows the use of dot-notation to grab the value of some config by name. For example, to obtain the `password` value from the `[database]` section of the above example file:

```php
$this->config->get("database.password");
```

### `Config::getSection`

The `getSection` function promotes proper encapsulation // TODO


Configuring production servers
------------------------------

// Store in web server.

Ini types
---------

// Bool (on off, etc)

[parse-ini-file]: http://php.net/manual/en/function.parse-ini-file.php