# askflow-task-manager

## Setup Instructions

This project uses Docker to manage the development environment. Follow the instructions below to get started.

### Prerequisites

- Docker
- Docker Compose

### Getting Started

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd askflow-task-manager
   ```

2. Start the Docker containers:
   ```bash
   docker-compose up --build
   ```

3. Access the application:
   - Laravel backend: [http://localhost:8000](http://localhost:8000)
   - Vue.js frontend: [http://localhost:8080](http://localhost:8080)

### Services

- **Backend**: Laravel application running on PHP-FPM.
- **Frontend**: Vue.js application served via Node.js.
- **MySQL**: Database service for persistent data storage.
- **Redis**: In-memory data structure store, used as a database, cache, and message broker.

### Volumes

- `db_data`: Stores MySQL data.

### Networks

- `app-network`: Bridge network for inter-service communication.