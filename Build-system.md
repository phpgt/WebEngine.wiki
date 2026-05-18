WebEngine deals with the server-side part of the application, but most real projects also have client-side files that need preparing before the browser can use them.

That is the job of the build system. The lower-level build package is documented in full at https://www.php.gt/docs/Build/.

The `www/` directory is the public web root, so anything that should be served directly by the web server needs to end up there. Source files often live elsewhere, which is why copying and compiling are part of the normal workflow.

## What should go in the `www` directory?

As few files as possible should be stored within `www` as part of the project. The majority of the client side or static files should come from elsewhere, such as the `asset` or `style` directories.

Only files such as `manifest.json`, `robots.txt`, `favicon.ico` should be stored directly within `www`. Everything else should be automatically copied/compiled there by the build system.

## Sensible defaults, extensible to your needs

WebEngine ships with a default build configuration so a new project can usually start with sensible asset handling immediately.

The framework default file is `vendor/phpgt/webengine/build.default.ini`, and it contains tasks for:

- bundling `script/**/*.es6` into `www/script.js` with `esbuild`
- copying plain `script/**/*.js` files into `www/script/`
- compiling `style/**/*.scss` into `www/style.css` with `sass`
- copying plain `style/**/*.css` files into `www/style/`
- syncing everything under `asset/` into `www/asset/`

The default file looks like this:

```ini
[script/**/*.es6]
require=node_modules/.bin/esbuild
execute=./node_modules/.bin/esbuild script/script.es6 --bundle --sourcemap --outfile=www/script.js --loader:.es6=js --target=chrome105,firefox105,edge105,safari15

[script/**/*.js]
require=vendor/bin/sync
execute=vendor/bin/sync --pattern "**/*.js" script www/script

[style/**/*.scss]
require=node_modules/.bin/sass
execute=./node_modules/.bin/sass ./style/style.scss www/style.css --source-map --embed-sources --embed-source-map

[style/**/*.css]
require=vendor/bin/sync
execute=vendor/bin/sync --pattern "**/*.css" style www/style

[asset/**/*]
require=vendor/bin/sync
execute=vendor/bin/sync asset/ www/asset --delete --symlink
```

When we run `gt build` in a WebEngine project, `gt` passes that file to the lower-level Build package as a default configuration. If the project does not have its own `build.ini`, those framework defaults are used.

If the project does need different behaviour, create a `build.ini` in the project root. That project file becomes the active configuration and takes precedence over the WebEngine default. In other words, this is an override, merging the application's sections over the defaults.

For example, if our application wants a different Sass entry point and output path, the project's `build.ini` could contain:

```ini
[style/**/*.scss]
name=Compile application Sass
require=node_modules/.bin/sass
execute=./node_modules/.bin/sass ./style/app.scss ./www/app.css --source-map
```

At that point the project is choosing its own build behaviour for the whole file, so it is normal to copy across any of the default sections we still want to keep and then edit the ones that differ.

## Bring your own compilers

WebEngine does not bundle front-end compilers or package managers itself. Tools such as `esbuild`, `sass`, and any other browser-side dependencies should live in the project's own `package.json` and be installed with the Node ecosystem tool you prefer.

In practice that usually means `npm`, but any compatible workflow such as `pnpm` or `yarn` is fine as long as the commands referenced by `build.ini` are available where the build tasks expect them.

That separation is intentional. WebEngine defines how build tasks are run, but the application still owns which client-side tools it depends on and which versions are installed.

When a new project is created with `gt create`, the scaffold can install the default Node-side tools automatically with `npm install` if npm is available on the system. After that point, the project maintains those dependencies in the normal way through its own `package.json`.

## What the build system handles

The build system is concerned with:

- client-side assets
- stylesheets and preprocessors
- JavaScript compilation or transformation
- static asset copying

It does not try to replace every client-side tool. Instead, it provides a consistent way to run those tools from the project.

## Recommended structure for scripts and stylesheets

The framework defaults assume a conventional source layout:

- `asset/` for images, fonts, and other static resources
- `script/` for JavaScript and ES module source files
- `style/` for CSS and Sass source files

If a project is using the WebEngine defaults unchanged, the main entry points for compiled client-side code are:

- `script/script.es6` for bundled JavaScript
- `style/style.scss` for compiled Sass

Those entry files are expected to manage their own imports or includes. In other words, the build task points at one main script and one main stylesheet, and those files pull in the rest of the front-end code as needed.

The default outputs are:

- `www/script.js` from `script/script.es6`
- `www/style.css` from `style/style.scss`

For simpler projects, plain `.js` and `.css` files can also live directly under `script/` and `style/`. The default build config copies those files into `www/script/` and `www/style/` without bundling or preprocessing, which is useful for one-off files or projects that do not need a heavier toolchain.

That gives a sensible split:

- use `script/script.es6` and `style/style.scss` when the front-end code benefits from bundling or preprocessing
- use plain `.js` and `.css` files when a file can stay simple and standalone

## Transparent building

`gt run` and `gt build` work together. During local development, `gt run` can keep the build watcher running in the background so asset preparation feels transparent.

When you want to run the build process on its own, `gt build` is the direct command. One-off builds are useful in CI or deployment. Watch mode is useful while editing source files locally.

*****

The build system makes more sense once a page starts reacting to user input, so the next tutorial is [[Hello You]].
