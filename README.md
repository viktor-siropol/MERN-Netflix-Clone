# Netflix Clone - Full Stack MERN Application

A feature-rich Netflix clone built with modern web technologies, replicating core functionalities of the popular streaming platform with a focus on performance, scalability, and user experience.

## ✨ Features

- **User Authentication**: Secure JWT-based authentication with email/password
- **Movie Browsing**: Browse movies by categories, genres, and popularity
- **Video Player**: Integrated video player with React Player
- **Responsive Design**: Fully responsive UI built with Tailwind CSS
- **State Management**: Global state with Zustand for optimal performance
- **RESTful API**: Node.js/Express backend with MongoDB
- **Modern UI**: Smooth animations with Framer Motion
- **Carousel Components**: Movie sliders with Swiper.js

## 🛠️ Tech Stack

**Frontend:**
- React 18 + Vite
- Tailwind CSS + Framer Motion
- Zustand (State Management)
- Axios (HTTP Client)
- React Router DOM

**Backend:**
- Node.js + Express
- MongoDB + Mongoose
- JWT Authentication
- Bcrypt.js (Password Hashing)
- Cookie Parser

## 📦 Installation

### Prerequisites
- Node.js 18+ and npm
- MongoDB Atlas account or local MongoDB
- TMDB API key (for movie data)

### Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/netflix-clone-mern.git
cd netflix-clone-mern
```

2. **Installation**
```shell
npm install
cd frontend && npm install
```

3. **Environment Configuration**
Create .env file in the root directory:
```bash
PORT=5000
MONGODB_URI=your_mongodb_connection_string_here
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
NODE_ENV=development
TMDB_API_KEY=your_tmdb_api_key_here
```

4. **Get TMDB API Key**
Visit TMDB API
Create account and request API key
Add key to .env file

5. **🚀 Running the Application**
```bash
# Run both frontend and backend concurrently
npm run full-dev
# Or run separately:
npm run dev          # Backend server
npm run client       # Frontend development
```