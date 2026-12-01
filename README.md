# Employee Payroll Management System

A lightweight **payroll management web app** built with **Node.js + Express + EJS**. Manage your employee directory, automatically compute salaries (HRA, DA, PF), search records, and generate printable salary slips — all backed by a simple JSON file, no database setup required.

![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-3-8B8B8B)
![License](https://img.shields.io/badge/License-ISC-blue)

---

## Features

- **Dashboard** with live stats: total employees, total monthly payroll, highest salary
- **Employee CRUD**: add, edit, delete, and view employees
- **Search** by employee ID, name, or department
- **Automatic salary breakdown**:
  - HRA = 40% of basic salary
  - DA = 10% of basic salary
  - PF (Provident Fund) = 12% deduction
  - **Net salary = Basic + HRA + DA − PF** (i.e. 138% of basic)
- **Salary slips** per employee with print / download-as-PDF support
- **REST API** (`/employees`) in addition to the server-rendered UI
- **Zero-database**: data persisted in `employee.json`, currency formatted as **Indian Rupees (₹, en-IN)**

## Screenshots

| | |
|---|---|
| ![Screenshot 1](screenshots/screenshot-1.png) | ![Screenshot 2](screenshots/screenshot-2.png) |
| ![Screenshot 3](screenshots/screenshot-3.png) | ![Screenshot 4](screenshots/screenshot-4.png) |
| ![Screenshot 5](screenshots/screenshot-5.png) | |

## Tech Stack

- **Runtime**: [Node.js](https://nodejs.org/) (≥ 18)
- **Framework**: [Express](https://expressjs.com/) 5
- **Templating**: [EJS](https://ejs.co/)
- **Middleware**: [CORS](https://github.com/expressjs/cors)
- **Dev**: [nodemon](https://nodemon.io/) (auto-restart on file changes)
- **Storage**: local `employee.json`

## Getting Started

### Prerequisites

- **Node.js** v18 or higher ([download](https://nodejs.org/))
- **npm** (ships with Node.js)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/AdnanKhann1/Employee_payroll_mangement_system.git

# 2. Enter the project folder
cd Employee_payroll_mangement_system

# 3. Install dependencies
npm install
```

### Run

```bash
# Production-style start
npm start

# Development with auto-restart (nodemon)
npm run dev
```

The server starts at **http://localhost:3000**.

```text
Server running on port http://localhost:3000
```

## Usage

| Page | URL | Description |
|---|---|---|
| Dashboard | `GET /` | Stats + full employee directory |
| Add Employee | `GET /add` | Form to register a new employee |
| Edit Employee | `GET /edit/:id` | Pre-filled form to update an employee |
| Delete Employee | `GET /delete/:id` | Remove an employee (asks for confirmation) |
| Salary Slip | `GET /slip/:id` | Printable salary slip for one employee |
| Search | `GET /search?q=...` | Filter by ID, name, or department |

## Salary Calculation

For an employee with **basic salary `B`** (in ₹):

| Component | Formula | Example (B = ₹1,00,000) |
|---|---|---|
| Basic Salary | `B` | ₹1,00,000 |
| HRA (House Rent Allowance) | `B × 40%` | + ₹40,000 |
| DA (Dearness Allowance) | `B × 10%` | + ₹10,000 |
| PF (Provident Fund) | `B × 12%` | − ₹12,000 |
| **Net Salary** | `B + HRA + DA − PF` = `B × 138%` | **₹1,38,000** |

Formatting uses `Intl.NumberFormat('en-IN')` (e.g. `₹1,00,000`).

## REST API

A JSON API is exposed alongside the UI (CORS enabled):

| Method | Endpoint | Body | Description |
|---|---|---|---|
| `GET` | `/employees` | — | List all employees |
| `POST` | `/employees` | `{ name, department, basicSalary }` | Create employee (id = `Date.now()`, `201`) |
| `PUT` | `/employees/:id` | `{ name, department, basicSalary }` | Update employee (`404` if not found) |
| `DELETE` | `/employees/:id` | — | Delete employee |

Example:

```bash
curl -X POST http://localhost:3000/employees \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul Verma","department":"Engineering","basicSalary":85000}'
```

## Project Structure

```text
Employee_payroll_mangement_system/
├── server.js              # Express app: page routes + REST API
├── modules/
│   └── fileHandler.js     # calcSalary, fmtINR, enrichEmployee, getStats
├── views/                 # EJS templates
│   ├── index.ejs          # Dashboard
│   ├── add.ejs            # Add employee form
│   ├── edit.ejs           # Edit employee form
│   └── slip.ejs           # Printable salary slip
├── public/
│   └── style.css          # Styling
├── screenshots/           # App screenshots used in this README
├── employee.json          # JSON data store (seed data)
├── package.json
├── .gitignore
└── README.md
```

## Data

Employees are stored in `employee.json` in the project root; the file is read and written on each request. Schema:

```json
[
  {
    "id": 1771567975255,
    "name": "Harshit Singh",
    "department": "Engineering",
    "basicSalary": 45307
  }
]
```

> **Note:** this app is intended for local/single-user use. There is no authentication, and `employee.json` is not concurrency-safe.

## npm Scripts

| Script | Command | Description |
|---|---|---|
| `npm start` | `node server.js` | Start the server on port 3000 |
| `npm run dev` | `nodemon server.js` | Start with auto-restart |
| `npm test` | — | No tests configured yet |

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "feat: add my feature"`
4. Push the branch: `git push origin feature/my-feature`
5. Open a Pull Request

## License

This project is licensed under the **ISC** License (see `package.json`).
