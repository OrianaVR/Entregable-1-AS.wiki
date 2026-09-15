# Key Features

## Product Search

On the catalog page there's a search bar where you can type a product's name or brand, and the list filters automatically to show only matching items. If nothing matches, it just shows a "no results" message.

- Logic lives in `ProductController::index()`, `app/Http/Controllers/ProductController.php:27`
- Search term pulled from the query string at line 34: `$request->query('search', '')`
- Filtering happens at lines 37-39 with a `LIKE` on `name` and `brand`
- View: `resources/views/product/index.blade.php`

```php
  if ($searchTerm !== '') {
      $viewData['products'] = Product::where('name', 'LIKE', '%'.$searchTerm.'%')
```     

## Featured Products

Some products can be marked as "featured" so they show up first on both the catalog and the home page, with a special badge on the image to catch the eye. Right now this can only be set manually in the seed data — there's no way to toggle it from the admin panel yet.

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

Once a customer places and pays for an order, they can download a receipt as a PDF with the order number, date, delivery address, purchased products, quantities, and total paid. Customers can only download their own.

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

Instead of showing products in a plain list, the home page organizes them as steps in a skincare routine (cleanser, serum, moisturizer, sunscreen, etc.), each with a short explanation of what that step is for and the products available in that category.

- `HomeController::index()`, `app/Http/Controllers/HomeController.php:13`
- Categories eager-loaded with their products at line 19: `Category::with('products')->get()`
- Rendered in `resources/views/home/index.blade.php:27`, looping over `routineCategories` and numbering each step with `$index + 1`
