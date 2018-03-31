The most minimal PHP.Gt WebEngine application consists of the following source files:

```
.                     
├── composer.json     
└── src               
    └── page          
        └── index.html
```

For context, a tree diagram of an example large application with many source files can be seen on the [[example large application tree]] page.

Model View Controller (MVC)
---------------------------

When describing software architecture of any framework, the topic of [MVC][mvc] will always come up. MVC is a broad architectural pattern that describes three areas of responsibility that any software application should be split into:

+ Model: A model can be described as how the application stores its data, and in what form. For example, an object that represents a record in a database can be classified as a "model" object.
+ View: The view represents the output of an application. On the web, a view is is webpage, or the components that build up that page.
+ Controller: A controller is the logic commands that react to user input, bind models to the views, and generally execute the whole business logic of the application.

The MVC architectural design pattern is used to identify the three major areas of an application, but is very broad and doesn't go into detail of how to lay out a project, or how to break down the large areas of code that make up the M, V and C.

Software Architecture Pyramid
-----------------------------

Inspired heavily from [Robert Martin's _"Clean Architecture"_][clean-architecture-book], The Software Architecture Pyramid is a client-server software architecture pattern in which layers of the application have strong boundaries with one-directional dependency trees.

The main aim of the Software Architecture Pyramid is to address the challenges faced by the MVC or multi-tier architecture patterns, such as tight coupling of dependencies and separations of concern.

This architecture pattern is designed so that business logic is not bound to the framework it runs upon. Layers of the pyramid should not be aware of the layers below. The outcome of this pattern is that all logic is abstracted away from a web request's execution path, instead inverting the path of control to the tip of the pyramid.

From the top to the bottom:

+ View layer: The views of the application should not know about any of the code beneath. They should be written so that they could be easily plugged into any software framework - the less proprietary technologies the better.
+ Unit layer: The topmost layer of logical code is the business logic and use cases of the application. It should be pluggable into another framework without any modification. Larger projects can store their units in separate repositories.
+ Entity layer: holds objects that are core to the domain that you're programming for, such as code for Customer, Order, Vehicle, etc.
+ Logic layer - creates and dispatches the correct entities and units of the application in the correct order according to the incoming request.
+ Framework layer - holds the framework code, such as PHP.Gt WebEngine.
+ Base layer - defines the drivers of the software stack, such as extensions of PHP (PDO, XML, etc.).
+ Foundation layer - includes the low level tools that are required to run the whole stack, such as PHP, Linux, Nginx, etc.

Using the metaphor of a pyramid in software design promotes clean dependency trees. Each layer has to be lighter than the one beneath it, as a top-heavy pyramid is going to be trouble. Each unit at the tip of the pyramid has one job and hardly any dependencies to achieve it.

This style of dependency injection greatly improves the testability, maintainability and readability, producing robust code that isn't fragile to change.

### WebEngine example

The Page Logic of your application should not know or care whether the database is being queried using SQLite, Postgres or MySQL. The units of business logic should not know or care whether they are being used within a web application or controlled in a terminal.

The business logic of an application can be seen as the policies and action the business would perform even if there was not an automated software system. A perfect software design would keep these classes in their own code repository and the project would depend on them using Composer. This makes versioning of logic much simpler, allows for better isolated unit testing, and errors would typically be caught earlier. However, this may be overkill for small projects. Keep in mind that the business logic should be coded in a style that allows it to be extracted into its own repository should the need arise, but be mindful of unnecessary early overcomplication.

It's too easy to cheat the layers of an application's architecture if development is started from the base up. To enhance each layer's quality, build from the tip down as far as is feasible. Designing the static HTML page views first allows functionality to progressively enhance a static website towards a full dynamic application, and also allows an applications graphic and user interface design to be build in a reactive manner, rather than as a passing thought at the end of a project.

[mvc]: https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller
[clean-architecture-book]: https://www.safaribooksonline.com/library/view/clean-architecture-a/9780134494272/