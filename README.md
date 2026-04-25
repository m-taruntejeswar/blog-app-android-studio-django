# Lumina Blog Platform (Django)

A refined, full-stack blogging platform built with Python/Django and designed with a "Warm Organic" aesthetic.

## Features
- **Authentication**: Registration, Login, Logout, and Profile management.
- **CRUD Posts**: Create, Read, Update, and Delete stories with rich text support.
- **Rich Text**: Integrated CKEditor for beautiful story composition.
- **Comments**: Threaded conversations on every post.
- **Profile**: Custom user profiles with bios and profile pictures.
- **Search**: Built-in search functionality to find stories by keyword.
- **Responsive**: Fully responsive design using modern CSS.

## Prerequisites
- Python 3.8+
- pip (Python package manager)

## Setup Instructions

1. **Clone/Download** this project.
2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
3. **Database Migrations**:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```
4. **Create Admin User** (for the dashboard):
   ```bash
   python manage.py createsuperuser
   ```
5. **Run the Server**:
   ```bash
   python manage.py runserver
   ```
6. **Access the App**:
   Open your browser and go to `http://127.0.0.1:8000`.
   Go to `http://127.0.0.1:8000/admin` to manage content via the Django Admin panel.

## Architecture
- **Framework**: Django 5.0
- **Database**: SQLite (default)
- **Styling**: Modern CSS with Tailwind (via CDN in templates)
- **Rich Text**: django-ckeditor
- **Image Handling**: Pillow
