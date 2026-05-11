Hello World is useful for orientation, but it does not show much of the real WebEngine workflow. This tutorial turns that first static page into a personalised response so we can see the full round trip from browser to PHP and back again.

## What we'll build

In this tutorial we will add:

- a form
- page logic
- simple input handling
- basic DOM binding

By the end, the page will greet the user by the name they submit.

## Build steps

Start by adding a form to the page view. The HTML can stay simple:

```html
<!doctype html>
<h1>Hello, <span data-bind:text="name">you</span>!</h1>

<form method="get">
	<label>
		Your name:
		<input name="name" />
	</label>
	<button>Say hello</button>
</form>
```

Then add `page/index.php` and read the input:

```php
use GT\Input\Input;
use GT\Dom\HTMLDocument;

function go(Input $input, HTMLDocument $document):void {
	$name = $input->getString("name") ?? "you";
	$document->bindKeyValue("name", $name);
}
```

The page now has a complete request loop:

1. the browser submits the form
2. page logic reads the input
3. the document binds the value
4. the browser receives a personalised page

## Taking it further

From here it is natural to ask how styling, richer behaviour, or small animations could be added. That is the point where the build system, components, and later the fluid user experience tools begin to matter.

*****

For a more complete application, move on to the ubiquitous [[todo list tutorial]].
