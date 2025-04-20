Welcome to the NutriWise-app wiki!

## 1. Project Overview

**NutriWise** is a web application developed in JEE, designed to help users track their daily meals, monitor caloric intake, and view calories burned during the day. The app also provides a simple interface for managing meals and ingredients.

---
## 2. Objectives

- Provide a clear, simple, and intuitive interface.
- Enable users to track their daily meals and ingredients.
- Display total consumed and burned calories.
- Allow administrators to manage meals and users.
- Secure user accounts with an authentication system.

---

## 3. Stakeholders and Roles

| Role              | Responsibility                                                                |
|-------------------|-------------------------------------------------------------------------------|
| User              | Adds meals and ingredients, views calorie data.                               |
| Administrator     | Manages users, monitors data and meal entries.                                |
| Scrum Master      | Organizes meetings, ensures sprint compliance.                                |
| Product Owner     | Defines project needs, validates features.                                    |
| Developers        | Implement functionalities based on project needs.                             |

---

## 4. Functional Requirements

- User authentication and session management.
- Add, edit, and delete ingredients.
- Group ingredients into meals.
- Display calories burned during the day.
- Responsive and user-friendly interface.

---

## 5. Non-Functional Requirements

- Responsive design (mobile/tablet-friendly).
- Security (user authentication and data protection).
- Ease of use.
- Fast page loading time.
- Clean code respecting JEE conventions.

---

## 6. Git Branch and Version Management Plan

#  Branches and Workflow


## Branch Structure

### 1. **main**
- This is the production-ready branch.
- It contains the **latest stable version** of the application.
- Only tested and validated code gets merged into this branch.

### 2. **dev**
- This is the main development branch.
- All feature work and updates are merged here first before testing and pushing to `main`.

---

## Developer Branches

Inside the `dev` branch, we maintain two separate branches for individual developers to work independently:

- `devOumaima` – Branch used by **Oumaima** for her development tasks.
- `devSalama` – Branch used by **Salama** for her development tasks.

> Developers push their changes to their respective branches, and once stable, merge into the `dev` branch.

---

## Test Branch

- Branch: `test`
- Purpose: To test functions, methods, and **integrated features** before merging into the `main` branch.
- Acts as a staging area for quality assurance.

---








