# Safety Manager AI - Feature Documentation

Complete feature reference and capabilities guide.

## Core Features

### 1. User Authentication & Authorization

**Capabilities**:
- Email/password signup
- Secure login with JWT
- Password hashing (bcryptjs)
- Profile management
- Password change
- Session management

**Security**:
- Passwords never stored in plain text
- JWT tokens expire after 30 days
- Secure cookie handling
- CORS protection
- Rate limiting on auth endpoints

**Usage**:
```javascript
// Register
POST /api/auth/register
{ name, email, password, organizationName }

// Login
POST /api/auth/login
{ email, password }

// Get Current User
GET /api/auth/me
Header: Authorization: Bearer <token>
```

---

### 2. Multi-Tenancy (Organization Management)

**Capabilities**:
- Create organizations
- Multiple users per organization
- Role-based access (Admin/Member)
- Organization settings
- Team member management

**Organization Roles**:
- **Admin**: Can manage members, organization settings
- **Member**: Can create alerts, view data

**Usage**:
```javascript
// Get Organization
GET /api/organizations/details

// Update Organization
PUT /api/organizations
{ name, description, logo, website, industry, size, settings }

// Get Team Members
GET /api/organizations/members

// Add Team Member
POST /api/organizations/members
{ email, name, role }

// Remove Team Member
DELETE /api/organizations/members/:userId

// Change Member Role
PUT /api/organizations/members/:userId/role
{ role: "Admin" | "Member" }
```

---

### 3. Alert Management

**Alert Lifecycle**:
1. Create alert with message
2. AI analyzes automatically
3. View analysis results
4. Update status (Open → In Progress → Resolved)
5. Add resolution notes
6. Delete if needed

**Alert Fields**:
```javascript
{
  alertMessage: String,
  explanation: String,
  cause: String,
  solutionSteps: [String],
  preventionTips: [String],
  severity: "Low" | "Medium" | "High",
  status: "Open" | "In Progress" | "Resolved",
  priorityActions: [String],
  tags: [String],
  organizationId: ObjectId,
  createdBy: ObjectId,
  assignedTo: ObjectId,
  resolution: String,
  resolvedAt: Date
}
```

**Usage**:
```javascript
// Create Alert (auto-analyzes)
POST /api/alerts
{ alertMessage: "Oil spill near loading dock" }
// Returns: Alert with AI analysis

// Get Alerts
GET /api/alerts?severity=High&status=Open&page=1&limit=20

// Get Single Alert
GET /api/alerts/:alertId

// Update Alert
PUT /api/alerts/:alertId
{ status: "In Progress", resolution: "...", assignedTo: userId }

// Delete Alert
DELETE /api/alerts/:alertId

// Get Statistics
GET /api/alerts/stats
// Returns: { totalAlerts, openAlerts, resolvedAlerts, highSeverityAlerts, alertsOverTime }
```

---

### 4. AI-Powered Analysis

**What AI Does**:
1. **Severity Detection**: Classifies as Low/Medium/High
2. **Root Cause Analysis**: Identifies why incident happened
3. **Solution Steps**: Provides step-by-step fixes
4. **Prevention Tips**: Suggests preventive measures
5. **Priority Actions**: Immediate actions to take
6. **Auto-Tagging**: Categorizes by issue type

**AI Models**:
- Primary: GPT-3.5-turbo (fast, cost-effective)
- Alternative: GPT-4 (more accurate)

**Fallback Mode**:
- If OpenAI unavailable, uses keyword-based analysis
- Still provides structured response
- Allows system to work without AI

**Customization**:
Edit `backend/utils/aiAnalysis.js`:

```javascript
// Change prompt
const prompt = `Your custom prompt here...`;

// Change model
const message = await openai.chat.completions.create({
  model: 'gpt-4',  // Change to gpt-4
  ...
});
```

---

### 5. Dashboard & Analytics

**Dashboard Shows**:
- Total alerts count
- Open alerts count
- Resolved alerts count
- High-risk alerts count
- Alerts trend (last 7 days)
- Severity distribution pie chart
- Recent alerts list

**Statistics API**:
```javascript
GET /api/alerts/stats

Response:
{
  totalAlerts: 45,
  openAlerts: 12,
  resolvedAlerts: 33,
  highSeverityAlerts: 5,
  alertsOverTime: [
    { _id: "2026-04-10", count: 3 },
    { _id: "2026-04-11", count: 5 },
    ...
  ]
}
```

**Charts Used**:
- Line Chart: Alerts over time
- Pie Chart: Severity distribution
- Stat Cards: Key metrics

---

### 6. Alert Filtering & Search

**Filter By**:
- Severity (Low, Medium, High)
- Status (Open, In Progress, Resolved)
- Date range
- Assigned to
- Organization

**Search Query**:
```javascript
GET /api/alerts?severity=High&status=Open&page=1&limit=20

Query Parameters:
- severity: Low | Medium | High
- status: Open | In Progress | Resolved
- page: Number (default 1)
- limit: Number (default 20)
```

---

### 7. Pagination

**Implementation**:
```javascript
{
  alerts: [...],
  pagination: {
    total: 100,
    page: 1,
    limit: 20,
    pages: 5
  }
}
```

**Frontend Usage**:
```javascript
// Fetch page 2
const { alerts, pagination } = await fetch('/api/alerts?page=2&limit=20');

// Calculate pages
const totalPages = pagination.pages;
```

---

### 8. Error Handling

**Error Response Format**:
```javascript
{
  error: "Error message here",
  statusCode: 400
}
```

**Common Status Codes**:
- 200: Success
- 201: Created
- 400: Bad Request (validation error)
- 401: Unauthorized (no/invalid token)
- 403: Forbidden (insufficient permissions)
- 404: Not Found
- 429: Too Many Requests (rate limited)
- 500: Server Error

**Error Middleware**:
Automatically catches and formats all errors.

---

### 9. Security Features

**Implemented**:
- Input validation on all endpoints
- Password hashing (10 salt rounds)
- JWT token validation
- Role-based access control
- Rate limiting (100 req/15min)
- CORS protection
- Error message sanitization

**In Header Validation**:
```javascript
// Checks for:
- Valid email format
- Non-empty strings
- Length limits
- Valid enum values
```

---

### 10. Notifications (Future)

**Planned Features**:
- Email alerts for high-severity incidents
- In-app notifications
- Slack integration
- SMS alerts (optional)

**To Implement Email**:
```javascript
// Add to backend
const transporter = nodemailer.createTransport({
  service: 'gmail',
  auth: { user, pass }
});

// Send on high severity
if (alert.severity === 'High') {
  await transporter.sendMail({
    to: organizationAdmins,
    subject: 'High Severity Alert',
    html: alertHTML
  });
}
```

---

## UI/UX Features

### Dashboard
- Modern dark theme
- Responsive grid layout
- Smooth animations
- Real-time updates

### Sidebar Navigation
- Mobile-friendly toggle
- Quick access to all sections
- User profile dropdown
- Logout button

### Alert Form
- Large text area
- Real-time character count
- Submit/Cancel buttons
- Loading states

### Alert Display
- Formatted sections for each analysis
- Color-coded severity badges
- Status badges
- Collapsible sections
- Edit mode for updates

### Alert History
- Sortable list
- Filter dropdowns
- Delete with confirmation
- Recent items first

---

## Performance Optimizations

### Frontend
- Code splitting with Vite
- Lazy loading components
- Memoization of expensive computations
- Efficient state management (Zustand)
- Tailwind CSS purging

### Backend
- MongoDB indexes on common queries
- Connection pooling
- Response compression (gzip)
- Middleware ordering for efficiency

### Database
```javascript
// Indexes created automatically:
- User: { email: 1 } // unique
- Alert: { organizationId: 1, createdAt: -1 }
- Alert: { organizationId: 1, severity: 1 }
- Alert: { organizationId: 1, status: 1 }
```

---

## Scalability

### Current (Single Server)
- Suitable for: <1000 users
- Database: Shared cluster
- Cost: $5-50/month

### Scaling Strategy
1. Add read replicas for database
2. Implement caching layer (Redis)
3. Use CDN for static assets
4. Horizontal scaling with load balancer
5. Separate AI analysis to workers

---

## API Rate Limits

**Current Limits**:
- 100 requests per 15 minutes per IP
- Per-endpoint limits can be added

**Customize**:
```javascript
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  message: 'Too many requests, try again later'
});
```

---

## Data Models

### User
```javascript
{
  _id: ObjectId,
  name: String,
  email: String (unique),
  password: String (hashed),
  role: "Admin" | "Member",
  organizationId: ObjectId,
  avatar: String,
  createdAt: Date,
  updatedAt: Date
}
```

### Organization
```javascript
{
  _id: ObjectId,
  name: String (unique),
  slug: String,
  description: String,
  logo: String,
  website: String,
  industry: String,
  size: String,
  plan: "Free" | "Pro" | "Enterprise",
  maxUsers: Number,
  maxAlerts: Number,
  aiEnabled: Boolean,
  emailNotificationsEnabled: Boolean,
  settings: { theme, language },
  createdAt: Date,
  updatedAt: Date
}
```

### Alert
```javascript
{
  _id: ObjectId,
  alertMessage: String,
  explanation: String,
  cause: String,
  solutionSteps: [String],
  preventionTips: [String],
  severity: "Low" | "Medium" | "High",
  status: "Open" | "In Progress" | "Resolved",
  priorityActions: [String],
  tags: [String],
  organizationId: ObjectId (indexed),
  createdBy: ObjectId,
  assignedTo: ObjectId,
  resolution: String,
  resolvedAt: Date,
  createdAt: Date (indexed),
  updatedAt: Date
}
```

---

## Future Enhancement Ideas

### Phase 2 (Short-term)
- [ ] Email notifications
- [ ] Advanced filtering
- [ ] Export to CSV/PDF
- [ ] Alert templates
- [ ] Custom workflows

### Phase 3 (Mid-term)
- [ ] Mobile app (React Native)
- [ ] Slack/Teams integration
- [ ] Google OAuth
- [ ] API webhooks
- [ ] Custom reports

### Phase 4 (Long-term)
- [ ] Predictive analytics
- [ ] ML-based recommendations
- [ ] Anomaly detection
- [ ] Custom AI models
- [ ] Multi-language support

---

## Maintenance & Updates

### Security Updates
- Check for updates: `npm audit`
- Fix vulnerabilities: `npm audit fix`
- Monthly security patches

### Feature Updates
- Test in development first
- Deploy backend first, then frontend
- Monitor error logs after deploy
- Rollback if issues occur

### Database Migrations
- Always backup before migrations
- Test in staging first
- Document all schema changes

---

## Compliance & Standards

**Data Protection**:
- GDPR ready (user data management)
- Data isolation by organization
- Audit logging (optional)
- User data export (future)

**Standards**:
- REST API conventions
- JWT best practices
- Password security (OWASP)
- Input validation

---

## Testing Checklist

**Before Launch**:
- [ ] Create account flow works
- [ ] Login works
- [ ] Can create alerts
- [ ] AI analysis completes
- [ ] Dashboard loads
- [ ] Filters work
- [ ] Admin features work
- [ ] Mobile responsive
- [ ] HTTPS works
- [ ] Rate limiting works
- [ ] Database backups work

---

## Monitoring Metrics

**To Track**:
- API response times
- Error rates
- Database query times
- User engagement
- AI analysis cost
- Storage usage
- Database size

---

Version: 1.0.0  
Last Updated: April 15, 2026
