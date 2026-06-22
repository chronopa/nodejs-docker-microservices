# Node.js Docker Microservices

A production-ready Node.js microservice application demonstrating Docker best practices with MongoDB and Redis integration.

## Features

- ✅ Express.js REST API
- ✅ MongoDB integration with Mongoose
- ✅ Redis caching layer
- ✅ Security headers with Helmet
- ✅ CORS support
- ✅ Health checks
- ✅ Docker Compose orchestration
- ✅ Environment-based configuration

## Quick Start

### Prerequisites
- Docker & Docker Compose installed

### Run Locally

```bash
# Copy environment variables
cp .env.example .env

# Start all services
docker-compose up --build

# Application runs on http://localhost:3000
```

## API Endpoints

### Health Check
```bash
GET /health
```

### Create User
```bash
POST /users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com"
}
```

### Get User
```bash
GET /users/{id}
```

### Get Metrics
```bash
GET /metrics
```

## Architecture

```
┌─────────────────────────────────────────┐
│      Docker Compose Network             │
├─────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌───────┐ │
│  │   App    │  │ MongoDB  │  │ Redis │ │
│  │ (Node.js)│  │          │  │       │ │
│  └──────────┘  └──────────┘  └───────┘ │
└─────────────────────────────────────────┘
```

## Environment Variables

- `NODE_ENV`: Node environment (development/production)
- `PORT`: Application port (default: 3000)
- `MONGODB_URI`: MongoDB connection string
- `REDIS_HOST`: Redis host
- `REDIS_PORT`: Redis port

## Production Deployment

For Kubernetes deployment, see the `kubernetes-deployment` project.

## License
MIT
