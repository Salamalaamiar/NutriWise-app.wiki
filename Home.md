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
### Branch Structure

| Branch         | Description                                          |
|----------------|------------------------------------------------------|
| `main`         | Stable production-ready code                         |
| `dev`          | Main development branch                              |
| `feature`      | Feature development branches                         |
| `test`         | Testing new features before merging                  |
| `release`      | Preparing stable versions for deployment             |
| `bugfix`       | Emergency fixes directly in production               |

###  Feature Development Flow

1. Create `feature/feature-name` branch from `dev`
2. Implement the feature with frequent commits
3. Test it in a `test/feature-name` branch
4. If tests pass, merge it back into `dev`
5. After validation, merge `dev` into `main` through a `release/` branch

###  Versioning (Semantic Versioning - SemVer)

- `v1.0.0`: First complete functional release
- `v1.1.0`: New feature added
- `v1.1.1`: Minor fix or patch

