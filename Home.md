# Employee Task Management & Work Logging System (EMS)

## 1. Team Details

Ours is a small team of amateurs.

| Member | Name | Responsibility |
|---|---|---|
|1| Azmine Sadik Rakin | Access Management |
|2| Sourav Das Gupta   | Task Management |
|3| Abdullah Al Rohan  | Work Logging |
|4| Saymon Ahmed       | Notifications & Requests |
|5| Swarup Mazumder    | Reporting & Dashboard |

## 2. Overview of the Project

The system allows admins to create, assign, and monitor employee tasks, while employees can view, accept, and complete tasks. Employees can also log daily activities via a calendar interface. Admins have dashboards for monitoring overall progress and pending approvals.

- **Target Platform:** Web (React + Node.js/Express + MongoDB)
- **Visual Style:** Dashboard UI, simple task cards, modal dialogs.
- **Audio Style:** None.

## 3. Project Flow Screens and Flow

    Login/Register 
      ↳ [Dashboard]
        ↳ Admin → Approve accounts → Create/manage tasks → View reports
        ↳ Employee Dashboard → View tasks → Accept/complete tasks → Add work log → Upload files → Work Log Modal → Select date, enter notes, save
        ↳ Notifications → Admin notified on new employee signup

## 4. User Interface

### 4.1 Access Management

![sigh](assets/rak1.jpg)
![sigh](assets/say2.jpg)

- **Sign-Up Interface:** Fields: Name, Email, Password, Role. Status: Pending until admin approval.
- **Login Interface:** Email & Password. JWT token issued on success.
- **Password Recovery:** Email + reset token.

### 4.2 Task Management

![ok](assets/sd1.jpg)

- **Admin Task Creation Screen:** Form with title, description, category, due date, priority, assignee.
- **Employee Task View:** Task cards with status (active/accepted/completed/failed).
- **Action Buttons:** Accept, Complete, Fail.

### 4.3 Work Logging

![...](assets/swa3.jpg)

- **Work Log Modal:** Calendar date selector, Notes text area, Submit button.
- **Logs Display:** Chronological list with timestamp, searchable by date.

### 4.4 Notifications & Requests

- **Admin Notifications:** New signup requests, Account activation/rejection options.
- **UI Element:** Notification icon in dashboard header.

### 4.5 Reporting & Dashboard

- **Admin Dashboard:** Aggregated numbers of active, accepted,
    completed, failed tasks. Per-employee breakdown.
- **Employee Dashboard:** Assigned tasks, today's work log & selected date logs. ![sigh](assets/anik.jpg) 

## 5. Usage (Flows)

- Access Management Flow ![sigh](assets/rak2.jpg)
- Admin Dashboard (Task Management) Flow ![ok](assets/sd2.jpg)
- Employee Dashboard Flow ![sigh](assets/anik2.jpg)
- Registration Approval Flow ![sigh](assets/sym1.jpg)
- Task and Work Lifecycle Flow ![...](assets/swa2.jpg)




## 6. Assets

- Images: Login icon, Task icons, Calendar, Notification bell.
- Sounds: Optional notification sound.
- Database Collections: Users, Tasks, WorkLogs, Notifications.
