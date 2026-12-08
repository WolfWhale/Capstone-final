# Little Lemon Restaurant API

A back-end REST API for a restaurant, built with Django and Django REST Framework as the capstone project for the Meta Back-End Developer Professional Certificate.

## Features

- **Menu API:** list, add, view, update, and delete menu items
- **Table booking API:** create and manage reservations
- **Token authentication:** only signed-in users can reach the API (Djoser + DRF tokens)
- **Unit tests** for the models and API views

## Tech stack

Python, Django, Django REST Framework, Djoser, SQLite

## Run it locally

```bash
git clone https://github.com/WolfWhale/Capstone-final.git
cd Capstone-final
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd littlelemon
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000/api/menu/ in your browser and log in at http://127.0.0.1:8000/admin/ first.

## API endpoints

| Endpoint | Methods | What it does |
| --- | --- | --- |
| `/api/menu/` | GET, POST | List or add menu items |
| `/api/menu/<id>` | GET, PUT, PATCH, DELETE | View, update, or delete one item |
| `/api/booking/tables/` | GET, POST | List or create bookings |
| `/api/booking/tables/<id>/` | GET, PUT, PATCH, DELETE | Manage one booking |
| `/api/api-token-auth/` | POST | Get a token with username and password |
| `/auth/users/` | POST | Register a user (Djoser) |

## Run the tests

```bash
cd littlelemon
python manage.py test
```
