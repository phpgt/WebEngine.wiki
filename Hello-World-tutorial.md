Here we will build the smallest possible WebEngine application: Hello World.

That tiny program still teaches us something useful. It proves the development environment is working, shows where the first page lives, and demonstrates the static-first approach with almost no moving parts.

## Create the Project

Start by creating a project:

```bash
gt create first-webengine-app
cd first-webengine-app
```

This creates a new directory with the standard WebEngine project layout. At this stage the most important part is the `page/` directory, because that is where the first view will live.

## Add the First Page

Open `page/index.html` and replace the starter content with:

```html
<!doctype html>
<h1>Hello, World!</h1>
```

That file is the page view for the root URL. In other words, a request to `/` maps to `page/index.html`.

## Run and Inspect

Now serve the application:

```bash
gt serve
```

Then open `http://localhost:8080` in your browser.

You should see the page exactly as written. It is worth using the browser's "view source" feature as well. At this point there is no hidden rendering step and no client-side framework in the middle. The response is simply the HTML page.

## What This Teaches

This first step shows an important part of WebEngine's shape: a valid application can begin as a normal HTML file. There is no need to write PHP just to make the framework happy.

That may seem small, but it affects how the rest of the application grows. We can start with page structure and content first, then add routing, logic, input handling, and data only when those things are actually needed.

*****

Before we continue to the next tutorial, it's recommended to read about the [[Project layout]], or we can jump straight to the [[Hello You tutorial]].
