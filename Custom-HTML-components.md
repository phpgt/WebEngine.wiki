In WebEngine, custom HTML components let us write our own element names such as `<main-menu>` or `<user-card>` and define the underlying HTML in one reusable component file.

This is different from browser-defined Web Components. Here the component is expanded on the server while the page is being rendered, so the browser receives ordinary HTML in the final response.

Each component can also have its own PHP logic. When that logic runs, it receives a `Binder` that is scoped to the component's element, which keeps the binding work isolated to that component rather than the whole page.

## When to use components

Components are useful when a fragment of HTML appears in many places and has a clear boundary of its own. Navigation menus, cards, callouts, profile summaries, and other small UI building blocks are all common examples.

They also help keep page views smaller. Instead of one long file containing every repeated block, the larger page can reference named components and stay focused on the overall document structure.

If a component needs its own focused logic, that logic can stay beside the component rather than being duplicated across several page files.

## Component discovery

Component files live in the component directory, which by default is `page/_component`.

For a tag such as `<main-menu />`, WebEngine looks for the component view at `page/_component/main-menu.html`.

If component-specific logic is needed, the matching PHP file can live alongside it at `page/_component/main-menu.php`.

## Example main menu

The page HTML can look like this:

```html
<!doctype html>
<html lang="en">
	<head>
		<meta charset="utf-8" />
		<title>Example page with a main-menu component</title>
	</html>
	<body>
		<header>
			<a href="/"><h1>My website</h1></a>
			
			<main-menu />
		</header>
	
		<section>
			<!-- Page content goes here -->
		</section>
	</body>
</head>
```

The `main-menu` component may have complex structure, or advanced logic for showing which page is selected. This can be isolated in two files:

`page/_component/main-menu.html`:

```html
<nav>
	<ul>
		<li>
			<a href="/about/">About us</a>
		</li>
		<li>
			<a href="/products/">Products</a>
		</li>
		<li>
			<a href="/contact/">Contact</a>
		</li>
	</ul>
</nav>
```

`page/_component/main-menu.php`:

```php
use GT\Dom\Element;
use Gt\Http\Uri;

function go(Element $element, Uri $uri):void {
	$uriPath = $uri->getPath();
	
	// Loop over all links,
	// add "selected" to the containing LI
	// only if the link path matches the current URI.
	foreach($element->querySelectorAll("a") as $link) {
		if($uriPath !== "/" && str_starts_with($link->href, $uriPath)) {
			$link->parentElement->classList->add("selected");
		}
	}
}
```

This simplified example then allows CSS to be used to style the currently selected link differently.

## Good component boundaries

Components work best when they represent a repeated UI fragment with a clear purpose. A good component is isolated and should not know or care about where it fits in the larger document.

There are two objects available in the [[service container]] that apply specifically to components: `GT\Dom\Element` and `GT\DomTemplate\Binder`. In a component, the `Element` is a reference to the component's outer element, which allows our code to manipulate only children of the current element. The scoped `Binder` helps here too because [[binding data to the DOM]] is automatically scoped within the component's element, even if there are multiple elements of the same tag on the page - it can bind values without reaching unexpectedly into the rest of the document.

Reusable custom elements inside page views are provided by DomTemplate, which is documented in more detail at https://www.php.gt/docs/DomTemplate/HTML-Components/.

*****

HTML views can also be extended and kept tidy in [[page partials]], and the view can be made dynamic by [[binding data to the DOM]].
