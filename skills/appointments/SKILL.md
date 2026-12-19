---
name: appointments
description: >
  This skill should be used when the user asks "what appointments do I need to book", "schedule my dentist",
  "find a time for my car service", "reschedule my appointment", "remind me what checkups are due",
  or wants personal appointments identified, fitted into their calendar and booked with their approval.
metadata:
  version: "0.1.0"
---

# Appointments

Identify appointments that are due, find times that fit the user's calendar, and prepare the booking.

## Procedure

1. **Find what is due.** Search the connected mail for reminders and recall notices (dentist, doctor, eye exam, vet, car service, inspection, license or passport renewal). Also check the calendar for the last occurrence of recurring appointments and ask the user about anything else they want to book.
2. **Read the calendar.** Using the connected calendar (Google Calendar or Outlook; if none is connected, ask the user for times that suit them), list free slots over the next 2 to 3 weeks that fit any constraints the user gives (work hours, travel time, days to avoid). Suggest 3 options per appointment.
3. **Find the booking route** for each provider: an online booking link in their emails, the provider's own website, a booking connector if one is enabled (for example Calendly links or a provider-specific connector), or a phone number.
4. **Prepare the booking:**
   - Email route: draft a request in the mail tool offering the 3 slots.
   - Online route: give the link and the preferred slots; if a browser is available and the user asks, go up to the final confirm step and stop.
   - Phone route: give the number, the slots and a short script.
5. **Get explicit approval** before sending an email, confirming a booking, or creating, moving or deleting a calendar event.
6. After a booking is confirmed, offer to add the event to the calendar (with address and any prep notes) and mark the tracker row (ID prefix APT-) "Done".

## Rescheduling and cancelling

Find the confirmation email, note the provider's cancellation policy and any fee, propose new slots, and draft the change request. Get approval before sending or changing the calendar.

## Tracker

Read and update the same **Life Admin Tracker** that the admin-sweep skill keeps (a spreadsheet artifact titled "Life Admin Tracker", or `life-admin-tracker.csv` / `.xlsx` the user keeps). Load it first if it exists, update only the rows this skill touches, and save it back to the same place. If no tracker exists, offer to run the admin sweep, or create the tracker with this skill's rows using the same columns: ID, Category, Item, Counterparty, Amount, Key date, Date type, Status, Next action, Source, Notes.

## Rules

- Do not give medical advice about which appointments are needed or how often; use the provider's own reminders and the user's wishes.
- Never enter insurance member IDs, payment details or passwords; the user enters them.
- Share only what the booking needs (name, contact, preferred times). Ask before sharing anything else.
