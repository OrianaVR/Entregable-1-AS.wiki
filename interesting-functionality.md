# LUMÉ — Key Features

## 1. Product Search

Filters the catalog by product name or brand using a query string parameter (`?search=...`), with featured products always sorted first regardless of the search term.

**Implementation:**
- `app/Http/Controllers/ProductController.php:27` — `index()` method
- `app/Http/Controllers/ProductController.php:34` — search term is read from the request:
```php
  $searchTerm = (string) $request->query('search', '');
```
- `app/Http/Controllers/ProductController.php:37-39` — filter logic:
```php
  if ($searchTerm !== '') {
      $viewData['products'] = Product::where('name', 'LIKE', '%'.$searchTerm.'%')
          ->orWhere('brand', 'LIKE', '%'.$searchTerm.'%')
```
- View: `resources/views/product/index.blade.php`

## 2. Featured Products

A boolean flag on `products` that highlights select items with a badge and always sorts them first in product listings.

**Implementation:**
- Migration: `database/migrations/2026_09_14_204713_add_featured_to_products_table.php:12`
```php
  $table->boolean('featured')->default(false);
```
- Model: `app/Models/Product.php:72` (`setFeatured()`) and `app/Models/Product.php:117` (`getFeatured()`)
- Sorting: `app/Http/Controllers/ProductController.php:40` and `:44`
```php
  ->orderByDesc('featured')
```
- Badge display: `resources/views/home/index.blade.php:47` and `resources/views/product/index.blade.php:47`
```blade
  @if ($product->getFeatured())
      <span class="badge ...">{{ __('product.featuredBadge') }}</span>
  @endif
```

## 3. PDF Purchase Receipt

Generates and downloads a PDF summary of an order and its payment, using the `barryvdh/laravel-dompdf` package.

**Implementation:**
- Dependency: `composer.json:10` — `"barryvdh/laravel-dompdf": "^3.1"`
- `app/Http/Controllers/PaymentController.php:18` — `receipt()` method
- `app/Http/Controllers/PaymentController.php:40-42` — PDF generation:
```php
  $pdf = Pdf::loadView('payment.receipt', ['viewData' => $viewData]);
  return $pdf->download('receipt-order-'.$order->getId().'.pdf');
```
- Route: `routes/web.php:68` — `GET /order/{id}/receipt`, protected with `middleware('role:user,admin')`
- PDF template: `resources/views/payment/receipt.blade.php`