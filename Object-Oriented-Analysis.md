# Object-Oriented Analysis (CRC Cards)

## Overview
This page presents the Object-Oriented Analysis for the **Event Lottery System Application**.  
It identifies the key classes in the system, their **responsibilities**, and **collaborators**, following the CRC (Class–Responsibility–Collaborator) model.  
The purpose of this analysis is to establish a clear blueprint for the system’s structure before implementation in Android Studio and Firebase.

---

## CRC Cards Diagram

Below is the team’s CRC Diagram created in **Draw.io**, which visually summarizes the system’s main classes and their relationships.

![CRC_CARDS_PROJECT2 drawio (4)](https://github.com/user-attachments/assets/667c4694-1c46-4cbf-98aa-09d05c3fdfdd)

*(Figure 1: CRC Diagram created in Draw.io showing class relationships for the Event Lottery System.)*

---

## Summary of Core Classes

| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|--------------------|
| `User` | Represents a system user with identifying info, roles, and permissions. | `Event`, `AuthManager`, `NotificationService` |
| `Entrant` | Represents a participant registered for events; can join or leave events. | `Event`, `User`, `NotificationService` |
| `Organizer` | Creates and manages events, invitations, and entrant lists. | `Event`, `Entrant`, `NotificationService` |
| `Admin` | Oversees the platform and can remove users or events violating policies. | `User`, `Event`, `DatabaseHandler` |
| `AuthManager` | Handles authentication and manages current user sessions. | `FirebaseAuth`, `User`, `DatabaseHandler` |
| `DatabaseHandler` | Handles Firebase read/write and synchronization for users, events, and notifications. | `User`, `Event`, `NotificationService` |
| `Event` | Core domain model containing event data (title, description, dates, entrants, invitations). | `User`, `Entrant`, `Invitation`, `EventService` |
| `EventService` | Handles CRUD operations and synchronizes events with Firebase. | `DatabaseHandler`, `Event`, `User` |
| `EventEntity` | Backend data model representation of events used by the database. | `Event`, `Invitation`, `User` |
| `Invitation` | Represents an invitation sent from an organizer to an entrant. | `User`, `Event` |
| `LotteryManager` | Handles random selection of entrants for event slots and manages fairness. | `Event`, `Entrant`, `NotificationService` |
| `NotificationService` | Sends and manages notifications (event updates, selections, reminders). | `User`, `Event`, `DatabaseHandler` |
| `Notification` | Represents a message sent to users for events or system updates. | `User`, `Event` |
| `ProfileService` | Manages reading and updating user profile data from the backend. | `DatabaseHandler`, `User` |
| `SettingsManager` | Manages user preferences, such as notifications and privacy settings. | `User`, `NotificationService` |
| `QRCodeGenerator` | Generates and decodes QR codes for event registration and access. | `Event`, `User` |
| `HomeViewModel` | Stores live user and event data for the home dashboard. | `EventService`, `User` |
| `DashboardViewModel` | Manages event summary data for organizers and entrants. | `EventService`, `User` |
| `NotificationViewModel` | Manages live data for user notifications. | `NotificationService`, `User` |
| `EventActionMenuFragment` | Provides event actions such as edit, delete, and view entrants. | `EventService`, `NotificationService` |
| `EventDetailsFragment` | Displays complete event information and registration options. | `EventService`, `Entrant`, `User` |
| `ProfileFragment` | Displays and edits user profiles. | `ProfileService`, `User`, `DatabaseHandler` |
| `CreateEventFragment` | Handles event creation and submission to backend. | `EventService`, `AuthManager`, `User` |
| `MainActivity` | Core activity managing navigation and global app flow. | `AuthManager`, `FragmentManager`, `User` |
| `NotificationAdapter` | Displays and binds notifications to the user interface. | `NotificationService`, `Notification` |

---

## Design Notes
- The architecture follows the **Model–View–Controller (MVC)** pattern:
  - **Model:** `Event`, `User`, `LotteryManager`, `DatabaseHandler`
  - **View:** Android Activities/Fragments (UI)
  - **Controller:** Application logic managing Firebase updates and user interaction  
- **Firebase Firestore** is used for real-time database management and user-event synchronization.
- Each class is designed to be **modular** and **extendable**, enabling the system to support additional features in future releases.

---

## Summary
The **Draw.io CRC Diagram** and the **class table** together define the logical foundation of the system’s architecture.  
They illustrate how each component interacts and clarify how user stories will be implemented through object-oriented principles.

---

## UML Diagram

Below is the team’s UML Diagram created in **Draw.io**, which visually summarizes the system’s main classes, respective responsibilities, and their relationships.

<img src="https://github.com/user-attachments/assets/b86c0826-123c-403d-848a-729f76cfd5d9" width="1200">

*(Figure 2: UML Diagram created in Draw.io showing class relationships.)*

---

### Navigation
[← UI and Storyboard](UI-and-Storyboard) | [GitHub Collaboration →](GitHub-Collaboration)
