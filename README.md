# Book My Ticket

A Django web application for searching and booking **train, bus and flight** tickets from one place.

## Features

- User registration, login and logout
- Search trains, buses and flights by source and destination
- Book a ticket (login required)
- "My Tickets" page listing your bookings
- Booking status changes to *Confirmed* 24 hours after booking
- Cancel a booking before its arrival time
- Django admin panel to add and manage tickets

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 5.2 |
| Database | SQLite |
| Frontend | Django templates, Tailwind CSS 4 (django-tailwind), Alpine.js, Lucide icons |

## Project Structure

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

## Getting Started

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

## Main Routes

| URL | Page |
|---|---|
| `/` | Home |
| `/register/`, `/login/` | Account |
| `/booking/` | Trains |
| `/busbooking/` | Buses |
| `/planebooking/` | Flights |
| `/mytickets/my_tickets/` | My bookings |
| `/admin/` | Admin panel |

## Current Limitations

- There is no real payment processing. A payment page exists at `/payment/` but is not part of the booking flow.
- Booking a ticket does not reduce the available seat count.
- A user can book each listed journey only once.
- The settings are for development (`DEBUG = True`, secret key in the source).

## Future Improvements

- Integrate a payment gateway
- Track seat availability
- Move secrets to environment variables
- Add automated tests

## Author

[madhurja6](https://github.com/madhurja6)
