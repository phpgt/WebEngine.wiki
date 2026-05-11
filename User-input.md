WebEngine avoids direct use of `$_GET`, `$_POST`, and `$_FILES` because raw superglobals make it hard to see where request data is being read and changed.

Instead, request input is wrapped in the `Input` service. The underlying package is documented in more detail at https://www.php.gt/docs/Input/Home/.

## Reading input

The `Input` class is available from the Service Container, so just request it as a `go` or `do` parameter when you need it.

```php
use GT\Input\Input;

function go(Input $input):void {
	$name = $input->getString("name") ?? "Anon";
}
```

Input can come from the query string, the request body, or uploaded files. In most cases you can simply ask for the key you need. If you want to be more specific, the input API also lets you read only from one part of the request.

## Handling actions

WebEngine maps submitted actions to `do_*` functions. If a form sends `do=save-profile`, the matching page logic can handle it in `do_save_profile()`.

That helps keep page behaviour explicit. Rather than one large request handler branching all over the place, each action can have a named function.

## Validation and normalisation

Validation usually belongs close to the page behaviour at first, because that is where the request rules are easiest to see. As those rules grow, they can be moved into dedicated classes or reused through validation helpers.

Normalisation is the same idea. If the page needs to trim, cast, or reshape some user input before passing it into the rest of the application, do that deliberately and as early as possible.

For server-side validation driven from the HTML form itself, it is also worth looking at DomValidation:

- https://www.php.gt/docs/DomValidation/Home/

******

Other concepts adjacent to user input are [[cookies]] and [[sessions]].
