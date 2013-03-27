PHP.Gt is intended to be portable, and should run on most server set-ups, but it has been fully tested in the following recommended setup:

* Lighttpd webserver
* PHP 5.4, as a fastcgi module
* MySQL 5.5
* Debian-based operating system

The following list is what PHP.Gt aims to officially support in release 1.0.0:

* Lighttpd, Apache2 or Nginx webserver
* PHP 5.4 or higher, as fastcgi module
* MySQL 5.5 or higher
* Unix-based or Windows operating systems

All webserver and workstation setup can be performed automatically by using the shell script described in the [installation](installation) section, but below is a quick guide to how to manually set up applications.

## Rewrite rules

One of the webserver's main jobs is to tunnel all requests of your application through PHP.Gt's bootstrap script. This script makes sure the webserver is behaving correctly, builds up a collection of necessary data, and instantiates the codebase and your application.

Each application is served from a separate domain. For explanatory purposes, let's call this domain "example.com". A rule on the webserver should rewrite any HTML, XML, JSON or directory requests to your application's `Go.php` file. Once this is done, your application will pass the requests back to the PHP.Gt shared codebase.

A regular expression can be used to catched the required rule on the URL part of the URI:

```
^/([^\.]*)(?:\.(htm(?:l?)|json|xml))?(?:\?(.*))?$
```

The regular expression acts as a matching rule, and can be broken down like this:

* `^/` - the start of the URL, with a forward slash after the hostname.
* `([^\.]*)` - Any number of any character, apart from a period.
* `(?:\.` - A period, followed by ...
* `(htm(?:l?)|json|xml)` - ... htm, html, json or xml.
* `)?` - The match on file extension is made optional.
* `(?:\?` - A question mark character (the query string) ...
* `(.*)` - ... with any number of characters ...
* `)?` - ... that is all optional.
* `$` - The end of the URL.

There are three blocks within the regular expression that are caught to be passed to the script. These are indicated as parentheses-enclosed blocks. Some blocks are not caught, as indicated with the `?:` subpattern.

The final matching block is catching the query string. On some webservers such as Apache, this can be done using the [QSA] flag, in which case the final parenthesis block can be dropped completely.

Some examples of matches or non-matches:

* `/` - Match
* `/Index.html` - Match
* `/Directory` - Match
* `/Directory/Page.html` - Match
* `/Directory/Picture.jpg` - Non-match
* `/Blog/2011/April/05/Its+my+birthday.html?Comments=Show` - Match
* `/MyData.json?Method=Delete` - Match

## Example webserver configuration

### Lighttpd

```
# Set a base webroot to add to per application.
server.document-root        = "/home/Username/Webroot/"

# The rewrite rule will work over all applications.
url.rewrite-once = ("^/([^\.]*)(?:\.(htm(?:l?)|json|xml))?(?:\?(.*))?$" => 
                    "Go.php?url=$1&ext=$2&$3&$4")

# Virtual hosts:
$HTTP["host"] =~ "^(www\.)?example\.dev$" {
    server.document-root += "Example/www"
}
else $HTTP["host"] =~ "^(www\.)?mywebsite\.dev$" {
    server.document-root += "MyWebsite/www"
}

# Non PHP.Gt applications will need the rewrite rule disbling:
else $HTTP["host"] =~ "^(www\.)?myblog\.wordpress\.dev$" {
    server.document-root += "MyBlog"
    url.rewrite-once = 0
}
```
### Apache
```
# Required modules:
# - mod_rewrite (for url rewrites/ RewriteRule, RewriteCond)
<VirtualHost *:80>

	AddDefaultCharset utf-8
	DocumentRoot /home/Username/Webroot/www

	# Redirect everything to PHP.Gt  #################################################################
	RewriteEngine On
	RewriteRule ^/([^\.]*)(?:\.(html|json|xml))?(\?|$)  /Go.php?url=$1&ext=$2  [QSA,L]

	<Directory /home/Username/Webroot/www>
		# Note: you can remove Indexes (file directory listings) if not required
		Options MultiViews Includes FollowSymLinks ExecCGI Indexes
		
		Order allow,deny
		Allow from all
	</Directory>

	# Logging #################################################################################
	ErrorLog  ${APACHE_LOG_DIR}/php.gt.error.log
	LogLevel warn 
	CustomLog  ${APACHE_LOG_DIR}/php.gt.access.log combined
</VirtualHost>
```

***

In the next section the installation process is described, showing you the manual and automatic methods of getting started with writing PHP.Gt applications.

[Next page - Installation](installation)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)