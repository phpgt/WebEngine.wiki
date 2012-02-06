Writing a full-featured application using purely what a single programming language offers you - using no frameworks or libraries - is going to be tough, no matter what language you choose. **PHP’s ability to create websites out of the box is not only its main purpose, but also its biggest downfall.**

Many people judge PHP as a “bad” language because of what it offers as in its pure form. The problem is that PHP is often compared to web technologies such as ASP.NET or Ruby On Rails... This comparison is totally out of context - try writing a website using pure ASP or Ruby (without the .NET or Rails frameworks). It will be tough and messy.

**A framework is a codebase that offers a logical structure for building an application to a certain specification in a certain language.** Frameworks may be incredibly complicated and cover every aspect of any application - being fairly large in size and complexity, or small and tailored to fit a specific situation - being tightly programmed, smaller and simpler. Big or small, developers make their own choice on what framework to use depending on what they will be using it for, whether it will do everything they need for their project, and whether it can be used over future projects successfully. Individual frameworks shouldn't ever be directly compared; “AcmeFramework is so much better/worse than FrameworkX”. That is as meaningless as and argument saying “PCs are so much better/worse than Macs”.

What is a website?
==================

One of the trends that I've observed over the last few years is the thought that to make a good interactive website or web application that's powered by PHP, you need to have a powerful framework to get you there. But when you actually consider what ingredients actually go into the development of a website or web application, you start to question the need for what frameworks offer you at all.

* A website or web application is usually made up of the following:
* A web server
* A database/other data source
* HTML

Plus some goodies to make your experience nicer:

* JavaScript
* CSS

So where is PHP in the list? PHP actually shouldn't be seen as a single component in website construction; it is the mortar that holds the whole structure together. As soon as I started thinking like this, the purpose of a PHP framework became much more clear to me:

Adding Structure
================

PHP on its own can get very messy when dealing with large projects. Splitting up your code into multiple files and including them when needed has been one method of tidying up the code, and ever since PHP5, object oriented style features have been offered by the language, meaning the benefits of object oriented programming can be used to keep code tidy.

MVC Architecture
----------------

One very popular method for adding structure to web applications is by isolating the application’s architecture in separate areas, most notably into the MVC architecture. According to [Trygve M. H. Reenskaug](http://heim.ifi.uio.no/~trygver/), the MVC paradigm was first described in the 1970s - Yes, the concept is very useful for writing highly maintainable and expandable code... but it was first described in the 1970s. Many modern PHP frameworks have adopted MVC architecture as a standard... but it was first described in the 1970s.

The concept of MVC architecture is very useful to know, and it is a good idea to use the concept in application architectures to add structure, but it definitely shouldn’t be taken as a how-to guide... **because it was first described in the 1970s!**

How a framework *should* add structure
------------------------------------

One could argue that *any* piece of software adheres to MVC architecture. This is true when you think that in any project you will have some code to access and manipulate data, some code to perform the logic to the application, and some method of displaying the data in a view, but when projects are developed treating MVC architecture as gospel - shoehorning the code into three set areas - they seem to lose clarity on the end goal, just to keep Trygve happy.

Through my development life with PHP, I have noted **6 vital areas in web projects** that makes logical sense to split up in order to add structure:

1. Database code. Pre-written SQL statements, rather than a load of SQL inside your PHP.
2. Database Abstraction Layer - To provide access to the database code, with optional data manipulation.
3. Page Code - Where the individual logic for each page lies.
4. Page View - Where the HTML (and only HTML) lies for each page.
5. Page Tool - Where common, re-usable chunks of logic lie.
6. Client side eye-candy - CSS and JavaScript that makes the project look good.

Ensuring that web projects have these six vital areas of code means that you are **respecting the web technologies that you rely on**; keeping SQL and HTML out of your PHP is a key issue that many existing frameworks strive for, but in my opinion always end up being forced to ignore when projects become more complicated than trivial examples.

[Read more about why paying respect to web technologies is important here.](http://g105b.com/ComingSoon).

Don’t Repeat Yourself
=====================

The final concept that I believe a good PHP framework should undertake is “Don’t Repeat Yourself” (DRY). This doesn’t just mean to try and avoid duplicating code, it is much deeper than that. Dave Thomas, the co-author of [The Pragmatic Programmer](http://pragprog.com/the-pragmatic-programmer) has described it better than I ever could:

> DRY says that every piece of system knowledge should have one authoritative, unambiguous representation. Every piece of knowledge in the development of something should have a single representation. A system's knowledge is far broader than just its code. It refers to database schemas, test plans, the build system, even documentation.

Taking this concept within your framework of choice is a good start - having a framework that adheres to this principal powering your own DRY code will give you an efficient toolset to work with, and you’ll be on the right track from the start of your project to getting to your **critical-efficiency**.

Conclusion
==========

The PHP framework concept seems utterly daunting when first being introduced to it seeing as [there are so many](http://en.wikipedia.org/wiki/Comparison_of_web_application_frameworks#PHP), all claiming to be the "best", and all attempting many revolutionary ideas (whether any of them actually succeed in being revolutionary is another topic).

It seems that if you require all of what one framework offers, then that is the perfect circumstance for you to seize the opportunity to program at your highest efficiency. However, I have never seen a project that fully utilises what a single framework offers, and would like to present a different way of approaching the framework/no framework decision:

**You don't need a PHP framework - you need a PHP toolkit**, utilising all of the methodologies that help **you**, in a way that's perfect for **you**. If you have the time to construct your own toolkit, I would promote doing so as you will have the most understanding of the software that you create that you could ever possibly have.