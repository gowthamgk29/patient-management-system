# Docker Compose Setup Guide

This guide explains how to run the entire Patient Management System using Docker Compose.

## Quick Start

### 1. Set Up Environment Variables

```bash
# Copy the example environment file
cp docker-compose.env.example .env

# Edit .env and set your values (especially JWT_SECRET and passwords)
# Generate JWT secret: openssl rand -base64 64
```

### 2. Start All Services

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Check service status
docker-compose ps
```

### 3. Access Services

- **API Gateway**: http://localhost:4004
- **Auth Service**: http://localhost:4005
- **Patient Service**: http://localhost:4000
- **Billing Service**: http://localhost:4001 (HTTP), localhost:9001 (gRPC)
- **Analytics Service**: http://localhost:4002

### 4. Stop Services

```bash
# Stop all services
docker-compose down

# Stop and remove volumes (WARNING: Deletes database data)
docker-compose down -v
```

## Services Included

### Infrastructure Services

1. **auth-service-db** - PostgreSQL database for Auth Service (port 5432)
2. **patient-service-db** - PostgreSQL database for Patient Service (port 5433)
3. **zookeeper** - Zookeeper for Kafka (port 2181)
4. **kafka** - Kafka message broker (port 9092)

### Microservices

1. **auth-service** - Authentication service (port 4005)
2. **billing-service** - Billing service with gRPC (ports 4001, 9001)
3. **analytics-service** - Analytics service (port 4002)
4. **patient-service** - Patient management service (port 4000)
5. **api-gateway** - API Gateway (port 4004)

## Configuration

### Environment Variables

All configuration is done via the `.env` file. Key variables:

```bash
# Security (REQUIRED in production)
JWT_SECRET=your_jwt_secret_here

# Database Passwords
AUTH_DB_PASSWORD=your_password
PATIENT_DB_PASSWORD=your_password

# Spring Profile
SPRING_PROFILES_ACTIVE=prod
```

### Service Dependencies

Services start in the correct order based on dependencies:

1. **Infrastructure** (databases, Kafka) starts first
2. **Auth Service** and **Billing Service** start next
3. **Analytics Service** starts after Kafka
4. **Patient Service** starts after database, Kafka, and Billing Service
5. **API Gateway** starts last (depends on Auth and Patient services)

## Common Commands

### View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f auth-service

# Last 100 lines
docker-compose logs --tail=100
```

### Restart Services

```bash
# Restart all services
docker-compose restart

# Restart specific service
docker-compose restart auth-service
```

### Rebuild Services

```bash
# Rebuild all services
docker-compose build

# Rebuild specific service
docker-compose build auth-service

# Rebuild and restart
docker-compose up -d --build
```

### Services Won't Start

1. **Check logs**: `docker-compose logs <service-name>`
2. **Verify environment variables**: Check `.env` file
3. **Check port conflicts**: Ensure ports are not in use
4. **Verify dependencies**: Ensure dependent services are healthy
