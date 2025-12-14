# Mini Trello – Task Management Dashboard

## 📌 Project Summary

This project is a **Task Management Dashboard (Mini Trello)** built using **React** as a Single Page Application (SPA).
The application allows users to manage **projects and tasks** in a Kanban-style board similar to Trello and Asana.

Users can:

* View a list of projects
* View tasks for each project
* Add new projects and tasks
* Move tasks between columns (To Do, In Progress, Done)
* Delete tasks

All task and project management is handled on the **frontend only**, with data fetched from a free public API and stored locally using **LocalStorage**.

---

## 🛠 Technologies Used

* React
* React Router DOM
* Tailwind CSS
* HTML5 Drag & Drop API
* LocalStorage
* DummyJSON API (for initial data)

---

## 🚀 How to Run the Project

1. Install dependencies:

```bash
npm install
```

2. Start the development server:

```bash
npm run dev
```

3. Open the browser and go to:

```text
http://localhost:5173
```

---

## 📂 Project Features

* Dashboard page displaying all projects
* Project tasks page with three columns:

  * To Do
  * In Progress
  * Done
* Add Project page
* Add Task page
* Drag & Drop tasks between columns
* Delete tasks
* Data persistence using LocalStorage

---

## 👥 Team Roles

This project was developed by a team of four members, with each member responsible for specific tasks:

- Ahmed Tarek Yehya Morad: Routing & Layout (Navigation bar, page structure, routing setup)
- Ibraheem Nasr Mohamed Ahmed: UI Components (ProjectCard, TaskCard, task columns, styling)
- Adel Mohamed Elsawy: State Management & API Integration (Fetching data from API, organizing projects and tasks, LocalStorage)
- Ahmed Mohamed Zainhome: Forms & Validation (Add Project form, Add Task form, input handling and validation)

---

## 📝 Notes

* No backend was used in this project
* Only GET requests were used for fetching data
* UI libraries such as Material UI or Ant Design were not used
* Styling was done using Tailwind CSS

---

## 🌟 Optional Bonus Features Implemented

* Drag & Drop for tasks
* Saving data to LocalStorage

---

## 📎 GitHub Repository

https://github.com/Ahmed123-pu/Task-Management-Dashboard.git
