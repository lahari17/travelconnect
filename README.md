# 🌍 TravelConnect

**TravelConnect** is a comprehensive social media platform designed specifically for travelers and travel enthusiasts. It combines the power of social networking with advanced trip planning and discovery features, creating a vibrant community where travelers can share experiences, plan adventures, and connect with like-minded explorers worldwide.

## 🎯 Project Overview

TravelConnect bridges the gap between social media and travel planning by providing a unified platform where users can:

- **Share Travel Experiences**: Post photos, stories, and tips from their journeys
- **Plan Future Trips**: Create detailed itineraries with integrated mapping
- **Connect with Fellow Travelers**: Follow other users, join travel communities
- **Discover New Destinations**: Explore posts and recommendations from around the world
- **Real-time Communication**: Chat with other travelers and share instant updates

### Target Audience
- Adventure seekers and travel enthusiasts
- Digital nomads and remote workers
- Travel bloggers and content creators
- Local guides and travel professionals
- Anyone looking to explore the world and share their journey

## ✨ Core Features

### 🔐 Authentication & User Management
- **Secure Registration/Login**: JWT-based authentication with password encryption
- **User Profiles**: Customizable profiles with bio, interests, and travel history
- **Follow System**: Connect with other travelers and build your network
- **Profile Pictures & Cover Photos**: Upload and manage profile media

### 📱 Social Media Features
- **Travel Posts**: Share photos, stories, and experiences from your trips
- **Interactive Feed**: Browse and discover content from your network
- **Likes & Comments**: Engage with posts through likes and detailed comments
- **Hashtag System**: Tag posts with relevant hashtags for better discoverability
- **Location Tagging**: Add geographic locations to your posts with integrated maps

### 💬 Real-time Messaging
- **Direct Messages**: Private conversations with other users
- **Group Conversations**: Create group chats for travel planning
- **Real-time Notifications**: Instant updates for messages and interactions
- **Message History**: Persistent chat history and conversation management

### 🗺️ Trip Planning & Management
- **Trip Creation**: Plan and organize your travel itineraries
- **Interactive Maps**: Google Maps integration for location planning
- **Trip Sharing**: Share your travel plans with the community
- **Destination Discovery**: Explore popular destinations and hidden gems

### 🔍 Discovery & Exploration
- **People Discovery**: Find and connect with travelers with similar interests
- **Content Exploration**: Browse posts by location, hashtags, or interests
- **Travel Recommendations**: Discover new destinations through community posts
- **Advanced Search**: Filter content by various criteria

### 📊 Settings & Preferences
- **Privacy Controls**: Manage your account privacy and visibility settings
- **Notification Management**: Customize what notifications you receive
- **Account Settings**: Update personal information and preferences

## 🛠️ Technology Stack

### Frontend (Client-Side)
- **Framework**: Angular 20.1.4 with standalone components
- **UI Library**: Angular Material & Angular CDK for modern UI components
- **Styling**: SCSS/CSS with responsive design
- **State Management**: Angular Signals for reactive state management
- **Maps Integration**: Google Maps API via @angular/google-maps
- **HTTP Client**: Angular HTTP Client with Axios for API communication
- **Real-time Communication**: Socket.io-client for live messaging
- **Build Tool**: Angular CLI with Webpack

### Backend (Server-Side)
- **Runtime**: Node.js (>=16.0.0)
- **Framework**: Express.js for RESTful API
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens) with bcryptjs for password hashing
- **File Uploads**: Multer for handling media uploads
- **Real-time Communication**: Socket.io for WebSocket connections
- **Security**: Helmet, CORS, Express Rate Limit
- **Logging**: Morgan for HTTP request logging
- **Process Management**: Nodemon for development

### Database Schema
- **Users Collection**: User profiles, authentication, and social connections
- **Posts Collection**: Travel posts with media, location, and engagement data
- **Comments Collection**: User comments on posts
- **Messages Collection**: Direct messaging between users
- **Conversations Collection**: Chat conversation metadata
- **Trips Collection**: Travel itineraries and trip planning data
- **Notifications Collection**: User notifications and alerts

### DevOps & Deployment
- **Containerization**: Docker & Docker Compose
- **Web Server**: Nginx for production reverse proxy
- **Container Management**: Portainer for Docker container orchestration
- **Cloud Platform**: AWS EC2 with automated deployment scripts
- **Environment Management**: Environment-specific configurations

## 🚀 Quick Start

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16.0.0 or higher)
- **npm** (v7.0.0 or higher)
- **MongoDB** (v5.0 or higher)
- **Angular CLI** (v20.1.4)
- **Git** for version control

### Local Development Setup

#### 1. Clone the Repository
```bash
git clone https://github.com/futureaiitofficial/travelconnect.git
cd travelconnect
```

#### 2. Install Frontend Dependencies
```bash
# Install Angular dependencies
npm install

# Install Angular CLI globally (if not already installed)
npm install -g @angular/cli@20.1.4
```

#### 3. Install Backend Dependencies
```bash
# Navigate to backend directory
cd backend

# Install Node.js dependencies
npm install

# Return to root directory
cd ..
```

#### 4. Environment Configuration

Create environment files for both frontend and backend:

**Frontend Environment** (`src/environments/environment.ts`):
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
  socketUrl: 'http://localhost:3000',
  googleMapsApiKey: 'YOUR_GOOGLE_MAPS_API_KEY'
};
```

**Backend Environment** (`backend/.env`):
```bash
# Database
MONGODB_URI=mongodb://localhost:27017/travelconnect
DB_NAME=travelconnect

# Authentication
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRES_IN=7d

# Server Configuration
PORT=3000
NODE_ENV=development

# File Upload
UPLOAD_PATH=./uploads
MAX_FILE_SIZE=5242880

# Google Maps (optional)
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

#### 5. Database Setup

Ensure MongoDB is running on your system:
```bash
# Start MongoDB service (varies by OS)
# Windows: Start MongoDB service from Services
# macOS: brew services start mongodb-community
# Linux: sudo systemctl start mongod
```

#### 6. Start Development Servers

**Terminal 1 - Backend Server:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend Development Server:**
```bash
# From root directory
npm start
# or
ng serve
```

The application will be available at:
- **Frontend**: http://localhost:4200
- **Backend API**: http://localhost:3000

### Docker Development Setup

For a containerized development environment:

```bash
# Build and start all services
docker-compose up --build

# Run in detached mode
docker-compose up -d

# Stop all services
docker-compose down
```

Services will be available at:
- **Frontend**: http://localhost:80
- **Backend**: http://localhost:3000
- **MongoDB**: localhost:27017

## 📁 Project Structure

```
travelconnect/
├── 📂 src/                          # Frontend Angular application
│   ├── 📂 app/
│   │   ├── 📂 features/             # Feature modules
│   │   │   ├── 📂 auth/             # Authentication components
│   │   │   ├── 📂 feed/             # Social feed components
│   │   │   ├── 📂 messages/         # Messaging system
│   │   │   ├── 📂 trips/            # Trip planning features
│   │   │   ├── 📂 profile/          # User profile management
│   │   │   ├── 📂 explore/          # Content discovery
│   │   │   ├── 📂 create/           # Content creation
│   │   │   ├── 📂 people/           # User discovery
│   │   │   └── 📂 settings/         # App settings
│   │   ├── 📂 services/             # Angular services
│   │   ├── 📂 guards/               # Route guards
│   │   └── 📂 interceptors/         # HTTP interceptors
│   ├── 📂 assets/                   # Static assets
│   └── 📂 environments/             # Environment configurations
├── 📂 backend/                      # Backend Node.js application
│   ├── 📂 controllers/              # Route controllers
│   ├── 📂 models/                   # Database models (Mongoose)
│   ├── 📂 routes/                   # API route definitions
│   ├── 📂 middleware/               # Express middleware
│   ├── 📂 config/                   # Configuration files
│   ├── 📂 uploads/                  # File upload storage
│   └── 📂 utils/                    # Utility functions
├── 📂 docs/                         # Project documentation
├── 📄 docker-compose.yml            # Docker Compose configuration
├── 📄 Dockerfile.frontend           # Frontend Docker configuration
├── 📄 package.json                  # Frontend dependencies
└── 📄 README.md                     # Project documentation
```

## 🔌 API Documentation

### Authentication Endpoints
```
POST   /api/auth/register            # User registration
POST   /api/auth/login               # User login
POST   /api/auth/refresh             # Refresh JWT token
POST   /api/auth/logout              # User logout
```

### User Management
```
GET    /api/users/profile            # Get user profile
PUT    /api/users/profile            # Update user profile
POST   /api/users/follow/:userId     # Follow a user
DELETE /api/users/unfollow/:userId   # Unfollow a user
GET    /api/users/search             # Search users
GET    /api/users/:userId            # Get specific user profile
```

### Posts & Social Features
```
GET    /api/posts                    # Get feed posts
POST   /api/posts                    # Create new post
GET    /api/posts/:postId            # Get specific post
PUT    /api/posts/:postId            # Update post
DELETE /api/posts/:postId            # Delete post
POST   /api/posts/:postId/like       # Like/unlike post
GET    /api/posts/:postId/comments   # Get post comments
POST   /api/posts/:postId/comments   # Add comment to post
```

### Messaging System
```
GET    /api/messages/conversations   # Get user's conversations
POST   /api/messages/conversations   # Create new conversation
GET    /api/messages/:conversationId # Get conversation messages
POST   /api/messages/:conversationId # Send message
PUT    /api/messages/:messageId/read # Mark message as read
```

### Trip Planning
```
GET    /api/trips                    # Get user's trips
POST   /api/trips                    # Create new trip
GET    /api/trips/:tripId            # Get specific trip
PUT    /api/trips/:tripId            # Update trip
DELETE /api/trips/:tripId            # Delete trip
```

### Places & Discovery
```
GET    /api/places/search            # Search places (Google Places API)
GET    /api/places/nearby            # Get nearby places
GET    /api/places/details/:placeId  # Get place details
```

## 🔧 Development Workflow

### Code Standards
- **Frontend**: Follow Angular style guide and use Prettier for code formatting
- **Backend**: Follow Node.js best practices with ESLint configuration
- **Git**: Use conventional commit messages and feature branch workflow

### Available Scripts

#### Frontend Scripts
```bash
npm start                 # Start development server (ng serve)
npm run build             # Build for production
npm run build:prod        # Build with production optimizations
npm test                  # Run unit tests with Karma
npm run test:watch        # Run tests in watch mode
npm run lint              # Run ESLint for code quality
npm run format            # Format code with Prettier
```

#### Backend Scripts
```bash
cd backend
npm run dev               # Start development server with nodemon
npm start                 # Start production server
npm run prod              # Start server in production mode
npm test                  # Run backend tests (when implemented)
```

### Testing

#### Frontend Testing
```bash
# Run unit tests
npm test

# Run tests with coverage report
npm run test:coverage

# Run end-to-end tests
npm run e2e
```

#### Backend Testing
```bash
cd backend

# Test API endpoints
npm run test:api

# Test database operations
npm run test:db
```

### Building for Production

#### Frontend Build
```bash
# Build Angular application
npm run build:prod

# Build artifacts will be in dist/ directory
```

#### Backend Preparation
```bash
cd backend

# Install production dependencies only
npm ci --only=production

# Set environment variables for production
export NODE_ENV=production
export PORT=3000
```

## 🚢 Deployment

### Docker Deployment (Recommended)

#### Production Deployment with Docker Compose
```bash
# Build and start all services for production
docker-compose -f docker-compose.prod.yml up --build -d

# View logs
docker-compose -f docker-compose.prod.yml logs -f

# Stop services
docker-compose -f docker-compose.prod.yml down
```

#### Individual Container Deployment
```bash
# Build frontend container
docker build -f Dockerfile.frontend -t travelconnect-frontend .

# Build backend container
cd backend && docker build -t travelconnect-backend .

# Run MongoDB container
docker run -d --name travelconnect-mongo -p 27017:27017 mongo:latest

# Run backend container
docker run -d --name travelconnect-backend \
  --link travelconnect-mongo:mongo \
  -p 3000:3000 \
  travelconnect-backend

# Run frontend container with Nginx
docker run -d --name travelconnect-frontend \
  -p 80:80 \
  travelconnect-frontend
```

### AWS EC2 Deployment

For detailed AWS deployment instructions, see [DOCKER_DEPLOYMENT_GUIDE.md](DOCKER_DEPLOYMENT_GUIDE.md)

#### Quick AWS Setup
```bash
# SSH into your EC2 instance
ssh -i your-key.pem ec2-user@your-ec2-ip

# Clone repository
git clone https://github.com/futureaiitofficial/travelconnect.git
cd travelconnect

# Run deployment script
chmod +x deploy.sh
./deploy.sh
```

#### Manual AWS Deployment
```bash
# Install Docker and Docker Compose on EC2
sudo yum update -y
sudo yum install -y docker
sudo service docker start
sudo usermod -a -G docker ec2-user

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Deploy application
docker-compose -f docker-compose.prod.yml up -d
```

### Environment Variables for Production

Create a `.env.production` file in the backend directory:

```bash
# Production Database
MONGODB_URI=mongodb://mongo:27017/travelconnect_prod

# Security
JWT_SECRET=your_super_secure_jwt_secret_key
JWT_EXPIRES_IN=7d

# Server Configuration  
PORT=3000
NODE_ENV=production

# CORS Settings
CORS_ORIGIN=https://yourdomain.com

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# File Upload Limits
MAX_FILE_SIZE=10485760
UPLOAD_PATH=/app/uploads

# Google Services (Optional)
GOOGLE_MAPS_API_KEY=your_production_google_maps_key
```

## 📚 Additional Resources

### Documentation
- [Development Plan](docs/development_plan.md) - Detailed development roadmap
- [Database Schema](docs/TravelConnect_DB_Schema.md) - Complete database structure
- [Docker Deployment Guide](DOCKER_DEPLOYMENT_GUIDE.md) - Comprehensive deployment instructions
- [API Documentation](backend/AUTHENTICATION_API.md) - Detailed API reference

### Useful Links
- [Angular Documentation](https://angular.dev/) - Official Angular guides
- [Angular Material](https://material.angular.io/) - UI component library
- [Express.js Documentation](https://expressjs.com/) - Backend framework
- [MongoDB Documentation](https://docs.mongodb.com/) - Database documentation
- [Socket.io Documentation](https://socket.io/docs/) - Real-time communication

### Getting Help
- 📧 **Email**: support@travelconnect.com
- 🐛 **Issues**: [GitHub Issues](https://github.com/futureaiitofficial/travelconnect/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/futureaiitofficial/travelconnect/discussions)

---

## 📄 License

This project is licensed under the ISC License. See the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details on how to get started.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

**Built with ❤️ by the TravelConnect Team**

*Connect. Explore. Share. Repeat.* 🌍✈️📸
