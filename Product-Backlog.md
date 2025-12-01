# Product Backlog

## Overview
The following user stories are derived from the initial project description. Each story is numbered for easy reference and categorized by role.

---

## Entrant Stories

| ID | User Story | Story Points | Risk | Estimated Finish | Acceptance Criteria | Done? | Assignees |
|----|-------------|--------------|-------|------------------|-----------------------------------------|--------------|--------|
| US 01.01.01 | As an entrant, I want to join the waiting list for a specific event. | 5 | Low | Due by Nov 7th | User is able to click "join waitlist" and is enrolled in waitlist List | Done |
| US 01.01.02 | As an entrant, I want to leave the waiting list for a specific event. | 3 | Low | Due by Nov 7th | User is able to click "Leave waitlist" if he had joined the event previously | Done |
| US 01.01.03 | As an entrant, I want to see a list of events I can join. | 3 | Low | Due by Nov 7th | User is able to scroll through a list of events on "Browse Events" via bottom NavBar | Done |
| US 01.01.04 | As an entrant, I want to filter events based on my interests and availability. | 5 | Medium | Due by Dec 1st ||| Kieran |
| US 01.02.01 | As an entrant, I want to provide my personal information. | 3 | Medium | Due by Nov 7th | User is able to click Sign Up on the login page and inputs their personal information tied to their account | Done |
| US 01.02.02 | As an entrant, I want to update my profile information. | 3 | Low | Due by Nov 7th | User is able to click an "Edit" button which will allow them to update their information including Full Name, Username, Email. Will fully update information on firebase | Done |
| US 01.02.03 | As an entrant, I want a history of past event registrations. | 5 | Medium | Due by Dec 1st ||| Kieran |
| US 01.02.04 | As an entrant, I want to delete my profile. | 3 | Medium | Due by Nov 7th | User is able to delete their profile which cannot be used to log in anymore, and they will be removed from any event list (waiting list, attendee list, declined list) | Done |
| US 01.04.01 | As an entrant, I want to receive notifications when I am chosen. | 5 | Medium | Due by Nov 7th| User is pinged a notification when chosen which they can look directly at if they navigate to the notifications page via bottom NavBar | Done |
| US 01.04.02 | As an entrant, I want to receive notifications when I am not chosen. | 3 | Low | Due by Dec 1st ||| Iteqaan |
| US 01.04.03 | As an entrant, I want to opt out of receiving notifications. | 3 | Medium | Due by Nov 7th | User has a toggle for receiving notifications which when turned off, doesn't ping the user any notifications. Previous notifications are still accessible by the user considering their toggle was turned on | Done |
| US 01.05.01 | As an entrant, I want another chance if someone declines. | 5 | Medium | Due by Dec 1st ||| Iteqaan |
| US 01.05.02 | As an entrant, I want to accept the invitation when chosen. | 3 | Low | Due by Nov 7th | User has the option of accepting an invitation either in their profile page or their notifications page by clicking the button "Accept" | Done |
| US 01.05.03 | As an entrant, I want to decline the invitation when chosen. | 3 | Low | Due by Nov 7th | User has the option of declining an invitation either in their profile page or their notifications page by clicking the button "Decline" | Done |
| US 01.05.04 | As an entrant, I want to see how many entrants are on a waiting list. | 3 | Low | Due by Dec 1st ||| Kieran |
| US 01.05.05 | As an entrant, I want to view lottery criteria and fairness guidelines. | 5 | Medium | Due by Dec 1st ||| Kieran |
| US 01.06.01 | As an entrant, I want to view event details via QR code. | 5 | Medium | Due by Dec 1st ||| Andy |
| US 01.06.02 | As an entrant, I want to sign up for events directly from event details. | 5 | Low | Due by Nov 7th | User is able to navigate to an events details by clicking "View Event" on an event from their scrollable list of events in the "Browse Events" section of the bottom NavBar | Done |
| US 01.07.01 | As an entrant, I want to be identified by my device (no login). | 8 | High | Due by Dec 1st ||| Iteqaan |

---

## Organizer Stories

| ID | User Story | Story Points | Risk | Estimated Finish | Acceptance Criteria | Done? | Assignees |
|----|-------------|--------------|-------|------------------|-----------------------------------------|------|--------|
| US 02.01.01 | As an organizer, I want to create new events and generate QR codes. | 8 | High | Due by Nov 7th | Organizer can create event by navigating to "Create Event" via bottom NavBar. By clicking "Finish", a new event will be generated and available for users to join its waitlist | Done |
| US 02.01.04 | As an organizer, I want to set registration periods. | 5 | High | Due by Nov 7th | Organizer is able to set registration periods | Done |
| US 02.02.01 | As an organizer, I want to view the list of entrants for my events. | 5 | Medium | Due by Nov 7th | Organizer clicks on event they created, clicks more details, and is able to see list of all entrants for that specific event | Done |
| US 02.02.02 | As an organizer, I want to view entrant locations on a map. | 8 | Low | Due by Dec 1st ||| Norman |
| US 02.02.03 | As an organizer, I want to enable/disable geolocation requirements. | 5 | Low | Due by Dec 1st ||| Norman |
| US 02.03.01 | As an organizer, I want to limit the number of entrants. | 5 | Medium | Due by Nov 7th | When creating an event, the organizer can toggle a field "Limit Entrants", and they are able to type on a EditText which will allow them to input the max number of entrants | Done |
| US 02.04.01 | As an organizer, I want to upload event posters. | 5 | Medium | Due by Dec 1st | Organizer is able to upload a poster when creating an event. The poster is stored in Firebase Storage, the event’s Firestore document saves a valid posterUrl, and the poster appears in the event list and event details. A placeholder image is shown if no poster is uploaded. | Done |
| US 02.04.02 | As an organizer, I want to update event posters. | 3 | Low | Due by Dec 1st | Organizer is able to change an existing event’s poster from the Event Details page. Selecting a new image updates the poster in Firebase Storage and refreshes the posterUrl in Firestore. The new poster appears immediately in all event views, and admins can also delete the poster. | Done |
| US 02.05.01 | As an organizer, I want to send notifications to chosen entrants. | 5 | Medium | Due by Nov 7th | Organizer can navigate to send notifications to entrants by clicking on a specific event they had created, and then clicking 'Additional Actions', and is able to send notifications to 'Invited Entrants' | Done |
| US 02.05.02 | As an organizer, I want to sample a specific number of attendees. | 8 | Low | Due by Nov 7th | Organizer also has the option to limit the number of attendees when creating an event, and when they click "Draw Attendees", only that number of attendees will be sampled | Done |
| US 02.05.03 | As an organizer, I want to draw a replacement applicant if one cancels. | 5 | Low | Due by Dec 1st ||| Iteqaan |
| US 02.06.01 | As an organizer, I want to view a list of chosen entrants. | 5 | Low | Due by Nov 7th | Organizer is able to view list of chosen entrants by viewing an event they created, and then clicking 'Additional Actions' and 'View Invited Entrants' | Done |
| US 02.06.02 | As an organizer, I want to view cancelled entrants. | 3 | Medium | Due by Nov 7th | Organizer is able to view list of cancelled entrants by viewing an event they created, and then clicking 'Additional Actions' and 'View Declined Entrants' | Done |
| US 02.06.03 | As an organizer, I want to view the final list of enrolled entrants. | 5 | Low | Due by Nov 7th |  Organizer is able to view list of enrolled entrants by viewing an event they created, and then clicking 'Additional Actions' and 'View  Attendees' | Done |
| US 02.06.04 | As an organizer, I want to cancel entrants who did not sign up. | 3 | Low | Due by Dec 1st ||| Kieran |
| US 02.06.05 | As an organizer, I want to export a CSV list of enrolled entrants. | 5 | High | Due by Dec 1st ||| Kieran |
| US 02.07.01 | As an organizer, I want to send notifications to all entrants. | 5 | Medium | Due by Nov 7th | Organizer is able to send notification to all entrants by viewing an event they created, and then clicking 'Additional Actions' and they have the option to send notifications to 'Declined Entrants', 'Waiting List', 'Invited Entrants' and 'Attendees' | Done |
| US 02.07.02 | As an organizer, I want to send notifications to selected entrants. | 5 | Medium | Due by Nov 7th | Organizer is able to send notification to all entrants by viewing an event they created, and then clicking 'Additional Actions' and they have the option to send notifications to 'Invited Entrants' | Done |
| US 02.07.03 | As an organizer, I want to send notifications to cancelled entrants. | 3 | High | Due by Nov 7th | Organizer is able to send notification to all entrants by viewing an event they created, and then clicking 'Additional Actions' and they have the option to send notifications to 'Declined Entrants' | Done |

---

## Admin Stories

| ID | User Story | Story Points | Risk | Estimated Finish | Acceptance Criteria | Done? | Assignees | 
|----|-------------|--------------|-------|----------|------------------|--------|---------|
| US 03.01.01 | As an administrator, I want to remove events. | 5 | High | Due by Dec 1st ||| Nathan |
| US 03.02.01 | As an administrator, I want to remove user profiles. | 5 | Medium | Due by Dec 1st ||| Nathan |
| US 03.03.01 | As an administrator, I want to remove images. | 3 | Low | Due by Dec 1st |
| US 03.04.01 | As an administrator, I want to browse events. | 3 | High | Due by Dec 1st ||| Nathan |
| US 03.05.01 | As an administrator, I want to browse profiles. | 3 | High | Due by Dec 1st ||| Nathan |
| US 03.06.01 | As an administrator, I want to browse uploaded images. | 3 | Medium | Due by Dec 1st |
| US 03.07.01 | As an administrator, I want to remove organizers that violate policy. | 5 | High | Due by Dec 1st ||| Nathan |
| US 03.08.01 | As an administrator, I want to review logs of all notifications sent. | 8 | Medium | Due by Dec 1st ||| Iteqaan |

---

### Story Point Scale
| Points | Effort Level |
|---------|---------------|
| 1–3 | Small (quick) |
| 5 | Medium (requires 1–2 days) |
| 8–13 | Large (multi-step or dependent) |

---

### Risk Levels
- **Low:** Straightforward functionality (list display, profile creation)
- **Medium:** Requires database or network calls (Firebase integration)
- **High:** Requires coordination, randomness, or admin logic (Lottery draw, QR integration)

---
