# Food Donor

**Status:** Completed  
**Project Type:** Full-stack Flask web application  
**Live Demo:** Coming soon / Add your deployed link here

Food Donor is a community food donation platform where users can donate extra food, browse food donated by other users, accept available donations, and track their own donation activity. The admin side allows platform management, including viewing registered users, food donations, received food records, and removing users when needed.

## What It Does

- Users can register and login securely.
- Users can post food donations with item name, quantity, contact number, and pickup location.
- Users can browse available food donated by other users, similar to a local marketplace.
- Users can accept food donations they need.
- Users can view their own donated food and received food history.
- Admin can view all users, donations, received food details, and remove users.

## Technologies Used

- Python
- Flask
- Flask-Login
- Flask-SQLAlchemy
- SQLite
- HTML
- CSS
- Jinja2 Templates

## Working Flow

### 1. Home Page

The home page introduces the Food Donor platform with a clean donation-focused design and clear calls to action.

```text
Home -> Register/Login -> Start donating or browsing available food
```

### 2. User Registration and Login

New users can create an account and then login using their username or email.

```text
Register -> Login -> User Dashboard
```

### 3. User Dashboard

After login, users can:

- Browse food donated by others
- Donate food
- View their own donations
- View food they received

```text
Dashboard -> Browse Food -> Accept Donation
Dashboard -> Donate Food -> My Donations
```

### 4. Donate Food

Users can list food for pickup by entering:

- Donor name
- Contact number
- Food item
- Quantity
- Pickup location

```text
Donate Food -> Submit Donation -> Donation appears for other users
```

### 5. Admin Panel

Admin can login and manage the platform.

```text
Admin Login -> Admin Dashboard -> Manage Users / View Donations / View Received Food
```

Default admin account:

```text
username: admin
password: admin123
```

For real deployment, change these values using environment variables. See `.env.example`.

## Portfolio Summary

**Project Name:** Food Donor  
**Description:** A food donation web platform that connects donors with people who need food through a simple marketplace-style flow.  
**Technologies:** Python, Flask, SQLite, SQLAlchemy, Flask-Login, HTML, CSS, Jinja2  
**Status:** Completed  
**Live Demo:** Add deployed URL here  
**GitHub Repository:** Add GitHub repository URL here

## Run Locally

```cmd
cd FoodDonation-main
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
python run_app.py
```

Open:

```text
http://127.0.0.1:5000/
```

## Environment Variables

Optional environment variables:

```text
SECRET_KEY=replace-with-a-random-secret-key
ADMIN_USERNAME=admin
ADMIN_EMAIL=admin@fooddonor.local
ADMIN_PASSWORD=admin123
```

## Project Structure

```text
app.py                 Flask app, routes, database models, auth, admin logic
run_app.py             Local development launcher
templates/             HTML templates
static/app.css         Main stylesheet
static/images/         Project images and logo
static/uploads/        Runtime upload folder, kept empty in Git
static/profile_pics/   Runtime profile picture folder, kept empty in Git
instance/              Runtime SQLite database folder, kept empty in Git
requirements.txt       Python dependencies
```

Local database files, uploaded user files, virtual environments, and cache files are ignored by Git.
