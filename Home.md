# Event Lottery System

## Overview
The **Event Lottery System Application** is a simple, attractive, and easy-to-use Android app that ensures **fair and accessible event registration** at community centres. Instead of a first-come, first-served model, users enter a **lottery-based waiting list**. This allows individuals who may have time, accessibility, or work constraints to register without time pressure.

### Core Goals
- Ensure fairness and accessibility in event sign-ups.
- Support multiple user roles: entrants, organizers, and administrators.
- Enable event organizers to manage and monitor events effectively.
- Provide real-time updates through Firebase integration.

---

## Features
- **Pooling System:** Organizers draw participants randomly from a waiting list.
- **QR Code Scanning:** Entrants can scan QR codes to view and register for events.
- **Firebase Integration:** Real-time database for events and users.
- **Multi-User Roles:** Entrant, Organizer, and Administrator.
- **Image Uploads:** Organizers can upload and update event posters.
- **Geolocation Verification (Optional):** Verify location data of entrants for fairness.

---

## Scenario Example
**Entrant Example:**
> I want to sign my partner up for swimming lessons. I scan the event QR code, see that registration closes in 2 days, and join the waiting list. The lottery runs — I’m not selected, and I’m notified through the app.

**Organizer Example:**
> I create a dance class event with dates, capacity, and registration period. A QR code is automatically generated for the event, which people can scan to register. I can later draw participants fairly using the app’s built-in lottery system.

---

## Actors
| Actor | Description |
|--------|--------------|
| **Entrant** | Person who signs up or joins an event’s waiting list. |
| **Organizer** | Creates and manages events, draws winners, sends notifications. |
| **Administrator** | Manages system integrity — can remove users, events, and images. |

---

## Glossary
| Term | Definition |
|------|-------------|
| **QR Code** | Scannable promotional code linked to an event. |
| **Entrant** | A person expressing interest by joining a waiting list. |
| **Waiting List** | Record of all entrants interested in an event. |
| **Choosing** | Randomly selecting entrants for participation. |
| **Profile** | Screen containing entrant’s personal info. |

---

## Related Wiki Pages
- [Product Backlog](Product-Backlog)
- [UI and Storyboard](UI-and-Storyboard)
- [Object-Oriented Analysis](Object-Oriented-Analysis)
- [GitHub Collaboration](GitHub-Collaboration)
