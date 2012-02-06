PHP.Gt stands for simplicity. It should only take you between 5 and 20 minutes to be programming your own PHP.Gt applications.

Setting up your webserver
=========================
Before PHP.Gt reaches version 1 public release, it will only be fully tested on Linux Debian based servers running the [Lighttpd web server](http://www.lighttpd.net/), but support for Windows and Mac environments running Apache or Nginx is planned for version 1.

PHP.Gt is contained within its own directory which sits along-side all the projects powered by it. A recommended directory to use as your web-root is `/home/your_user/Web`, but can be set to any other directory of your choice. Note that your user *and* the user running the web server will need permissions to read/write to this directory.

Quick start - install Lighttpd, PHP, MySQL:

`sudo apt-get install lighttpd php5-cgi php5-mysql mysql-server mysql-client`

To make Lighttpd fully compatible with PHP.Gt, go ahead and edit `/etc/lighttpd/lighttpd.conf`:

* Enable `mod_rewrite` and `mod_fastcgi` modules
* Change the document root directory (recommended `/home/your_user/Web`)
* Add `Index.php` as an index filename (note the upper case 'I')
* Add the fastcgi server details:

```shell
fastcgi.server = ( ".php" => ((
    "bin-path" => "/usr/bin/php-cgi",
    "socket" => "/tmp/php.socket"
)))
```

Your web server needs write permissions to the document root directory. You can achieve this by adding the web server's user to the same usergroup as your Unix user: `sudo usermod -G your_user www-data`.

Test the setup by adding an `Index.php` in your document root directory that outputs PHP Info: `<?php phpinfo(); ?>`. Navigating to [http://localhost](http://localhost) in your web browser should display the PHP configuration details.

Installing PHP.Gt
=================
blah

Creating your first application
===============================
blah