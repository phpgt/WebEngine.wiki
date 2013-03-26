When coding in an abstracted environment, it is important to understand what is going on behind the scenes and how and why certain decisions have been made.

In this chapter, a whole page lifecycle will be described to help familiarise you, the developer, with the internal plumbing of PHP.Gt.

> It is important to have a deeper understanding of the tools you are using. PHP.Gt is built upon [PHP: Hypertext Processor](http://www.php.net/manual/en/index.php), which runs on the [HyperText Transfer Protocol](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol).

`/* TODO: Complete this page ... */`

A typical page request-response can be broken down into 10 steps within PHP.Gt:

## 1. A request is made to a URL.
This should go without saying: PHP.Gt will remain dormant on the server until a visitor to a page actually starts the request.

## 2. The webserver passes the request to PHP.Gt.

## 3. The request is bootstrapped, then `Gt` is created.

## 4. Application configuration files loaded, `Request` and `Response` objects created.

## 5. URL is parsed, `PageCode` objects are created.

## 6. PageView is buffered.

## 8. www directory is populated.

## 9. Go objects are created and dispatched.

## 10. Output buffer is flushed to the browser.