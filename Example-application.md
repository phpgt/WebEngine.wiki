This example shows a practical use of all of the techniques shown in this chapter, by logging the entire design and development process of a simple application. There are also [tutorials](tutorials) available to introduce concepts of PHP.Gt one step at a time.

The application built here is a database-driven address book. You can use the application online at http://addressbook.example.php.gt

## Step 0: creating a new project
Using the `phpgt` command, it is possible to create a new empty application from the terminal with the following command:

```
phpgt create AddressBook addressbook.example.php.gt.dev
```

The command creates the AddressBook directory within your webroot, and creates a webserver virtual host on the supplied domain. Because the address book application will be hosted at http://addressbook.example.php.gt, a simple convention to use on the development workstation is to add ".dev" to the end of the URI. There is no rule to what you should use as your development URI however.

The bootstrapped files in the empty project have been committed to a new git repository, so the next step is usually to set up remote tracking on the git repository.

## Step 1: designing the application
Before diving into any code, the design of the application will be sketched up on paper. Paper is a very capable tool for creating application wireframes, because it comes with no learning curve and doesn't add complexity as many software tools do. PHP.Gt is about getting back to basics, and while this may seem like an insignificant step, it shows how simple techniques used well can produce great results in little time.

![Application wireframe](http://i.imgur.com/pPKKxPa.png)

The reason this step is included in the example is to show how the areas of screen sketched out can relate directly to HTML elements.

To start creating a digital design prototype, the sketches above need to be broken down into their containing blocks. Once this is done, the design can be mocked up in HTML and CSS. Some people like to add an extra step of drawing the website out in Photoshop-or-similar software. While this may help some, it seems like an extra step that isn't needed.

> ([From g105b.com](missing-link)) _When designing anything, it is important to understand the medium of which you are designing for. Sculptors can make prototypes in clay, architects can make prototypes out of wood. Web designers can make prototypes out of HTML and CSS - there's nothing to say that expensive photograph manipulation software is required anywhere along the pipeline._

## Step 2: Prototype HTML
Now the basic layout has been designed, the detail can be added as a rough HTML prototype. There are clearly three divisions to the design: a top bar, a left panel and a right panel - we will add these to the HTML first. It is important to note here that this application will be a single page application.

The top bar will be a `<header>` element, the left panel will be a `<ul>` element, and the right panel will be a `<form>` because it will be used to edit the contact.

In the PageView subdirectory of the newly created AddressBook directory, an Index.html page will be created. Index.html will be the page that is requested from http://addressbook.example.php.gt.dev

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <title>Address Book : PHP.Gt example</title>
</head>
<body>

<header>
    <h1>Address Book</h1>
    <form method="post">
        <button name="ID" value="0">Add</button>
    </form>
</header>

<ul id="list">
</ul>

<form id="contact">
</form>

</body>
</html>
```

![Address Book stage 1](http://i.imgur.com/AIlpARg.png)

The output of this first HTML document is very simple. The containing blocks (`header`, `ul` and `div` elements) have a transparent background, so can't be seen. The only elements that are visible are the `h1` header text and `button`. Let's make a change to that by adding some style.

## Step 2: Prototype CSS
We're going to use plain CSS to keep things simple (in real applications, SCSS would always be used because it is so much more powerful).

Just before the closing `</head>` tag, the link to the stylesheet will be added: `<link rel="stylesheet" href="/Main.css" />`.

Now the css file itself will be created within the `Style` directory, and named `Main.css`.

```css
body {
	font-family: sans-serif;
}
body > header {
	background: #ccc;
	overflow: hidden;	/* Use hidden overflow to contain floated elements. */
}
body > header h1 {
	float: left;
}
body > header form {
	float: right;
	padding: 32px;
}

ul#list {
	float: left;
	background: #eee;
	margin: 0;
	width: 128px;
	min-height: 256px;
}

form#contact {
	min-height: 256px;
	border-bottom: 2px solid #aaa;
}
```

![Address Book stage 2](http://i.imgur.com/VvG5Fgh.png)

The result is already coming on strongly. The next step is to add some template elements into the page.

## Step 3: Adding template elements
Usually when creating an application from the design stage, it is useful to visualise the layout of elements and design their placement on the page _before_ any real data is used.

The only template element that will be used in this example is the list item within the `<ul>`. Adding the `data-template` attribute to any element will mean that it will not be rendered, so to be able to see the designed element before it is templated, the attribute will be renamed to `data-template-no` until we are ready to use real data.

The HTML body below the header is now updated to this:

```html
<ul id="list">
	<li data-template-no="Contact">
                <a href="?ID=">
		        <span class="firstName">Firstname</span>
		        <span class="lastName">Lastname</span>
                </a>
	</li>
</ul>

<form id="contact" method="post">
	<div>
		<input name="firstName" placeholder="First" required />
		<input name="lastName" placeholder="Last" required />
	</div>

	<div>
		<label for="num_phone">Phone</label>
		<input type="tel" name="phone" id="num_phone" />
	</div>
	<div>
		<label for="eml_email">Email</label>
		<input type="email" name="email" id="eml_email" />
	</div>
	<div>
		<label for="txt_twitter">Twitter</label>
		<input name="twitter" id="txt_twitter" />
	</div>
	<div>
		<label for="ta_address">Address</label>
		<textarea id="ta_address" name="address"></textarea>
	</div>

	<button id="save" name="Action" value="Save">Save</button>
	<button id="delete" name="Action" value="Del">Delete</button>
</form>
```

To layout the elements in a better style, the following CSS was used:

```css
ul#list li {
	list-style-type: none;
	border-bottom: 1px solid #aaa;
}
ul#list li a {
	display: block;
	padding: 8px;
	text-decoration: none;
	color: #000;
}
ul#list li a:hover {
	text-decoration: underline;
}

form#contact div {
	margin: 8px 16px;
}
form#contact div#nameFields input {
	font-size: 18px;
	width: 160px;
}
form#contact input,
form#contact textarea {
	width: 180px;
	margin: 0;
	padding: 8px;
	border: 1px solid #eee;
	resize: none;
}
form#contact textarea {
	height: 64px;
}
form#contact label {
	display: inline-block;
	width: 80px;
	padding-right: 16px;
	text-align: right;
}
form#contact button {
	float: right;
}
```

![Address Book stage 3](http://i.imgur.com/UNqz5dz.png)

## Step 4: Creating the database
The database for this application will be incredibly simple. There is only going to be one table, so no database design will be required.

Even though only one table will be used, a Table Collection directory should still be created. This will be a directory called "Contact" within the "Database" directory. To create the table, the following SQL will be added to `_CreateTable-001-Contact.sql`:

```sql
CREATE TABLE IF NOT EXISTS `Contact` (
  `ID` INT NOT NULL AUTO_INCREMENT ,
  `firstName` VARCHAR(32) NOT NULL ,
  `lastName` VARCHAR(32) NOT NULL ,
  `phone` VARCHAR(32) NULL ,
  `email` VARCHAR(128) NULL ,
  `twitter` VARCHAR(32) NULL ,
  `address` VARCHAR(256) NULL ,
  PRIMARY KEY (`ID`) )
ENGINE = InnoDB;
```

There are only ever 5 actions on the database that can be triggered from the application:

1. Create a contact.
2. Retrieve all contact names.
3. Retrieve a contact's fields by ID.
4. Update a contact's fields.
5. Delete a contact.

Each of these five actions will have its own aptly named SQL file in the same `Contact` directory. The SQL files will be called `Create.sql`, `GetAll.sql`, `GetById.sql`, `Update.sql` and `Delete.sql` respectively.

The contents of these SQL actions are as follows:

```sql
# Create.sql
insert into Contact (
	firstName,
	lastName,
	phone,
	email,
	twitter,
	address
) values (
	:firstName,
	:lastName,
	:phone,
	:email,
	:twitter,
	:address
))
```

```sql
# GetAll.sql
select
	ID,
	firstName,
	lastName
from
	Contact
order by
	firstName,
	lastName;
```

```sql
# GetByID.sql
select 
	firstName,
	lastName,
	phone,
	email,
	twitter,
	address
from 
	Contact
where
	ID = :ID
limit 1;
```

```sql
# Update.sql
update Contact
set
	firstName = :firstName,
	lastName = :lastName,
	phone = :phone,
	email = :email,
	twitter = :twitter,
	address = :address
where
	ID = :ID
limit 1;
```

```sql 
# Delete.sql
delete from Contact
where
	ID = :ID
limit 1;
```

## Step 5: Connecting the form to the database
In this step, we will hook up the form to the database so records can be created.

You may have noticed that the HTML form elements' names all directly relate to the database field names. This was by design, and will help reduce a lot of repetition that usually faces developers in this situation.

The first - and only - PageCode class will be created. The class will run on the Index page, seeing as there is only one page in the whole application. The same HTML form will be used for creating new entries, and editing existing entries. This will be made possible by using some simple logic within the PageCode: 

1. When there is no ID in the querystring, remove the form completely.
2. When there is an ID in the querystring, populate the form with the database record of that ID, and use the save button to update that record. 
3. When an ID of 0 is given, the application will be creating a new record - use the save button to create the new record, giving it the field values within the form.

Our PageCode logic looks like this:

```php
<?php class Index_PageCode extends PageCode {

public function go($api, $dom, $template, $tool) {
	$this->outputContactList(
		$api["Contact"],
		$dom["ul#list"],
		$template["Contact"]);

	if(!isset($_GET["ID"])) {
		// There is no ID set - remove the form completely from view.
		$dom["form#contact"]->remove();
		return;
	}

	if($_GET["ID"] == 0) {
		// Remove the delete button when adding.
		$dom["button#delete"]->remove();

		// Allow creation of new database record.		
		if(isset($_POST["Action"])) {
			switch($_POST["Action"]) {
			case "Save":
				// Pass in form values to 'create' query.
				$result = $api["Contact"]->create($_POST);
				// Forrward to newly created record.
				header("Location: ?ID=" . $result->insertId);
				break;
			case "Del":
				// Cancel the creation by forwarding back to index page.
				header("Location: /");
				break;
			default: 
				break;
			}
		}
	}
	else {
		// Output the database record stored under this ID.
		$record = $api["Contact"]->getByID($_GET);
		$dom->mapData($record, "form#contact *");
		
		if(isset($_POST["Action"])) {
			switch($_POST["Action"]) {
			case "Save":
				// Pass in form values to 'update' query.
				$api["Contact"]->update($_REQUEST);
				header("Location: ?ID=" . $_REQUEST["ID"]);
				break;
			case "Del":
				// Pass in querystring to 'delete' query.
				$api["Contact"]->delete($_GET);
				header("Location: /");
				break;
			default: 
				break;
			}
		}
	}
}

}?>
```

We now have a basic working example application. The user can add a new record, and then view it by the ID. However, the list of contacts still needs building, so before breaking down the example code above, we will output the list of database records.

A new method will be created in the PageCode class called `outputContactList()`, and will be called on the first line of the `go()` method. The new method looks like this:

```php
public function outputContactList($contactApi, $ul_list, $li_template) {
	$contactList = $contactApi->getAll();
	foreach($contactList as $contact) {
		$li = $li_template->cloneNode(true);
		$li["a"]->href .= $contact["ID"];
		$li["span.firstName"]->textContent = $contact["firstName"];
		$li["span.lastName"]->textContent = $contact["lastName"];
		$ul_list->appendChild($li);
	}
}
```

The last thing to do is change the `data-template-no` attribute back to `data-template` on the LI element in the HTML, and we have a fully working example CRUD application.

> The first time this application is run inside a web browser, the **PHP.Gt automatic database deployment** page will be shown. Apart from either running the script yourself, or entering your MySQL root password, there is nothing you need to do to the database. The script will automatically deploy the database, and the "Contact" table will be created when it is used for the first time.

## Walking through the PageCode
To explain fully how this example works, we will walk through the PageCode, line by line.

The entry point of the PageCode is the `go` method, which takes four parameters, `$api`, `$dom`, `$template` and `$tool`. We only use the first three parameters throughout this example. `$api` is the ApiWrapper object, allowing easy access to the database queries created earlier. `$dom` is a reference to the current Dom representation of the page. The Dom is a live object, meaning that changes to its children or properties is reflected directly on the rendered HTML. `$template` is an associative-array containing all templated elements. In our case, we only have the one, called "Contact" (see the HTML element with `data-template` attribute).

The first line of the `go` function calls the `outputContactList` method, which does as it says: builds the UL element with LIs that represent the list of database records. Because we are working in object oriented code, the parameters the method takes are intended to only contain the information related to the task it is accomplishing. The less information that is passed around in OOP land, the better - this is called [encapsulation](http://en.wikipedia.org/wiki/Encapsulation_(object-oriented_programming)). Rather than passing the whole `$api` object, we pass a reference to the Contact API, seeing as that is the only one we are using. The second parameter is a reference to the UL element that will be build up using the templated element, which is accessed through the third parameter, a cloned copy of the templated element.

### Within `outputContactList`
The first step is to obtain the list of contacts from the database. We store the list in the `$contactList` variable. The variable is assigned to the output of calling the `getAll()` method on the contact API, which will be the direct result of running the `GetAll.sql` MySQL query on the database.

We can now iterate over the database result and store each row in the `$contact` variable.

Within the loop, we create a clone of the templated element, and assign it to `$li`. A clone is required so that each iteration doesn't overwrite the last iteration's LI element. Passing `true` to `cloneNode` ensures that all the child nodes are cloned also.

The `a` (anchor) element within the `li` has its `href` attribute appended to with the current contact's ID. This makes each link clickable to the correct page. The `span` elements within the anchor have their text set to the first and last name of the database row, and the `li` is appended to the `ul`, ready for the next iteration. At the end of this method call, the `ul` list will contain a separate `li` for each row in the table.

### Ending early when there is no ID set
When there is no ID set in the querystring, there is nothing else to do apart from remove the form (as it doesn't have any data to show). We use the `return` keyword to exit out of the `go` method early while allowing PHP.Gt to carry on dispatching the page response. Note that using something like `exit` or `die()` to end the script early will not render the page at all to the browser.

### When ID is "0"
We use an ID of 0 to signify the creation of a new record. This is done by the Add button being nested within an empty form. The add button has a `name` attribute of `ID` and a `value` attribute of `0`. Because the form has no `method` attribute, the key-value-pair of ID=0 is added in the querystring.

When adding a new element, we remove the delete button as there is nothing to delete yet.

We can then check if an "Action" has been received. The save and delete buttons both have a name attribute of "Action", but have different values. In this first case, where we are checking on ID == 0, there is only ever a case of "Save" in the switch statement, but we can leave the code in this style to allow for future development and the possibility of new buttons being added.

Within the "Save" case, we call the `Create.sql` query file, but notice how there are no parameters bound. The Create.sql query takes 6 named parameters in the SQL, but because these named parameters directly match the `name` attributes of the form fields, `$_POST` already contains an associative array mapping their names to the posted values, and passing the $_POST array in as a parameter removes any repetition you may normally be inclined to do. When submitting empty fields, the POSTed key is still present, just with an empty value. However, if there was a missing form field to the amount of named parameters in the SQL, a 500 error will be thrown as every named parameter has always got to be matched in order to execute a query.

The result of calling the `Create.sql` query is stored in the `$result` variable, which will be assigned as a DalResult object. There are various properties attached to this object, but all we need to know here is the ID of the inserted row, so we can forward the user to the newly created page using the `header()` function.

### When there is an ID set
When a name has been clicked in the list down the left of the application, we should output the record fields to the form's fields. This is done in two lines of code.

Firstly, the record needs to be retrieved from the database. This is done in the usual style of calling the SQL file's name on the Contact API object, but this time we pass the `$_GET` variable as this is where the ID value is actually stored.

We then use the `mapData` method of the `$dom` object to take all the fields within the retrieved `$record` array and map them to all elements within the form (using a query selector wildcard "*" matches _all_ children). The default behaviour of using mapData is to match the field's key to the `name` attribute of the selected elements. When there is a match, the `value` of the element is set to the field's value.

The switch statement behaves in exactly the same way as in the previous section, apart from this time there has to be a "Del" case matched.

## Demonstration of final application
Below you can see a short video of the application. Three contacts are added, then the left-hand menu is clicked to switch between contacts, and then the contacts are deleted one by one.

![Demonstration of final application](http://i.imgur.com/GT21heC.gif)

***

If you've read this far through the docs, you should be able to pick up an application and start coding. PHP.Gt is all about simplicity, and using tools already familiar with you, but there are still some architectural choices that need documenting to make you an expert.

[Next page - URL structure](url-structure)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)