# Equipment Management System

A Laravel web app to track an organization's equipment: inventory, assignment to employees and offices, equipment requests and maintenance, with a role-based dashboard for administrators, technicians and employees.

> **Context:** Laravel 10 project built in 2024. The interface is in French.

## Features

- **Authentication** with Laravel Jetstream / Fortify: login, password reset, email verification, optional two-factor authentication (TOTP), session management.
- **Three roles** (`usertype`): administrator (`1`), technician (`2`) and employee (`0`); the administrator gets a statistics dashboard, technicians and employees a personal one.
- **Equipment inventory**: name, category, brand, model, serial number, purchase date, condition, photo, office; availability flag; search; list of available equipment.
- **Assignment**: assign equipment to an employee and an office.
- **Office map**: pick an office on the map to list the equipment it contains (offices = building / floor / office number).
- **Requests (besoins)**: employees request equipment; the administrator accepts or refuses.
- **Maintenance**: record corrective or preventive maintenance with cost, date, type and photo; mark as fixed.
- **Admin dashboard**: counts of equipment, requests, maintenance and users; breakdown by category and maintenance type (Chart.js); latest requests.
- **User management**: CRUD with profile photo upload and search.
- **Demo data**: factories and seeders for users, equipment, offices, requests and maintenance.

## Architecture

```mermaid
flowchart LR
    U[Browser] --> R[routes/web.php]
    R --> H[HomeController<br/>role dashboards]
    R --> E[EquipementController]
    R --> B[BesoinController]
    R --> MC[MaintenanceController]
    R --> UC[UtilisateurController]
    H & E & B & MC & UC --> DB[(MySQL)]
    E & MC & UC --> S[public storage<br/>images]
```

```mermaid
erDiagram
    USERS ||--o{ EQUIPEMENTS : "assigned"
    USERS ||--o{ BESOINS : "requests"
    USERS ||--o{ MAINTENANCES : "reports"
    EQUIPEMENTS ||--o{ BESOINS : "concerns"
    EQUIPEMENTS ||--o{ MAINTENANCES : "undergoes"
    EMPLACEMENTS ||--o{ EQUIPEMENTS : "located in"
```

## Tech stack

PHP 8.1+, Laravel 10, Jetstream 4 (Livewire 3), Fortify, Sanctum, MySQL, Blade, Tailwind CSS, Bootstrap, Chart.js, Vite.

## Run locally

```bash
composer install
npm install && npm run build
cp .env.example .env          # set DB_DATABASE, DB_USERNAME, DB_PASSWORD
php artisan key:generate
php artisan migrate --seed    # optional demo data
php artisan storage:link      # serve uploaded photos
php artisan serve             # http://127.0.0.1:8000
```

Register an account, then promote it to administrator:

```bash
php artisan tinker --execute "App\Models\User::where('email','you@example.com')->update(['usertype' => '1']);"
```

## Screenshots

| Admin dashboard | Office map | Equipment list |
| --- | --- | --- |
| _screenshot placeholder_ | _screenshot placeholder_ | _screenshot placeholder_ |

## Security notes

What the framework provides: CSRF tokens on forms, bcrypt password hashing, Eloquent parameter binding, image upload validation (type and 2 MB limit), optional 2FA.

Known weaknesses of this version (a review I did afterwards), to fix before any real deployment:

- **Missing access control**: the resource routes (`/equipement`, `/utilisateur`, `/besoin`, `/maintenance`) are not protected by `auth` middleware or role policies. Only some controller methods branch on `usertype`, so a guest or an employee can reach admin actions. Fix: `auth` middleware + gates/policies per role.
- **State changes over GET** (`/destroy`, `/accepted`, `/refused`, `/fixed`, `/valable`): these bypass CSRF protection. They should be POST/PUT/DELETE requests.
- **Privilege escalation**: the user form accepts `usertype` from the request, so whoever can reach it can create administrators.
- **Upload naming**: files are named with `time()` only, so two uploads in the same second overwrite each other. Use `store()` with generated names.
