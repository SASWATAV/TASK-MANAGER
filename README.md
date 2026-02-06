# Task Manager Web Application

The Task Manager Web Application is a full-stack project developed as part of a Full Stack Development Internship.  
It allows users to create, view, and delete tasks with status tracking using a RESTful backend and MongoDB for persistent storage.

---

##  Features

- Create tasks with title, description, and status
- View all tasks in real time
- Delete tasks
- Task status support (Pending / Completed)
- Responsive and user-friendly UI
- Persistent data storage using MongoDB

---

##  Tech Stack

### Frontend
- HTML
- CSS (Flexbox & Grid)
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB
- Mongoose

---

##  Project Structure

```
taskManager/
 ├── server.js
 ├── api/
 │    └── tasks.js
 ├── models/
 │    └── Task.js
 ├── frontend/
 │    ├── index.html
 │    ├── style.css
 │    └── script.js
 ├── package.json
 └── README.md
```

---

##  How to Run the Project Locally

### 1. Install dependencies
```bash
npm install
```

### 2. Start MongoDB
Ensure MongoDB service is running on:
```
mongodb://127.0.0.1:27017
```

### 3. Start backend server
```bash
node server.js
```

Backend will run on:
```
http://localhost:5000
```

### 4.Run frontend
Open the frontend using:
```
frontend/index.html
```
(Recommended: use VS Code Live Server)

---

## API Endpoints

| Method | Endpoint        | Description           |
|--------|-----------------|-----------------------|
| GET    | /tasks          | Fetch all tasks       |
| POST   | /tasks          | Create a new task     |
| PUT    | /tasks/:id      | Update a task         |
| DELETE | /tasks/:id      | Delete a task         |

---

##  Database Information

- **Database Name:** taskdb  
- **Collection Name:** tasks  

Each task document contains:
- title
- description
- status
- createdAt
- updatedAt

---

##  Notes

- Frontend communicates with backend using Fetch API
- Backend follows REST API principles
- MongoDB is used for persistent data storage
- Project follows clean separation of frontend and backend

---

##  Author

  SASWATA CHAKRABORTY
