# UI Mockups and Storyboard

## Main Screens
1. **Home Screen / Event List**
   - Displays all available events with a “Join Waiting List” button.  
   *(Covers US 01.01.01, US 01.01.03)*

2. **Event Details Screen**
   - Shows description, dates, location, poster, and registration status.  
   *(Covers US 01.06.01, US 02.01.01)*

3. **Organizer Dashboard**
   - Shows created events, entrants list, and “Run Lottery” option.  
   *(Covers US 02.02.01, US 02.05.02)*

4. **Admin Dashboard**
   - Manage users, events, and images.  
   *(Covers US 03.01.01–US 03.06.01)*

---

## Storyboard Sequence
```mermaid
flowchart TD
A[Home Screen] -->|Tap Event| B[Event Details]
B -->|Join Waiting List| C[Success Dialog]
C -->|Lottery Drawn| D[Notification Screen]
D -->|Organizer View| E[Lottery Results Page]
E -->|Export CSV| F[Final List Screen]
