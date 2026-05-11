WebEngine deals with the server-side part of the application, but most real projects also have client-side files that need preparing before the browser can use them.

That is the job of the build system. The lower-level build package is documented at https://www.php.gt/docs/Build/Home/.

The `www/` directory is the public web root, so anything that should be served directly by the web server needs to end up there. Source files often live elsewhere, which is why copying and compiling are part of the normal workflow.

## What the build system handles

The build system is concerned with:

- client-side assets
- stylesheets and preprocessors
- JavaScript compilation or transformation
- static asset copying

It does not try to replace every client-side tool. Instead, it provides a consistent way to run those tools from the project.

## Transparent building

`gt run` and `gt build` work together. During local development, `gt run` can keep the build watcher running in the background so asset preparation feels transparent.

When you want to run the build process on its own, `gt build` is the direct command. One-off builds are useful in CI or deployment. Watch mode is useful while editing source files locally.

## Organising Client-Side Assets

Keep authored source files separate from the public output. That might mean source JavaScript, source Sass, images, or other resources live in their own directories and are then copied or compiled into `www/`.

That way the web root contains what the browser needs, while the source directories contain what the developer edits.

*****

The build system makes more sense once a page starts reacting to user input, so the next tutorial is [[Hello You]].
