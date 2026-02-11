📚 Library Management System (LMS)

A full-stack Library Management System built with the MERN Stack (MongoDB, Express, React, Node.js).
This system allows librarians to manage books and students to browse, borrow, and download books.

🚀 Features
👩‍💼 Librarian

Add new books

Update book details

Remove books

Upload downloadable book files (PDF/eBook)

Lend books to students

View all borrowed books

👨‍🎓 Student

Register and login

Browse all available books

Search and filter books

Borrow books (if available)

Download or read books online

Return borrowed books

🏗️ Project Structure
library-management-system/
│
├── backend/               # Node.js + Express API
│   ├── models/            # Database schemas (User, Book, Borrow)
│   ├── controllers/       # Business logic
│   ├── routes/            # API routes
│   ├── middleware/        # Authentication & role protection
│   ├── utils/             # Helper functions
│   └── server.js          # Entry point
│
├── frontend/              # React application
│   ├── components/        # Reusable UI components
│   ├── pages/             # Application pages
│   ├── services/          # API calls
│   ├── context/           # Global state management
│   └── App.js
│
└── README.md

🛠️ Tech Stack
Frontend

React

React Router

Axios

TailwindCSS (optional)

Backend

Node.js

Express.js

MongoDB

Mongoose

JWT Authentication

bcrypt (password hashing)

🔐 Authentication & Authorization

JWT-based authentication

Role-based access control:

Librarian

Student

Protected routes using middleware

📦 Installation & Setup
1️⃣ Clone the repository
git clone https://gitlab.com/your-username/library-management-system.git
cd library-management-system

2️⃣ Backend Setup
cd backend
npm install


Create a .env file inside backend/:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key


Run backend:

npm run dev

3️⃣ Frontend Setup
cd frontend
npm install
npm start

📊 Database Models
User

name

email

password (hashed)

role (librarian / student)

Book

title

author

description

category

totalCopies

availableCopies

fileUrl

Borrow

bookId

studentId

borrowedDate

returnDate

status

🔄 System Flow
Librarian Flow

Login → Dashboard → Manage Books → Lend Books → Monitor Borrowed Books

Student Flow

Login → Browse Books → Borrow/Download → Return Books

🌟 Future Improvements

Overdue notifications

Admin dashboard analytics

Book rating system

Pagination & advanced filtering

Deployment to cloud (Render, Vercel, AWS)

📄 License

This project is built for educational and internship purposes.

👨‍💻 Author

NIYOGUSHIMWA Honore
MERN Stack Developer