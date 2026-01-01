SPM Django Project

A Django-based web application for managing the SPM system. This project includes all backend functionalities, user authentication, and admin management.

Features

User authentication and authorization

Admin dashboard for managing data

Secure data management

RESTful APIs (if implemented)

Easy to set up locally

Tech Stack

Backend: Django, Django REST Framework (if applicable)

Database: SQLite / PostgreSQL (depending on project settings)

Python Version: 3.9+

Frontend: HTML, CSS, Bootstrap (or React if used)

Installation

Clone the repository

git clone <repo-url>
cd spm-main


Create and activate virtual environment

python3 -m venv venv
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows


Install dependencies

pip install -r requirements.txt


Apply migrations

python manage.py migrate

Create Superuser (Admin Account)

To access the Django admin panel, you need a superuser:

python manage.py createsuperuser


You will be prompted for:

Username: <your_username>
Email address: <your_email>
Password: <your_password>
Password (again):


Use these credentials to log in to the admin panel.

Run Server
python manage.py runserver


Access the application locally at:

http://127.0.0.1:8000/


Admin panel:

http://127.0.0.1:8000/admin/

Usage

Login using the superuser credentials to manage data.

Use the web interface to navigate different functionalities.

Add users, manage records, and explore the application features.
Login Credentials

A few dummy users have already been created in the database. Information on 3 such users from 3 different user categories is shown below.

Student:
Username: 1810281
Password: 34512312Aa
Faculty:
Username: 1234
Password: 34512312Aa
Higher Management:
Username: mayabee
Password: 34512312Aa
