Multi-page applications are the traditional way of building for the web: each meaningful state of the application is represented by a URL, and the browser receives a complete response for that state.

Single-page applications move more of that work into the browser. They often deliver a smooth interface, but they also shift routing, state handling, and view updates into a client-side runtime.

WebEngine uses the multi-page model, but it does not prevent richer browser behaviour being layered on later.

## Strengths of the multi-page model

The multi-page model lines up naturally with how browsers already work:

- links navigate
- forms submit
- URLs represent state
- full responses are normal

That usually means simpler state handling and clearer request flow. It also tends to give better first-load behaviour for many applications because the browser can render a complete document immediately.

## Where Rich Interactivity Still Fits

Rich interactivity still has a place:

- progressive enhancement
- partial updates
- background requests where they genuinely help

The common client-side pattern is to fetch data from an API and rebuild the UI in JavaScript, but that can make browser state drift away from server state if we are not careful. WebEngine's approach is to keep the page model clear first, then add richer behaviour on top through [[fluid user experience]] techniques.

It is not an anti-JavaScript position. It is simply a preference for using JavaScript where it adds value rather than making it the centre of every page by default.

*****

Read about how a [[fluid user experience]] library is shipped by default in WebEngine.
