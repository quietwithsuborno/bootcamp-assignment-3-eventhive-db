# EventHive Event Booking Database

## Project Overview
EventHive is a PostgreSQL database for an event booking platform.
Organizers publish events with a fixed number of seats and a ticket price, and users book one or more tickets per booking. A booking can later be cancelled, which gives its seats back but keeps the record in the booking history.

The project models this with three related tables and answers four practical questions for an organizer: the full booking history, which events have never been booked, which upcoming tech events still have seats, and how many tickets and how much revenue each popular event has produced.

---

## Design Considerations
- The database has three tables: `users`, `events` and `bookings`.
- A user can book the same event more than once, so `bookings` has no unique rule on the (event, user) pair.
- Roles and booking statuses use CHECK constraints instead of ENUM types, so the allowed values are easy to change later.
- A booking stores its own `total_price`, calculated from the ticket price at the time of booking. A later price change does not change old bookings, and revenue is always calculated from these stored totals.
- Cancelled bookings are kept (status `cancelled`) instead of being deleted, so the history stays complete. Sales and revenue count confirmed bookings only.
- The number of available seats always stays between zero and the event's capacity.
- Event start times use `TIMESTAMPTZ`, so a time such as 09:00 in Dhaka (UTC+06:00) is compared correctly whatever the server's time zone is.
- Money uses `NUMERIC(10,2)`, which stores exact amounts with two decimal places.
- Foreign keys use `ON DELETE RESTRICT`, so an event or user that already has bookings cannot be deleted and the history cannot be lost by accident.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically, and a trigger refreshes `updated_at` whenever a row changes.
- Rules that depend on other rows (reducing seats when a booking is confirmed, returning seats on cancellation, rejecting a booking when seats run out, and stopping organizers from booking their own events) are handled inside a transaction by the booking logic, and are shown as business rules on the ERD.

---

## Database Tables

### Users Table
Stores every account. Both attendees and organizers can book tickets.

Attributes:
- id (Primary Key, auto-generated)
- name (required)
- email (Unique, required)
- password (required, hashed)
- role (attendee or organizer, default attendee)
- created_at, updated_at

---

### Events Table
Stores the events that organizers run.

Attributes:
- id (Primary Key, auto-generated)
- title (required, not unique because two events can share a title)
- description (required)
- category (required)
- date (required, start date and time with time zone)
- location (required)
- total_seats (greater than 0)
- available_seats (between 0 and total_seats; starts equal to total_seats)
- price (0 or more, two decimal places)
- organizer_id (Foreign Key referencing Users)
- created_at, updated_at

---

### Bookings Table
Stores every ticket booking. It links users and events.

Attributes:
- id (Primary Key, auto-generated)
- event_id (Foreign Key referencing Events)
- attendee_id (Foreign Key referencing Users)
- tickets_booked (at least 1)
- total_price (0 or more, fixed at booking time: tickets × price at that moment)
- status (confirmed or cancelled, default confirmed)
- created_at, updated_at

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events (organizes) | 1:N | N:1 | An organizer can run zero or more events. Each event has exactly one organizer. |
| User → Bookings (makes) | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings (receives) | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for one event. |
| Users ↔ Events (attends) | M:N | M:N | A user can attend many events and an event can have many attendees. The bookings table sits in the middle and holds the extra data: tickets, total price and status. |

The organizer relationship (`events.organizer_id`) is separate from attendance (`bookings.attendee_id`), even though both point to the users table.

---

## ERD
[EventHive ERD on drawSQL](https://drawsql.app/teams/maksuda-akter/diagrams/erd-png)

![EventHive ERD](erd.webp)

---

## queries.sql Explanation

All four queries are written in the queries.sql file, in order, and each one is labelled with a comment. The full table definitions are in schema.sql.

---

### Query 1: INNER JOIN
Requirement:  
Show every booking with the attendee's name, the event's ID and title, the ticket quantity, the original booking total and the status, ordered by booking ID.

Explanation:  
The bookings table is joined to users through attendee_id and to events through event_id, both with INNER JOIN.  
Every booking has a valid user and a valid event because of the foreign keys, so no booking is lost.  
There is no status filter, so cancelled bookings appear too.  
total_price comes from the bookings table, so it shows the original amount even if the event's price changed later.

---

### Query 2: NOT EXISTS
Requirement:  
Find events that have never received a booking.

Explanation:  
For each event, the inner SELECT looks for any row in bookings that points to it.  
NOT EXISTS keeps the event only when that search finds nothing.  
The inner query does not check the status, because an event whose only booking was cancelled still has booking history and must not be listed.

---

### Query 3: WHERE
Requirement:  
List tech events that still have at least one seat and start on or after 1 February 2027 at 09:00 Dhaka time.

Explanation:  
Three conditions are joined with AND: the category is tech, available_seats is above zero, and the start time is on or after the cutoff.  
The cutoff is written as a TIMESTAMPTZ with the +06 offset, so it means 09:00 in Dhaka on any server, and `>=` includes an event that starts exactly at the cutoff.  
A tech event with no free seats is filtered out.  
The result is sorted by start time, then by event ID.

---

### Query 4: GROUP BY and HAVING
Requirement:  
For events with more than two confirmed bookings, show the number of confirmed bookings, the tickets sold and the revenue.

Explanation:  
WHERE removes cancelled bookings before the grouping happens, because WHERE filters rows.  
GROUP BY event ID makes one group per event, which keeps two events with the same title separate.  
COUNT gives the confirmed bookings, and SUM adds the tickets and the stored booking totals.  
HAVING then removes groups with two or fewer confirmed bookings, because HAVING filters groups after COUNT and SUM are calculated.  
The result is sorted by revenue (highest first), then by event ID.

---

## Key Features
- Three-table design with primary keys, foreign keys, CHECK, UNIQUE, NOT NULL and DEFAULT constraints
- Price snapshot stored at booking time, so revenue is never rewritten by later price changes
- Cancelled bookings kept as history but excluded from sales and revenue
- Time-zone-safe date filtering with TIMESTAMPTZ
- Automatic `updated_at` refresh with a trigger
- Use of INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT and SUM
- Queries tested in PostgreSQL against the sample dataset (5 users, 7 events, 15 bookings) and against changed data

---

## Viva Video
[EventHive viva video](https://drive.google.com/drive/folders/1I1l5w34h3ijz59n7-HMkf7UPwthmLrUt?usp=sharing)

---

## Conclusion
EventHive shows how an event booking system can be modelled with three related tables, with the bookings table turning the many-to-many attendance relationship into two one-to-many relationships. Storing the price at booking time and keeping cancelled bookings make the reports accurate, and the four queries show joins, existence checks, filtering and grouped reports working together.
