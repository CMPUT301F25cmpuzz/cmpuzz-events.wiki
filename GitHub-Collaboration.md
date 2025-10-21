# GitHub Collaboration and Tool Use

## Overview
Our team uses GitHub as the central collaboration and version control platform for the **Event Lottery System Application**.  
All members contribute code, documentation, and project deliverables through the shared repository.

**Repository Link:**  
[https://github.com/CMPUT301F25cmpuzz/cmpuzz-events](https://github.com/CMPUT301F25cmpuzz/cmpuzz-events)

---

## Issue Tracking

Each **User Story** from the Product Backlog has been created as a **GitHub Issue** for tracking and progress management.  
Issues are labeled according to their type and category, such as `User Stories`, `Bug`, `Enhancement`, or `Documentation`.

**Example Setup:**
- **Title:** `US 01.07.01 As an entrant, I want to be identified by my device so that I don’t have to use a username and password.`
- **Labels:** `User Stories`, `Entrant`, `Medium`  
- **Assignee:** Developer responsible for implementation  
- **Description:** Contains acceptance criteria and references to relevant commits or pull requests  

 **Status Tracking:**  
- *Open issues* represent pending or in-progress work.  
- *Closed issues* mark completed or verified features.  

You can view all active issues here:  
 [Issues Page →](https://github.com/CMPUT301F25cmpuzz/cmpuzz-events/issues)

---

## Project Boards

We use **GitHub Projects (Kanban board)** to track development progress.

**Columns:**
- 🟡 **To Do** — Tasks or user stories yet to begin.  
- 🟠 **In Progress** — Currently being worked on.  
- 🟢 **Review** — Awaiting peer testing or PR approval.  
- 🔵 **Done** — Completed and merged tasks.

Each card links to its related issue and includes assignees, labels, and due dates.

---

## Branching Model

| Branch | Purpose |
|---------|----------|
| `main` | Stable branch for finalized releases. |
| `dev` | Integration branch where features are merged and tested. |
| `feature/*` | For development of new features or experiments. |
| `docs/*` | For Wiki and documentation updates. |

**Workflow:**  
All new features are developed in their own `feature/*` branches.  
When completed, a **Pull Request** is opened into `dev` for testing and review before merging into `main`.

---

## Milestones

| Milestone | Description | Status |
|------------|--------------|----------|
| **Halfway Checkpoint** | Setup of Firebase backend, event creation, entrant registration, and QR scanning. | In Progress |
| **Final Release** | Lottery draw, notification system, and admin features completed. | Pending |

---

## Commit Guidelines

All commits follow a consistent and descriptive format:
**Examples:**
- `feat: add QR code generator for events`
- `fix: correct waiting list removal bug`
- `docs: update backlog Wiki section`
- `refactor: optimize Firebase data fetch`

---

## 🛠️ Collaboration Summary

GitHub is used for:
- Version control and history tracking  
- Wiki documentation and deliverables  
- Issue tracking and milestone planning  
- Code review through pull requests  
- Continuous synchronization between all team members  


---
