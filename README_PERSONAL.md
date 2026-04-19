# Redis Chat Application - Flask & React

A real-time chat application built with Flask backend, React frontend, and Redis for pub/sub messaging. This project demonstrates full-stack development with web-socket communication for instant messaging.

## Project Overview

This is a real-time chat application that showcases:
- **Real-time messaging** between multiple users using Socket.IO and WebSockets
- **Redis pub/sub architecture** for scalable message distribution
- **Multi-room chat** supporting both public and private conversations
- **User authentication** with secure password handling
- **Database agility** using Redis data structures for optimal performance

## Features Implemented

- User Registration & Authentication  
- Real-time chat with multiple rooms  
- Private messaging between users  
- User online/offline status tracking  
- Message history per room  
- React-based responsive UI  
- WebSocket communication via Socket.IO  

## Technical Stack

- **Backend:** Python Flask, Flask-SocketIO, Redis, Bcrypt
- **Frontend:** React, Socket.IO Client
- **Database:** Redis (in-memory data store)
- **Deployment:** Docker support included

## Project Architecture

### Key Components

**Backend (Flask)**
- User management and authentication
- Room creation and management
- Message routing through Redis pub/sub
- Socket.IO event handlers for real-time communication

**Frontend (React)**
- Chat interface
- User list display
- Room navigation
- Real-time message updates

**Redis Data Model**
- Users stored as hash sets: `user:{id}`
- Rooms managed with sorted sets: `room:{id}`
- Online users tracked in sets: `online_users`
- Messages indexed by timestamp for chronological ordering

## What I Learned

- Implementing WebSocket communication for real-time applications
- Redis pub/sub patterns for distributed messaging
- Full-stack development with Flask and React
- Managing user sessions and authentication
- Real-time UI updates with Socket.IO client library

## Installation & Setup

```bash
# Install backend dependencies
pip install -r requirements.txt

# Install frontend dependencies
cd client
npm install
```

## Running the Application

```bash
# Start backend
python app.py

# In another terminal, start frontend
cd client
npm start
```

## Code Quality

- Modular Python code with separated concerns
- React component-based architecture
- Redis commands optimized for performance
- Error handling for socket disconnections and reconnections

## My Contributions

- Full implementation of the Flask backend
- Socket.IO event management and routing
- Redis data structure design and optimization
- Frontend components for chat functionality
- User authentication and session management
- Room and conversation management


