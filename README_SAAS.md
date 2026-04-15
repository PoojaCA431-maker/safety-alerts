# Safety Manager AI - SaaS Platform

An enterprise-grade, AI-powered safety incident management platform built with modern technologies.

## Features

### 🎯 Core Features
- **Multi-User Support**: Multiple team members per organization
- **AI Analysis**: Powered by OpenAI for intelligent safety insights
- **Real-time Alerts**: Create, track, and resolve safety incidents
- **Organization Management**: Multi-tenant SaaS architecture
- **Role-Based Access**: Admin and Member roles
- **Beautiful Dashboard**: Real-time analytics and charts

### 🤖 AI-Powered Intelligence
- **Automatic Severity Detection**: ML-based severity classification
- **Root Cause Analysis**: AI identifies incident causes
- **Smart Solutions**: AI suggests step-by-step solutions
- **Prevention Tips**: Learn from incidents to prevent future ones
- **Auto-Tagging**: Intelligent categorization of alerts

### 📊 Analytics & Reporting
- **Real-time Dashboard**: See metrics at a glance
- **Trend Charts**: Alerts over time visualization
- **Severity Distribution**: Pie charts showing alert breakdown
- **Filterable History**: Search and filter past alerts
- **Export Ready**: Data available for reporting

### 🔐 Security
- **JWT Authentication**: Secure token-based auth
- **Password Hashing**: bcryptjs for secure passwords
- **Organization Isolation**: Complete data separation
- **Rate Limiting**: Protection against abuse
- **Input Validation**: Sanitized inputs throughout

---

## Tech Stack

### Frontend
- **React 19** - UI framework
- **Vite** - Lightning-fast build tool
- **Tailwind CSS** - Utility-first styling
- **Zustand** - Lightweight state management
- **Recharts** - Beautiful charts and analytics
- **Lucide Icons** - Modern icon set
- **Axios** - HTTP client

### Backend
- **Node.js + Express** - Server framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **OpenAI API** - AI analysis
- **bcryptjs** - Password hashing
- **Express Rate Limit** - Rate limiting

### Deployment
- **Vercel** - Frontend hosting (recommended)
- **Render/AWS** - Backend hosting
- **MongoDB Atlas** - Database hosting
- **Docker** - Containerization (optional)

---

## Project Structure

```
safety-manager/
├── backend/                 # Node.js Express API
│   ├── models/             # MongoDB schemas
│   │   ├── User.js
│   │   ├── Organization.js
│   │   └── Alert.js
│   ├── controllers/        # Business logic
│   │   ├── authController.js
│   │   ├── alertController.js
│   │   └── organizationController.js
│   ├── routes/             # API endpoints
│   │   ├── authRoutes.js
│   │   ├── alertRoutes.js
│   │   └── organizationRoutes.js
│   ├── middleware/         # Custom middleware
│   │   ├── authMiddleware.js
│   │   ├── errorHandler.js
│   │   ├── logger.js
│   │   └── validation.js
│   ├── utils/              # Utilities
│   │   └── aiAnalysis.js
│   ├── server.js           # Entry point
│   ├── .env.example        # Environment template
│   └── package.json
│
├── frontend/               # React + Vite SPA
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   │   ├── Sidebar.jsx
│   │   │   ├── AlertForm.jsx
│   │   │   ├── AlertDisplay.jsx
│   │   │   ├── AlertHistory.jsx
│   │   │   └── ProtectedRoute.jsx
│   │   ├── pages/          # Page components
│   │   │   ├── Login.jsx
│   │   │   └── Dashboard.jsx
│   │   ├── store/          # Zustand stores
│   │   │   ├── authStore.js
│   │   │   ├── alertStore.js
│   │   │   └── organizationStore.js
│   │   ├── App.jsx         # Root component
│   │   └── main.jsx        # Entry point
│   ├── .env.example        # Environment template
│   ├── tailwind.config.js  # Tailwind config
│   ├── vite.config.js      # Vite config
│   └── package.json
│
├── DEPLOYMENT_GUIDE.md     # Complete deployment guide
└── README.md              # This file
```

---

## Quick Start

### Prerequisites
- Node.js 18+
- npm or yarn
- MongoDB Atlas account (free)
- OpenAI API key

### 1. Clone Repository

```bash
git clone https://github.com/your-repo/safety-manager.git
cd safety-manager
```

### 2. Backend Setup

```bash
cd backend
npm install

# Create .env file
cp .env.example .env

# Add your credentials to .env
# MONGODB_URI=mongodb+srv://...
# OPENAI_API_KEY=sk-...
# JWT_SECRET=your_secret_key

# Start dev server
npm run dev
```

### 3. Frontend Setup

```bash
cd ../frontend
npm install

# Create .env file
cp .env.example .env

# Start dev server
npm run dev
```

### 4. Access Application

- Frontend: http://localhost:5173
- Backend API: http://localhost:5000/api
- Health Check: http://localhost:5000/api/health

---

## Environment Variables

### Backend (.env)

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/safety_manager?retryWrites=true&w=majority
JWT_SECRET=your_32_character_random_secret_key_here
OPENAI_API_KEY=sk-your-openai-api-key
FRONTEND_URL=http://localhost:5173
```

### Frontend (.env)

```env
VITE_API_URL=http://localhost:5000/api
```

---

## API Documentation

### Authentication

```
POST /api/auth/register
  Body: { name, email, password, organizationName }
  Response: { _id, name, email, role, organizationId, token }

POST /api/auth/login
  Body: { email, password }
  Response: { _id, name, email, role, organizationId, token }

GET /api/auth/me
  Headers: { Authorization: Bearer <token> }
  Response: { User object }
```

### Alerts

```
POST /api/alerts
  Headers: { Authorization: Bearer <token> }
  Body: { alertMessage }
  Response: { Alert object with AI analysis }

GET /api/alerts?severity=High&status=Open&page=1&limit=20
  Headers: { Authorization: Bearer <token> }
  Response: { alerts: [], pagination: {} }

GET /api/alerts/:id
  Headers: { Authorization: Bearer <token> }
  Response: { Alert object }

PUT /api/alerts/:id
  Headers: { Authorization: Bearer <token> }
  Body: { status, resolution, assignedTo }
  Response: { Updated alert }

DELETE /api/alerts/:id
  Headers: { Authorization: Bearer <token> }
  Response: { success message }

GET /api/alerts/stats
  Headers: { Authorization: Bearer <token> }
  Response: { totalAlerts, openAlerts, highSeverityAlerts, alertsOverTime }
```

### Organization

```
GET /api/organizations/details
GET /api/organizations/members
POST /api/organizations/members  (Admin only)
PUT /api/organizations  (Admin only)
DELETE /api/organizations/members/:userId  (Admin only)
PUT /api/organizations/members/:userId/role  (Admin only)
```

---

## Usage Examples

### Create an Alert

1. Navigate to Dashboard
2. Click "+ New Alert"
3. Describe the safety incident
4. Click "Analyze Alert"
5. AI analyzes and returns insights
6. View full details or update status

### Manage Team

1. Go to Settings (Admin only)
2. Click "Team" section
3. Add new members with email
4. Assign roles (Admin/Member)
5. Remove members if needed

### View Analytics

Dashboard shows:
- Total alerts count
- Open alerts
- Resolved alerts
- High-risk alerts
- Trend chart (last 7 days)
- Severity distribution
- Recent alerts list

---

## Development

### Build Commands

**Frontend**:
```bash
cd frontend
npm run dev      # Start dev server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

**Backend**:
```bash
cd backend
npm run dev      # Start with nodemon
npm start        # Start production server
```

### Code Style

- Use ES6+ features
- Follow naming conventions
- Comment complex logic
- Use proper error handling
- No console.log in production

### Testing

```bash
# Frontend (add when ready)
npm run test

# Backend (add when ready)
npm run test
```

---

## Deployment

### One-Click Deployment

#### Vercel + Render

1. **Render Backend**: [render.com](https://render.com)
   - Connect GitHub
   - Root Directory: `backend`
   - Set environment variables
   - Deploy

2. **Vercel Frontend**: [vercel.com](https://vercel.com)
   - Connect GitHub
   - Root Directory: `frontend`
   - Set `VITE_API_URL` to Render URL
   - Deploy

See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for detailed instructions.

---

## Features Roadmap

### Phase 1 (Current)
- [x] User authentication
- [x] Alert creation
- [x] AI analysis
- [x] Dashboard
- [x] Multi-tenancy

### Phase 2
- [ ] Email notifications
- [ ] Advanced filtering
- [ ] Alert templates
- [ ] Custom reports

### Phase 3
- [ ] Mobile app
- [ ] Slack integration
- [ ] Google OAuth
- [ ] API webhooks

### Phase 4
- [ ] Machine learning predictions
- [ ] Anomaly detection
- [ ] Predictive analytics
- [ ] Custom AI models

---

## Security Considerations

1. **Always use HTTPS** in production
2. **Keep JWT_SECRET confidential**
3. **Rotate secrets regularly**
4. **Enable IP whitelisting** in MongoDB
5. **Use strong passwords** (min 16 chars)
6. **Keep dependencies updated**: `npm audit fix`
7. **Enable MFA** for critical accounts
8. **Regular backups** of database

---

## Troubleshooting

### Port Already in Use

```bash
# Find and kill process using port 5000
lsof -i :5000
kill -9 <PID>
```

### MongoDB Connection Error

```bash
# Check connection string
# Verify IP is whitelisted
# Ensure credentials are correct
```

### OpenAI API Errors

- Check API key validity
- Verify account balance
- Check rate limits
- Review error messages

### CORS Errors

- Update `FRONTEND_URL` to match frontend domain
- Clear browser cache
- Check request headers

---

## Performance Optimization

- Frontend built with Vite (instant HMR)
- API response caching
- Database indexes on frequently queried fields
- Lazy loading of components
- Image optimization
- Gzip compression enabled

---

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

---

## Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open Pull Request

---

## License

MIT License - See LICENSE file for details

---

## Support

- **Documentation**: See README.md in each directory
- **Issues**: [GitHub Issues](https://github.com/your-repo/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-repo/discussions)
- **Email**: support@your-domain.com

---

## Acknowledgments

- OpenAI for AI capabilities
- MongoDB for database
- Vercel for frontend hosting
- Render for backend hosting
- React community for amazing tools

---

## Status

**Current Version**: 1.0.0  
**Status**: Production Ready  
**Last Updated**: April 15, 2026

Made with ❤️ for Safety Professionals
