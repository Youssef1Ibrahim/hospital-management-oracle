# Hospital Management System (Oracle Database)

A hospital database built on Oracle Database 21c Express Edition. It handles admissions, room
assignment, appointments, treatments and billing, and it is written in plain SQL and PL/SQL:
tables and constraints, triggers, stored procedures and functions, four database users with
separate privileges, and a two-session demonstration of row locking.

## Contents

- `sql/hospital_task4.sql` — the whole project in one script, runs from top to bottom
- `screenshots/` — the output of every step, numbered in run order
- `screenshots/extra/` — the supporting captures: seed inserts, grants, compile output, and the two-session bonus

## Environment

| Item | Value |
|---|---|
| Database | Oracle Database 21c Express Edition |
| Tool | Oracle SQL Developer |
| Container | XEPDB1 |
| Users | SYS, MANAGER, USER1, USER2 |

## Database users

| User | Role |
|---|---|
| SYS | creates MANAGER and gives it the right to create users |
| MANAGER | creates USER1 and USER2 and grants their privileges |
| USER1 | owns the schema: every table, trigger, procedure and function |
| USER2 | front desk: reads data, inserts patients, updates room availability |

## Tables

| Table | Purpose |
|---|---|
| ROOMS | rooms with type, capacity and current availability |
| PATIENTS | patient record, room, admission and discharge dates, bill |
| DOCTORS | doctor record with weekly available hours |
| APPOINTMENTS | booked appointments and their status |
| TREATMENTS | treatments performed and their cost |
| WARNINGS | warnings issued to a patient |
| AUDIT_TRAIL | log of user management, admissions, discharges and status changes |

## Features

| # | Feature | Object | Section |
|---|---|---|---|
| 1 | User management audit | `log_user_ddl` (DDL trigger) | 1, 4 |
| 2 | Admission validation | `validate_room_availability` | 5 |
| 3 | Room assignment and availability update | `assign_room_on_admission` | 6 |
| 4 | Appointment scheduling | `schedule_appointment` | 7 |
| 5 | Treatment cost and bill update | `calculate_treatment_cost` | 8 |
| 6 | Discharge processing | `discharge_patient` | 9 |
| 7 | Performance report | anonymous block | 10 |
| 8 | Cancelling several appointments at once | anonymous block | 11 |
| 9 | Patient warnings and flagging | `issue_patient_warnings` | 12 |
| 10 | Doctor patient count and bill status | `get_doctor_patient_count`, `update_patient_status_by_bill` | 13 |
| — | Blocker and waiting sessions | two sessions, `v$session` | 14 |

## How to run

Every step header in the script says which user to connect as. Run the sections in order.

1. Connect as **SYS** and run section 0, then the SYS steps of section 1.
2. Connect as **MANAGER** and run the MANAGER steps of section 1.
3. Connect as **USER1** and run section 2 (the tables and the grants to USER2).
4. Run the first two steps of section 3 as **USER2** (rooms and patients, written as
   `user1.rooms` and `user1.patients`), then the rest of section 3 as **USER1**.
5. Connect as **USER1** and run sections 4 to 14. One step in section 4 runs as SYS, and
   section 14 needs a second session open as **USER2**.

## Design notes

- All tables, triggers, procedures and functions live in one schema, USER1.
- `audit_trail` is written by the triggers and by the procedures, never by hand.
- New appointment ids come from `appointments_seq`.
- A cancelled appointment keeps its row; only its status changes.
- Room availability is updated by the admission and discharge triggers and procedures, so the
  number in ROOMS always matches the patients actually in that room type.

## Author

Youssef Ibrahim
