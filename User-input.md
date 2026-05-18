WebEngine avoids direct use of `$_GET`, `$_POST`, and `$_FILES` because raw superglobals make it hard to see where request data is being read or changed.

Instead, request input is wrapped in the `Input` service. The underlying package is documented in more detail at https://www.php.gt/docs/Input/.

## Reading input

The `Input` class is available from the Service Container, so we can just request it as a `go` or `do` parameter when we need it.

```php
use GT\Input\Input;

function go(Input $input):void {
	$name = $input->getString("name") ?? "Anon";
}
```

Input can come from the query string, the request body, or uploaded files.

## Handling actions

WebEngine maps submitted actions to `do_*` functions. If a form sends `do=save-profile`, the matching page logic can handle it in `do_save_profile()`.

That helps keep page behaviour explicit. Rather than one large request handler branching depending on user input, each "do" action can have its own named function.

Example HTML:

```html
<form method="post">
	<label>
		<span>Your name</span>
		<input name="name" required />
	</label>
	<label>
		<span>Message</span>
		<textarea name="message" required></textarea>
	</label>
	
	<button name="do" value="send-message">Send!</button>
</form>
```

Example PHP:

```php
use GT\Input\Input;

function do_send_message(Input $input, Emailer $emailer):void {
	$emailer->send(
		$input->getString("name"),
		$input->getString("message"),
	);
}
```

## Validation and normalisation

Validation usually belongs close to the page behaviour at first, because that is where the request rules are easiest to see. As those rules grow, they can be moved into dedicated classes or reused through validation helpers.

Normalisation is the same idea. If the page needs to trim, cast, or reshape some user input before passing it into the rest of the application, do that deliberately and as early as possible.

For server-side validation driven from the HTML form itself, it is also worth looking at DomValidation: https://www.php.gt/docs/DomValidation/

******

Other concepts adjacent to user input are [[cookies]] and [[sessions]].
