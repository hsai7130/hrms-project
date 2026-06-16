# HRMS (Human Resource Management System)

A complete cloud-based Employee Attendance, Leave Management, and Payroll Management System built with modern technologies.

## 🎯 Project Overview

This is an enterprise-grade HRMS system designed for organizations with 1,000+ employees. It provides comprehensive features for:

- **Employee Management**: Complete employee master data management
- **Attendance Tracking**: Digital check-in/check-out with mobile support
- **Leave Management**: Comprehensive leave request and approval workflow
- **Payroll Processing**: Automated salary calculation and payslip generation
- **Advanced Reporting**: Multi-format reports (Excel, CSV, PDF)
- **Role-Based Access Control**: 4 user roles with granular permissions

## 🏗️ Architecture

### Technology Stack

**Frontend:**
- Next.js 14+ with React 18
- TypeScript for type safety
- Tailwind CSS for styling
- Material UI for component library
- Axios for API communication

**Backend:**
- Python 3.11+
- FastAPI framework
- SQLAlchemy ORM
- Alembic for migrations
- Pydantic for validation

**Database:**
- PostgreSQL 14+
- Redis for caching and sessions

**Infrastructure:**
- Docker & Docker Compose
- AWS/Azure Cloud deployment
- Nginx reverse proxy
- CI/CD pipelines

## 📋 Project Structure

```
hrms-project/
├── backend/                 # FastAPI backend
│   ├── app/
│   │   ├── api/            # API routes
│   │   ├── models/         # SQLAlchemy models
│   │   ├── schemas/        # Pydantic schemas
│   │   ├── services/       # Business logic
│   │   ├── core/           # Configuration
│   │   └── main.py         # FastAPI app
│   ├── migrations/         # Alembic migrations
│   ├── tests/              # Unit and integration tests
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/               # Next.js frontend
│   ├── src/
│   │   ├── app/            # App routes
│   │   ├── components/     # React components
│   │   ├── lib/            # Utility functions
│   │   ├── services/       # API services
│   │   └── styles/         # Global styles
│   ├── public/             # Static assets
│   └── Dockerfile
├── docker-compose.yml
├── nginx/
│   └── nginx.conf
├── docs/
│   ├── DATABASE_SCHEMA.md
│   ├── API_DOCUMENTATION.md
│   └── DEPLOYMENT_GUIDE.md
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Docker and Docker Compose
- Node.js 18+
- Python 3.11+
- PostgreSQL 14+

### Using Docker Compose

```bash
# Clone the repository
git clone https://github.com/hsai7130/hrms-project.git
cd hrms-project

# Copy environment file
cp .env.example .env

# Start all services
docker-compose up -d

# Run migrations
docker-compose exec backend alembic upgrade head

# Access the application
# Frontend: http://localhost:3000
# API: http://localhost:8000
# API Docs: http://localhost:8000/docs
```

### Local Development

**Backend:**
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

## 👥 User Roles

1. **Super Admin**
   - Full system access
   - User management
   - System configuration

2. **HR Admin**
   - Employee management
   - Leave approval
   - Payroll processing
   - Reports generation

3. **Manager**
   - View team attendance
   - Approve team leave requests
   - Access team reports

4. **Employee**
   - View personal attendance
   - Apply for leave
   - Download payslips
   - View personal information

## 📚 Features

### Module 1: Employee Master
- Add, edit, delete employees
- Employee profile management
- Employee search and filtering
- Status management (Active/Inactive)
- Comprehensive employee data fields

### Module 2: Attendance Management
- Daily check-in/check-out
- Manual attendance entry
- Bulk upload attendance
- Attendance corrections
- Approval workflow
- Multiple attendance statuses
- Attendance dashboard

### Module 3: Leave Management
- Multiple leave types
- Leave request workflow
- Leave approval/rejection
- Leave balance tracking
- Leave history
- Leave cancellation

### Module 4: Payroll Management
- Salary structure configuration
- Attendance-based salary calculation
- Leave deductions
- LOP calculation
- Payslip generation (PDF)
- Salary registers and reports

### Module 5: Dashboard
- Role-specific dashboards
- Real-time statistics
- Key metrics visualization
- Pending action indicators

### Module 6: Reports
- Employee reports
- Attendance reports
- Leave reports
- Payroll reports
- Department-wise reports
- Multiple export formats (Excel, CSV, PDF)

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcrypt
- Role-Based Access Control (RBAC)
- Comprehensive audit logging
- HTTPS/TLS support
- Session timeout
- Input validation and sanitization
- SQL injection prevention (SQLAlchemy ORM)
- CORS configuration

## 🧪 Testing

```bash
# Run backend tests
cd backend
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=app

# Run frontend tests
cd frontend
npm test
```

## 📦 Deployment

### AWS Deployment
See [AWS_DEPLOYMENT_GUIDE.md](docs/AWS_DEPLOYMENT_GUIDE.md)

### Azure Deployment
See [AZURE_DEPLOYMENT_GUIDE.md](docs/AZURE_DEPLOYMENT_GUIDE.md)

## 📖 Documentation

- [Database Schema](docs/DATABASE_SCHEMA.md)
- [API Documentation](docs/API_DOCUMENTATION.md)
- [Deployment Guide](docs/DEPLOYMENT_GUIDE.md)
- [Architecture Overview](docs/ARCHITECTURE.md)

## 🔄 CI/CD

The project includes GitHub Actions workflows for:
- Automated testing
- Code quality checks
- Docker image building
- Automated deployment

## 📝 Environment Variables

See `.env.example` for all required environment variables.

## 🤝 Contributing

Please read CONTRIBUTING.md for details on our code of conduct and the process for submitting pull requests.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For support, email: support@hrms.example.com

## 🎉 Features Coming Soon

- Mobile app (React Native)
- Biometric attendance
- Performance appraisal module
- Training and development module
- Recruitment module
- Asset management module
- Advanced analytics and BI
