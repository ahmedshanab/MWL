# 🎓 MWL — E-Learning Platform Admin Panel

An admin panel for an online learning platform, built with **Laravel 5.8** and the **Argon** dashboard theme. Content is organized as **Tracks → Courses → Videos**, with a data model ready for quizzes and student enrollment.

## ✨ Features

- Admin-only area protected by `auth` + a custom `admin` middleware
- Manage **tracks** (learning paths), **courses** and **course videos** (full CRUD)
- Manage **admins** and **users**
- Profile and password update for the logged-in admin
- Polymorphic **photos** relation, so courses and other models can share one images table
- Database schema for **quizzes and questions**, plus pivot tables for users ↔ tracks, users ↔ courses and quiz results

## 🧱 Data Model

```
Track 1──* Course 1──* Video
             │
             ├──* Quiz 1──* Question
             └──1 Photo (polymorphic)

User *──* Track      User *──* Course      User *──* Quiz
```

## 🛠 Tech Stack

| Layer | Tools |
|---|---|
| Backend | PHP, Laravel 5.8, Eloquent (incl. polymorphic relations), Middleware |
| Frontend | Blade, Argon Dashboard (Bootstrap 4) |
| Database | MySQL |

## 🚀 Getting Started

```bash
git clone https://github.com/ahmedshanab/MWL.git
cd MWL
composer install
cp .env.example .env
php artisan key:generate
# set DB_* values in .env
php artisan migrate --seed
php artisan serve
```

Then open `/admin`. Seeded admin (local development only): `admin@argon.com` / `secret`

## 👤 Author

**Ahmed Shanab** — Laravel / Full-stack developer · [GitHub](https://github.com/ahmedshanab)
