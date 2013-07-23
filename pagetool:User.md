## Introduction
The User pagetool provides easy access to a powerful authentication and user persistence system in PHP.Gt.  You can begin using it immediately - like all other PageTools its database tables will be deployed as they are used.
There are two ways to access to the $user object.  The one you use will depend on your requirement.

NOTE: The $tool object (through which the PageTools are accessed) is passed-in to the `go()` function on an object that `extends PageCode` so you will need to access the `$user` PageTool from there or pass a reference to it to anywhere else you wish to access it.

### Unauthenticated OR Authenticated access using `getUser()`
```php
<?php
$user = $tool["User"]->getUser();
```
The User PageTool will load the user object from the database, or if one doesn't exist already for this client's cookies (whether or not they are authenticated), a new one will be created, and cookies set so that it will be returned from subsequent calls to the `getUser()` method.

This easy on-ramp means you can provide your users with immediate access to your application, without needing them to create an account etc, but with the benefit of their application data persistable to an identifiable user in the database.  

### Authenticated-only access
```php
<?php
$user = $tool["User"]->checkAuth();

if($user) {
  // The user is already logged-in.  You have access to their user object and the persisted fields
  $this->displayMessage($user->username . " is logged in!");
} 
else {
  // The user is not logged-in - send them to the login page
  $this->redirectToLogin();
}
```
The `checkAuth()` method is 'stronger' than the `getUser()` method - if the user is not authenticated, a null $user object will be returned (remember, `getUser()` would have created a new one for you).

### Handling Login and Logout
At some point you will want to allow users to register and log in, so that their data will be accessible after their cookies expire (or are deleted).  PHP.Gt makes this very straightforward.  The PageCode that handles your login form needs to check to see which authentication mechanism they have chosen (currently, only Google OpenAuth is supported), and call the User PageTool:

```html
<!-- login form -->
<form>
  <button name="Login" value="Google">Login Using Google</button>
  <button name="Logout">Log out</button>
</form>
```
```php
<?php
// Check if user has clicked login or logout button.
if(isset($_REQUEST["Login"])) {
    $tool["User"]->auth($_REQUEST["Login"]);
}
else if(isset($_REQUEST["Logout"])) {
    $tool["User"]->unAuth();
}

// Check if user is authenticated or not.
if($user = $tool["User"]->checkAuth()) {
    // Successful authentication.
    $this->displayMessage($user->username . " is logged in!");
}
else {
    // There is no user authenticated.
    $this->displayLoginForm();
}
```

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)