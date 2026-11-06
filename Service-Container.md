The service container is the part of WebEngine that constructs and shares dependencies for the current request. Instead of manually building every object in page logic, we can ask for the service we need and let the container provide it.

The standalone service container package is documented in more detail at https://www.php.gt/docs/ServiceContainer/.

Lazy loading is an important part of this. A service does not need to be constructed until something actually asks for it. That keeps the request lighter, especially when many pages only use a small subset of the available services.

## Default Service Loader

WebEngine's default service loader provides the services that most pages are likely to need, including:

- config
- request and response state
- input and URI data
- database-related services
- binding-related services for the HTML document

This is how a page logic function can simply ask for something like `Input`, `Session`, or `Database` and expect it to be there already.

## Project-specific service loader

The default service loader covers the framework's normal wiring, but an application can also provide its own service loader class. That is where project-specific services can be registered, to make them available across all page logic functions.

The container keeps a single instance of each service for the request. If two different parts of the code ask for the same dependency, they receive the same shared object rather than two instances of the same class.

The default location for the project's service loader is `class/ServiceLoader.php`, but can be moved elsewhere in the [[configuration]]. An example class:

```php
namespace App;

use GT\WebEngine\Service\DefaultServiceLoader;
use GT\Database\Database;
use GT\Session\Session;

class ServiceLoader extends DefaultServiceLoader {
	// The return type of the function will be used by the loader to pick
	// which function provides each type of object.
	public function loadUserRepository():UserRepository {
		// Any dependencies can be loaded from the container:
		$database = $this->container->get(Database::class);
		$session = $this->container->get(Session::class);
		
		// Then the new object can be constructed and returned accordingly:
		return new UserRepository(
			$database->queryCollection("user"),
			$session->getStore("user", true),
		);
	}
}
```

## Multiple service loaders

The `app.service_loader` setting also accepts comma-separated class names:

```ini
[app]
service_loader=ServiceLoader,ClassLoader,\Other\Class\Loader
```

Names without a leading backslash are resolved relative to `app.namespace`, so the default `App` namespace makes the first two entries `App\ServiceLoader` and `App\ClassLoader`. A leading backslash marks a fully qualified name: `\Other\Class\Loader` is used directly, without the application namespace prefix. Fully qualified entries also work when `app.namespace` is empty.

This list form lets a project support a class rename incrementally, while the existing single-name setting remains valid.

Available classes are constructed with the configuration and container, then registered from left to right. If several loaders provide the same service type, the later loader takes precedence. This also applies to methods inherited from a parent loader class.

Whitespace and empty entries are ignored. Missing classes are skipped, and repeated names are registered only once, without regard to case. Relative and fully qualified entries that resolve to the same class count as one registration. If none of the configured classes exists, WebEngine uses `DefaultServiceLoader` as before.

As with a single application loader, custom loaders replace that fallback. Extend `DefaultServiceLoader` where framework service loaders are needed alongside application-specific services.

## Good uses for the container

Good uses include:

- object instances that are linked to the URI
- shared infrastructure services
- helpers built from configuration
- repositories, factories, and other application-level services

These are exactly the kinds of things that page logic should not have to construct repeatedly by hand.

### Object instances linked to a URI

A common technique for using the Service Container is providing a pre-constructed object of [[application classes]] that's linked to the current URI or state. For example, in a shop website that encodes the shop item's slug in the URI, rather than constructing the `Product` class manually in the page logic, it could request the `Product` as a `go` function parameter, allowing the service loader to construct the product from the application's known state:

Example URI: `/shop/computers/lenovo/thinkpad-x1`

Example page logic:

`page/shop/@category/@brand/@productSlug.php`:

```php
// The Product type is nullable, meaning that the current URI might not match a Product in the database.
function go(Binder $binder, ?Product $product):void {
	if(!$product) {
		// Throw 404 if there's no matching product from the Service Loader.
		throw new HttpNotFound();
	}
	
	// If the product is found, it can be bound to the page.
	$binder->bindData($product);
}
```

Example service loader:

```php
use App\Shop\Product;

class ServiceLoader extends DefaultServiceLoader {
	// The return type is nullable, meaning there might not always be a matching object.
	function loadProductFromUri():?Product {
		$dynamicPath = $this->container->get(DynamicPath::class);
		$productRepository = $this->container->get(ProductRepository::class);
		
		return $productRepository->getBySlug($dynamicPath->get("productSlug"));
	}
}
```

The code example above shows how a commonly-used object can be pre-constructed from the service loader, according to application state, to prevent repetative code throughout the page logic functions. 

## Pitfalls

The container should not become a vague global registry for everything. If arbitrary state is hidden in the container and fetched from anywhere, we lose the clarity that dependency injection is meant to give us.

Prefer services with clear responsibilities and explicit type-hinted dependencies.

*****

Now we know how to load services in our page logic, learn how and where to build [[application classes]].
