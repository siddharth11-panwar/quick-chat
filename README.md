# QuickChat 💬

QuickChat is a real-time chat application built to make conversations fast, simple, and smooth. The goal was to create something that feels like modern messaging apps — instant updates, clean UI, and reliable backend handling while keeping the codebase easy to understand.

This project helped me understand how real-time systems actually work behind the scenes, especially with WebSockets.

## Features

- Real-time messaging using Socket.IO
- Secure user authentication with JWT
- One-to-one chat with persistent message storage in MongoDB  
- Image sharing support using Cloudinary integration  
- Responsive UI with a backend structure (routes, controllers, middleware)  

## Why I built this

I wanted to go beyond basic CRUD apps and build something that actually feels “live”. Chat apps are a perfect way to understand:

- Real-time communication  
- State synchronization between users  
- Backend architecture
- Handling multiple users concurrently  

## 🛠 Tech Stack

**Frontend:**  React, Vite, Tailwind CSS, Axios  

**Backend:** Node.js, Express.js, Socket.IO  

**Database:** MongoDB, Mongoose  

**Authentication:** JWT, bcrypt (password hashing)  

**Other Tools & Utilities:** 
Cloudinary, dotenv (environment variables), CORS, Nodemon(development) 

## Screenshots

### Login / Signup
![Login](./screenshots/login.png)

### Chat Interface
![Chat](./screenshots/chat.png)

### Profile Details
![Users](./screenshots/users.png)

## How it works

- When a user logs in, the server issues a JWT, which the client sends with every request  
- Socket.IO establishes a persistent connection between client and server  
- When a message is sent:  
  - It is sent to the server through the REST API  
  - Stored in the database  
  - Instantly delivered to the receiver over Socket.IO  
- If the receiver is offline, messages are fetched when they return and open the chat

## Run locally

Create `server/.env`:

```
MONGODB_URI=
JWT_SECRET=
SESSION_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
FRONTEND_URL=http://localhost:5173
PORT=5001
```

Create `client/.env`:

```
VITE_BACKEND_URL=http://localhost:5001
```

Start the backend:

```
cd server
npm install
npm run server
```

In a second terminal, start the frontend:

```
cd client
npm install
npm run dev
```

## Deployment

- Frontend → Vercel
- Backend → Render

## Final thoughts

This project was a big step forward for me in understanding how real-time applications actually work. It’s not just about sending messages — it’s about managing connections, syncing data, and making everything feel instant.

