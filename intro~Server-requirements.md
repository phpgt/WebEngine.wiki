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

## Automatic setup

The `phpgt` shell script can be used to automatically set up a Lighttpd server using recommended settings, so the only action you need to do to create a new application is `phpgt create ApplicationName`. The shell script is under development, being released as part of the PHP.Gt cloud console in version 1.0.0.

> More details about automatic setup will be written near to the release. 

## Manual setup

### Rewrite rules

One of the webserver's main jobs is to tunnel all requests of your application through PHP.Gt's bootstrap script. This script makes sure the webserver is behaving correctly, builds up a collection of necessary data, and instantiates the codebase and your application.

Each application is served from a separate domain. For explanatory purposes, let's call this domain "example.com". A rule on the webserver should rewrite any HTML, XML, JSON or directory requests to your application's `Go.php` file. Once this is done, your application will pass the requests back to the PHP.Gt shared codebase.

A regular expression can be used to catched the required rule on the URL part of the URI:

```
^/(([^\.]+)(\.html|\.json)?)?(?:\?(.*))?$
```

The regular expression acts as a matching rule, and can be broken down like this:

* `^/` - the start of the URL, with a forward slash after the hostname.
* `(([^\.]+)` - Any number of any character, apart from a period.
* `(\.html|\.json|.xml)?` - Followed by an optional extension.
* `)?` - ... all of which is optional.
* `(?:\?` - The question mark, start of an optional querystring.
* `(.*))?` - The optional querystring contents.
* `$` - The end of the URL.

There are three blocks within the regular expression that are caught to be passed to the script. These are indicated as parentheses-enclosed blocks. Some blocks are not caught, as indicated with the `?:` subpattern.

The final matching block is catching the query string. On some webservers such as Apache, this can be done using the [QSA] flag, in which case the final parenthesis block can be dropped completely.

Some examples of matches or non-matches:

* `/` - Match
* `/Index.html` - Match
* `/Directory` - Match
* `/Directory/Page.html` - Match
* `/Directory/Picture.jpg` - Non-match
* `/robots.txt` - Non-match
* `/Blog/2011/April/05/Its+my+birthday.html?Comments=Show` - Match
* `/MyData.json?Method=Delete` - Match

### Hosting locally

When working on PHP.Gt applications locally, any local domain can be used but the following setup is recommended:

* A shared webroot directory is used, typically in the user's home directory, such as `/home/user/Webroot/`
* Within the webroot directory, the PHP.Gt codebase lives in `/PHP.Gt/` subdirectory.
* Within the webroot directory, each application's codebase lives in a lower-case directory of the application's name, such as `/myblog/` or `/photogalleryapp/`
* Local DNS server, or `/etc/hosts` entries resolve `*.dev.php.gt` domains to `localhost`.
* Webserver rewrite rules map hostname to correct application directory (see below for example).

### Example webserver configuration

#### nginx
```
# Virtual host file `sites-available/Gt` should be linked at `sites-enabled/Gt`
server {
    server_name     ~^(?<site_id>.+)\.dev\.php\.gt$;
    root            /home/g105b/Webroot/$site_id/www;

    listen 80;

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/var/run/php5-fpm.sock;
        include fastcgi_params;
    }

    rewrite         ^/(([^\.]+)(\.html|\.json)?)?(?:\?(.*))?$ /Go.php?url=$1&ex$
}
```
#### Lighttpd

```
# Set a base webroot to add to per application.
server.document-root        = "/home/Username/Webroot/"

$HTTP["host"] =~ "^(?:www\.)?(.*)\.dev\.php\.gt$" {
    url.rewrite-once = (
        "^/(([^\.]+)(\.html|\.json)?)?(?:\?(.*))?$" => "%1/www/Go.php?url=$1&$ext=$2&$3&$4",
        "^/(.+)$" => "%1/www/$1"
    )
}
```

#### Apache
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

[Next page - Installation](intro~installation)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)