# SwipeMate

A full-stack swipe-based matchmaking and chat platform built with the MERN ecosystem.

## Resume Project Summary

**SwipeMate** is a real-time social matchmaking web app where users create profiles, swipe to like/dislike, get matched on mutual likes, and chat instantly.

### Key Highlights

- Designed and built a complete full-stack application with authentication, profile management, matching logic, and messaging.
- Implemented secure JWT-based auth using HTTP-only cookies and protected backend routes.
- Built swipe flows with preference-aware profile filtering (gender and gender preference matching).
- Added real-time events for new matches and incoming messages using Socket.IO.
- Integrated Cloudinary for profile image upload and delivery.

## Features

- User signup, login, and logout
- JWT authentication and route protection
- Edit profile with image upload
- Swipe right/left interactions
- Mutual match detection
- Match listing sidebar
- Real-time chat between matched users
- Live socket notifications for new matches/messages
- Responsive UI (desktop + mobile)

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, DaisyUI, Zustand, Axios, React Router
- **Backend:** Node.js, Express.js, MongoDB (Mongoose), Socket.IO, JWT, Cookie Parser
- **Media:** Cloudinary
- **Build/Deploy Ready:** Single Node server serves API and client build in production

## Architecture

- `client/`: React frontend
- `api/`: Express API, auth, matching, chat, socket server
- MongoDB stores users, likes/dislikes/matches, and messages
- Socket.IO handles real-time communication between online users

## Local Setup

### 1. Clone and install dependencies

```bash
git clone <your-repo-url>
cd SwipeMate
npm install
npm install --prefix client
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=5000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLIENT_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### 3. Run in development

Backend:

```bash
npm run dev
```

Frontend (new terminal):

```bash
cd client
npm run dev
```

### 4. Production build

```bash
npm run build
npm start
```

## Scripts

- `npm run dev` - starts backend server with nodemon
- `npm run build` - installs deps and builds frontend bundle
- `npm start` - runs backend server
- `npm run dev --prefix client` - starts Vite frontend

## Author

**Sakshi Singh**  
Email: **sak2272003@gmail.com**

---

If you are using this project in a resume/portfolio, keep this section:

**Role:** Full-Stack Developer  
**Project Type:** Real-time MERN Web Application  
**Focus Areas:** Authentication, realtime systems, state management, REST APIs, responsive UI
# SwipeMate
