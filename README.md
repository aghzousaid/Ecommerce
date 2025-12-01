# 🛍️ Ecommerce (Django Project)

This repository contains a small **Ecommerce** website built around **2019** with **Django**.  
It includes a product catalog, basic cart system, user authentication, and a Bootstrap-based UI.

> ⚠️ This is a **demonstration/portfolio project**, not a production-ready Ecommerce system.

---

## ✨ Features

- Django backend with multiple apps
- Product listing with images
- Basic shopping cart functionality
- Authentication (login / logout)
- Admin dashboard for product management
- Static assets with Bootstrap 4 and custom CSS
- Dynamic content for authenticated users

---

## 🧰 Tech Stack

| Component | Technology |
|----------|------------|
| Programming Language | Python 3.8 → 3.11 |
| Framework | Django 2.2.x |
| Database | SQLite (`db.sqlite3`) |
| Frontend | Bootstrap 4 |
| Image Handling | Pillow |

> ❌ Python 3.12 is NOT supported (Django 2.2 requires `distutils`)

---

## 📁 Project Structure

```text
Ecommerce/
├── Ecommerce/         # Main project settings & URLs
├── cart/              # Cart app
├── products/          # Products app
├── static_cdn/        # Collected static files (optional)
├── static_my_project/ # Local static assets (CSS, images, JS)
├── templates/         # HTML templates
├── venv/              # Virtual environment (optional to recreate)
├── db.sqlite3         # SQLite database
└── manage.py          # Django management script


---

## 🚀 Installation & Setup

Follow the steps below to run this project on **any computer** (Mac / Windows / Linux).

### 🔹 Requirements Checklist

Before you start, make sure you have:

| Requirement | How to check | Install if missing |
|------------|--------------|------------------|
| Python 3.8 → 3.11 | `python3 --version` / `python --version` | Mac: `brew install python@3.11` • Windows: https://www.python.org |
| Git | `git --version` | https://git-scm.com/downloads |
| Pip | `pip --version` | Included with Python |
| venv module | Built-in | Nothing to install |
| Internet access | Open any website | Needed for Bootstrap CDN |

> ❌ Python 3.12 does **NOT** work (Django 2.2 requires `distutils`)

---

### 🔹 1️⃣ Install & Run — ONE COMMAND BLOCK 🧑‍💻

Copy and run these commands in your terminal:

```bash
git clone https://github.com/aghzousaid/Ecommerce.git
cd Ecommerce
python3.11 -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate
pip install "Django==2.2.*" Pillow
rm db.sqlite3 2>/dev/null || true   # Windows: del db.sqlite3
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver