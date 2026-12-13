# Todos

A simple CRUD to-do list application built with Laravel.

## Description

A to-do list manager with full create, read, update and delete functionality for tasks, each with a title, a description and a due date. Includes Laravel's default authentication scaffolding (register/login/password reset).

## Tech stack

- PHP ^7.1.3
- Laravel 5.8
- MySQL (or any Laravel-supported database)
- Laravel Mix / webpack for front-end assets

## Features

- Create, edit, view and delete to-do items (`text`, `body`, `due` date)
- Resourceful routing via `TodosController`
- Default Laravel authentication (register, login, forgot/reset password, email verification)

## Architecture

Standard Laravel MVC structure:

- `app/Todo.php` — Eloquent model for to-do items
- `app/Http/Controllers/TodosController.php` — resourceful controller handling CRUD actions
- `database/migrations/2019_03_04_050917_create_todos_table.php` — schema for the `todos` table
- `resources/views` — Blade templates for listing, creating and editing to-dos
- `routes/web.php` — defines the root route and the `todo` resource route

## Getting started

1. Install PHP dependencies:
   ```bash
   composer install
   ```
2. Install front-end dependencies (optional, only if rebuilding assets):
   ```bash
   npm install && npm run dev
   ```
3. Copy the environment file and generate an app key:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. Configure your database in `.env` (see Configuration below), then run migrations:
   ```bash
   php artisan migrate
   ```
5. Serve the application:
   ```bash
   php artisan serve
   ```

## Configuration

Set the following in your local `.env` file (not committed):

```
DB_CONNECTION=mysql
DB_HOST=<your-db-host>
DB_PORT=3306
DB_DATABASE=<your-db-name>
DB_USERNAME=<your-db-user>
DB_PASSWORD=<your-db-password>
```

## Project context

A learning/portfolio project demonstrating a basic Laravel CRUD application with authentication scaffolding.

## Author

Sayed Abdul Azeem Zahed — [eng.sazeem@gmail.com](mailto:eng.sazeem@gmail.com)
