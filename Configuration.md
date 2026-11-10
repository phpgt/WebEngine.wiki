Configuration shapes the application's behaviour without changing the source code. Database credentials, logging behaviour, session setup, routing defaults, and deployment-specific values are all examples of configuration rather than application logic.

The configuration package is documented in more detail at https://www.php.gt/docs/Config/.

## How WebEngine loads config

WebEngine starts with its own default config and then layers the project's own config files on top. Environment-specific overrides can then refine those values again.

At a high level the load order is:

1. WebEngine defaults (`vendor/phpgt/webengine/config.default.ini`)
2. project `config.ini`
3. environment-specific config files such as development or production overrides, such as `config.dev.ini` or `config.production.ini`
4. environment variables

That gives us a predictable starting point while still letting each environment change only the values it actually needs to change.

See the [[configuration reference]] page for a full list of every default value in a WebEngine application.

## Selecting the environment

Framework defaults do not set `app.production=false`. Select development explicitly with an application-level `config.dev.ini` (or `config.development.ini`); an empty file is sufficient.

Config defaults to production behaviour when there is no development selection. Use only one development, staging or production configuration file. Accepted staging names are `config.stag.ini` and `config.staging.ini`; production accepts `config.prod.ini` and `config.production.ini`. Even two aliases for the same environment are a conflict.

`isProduction()` returns `true` for both staging and production, and `false` only for development. Use `isStaging()` or `isDevelopment()` when the distinction matters. An explicit production flag must agree with the selected environment file.

See [Config's environment selection documentation](https://github.com/phpgt/Config/wiki/Automatically-loading-config#selecting-an-environment) for the full rules. New-application generation of `config.dev.ini` is tracked separately in [WebEngine #747](https://github.com/phpgt/WebEngine/issues/747).

## Important configuration areas

The most important config areas early on are usually:

- application settings such as namespace and directories
- routing behaviour
- session settings
- database connection settings
- logging
- security-related values

As the project grows, these settings make it possible to change deployment details without changing page logic.

## Accessing config in application code

Configuration reaches page logic and services through the normal [[service container]]. That means a page or class can receive the full config object or, better still, the specific config section it actually needs.

```php
use GT\Config\Config;

function go(Config $config, ExampleRepository $exampleRepository, PaymentProvider $payment):void {
	// Pass specific config values to an object:
	$exampleRepository->connect(
		$config->getString("database.host"),
		$config->getInt("database.port"),
	);
	
	// Pass a whole section of config to an object:
	$paymentProvider->setup($config->getSection("paymentApi"));
}
```

Passing focused configuration into application classes usually keeps those classes easier to understand. It also makes it clearer which parts of the system are responsible for secrets, credentials, and other environment-specific values.

*****

In the next section we will connect to [[databases]].
