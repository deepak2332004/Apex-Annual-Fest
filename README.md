# Apex Annual Fest — University Fest Platform

A Django web platform for managing a university's annual fests — **Spoorti** (sports)
and **Technoagaaz** (technical) — covering event listings, team registration,
participant dashboards, and online payments.

## Features

- Separate registration flows for sports (`Spoorti`) and tech (`Technoagaaz`) events
- Team and team-member management (per-event team sizes, members)
- Participant dashboards to track registrations
- Online fee payment via **Razorpay** (order creation + payment verification signature check)
- Authentication: signup/login, password reset via email
- Admin interface (Django admin + admin-interface theme) for managing events/teams
- Maintenance-mode toggle for the site

## Tech stack

- **Backend:** Python, Django 3.2
- **Database:** MySQL (production config via `mysqlclient`; SQLite fallback for local dev)
- **Frontend:** HTML/CSS/JavaScript templates
- **Payments:** Razorpay

## Run locally

```bash
git clone https://github.com/deepak2332004/Apex-Annual-Fest.git
cd Apex-Annual-Fest
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

> Set your Razorpay keys and database credentials in `apexFest/settings.py` (use environment
> variables in production) before enabling payments.

## Project structure

```
home/         Landing page, login/signup, password reset
Spoorti/      Sports fest — events, team info, registration, dashboard, payments
Technoagaaz/  Tech fest — events, team info, registration, dashboard, payments
apexFest/     Project settings and root URLs
z_Templates/  HTML templates      z_static/  Static assets
```
