# Split-Biller

A full-stack expense splitting application that helps groups track and split expenses efficiently. Create groups, add expenses, and automatically calculate who owes whom with support for equal, percentage, and exact split strategies.

## Tech Stack

### Frontend
- **React 19** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **React Router DOM** - Client-side routing
- **Axios** - HTTP client

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **MongoDB** - Database (via Mongoose)
- **JWT** - Authentication
- **Bcrypt** - Password hashing
- **Nodemailer** - Email notifications
- **CORS** - Cross-origin resource sharing

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- MongoDB database (local or cloud instance like MongoDB Atlas)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd split-biller-fsd
   ```

2. **Install client dependencies**
   ```bash
   cd client
   npm install
   ```

3. **Install server dependencies**
   ```bash
   cd ../server
   npm install
   ```

4. **Set up environment variables**
   
   Create a `.env` file in the `server` directory:
   ```env
   # Server Configuration
   PORT=5000
   NODE_ENV=development

   # MongoDB Connection
   MONGODB_URI=mongodb+srv://your-username:your-password@your-cluster.mongodb.net/split-biller?retryWrites=true&w=majority

   # JWT Authentication
   JWT_SECRET=your-secret-key-for-jwt-tokens
   JWT_EXPIRATION=24h

   # Frontend URL for links
   FRONTEND_URL=http://localhost:5173

   # Email Configuration (Optional)
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_SECURE=false
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASS=your-app-password
   EMAIL_FROM=Split-Biller <your-email@gmail.com>
   ```

5. **Run the application**

   **Start the server:**
   ```bash
   cd server
   npm start
   ```
   Server will run on `http://localhost:5000`

   **Start the client (in a new terminal):**
   ```bash
   cd client
   npm run dev
   ```
   Client will run on `http://localhost:5173`

## Project Structure

```
split-biller-fsd/
├── client/          # React frontend application
│   ├── src/
│   │   ├── components/    # Reusable React components
│   │   ├── pages/         # Page components
│   │   ├── utils/         # Utility functions
│   │   └── ...
│   └── ...
└── server/          # Express backend application
    ├── config/      # Configuration files
    ├── controllers/ # Request handlers
    ├── daos/        # Data access objects
    ├── models/      # MongoDB models
    ├── routes/      # API routes
    ├── services/    # Business logic
    ├── utils/       # Utility functions
    └── ...
```

## Features

- User authentication (register/login)
- Create and manage groups
- Add expenses with multiple split strategies (equal, percentage, exact)
- Track balances and settlements
- Group invitations via email
- Notifications for group activities
- User statistics and dashboard

