- Explain that file layout and execution flow affect maintainability from the start.
- Position architecture as a practical concern, not an academic one.

## Software Architecture Pyramid

Inspired heavily from [Robert Martin's "Clean Architecture"](https://www.safaribooksonline.com/library/view/clean-architecture-a/9780134494272/), The Software Architecture Pyramid is a client-server software architecture pattern in which layers of the application have strong boundaries with one-directional dependency trees.

The main aim of the Software Architecture Pyramid is to address the challenges faced by the MVC or multi-tier architecture patterns, such as tight coupling of dependencies and separations of concern between the different areas of an application.

This architecture pattern is designed so that business logic is not bound to the framework it runs upon. Layers of the pyramid should not be aware of the layers below. The outcome of this pattern is that all logic is abstracted away from a web request's execution path, instead inverting the path of control to the tip of the pyramid down.

[!Software Architecture Pyramid. From bottom to top: Foundation, Base, Framework, Logic, Entity, Unit, View](https://camo.githubusercontent.com/1cc04b85c223821889a03cb72bf9ef097606c1413a2e1e8999efa1273bd60de3/68747470733a2f2f7777772e7068702e67742f61737365742f696d672f646f63732f707972616d69642e706e673f)

From the top to the bottom:

- View layer: The views of the application should not know about any of the code beneath. They should be written so that they could be easily plugged into any software framework - the less proprietary technologies the better.
- Unit layer: The topmost layer of logical code is the business logic and use cases of the application. It should be pluggable into another framework without any modification. Larger projects can store their units in separate repositories.
- Entity layer: holds objects that are core to the domain that you're programming for, such as code for Customer, Order, Vehicle, etc.
- Logic layer - creates and dispatches the correct entities and units of the application in the correct order according to the incoming request.
- Framework layer - holds the code that builds up the framework, binding your application together.
- Base layer - defines the drivers of the software stack, such as extensions of PHP (PDO, XML, etc.).
- Foundation layer - includes the low level tools that are required to run the whole stack, such as PHP, Linux, Nginx, etc.

Using the metaphor of a pyramid in software design promotes clean dependency trees. Each layer has to be lighter than the one beneath it, as a top-heavy pyramid is going to be trouble. Each unit at the tip of the pyramid has one job and hardly any dependencies to achieve it.

This style of dependency injection greatly improves the testability, maintainability and readability, producing robust code that isn't fragile to change.

### Layer boundaries

The business logic of an application can be seen as the policies and actions the business would perform even if there was not an automated software system in place. A perfect software design would keep these classes in their own code repository and the project would depend on them using Composer. This makes versioning of logic much simpler, allows for better isolated unit testing, and errors would typically be caught earlier. However, this may be overkill for small projects. Keep in mind that the business logic should be coded in a style that allows it to be extracted into its own repository should the need arise, but be mindful of unnecessary early overcomplication.

It's too easy to cheat the layers of an application's architecture if development is started from the base up. To enhance each layer's quality, build from the tip down as far as is feasible. Designing the static HTML page views first allows functionality to progressively enhance a static website towards a full dynamic application, and also allows an applications graphic and user interface design to be built in a reactive manner, rather than as a passing thought at the end of a project.

## WebEngine example

- Include links out to the separate pages of this wiki where appropriate.
- Tests. It comes first in the list because [[test-driven development|Testing WebEngine applications]] transforms projects into success.
- Views.
- Page logic.
- Application classes.
- Entities and domain objects.
- Data access.
- Infrastructure and framework glue.

## Thin page logic

- Explain that page logic should orchestrate rather than own business rules.
- Show how this keeps pages easy to understand.

## Keeping boundaries clean

- Explain what should and should not cross between layers.
- Encourage application code that can survive framework changes.

## Hypermedia

- Explain what the terms means (HTML over HTTP)
- Explain how writing for hypermedia means not relying on JavaScript, and how that makes better architectural decisions
- Explain how hypermedia-first projects can be given [[fluid user experience]] to keep the simplicity but gain elegance.

*****

Part of good application design is following a [[coding styleguide]].
