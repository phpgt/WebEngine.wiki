```
server.modules = (
	"mod_access",
	"mod_alias",
	"mod_compress",
	"mod_redirect",
	"mod_rewrite",
	"mod_fastcgi",
	"mod_expire",
)

server.document-root		= "/home/g105b/Webroot/"
server.upload-dirs			= ( "/var/cache/lighttpd/uploads" )
server.errorlog				= "/var/log/lighttpd/error.log"
server.pid-file				= "/var/run/lighttpd.pid"
server.username				= "www-data"
server.groupname			= "www-data"
server.port					= 80

index-file.names = ( 
	"Go.php", 
	"Index.php", 
	"Index.html", 
	"index.php", 
	"index.html" 
)

url.access-deny = ( "~", ".inc" )
static-file.exclude-extensions = ( ".php", ".pl", ".fcgi" )

compress.cache-dir = "/var/cache/lighttpd/compress/"
compress.filetype = ( "application/javascript", "text/css", "text/html", "text/plain" )

# default listening port for IPv6 falls back to the IPv4 port
## Use ipv6 if available
#include_shell "/usr/share/lighttpd/use-ipv6.pl " + server.port
include_shell "/usr/share/lighttpd/create-mime.assign.pl"
include_shell "/usr/share/lighttpd/include-conf-enabled.pl"

fastcgi.server = ( ".php" => ((
	"bin-path" => "/usr/bin/php-cgi",
	"socket" => "/tmp/php.socket"
)))

$HTTP["host"] =~ "^www\.(.*)" {
	url.redirect-code = 302
	url.redirect = ( "^/(.*)" => "http://%1/$1" )
}
$HTTP["host"] =~ "^www\.(.+)\.dev$" {
	url.rewrite-once = ( "^(.*)$" => "%1/$1" )
}
else $HTTP["host"] =~ "^(?:www\.)?(.*)\.dev\.php\.gt$" {
	url.rewrite-once = ( 
		"^/(([^\.]+)(\.html|\.json)?)?(?:\?(.*))?$" => "%1/www/Go.php?url=$1&$ext=$2&$3&$4",
		"^/(.+)$" => "%1/www/$1"
	)
}
```