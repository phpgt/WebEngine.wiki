The quickest way to get started is to install the PHP.GT tooling so the `gt` commands are available in your terminal. Those commands create projects, run the local development server, start the asset build watcher, run tests, and handle a few other common tasks while you're building an application.

If you already have PHP and Composer installed, the fastest route is:

```bash
curl https://install.php.gt | sh
```

That script is intended for a development machine. Like any script piped from the internet into a shell, it is worth reading before running if you are unsure. A cautious way to do that is:

```bash
wget https://install.php.gt -O install.sh
less install.sh
sh install.sh
```

WebEngine itself requires a modern PHP installation (>=8.5) with the usual extensions for DOM, JSON, and cURL. Composer is used to install the package and manage the rest of the dependencies.

## Installing the tooling

The installer script aims to put the `gt` command somewhere sensible on your machine and make sure the underlying PHP.GT installer package is available. Once that is done, creating a new WebEngine project becomes a one-line command rather than a manual Composer setup.

If you would rather install things manually, that is fine too. Composer can be used to install `phpgt/installer` globally, which exposes the same `gt` command through Composer's global `vendor/bin` directory. The separate installer docs are at https://www.php.gt/docs/Installer/ for more information on manually installing.

WebEngine can also be used without a global `gt` command at all. In that case, create a normal PHP project and require `phpgt/webengine` in the project's own `composer.json`. The [[Quick start]] page shows both approaches.

## Verifying the install

Once the tooling is installed, run:

```bash
gt
```

If the install is working, you should see a list of available commands. It is also worth checking the versions of PHP and Composer that your shell can see:

```bash
php -v
composer --version
```

If either command is missing, or points at a different PHP version than you expected, sort that out now before creating a project - it usually saves time later.

*****

Next, move on to the [[quick start]] guide.
