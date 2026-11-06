
# 1. General Rules

- The code must be kept clean, organized, readable, and consistent.
- All project code must be written 100% in English, including class names, methods, variables, attributes, routes, messages, and other code elements.
- The DRY (*Don't Repeat Yourself*) principle must be applied, avoiding unnecessary duplication of logic.
- Debugging instructions such as `echo`, `die()`, or `dd()` must not be left in code intended for production.
- The project must use Laravel Pint to automatically standardize code formatting.
- All files must include a comment at the top containing information about the author of the code for traceability.
- Code files must not contain inline comments, with two specific exceptions in Models: the PHPDoc block detailing class properties, and structural section separators to organize class components (e.g., `// relations`, `// getters and setters`).
- Class names must be written in singular form and using PascalCase (e.g., `Product`, `Payment`).
- Variable and object instance names must begin with a lowercase letter and use camelCase (e.g., `$product`, `$payment`).
- The use of global variables is strictly prohibited.

---

# 2. Routing Rules

### Exclusive Responsibility

- Every route must be associated with a controller.
- Routes must be limited exclusively to invoking controller methods.

The following are prohibited in route files:

- Business logic.
- Closures for handling route actions (closures are strictly permitted only for defining route group wrappers).
- Validations.
- Data processing.
- Complex functions.

### Route Definition and Grouping

- Routes that share common protection levels, prefixes, or access controls must be grouped centrally using `Route::middleware([...])->group(...)`. Assigning middleware individually on a per-route basis is strictly prohibited.
- Web routes must be declared in `routes/web.php`, whereas public JSON API endpoints must be declared in `routes/api.php` without web session or CSRF middleware.
- The class-based reference format must be used to define routes (e.g., `[ProductController::class, 'index']`).
- The main URL segments must be stored in camelCase and English variables and reused through concatenation (e.g., `$basePath = '/'; $productPath = 'products';`).
- All routes must have a name assigned using the `->name()` method, written in lowercase and camelCase.
- Numeric parameters received by route methods must be explicitly restricted by adding `->whereNumber('id')`.
- The appropriate HTTP verb must be used according to the action being performed (GET for querying, POST for storing, PUT/PATCH for updating, DELETE for deleting).
- Modifying data through GET routes is prohibited.

---

# 3. Controller Rules

### Responsibility & Organization

- Controllers must extend Laravel's base `Controller` class.
- Controllers must behave as "Traffic Hops": receive the HTTP request, delegate the appropriate work to other application layers, and return a response.
- Controllers must not contain complex business logic.
- Importing or invoking one controller method from another controller is strictly prohibited; reusable logic must be isolated into independent Service Objects or Utility classes (e.g., `OrderService`).
- Administrative controllers must be located in the dedicated `app/Http/Controllers/Admin/` subfolder under the `App\Http\Controllers\Admin` namespace.
- Controllers must not create reusable dependencies using `new` or resolve them using `app()`; dependencies must be received through constructor dependency injection.
- The controller must process record creation or updating using only the data returned by `$request->validated()`.
- Controllers must never contain hardcoded text strings (such as flash messages, alerts, or status notifications); all user messages must use Laravel's translation helper `__('messages.key')`.
- All keys within the associative `$viewData` array must use camelCase.

### Validation

- Performing validations directly inside controllers is strictly prohibited.
- All validations must be implemented using Form Request Validation.
- Validation rules must not be duplicated between different controllers.

### Typing and Return Types

- All method parameters must have an explicit data type.
- All methods must explicitly specify their return type:
  - Methods displaying views must return `: View`.
  - Methods performing redirects must return `: RedirectResponse`.
  - Methods serving API responses must return `: JsonResponse` or an API Resource (`: JsonResource`, `: AnonymousResourceCollection`).
  - Actions without a return value must return `: void`.

```php
public function show(string $id): View
{
    // Controller implementation
}
```

### Route Model Binding

- Route Model Binding must not be used to directly inject a complete model into controller methods.
- Methods must receive the identifier as a string.

### Passing Data to Views

- All data sent from the controller to a view must be contained in a single associative array called `$viewData`.
- `compact()` must not be used to send data to views.

```php
$viewData = [];
$viewData['title'] = __('messages.products_title');
$viewData['products'] = $products;

return view('product.index', $viewData);
```

### Separation of Responsibilities

- Controllers must not define or contain elements belonging to the interface or presentation layer.
- The controller must only prepare and provide the data required for the response.

---

# 4. Model and Database Rules (Eloquent)

### Encapsulation

- Direct access to model attributes is prohibited.
- Only getters and setters must be used.

### Getters and Setters

- All attributes must have get and set methods when applicable.
- Setters must receive correctly typed parameters, assign the value through `$this->attributes['column']`, and return `: void`.
- Getters must specify their return type and internally access `$this->attributes['column']`.
- The primary identifier must only have the `getId(): int` method. Creating a `setId()` method is strictly prohibited.

### Method Ordering

Methods within a model must be visually grouped and strictly follow this order:

1. **Primitive setters:** Methods that modify data and receive simple parameters.
2. **Primitive getters:** Methods that return primitive data and do not receive parameters.
3. **Non-primitive methods / relationships:** Methods related to other models, complex objects, or collections.

### Eloquent and Queries

- Database interactions must be performed using Eloquent or the Query Builder.
- Raw SQL statements should be avoided when an equivalent Eloquent alternative exists.
- Queries must use properly bound parameters to prevent SQL Injection.
- Eager Loading must be used through `with()` when working with relationships that may generate the N+1 problem.
- Models must explicitly declare `$fillable`, and `$guarded = ['id'];`.
- Explicitly declaring `public $timestamps = true;` is strictly prohibited because Eloquent enables timestamps by default; the `$timestamps` property must only be declared when explicitly disabling them (`public $timestamps = false;`).
- Relationships between models must be visually organized and preceded by an explicit separator comment (e.g., `// relations`).

### Migrations & PHPDoc

- Any modification to the database structure must be performed through migration files executed chronologically.
- The database structure must not be modified manually when the change can be performed through a migration.
- Each model must be stored inside `app/Models/` using singular and PascalCase naming.
- Every model must include a PHPDoc block in its header with `@property` annotations listing all table columns, primitive data types, and non-primitive attributes/relationships (e.g., `@property-read Collection|Item[] $items`, `@property-read Category $category`).
- Model attributes must not be declared as normal private properties, since Eloquent manages them dynamically through `$attributes`.
- The `use HasFactory` trait must not be included in the class if there is no corresponding Factory file physically present in the `database/factories/` folder.
- Every migration must explicitly type the `up()` and `down()` methods with `: void`. The `down()` method must exactly revert what was performed in `up()`.

---

# 5. View Rules (Blade & HTML)

### Blade & Structure

- All views must use the Blade templating engine.
- View files must have the extension `.blade.php`.
- Using pure PHP tags (`<?php ?>`) is prohibited; Blade directives must be used:
  - `@if`, `@elseif`, `@else`, `@endif`
  - `@foreach`, `@endforeach`
  - `@while`, `@endwhile`
  - `@csrf`
  - `@method`
  - `@extends`
  - `@section`, `@endsection`
  - `@yield`
- Views must reuse structure through Blade Template Inheritance.
- Every view must extend the project's main layout to avoid duplication of HTML structures.
- Each controller that returns views must have an associated folder in `resources/views/`, written in singular and lowercase form (e.g., `resources/views/product/`).

### Security

- Dynamic data must be rendered using `{{ }}`, taking advantage of Blade's automatic escaping.
- All forms using the POST method must obligatorily include `@csrf`.
- Edit or delete forms must specify the corresponding HTTP method using `@method('PUT')` or `@method('DELETE')`.

### Forms, Usability & Input Retention

- All form inputs (`text`, `textarea`, `select`) must retain previously submitted values upon validation errors using Laravel's `old('field_name', $defaultValue)` helper.
- Forms must use appropriate semantic input elements (`text`, `select`, `radio`, `checkbox`, `textarea`) and display contextual validation error messages underneath each invalid field via the `$errors` variable.

### Localization (LANG)

- View texts must never be hardcoded in a single language; all labels, buttons, page titles, and descriptions must strictly use Laravel's localization system (`__('messages.key')` or `@lang('messages.key')`) across all supported languages.

### Assets & Output

- When displaying object attributes in Blade templates, getters must always be called (e.g., `{{ $product->getName() }}`).
- Using `@vite` or relying on NPM compilation is prohibited. Static files (CSS, JS, and images) must be placed directly inside `public/` and linked using the `asset()` helper function.

---

# 6. State and Configuration Rules

### Sessions

- Only primitive data types and arrays may be stored in session variables; storing complete class objects in session is prohibited.

### Configuration & Credentials

- The `.env` file is used strictly for environment-specific configuration and must never be committed to version control.
- Credentials, passwords, API keys, and sensitive tokens must remain outside the repository and be injected via environment variables.

---

# 7. Dependency Inversion and Architecture (SOLID & DIP)

- High-level classes, such as controllers, must not directly depend on concrete low-level implementations; dependencies must be defined through contractual interfaces.
- Dependency Inversion must feature at least one contractual interface and two concrete service classes implementing it, registered in Laravel's service container via `AppServiceProvider`.
- Property promotion must not be used in class constructors. Private properties must be declared in the class header and assigned manually inside the constructor.
- Within any class, declarations must follow this order: constants, properties, constructor, and methods.