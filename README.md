# Learning Management System (LMS) Platform

A comprehensive Learning Management System featuring three distinct dashboards: an Admin dashboard for system management and oversight, a Student dashboard for course access and progress tracking, and a Tutor dashboard for content creation and student management. The system facilitates online learning through role-based interfaces tailored to each user type.

## Tech Stack

### Backend
- **FastAPI** - Modern, fast Python web framework for building APIs
- **Python 3.11+** - Core backend language
- **PostgreSQL** - Primary database
- **SQLAlchemy** - ORM for database operations
- **Alembic** - Database migration tool

### Frontend
- **React** - UI library for building interactive interfaces
- **TypeScript** - Type-safe JavaScript
- **Vite** - Fast build tool and development server
- **Tailwind CSS** - Utility-first CSS framework

## Project Structure

This is a monorepo containing both backend and frontend applications:

```
.
├── backend/          # FastAPI backend application
│   ├── app/          # Application code
│   ├── tests/        # Backend tests
│   └── alembic/      # Database migrations
├── frontend/         # React frontend application
│   ├── src/          # Source code
│   └── public/       # Static assets
├── .env.example      # Environment variables template
└── docker-compose.yml # Docker orchestration
```

## Prerequisites

- **Python 3.11+** - Backend runtime
- **Node.js 18+** - Frontend runtime and build tools
- **Docker** - Container runtime (optional, for containerized setup)
- **PostgreSQL** - Database server (if not using Docker)

## Local Development Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd proj_771-learning-management-system--lms--platform
```

### 2. Environment Configuration

Copy the example environment file and configure your local settings:

```bash
cp .env.example .env
```

Edit `.env` and set appropriate values for:
- Database connection URL
- JWT secret key
- CORS origins
- API URLs

### 3. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run database migrations
alembic upgrade head

# Start development server
uvicorn app.main:app --reload
```

The backend API will be available at `http://localhost:8000`

### 4. Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend application will be available at `http://localhost:5173`

### 5. Docker Setup (Alternative)

For a containerized setup:

```bash
# Build and start all services
docker-compose up --build

# Run in detached mode
docker-compose up -d
```

This will start:
- Backend API on `http://localhost:8000`
- Frontend on `http://localhost:5173`
- PostgreSQL database on `localhost:5432`

## Development Guidelines

### Code Style

- Follow PEP 8 for Python code
- Use ESLint and Prettier for JavaScript/TypeScript code
- Write meaningful commit messages
- Keep functions small and focused

### Testing

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test
```

### Database Migrations

```bash
# Create a new migration
alembic revision --autogenerate -m "Description of changes"

# Apply migrations
alembic upgrade head

# Rollback migration
alembic downgrade -1
```

## Contributing

1. Create a feature branch from `main`
2. Make your changes
3. Write/update tests
4. Submit a pull request
5. Ensure CI checks pass

## API Documentation

Once the backend is running, visit:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## License

[Specify your license here]
