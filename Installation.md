The first step to installing PHP.Gt on a server or workstation is to clone the git repository.

```
git clone git@github.com:g105b/PHP.Gt
```

Clone the repository into a directory that is publicly accessible over HTTP, and you can start building your applications straight away. You can create the directory structures for your applications yourself, or begin using the PHP.Gt shell script for automation.

To begin creating an application's framework, you can use the phpgt shell script.

```
PHP.Gt/create-app YourAppName
```

There two scripts that you can use straight away:

* setup - Performs an initial setup on your system, installing all required software such as PHP, MySQL and a webserver.
* create-app [YourAppName] - Creates the framework for a blank application in the current directory (by default this is placed in a sibling directory to PHP.Gt.

***

In the next section the version numbering and upgrade process of PHP.Gt is described.

[Next page - Upgrading to a new version](upgrading)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)