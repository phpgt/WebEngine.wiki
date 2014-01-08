PHP is a widely-used open source general-purpose scripting language that is especially suited for web development. PHP.Gt is a toolkit that enhances the way you program into PHP, introducing certain concepts to help you get a lot done without having to learn anything new, while allowing for further extension when you feel ready.

To start building a website or web application, source HTML and/or PHP files are saved somewhere on your computer, and a webserver running on your computer will serve the files to the web browser when they are requested. 

Without any extra tools or frameworks, your webserver will typically serve files directly from where they are saved on your computer - HTML files will be served directly to the browser, and PHP will be interpreted inline  and served in the same way. Frameworks and toolkits like PHP.Gt tend to act as another level behind the webserver's responsibilities, so they can take control over how files are served, and perform helpful actions behind-the-scenes, without you or your websites' visitors knowing any different.

In this tutorial, we will set up your development workstation's webserver to serve a simple PHP.Gt application. If you already use a webserver, you can continue to work on non-PHP.Gt projects just as you already do, but the tutorial is written assuming we are setting it up for serving websites for the first time.

Install required software
=========================

For PHP.Gt to run, it is required to have the following pieces of software installed on your system:

* [PHP](http://php.net) version 5.4 or higher.
* [MySQL](http://mysql.com) version 14 or higher.
* [Git](http://git-scm.com).

You will also need a webserver to be installed and running. PHP.Gt aims to support all well-known servers, but officially only three are supported. 

* [NGINX](http://nginx.com) **Recommended**.
* [Lighttpd](http://www.lighttpd.net).
* [Apache](http://httpd.apache.org).

We recommend NGINX (pronounced "Engine X"), for its simplicity and speed.

Below are some links to help you install the software on your computer:

### Linux
* **Debian/Ubuntu users can use [apt-get package manager](https://help.ubuntu.com/community/AptGet/Howto) to install all the required software easily and quickly,** ignoring the links below. `apt-get install nginx php5-fpm mysql-server mysql-client git-core`
* [Installing PHP on Linux systems](http://www.php.net/manual/en/install.unix.php)
* [Installing MySQL on Linux systems](http://dev.mysql.com/doc/refman/5.1/en/linux-installation.html)
* [Installing Git on Linux systems](http://git-scm.com/book/en/Getting-Started-Installing-Git#Installing-on-Linux)
* [Installing NGINX on Linux systems](http://wiki.nginx.org/Install#Prebuilt_Packages_for_Linux_and_BSD)
* [Installing Lighttpd on Linux systems](http://www.cyberciti.biz/tips/installing-and-configuring-lighttpd-webserver-howto.html)
* [Installing Apache on Linux systems](http://httpd.apache.org/docs/current/install.html)

### Mac OS X
* **[Xcode](https://developer.apple.com/xcode) is required to be installed on Mac OS X to be able to use certain commands**.
* **Mac OS X users can use [Homebrew package manager](http://brew.sh) to install all the required software easily and quickly,** ignoring the links below. [Brew'ing PHP, MySQL & NGINX tutorial](https://rtcamp.com/tutorials/mac/osx-brew-php-mysql-nginx/).
* PHP has come standard with Macs since OS X version 10.0.0, although it's highly recommended to always upgrade PHP to the newest version. [Installing PHP on Mac OS X systems](http://www.php.net/manual/en/install.macosx.bundled.php)
* [Installing MySQL on Mac OS X systems](http://dev.mysql.com/doc/refman/5.0/en/macosx-installation.html)
* [Installing Git on Mac OSX systems](http://git-scm.com/book/en/Getting-Started-Installing-Git)
* [Installing NGINX on Mac OS X systems](http://kevinworthington.com/nginx-for-mac-os-x-mountain-lion-in-2-minutes)
* [Installing Lighttpd on Mac OS X systems](http://johansorensen.com/articles/installing-lighttpd-on-osx.html)
* Apache comes standard with Macs, although it's highly recommended to always upgrade Apache to the newest version (if you choose to use the Apache webserver). [Installing Apache on Mac OS X systems](https://httpd.apache.org/docs/trunk/install.html)

**A note on using [MAMP](http://www.mamp.info/en/index.html):** Apache and PHP are already installed on Macs by default, but require a few tweaks to set up correctly. While MAMP abstracts away this setup, it also installs another version of Apache and PHP, which may cause confusion. As a rule of thumb, always make sure you know where the version of Apache/PHP you are using is installed, otherwise altering config files might have no effect, because you're editing the wrong one.

Setting up your webserver
=========================
Firstly, your webserver needs to be set up to serve PHP correctly. Apache and Lighttpd webservers use mod_php to serve PHP by default, and can also be set up to use [FPM](http://php-fpm.org) (recommended). NGINX uses FPM by default.

It is recommended to use a single directory as your webserver's root directory, with all projects as sub-directories of the root. A common default root directory is `~/Sites`, `~/Webroot` or `/Library/WebServer/Documents`, but you can use whatever you want, as long as there is a directory there, and your user and the webserver have access to it.

In your chosen web root, add an `index.php` file with the following content: `<?php phpinfo();`. If you access http://localhost in your web browser, you should see a purple screen with the PHP logo describing the currently installed PHP configuration. If you don't get this, either your web server isn't pointing to the web root (either an error message or a default page like "It works!"), or your web server doesn't know what to do with PHP (outputting the <?php phpinfo(); as plain text).

Some articles that should help you set up your webserver to serve PHP:
* // TODO: list useful articles here.

Once you are able to serve PHP scripts, you are ready to set up PHP.Gt.

## Setting up PHP.Gt

// TODO.