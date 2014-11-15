# Built-in server

# NGINX

## Minimal NGINX configuration

```
server {
    server_name     example-website.com;
    listen 80;
    root            /home/username/example-website.com/www;

    location / {
        try_files $uri @gt;
    }

    location @gt {
        fastcgi_pass unix:/var/run/php5-fpm.sock;
        include fastcgi_params;
        fastcgi_param SERVER_NAME $host;
        fastcgi_param SCRIPT_FILENAME  /home/example-website.com/vendor/brightflair/php.gt/Cli/Gateway.php;
    }
}
```

## Secure (HTTPS) NGINX configuration

...

# Lighttpd

...

## Minimal Lighttpd configuration

...

## Secure (HTTPS) Lighttpd configuration

...

# Apache

...

## Minimal Apache configuration

...

## Secure Apache configuration

...