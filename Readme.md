# Forest Department Conservation System - Environmental Management Platform

<div align="center">

![Forest Conservation Logo](https://img.shields.io/badge/Forest-Conservation-2d5016?style=for-the-badge&logo=tree&logoColor=white)

**A Modern Environmental Conservation & Information Management Platform**

</div>

A comprehensive full-stack environmental conservation system built with React (Vite.js), Node.js, Express, and MongoDB. The Forest Department Conservation System provides a complete solution for managing conservation articles, wildlife events, publications, awards, and public inquiries, featuring separate user and admin dashboards with real-time updates.

<br>

## 📋 Table of Contents

| Section | Link |
|---------|------|
| About | [About](#about) |
| Features | [Features](#features) |
| Tech Stack | [Tech Stack](#tech-stack) |
| Architecture | [Architecture](#architecture) |
| User Roles | [User Roles](#user-roles) |
| Pages | [Pages](#pages) |
| Installation | [Installation](#installation) |
| Configuration | [Configuration](#configuration) |
| API Documentation | [API Documentation](#api-documentation) |
| Database Schema | [Database Schema](#database-schema) |
| Usage | [Usage](#usage) |
| Contributing | [Contributing](#contributing) |
| License | [License](#license) |

## 📖 About

The Forest Department Conservation System is a full-stack environmental management platform designed to streamline conservation efforts and public engagement. The system features a modern React-based frontend with Tailwind CSS, backed by a robust Node.js/Express backend with real-time WebSocket communication. It supports multiple user roles including Admin and User, each with dedicated dashboards and specific functionalities.

The system enables environmental organizations to:
- Publish and manage conservation articles and research
- Organize and promote wildlife events and initiatives
- Share scientific publications and reports
- Showcase environmental awards and achievements
- Manage public inquiries and engagement
- Provide newsletter subscription services
- Deliver real-time content updates via WebSocket

## ✨ Features

### Core Functionality
- **Multi-role Authentication & Authorization** with JWT
- **Article Management System** with rich text editor (TipTap/Quill)
- **Events Management** with categorization and habitat tracking
- **Publications System** with author profiles and categories
- **Awards Gallery** with image galleries
- **Real-time Updates** via WebSocket (Socket.IO)
- **Contact & Inquiry System** for public engagement
- **Newsletter Subscription** management
- **Responsive Landing Page** with modern animations (AOS, Framer Motion)

### Advanced Features
- **Rich Text Editing** with TipTap and React Quill
- **Image Upload** with Cloudinary integration
- **Content Status Management** (draft/published/pending)
- **Category Management** for articles and events
- **Role-based Dashboards** for users and admins
- **Protected Routes** with authentication guards
- **RESTful API Architecture** for easy integration
- **Rate Limiting** for API security
- **Comprehensive Admin Panel** for system management
- **Interactive Maps** with Leaflet integration
- **Content Sanitization** with DOMPurify and sanitize-html
- **Logging System** with Winston

## 🛠 Tech Stack

### Backend
| Technology | Description |
|------------|-------------|
| **Node.js** | JavaScript runtime environment |
| **Express.js** | Web application framework |
| **MongoDB** | NoSQL database |
| **Mongoose** | MongoDB ODM |
| **JWT** | Token-based authentication |
| **bcryptjs** | Password hashing |
| **Multer** | File upload handling |
| **Cloudinary** | Cloud image storage and management |
| **Socket.IO** | Real-time WebSocket communication |
| **Winston** | Logging framework |
| **Helmet** | Security middleware |
| **express-rate-limit** | API rate limiting |
| **node-cache** | In-memory caching |

### Frontend
| Technology | Description |
|------------|-------------|
| **React 18** | UI library |
| **Vite.js** | Build tool and development server |
| **React Router** | Client-side routing |
| **Axios** | HTTP client |
| **Tailwind CSS** | Utility-first CSS framework |
| **TipTap** | Rich text editor |
| **React Quill** | Alternative rich text editor |
| **Framer Motion** | Animation library |
| **AOS** | Scroll animations |
| **Leaflet** | Interactive maps |
| **React Hot Toast** | Toast notifications |
| **Lucide React** | Icon library |
| **Swiper** | Touch slider component |
| **DOMPurify** | HTML sanitization |

### Development Tools
- **VS Code** - IDE
- **MongoDB Compass** - Database management
- **Postman** - API testing
- **Git** - Version control
- **Nodemon** - Development server
- **ESLint** - Code linting

## 🏗 Architecture

The system follows a layered architecture pattern with real-time communication:

```
┌─────────────────────┐    ┌─────────────────────┐
│      Frontend       │    │       Backend       │
│    (React + JS)     │◄──►│   (Express.js)      │
├─────────────────────┤    ├─────────────────────┤
│ • Components        │    │ • Controllers       │
│ • Services (API)    │    │ • Middleware        │
│ • Context (Auth)    │    │ • Models            │
│ • Routing           │    │ • Routes            │
│ • State Management  │    │ • Utils             │
└─────────────────────┘    └─────────────────────┘
         │                          │
         └──────────┬───────────────┘
                    │
         ┌──────────▼──────────┐
         │   WebSocket (IO)    │
         │  Real-time Updates  │
         └─────────────────────┘
                    │
         ┌──────────▼──────────┐
         │      MongoDB        │
         │      Database       │
         └─────────────────────┘
                    │
         ┌──────────▼──────────┐
         │    Cloudinary       │
         │   Image Storage     │
         └─────────────────────┘
```

### Project Structure

```
final of final/
├── project/                       # React Frontend
│   └── src/
│       ├── Admin/                 # Admin Dashboard
│       │   ├── layouts/           # Admin layouts
│       │   ├── main/              # Main admin pages
│       │   └── pages/             # Admin management pages
│       ├── User/                  # User Interface
│       │   ├── main/              # Main user pages
│       │   └── pages/             # User detail pages
│       ├── auth/                  # Authentication pages
│       ├── components/            # Reusable components
│       ├── context/               # Context providers
│       ├── api/                   # API service layer
│       ├── utils/                 # Utility functions
│       └── others/                # Additional features
│
└── server/                        # Node.js Backend
    ├── config/                    # Database & app configuration
    ├── controllers/               # Business logic
    │   ├── articleController.js
    │   ├── eventsController.js
    │   ├── publicationController.js
    │   ├── awardController.js
    │   ├── inquiryController.js
    │   ├── authController.js
    │   ├── userController.js
    │   ├── adminController.js
    │   ├── categoryController.js
    │   ├── articleCategoryController.js
    │   ├── featureController.js
    │   ├── slideController.js
    │   └── subscriptionController.js
    ├── middleware/                # Auth, Error, Upload
    ├── models/                    # Mongoose schemas
    │   ├── User.js
    │   ├── Article.js
    │   ├── events.js
    │   ├── Publication.js
    │   ├── Award.js
    │   ├── Inquiry.js
    │   ├── Category.js
    │   ├── ArticleCategory.js
    │   ├── Feature.js
    │   ├── Slide.js
    │   ├── Subscription.js
    │   └── Notification.js
    ├── routes/                    # API routing
    ├── uploads/                   # Local file storage
    └── utils/                     # Utility functions
```

## 👥 User Roles

### 1. **Admin**
- System-wide management and oversight
- Manage all articles (create, edit, delete, publish)
- Manage all events with categorization
- Manage publications with author profiles
- Manage awards and image galleries
- Manage categories for articles and events
- Manage hero slides and featured content
- Review and respond to inquiries
- Approve/reject content submissions
- Access to comprehensive analytics dashboard
- Real-time content publishing

### 2. **User (Public)**
- Browse published articles and conservation content
- View wildlife events and initiatives
- Access scientific publications and reports
- Explore awards and achievements
- Submit inquiries and contact forms
- Subscribe to newsletters
- View detailed content pages
- Access interactive maps and features
- Receive real-time content updates

## 📄 Pages

### User Interface

| Page | Description |
|------|-------------|
| **Home** | Landing page with hero slides, features, initiatives, and latest content |
| **Articles** | Browse conservation articles with filtering and search |
| **Article Detail** | Full article view with rich content and media |
| **Events** | Wildlife events listing with categories and habitats |
| **Event Detail** | Detailed event information with descriptions and media |
| **Publications** | Scientific publications and reports library |
| **Publication Detail** | Full publication view with author information |
| **Awards** | Environmental awards and achievements gallery |
| **About** | Organization information and mission |
| **Contact** | Contact form and inquiry submission |
| **Initiatives** | Conservation initiatives and programs |
| **Login/Register** | User authentication pages |
| **User Profile** | User account management |
| **User Inquiries** | View submitted inquiries and responses |

### Admin Dashboard

| Page | Description |
|------|-------------|
| **Admin Dashboard** | Comprehensive analytics and overview |
| **Articles Manager** | Create, edit, delete, and publish articles |
| **Events Manager** | Manage wildlife events and categories |
| **Publications Manager** | Manage scientific publications |
| **Awards Manager** | Manage awards and image galleries |
| **Categories Manager** | Manage event categories |
| **Article Categories** | Manage article categorization |
| **Features Manager** | Manage featured content |
| **Hero Slides Manager** | Manage homepage hero slides |
| **Inquiries Manager** | Review and respond to public inquiries |

## 🚀 Installation

### Prerequisites
- Node.js 16+ and npm
- MongoDB (local or Atlas)
- Git
- Cloudinary account (for image uploads)

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone [repository-url]
   cd "final of final"
   ```

2. **Navigate to server directory**
   ```bash
   cd server
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Create environment file**
   ```bash
   # Create .env file with:
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/forest-conservation
   JWT_SECRET=your_jwt_secret_key
   NODE_ENV=development
   VITE_FRONTEND_URL=http://localhost:5173
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   ```

5. **Run the server**
   ```bash
   npm run dev
   ```

### Frontend Setup

1. **Navigate to project directory**
   ```bash
   cd project
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create environment file**
   ```bash
   # Create .env file with:
   VITE_API_URL=http://localhost:5000/api
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```

5. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:5000
   - Health Check: http://localhost:5000/health

## ⚙️ Configuration

### Environment Variables

**Backend (.env)**
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/forest-conservation
JWT_SECRET=your_super_secret_jwt_key_min_32_chars
NODE_ENV=development
VITE_FRONTEND_URL=http://localhost:5173

# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

**Frontend (.env)**
```env
VITE_API_URL=http://localhost:5000/api
```

**Frontend Configuration**
API base URL is configured in `project/src/api/`:
```javascript
const API_URL = import.meta.env.VITE_API_URL || "http://localhost:5000/api";
```

## 📚 API Documentation

### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register` | Register new user | No |
| POST | `/api/auth/login` | User login | No |

### Article Management

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/articles` | List all published articles | No |
| GET | `/api/articles/:id` | Get single article | No |
| POST | `/api/articles` | Create article | Admin |
| PUT | `/api/articles/:id` | Update article | Admin |
| DELETE | `/api/articles/:id` | Delete article | Admin |
| PUT | `/api/articles/:id/publish` | Publish article | Admin |

### Events Management

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/events` | List all published events | No |
| GET | `/api/events/:id` | Get single event | No |
| POST | `/api/events` | Create event | Admin |
| PUT | `/api/events/:id` | Update event | Admin |
| DELETE | `/api/events/:id` | Delete event | Admin |
| PUT | `/api/events/:id/publish` | Publish event | Admin |

### Publications Management

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/publications` | List all publications | No |
| GET | `/api/publications/:id` | Get single publication | No |
| POST | `/api/publications` | Create publication | Admin |
| PUT | `/api/publications/:id` | Update publication | Admin |
| DELETE | `/api/publications/:id` | Delete publication | Admin |

### Awards Management

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/awards` | List all awards | No |
| GET | `/api/awards/:id` | Get single award | No |
| POST | `/api/awards` | Create award | Admin |
| PUT | `/api/awards/:id` | Update award | Admin |
| DELETE | `/api/awards/:id` | Delete award | Admin |

### Inquiry Management

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/inquiries` | List all inquiries | Admin |
| GET | `/api/inquiries/user` | Get user's inquiries | User |
| POST | `/api/inquiries` | Submit inquiry | No |
| PUT | `/api/inquiries/:id` | Update inquiry status | Admin |
| DELETE | `/api/inquiries/:id` | Delete inquiry | Admin |

### Category Management

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/categories` | List all categories | No |
| POST | `/api/categories` | Create category | Admin |
| PUT | `/api/categories/:id` | Update category | Admin |
| DELETE | `/api/categories/:id` | Delete category | Admin |

### Article Category Management

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/articleCategories` | List all article categories | No |
| POST | `/api/articleCategories` | Create article category | Admin |
| PUT | `/api/articleCategories/:id` | Update article category | Admin |
| DELETE | `/api/articleCategories/:id` | Delete article category | Admin |

### Features & Slides

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/features` | List all features | No |
| POST | `/api/features` | Create feature | Admin |
| PUT | `/api/features/:id` | Update feature | Admin |
| DELETE | `/api/features/:id` | Delete feature | Admin |
| GET | `/api/slides` | List all hero slides | No |
| POST | `/api/slides` | Create slide | Admin |
| PUT | `/api/slides/:id` | Update slide | Admin |
| DELETE | `/api/slides/:id` | Delete slide | Admin |

### Newsletter Subscription

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/subscriptions` | Subscribe to newsletter | No |
| GET | `/api/subscriptions` | List all subscriptions | Admin |
| DELETE | `/api/subscriptions/:id` | Unsubscribe | Admin |

### User Management

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/users/profile` | Get user profile | User |
| PUT | `/api/users/profile` | Update user profile | User |

### Admin Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/admin/stats` | Get system statistics | Admin |
| GET | `/api/admin/users` | List all users | Admin |

## 🗄️ Database Schema

### Collections

| Collection | Key Fields | Description |
|------------|------------|-------------|
| **users** | name, email, password (hashed), isAdmin, timestamps | User accounts and authentication |
| **articles** | title, description, content, image, video, category, status, createdBy (ref), publishDate, timestamps | Conservation articles and blog posts |
| **events** | name, title, status, habitat, category, image, excerpt, description, video, createdBy (ref), publishDate, timestamps | Wildlife events and initiatives |
| **publications** | title, summary, content, image, category, status, createdBy (name, title, avatar), publishDate, timestamps | Scientific publications and reports |
| **awards** | name, image, galleryImages[], timestamps | Environmental awards and achievements |
| **inquiries** | name, email, message, status (pending/resolved/closed), userId (ref), timestamps | Public inquiries and contact submissions |
| **categories** | name, description, timestamps | Event categories |
| **articlecategories** | name, description, timestamps | Article categories |
| **features** | title, description, icon, image, timestamps | Featured content and highlights |
| **slides** | title, subtitle, image, link, order, timestamps | Homepage hero slides |
| **subscriptions** | email, timestamps | Newsletter subscriptions |
| **notifications** | userId (ref), message, type, read, timestamps | User notifications |

### Relationships
- Articles reference Users (createdBy)
- Events reference Users (createdBy)
- Inquiries reference Users (userId)
- Notifications reference Users (userId)

### Status Enums
- **Content Status**: `draft`, `published`, `pending`
- **Inquiry Status**: `pending`, `resolved`, `closed`

## 📖 Usage

### For Administrators

1. **Login** with admin credentials at `/login`
2. **Access Admin Dashboard** at `/admin/dashboard`
3. **Manage Articles** - Create conservation articles with rich text editor
4. **Manage Events** - Add wildlife events with categories and habitats
5. **Manage Publications** - Upload scientific publications with author info
6. **Manage Awards** - Showcase environmental achievements
7. **Manage Categories** - Organize content with custom categories
8. **Review Inquiries** - Respond to public inquiries
9. **Manage Hero Slides** - Update homepage carousel
10. **Publish Content** - Approve and publish pending submissions
11. **Real-time Updates** - Content updates broadcast via WebSocket

### For Users

1. **Browse** the landing page to explore conservation content
2. **Read Articles** - Access conservation articles and research
3. **View Events** - Discover wildlife events and initiatives
4. **Access Publications** - Read scientific publications and reports
5. **Explore Awards** - View environmental achievements
6. **Submit Inquiries** - Use the contact form for questions
7. **Subscribe** - Sign up for newsletter updates
8. **Register/Login** - Create account for personalized experience
9. **Track Inquiries** - View inquiry status in user dashboard
10. **Real-time Updates** - Receive instant content updates

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style Guidelines
- Use ESLint for code formatting
- Follow React and JavaScript best practices
- Use Tailwind CSS utility classes
- Write meaningful commit messages
- Add comments for complex logic
- Sanitize all user inputs
- Follow RESTful API conventions

### Development Workflow
1. Run `npm run dev` in both `project` and `server` directories
2. Test changes locally before committing
3. Ensure code follows JavaScript best practices
4. Verify API endpoints with Postman
5. Check MongoDB data integrity
6. Test real-time WebSocket functionality

## 📄 License

This project is licensed under the MIT License.

```
MIT License

Copyright (c) 2026 Forest Department Conservation Team

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

## 🚀 Deployment

### Production Deployment

1. **Backend Deployment**
   ```bash
   cd server
   npm install
   npm start
   ```
   - Configure production MongoDB URI (MongoDB Atlas)
   - Set secure JWT secret (minimum 32 characters)
   - Configure Cloudinary credentials
   - Set up environment variables on hosting platform
   - Configure CORS for production frontend URL
   - Enable rate limiting for API security

2. **Frontend Deployment**
   ```bash
   cd project
   npm run build
   ```
   - Deploy `dist` folder to web server (Netlify, Vercel, etc.)
   - Update `VITE_API_URL` for production backend
   - Configure environment variables on hosting platform
   - Set up custom domain (optional)

### Production Considerations
- Use MongoDB Atlas for database hosting
- Use Cloudinary for image storage (no local uploads in production)
- Enable HTTPS for secure communication
- Configure WebSocket for production domain
- Set up logging and monitoring (Winston logs)
- Implement backup strategies for database
- Use PM2 or similar for Node.js process management
- Configure reverse proxy (Nginx) for backend

---

<div align="center">

**Built with 🌲 for environmental conservation and sustainability**

</div>
