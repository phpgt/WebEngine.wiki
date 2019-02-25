The recommended installation technique is to use Composer to globally install PHP.Gt and run a local development server. This approach is described in the [[quick start]] section.

However, that technique may not be possible or preferable to all developers, so this section will explain how to install different environments for WebEngine development.

[Composer's autoloader][composer-autoloader] is required to load all the classes of WebEngine and your application, but can be utilised without global installation of Composer _or_ PHP.Gt's installer. Follow the guide for your particular platform to get developing.

## General system requirements

The system requirements to run a WebEngine application are very minimal: PHP 7.2 with a few common extensions enabled. All other requirements will be managed by Composer automatically.

### Requirements

+ `ext-curl` curl_multi is used by php.gt/fetch to perform asynchronous HTTP requests
+ `ext-mbstring` to work with php.gt/dom, different character encodings must be handled
+ `ext-json` for outputting API Views
+ `ext-xml` for loading and working with DOM Documents

### Optional system requirements 

+ `ext-fpm` if you are serving using Nginx or Apache
+ `ext-pdo` for connecting to databases - see [[Database setup]] for more information
+ `ext-mysql` for connecting PDO to MySQL
+ `ext-sqlite` for connecting PDO to SQLite

Non-PHP software:

+ `scss` for compiling Sass CSS - see [[SCSS compilation]] for more information
+ `webpack` with `babel` for compiling EcmaScript 6 - see [[ES6 compilation]] for more information
+ `rsync` for organising client-side assets - see [[Rsync setup]] for more information

## Running locally on Windows, Linux or Mac

To serve your application, compile your client-side files and run your tests, you can use the [[gt-commands]] from the terminal. If PHP.Gt is installed globally, these are available from the `gt` command, but if global installation isn't possible for you, you can still run them from within your project's `vendor/bin` directory.

First of all, your project needs to download WebEngine using Composer:

+ If Composer is installed globally, the `composer` command should be available from your terminal.
+ If Composer is not installed globally, you can download `composer.phar` into your project directory as described on the [Composer download page][composer-download].
+ Run `composer require phpgt/webengine` (or `php ./composer.phar require phpgt/webengine` if you have used the Phar option) to install the dependencies into the project's `vendor/` directory.
+ Once the dependencies are installed, run `php vendor/bin/serve` and place some content within `page/index.html` to validate that you can view the response on http://localhost:8080.

Once you have a working installation, you can run the other [[gt commands]] to manage your project, in isolation from other software on your computer.

> PHP.Gt requires a modern PHP 7 interpreter to run. If you have a clashing version of PHP installed already, you can install and pass a different interpreter to composer. For example: `/usr/bin/php-7.2/php composer.phar require phpgt/webengine` for Unix systems, or `C:\etc\php\7.2\php.exe composer.phar require phpgt/webengine` On Windows.

### Running the PHP inbuilt server yourself

Since the release of PHP 5.4, [PHP comes bundled with its own development server][php-inbuilt-server], which can be run with the `php -S` flag.

The [[request response lifecycle]] of WebEngine applications start at the webserver level and are all routed through the `go.php` script. For security, a nested `www/` directory is required as the document root. Therefore, PHP's inbuilt server can be used to serve your WebEngine application with the following command:

```bash
php -S 0.0.0.0:8080 -t www/ vendor/phpgt/webengine/go.php
```

Note that you will still need to perform your own client-side compilation if required.

### Compiling client-side assets yourself.

// TODO.

## Running from Docker

// TODO.

## Running from a Virtual machine

### Vagrant

// TODO.

### Virtualbox / VMWare / other virtualisation

// TODO: Follow local setup guide, but explain port forwarding, etc.

[composer-autoloader]: https://getcomposer.org/doc/01-basic-usage.md#autoloading
[composer-download]: https://getcomposer.org/download/
[php-inbuilt-server]: http://php.net/manual/en/features.commandline.webserver.php