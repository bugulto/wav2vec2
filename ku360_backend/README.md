# KU360 Backend API

This repository contains the Node.js/Express backend for the KU360 application. It serves as the RESTful API for handling user authentication, profile management, exams/notices scraping, and integration with the Supabase PostgreSQL database.

## 🚀 Tech Stack

- **Runtime Environment:** Node.js
- **Framework:** Express.js
- **Database:** PostgreSQL (hosted on Supabase)
- **Authentication:** JSON Web Tokens (JWT) & bcrypt
- **File Uploads:** express-fileupload & Cloudinary integration
- **Email/OTP:** Nodemailer (via Gmail App Passwords)

## 📁 Project Structure

```
ku360_backend/
├── config/         # Configuration files (Database, APIs)
├── controllers/    # Route handler logic
├── database/       # Database connection setup
├── middlewares/    # Custom Express middlewares (Auth, Uploads)
├── queries/        # SQL queries or ORM functions
├── routes/         # Express route definitions
├── utils/          # Utility and helper functions
├── server.js       # Application entry point
└── package.json    # Project dependencies and scripts
```

## 🛠️ Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

You will need the following installed on your machine:
- [Node.js](https://nodejs.org/) (v16 or higher recommended)
- [npm](https://npmjs.com/) (comes with Node.js)
- A PostgreSQL database (or a Supabase project)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/ku360_backend.git
   cd ku360_backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up Environment Variables:**
   Create a `.env` file in the root directory based on the provided `.env.example`:
   ```bash
   cp .env.example .env
   ```
   Open the `.env` file and replace the placeholder values with your actual credentials. **Never commit your `.env` file to version control.**

4. **Start the Development Server:**
   ```bash
   npm run dev
   ```
   The server will start running on your configured port (default is 5000) using `nodemon` for auto-reloading.

## 🛡️ Security

- **Environment Variables:** All secrets like `DB_URI`, `JWT_SECRET`, and `API_KEY` are stored in `.env` and are safely ignored by `.gitignore`.
- **CORS:** Cross-Origin Resource Sharing is enabled for frontend access.

## 📝 License

This project is licensed under the ISC License.
