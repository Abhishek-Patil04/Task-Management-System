# Task Management System

## Project Description
The Task Management System is a simple MERN stack web application that helps users organize and manage their daily tasks. Users can add, view, complete, and delete tasks.

## Features
- Add new tasks with a title and description.
- View all saved tasks.
- Mark tasks as completed or pending.
- Delete tasks.
- Store task information in MongoDB.

## Technologies Used
- **MongoDB** – Database
- **Express.js** – Backend framework
- **React.js** – Frontend library
- **Node.js** – Server environment
- **CSS** – Styling

## Project Structure
```text
Task-Management-System/
├── client/
│   └── src/
│       ├── App.jsx
│       └── App.css
└── server/
    ├── models/
    │   └── Task.js
    ├── routes/
    │   └── taskRoutes.js
    └── server.js
```

## Installation and Setup

### 1. Clone the repository
```bash
git clone https://github.com/Abhishek-Patil04/Task-Management-System.git
cd Task-Management-System
```

### 2. Setup Backend
```bash
cd server
npm install
```

Create a `.env` file inside the server folder:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Start the backend:
```bash
npm run dev
```

### 3. Setup Frontend
Open another terminal:
```bash
cd client
npm install
npm run dev
```

Open the local URL displayed by Vite, usually `http://localhost:5173`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/tasks | Add a task |
| GET | /api/tasks | View all tasks |
| PUT | /api/tasks/:id | Update a task |
| DELETE | /api/tasks/:id | Delete a task |

## AI Development Experience
Code0 was used as an AI development assistant during the project development process. Its suggestions were reviewed and tested while building the application.

## Author
Abhishek
