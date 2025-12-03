# Architecture Pattern Selection and Justification

## 1. Introduction

The **Employee Task Management System (EMS)** is a web‑based application used for managing employee accounts, tasks, work logs, and reporting.  
The system includes two main users: **Admin** and **Employee**.

For this system, we use a **pure MVC (Model–View–Controller)** architecture.

---

### **Chosen Pattern: MVC (Model–View–Controller)**

The **Employee Task Management System (EMS)** uses the **MVC architecture pattern** as the foundational structure for both backend and frontend design. MVC cleanly separates the application into three logical components—**Model**, **View**, and **Controller**—improving maintainability, scalability, and testability.

---

# Why MVC Was Selected

## **1. Clear Separation of Concerns**

    - Models handle data and business logic.
    - Views handle UI and user interactions.
    - Controllers act as the bridge between UI and backend logic.

This separation ensures cleaner code and easier debugging.

## **2. Perfect Fit for React + Node/Express + MongoDB**

    - React naturally aligns with the View in MVC.
    - Express routes/controllers map directly to the Controller layer.
    - MongoDB models (Mongoose) represent the Model layer.

## **3. Scalability**

As EMS grows (more users, tasks, work logs), MVC makes it easy to:

    - Add new screens or features without breaking existing ones.
    - Modify models or controllers independently.

## **4. Easy Collaboration for Team-Based Projects**

Each team member can focus on different layers:

    - UI team → Views
    - Backend team → Models & Controllers
    - API team → Routing & services

---

# Why Other Architecture Patterns Were Not Selected

Below is a comparison explaining why **MVVM**, **MVP**, **Layered Architecture**, and **Microservices** were not used.

---

# Alternative Patterns

## **1. MVVM (Model–View–ViewModel)**

| Aspect       | Why Not Used                                              |
| ------------ | --------------------------------------------------------- |
| Designed for | Frameworks like Vue, Angular, SwiftUI                     |
| Weak fit     | React already uses hooks/state, not ViewModels            |
| Complexity   | Adds unnecessary abstraction                              |
| Conclusion   | MVVM provides no clear advantage for a React–Node project |

---

## **2. MVP (Model–View–Presenter)**

| Aspect        | Why Not Used                                                       |
| ------------- | ------------------------------------------------------------------ |
| Designed for  | Android apps, UI-heavy apps                                        |
| Presenter     | Would heavily complicate communication between React ↔ backend     |
| Code overhead | Too many boilerplate files                                         |
| Conclusion    | MVP is too UI-centric and not suitable for API-driven architecture |

---

## **3. Layered Architecture (N-Tier)**

| Aspect     | Why Not Used                                                      |
| ---------- | ----------------------------------------------------------------- |
| Design     | Strict layers: Presentation → Business → Data                     |
| Problem    | React (frontend) and Node (backend) already operate independently |
| Drawback   | Overly formal structure for a small/medium system                 |
| Conclusion | MVC already gives enough separation without unnecessary layers    |

---

# Final Justification

MVC is the **best architecture** for this project because:

    - Fits perfectly with the React–Node–MongoDB tech stack
    - Provides clean separation of concerns
    - Reduces complexity
    - Helps 5 team members work independently
    - Supports long-term scalability

It is the most **balanced**, **practical**, and **maintainable** choice for EMS.

---
