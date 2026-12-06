# WTECH E-shop

A clothing e-shop built with Laravel 11 and Livewire: product catalog, cart, checkout, orders and an admin panel.

![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-3-FB70A9?logo=livewire&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)

## What is this

A web shop for a small clothing brand ("TeeTe Clothing") selling t-shirts and sweatshirts, built as a project for the WTECH (Web Technologies) course at FIIT STU.

## Features

- Home page with featured products
- Product catalog with pagination, filtering by color, size, maximum price and category, and sorting by price or name
- Live product search (Livewire component)
- Product detail pages with images and per-size stock
- Shopping cart stored in the session, and saved to the database for logged-in users
- Checkout with validated form, guest or registered customers, cash on delivery or online payment, and Packeta or courier delivery
- Orders page, user profile and profile editing
- Sign up, login and logout
- Admin panel (admin role only) to add, modify and delete products, including photo upload and stock per size (S, M, L, XL)

## Tech stack

- Laravel 11 on PHP 8.2+
- Livewire 3
- Blade templates, Bootstrap and plain JavaScript
- SQLite by default, with migrations, factories and a seeder
- PHPUnit

## Project structure

```
app/Http/Controllers/   # Home, Product, Cart, Admin, Login, Register
app/Livewire/           # SearchProducts component
app/Models/             # Product, Size, Image, Cart, Order, Item, User
database/               # migrations, factories, seeders
resources/views/        # home, product, shoppingCart, checkout, orders,
                        # admin, login, signup, profile, ...
routes/web.php          # all routes
public/                 # css, js and images served directly
```

## Run locally

Requires PHP 8.2+ and Composer.

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite     # .env.example uses DB_CONNECTION=sqlite
php artisan migrate --seed
php artisan serve                  # http://localhost:8000
```

The seeder creates a sample user, two products, and their images and sizes. The admin panel at `/admin` is only available to users whose `role` is `admin`, so set that column on a user to try it.

## Course

Project for WTECH at the Faculty of Informatics and Information Technologies, Slovak University of Technology (FIIT STU).
