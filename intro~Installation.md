The first step to installing PHP.Gt on a server or workstation is to clone the git repository.

```
git clone git@github.com:g105b/PHP.Gt
```

Clone the repository into a directory that is publicly accessible over HTTP, and you can start building your applications straight away. You can create the directory structures for your applications yourself, or begin using the PHP.Gt shell script for automation.

To begin creating an application's framework, you can use the phpgt shell script.

```
PHP.Gt/setup
```

The setup command will install all required packages for a recommended setup, including:

* PHP 5.4
* MySQL 5.5
* Lighttpd 1.4
* Dnsmasq 2.65

```
PHP.Gt/test-setup
```

test-setup makes sure that your development system is ready to develop PHP.Gt applications. If you are planning to manually set up your development system, rather than using the automatic setup provided by the `setup` script, you can run `test-setup` to make sure all the required packages are installed.

```
PHP.Gt/create-app YourAppName
```

Creates the file structure for a blank application in the current directory (by default this is placed in a sibling directory to PHP.Gt. This application will not have a git repository created for it. You can do that manually, or use git to interact with PHP.Gt cloud console.

```
PHP.Gt/cloud UserName YourAppName [BluePrints]
```

Using the `cloud` command, new projects can be created, or existing projects can be cloned locally for development.

If `YourAppName` already exists within the cloud console, it will be cloned to your development machine. If the application of that name does not exist, it will be created within the cloud console first, and then cloned to your development machine.

When creating a new project using the `cloud` command, an optional Blueprints name can be requested, which will create a template project for one of many official PHP.Gt Blueprints, such as a blog, a photo gallery, an online shop, etc.

> More information on the cloud console and the automatic shell scripts will be added for v1.0.0 release.

***

[Next page - Upgrading to a new version](intro~upgrading)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)