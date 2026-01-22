# Swiggy-like Reel App

A Swiggy-inspired reel app built with React frontend and Node.js backend, featuring vertical video feeds, user authentication, and food partner interactions.

## Features

- **Vertical Video Feeds**: Scroll through reels with smooth transitions and 9:16 aspect ratio on desktop.
- **User Authentication**: Login and register as users or food partners.
- **Food Partner Profiles**: Create and manage food listings with video content.
- **Interactive Reels**: Like, save, and comment on videos.
- **Responsive Design**: Optimized for both mobile and desktop viewing.

## Tech Stack

### Frontend
- React (Vite)
- CSS Modules
- React Router

### Backend
- Node.js
- Express.js
- MongoDB (via Mongoose)
- JWT Authentication
- Multer for file uploads

## Setup Instructions

### Prerequisites
- Node.js (v16 or higher)
- MongoDB
- Git

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/mahanandhi-abhiram-22/Swiggy-like-reel-app.git
   cd swiggy-reel-app
   ```

2. Install backend dependencies:
   ```bash
   cd backend
   npm install
   ```

3. Install frontend dependencies:
   ```bash
   cd ../frontend
   npm install
   ```

4. Set up environment variables:
   - Create a `.env` file in the `backend` directory with:
     ```
     PORT=5000
     MONGODB_URI=your_mongodb_connection_string
     JWT_SECRET=your_jwt_secret
     ```

5. Start the backend:
   ```bash
   cd backend
   npm start
   ```

6. Start the frontend (in a new terminal):
   ```bash
   cd frontend
   npm run dev
   ```

7. Open your browser to `http://localhost:5173` (or the port shown by Vite).

## Usage

- Register as a user or food partner.
- Upload videos and create food listings as a food partner.
- Browse and interact with reels in the feed.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a pull request.

## License

This project is open source and available under the [MIT License](LICENSE).
