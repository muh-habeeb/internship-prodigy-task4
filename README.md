# Task 4 - Caching with Redis & Admin Features

## Overview
An advanced Express.js application with MongoDB, JWT authentication, and Redis caching. This project introduces performance optimization through Redis caching and dedicated admin management features for user administration.

## Features
- **JWT Authentication** - Secure token-based authentication
- **Redis Caching** - In-memory caching for improved performance
- **Admin Management** - Dedicated admin controllers for user management
- **Cache Management** - Set, get, delete, and pattern-based cache operations
- **Role-Based Access** - Admin-only protected routes
- **Password Hashing** - Bcrypt for secure password storage
- **Email Validation** - Format and uniqueness validation
- **User Management** - Full CRUD operations with caching

## Tech Stack
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM (Object Data Modeling)
- **Redis** - In-memory data store for caching
- **JWT (jsonwebtoken)** - Authentication tokens
- **Bcrypt/Bcryptjs** - Password hashing
- **Cookie-Parser** - HTTP cookie parsing
- **Dotenv** - Environment variable management

## Getting Started

### Prerequisites
- Node.js installed
- MongoDB instance running
- Redis server running locally or remotely
- `.env` file configured

### Installation
```bash
pnpm install
# or
npm install
```

### Environment Setup
Create a `.env` file:
```
MONGO_URI=mongodb://localhost:27017/user-cache
PORT=5000
JWT_SECRET=your_jwt_secret_key_here
JWT_DOMAIN=localhost
NODE_ENV=development
REDIS_HOST=localhost
REDIS_PORT=6379
```

### Run Development Server
```bash
pnpm dev
# or
npm run dev
```
Server runs on `http://localhost:5000`

## API Endpoints

### Public Routes
- `POST /api/users/register` - Register new user
- `POST /api/users/login` - Login user

### User Routes (Protected)
- `GET /api/users` - Get all users (with caching)
- `GET /api/users/:id` - Get user by ID
- `PUT /api/users/:id` - Update user profile
- `DELETE /api/users/:id` - Delete own account

### Admin Routes (Admin Only)
- `PUT /api/users/admin/:id` - Admin update user by ID
- `DELETE /api/users/admin/:id` - Admin delete user by ID

## Caching Strategy

### Cache Operations
```javascript

setCache(key, value, expiration)      // Set cache with expiration (default 3600s)
getCache(key)                         // Get cached value
deleteCache(key)                      // Delete specific cache
deleteCacheByPattern(pattern)         // Delete cache by pattern (e.g., "users:*")
clearAllCache()                       // Clear all cache
```

### Cache Implementation
- User data is cached with pattern-based keys
- Cache is automatically cleared on user updates/deletions
- Configurable expiration time (default 1 hour)
- Pattern-based cache invalidation for consistency

## Project Structure
```
root/
├── index.js                          # Main server file
├── controller/
│   ├── user.controller.js            # User CRUD logic
│   ├── admin/
│   │   └── adminController.js        # Admin management functions
│   └── utils/
│       ├── cacheManger.js            # Cache operations
│       ├── emailValidator.js         # Email validation
│       ├── hashPassword.js           # Password hashing
│       └── jwt.js                    # JWT utilities
├── middleware/
│   └── authMIddleware.js             # JWT verification & authorization
├── models/
│   └── userModel.js                  # Mongoose user schema
├── db/
│   └── connectDb.js                  # MongoDB connection
├── routes/
│   └── userRoute.js                  # API routes
└── utils/
    └── redis.js                      # Redis client configuration
```

## Performance Features
- ✅ Redis in-memory caching for fast data retrieval
- ✅ Pattern-based cache invalidation
- ✅ Configurable cache expiration
- ✅ Automatic cache cleanup on updates
- ✅ Reduced database queries

## Security Features
- ✅ JWT authentication with token expiration
- ✅ HTTP-only secure cookies
- ✅ Password hashing with bcrypt
- ✅ Role-based admin access control
- ✅ Email validation and uniqueness
