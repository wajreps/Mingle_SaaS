# Mingle - Cloud-Based Social Discussion Platform

**Student Name:** Muhammad Wajahat Saqib  
**Student ID:** 14002064  
**Course:** BUCI028H6 - Cloud Computing  
**Submission Date:** December 10, 2025

---

## Project Overview

Mingle is a Twitter-like social platform where users can create time-limited posts across four topics (Politics, Health, Sport, Tech) and interact through likes, dislikes, and comments. Posts automatically expire after a set time, encouraging timely engagement.

This project was developed for the Cloud Computing coursework 2025-2026, implementing all required phases:
- Phase A: Infrastructure Setup (10 marks)
- Phase B: OAuth/JWT Authentication (5 marks)
- Phase C: RESTful API Development (30 marks)
- Phase D: Comprehensive Testing (15 marks)
- Phase E: Docker Deployment (10 marks)
- Phase F: Technical Documentation (20 marks)
- Phase G: Code Quality (10 marks)

---

## Quick Start

### Prerequisites
- Node.js 22+
- pnpm 10.4.1+
- MySQL/TiDB database
- Docker (optional, for containerized deployment)

### Installation

```bash
# Install dependencies
pnpm install

# Set up environment variables
# Create .env file with your database credentials

# Push database schema
pnpm db:push

# Start development server
pnpm dev
```

The application will be available at `http://localhost:3000`

### Running Tests

```bash
# Run all tests
pnpm test
```

All 21 tests should pass (covering all 20 required test cases).

---

## Technology Stack

- **Backend:** Node.js 22, Express 4, tRPC 11
- **Database:** MySQL/TiDB with Drizzle ORM
- **Authentication:** OAuth v2, JWT
- **Frontend:** React 19, TypeScript, Tailwind CSS 4
- **Testing:** Vitest
- **Deployment:** Docker, Docker Compose

---

## API Endpoints

All endpoints are accessible via tRPC at `/api/trpc/`

### Authentication
- `auth.me` - Get current user profile
- `auth.logout` - Logout user

### Posts
- `posts.create` - Create new post with expiration time
- `posts.getByTopic` - Get all active posts for a topic
- `posts.getExpiredByTopic` - Get expired posts for a topic
- `posts.getMostActive` - Get most engaged post in a topic
- `posts.getAll` - Get all posts (admin)

### Interactions
- `interactions.like` - Like a post
- `interactions.dislike` - Dislike a post
- `interactions.comment` - Add comment to a post

---

## Project Structure

```
mingle_saas/
├── client/              # React frontend
│   ├── src/
│   │   ├── pages/      # Page components
│   │   ├── components/ # Reusable UI components
│   │   └── lib/        # tRPC client setup
├── server/              # Backend API
│   ├── routers.ts      # API endpoints
│   ├── db.ts           # Database queries
│   └── _core/          # Framework utilities
├── drizzle/            # Database schema
│   └── schema.ts       # Table definitions
├── docs/               # Documentation
│   ├── Technical_Report.md
│   ├── architecture.png
│   └── database-schema.png
├── Dockerfile          # Container configuration
├── docker-compose.yml  # Multi-container setup
└── DEPLOYMENT.md       # Deployment guide
```

---

## Docker Deployment

### Build and Run

```bash
# Build and start containers
docker compose up -d

# View logs
docker compose logs -f

# Stop containers
docker compose down
```

### Google Cloud VM Deployment

See `DEPLOYMENT.md` for detailed instructions on deploying to Google Cloud Platform.

---

## Features

### Core Functionality
- OAuth v2 authentication with JWT sessions
- Create posts with configurable expiration (1-1440 minutes)
- Four topic categories: Politics, Health, Sport, Tech
- Like and dislike posts (can't interact with own posts)
- Comment on posts
- Automatic post expiration tracking
- Browse active posts by topic
- View expired posts history
- Find most active post by engagement

### Security
- SQL injection prevention (Drizzle ORM)
- XSS protection (HTTP-only cookies)
- CSRF protection (SameSite cookies)
- Input validation (Zod schemas)
- Authentication enforcement on protected routes

### Testing
- 21 automated tests (100% pass rate)
- All 20 required test cases covered
- Authentication flow testing
- Post lifecycle validation
- Interaction validation
- Edge case handling

---

## Documentation

- **Technical Report:** `docs/Technical_Report.md` - Complete documentation of design, implementation, and testing
- **Deployment Guide:** `DEPLOYMENT.md` - Step-by-step deployment instructions
- **Architecture Diagram:** `docs/architecture.png` - System architecture overview
- **Database Schema:** `docs/database-schema.png` - Database design diagram

---

## Test Results

```
Test Files: 2 passed (2)
Tests: 21 passed (21)
Duration: 1.56s
```

All 20 required test cases successfully validated:
- User registration and authentication
- Post creation and expiration
- Like/dislike functionality
- Comment system
- Most active post queries
- Edge cases and error handling

---

## Database Schema

### Users Table
Stores user accounts with OAuth integration

### Posts Table
- Topic-based posts (Politics, Health, Sport, Tech)
- Automatic expiration tracking
- Indexed for efficient queries

### Interactions Table
- Unified table for likes, dislikes, and comments
- Foreign key relationships to users and posts
- Optimized for engagement statistics

---

## Author

**Muhammad Wajahat Saqib**  
Student ID: 14002064  
Email: Msaqib02@student.bbk.ac.uk

---

