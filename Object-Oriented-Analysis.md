# Object-Oriented Analysis (CRC Cards)

## Overview
This page presents the Object-Oriented Analysis for the **Event Lottery System Application**.  
It identifies the key classes in the system, their **responsibilities**, and **collaborators**, following the CRC (Class–Responsibility–Collaborator) model.  
The purpose of this analysis is to establish a clear blueprint for the system’s structure before implementation in Android Studio and Firebase.

---

## CRC Cards Diagram

Below is the team’s CRC Diagram created in **Draw.io**, which visually summarizes the system’s main classes and their relationships.

![CRC_CARDS_PROJECT2 drawio (2)](https://github.com/user-attachments/assets/c131a1b4-b93c-487b-9f44-41907104831e)

![CRC_CARDS_PROJECT2 drawio (3)](https://github.com/user-attachments/assets/3a6f3d24-ae41-46df-becb-6951910d0c0b)

*(Figure 1: CRC Diagram created in Draw.io showing class relationships for the Event Lottery System.)*

---

## Summary of Core Classes

| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|--------------------|
| `User` | Stores user data (name, email, device ID, role) and distinguishes between Entrant, Organizer, and Admin. | `Event`, `NotificationManager` |
| `Entrant` | Joins/leaves waiting lists, views event details, accepts/declines invitations. | `Event`, `NotificationManager`, `LotteryManager` |
| `Organizer` | Creates and manages events, sets registration periods, and triggers lottery draws. | `Event`, `LotteryManager`, `NotificationManager` |
| `Admin` | Oversees content moderation; can remove users, events, or posters violating policies. | `User`, `DatabaseHandler`, `Event` |
| `Event` | Contains event information (title, description, dates, poster, waiting list, attendees). | `User`, `LotteryManager`, `DatabaseHandler` |
| `LotteryManager` | Randomly selects entrants for events, manages fairness, and handles replacement draws. | `Event`, `DatabaseHandler`, `NotificationManager` |
| `DatabaseHandler` | Handles Firebase operations (read/write/sync) for users, events, and lotteries. | `User`, `Event` |
| `NotificationManager` | Sends notifications to entrants, organizers, and admins (e.g., selection updates). | `User`, `Event` |
| `QRManager` | Generates QR codes for event links and decodes scanned codes to access event details. | `Event`, `User` |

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

![Image](https://github.com/user-attachments/assets/a66bec86-9bb1-44af-8f43-540e76e438de)

*(Figure 2: UML Diagram created in Draw.io showing class relationships.)*

---

### Navigation
[← UI and Storyboard](UI-and-Storyboard) | [GitHub Collaboration →](GitHub-Collaboration)
