# Clinic Appointment System

A role-based appointment booking system for medical clinics, built in Python with an object-oriented design, a SQLite database and a small Flask service. Patients book and manage visits, and clinic staff manage visits and capacity. Both use the same command-line interface.

## Highlights

- **Role-based access:** patients and employees have separate permissions. Employees can act only on their own clinic, and patients only on their own appointments.
- **Appointment lifecycle:** every visit moves through `available`, `occupied` and `finished`. Booking, cancelling and rescheduling keep the clinic's capacity and availability consistent.
- **Authentication:** SHA-256 password hashing, login state tracking, and a one-time temporary-password flow that lets a user recover access and set a new password.
- **Smart clinic search:** fuzzy matching (`difflib`) combined with case-insensitive regex search, so a partial or misspelled name still finds the right clinic.
- **Audit trail:** every important action creates a timestamped notification in the database, and every login stores the time and public IP address.
- **Service integration:** clinic capacities are read from a separate Flask REST service at startup.

## Team

| Name |
|------|
| Aylin Ayati |
| Kasra Hosseini |
| Parsa Keshmiri |

## Tech Stack

| Area | Tools |
|------|-------|
| Language | Python 3 |
| Database | SQLite (`sqlite3`) |
| API | Flask, Requests |
| Security | `hashlib` (SHA-256), `secrets` |
| Text search | `difflib`, `re` |
| Design | OOP, UML (draw.io) |

## Architecture

The code is split into three layers, so business logic never writes SQL directly:

```
senario.py            Command-line interface (input loop)
     │
User.py, clinic.py,   Domain classes: User → Patient / Employee,
Appointment.py        Clinic, Appointment
     │
models.py, notif.py   Data layer: UserTable, ClinicTable,
                      AppointmentTable, LoginTable, NotificationTable
     │
database.db           SQLite

api.py                Flask service that provides clinic capacities
```

### Design decisions

- **Inheritance for roles:** `Patient` and `Employee` extend a shared `User` class, which holds login, logout and profile updates. Each role adds only its own actions.
- **Table classes:** each table has its own class that owns its schema and queries. This keeps SQL out of the domain classes.
- **Parameterized queries:** all user input reaches SQLite through placeholders, which prevents SQL injection.
- **Constraints in the schema:** `CHECK` constraints on roles and appointment status, `UNIQUE` emails and foreign keys keep invalid data out of the database.
- **Ownership checks:** an appointment is validated against the user before it can be cancelled or rescheduled.

## What the System Can Do

**Patients:** register, log in (normal or temporary password), search clinics by name, book a visit, cancel a visit, reschedule a visit, view upcoming visits and view visit history.

**Employees:** view all visits of their clinic, cancel a patient's visit, mark a visit as finished and change the clinic's capacity.

## Class Diagram

The full UML design is in [`uml.svg`](uml.svg).

## Project Structure

| File | Responsibility |
|------|----------------|
| `senario.py` | Command-line interface and clinic setup |
| `api.py` | Flask service for clinic capacities |
| `models.py` | Database tables and queries |
| `User.py` | `User`, `Patient`, `Employee` |
| `clinic.py` | `Clinic` |
| `Appointment.py` | `Appointment` |
| `notif.py` | Notification system |
| `function.py` | Temporary-password generator and clinic search |

## Quick Start

```bash
pip install flask requests geocoder
python api.py        # terminal 1
python senario.py    # terminal 2
```

## Possible Improvements

- Replace SHA-256 with a salted hash such as bcrypt or Argon2
- Add automated tests for the booking and rescheduling logic
- Replace the command-line interface with a web front end on top of the Flask service
- Add time-slot management so employees can publish available slots
