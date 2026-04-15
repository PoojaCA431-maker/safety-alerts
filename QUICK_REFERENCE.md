# Safety Manager AI - Quick Reference Guide

## What You Just Got

A **production-ready SaaS platform** for safety incident management with AI-powered analysis.

---

## Key Files to Know

### Backend Entry Points
- **Main App**: `backend/server.js`
- **Auth**: `backend/controllers/authController.js`
- **Alerts**: `backend/controllers/alertController.js`
- **Database Models**: `backend/models/`

### Frontend Entry Points
- **Main App**: `frontend/src/App.jsx`
- **Dashboard**: `frontend/src/pages/Dashboard.jsx`
- **State Management**: `frontend/src/store/`

### Configuration
- **Backend Env**: `backend/.env.example`
- **Frontend Env**: `frontend/.env.example`
- **Deployment Guide**: `DEPLOYMENT_GUIDE.md`

---

## Quick Commands

### Start Development

```bash
# Terminal 1 - Backend
cd backend
npm install
npm run dev

# Terminal 2 - Frontend
cd frontend
npm install
npm run dev
```

### Build for Production

```bash
# Backend (no build needed)
cd backend && npm start

# Frontend
cd frontend && npm run build
```

### Install Dependencies

```bash
cd backend && npm install
cd ../frontend && npm install
```

---

## Environment Variables

### Required for Backend
```
MONGODB_URI=        # MongoDB connection
OPENAI_API_KEY=     # OpenAI API key
JWT_SECRET=         # Random 32-char string
```

### Required for Frontend
```
VITE_API_URL=       # Backend API URL
```

### Optional
```
NODE_ENV=           # development/production
PORT=               # Server port (default: 5000)
FRONTEND_URL=       # Frontend URL for CORS
```

---

## Project Structure Summary

```
Backend (Node.js/Express)
├── Models (User, Organization, Alert)
├── Controllers (Auth, Alerts, Organization)
├── Routes (/api/auth, /api/alerts, /api/organizations)
├── Middleware (Auth, Validation, Logging)
└── Utils (AI Analysis with OpenAI)

Frontend (React/Vite)
├── Pages (Login, Dashboard)
├── Components (Sidebar, AlertForm, AlertDisplay)
├── Store (Auth, Alert, Organization state)
└── Styling (Tailwind CSS)

Database (MongoDB)
├── Users collection
├── Organizations collection
└── Alerts collection
```

---

## API Endpoints Summary

### Auth
- `POST /api/auth/register` - Create account
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/profile` - Update profile
- `POST /api/auth/change-password` - Change password

### Alerts
- `POST /api/alerts` - Create alert (with AI analysis)
- `GET /api/alerts` - Get all alerts
- `GET /api/alerts/:id` - Get alert details
- `PUT /api/alerts/:id` - Update alert
- `DELETE /api/alerts/:id` - Delete alert
- `GET /api/alerts/stats` - Get statistics

### Organization
- `GET /api/organizations/details` - Get org details
- `PUT /api/organizations` - Update org (admin only)
- `GET /api/organizations/members` - Get team
- `POST /api/organizations/members` - Add member (admin)
- `DELETE /api/organizations/members/:id` - Remove member (admin)
- `PUT /api/organizations/members/:id/role` - Change role (admin)

---

## Feature Checklist

### ✅ Implemented
- [x] User Authentication (JWT)
- [x] Organization Multi-tenancy
- [x] Alert Management
- [x] AI Analysis (OpenAI)
- [x] Dashboard with Analytics
- [x] Severity Detection
- [x] Status Tracking
- [x] Role-Based Access
- [x] Error Handling
- [x] Rate Limiting
- [x] Input Validation
- [x] Modern UI/UX
- [x] Responsive Design

### 🔮 Future Features
- [ ] Email Notifications
- [ ] Slack Integration
- [ ] Google OAuth
- [ ] Mobile App
- [ ] Advanced Reports
- [ ] API Webhooks
- [ ] Custom Workflows

---

## Deployment Checklist

### Before Going Live
1. [ ] Update `JWT_SECRET` to strong value
2. [ ] Set `MONGODB_URI` to production database
3. [ ] Add `OPENAI_API_KEY`
4. [ ] Set `NODE_ENV=production`
5. [ ] Update `FRONTEND_URL` with production URL
6. [ ] Enable HTTPS
7. [ ] Configure firewall
8. [ ] Setup backups
9. [ ] Enable monitoring
10. [ ] Test all endpoints

### Deployment Options
- **Recommended**: Vercel (Frontend) + Render (Backend)
- **Alternative**: AWS EC2 + MongoDB Atlas
- **Docker**: docker-compose for full stack

See `DEPLOYMENT_GUIDE.md` for detailed steps.

---

## Common Tasks

### Add New Alert Type
1. Update `alertSchema` in `backend/models/Alert.js`
2. Update `createAlert` controller
3. Update frontend `AlertForm` component
4. Test via API

### Add Organization Feature
1. Add field to `organizationSchema`
2. Create route in `organizationRoutes.js`
3. Add store method in `organizationStore.js`
4. Create UI component in frontend

### Change AI Behavior
Edit `backend/utils/aiAnalysis.js`:
- Modify prompt for different analysis
- Change model (`gpt-3.5-turbo` vs `gpt-4`)
- Adjust response parsing

---

## Troubleshooting

### Backend won't start
```bash
# Check port is available
lsof -i :5000

# Check .env file exists with all required vars
cat backend/.env

# Check MongoDB connection
# Test: mongo "your_connection_string"
```

### Frontend won't load
```bash
# Check VITE_API_URL is correct
cat frontend/.env

# Check backend is running
curl http://localhost:5000/api/health

# Clear cache
npm run dev -- --force
```

### AI not analyzing alerts
```bash
# Check OPENAI_API_KEY is valid
# Check API account has credits
# Check rate limits: https://platform.openai.com/account/rate-limits
```

### Database errors
```bash
# Check connection string format
# Verify IP is whitelisted in MongoDB Atlas
# Test connection: mongo "connection_string"
```

---

## Performance Tips

1. **Frontend**: Build with `npm run build` for production
2. **Backend**: Use PM2 for process management
3. **Database**: Index frequently queried fields
4. **API**: Implement caching for stats
5. **Assets**: Use CDN for static files

---

## Security Reminders

⚠️ **Critical**:
- Never commit `.env` files
- Regenerate `JWT_SECRET` in production
- Use HTTPS everywhere
- Enable CORS only for your domain
- Rotate API keys regularly

---

## File Size Reference

```
Frontend build: ~400KB
Backend size: ~200MB (with node_modules)
Database typical: <100MB (free tier)
Monthly API calls: Depends on usage
```

---

## Next Steps After Deployment

1. **Monitor**: Set up error tracking (Sentry, DataDog)
2. **Analytics**: Track user behavior
3. **Feedback**: Collect user feedback
4. **Iterate**: Build features based on feedback
5. **Scale**: Plan for growth

---

## Resources

- [MongoDB Docs](https://docs.mongodb.com)
- [Express Guide](https://expressjs.com)
- [React Docs](https://react.dev)
- [OpenAI API](https://platform.openai.com/docs)
- [Vite Guide](https://vitejs.dev)
- [Tailwind CSS](https://tailwindcss.com)
- [Zustand Docs](https://github.com/pmndrs/zustand)

---

## Version Info

- **Version**: 1.0.0
- **Created**: April 15, 2026
- **Node**: 18+
- **npm**: 9+
- **MongoDB**: 4.0+

---

## Support

For issues:
1. Check `DEPLOYMENT_GUIDE.md`
2. Review error logs
3. Test with Postman/curl
4. Check GitHub Issues
5. Contact support

---

**Ready to launch? See DEPLOYMENT_GUIDE.md for step-by-step instructions!**
