# RoadGuard AI - Complete Infrastructure Monitoring System

A comprehensive drone-based infrastructure monitoring platform with AI-powered defect detection, real-time surveillance, and automated reporting.

## 🚀 Features

### Core Functionality
- **AI-Powered Analysis**: Upload drone footage for automated damage detection
- **Real-Time Monitoring**: Live drone surveillance with instant alerts
- **Damage Detection**: Identify potholes, cracks, deterioration, and road markings
- **Illegal Construction Tracking**: Monitor unauthorized structures and encroachments
- **Construction Management**: Track project progress, milestones, and budgets
- **Interactive Dashboard**: Comprehensive overview with real-time statistics

### Technical Features
- **Next.js 16** with App Router and React 19
- **TypeScript** for type safety
- **Tailwind CSS** for responsive design
- **Prisma ORM** with PostgreSQL database
- **RESTful API** endpoints
- **File Upload & Processing** with validation
- **Real-time Updates** capability
- **Docker** containerization
- **Production-ready** deployment configuration

## 🛠 Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes, Prisma ORM
- **Database**: PostgreSQL
- **Styling**: Tailwind CSS with custom dark theme
- **Icons**: Lucide React
- **Deployment**: Docker, Docker Compose
- **File Storage**: Local/AWS S3 (configurable)

## 📋 Prerequisites

- Node.js 18+ 
- PostgreSQL 15+
- Docker & Docker Compose (for containerized deployment)

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone <repository-url>
cd tmp-app
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Setup
```bash
cp .env.local.example .env.local
```

Edit `.env.local` with your configuration:
```env
DATABASE_URL="postgresql://username:password@localhost:5432/roadguard_ai"
NEXTAUTH_SECRET="your-secret-key"
# Add other environment variables as needed
```

### 4. Database Setup
```bash
# Generate Prisma client
npm run db:generate

# Push schema to database
npm run db:push

# Or run migrations
npm run db:migrate
```

### 5. Start Development Server
```bash
npm run dev
```

Visit `http://localhost:3000` to access the application.

## 🐳 Docker Deployment

### Development with Docker
```bash
docker-compose up -d
```

### Production Deployment
```bash
# Build production image
docker build -t roadguard-ai .

# Run with docker-compose
docker-compose -f docker-compose.prod.yml up -d
```

## 📁 Project Structure

```
tmp-app/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── api/               # API routes
│   │   ├── dashboard/         # Dashboard pages
│   │   ├── login/            # Authentication
│   │   └── settings/         # Configuration
│   ├── components/           # Reusable components
│   │   └── layout/          # Layout components
│   └── lib/                 # Utilities and configurations
├── prisma/                  # Database schema and migrations
├── public/                  # Static assets
├── docker-compose.yml       # Container orchestration
├── Dockerfile              # Container configuration
└── README.md               # This file
```

## 🎯 Key Pages & Features

### Dashboard (`/dashboard`)
- Real-time statistics overview
- Live drone feed simulation
- Recent alerts and notifications
- Quick access to all modules

### Upload Analysis (`/dashboard/upload`)
- Drag & drop video upload
- Real-time processing simulation
- AI analysis with confidence scores
- Detailed results with issue detection

### Damage Detection (`/dashboard/damage`)
- Comprehensive damage catalog
- Filtering and search capabilities
- Severity-based categorization
- Export functionality

### Construction Status (`/dashboard/construction`)
- Project progress tracking
- Milestone management
- Budget monitoring
- Contractor information

### Illegal Construction (`/dashboard/illegal`)
- Encroachment detection
- Legal status tracking
- Evidence management
- Action workflow

### Live Monitoring (`/dashboard/live`)
- Real-time drone status
- Live surveillance map
- Instant alert notifications
- Fleet management

## 🔧 Configuration

### Environment Variables
```env
# Database
DATABASE_URL="postgresql://..."

# Authentication
NEXTAUTH_SECRET="..."
NEXTAUTH_URL="http://localhost:3000"

# File Storage
AWS_ACCESS_KEY_ID="..."
AWS_SECRET_ACCESS_KEY="..."
AWS_S3_BUCKET="..."

# AI/ML Services
OPENAI_API_KEY="..."
COMPUTER_VISION_ENDPOINT="..."

# Drone Integration
DRONE_API_ENDPOINT="..."
DRONE_API_KEY="..."
```

### Database Schema
The application uses Prisma with PostgreSQL. Key models include:
- `User` - User management and authentication
- `DroneFleet` - Drone status and management
- `AnalysisJob` - Video processing jobs
- `DamageRecord` - Detected infrastructure damage
- `ConstructionProject` - Project tracking
- `EncroachmentRecord` - Illegal construction cases

## 🚀 Deployment

### Production Checklist
- [ ] Configure environment variables
- [ ] Set up PostgreSQL database
- [ ] Configure file storage (AWS S3)
- [ ] Set up SSL certificates
- [ ] Configure monitoring and logging
- [ ] Set up backup procedures
- [ ] Configure CI/CD pipeline

### Scaling Considerations
- Use Redis for session storage and caching
- Implement queue system for video processing
- Set up CDN for static assets
- Configure load balancing for multiple instances
- Implement database read replicas

## 🔒 Security Features

- Input validation and sanitization
- File type and size restrictions
- SQL injection prevention (Prisma ORM)
- XSS protection
- CSRF protection
- Rate limiting capabilities
- Secure file upload handling

## 📊 Monitoring & Analytics

- Real-time system health monitoring
- Performance metrics tracking
- Error logging and alerting
- User activity analytics
- Resource usage monitoring

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Check the documentation
- Review the troubleshooting guide

## 🔄 Updates & Roadmap

### Current Version: 1.0.0
- Complete dashboard implementation
- Video upload and analysis simulation
- Real-time monitoring interface
- Comprehensive data management

### Planned Features
- Real AI/ML integration
- Mobile application
- Advanced reporting
- Multi-tenant support
- API documentation
- Automated testing suite

---

Built with ❤️ for infrastructure monitoring and smart city initiatives.
