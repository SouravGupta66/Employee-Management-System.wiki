# Employee Task Management & Work Logging System (EMS)

## Team Details

Ours is a small team of amateurs.

| Member | Name | Responsibility |
|---|---|---|
|1| Azmine Sadik Rakin | Access Management |
|2| Sourav Das Gupta   | Task Management |
|3| Abdullah Al Rohan  | Work Logging |
|4| Saymon Ahmed       | Notifications & Requests |
|5| Swarup Mazumder    | Reporting & Dashboard |

## Overview of the Project

The system allows admins to create, assign, and monitor employee tasks, while employees can view, accept, and complete tasks. Employees can also log daily activities via a calendar interface. Admins have dashboards for monitoring overall progress and pending approvals.

- **Target Platform:** Web (React + Node.js/Express + MongoDB)
- **Visual Style:** Dashboard UI, simple task cards, modal dialogs.
- **Audio Style:** None.

## Use Case Diagrams

![ok](assets/rakcase.jpg)
![ok](assets/anikcase.jpg)
![ok](assets/symcase.jpg)
![ok](assets/dashboard.drawio.svg)

## User Interface

All of the user interfaces are based on
[these](https://www.figma.com/design/kRpcyWJLnDn8HwofVdPP2Y/STM-UI)
prototypes on Figma.

### Access Management

![sigh](assets/login.jpg)
![sigh](assets/signup.jpg)

- **Sign-Up Interface:** Fields: Name, Email, Password, Role. Status: Pending until admin approval.
- **Login Interface:** Email & Password. JWT token issued on success.
- **Password Recovery:** Email + reset token.

### Task Management

![ok](assets/bossdash.jpg)

- **Admin Task Creation Screen:** Form with title, description, category, due date, priority, assignee.
- **Employee Task View:** Task cards with status (active/accepted/completed/failed).
- **Action Buttons:** Accept, Complete, Fail.

### Work Logging

![...](assets/logwork.jpg)

- **Work Log Modal:** Calendar date selector, Notes text area, Submit button.
- **Logs Display:** Chronological list with timestamp, searchable by date.

### Notifications & Requests

- **Admin Notifications:** New signup requests, Account activation/rejection options.
- **UI Element:** Notification icon in dashboard header.

### Reporting & Dashboard

![ok](assets/subwork.jpg)

- **Admin Dashboard:** Aggregated numbers of active, accepted,
    completed, failed tasks. Per-employee breakdown.
- **Employee Dashboard:** Assigned tasks, today's work log & selected date logs. ![sigh](assets/emdash.jpg) 

## Usage (Flows)

- Access Management Flow ![sigh](assets/rak2.jpg)
- Admin Dashboard (Task Management) Flow ![ok](assets/sd2.jpg)
- Employee Dashboard Flow ![sigh](assets/anik2.jpg)
- Registration Approval Flow ![sigh](assets/sym1.jpg)
- Task and Work Lifecycle Flow ![...](assets/swa2.jpg)

## Database Schema

![ok](assets/dataschema.jpg)

## Assets

- Images: Login icon, Task icons, Calendar, Notification bell.
- Sounds: Optional notification sound.
- Database Collections: Users, Tasks, WorkLogs, Notifications.
