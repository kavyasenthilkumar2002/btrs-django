# Bus Ticket Reservation System (BTRS)
A web-based Bus Ticket Reservation System developed using Django. This application allows users to search for available bus schedules, book tickets, and manage reservations. Administrators can manage buses, routes, schedules, categories, and bookings through an admin interface.

## Features
### User Features
- User Registration and Login
- Search Available Bus Trips
- View Bus Schedules
- Book Bus Tickets
- View Booking Details
- Manage User Profile
- Change Password

### Admin Features
- Manage Bus Categories
- Manage Bus Information
- Manage Locations
- Manage Schedules
- Manage Bookings
- Dashboard for Reservation Management

## Technology Stack
### Frontend
- HTML5
- CSS3
- Bootstrap 5
- JavaScript

### Backend
- Python
- Django 4.0.3

### Database
- SQLite3

## Project Structure

```
btrs_djangooo/
│
├── btrs_django/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── reservationApp/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── templates/
│
├── static/
├── media/
├── db.sqlite3
├── manage.py
└── requirements.txt
```

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd btrs_djangooo
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Apply Migrations
```bash
python manage.py migrate
```

### 6. Run the Server
```bash
python manage.py runserver
```

### 7. Open Browser
```text
http://127.0.0.1:8000/
```

## Required Packages
```txt
Django==4.0.3
Pillow
cryptography
```

## Database Models
- Category
- Location
- Bus
- Schedule
- Booking

## Future Enhancements
- Online Payment Integration
- Email Notifications
- Seat Selection System
- QR Code Ticket Generation
- Mobile Responsive Improvements
- Reporting Dashboard

## Author

**Kavya S**
MCA Graduate | Software Tester | Automation Testing Enthusiast

### Skills
- Python
- Django
- Java
- Selenium
- TestNG
- SQL
- HTML
- CSS
- Bootstrap

## License

This project is developed for educational and learning purposes.
