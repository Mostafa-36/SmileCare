### Project Overview

A small dental clinic, **“SmileCare”**, wants a simple internal system (web app on 1–2 PCs) to manage patients, dentists, appointments, visits, and basic payments. The system is only for clinic staff; patients do not use it directly.

### Goals

- Manage patient records.
- Schedule and manage dental appointments.
- Record visit details and treatments performed.
- Track payment status per visit in a simple way.

### In Scope

- Patient Management.
- Appointment Management.
- Dentist Management.
- Visit and Treatment Records.
- Basic Payment Tracking for each visit.
- Simple in-system reminders/notifications for appointments.

### Out of Scope

- Online booking by patients.
- Integration with insurance systems or online payment gateways.
- Detailed financial/accounting reports.
- Mobile application.

### Users and Roles

- **Receptionist:**
  - Registers patients.
  - Creates, edits, cancels appointments.
- **Dentist:**
  - Views own appointments.
  - Records visit details and treatments.
- _Note: In the future, an Admin role may be added, but for now, these two are enough._

### Functional Requirements

#### Patient Management

- Each patient has:
  - Full name.
  - Main phone number.
  - Date of birth (optional).
  - General notes (e.g., drug allergies).
- A patient can have multiple visits over time.
- Each patient has a **“treatment history”** showing:
  - All past visits.
  - Treatments performed in each visit.
  - Which dentist treated the patient in each visit.

#### Dentist Management

- The clinic has a small, fixed number of dentists (currently 2).
- Each dentist has:
  - Name.
  - Specialty (e.g., general, orthodontics).
  - Working hours/availability periods (e.g., 10:00–16:00).
- The system must respect dentist availability when booking appointments.

#### Appointment Management

- **Receptionist can:**
  - Create a new appointment for a patient with a dentist at a specific date and time.
  - Modify an appointment (time/doctor/notes).
  - Cancel an appointment.
- **Validation Checks:** When creating an appointment, the system must check:
  - The dentist is working at that time.
  - No other appointment exists for the same dentist at that slot.
- **Appointment Details:**
  - Patient.
  - Dentist.
  - Date and start time (default duration, e.g., 30 minutes).
  - Appointment type (initial checkup, follow-up, filling, cleaning, etc.).
  - Status: `Scheduled`, `Completed`, `Cancelled`, `No-show`.
- Staff should be able to view a daily schedule of appointments per dentist.

#### Visits and Treatments

- When the patient actually comes, a **“Visit”** is recorded and linked to the appointment.
- **Each visit includes:**
  - Treating dentist.
  - Notes about the main complaint.
  - One or more treatments performed.
- **Treatment Types:**
  - General examination.
  - Cleaning.
  - Filling.
  - Extraction.
  - Other procedures that the dentist can add to a simple list.

#### Payments

- For each visit, the system stores basic payment info:
  - Total amount.
  - Payment status: `Paid`, `Unpaid`, `Partially Paid`.
  - Payment method: `Cash` or `Card` (no deep accounting details).

#### Notifications / Reminders

- The system should show internal reminders before an appointment (e.g., 10–15 minutes before) for the receptionist.
- The dentist should be able to see a simple list of current and upcoming appointments.

### Non-Functional Requirements

- Used from 1–2 computers in the clinic; no need for many concurrent users.
- Very easy to use (staff are not technical).
- Acceptable response times for typical actions (view today’s schedule, save appointment, save visit).
- **Basic logging** of key actions, such as:
  - Create/edit/cancel appointment.
  - Record a new visit.
- No complex permission system is required now, but at minimum, the system must distinguish what a Receptionist and a Dentist can see/do.
