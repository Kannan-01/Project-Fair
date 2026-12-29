# Project Fair

A React web application where users can showcase their projects. Visitors can browse projects on the home page, and registered users get a dashboard to add, edit, and delete their own projects and manage their profile. It consumes a separate Node.js backend API running on `http://localhost:4000`.

## Features

- Home page showcasing projects
- Browse all projects (`/projects`)
- User registration and login
- User dashboard (`/dashboard`) with:
  - Add a new project
  - Edit and delete your projects
  - View your own projects
  - Profile management
- Toast notifications for user feedback
- Shared state managed with React Context

## Tech Stack

- **Framework:** React 18 (Create React App)
- **Routing:** React Router DOM 6
- **UI:** Bootstrap 5, React Bootstrap, MDB React UI Kit, Font Awesome
- **HTTP:** Axios
- **Notifications:** React Toastify
- **Backend:** Node.js/Express API (separate repository, runs on `http://localhost:4000`)

## Project Structure

```
Project-Fair/
├── public/
└── src/
    ├── Components/
    │   ├── Header.jsx
    │   ├── Footer.jsx
    │   ├── Auth.jsx          # Login / register form
    │   ├── AddProject.jsx
    │   ├── EditProject.jsx
    │   ├── ProjectCard.jsx
    │   ├── UserProject.jsx
    │   └── Profile.jsx
    ├── Contexts/
    │   └── ContextShare.jsx  # Shared context state
    ├── Pages/
    │   ├── Home.jsx
    │   ├── Projects.jsx
    │   └── Dashboard.jsx
    ├── services/
    │   ├── baseurl.js        # Backend base URL
    │   ├── commonAPI.js      # Common API helper
    │   └── allAPI.js         # All API calls
    ├── App.js                # Routes
    └── index.js
```

## Getting Started

### Prerequisites

- Node.js and npm installed
- The backend API running on `http://localhost:4000`

### Installation

```bash
git clone https://github.com/Kannan-01/Project-Fair.git
cd Project-Fair
npm install
```

### Run

```bash
npm start
```

The app runs at `http://localhost:3000`.

### Build

```bash
npm run build
```

## Author

**Kannan** — [github.com/Kannan-01](https://github.com/Kannan-01)
