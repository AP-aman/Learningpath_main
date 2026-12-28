# 🚀 LearningPath – Personalized Learning Platform

LearningPath is a web-based learning platform designed to help users manage their learning journey, track progress, build daily learning habits, and improve their skills through a structured learning experience.

## 🌐 Live Demo

- 🚀 **Frontend (Vercel):** [https://learningpath-main.vercel.app/](https://learningpath-main.vercel.app/)
- ⚙️ **Backend API (Render):** [https://learningpath-main.onrender.com](https://learningpath-main.onrender.com)

> *Note: The backend is hosted on Render's free tier, so the first request after inactivity may take ~50 seconds to wake up.*

---

## ✨ Features

- **User Registration:** Create an account using name, email, and password.
- **User Login:** Secure authentication using email and password.
- **JWT Authentication:** Token-based authentication with 30-day expiry.
- **Secure Cookies:** HTTP-only cookies for authentication token storage.
- **User Profile Management:** Update user information and learning progress.
- **Learning Streak:** Track daily learning activity and maintain consistency.
- **Skill Management:** Manage learning-related skills through REST APIs.
- **Protected Backend:** Authentication and authorization support.

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Frontend | React 18.2 |
| Language | JavaScript |
| Frontend Setup | Create React App |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT |
| Password Security | bcryptjs |
| API Architecture | REST API |
| Middleware | CORS, dotenv, Morgan |

## 📁 Project Structure

```text
Learningpath_main/
│
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   ├── routes/
│   ├── utils/
│   │   └── generateToken.js
│   ├── server.js
│   └── package.json
│
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/AP-aman/Learningpath_main.git
cd Learningpath_main
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder.

**Backend Environment Variables:**

```env
PORT=5000
NODE_ENV=development
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_secret_key
CLIENT_URL=http://localhost:3000
```

### 3. Start Backend Server

For development:

```bash
npm run dev
```

For production:

```bash
npm start
```

Backend runs on:

```text
http://localhost:5000
```

### 4. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend folder.

**Frontend Environment Variables:**

```env
REACT_APP_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm start
```

Frontend runs on:

```text
http://localhost:3000
```

## 🔐 Authentication & Security

LearningPath implements secure authentication using:

- JSON Web Tokens (JWT).
- bcryptjs for password hashing.
- HTTP-only cookies for token storage.
- Credential-enabled frontend API requests.
- CORS configuration for frontend-backend communication.

JWT tokens have a configured expiry of 30 days.

**Security Note:** Never upload `.env` files, database credentials, or JWT secrets to GitHub.

## 🌐 API Overview

Base URL:

```text
http://localhost:5000
```

| API Endpoint | Description |
|---|---|
| `/` | Backend server status |
| `/api/users` | User-related APIs |
| `/api/skills` | Skill-related APIs |

## 🗄️ Database Configuration

The project uses MongoDB with Mongoose for database connectivity and data management.

The MongoDB connection is configured in:

```text
backend/config/db.js
```

Provide a valid MongoDB connection string through `MONGO_URI`.

## 📸 Screenshots

### Home Page
<img width="1897" height="916" alt="Screenshot 2026-12-29 023848" src="https://github.com/user-attachments/assets/2bc99624-8507-46ce-b426-74cbc9f87de1" />



### Login Page
<img width="1901" height="892" alt="Screenshot 2026-12-29 024254" src="https://github.com/user-attachments/assets/7e5cc2ae-d3ca-46fb-9b06-1f8f41e9db93" />


### Dashboard
![Dashboard](<github-generated-image-url>)
## 🚀 Future Enhancements

- Enhanced learning analytics.
- Personalized learning recommendations.
- Improved dashboard experience.
- Additional skill-tracking features.

## 👨‍💻 Author

**Aman Puri**  
- GitHub: [@AP-aman](https://github.com/AP-aman)

---

⭐ If you find this project interesting, consider giving it a star on GitHub!

