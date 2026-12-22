# Knooz Tech Office Backend

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A Laravel REST API for tracking production orders in a technical office: quantities produced and shipped, order status, notes, problems, and attached drawing files.

## Tech stack
- PHP 7.3+/8.0, Laravel 8
- MySQL
- Laravel Sanctum, Guzzle (HTTP client)
- Firebase Cloud Messaging for push notifications

## Features
- Versioned API (`/api/v1/orders`) for creating, updating and deleting orders
- Order lists by state: current, stopped, finished and archived
- Order lifecycle actions: start, stop, finish, archive and unarchive
- Tracking of total, done and shipped quantities per order
- Upload of PDF and DXF files for each order
- Notes and problems fields per order
- Push notifications to app users when an order's production, files or shipping change
- Users with roles and policies for orders and users

## Getting started
```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```
