Here we will build the smallest possible WebEngine application: Hello World.

That tiny program still teaches us something useful. It proves the development environment is working, shows where the first page lives, and demonstrates the static-first approach with almost no moving parts.

## Create the Project

Start by creating a project:

```bash
gt create first-webengine-app --empty
cd first-webengine-app
```

This creates a new directory and uses Composer to set up WebEngine's dependencies. At this stage, the most important part is the `page/` directory, because that is where the first view will live.

## Add the First Page

Create `page/index.html` and add the hello world HTML:

```html
<!doctype html>
<h1>Hello, World!</h1>
```

That file is the page view for the root URL. In other words, a request to `/` maps to `page/index.html`.

## Run and inspect

Now serve the application:

```bash
gt serve
```

Then open `http://localhost:8080` in your browser.

You should see the page exactly as written. It is worth using the browser's "view source" feature as well. At this point there is no hidden rendering step and no client-side framework in the middle. The response is simply the HTML page.

## What this teaches

This first step shows an important part of WebEngine's shape: a valid application can begin as a normal HTML file. There's no need to write any PHP just to make the framework happy.

That may seem like a small point, but it affects how the rest of the application grows. We can start with page structure and content first, then add routing, logic, input handling, and data only when those things are actually needed.

*****

Before we continue to the next tutorial, it's recommended to read about the [[Project layout]], or we can jump straight to the [[Hello You tutorial]].
