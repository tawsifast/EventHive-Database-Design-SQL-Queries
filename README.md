# EventHive — Database Design & SQL Queries (B8A3)

PostgreSQL database schema design and reporting queries for **EventHive**, an event management and ticket booking system.

## Links

- **ERD Diagram:** [View ERD](https://drive.google.com/file/d/19KToKTa0MWdpKf8aJEUrmYSzIDMD2Ldy/view?usp=sharing)
- **Viva Video:** [Watch Viva Video](https://drive.google.com/drive/folders/1F9J_NGgwhboWZNyXa99LkxdZWnFG_Bg4?usp=drive_link)

## Database Overview

The database consists of three core tables:

- **`users`**: Stores user accounts (`id`, `name`, `email`, `password`, `role`, `created_at`, `updated_at`). Roles are `attendee` (default) or `organizer`.
- **`events`**: Stores events (`id`, `title`, `description`, `category`, `date`, `location`, `total_seats`, `available_seats`, `price`, `organizer_id`, `created_at`, `updated_at`). Each event belongs to one organizer (`users.id`), with `total_seats > 0`, `0 <= available_seats <= total_seats`, and `price >= 0`.
- **`bookings`**: Stores ticket bookings (`id`, `event_id`, `attendee_id`, `tickets_booked`, `total_price`, `status`, `created_at`, `updated_at`). Each booking reserves `>= 1` ticket for an attendee at an event with status `confirmed` (default) or `cancelled`.

### Relationships

- **User organizes Events (`1:N`)**: One organizer can run zero or more events; each event has one organizer.
- **User makes Bookings (`1:N`)**: One user can make zero or more bookings; each booking belongs to one user.
- **Event receives Bookings (`1:N`)**: One event can have zero or more bookings; each booking is for one event.
- **Attendance (`M:N`)**: Modeled through `bookings` connecting `users` and `events`.

## SQL Queries (`queries.sql`)

1. **Booking History**: Returns every booking (including `cancelled`) with attendee name, event details, tickets booked, total price, and status using `INNER JOIN` across all three tables, ordered by `booking_id`.
2. **Events with No Booking History**: Uses `NOT EXISTS` to find events that have never received any booking (excluding events that only have cancelled bookings).
3. **Available Tech Events**: Uses `WHERE`, `AND`, and `ORDER BY` to list `tech` events with `available_seats > 0` starting on or after `2027-02-01 09:00:00+06`, sorted by start time then `event_id`.
4. **Ticket Sales and Revenue**: Uses `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM` to report confirmed bookings, tickets sold, and revenue for events with more than 2 confirmed bookings, ordered by highest revenue then smallest `event_id`.
