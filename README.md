# Moiz Ashraf — MERN Stack Portfolio

A full-stack personal portfolio website built with the **MERN Stack** (MongoDB, Express.js, React, Node.js). Features a dark-mode-first developer aesthetic with terminal-inspired animations, contact form with email notifications, and a dynamic projects/skills API.

![MERN Stack](https://img.shields.io/badge/Stack-MERN-00D9FF)
![React](https://img.shields.io/badge/React-18-61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933)

## Features

- **Dark/Light mode** toggle with localStorage persistence
- **Animated terminal typewriter** in hero section
- **Scroll-triggered animations** with Framer Motion
- **Filterable project grid** (All | Frontend | Backend | Fullstack)
- **Skills with animated progress bars** fetched from API
- **Contact form** with Nodemailer email delivery + MongoDB storage
- **Rate limiting** on contact endpoint to prevent spam
- **Fully responsive** — mobile, tablet, and desktop
- **SEO meta tags** via react-helmet-async

## Project Structure

```
portfolio/
├── client/               # React frontend (Vite)
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── pages/        # Page components
│   │   ├── assets/       # Images (add your profile photo here)
│   │   ├── context/      # React context for API data
│   │   ├── data/         # Static content (bio, experience, etc.)
│   │   ├── hooks/        # Custom hooks (theme, scroll, count-up)
│   │   └── utils/        # API utilities
│   └── package.json
├── server/               # Node.js + Express backend
│   ├── routes/           # API route definitions
│   ├── models/           # Mongoose schemas
│   ├── controllers/      # Business logic
│   ├── middleware/       # Validation & error handling
│   ├── data/             # Static fallback data
│   ├── seed/             # Database seeder
│   ├── .env              # Environment variables
│   └── server.js
├── .gitignore
└── README.md
```

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- [MongoDB](https://www.mongodb.com/) (local or [MongoDB Atlas](https://www.mongodb.com/atlas))
- Gmail account with [App Password](https://support.google.com/accounts/answer/185833) (for contact form emails)

## Quick Start

### 1. Clone & Install

```bash
git clone <your-repo-url>
cd portfolio
npm run install:all
```

### 2. Configure Environment

Edit `server/.env`:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/portfolio
EMAIL_USER=semoizashraf175@gmail.com
EMAIL_PASS=your_gmail_app_password
CLIENT_URL=http://localhost:5173
```

> **Note:** The site works without MongoDB (uses static fallback data) and without email configured (logs submissions to console). For full functionality, set up both.

### 3. Seed Database (Optional)

```bash
npm run seed --prefix server
```

### 4. Run Development Server

```bash
npm run dev
```

This starts both servers concurrently:
- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:5000

## API Endpoints

| Method | Endpoint         | Description                    |
|--------|------------------|--------------------------------|
| GET    | `/api/health`    | Health check                   |
| GET    | `/api/projects`  | List projects (optional `?category=`) |
| GET    | `/api/skills`    | List skills grouped by category |
| POST   | `/api/contact`   | Submit contact form            |

### Contact Form Body

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "subject": "Project Inquiry",
  "message": "I'd like to discuss a project..."
}
```

## Customization

### Profile Photo

Replace `client/src/assets/profile-placeholder.svg` with your photo (`.jpg`, `.png`, or `.svg`) and update the import in `client/src/components/About.jsx`.

### CV Download

Place your CV as `client/public/cv.pdf` for the "Download CV" button to work.

### Personal Info

Edit `client/src/data/personalInfo.js` to update name, bio, experience, stats, and social links.

### Projects & Skills

- **With MongoDB:** Run `npm run seed --prefix server` or add via MongoDB directly
- **Without MongoDB:** Edit `server/data/fallbackData.js`

## Production Build

```bash
# Build frontend
npm run build

# Start production server
npm start
```

Serve the `client/dist` folder via Express or deploy frontend to Vercel/Netlify and backend to Railway/Render.

## Tech Stack

**Frontend:** React 18, Vite, TailwindCSS, Framer Motion, Axios, React Router, React Icons, React Toastify

**Backend:** Node.js, Express, MongoDB/Mongoose, Nodemailer, express-validator, express-rate-limit, Helmet, Morgan

## License

MIT © Moiz Ashraf
