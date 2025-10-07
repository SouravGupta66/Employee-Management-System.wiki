# 🧭 EMS Coding Standards and Best Practices

## 1. Overview

This document defines the **coding standards, project structure, and technology choices** for the _Employee Task Management & Work Logging System (EMS)_.  
All contributors must follow these guidelines to maintain consistency, readability, and reliability across both frontend and backend codebases.

---

## 2. General Coding Principles

- **Variables:** Use `camelCase` for variables and functions.
- **Classes and Components:** Use `PascalCase`.
- **Constants:** Use `UPPER_CASE_WITH_UNDERSCORES`.
- **File Names:** Use `kebab-case` (e.g., `task-card.jsx`, `user-routes.js`).
- **Modules:** Prefer **ES Modules (ESM)** over CommonJS.
- **Formatting:** Enforced by **Prettier** for consistent indentation, spacing, and semicolons.
- **Async Operations:** Prefer `async/await` over callbacks or plain promises.
- **Null Handling:** Always handle potential `null` or `undefined` values.
- **Linting:** Use **ESLint** with Airbnb configuration for best practices.

---

## 3. Frontend Standards

### Directory Structure

```
src/
  components/
  pages/
  hooks/
  utils/
  services/
```

### Styling

- **Styling Framework:**
  TailwindCSS
- Rationale:

       - CSS is harder to maintain.
       - Bootstrap looks outdated and lacks flexibility.
       - Tailwind provides the best balance between customization and maintainability.

### Component Standards

- Keep components **small and reusable**.
- **Destructure props** directly in function signatures:
  ```jsx
  const TaskCard = ({ task, onUpdate }) => <div>{task.title}</div>;
  ```
- Maintain **minimal global state** (prefer component-level state or context).
- Avoid unnecessary re-renders using memoization or key props when needed.

---

## 4. Backend Standards

### Directory Structure

```
src/
  routes/
  models/
  middlewares/
  utils/
```

### 🌐 API Design

- Use **RESTful** and **versioned** endpoints:
  ```
  /api/v1/tasks
  /api/v1/users
  /api/v1/worklogs
  ```
- Standardize all JSON responses:
  ```json
  {
    "success": true,
    "data": {},
    "message": "Task created successfully",
    "error": null
  }
  ```
- Use meaningful HTTP status codes:

      - `200` – Success
      - `201` – Created
      - `400` – Bad Request
      - `401` – Unauthorized
      - `404` – Not Found
      - `500` – Server Error

### Validation & Parsing

     - Validate all incoming requests using **Zod** for safety and first-class TypeScript support.
     - Reject malformed data early.

### Database Layer

    - **ORM:** Mongoose (existing project standard)
    - Define clear schema structures with proper data types.
    - Create **indices** where appropriate for faster queries.

---

## 5. Tools and Libraries

| Category          | Tool                                | Rationale                                              |
| ----------------- | ----------------------------------- | ------------------------------------------------------ |
| **Formatter**     | [Prettier](https://prettier.io/)    | Reliable, mature, and time-tested formatter.           |
| **Linter**        | [ESLint](https://eslint.org/)       | Ensures code consistency; Airbnb ruleset applied.      |
| **Validator**     | [Zod](https://zod.dev/)             | Safer runtime validation; great TypeScript support.    |
| **ORM**           | [Mongoose](https://mongoosejs.com/) | Pre-existing schema setup and MongoDB integration.     |
| **Logger**        | [Pino](https://getpino.io/)         | High-performance logger with good defaults.            |
| **Testing**       | Unit Tests (Jest)                   | Simple, quick, and sufficient for functional coverage. |
| **Documentation** | JSDoc                               | Easy to use and integrates with existing code.         |

---

## 6. Git Workflow

### Branch Naming

```
feature/task-upload
fix/login-bug
refactor/dashboard-ui
test/worklog-endpoints
```

### Commit Messages (Conventional Commits)

```
<type>(scope): <description>
```

Examples:

- `feat(auth): add JWT login system`
- `fix(tasks): correct due date comparison`
- `chore(deps): update Mongoose version`
- `test(api): add unit tests for work log creation`

### Pull Requests

    - Every PR requires at least **one review** from a teammate before merging.
    - CI must pass all **lint and test checks**.

---

## 7. Testing Standards

- **Type:** Unit tests for every functional requirement.
- Each route, model, and core component should have a corresponding test file.
- Use `vitest` for testing logic.
- Integration tests may be added for task creation, authentication, and work log submission flows.

---

## 8. Security and Environment

- Never commit `.env` files or credentials to GitHub.
- Use `.env.example` for environment variable documentation.
- Sanitize and validate all input data.
- Implement secure authentication and authorization middleware.
- Use HTTPS in production.

---

## 9. Logging

- Use **Pino** or **Winston** for all logs:
  - Logs should include timestamp, level, and message.
  - Example:
    ```js
    import pino from "pino";
    const logger = pino();
    logger.info("Task created successfully");
    ```
- Avoid `console.log` in production.

---

## 10. Rationale for Key Technology Choices

| Category           | Chosen Tool | Reason                                                  |
| ------------------ | ----------- | ------------------------------------------------------- |
| **Modules**        | ES Modules  | Cleaner syntax and modern import/export support.        |
| **Formatter**      | Prettier    | Stable and community-trusted.                           |
| **Async Handling** | async/await | Most readable and flexible syntax.                      |
| **Validator**      | Zod         | Best for schema validation and TS safety.               |
| **API Style**      | REST        | Simple and widely adopted.                              |
| **Styling**        | TailwindCSS | Balanced flexibility and modern utility-first approach. |
| **ORM**            | Mongoose    | Already integrated; reliable for MongoDB.               |
| **Logger**         | Pino        | Better defaults and performance than Winston.           |
| **Documentation**  | JSDoc       | Easy integration with existing JS code.                 |

---

## 11. Example ESLint + Prettier Configuration

**`.eslintrc.json`**

```json
{
  "extends": ["airbnb-base"],
  "rules": {
    "no-console": "off",
    "indent": ["error", 2],
    "quotes": ["error", "double"],
    "semi": ["error", "always"]
  }
}
```

**`.prettierrc`**

```json
{
  "singleQuote": false,
  "trailingComma": "es5",
  "semi": true,
  "tabWidth": 2
}
```

---
