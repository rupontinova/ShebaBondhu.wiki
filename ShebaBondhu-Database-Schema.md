# 📌 Database Schema

This document outlines the database schema for our project, including all core entities and their relationships.

---

## 🖼️ ERD Diagram


![Service Platform Database Schema](https://github.com/rupontinova/ShebaBondhu/blob/1e2216ca795219dde8983dd49541fb900c4c89cc/images/Schema%20Diagram/shebabondhu_schema.png?raw=true)

I updated (nov 06) the schema by removing several unnecessary tables and fixing the naming conventions based on proper singular–plural usage. The final polished version is now available in the wiki.


---

## 📚 Tables Overview

| Table | Purpose |
|-------|---------|
| `homeowner` | Stores homeowner account details |
| `worker` | Holds information of registered service workers |
| `booking` | Manages service requests and their lifecycle |
| `chat` | Messaging between homeowner and worker per booking |
| `review` | Feedback & ratings after service completion |
| `booking_history` | Audit log of booking state changes |

---

---

## 🧑‍💻 Table: homeowner

Stores account details of homeowners.

| Column | Details |
|--------|---------|
| id | PK, Auto Increment |
| full_name | Required |
| email | Unique, required |
| phone | Unique, required |
| password_hash | Required |
| address | Default service location |
| avatar_url | Profile picture |
| status | active / suspended / deleted |
| created_at | Timestamp (auto) |
| updated_at | Timestamp (auto update) |

---

## 🛠️ Table: worker

Service providers who fulfill bookings.

| Column | Details |
|--------|---------|
| id | PK, Auto Increment |
| full_name | Required |
| email | Unique, required |
| phone | Unique, required |
| password_hash | Required |
| address | Location of worker |
| service_type | plumber/electrician etc. |
| years_of_experience | Default: 0 |
| average_rating | Default: 0 |
| is_active | Worker currently available? |
| created_at | Timestamp |
| updated_at | Timestamp |

---

## 📍 Table: booking

Main service transaction details.

| Column | Details |
|--------|---------|
| id | PK, Auto Increment |
| homeowner_id | FK → homeowner.id |
| worker_id | FK → worker.id |
| service_type | Service requested |
| booking_type | single / package |
| schedule_time | When service is booked |
| location | Service address |
| status | requested → completed workflow |
| payment_amount | Service cost |
| payment_status | unpaid / paid / refunded |
| is_emergency | SOS flag |
| emergency_status | pending / active / resolved |
| created_at | Timestamp |
| updated_at | Timestamp |

---

## 💬 Table: chat

Messaging linked to a specific booking.

| Column | Details |
|--------|---------|
| id | PK |
| booking_id | FK → booking.id |
| sender_type | homeowner / worker |
| sender_id | ID of sender |
| message | Chat text |
| sent_at | Timestamp |

---

## ⭐ Table: review

Feedback after service completion.

| Column | Details |
|--------|---------|
| id | PK |
| booking_id | FK → booking.id (unique, one review per booking) |
| homeowner_id | FK → homeowner.id |
| worker_id | FK → worker.id |
| rating | 1–5 stars |
| comment | Optional text |
| created_at | Timestamp |

---

## 🧾 Table: booking_history (Audit Log)

Logs every major update in a booking lifecycle.

| Column | Details |
|--------|---------|
| id | PK |
| booking_id | FK → booking.id |
| changed_by_type | homeowner / worker / system |
| changed_by_id | Actor ID |
| old_status → new_status | Status update |
| old_payment_status → new_payment_status | Payment change |
| old_location → new_location | Address change |
| note | Optional remarks |
| changed_at | Timestamp |

---

## 🔗 Relationships Overview

| From | Relation | To |
|------|----------|---|
| homeowner.id | 1-to-many | booking.homeowner_id |
| worker.id | 1-to-many | booking.worker_id |
| booking.id | 1-to-many | chat.booking_id |
| booking.id | 1-to-one | review.booking_id |
| booking.id | 1-to-many | booking_history.booking_id |

---




