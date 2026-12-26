<div align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Django-5.2-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />

  <h1>🎫 Book My Ticket</h1>
  <p><strong>Train, bus and flight booking in one place.</strong></p>
</div>

---

## 📖 Overview

**Book My Ticket** is a multi-transport ticket booking web application built with Django. Users can search journeys by source and destination, book train, bus or flight tickets, and manage all their bookings from a single page. Administrators add and update tickets through the Django admin panel.

---

## ✨ Features

- 🔐 User registration, login and logout
- 🔍 Search trains, buses and flights by source and destination
- 🎟️ Book a ticket (login required)
- 📋 "My Tickets" page listing your bookings
- ✅ Booking status changes to *Confirmed* 24 hours after booking
- ❌ Cancel a booking before its arrival time
- 🛠️ Django admin panel to add and manage tickets

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 5.2 |
| Database | SQLite |
| Frontend | Django templates, Tailwind CSS 4 (django-tailwind), Alpine.js, Lucide icons |

---

## 🧠 How It Works

1. **Add:** An admin adds train, bus and flight tickets.
2. **Search:** A user picks a transport type and searches by source and destination.
3. **Book:** After logging in, the user books a ticket.
4. **Track:** The booking appears under My Tickets and shows as confirmed after 24 hours.
5. **Cancel:** The user can cancel it before the arrival time.

---

## 📂 Project Structure

```
ticket_booking/
├── manage.py
├── requirements.txt
├── Procfile
├── ticket_booking/    # settings, main URLs, home and auth views
├── booking/           # train tickets
├── booking_bus/       # bus tickets
├── booking_plane/     # flight tickets
├── mytickets/         # user bookings and cancellation
├── templates/         # shared and authentication pages
├── static/            # icons and styles
└── theme/             # Tailwind CSS setup
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or later
- Git
- Node.js and npm (only if you want to change the styles)

### Installation

```bash
git clone https://github.com/madhurja6/Ticket-Booking-Platform.git
cd Ticket-Booking-Platform/ticket_booking

python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux

pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.

### Adding Tickets

Log in at http://127.0.0.1:8000/admin/ with your superuser account and add train, bus or flight tickets.

### Editing Styles (optional)

Set `NPM_BIN_PATH` in `ticket_booking/settings.py` to the path of npm on your computer, then run:

```bash
python manage.py tailwind install
python manage.py tailwind start
```

---

## 🔗 Main Routes

| URL | Page |
|---|---|
| `/` | Home |
| `/register/`, `/login/` | Account |
| `/booking/` | Trains |
| `/busbooking/` | Buses |
| `/planebooking/` | Flights |
| `/mytickets/my_tickets/` | My bookings |
| `/admin/` | Admin panel |

---

## ⚠️ Current Limitations

- There is no real payment processing. A payment page exists at `/payment/` but is not part of the booking flow.
- Booking a ticket does not reduce the available seat count.
- A user can book each listed journey only once.
- The settings are for development (`DEBUG = True`, secret key in the source).

---

## 🔮 Future Improvements

- Integrate a payment gateway
- Track seat availability
- Move secrets to environment variables
- Add automated tests

---

## 🤝 Contributing

1. Fork the project
2. Create a branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push the branch (`git push origin feature/your-feature`)
5. Open a pull request

---

<div align="center">
  <p>Built with ❤️ by <a href="https://github.com/madhurja6">Madhurja Adak</a></p>
</div>
