# Boekenwurmen Backend – Onboarding Guide (v1.0)

_Last updated: 2026-01-12_

This guide will help new developers and testers quickly onboard to the Boekenwurmen backend project as of Release v1.0. It covers repository setup, environment configuration, features, and major updates for this version.

---

## 1. Project Overview

Boekenwurmen is a backend service for managing book stories, user progress, and interactive experiences. It exposes a REST API for frontend integration and supports multiple core features for story-driven applications.

---

## 2. Setup Instructions

### 2.1 Prerequisites

- **Node.js** (see `package.json` for required version)
- **npm**
- **Docker** (optional; for containerized deployment)
- **PostgreSQL** (preferred database)

### 2.2 Clone & Install

```bash
git clone https://github.com/Boekenwurmen/boekenwurmen-backend.git
cd boekenwurmen-backend
npm install
```

### 2.3 Environment Variables

- Copy the example env file to create your own:
  ```bash
  cp .env.example .env
  ```
- Update `.env` with your local settings (database URL, secrets, etc.).

### 2.4 Database Setup

- **Migrate:**  
  ```bash
  npx prisma migrate dev
  ```
- **Seed (optional):**  
  ```bash
  npm run seed
  ```

---

## 3. Running the App

- **Development server:**  
  ```bash
  npm run dev
  ```
- **Production:**  
  ```bash
  npm run build
  npm start
  ```
- **With Docker:**  
  ```bash
  docker-compose up --build
  ```

---

## 4. Main Features & v1.0 Updates

### Major additions and improvements:
- Docker support and deployment configuration files.
- Example `.env` file for environment setup.
- DB commands and onboarding notes added to README.
- Administrator backend page.
- Interactive story loading and management from the database.
- Language switch support.
- Improved notification system (Discord).
- Expanded CI/CD support (`develop` branch included).
- Bugfixes in user login/auth, data ignore in version control, and more.

> See [Release v1.0 notes](https://github.com/Boekenwurmen/boekenwurmen-backend/releases/tag/v1.0) and pull requests for further detail.

---

## 5. Contributing & Testing

- Please read any contributing guidelines prior to submitting PRs.
- For new features, update this onboarding file as needed.
- **Tests:**  
  ```bash
  npm test
  ```

---

## 6. Further Resources

- [Releases & Changelog](https://github.com/Boekenwurmen/boekenwurmen-backend/releases)
- Main README.md in the repository

---

## 7. Support

For setup assistance or to report an onboarding issue, reach out to the maintainers or open a GitHub Discussion.

---

**Welcome to the project and happy coding!**