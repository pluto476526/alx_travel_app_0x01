
# Real Estate & Booking API

This project is a **Django REST Framework (DRF)** API that allows users to manage property listings, bookings, and reviews.
It includes CRUD operations for **Listings** and **Bookings** via DRF's `ModelViewSet`.

## Features

- **User Management**
  - Custom user model with email login.
  - Distinction between hosts (listing creators) and guests.

- **Listings**
  - Create, view, update, and delete property listings.
  - Store details like title, description, location, price, and capacity.

- **Bookings**
  - Create, view, update, and delete bookings for available listings.
  - Tracks booking dates, guest count, total price, and status.

- **Reviews**
  - Leave reviews for listings with a rating and comment.

## Models

### CustomUser
- UUID primary key
- Email login
- Optional profile image
- `is_host` boolean to identify listing owners

### Listing
- UUID primary key
- Title, description, location
- Price per night, max guests
- Linked to a host

### Booking
- UUID primary key
- Linked to a listing and user
- Check-in/out dates, guest count
- Status tracking (pending, confirmed, cancelled)

### Review
- UUID primary key
- Linked to a listing and user
- Rating (1–5 stars) and optional comment

## API Endpoints

### Listings
| Method | Endpoint        | Description                |
|--------|----------------|----------------------------|
| GET    | `/listings/`   | List all listings          |
| POST   | `/listings/`   | Create a new listing       |
| GET    | `/listings/{id}/` | Retrieve listing details |
| PUT    | `/listings/{id}/` | Update listing            |
| PATCH  | `/listings/{id}/` | Partial update            |
| DELETE | `/listings/{id}/` | Delete listing            |

### Bookings
| Method | Endpoint         | Description                 |
|--------|-----------------|-----------------------------|
| GET    | `/bookings/`    | List all bookings           |
| POST   | `/bookings/`    | Create a new booking        |
| GET    | `/bookings/{id}/` | Retrieve booking details  |
| PUT    | `/bookings/{id}/` | Update booking             |
| PATCH  | `/bookings/{id}/` | Partial update             |
| DELETE | `/bookings/{id}/` | Delete booking             |

## Installation

### Prerequisites
- Python 3.10+
- Django 4.x
- Django REST Framework

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/real-estate-booking-api.git
   cd real-estate-booking-api
```
