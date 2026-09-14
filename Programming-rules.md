# Programming Rules — Laravel

## 1. General Rules

* The code must be kept clean, organized, readable, and consistent.
* All project code must be written 100% in English, including class names, methods, variables, attributes, routes, messages, and other code elements.
* The DRY (Don't Repeat Yourself) principle must be applied, avoiding unnecessary duplication of logic.
* Debugging instructions such as echo, die(), or dd() must not be left in code intended for production.
* The project must use Laravel Pint to automatically standardize code formatting.
* No file should contain comments, except the file corresponding to the model, where comments are allowed to list the class attributes.
* All files must include a comment at the top containing information about the author of the code.
* Class names must be written in singular form and using PascalCase (e.g., Product, Payment).
* Variable and object instance names must begin with a lowercase letter and use camelCase (e.g., $product, $payment).
* The use of global variables is strictly prohibited.

***

## 2. Routing Rules

**Exclusive Responsibility**

* Every route must be associated with a controller.
* Routes ust be limited exclusively to invoking controller methods.

The following are prohibited in route files:

* Business logic.
* Closures.
* Validations.
* Data processing.
* Complex functions.

* The String-based reference format must be used to define routes.
* The main URL segments must be stored in camelCase and English variables and reused through concatenation (e.g., $basePath = '/'; $productPath = 'products';).
* All routes must have a name assigned using the ->name() method, written in lowercase and camelCase.
* Numeric parameters received by route methods must be explicitly restricted by adding ->whereNumber('id').
* The appropriate HTTP verb must be used according to the action being performed (GET for querying, POST for storing, PUT/PATCH for updating, DELETE for deleting).
* Modifying data through GET routes is prohibited.

***

## 3. Controller Rules

**Responsibility**

* Controllers must extend Laravel's base Controller class.
* Controllers must behave as "Traffic Hops": receive the HTTP request, delegate the appropriate work to other application layers, and return a response.
* Controllers must not contain complex business logic.
* Importing or invoking one controller from another controller is prohibited.
* Reusable logic must be isolated into independent classes, such as Service Objects.
* Controllers must not create reusable dependencies using new or resolve them using app(); dependencies must be received through constructor dependency injection.
* The controller must process record creation or updating using only the data returned by $request->validated().
* Methods that display views must return : View, methods that redirect must return : RedirectResponse, and actions without a return value must return : void.
* All keys within the associative $viewData array must use camelCase.

* Validation

* Performing validations directly inside controllers is strictly prohibited.
* All validations must be implemented using Form Request Validation.
* Validation rules must not be duplicated between different controllers.

**Typing**

* All method parameters must have an explicit data type.
* All methods must explicitly specify their return type.

Example:
`public function show(string $id): View`

**Route Model Binding**

* Route Model Binding must not be used to directly inject a complete model into controller methods.
* Methods must receive the identifier as a string.

**Passing Data to Views**

* All data sent from the controller to a view must be contained in a single associative array called $viewData.
* Compact() must not be used to send data to views.

Example:

`$viewData = [];`
`$viewData['title'] = 'Products';`
`$viewData['products'] = $products;`

`return view('product.index', $viewData);`

**Separation of Responsibilities**

* Controllers must not define or contain elements belonging to the interface or presentation layer.
* The controller must only prepare and provide the data required for the response.

## 4. Model and Database Rules (Eloquent)

**Encapsulation**

* Direct access to model attributes is prohibited.
* Only getters and setters must be used.

**Getters and Setters**

* All attributes must have get and set methods when applicable.
* Setters must receive correctly typed parameters.
* Getters must specify their return type.

**Method Ordering**

Methods within a model must be visually grouped and strictly follow this order:

* Primitive setters
Methods that modify data and receive simple parameters.

* Primitive getters
Methods that return primitive data and do not receive parameters.

* Non-primitive methods / relationships
Methods related to other models, complex objects, or collections.

**Eloquent and Queries**

* Database interactions must be performed using Eloquent or the Query Builder.
* Raw SQL statements should be avoided when an equivalent Eloquent alternative exists.
* Queries must use properly bound parameters to prevent SQL Injection.

* Eager Loading must be used through with() when working with relationships that may generate the N+1 problem.
* Models must explicitly declare the fields that are allowed or protected against mass assignment using $fillable or $guarded.

Example:

`protected $fillable = [
    'name',
    'price',
];`

**Migrations**

* Any modification to the database structure must be performed through migration files.
* Migrations must be executed chronologically.
* The database structure must not be modified manually when the change can be performed through a migration.
* Each model must be stored inside app/Models/ using singular and PascalCase naming.
* Every model must include a PHPDoc block in its header with the @property annotation listing all table columns and their data types (this is the only comment allowed in the class).
* Model attributes must not be declared as normal private properties, since Eloquent manages them dynamically through $attributes.
* Getters must internally manipulate $this->attributes['column']. Setters must receive a typed parameter, return : void, and assign the value through $this->attributes['column'].
* The primary identifier must only have the getId(): int method. Creating a setId() method is strictly prohibited.
* Models must explicitly declare public $timestamps = true;, $fillable, and $guarded = ['id'];.
* The use HasFactory trait must not be included in the class if there is no corresponding Factory file physically present in the database/factories folder.
* Every migration must explicitly type the up() and down() methods with : void. The down() method must exactly revert what was performed in up().

***

##5. View Rules (Blade & HTML)

**Blade**

* All views must use the Blade templating engine.
* View files must have the extension:
.blade.php
* Using pure PHP tags is prohibited:
<?php ?>

The directives provided by Blade must be used:

> @if
> @foreach
> @while
> @csrf
> @extends
> @section
> @yield

* Views must reuse the structure through Blade Template Inheritance.
* Every view must extend the project's main layout to avoid duplication of HTML structures.

**Security**

* Dynamic data must be rendered using {{ }}, taking advantage of Blade's automatic escaping.
* All forms using the POST method must obligatorily include:
@csrf

**Localization**

* View text must not be permanently hardcoded in a single language when multilingual support is required.
* Laravel's Localization system must be used.

***

## 6. State and Configuration Rules

**Sessions**

* Only the following may be stored in session variables:
> Primitive data types.
> Arrays.

* Storing complete class objects in the session is prohibited.
* The .env file is used for local environment-specific configuration.
* The .env file must never be committed to version control.
* Credentials, passwords, API keys, and other sensitive information must be kept outside the repository.
* Each controller that returns views must have an associated folder in resources/views/, written in singular and lowercase form (e.g., resources/views/payment/).
* When displaying object attributes in Blade templates, getters must always be called (e.g., {{ $product->getName() }}).
* Edit or delete forms must specify the corresponding method using @method('PUT') or @method('DELETE').
* Validation error messages must be displayed using the $errors variable.
* Using @vite or relying on NPM compilation is prohibited. Static files (CSS, JS, and images) must be placed directly inside public/ and linked using the asset() helper function.

***

## 7. Dependency Inversion and Architecture (SOLID & DIP)

* High-level classes, such as controllers, must not directly depend on concrete low-level implementations.
* Dependencies must be defined through interfaces.
* The concrete implementation must be bound through a Service Provider.
* Property promotion must not be used in class constructors. The private property must be declared in the class header and assigned manually inside the constructor.
* Within any class, declarations must follow this order: constants, properties, constructor, and finally methods.