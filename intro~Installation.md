## Step 1: Install PHP
You will need at least PHP 5.4 installed to develop in PHP.Gt, along with the `cgi`, `cli` and `curl` packages.

* **For Debian / Ubuntu:** `apt-get install php5 php5-cgi php5-cli php5-curl`
* **For Mac OSX:** // TODO
* **For Windows:** // TODO

## Step 2: Install a web server
The following web servers have been tested to support PHP.Gt:

* Lighttpd 1.4
* Apache 2.4
* PHP inbuilt web-server (do not use for production).

First, decide on where your want your development server's webroot to live. A recommended location is "Webroot" directory within your user's home directory, for example: /home/yourname/Webroot, but there is no requirement to where this lives (as long as you can access it). Create the webroot directory first, then install your server of choice.

### Installing Lighttpd

* **For Debian / Ubuntu:** `apt-get install lighttpd`
* **For Mac OSX:** Using [Homebrew](http://brew.sh/), lighttpd can be installed with the following command: `brew install lighttpd` (note that you also need Apple Developer Tools installed).
* **For Windows:** The WLMP project hosts a Windows specific binary of Lighttpd. http://wlmp-project.net/downloads.php?cat=lighty

To set up Lighttpd, you will need to edit `lighttpd.conf` (located at `/etc/lighttpd/lighttpd.conf` on Linux-based systems). The following changes need to be made:

1. Modules `mod_rewrite` and `mod_fastcgi` need enabling.
2. `server.document-root` needs setting to your webroot.
3. `index-file.names` needs `Go.php` adding.
4. `fastcgi.server` needs linking to your php binary & socket.
5. Virtual hosts need setting up to pass valid requests to PHP.Gt applications.

Check out the [Lighttpd example configuration file](intro~Installation~Lighttpd.conf) as an example.

## Install MySQL

// TODO.

## Install PHP.Gt
```
git clone https://github.com/BrightFlair/PHP.Gt
```

```
PHP.Gt/Install
```

```
phpgt create YourAppName
```

Creates the file structure for a blank application in the current directory (by default this is placed in a sibling directory to PHP.Gt. This application will also have a git repository created for it.

```
phpgt cloud UserName YourAppName [BluePrint]
```

Using the `cloud` command, new projects can be created, or existing projects can be cloned locally for development.

If `YourAppName` already exists within the cloud console, it will be cloned to your development machine. If the application of that name does not exist, it will be created within the cloud console first, and then cloned to your development machine.

When creating a new project using the `cloud` command, an optional Blueprint name can be requested, which will create a template project for one of many official PHP.Gt Blueprints, such as a blog, a photo gallery, an online shop, etc.

> More information on the cloud console and the automatic shell scripts will be added for v1.0.0 release.

***

[Next page - Upgrading to a new version](intro~upgrading)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)