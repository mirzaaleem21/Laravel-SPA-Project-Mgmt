# Project Management SPA — Laravel 11 + Inertia + React

## Description
A lightweight project-management app where teams create **projects**, add **tasks**, assign owners, and track **status/priority** with due dates.  
Lists stay fast with **server-side filtering/sorting/pagination**, and there’s a **Dashboard** plus a **My Tasks** view for focus.  
Auth (register/login, password reset, email verification) is included via Breeze.  
On the backend, **Form Requests** validate input, **Eloquent** models handle relations, and **API Resources** send clean props to React through **Inertia** for a smooth SPA experience.

---

## Features
- Registration & Login (Breeze)
- Projects CRUD with sorting, filtering, pagination
- Tasks CRUD with sorting, filtering, pagination
- Create tasks inside a project or view all tasks
- Assign users to tasks; **My Tasks** view
- Dashboard with overview metrics

---

## Tech Stack
- **Backend:** Laravel 11 (PHP 8.x), Eloquent ORM, Form Requests (validation), API Resources (data shaping), Laravel Breeze (auth)  
- **SPA Glue:** Inertia.js (Laravel ↔ React without a separate REST layer)  
- **Frontend:** React 18, Vite, Tailwind CSS, reusable tables/forms (optional table virtualization for very large lists)  
- **Database:** SQLite (local) or MySQL/PostgreSQL (prod) with FKs, indexes, server-side pagination  
- **Dev Tooling:** Node 18+, npm, seeders/factories for realistic demo data  
- **(Optional) Testing:** PHPUnit/Pest (unit/integration), Dusk/Playwright (E2E)

---

## Run Locally

### Prerequisites
- PHP 8.1+ (8.3 recommended) & **Composer**  
- Node 18+ & **npm**  
- SQLite (quick start) or MySQL/PostgreSQL

### Setup
```bash
# 1) Clone and enter the project
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# 2) Environment
cp .env.example .env

# Quick start with SQLite (recommended for local):
touch database/database.sqlite
# Then set in .env:
#   DB_CONNECTION=sqlite
#   (Comment out other DB_* lines)

# 3) Dependencies
composer install
npm install

# 4) App key
php artisan key:generate --ansi

# 5) Database
php artisan migrate --seed

# Start the app (two terminals)
# Terminal A – Vite dev server
npm run dev

# Terminal B – Laravel app
php artisan serve


Open: http://127.0.0.1:8000

You can register a new user, or check database/seeders/DatabaseSeeder.php for any seeded credentials.

```
