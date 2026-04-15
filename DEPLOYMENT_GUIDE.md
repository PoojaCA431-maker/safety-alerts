# Safety Manager AI - Production Deployment Guide

A comprehensive guide for deploying the SaaS platform to production.

## Quick Start (5 minutes)

### Prerequisites
- Node.js 18+ and npm
- MongoDB Atlas account (free)
- OpenAI API key
- Git

### 1. Setup MongoDB Atlas

1. Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create free account and cluster (M0 tier)
3. Create database user with strong password
4. Whitelist your IP or use 0.0.0.0 for testing
5. Get connection string: Click "Connect" → "Connect to your application"

### 2. Setup OpenAI

1. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Create new API key
3. Save securely (shown only once)

### 3. Environment Configuration

**Backend (`backend/.env`)**:
```env
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/safety_manager?retryWrites=true&w=majority
JWT_SECRET=generate_a_random_string_32_chars_long_here
OPENAI_API_KEY=sk-your-openai-key
FRONTEND_URL=https://your-frontend-domain.com
```

**Frontend (`frontend/.env`)**:
```env
VITE_API_URL=https://your-backend-domain.com/api
```

### 4. Generate JWT Secret

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

---

## Full Deployment Guide

### Option A: Vercel (Frontend) + Render (Backend)

#### Deploy Backend to Render

1. **Push to GitHub**:
   ```bash
   git add .
   git commit -m "Deploy to production"
   git push origin main
   ```

2. **Create Render Account**: https://render.com

3. **Create Web Service**:
   - Click "New" → "Web Service"
   - Connect GitHub repository
   - Choose your repository
   - Set:
     - **Name**: safety-manager-api
     - **Root Directory**: backend
     - **Environment**: Node
     - **Build Command**: `npm install`
     - **Start Command**: `npm start`

4. **Add Environment Variables**:
   - **NODE_ENV**: production
   - **MONGODB_URI**: (your MongoDB connection string)
   - **JWT_SECRET**: (generated secret)
   - **OPENAI_API_KEY**: (your OpenAI key)
   - **FRONTEND_URL**: https://your-vercel-app.vercel.app

5. **Deploy**: Click "Create Web Service"
   - Wait for build to complete
   - Copy the URL: https://safety-manager-api.onrender.com

#### Deploy Frontend to Vercel

1. **Create Vercel Account**: https://vercel.com

2. **Import Project**:
   - Click "Add New" → "Project"
   - Import your GitHub repository
   - Choose repository

3. **Configure Project**:
   - **Framework Preset**: Vite
   - **Root Directory**: frontend
   - **Build Command**: npm run build
   - **Output Directory**: dist

4. **Environment Variables**:
   - **VITE_API_URL**: https://safety-manager-api.onrender.com/api

5. **Deploy**: Click "Deploy"
   - Vercel auto-deploys on push
   - Get URL: https://your-app.vercel.app

#### Test Deployment

```bash
# Test backend
curl https://safety-manager-api.onrender.com/api/health

# Test frontend
Visit https://your-app.vercel.app
```

---

### Option B: AWS (Full Stack)

#### EC2 Backend Setup

1. **Launch EC2 Instance**:
   - Ubuntu 22.04 LTS
   - t3.micro (free tier)
   - Security group: allow SSH (22), HTTP (80), HTTPS (443)

2. **SSH into Instance**:
   ```bash
   ssh -i your-key.pem ubuntu@your-instance-ip
   ```

3. **Install Dependencies**:
   ```bash
   sudo apt update
   sudo apt install nodejs npm git certbot python3-certbot-nginx nginx

   # Verify installations
   node --version
   npm --version
   ```

4. **Clone Repository**:
   ```bash
   git clone https://github.com/your-repo/safety-manager.git
   cd safety-manager/backend
   npm install
   ```

5. **Create .env File**:
   ```bash
   nano .env
   ```
   Add production variables

6. **Install PM2 (Process Manager)**:
   ```bash
   sudo npm install -g pm2
   pm2 start server.js --name "safety-manager"
   pm2 startup
   pm2 save
   ```

7. **Setup Nginx Reverse Proxy**:
   ```bash
   sudo nano /etc/nginx/sites-available/safety-manager
   ```
   
   ```nginx
   upstream safety_manager {
       server 127.0.0.1:5000;
   }

   server {
       listen 80;
       server_name api.your-domain.com;

       location / {
           proxy_pass http://safety_manager;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

8. **Enable SSL with Let's Encrypt**:
   ```bash
   sudo certbot --nginx -d api.your-domain.com
   ```

9. **Restart Nginx**:
   ```bash
   sudo systemctl restart nginx
   ```

#### CloudFront (CDN) for Frontend

1. Create S3 bucket for frontend build
2. Upload `frontend/dist` contents
3. Create CloudFront distribution
4. Use CloudFront URL in backend CORS

---

### Option C: Docker Deployment

#### Create Docker Images

**backend/Dockerfile**:
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 5000

CMD ["node", "server.js"]
```

**frontend/Dockerfile**:
```dockerfile
FROM node:18-alpine as build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**frontend/nginx.conf**:
```nginx
server {
    listen 80;
    location / {
        root /usr/share/nginx/html;
        try_files $uri /index.html;
    }
    location /api {
        proxy_pass http://backend:5000;
    }
}
```

**docker-compose.yml**:
```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:6
    container_name: safety-manager-db
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: admin123
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

  backend:
    build: ./backend
    container_name: safety-manager-api
    environment:
      NODE_ENV: production
      MONGODB_URI: mongodb://admin:admin123@mongodb:27017/safety_manager?authSource=admin
      JWT_SECRET: your_secret_here
      OPENAI_API_KEY: your_key_here
      FRONTEND_URL: http://localhost:3000
    ports:
      - "5000:5000"
    depends_on:
      - mongodb

  frontend:
    build: ./frontend
    container_name: safety-manager-web
    environment:
      VITE_API_URL: http://localhost:5000/api
    ports:
      - "3000:80"
    depends_on:
      - backend

volumes:
  mongo_data:
```

**Run Docker Compose**:
```bash
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

---

## Post-Deployment Checklist

### Security
- [ ] JWT_SECRET is unique and >32 characters
- [ ] MONGODB_URI uses strong password
- [ ] OpenAI API key is valid
- [ ] HTTPS is enforced (redirect HTTP → HTTPS)
- [ ] CORS only allows your frontend domain
- [ ] Rate limiting is active (100 req/15min)
- [ ] Database backups are enabled
- [ ] Firewall rules are configured

### Performance
- [ ] Frontend assets are minified
- [ ] API response times < 500ms
- [ ] Database indexes are created
- [ ] CDN is configured for static assets
- [ ] Gzip compression is enabled

### Monitoring
- [ ] Error logging is setup
- [ ] Performance monitoring is enabled
- [ ] Health checks are configured
- [ ] Alerts are setup for failures
- [ ] Logs are being collected

### Documentation
- [ ] API documentation is accessible
- [ ] Environment variables are documented
- [ ] Deployment steps are recorded
- [ ] Rollback procedures are defined

---

## Troubleshooting

### Issue: 502 Bad Gateway

**Solution**:
```bash
# Check backend is running
curl https://your-backend/api/health

# Check logs (Render)
# Dashboard → Logs

# Restart if needed (PM2)
pm2 restart safety-manager
```

### Issue: CORS Errors

**Solution**: Verify `FRONTEND_URL` matches your frontend domain exactly

```javascript
// backend/server.js
cors({
  origin: process.env.FRONTEND_URL,
  credentials: true
})
```

### Issue: MongoDB Connection Failed

**Solution**:
1. Check connection string format
2. Verify IP is whitelisted in MongoDB Atlas
3. Ensure username/password are URL-encoded if they contain special chars

```bash
# Test connection
mongo "mongodb+srv://user:pass@cluster.mongodb.net/safety_manager"
```

### Issue: API Rate Limiting

**Solution**: Adjust in backend/server.js

```javascript
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutes
  max: 100                    // requests per window
});
```

### Issue: OpenAI API Errors

**Solutions**:
- Check API key is valid
- Verify account has credits
- Check usage limits
- Monitor cost at platform.openai.com/account/billing

---

## Monitoring & Maintenance

### Daily Tasks
- [ ] Check error logs
- [ ] Monitor database size
- [ ] Review API performance metrics

### Weekly Tasks
- [ ] Analyze usage patterns
- [ ] Check security alerts
- [ ] Update dependencies: `npm outdated`

### Monthly Tasks
- [ ] Review costs and optimize
- [ ] Update production backups
- [ ] Security audit logs
- [ ] Update SSL certificates (auto with Let's Encrypt)

### Backup Strategy

**MongoDB Atlas**:
- Free tier: 7-day backup retention
- Paid tier: Point-in-time recovery

**Application Code**:
- GitHub: Primary backup
- Weekly: Tag releases in Git

---

## Rollback Procedure

### If Latest Deploy Fails

**Render**:
1. Dashboard → Deployments
2. Select previous successful deploy
3. Click "Redeploy"

**Vercel**:
1. Deployments tab
2. Select previous version
3. Click "Redeploy"

**AWS/EC2**:
```bash
# Revert to previous commit
git revert HEAD
git push

# Or restart last known good version
pm2 restart safety-manager
```

---

## Scaling to Production

### Single Region (Current)
- Good for: Testing, small teams (<50 users)
- Cost: ~$5-15/month

### Multi-Region
- Add edge locations via CDN
- Use MongoDB Atlas multi-region
- Cost: $50-200/month

### High Availability
- Add database replication
- Use load balancers
- Auto-scaling groups
- Cost: $200+/month

---

## Support Resources

- **Render Docs**: https://render.com/docs
- **Vercel Docs**: https://vercel.com/docs
- **MongoDB Atlas**: https://docs.mongodb.com/atlas
- **OpenAI API**: https://platform.openai.com/docs
- **Express.js**: https://expressjs.com
- **React**: https://react.dev

---

## Cost Estimation

| Service | Free Tier | Paid (Monthly) |
|---------|-----------|----------------|
| MongoDB Atlas | 512MB | $5-100 |
| Render | 750 hours | $7-100 |
| Vercel | ✓ | $20-100 |
| OpenAI API | $5 credit | Pay as you go |
| Domain | - | $10-15 |
| SSL | ✓ (Let's Encrypt) | - |
| **TOTAL** | **~$5** | **$42-315+** |

---

Version: 1.0.0
Last Updated: April 15, 2026
