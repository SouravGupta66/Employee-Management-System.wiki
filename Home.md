# Week 4 Task 4.1 -- Wikis and Flow Design Document

## 1. Team and Title Details

  Member   Name                 Responsibility
  -------- -------------------- --------------------------------
  1        Azmine Sadik Rakin   Access Management (4.1)
  2        Sourav Das Gupta     Task Management (4.2)
  3        Abdullah Al Rohan    Work Logging (4.3)
  4        Saymon Ahmed         Notifications & Requests (4.4)
  5        Swarup Mazumder      Reporting & Dashboard (4.5)

**Project Title:** Employee Task Management & Work Logging System (EMS)

## 2. Overview of the Project

The system allows admins to create, assign, and monitor employee tasks,
while employees can view, accept, and complete tasks. Employees can also
log daily activities via a calendar interface. Admins have dashboards
for monitoring overall progress and pending approvals.

-   **Target Platform:** Web (React + Node.js/Express + MongoDB)
-   **Visual Style:** Dashboard UI, simple task cards, modal dialogs.
-   **Audio Style:** None.

## 3. Project Flow Screens and Flow

Main Flow: - Login/Register → Employee or Admin. - Admin Dashboard →
Approve accounts → Create/manage tasks → View reports. - Employee
Dashboard → View tasks → Accept/complete tasks → Add work log → Upload
files. - Work Log Modal → Select date, enter notes, save. -
Notifications → Admin notified on new employee signup. - Reports →
Dashboard aggregates task statuses per employee.

    [Login] → [Dashboard]
          ↳ Admin → Approve Accounts / Create Tasks / View Reports
          ↳ Employee → View/Accept/Complete Tasks / Add Logs

## 4. User Interface (by Requirement Sections)

### 4.1 Access Management (Member 1)

-   **Sign-Up Interface:** Fields: Name, Email, Password, Role. Status:
    Pending until admin approval.
-   **Login Interface:** Email & Password. JWT token issued on success.
-   **Password Recovery:** Email + reset token.

### 4.2 Task Management (Member 2)

-   **Admin Task Creation Screen:** Form with title, description,
    category, due date, priority, assignee.
-   **Employee Task View:** Task cards with status
    (active/accepted/completed/failed).
-   **Action Buttons:** Accept, Complete, Fail.

### 4.3 Work Logging (Member 3)

-   **Work Log Modal:** Calendar date selector, Notes text area, Submit
    button.
-   **Logs Display:** Chronological list with timestamp, searchable by
    date.

### 4.4 Notifications & Requests (Member 4)

-   **Admin Notifications:** New signup requests, Account
    activation/rejection options.
-   **UI Element:** Notification icon in dashboard header.

### 4.5 Reporting & Dashboard (Member 5)

-   **Admin Dashboard:** Aggregated numbers of active, accepted,
    completed, failed tasks. Per-employee breakdown.
-   **Employee Dashboard:** Assigned tasks, Today's work log & selected
    date logs.

## 5. Usage (Flows)

Examples: - **REQ-6:** Admin creates task → Saved in DB → Assigned
employee sees in dashboard. - **REQ-11:** Employee adds log → Stored in
DB → Visible in chronological log list.

## 6. Assets

Images: - Login icon, Task icons, Calendar, Notification bell.

Sounds: - Optional notification sound.

Database Collections: - Users, Tasks, WorkLogs, Notifications.

## 7. Personal Contributions

Each member must add: - Screenshot of the UI part or backend code they
implemented. - Explanation of their REQ responsibilities (4.1--4.5).

## 8. Wiki Change Log

Each member documents what they added in the GitHub Wiki.

Example: - Member 2: "Added Task Management (4.2) section with task
statuses and employee actions." - Member 3: "Added Work Logging (4.3)
with Calendar modal design."

**GitHub Wiki Location:** \[Insert your GitHub wiki link here\]
