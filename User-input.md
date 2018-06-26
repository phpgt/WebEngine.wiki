> The Input repository is separately maintained at https://github.com/PhpGt/Input

By default, PHP exposes all user input in the superglobal variables `$_GET`, `$_POST` and `$_FILES`, which are readable and writable by any code, including third party libraries.

[All superglobals are protected][protected-globals] within WebEngine, and instead user input is encapsulated within the Input object, which is available as the `input` property of your application's Logic classes.

## Reading an input value from within a Logic class

The `get` function of the `Input` class will return the data matching the provided key, or null if the user input doesn't exist. 

```php
public function getUserInput() {
// Read the "telephone" parameter from the query string or post body:
	$telephone = $this->input->get("telephone");

// Read the "name" parameter, supplying a default if input is empty:
	$name = $this->input->get("name") ?? "Anon";
}
```

It doesn't matter what HTTP verb (GET, POST, PUT, DELETE, etc.) is used for the request as input is accessed in the same way for all verbs.

You can however specify only to load the input value from the querystring, body or files section of the request parameters. This can be done by passing in one of the following constants as the second parameter to the `get` function: 

+ `Input::DATA_QUERYSTRING`
+ `Input::DATA_BODY`
+ `Input::DATA_FILES`. 

The default is `Input::DATA_COMBINED`.

### The `InputData` object

The `Input` object represents a combination of the different `InputData` objects that make up the HTTP request; `QueryStringInputData`, `BodyInputData` and `FileUploadInputData`, which correspond to PHP's `$_GET`, `$_POST` and `$_FILES` superglobals.

When passing specific input data to callback functions, the callbacks receive a customised `InputData` object too, containing just the requested keys. For information, see the [Passing input data to callback functions][callbacks] section below.

To get the value of a 

When getting a value from `InputData` using the `get` function you will receive an `InputDatum` object, representing the value of the requested element of data which can be cast to a string. If other data types are required from user input, use one of the `get*` functions, as described in the next section.

The InputDatum class is used to wrap the true value so that 

### Returning a specific type of data

All user input is treated internally as strings, due to the plaintext protocol of HTTP, however it is possible to get user input as a specific datatype if you expect it to be that type.

The types that can be used to get data as are as follows:

+ `string` - `getString`, a synonym of `getValue`
+ `int` - `getInt`
+ `float` - `getFloat`
+ `bool` - `getBool`
+ `DateTime` - `getDateTime`

You may supply your own class to construct with user input with the `getAs` function, passing in the key as the first parameter and the class name as the second parameter.

### Getting uploaded files

The `getFile` function returns a `FileUpload` object, which is an instance of the base `InputData` class and contains useful functions to work with uploaded files (see below).

### The `MultipleInputData` object

Using square brackets in the HTML form element's name denotes a multiple input field [as described in the PHP HTML FAQ][php-html-faq]. 

// TODO: clarify below...

Calling a `get` function on a multiple key will return a `MultipleInputData` object, rather than an `InputData` object.

All `get*` functions come with `getMultiple*` counterparts. 

// TODO: complete

## Checking the presence of specific user input

// has

// hasValue

// hasQueryStringParameter

// hasBodyParameter

// hasFile

## Passing input data to callback functions

The code in your application's Logic classes has full access to the user input, but you don't want to pass all user input around to all other areas of code. Instead, it is possible to call functions with only the user input they are required to know about. For example, in an e-commerce application, only the payment processor needs to be handed the user's credit card details, and not any other areas of code.

### The `with` and `without` functions

// `with` returns a `Trigger`

## Triggering a callback `when` there's matching user input

// `when` only calls callback when provided input is present

## Using `do` triggers

// Shorthand for when - easily hook up button presses to callbacks

## Handling multiple input

// Square brackets - MultipleInputDatum

// getMultipleFile

// getMultipleDateTime

## Handling file uploads

// getFile, getMultipleFile

// move

// getFileInfo, getRealPath, getOriginalName, getOriginalExtension, getSize, getMimeType

// FailedFileUpload

[protected-globals]: protected-globals
[php-html-faq]: http://php.net/manual/en/faq.html.php
[callbacks]: #passing-input-data-to-callback-functions