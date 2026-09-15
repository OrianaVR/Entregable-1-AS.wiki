# Key Features

## Product Search

Search box on the catalog page filters by name or brand (`?search=...`). Featured items always show up first no matter what you search for.

- Logic lives in `ProductController::index()`, `app/Http/Controllers/ProductController.php:27`
- Search term pulled from the query string at line 34: `$request->query('search', '')`
- Filtering happens at lines 37-39 with a `LIKE` on `name` and `brand`
- View: `resources/views/product/index.blade.php`

```php
  if ($searchTerm !== '') {
      $viewData['products'] = Product::where('name', 'LIKE', '%'.$searchTerm.'%')
```     

## Featured Products

Simple boolean on the `products` table (`featured`) used to pin certain products to the top and show a badge on them.

- Column added in `database/migrations/2026_09_14_204713_add_featured_to_products_table.php:12`
- `setFeatured()` / `getFeatured()` in `app/Models/Product.php:72` and `:117`
- Sort order handled in `ProductController.php:40` / `:44` (`orderByDesc('featured')`)
- Badge rendering in `home/index.blade.php:47` and `product/index.blade.php:47`
    ->orWhere('brand', 'LIKE', '%'.$searchTerm.'%')

```blade
  @if ($product->getFeatured())
      <span class="badge ...">{{ __('product.featuredBadge') }}</span>
  @endif
```

## PDF Receipt

Downloads a PDF of the order + payment details, built with `barryvdh/laravel-dompdf`.

- Package in `composer.json:10`
- `PaymentController::receipt()`, `app/Http/Controllers/PaymentController.php:18`
- PDF built and streamed at lines 40-42:
```php
  $pdf = Pdf::loadView('payment.receipt', ['viewData' => $viewData]);
  return $pdf->download('receipt-order-'.$order->getId().'.pdf');
```
- Route: `routes/web.php:68` (`GET /order/{id}/receipt`, `role:user,admin`)
- Template: `resources/views/payment/receipt.blade.php`

## Skincare Routine (Home Page)

Home page shows categories as numbered routine steps (cleanser → serum → moisturizer → sunscreen), each with its products listed underneath.

- `HomeController::index()`, `app/Http/Controllers/HomeController.php:13`
- Categories eager-loaded with their products at line 19: `Category::with('products')->get()`
- Rendered in `resources/views/home/index.blade.php:27`, looping over `routineCategories` and numbering each step with `$index + 1`
