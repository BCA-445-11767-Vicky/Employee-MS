# Employee Management System (EMS)

A full-stack Employee Management System built with React, Vite, Node.js, Express, and MongoDB. The app supports authentication, protected dashboards, employee and department management, salary tracking, leave workflows, and a light/dark theme toggle.

## Highlights

- JWT-based authentication with protected frontend and backend routes
- Admin dashboard for departments, employees, salaries, leave approvals, and user creation
- Employee dashboard for profile access, leave requests, salary view, and password updates
- Support for `admin`, `employee`, and seeded `hr` user roles in the backend
- Modern responsive UI with Tailwind CSS v4, custom styling, and persisted theme preference
- Profile image upload support for employees

## Tech Stack

### Frontend

- React 19
- Vite
- React Router DOM
- Axios
- Tailwind CSS v4
- React Data Table Component
- React Icons

### Backend

- Node.js
- Express 5
- MongoDB
- Mongoose
- JWT
- bcrypt
- multer

## Project Structure

```text
EMS/
|-- Frontend/
|   |-- src/
|   |   |-- components/
|   |   |-- context/
|   |   |-- pages/
|   |   `-- utils/
|   |-- package.json
|   `-- vite.config.js
|-- Server/
|   |-- controllers/
|   |-- DB/
|   |-- middleware/
|   |-- models/
|   |-- routes/
|   |-- index.js
|   |-- userSeed.js
|   `-- package.json
`-- README.md
```

## Main Features

### Admin

- Log in to a protected admin dashboard
- Create users with `admin`, `hr`, or `employee` roles
- Add, edit, list, and delete departments
- Add, edit, list, view, and delete employees
- Upload employee profile images
- Add and view salary records
- Review leave requests and approve or reject them
- View dashboard summary stats

### Employee

- Sign up as an employee
- Log in to a protected employee dashboard
- View personal profile details
- Apply for leave and track status
- View salary details
- Change account password
- Switch between light and dark themes

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB database or MongoDB Atlas connection string

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ems.git
cd EMS
```

### 2. Set up the backend

```bash
cd Server
npm install
```

Create `Server/.env` with:

```env
PORT=3000
MONGODB_URL=your_mongodb_connection_string
JWT_TOKEN=your_jwt_secret
```

Start the backend server:

```bash
npm run dev
```

### 3. Optional: seed an admin user

From the `Server` folder:

```bash
node userSeed.js
```

This creates:

- Email: `admin@gmail.com`
- Password: `admin`

### 4. Set up the frontend

```bash
cd ../Frontend
npm install
npm run dev
```

🔑 API Endpoints (Sample)
Auth
POST /api/auth/login

POST /api/auth/signup

GET /api/auth/verify

Employees
GET /api/employee

POST /api/employee/add

GET /api/employee/:id

Leaves
POST /api/leave/add

GET /api/leave

GET /api/leave/:id

🧪 Future Enhancements
HR role permissions

Email notifications

Dashboard analytics

Pagination & search

File uploads (documents)

🤝 Contributing
Contributions are welcome!
Feel free to fork the repository and submit a pull request.

📄 License
This project is licensed under the MIT License.

👤 Author
Vicky Kumar
BCA Student | Full-Stack Developer

⭐ If you like this project, don’t forget to star the repository!

---

<img width="1920" height="1020" alt="Screenshot 2026-04-06 221931" src="https://github.com/user-attachments/assets/29f10051-83ff-46a4-8ab0-f58bb8345d01" />
<img width="1920" height="1020" alt="Screenshot 2026-04-06 221921" src="https://github.com/user-attachments/assets/73b639fd-eb81-42eb-a971-a8ad38e6daa9" />
<img width="1920" height="1020" alt="Screenshot 2026-04-06 221908" src="https://github.com/user-attachments/assets/cecb4498-0a0b-41c4-bb98-75a54a6e57a4" />
<img width="1920" height="1020" alt="Screenshot 2026-04-06 221855" src="https://github.com/user-attachments/assets/ec4f3699-e210-4b06-a165-1d2f8afca3e5" />
<img width="1920" height="1020" alt="Screenshot 2026-04-06 221838" src="https://github.com/user-attachments/assets/871f9f21-73f1-4a22-9611-89f3f22f2a4b" />
<img width="1920" height="1020" alt="Screenshot 2026-04-06 221825" src="https://github.com/user-attachments/assets/824495ca-ca18-4693-89f8-70b55cc51ba8" />
<img width="1920" height="1020" alt="Screenshot 2026-04-06 221802" src="https://github.com/user-attachments/assets/21a72a57-d5da-46cc-9560-ce6b735a613c" />
<img width="1920" height="1020" alt="Screenshot 2026-04-06 221732" src="https://github.com/user-attachments/assets/39bfba9b-3dc4-4320-80d4-5277a6c25bb8" />
