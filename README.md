
```markdown
# vBank - Microservices Banking Platform

A modern, event-driven microservices-based banking platform built with TypeScript, Express, and Docker.
vBank provides secure user authentication, account management, and transaction processing with
real-time event streaming through Kafka.

## 🏗️ Architecture

vBank is built as a monorepo with a microservices architecture:

```



┌─────────────────┐
│   API Gateway   │ (Port 3000)
│    Express      │
└────────┬────────┘
         │
    ┌────┴────┬──────────────┬──────────────┐
    │          │              │              │
┌───▼──┐  ┌───▼──┐      ┌────▼─┐      ┌────▼──────┐
│Auth  │  │Account│      │Trans-│      │Mock Central│
│Service│  │Service│      │action│      │Bank Service│
│      │  │      │      │Service│      │            │
└───┬──┘  └───┬──┘      └────┬─┘      └────────────┘
    │          │              │
    └──────────┼──────────────┘
               │
        ┌──────▼──────┐
        │   Kafka     │
        │  (Events)   │
        └─────────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
┌───▼──┐  ┌───▼──┐  ┌────▼──┐
│ Postgres │ Redis │  │Kafka-UI│
└─────────┘ └──────┘  └────────┘







```

### Services

- **API Gateway** - Entry point for all client requests, routing and authentication
- **Auth Service** - User registration, authentication, and JWT token management
- **Account Service** - Account creation, management, and account listing
- **Transaction Service** - Money transfers between accounts
- **Mock Central Bank Service** - Simulates external central bank interactions

### Infrastructure

- **PostgreSQL** - Primary data store for all services
- **Redis** - Session management and caching
- **Kafka** - Event streaming for asynchronous communication between services
- **Kafka UI** - Web interface for monitoring Kafka topics and messages

## 📦 Packages

Shared packages available in the monorepo:

- **@vbank/constants** - Shared constants and enums
- **@vbank/kafka-client** - Kafka producer and consumer utilities
- **@vbank/logger** - Centralized logging utility
- **@vbank/redis-client** - Redis client configuration and utilities

## 🚀 Quick Start

### Prerequisites

- Docker and Docker Compose
- Node.js 16+ (for local development)
- npm or yarn

### Running with Docker Compose

1. **Start all services:**

   ```bash
   docker-compose up --build
   ```

   This will start:
   - PostgreSQL (port 5432)
   - Redis (port 6379)
   - Kafka (port 9094)
   - Kafka UI (port 8080)
   - API Gateway (port 3000)
   - Auth Service (port 3001)
   - Account Service (port 3002)
   - Transaction Service (port 3003)
   - Mock Central Bank Service

2. **Initialize Kafka topics:**

   ```bash
   ./kafka-init.sh
   ```

3. **Run supporting services:**

   ```bash
   ./init_supporting_services.sh
   ```

### Local Development

1. **Install dependencies:**

   ```bash
   # Install root dependencies
   npm install

   # Dependencies are installed per service
   cd services/api-gateway && npm install
   cd ../auth-service && npm install
   # ... repeat for other services
   ```

2. **Start development servers:**

   ```bash
   # From each service directory
   npm run dev
   ```

3. **Build services:**

   ```bash
   npm run build
   ```

## 🧪 Testing

### End-to-End Tests

vBank includes comprehensive E2E tests that validate the complete flow across all services:

```bash
cd e2e-tests
npm install
npm test
```

**Test Coverage:**

1. **Health Checks** - Verify all services are running
2. **Authentication** - User registration, login, and logout
3. **Account Management** - Account creation, listing, and management
4. **Transactions** - Money transfers between accounts
5. **Complete Flow** - Full user journey validation

## 📡 API Endpoints

### Authentication Service (Port 3001)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Register new user |
| POST | `/api/v1/auth/login` | User login with JWT |
| POST | `/api/v1/auth/logout` | User logout |

### Account Service (Port 3002)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/accounts` | List user accounts |
| POST | `/api/v1/accounts` | Create new account |
| GET | `/api/v1/accounts/:id` | Get account details |
| DELETE | `/api/v1/accounts/:id` | Delete account |

### Transaction Service (Port 3003)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/transactions` | Create transaction |
| GET | `/api/v1/transactions` | List transactions |

## 🔄 Event-Driven Architecture

Services communicate asynchronously through Kafka:

- **user.registered** - Emitted when user registers
- **account.created** - Emitted when account is created
- **transaction.initiated** - Emitted when transaction starts
- **transaction.completed** - Emitted when transaction completes

## 📋 Project Structure

```
vBank/
├── services/
│   ├── api-gateway/          # API Gateway service
│   ├── auth-service/         # Authentication service
│   ├── account-service/      # Account management service
│   ├── transaction-service/  # Transaction processing service
│   └── mock-central-bank-service/  # Mock external bank
├── packages/
│   ├── constants/            # Shared constants
│   ├── kafka-client/         # Kafka utilities
│   ├── logger/               # Logging utilities
│   └── redis-client/         # Redis utilities
├── e2e-tests/               # End-to-end tests
├── docker-compose.yml       # Service orchestration
└── README.md               # This file
```

## 🛠️ Development Scripts

Each service includes standard npm scripts:

```bash
npm run start      # Run service in production mode
npm run dev        # Run with hot reload (ts-node-dev)
npm run build      # Compile TypeScript
npm run lint       # Lint and fix code
npm run format     # Format with Prettier
npm run test       # Run tests
```

## 🔐 Security

- JWT-based authentication for secure API access
- Password hashing with bcryptjs
- Redis-based session management
- Environment variable configuration for sensitive data
- Input validation with Zod schema validation

## 📝 Configuration

Each service uses `.env` files for configuration:

- Database connection strings
- Redis credentials
- Kafka broker addresses
- JWT secrets
- Service ports

Example `.env` structure:

```env
DATABASE_URL=postgresql://admin:password@postgres:5432/vbank
REDIS_URL=redis://default:password@redis:6379
KAFKA_BROKER=kafka:9092
JWT_SECRET=your-secret-key
PORT=3000
NODE_ENV=production
```

## 🐛 Debugging

### Kafka UI

Access Kafka UI at `http://localhost:8080` to:
- Monitor topics and partitions
- View messages in real-time
- Check consumer groups

### Redis

Access Redis at `localhost:6379` with password authentication for:
- Session inspection
- Cache monitoring
- Data management

### PostgreSQL

Connect to PostgreSQL at `localhost:5432`:
```bash
psql -h localhost -U admin -d vbank
```

## 📚 Technologies

- **Runtime**: Node.js
- **Language**: TypeScript
- **Web Framework**: Express.js
- **ORM**: TypeORM
- **Message Queue**: Kafka (KafkaJS)
- **Caching**: Redis
- **Database**: PostgreSQL
- **Validation**: Zod
- **Testing**: Jest
- **Containerization**: Docker
- **Orchestration**: Docker Compose



