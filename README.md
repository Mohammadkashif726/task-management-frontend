# Task Management System – Frontend

This is the frontend of the Task Management System implemented using React and Redux (traditional).


## Technologies Used
- React 19
- Traditional Redux
- Redux Thunk
- React Router v6
- Axios
- Bootstrap 5


## Features
- Client List Page → table with client names, project count, "View Projects" button
- Client Detail Page → shows client, projects, tasks grouped by status (To Do / Doing / Done)
- Task Management → tasks displayed with title, assignee, overdue status + dropdown to update status
- Custom Hooks:
  - `useClients` → fetch and manage clients
  - `useTaskActions` → update task status and manage tasks
- Business logic handled in Redux actions/thunks & hooks
- React Router for navigation between Client List → Client Detail

---

## Frontend Setup Instructions (Commands)

### Prerequisites
- Node.js & npm

### Step 1: Clone the repository
Run:npm install 
Run:npm start