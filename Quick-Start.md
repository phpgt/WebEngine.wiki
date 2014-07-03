You can get up and running with local PHP.Gt development very quickly by using the [automatic installer] and [built-in webserver]. By using the [Cloud Console](cloud-console) you can create deploys that are automatically tested and publically hosted for you. Let's get started as quickly as possible.

***

Getting PHP.Gt
==============
Before you create your first PHP.Gt application, you need to install [`cli-phpgt`](http://github.com/BrightFlair/cli-phpgt) or `[gui-phpgt](http://github.com/BrightFlair/gui-phpgt)`, which automate the creation of new projects, serve your applications locally and deploy to live servers, through a single command-line or graphical user interface.

To install the CLI or GUI PHP.Gt application, paste the following line into your terminal. The script explains what it's doing and pauses before it does it. 

```
curl -sS http://php.gt/install | php
```

If you prefer to install PHP.Gt per-project, use composer to add PHP.Gt as a dependency to your applications, and set the composer autoloader to load your application's namespace from the project `src/` directory:

```json
{
	"require": { "brightflair/php.gt": "2.*" },	
	"autoload": { "psr-4": { "YOUR_APP_NAMESPACE\\": "./src/" } }
}
```

The bare essentials
===================
Lorem. (get an app in the browser, pronto)