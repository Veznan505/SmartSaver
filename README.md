# SmartSaver  — Smart Personal Finance & Budget Tracker

**SmartSaver** is a modern Full-Stack web application for personal finance management, designed to help users take control of their expenses, save effectively, and achieve their financial goals. 

The project stands out with its clean architecture (Backend MVC), custom authentication system, and **deep automated test coverage (Cypress E2E & Component Tests)**.

---

##  Key Features

- **Multi-Wallets:** Create and manage multiple accounts (cash, credit cards, deposits) in a single unified interface.
- **Transaction Tracking:** Easily log income and expenses with convenient filtering, sorting, and categorization.
- **Smart Goals & Auto-Rules:** Set up financial savings goals and configure automated deduction rules (e.g., automatically transfer 10% of every income to a specific goal).
- **Analytical Dashboard:** Visualize your financial health, expense distribution by categories, and balance dynamics using interactive SVG-based charts.
- **Security:** Robust user data protection using Stateless JWT authentication and password hashing.

---

## Tech Stack

### Front-end (Client Application)
- **Core:** React.js (Functional Components & Custom Hooks)
- **Build Tool:** Vite
- **State Management:** React Context API (`AuthProvider`)
- **Styling:** Isolated CSS Modules (`*.module.css`) to prevent class name conflicts
- **Data Visualization:** Custom-built chart components for financial analytics

### Back-end (Server API)
- **Runtime:** Node.js
- **Framework:** Express.js (RESTful API)
- **Architecture:** Model-View-Controller (MVC) with strict separation of concerns across `routes`, `controllers`, and `services`.
- **Security:** Custom Authentication Middleware, JWT, bcrypt

### Database & QA (Testing)
- **Database:** PostgreSQL (Relational schema design)
- **UI Testing:** Cypress (End-to-End Testing)
- **Component Testing:** Cypress Component Testing
- **Code Coverage:** Istanbul / NYC 

---

## 📐 Project Architecture

The repository is structured into two independent microservices:
1. `/Backend` — Contains the server-side logic, routing configurations, and the SQL database schema (`Schema.sql`).
2. `/Frontend` — Contains the client-side SPA and a comprehensive suite of integration and E2E tests.

