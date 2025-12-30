# CLAUDE.md - AI Assistant Guide for MoneyIsEverything

> **Quick Reference**: This is a FastAPI + Gemini Vision AI app for detecting fake Indian currency. Python 3.11+, SQLite database, vanilla JS frontend. Authentication required for all features. Main files: `server.py` (backend), `static/` (frontend), `users.db` (SQLite). Branch: `claude/claude-md-mjsa1czgi7jd5yzv-FPuDK`.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Conventions](#development-conventions)
4. [Key Files Reference](#key-files-reference)
5. [Common Tasks](#common-tasks)
6. [Database Management](#database-management)
7. [API Patterns](#api-patterns)
8. [Frontend Patterns](#frontend-patterns)
9. [Security Considerations](#security-considerations)
10. [Testing Guidelines](#testing-guidelines)
11. [Deployment Process](#deployment-process)
12. [Git Workflow](#git-workflow)
13. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Project Overview

### What This Application Does
**MoneyIsEverything** is a full-stack web application that detects counterfeit Indian currency notes using Google's Gemini 2.0 Flash Vision API. Users can upload currency images and receive AI-powered authenticity analysis with confidence scoring.

### Core Features
- **User Authentication**: Registration, login, session management (bcrypt + cookies)
- **Currency Detection**: Upload images, AI analysis returns REAL or FAKE (no UNCERTAIN)
- **Dashboard**: Statistics showing total checks, real vs fake counts, visual charts
- **History**: Complete audit trail of all detections with detailed explanations
- **Responsive UI**: Purple gradient theme, drag-and-drop upload, animations

### Technology Stack
- **Backend**: FastAPI (Python 3.11+), Uvicorn ASGI server
- **Database**: SQLite 3.x (`users.db`, 20MB production data)
- **AI/ML**: Google Gemini 2.0 Flash Vision API
- **Frontend**: Vanilla HTML5/CSS3/JavaScript (no frameworks)
- **Deployment**: Replit with autoscale configuration
- **Package Manager**: uv (modern Python package manager)

### Environment
- **Python Version**: 3.11+
- **Port**: 5000 (maps to external port 80 on Replit)
- **Required Secrets**: `GEMINI_API_KEY` (from Google AI Studio)
- **Database File**: `users.db` (SQLite, auto-created on first run)

---

## Codebase Structure

```
/home/user/MoneyIsEverything/
├── server.py                    # Main FastAPI application (396 lines)
│   ├── Lines 1-36:   Imports & configuration
│   ├── Lines 37-69:  Database initialization
│   ├── Lines 71-115: Authentication helpers
│   ├── Lines 119-189: Auth routes (login, register, logout)
│   ├── Lines 191-275: Main /predict endpoint (AI detection)
│   ├── Lines 277-329: Dashboard routes & stats API
│   ├── Lines 331-379: History routes & detail API
│   ├── Lines 381-387: Health check endpoint
│   └── Lines 393-395: Server entry point
│
├── static/                      # Frontend assets (served via StaticFiles)
│   ├── index.html              # Main currency upload page
│   ├── script.js               # Main page logic (128 lines)
│   ├── style.css               # Main styling (578 lines, purple theme)
│   ├── login.html              # Login page
│   ├── register.html           # Registration page
│   ├── auth-style.css          # Authentication pages styling
│   ├── dashboard.html          # Statistics dashboard
│   ├── dashboard.js            # Dashboard with canvas charts
│   ├── history.html            # Detection history table
│   └── history.js              # History with modal details
│
├── users.db                     # SQLite database (20MB, contains production data)
│   ├── users table:            id, username, password_hash, created_at
│   └── history table:          id, username, image_data, result, confidence, explanation, timestamp
│
├── pyproject.toml              # Python dependencies (uv format)
├── uv.lock                     # Locked dependency versions (996 lines)
├── .replit                     # Replit environment configuration
├── .gitignore                  # Git ignore patterns
├── README.md                   # User-facing documentation
├── replit.md                   # Developer documentation
├── CLAUDE.md                   # This file - AI assistant guide
└── attached_assets/            # Sample images and requirements docs
```

### Architecture Pattern
- **Backend**: FastAPI with SQLite (no ORM, raw SQL with parameterized queries)
- **Frontend**: Server-rendered HTML with vanilla JavaScript (no build step)
- **State Management**: Session-based auth with in-memory SESSIONS dict + httpOnly cookies
- **Data Flow**: Client → FastAPI → Gemini API → Response → Client
- **Static Files**: Mounted at root via `app.mount("/", StaticFiles(directory="static", html=True))`

---

## Development Conventions

### Python Code Style
1. **Imports**: Standard library → Third-party → Local (grouped with blank lines)
2. **Functions**: Snake_case, clear names (`verify_user`, `create_session`)
3. **Database Operations**: Use context managers (`with sqlite3.connect(DATABASE)`)
4. **Error Handling**: Raise `HTTPException` with appropriate status codes
5. **Type Hints**: Minimal usage (FastAPI handles validation via Pydantic)
6. **Comments**: Inline comments only where logic is complex

### JavaScript Code Style
1. **Variables**: camelCase (`uploadArea`, `fileInput`)
2. **Functions**: Async/await pattern for all API calls
3. **Error Handling**: Try/catch blocks with user-friendly error messages
4. **DOM Selection**: `getElementById` for specific elements
5. **Event Listeners**: Arrow functions for callbacks
6. **API Calls**: `fetch()` with explicit method, headers, body

### CSS Conventions
1. **Color Scheme**: Purple gradient (`#667eea` to `#764ba2`)
2. **Layout**: Flexbox for alignment, CSS Grid for dashboards
3. **Responsive**: Mobile-first approach, media queries for desktop
4. **Animations**: CSS transitions (0.3s ease), no JavaScript animations
5. **Class Naming**: Kebab-case (`result-label`, `upload-area`)

### Naming Conventions
- **Routes**: Kebab-case (`/api/dashboard-stats`)
- **Database Tables**: Lowercase singular (`users`, `history`)
- **Session Keys**: Lowercase (`username`, `expires`)
- **CSS Classes**: Semantic names (`.real`, `.fake`, `.uncertain`)

---

## Key Files Reference

### server.py (Main Backend)
**Purpose**: FastAPI application with all routes and business logic

**Key Functions**:
- `init_database()` (37-69): Creates tables, adds default admin user
- `hash_password(password)` (71-72): Bcrypt password hashing
- `verify_user(username, password)` (74-85): Check credentials
- `create_user(username, password)` (87-98): Register new user
- `create_session(username)` (100-103): Generate session token
- `verify_session(session_id)` (105-115): Validate session token
- `@app.post("/predict")` (191-275): Main AI detection endpoint

**Important Variables**:
- `DATABASE = "users.db"`: SQLite database file path
- `SESSIONS = {}`: In-memory session storage (key: session_id, value: {username, expires})
- `api_key = os.getenv("GEMINI_API_KEY")`: Gemini API key from environment

**Dependencies**: See `pyproject.toml` for full list

### static/script.js (Main Page Logic)
**Purpose**: Client-side logic for currency upload and detection

**Key Functions**:
- `fetchUser()` (14-24): Load current user info
- `handleFile(file)` (66-82): Process uploaded/dropped file
- `uploadImage(file)` (84-110): Send image to /predict endpoint
- `displayResults(data)` (112-121): Show detection results with animation
- `showError(message)` (123-127): Display error messages

**Event Handlers**:
- Click upload area → trigger file input
- Drag over → add visual feedback
- Drop file → upload and analyze
- Logout button → clear session

### static/style.css (Main Styling)
**Purpose**: Responsive styling with purple gradient theme

**Key Classes**:
- `.container`: Max 1200px width, centered layout
- `.upload-area`: Drag-drop zone with dashed border
- `.result-label`: Color-coded badge (green=REAL, red=FAKE, yellow=UNCERTAIN)
- `.confidence-bar`: Animated progress bar for confidence percentage
- `.dragover`: Visual feedback during file drag

**Color Palette**:
- Primary gradient: `linear-gradient(135deg, #667eea 0%, #764ba2 100%)`
- REAL: `#10b981` (green)
- FAKE: `#ef4444` (red)
- UNCERTAIN: `#f59e0b` (yellow)

### users.db (SQLite Database)
**Purpose**: Persistent storage for users and detection history

**Tables**:
1. `users`: User accounts with bcrypt password hashes
2. `history`: All currency detections with base64 images and AI explanations

**Size**: 20MB (production data - handle with care)
**Backup**: Not automated - manual backups recommended before schema changes

---

## Common Tasks

### Adding a New API Endpoint

1. **Define the route in server.py**:
```python
@app.post("/api/new-endpoint")
async def new_endpoint(session_id: str = Cookie(None)):
    username = verify_session(session_id)
    if not username:
        raise HTTPException(status_code=401, detail="Unauthorized")

    # Your logic here
    return JSONResponse({"status": "success"})
```

2. **Call from JavaScript**:
```javascript
async function callNewEndpoint() {
    try {
        const response = await fetch('/api/new-endpoint', { method: 'POST' });
        const data = await response.json();
        // Handle response
    } catch (err) {
        console.error('Error:', err);
    }
}
```

3. **Test manually**: Run server, open browser, check browser console

### Modifying the Database Schema

**WARNING**: No migration framework exists. Manual process required.

1. **Backup the database**:
```bash
cp users.db users.db.backup
```

2. **Add ALTER TABLE statement in init_database()**:
```python
cursor.execute('ALTER TABLE users ADD COLUMN email TEXT')
```

3. **Handle existing data**: Write data migration if needed

4. **Test thoroughly**: Verify existing features still work

### Adding a New Frontend Page

1. **Create HTML file in static/**:
```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- Navigation bar (copy from index.html) -->
    <!-- Your content -->
    <script src="your-script.js"></script>
</body>
</html>
```

2. **Create corresponding JS file** (optional)

3. **Add navigation link** to all existing pages' nav bars

4. **Create route in server.py** if authentication needed:
```python
@app.get("/your-page")
async def your_page(session_id: str = Cookie(None)):
    if not verify_session(session_id):
        return RedirectResponse("/login")
    return FileResponse("static/your-page.html")
```

### Updating the AI Prompt

**Location**: `server.py`, inside the `/predict` endpoint (around line 220)

**Current Prompt**:
```python
prompt = """Analyze this Indian currency note image.
IMPORTANT: If serial number shows all zeros (000000), it's FAKE.
Check: watermark, security thread, print quality, colors.
Respond: REAL or FAKE only. Be decisive."""
```

**Guidelines**:
- Keep it concise (shorter = faster Gemini response)
- Always enforce REAL/FAKE binary classification
- Include critical security features to check
- Test with sample images after changes

### Running Locally

1. **Set environment variable**:
```bash
export GEMINI_API_KEY="your-api-key-here"
```

2. **Install dependencies**:
```bash
uv sync
```

3. **Run server**:
```bash
python server.py
```

4. **Open browser**: `http://localhost:5000`

5. **Login**: Default credentials are `admin` / `admin123`

---

## Database Management

### Schema Overview

#### users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

**Constraints**:
- Username must be unique
- Password stored as bcrypt hash (never plaintext)
- Default admin account: `admin` / `admin123`

**Validation**:
- Username: min 3 characters (enforced in frontend)
- Password: min 6 characters (enforced in frontend)

#### history Table
```sql
CREATE TABLE history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL,
    image_data TEXT NOT NULL,           -- Base64 encoded PNG/JPEG
    result TEXT NOT NULL,                -- "REAL" or "FAKE"
    confidence REAL NOT NULL,            -- 0-100 percentage
    explanation TEXT,                    -- AI analysis (optional)
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
)
```

**Notes**:
- `image_data`: Full base64 image (can be large)
- `explanation`: Can be NULL (recent changes removed detailed explanations)
- No foreign key to `users` (intentional - allows user deletion without cascade)

### Querying the Database

**Using Python**:
```python
with sqlite3.connect(DATABASE) as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE username = ?", (username,))
    result = cursor.fetchone()
```

**Using SQLite CLI**:
```bash
sqlite3 users.db
.tables
SELECT * FROM users LIMIT 5;
.exit
```

### Session Management

**Storage**: In-memory dictionary (not persistent across restarts)

```python
SESSIONS = {
    "random-session-id": {
        "username": "admin",
        "expires": datetime object (24 hours from creation)
    }
}
```

**Session Creation**:
1. Generate random token: `secrets.token_urlsafe(32)`
2. Store in SESSIONS dict with 24-hour expiry
3. Set httpOnly cookie on response

**Session Validation**:
1. Read session_id from cookie
2. Check if exists in SESSIONS dict
3. Check if not expired
4. Return username or None

---

## API Patterns

### Authentication Endpoints

#### POST /api/login
**Request**: Form data with `username` and `password`
**Response**:
- Success: `{"status": "success"}` with session cookie
- Failure: `{"detail": "Invalid credentials"}` (401)

#### POST /api/register
**Request**: Form data with `username` and `password`
**Response**:
- Success: `{"status": "success"}` with session cookie
- Failure: `{"detail": "Username already exists"}` (400)

#### POST /api/logout
**Response**: `{"status": "success"}` with cleared cookie

#### GET /api/user
**Response**: `{"username": "admin"}` or 401 if not authenticated

### Main Application Endpoints

#### POST /predict
**Purpose**: Upload image and get AI detection result

**Request**:
- `multipart/form-data` with `file` field
- Requires session cookie

**Process**:
1. Verify session (401 if invalid)
2. Validate file is image (400 if not)
3. Resize image to 1024px max (optimization)
4. Convert to base64
5. Send to Gemini Vision API with prompt
6. Parse response (extract REAL/FAKE and confidence)
7. Save to history table
8. Return JSON result

**Response**:
```json
{
    "label": "REAL",
    "confidence": 95
}
```

**Error Handling**:
- No API key: 500 with "GEMINI_API_KEY not configured"
- Invalid file: 400 with "Invalid file format"
- API error: 500 with error details

#### GET /api/dashboard-stats
**Purpose**: Get statistics for dashboard page

**Response**:
```json
{
    "total_checks": 156,
    "real_count": 98,
    "fake_count": 58,
    "recent_detections": [
        {
            "id": 156,
            "image_data": "data:image/png;base64,...",
            "result": "REAL",
            "confidence": 95,
            "timestamp": "2025-12-30 07:30:15"
        }
    ]
}
```

#### GET /api/history
**Purpose**: Get all detection history records

**Response**: Array of all history records (chronological order)

#### GET /api/history/{id}
**Purpose**: Get specific detection details

**Response**: Single history record with full details

### Page Routes (Authentication Required)

All page routes check session and redirect to `/login` if not authenticated:
- `GET /` → `static/index.html`
- `GET /dashboard` → `static/dashboard.html`
- `GET /history` → `static/history.html`

**Pattern**:
```python
@app.get("/page")
async def page(session_id: str = Cookie(None)):
    if not verify_session(session_id):
        return RedirectResponse("/login")
    return FileResponse("static/page.html")
```

---

## Frontend Patterns

### Async/Await for API Calls
**Standard Pattern**:
```javascript
async function apiCall() {
    try {
        const response = await fetch('/api/endpoint', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ data: 'value' })
        });

        if (!response.ok) {
            throw new Error('API call failed');
        }

        const data = await response.json();
        // Handle success
    } catch (err) {
        console.error('Error:', err);
        showError(err.message);
    }
}
```

### Form Submission Pattern
```javascript
async function handleSubmit(event) {
    event.preventDefault();
    const formData = new FormData(event.target);

    const response = await fetch('/api/endpoint', {
        method: 'POST',
        body: formData
    });

    // Handle response
}
```

### File Upload Pattern
**Current Implementation** (script.js):
1. User drops file or clicks upload area
2. `FileReader` reads file as data URL
3. Display preview image
4. Convert to `FormData`
5. POST to `/predict`
6. Display results with animation

### Navigation Bar Pattern
**HTML Structure** (copy to all pages):
```html
<nav class="navbar">
    <div class="nav-left">
        <a href="/" class="active">Home</a>
        <a href="/dashboard">Dashboard</a>
        <a href="/history">History</a>
    </div>
    <div class="nav-right">
        <span id="username">Welcome, User</span>
        <button id="logoutBtn">Logout</button>
    </div>
</nav>
```

**JavaScript** (add to each page's JS):
```javascript
async function fetchUser() {
    const response = await fetch('/api/user');
    if (response.ok) {
        const data = await response.json();
        document.getElementById('username').textContent = `Welcome, ${data.username}`;
    }
}

document.getElementById('logoutBtn').addEventListener('click', async () => {
    await fetch('/api/logout', { method: 'POST' });
    window.location.href = '/login';
});

fetchUser();
```

### Error Display Pattern
```javascript
function showError(message) {
    const errorElement = document.getElementById('error');
    errorElement.textContent = message;
    errorElement.style.display = 'block';
}
```

---

## Security Considerations

### Password Security
- **Hashing**: bcrypt with auto-generated salt
- **Storage**: Never store plaintext passwords
- **Validation**: Min 6 characters (frontend + backend)
- **Salt Rounds**: Default bcrypt settings (auto)

### Session Security
- **Token Generation**: `secrets.token_urlsafe(32)` (cryptographically secure)
- **Cookie Settings**: `httpOnly=True`, `samesite='lax'`, `max_age=86400` (24 hours)
- **Expiration**: 24-hour sliding window (not renewed on activity)
- **Storage**: In-memory (cleared on server restart)

### SQL Injection Prevention
**Always use parameterized queries**:
```python
# GOOD
cursor.execute("SELECT * FROM users WHERE username = ?", (username,))

# BAD (vulnerable to SQL injection)
cursor.execute(f"SELECT * FROM users WHERE username = '{username}'")
```

### Input Validation
- **Username**: Min 3 characters, alphanumeric recommended
- **Password**: Min 6 characters
- **File Upload**: Check `file.type.startsWith('image/')` on client
- **File Size**: Not currently enforced (add if needed)

### CORS Configuration
**Current Settings**: Allow all origins (`allow_origins=["*"]`)

**Production Recommendation**: Restrict to specific domains:
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourdomain.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### API Key Protection
- **Storage**: Environment variable (Replit Secrets)
- **Access**: Server-side only (never exposed to client)
- **Validation**: Check on startup, warn if missing

### Known Security Limitations
1. **Session Storage**: In-memory (lost on restart, not scalable)
2. **No Rate Limiting**: Vulnerable to brute force attacks
3. **No CSRF Protection**: Session cookies susceptible to CSRF
4. **No Email Verification**: Users can register without email confirmation
5. **Database Backups**: No automated backups (manual process)

---

## Testing Guidelines

### Current Testing Status
**No automated tests exist**. All testing is manual.

### Manual Testing Checklist

#### Authentication Flow
- [ ] Register new user (valid credentials)
- [ ] Register duplicate username (should fail)
- [ ] Login with valid credentials
- [ ] Login with invalid credentials (should fail)
- [ ] Logout and verify session cleared
- [ ] Access protected page without login (should redirect)

#### Currency Detection
- [ ] Upload valid image (PNG/JPEG)
- [ ] Upload non-image file (should fail)
- [ ] Check REAL currency detection
- [ ] Check FAKE currency detection (all-zero serial number)
- [ ] Verify confidence percentage displayed
- [ ] Check image preview before analysis

#### Dashboard
- [ ] Verify statistics display correctly
- [ ] Check chart renders (real vs fake)
- [ ] Verify recent detections show thumbnails
- [ ] Click "Start New Detection" navigates to home

#### History
- [ ] View all past detections
- [ ] Click "View Details" opens modal
- [ ] Verify full image and explanation shown
- [ ] Check timestamp formatting

#### General
- [ ] Test on desktop browser
- [ ] Test on mobile browser (responsive design)
- [ ] Check navigation between pages
- [ ] Verify logout from all pages works

### Adding Automated Tests (Future)

**Recommended Framework**: pytest + pytest-asyncio

**Example Test Structure**:
```
tests/
├── test_auth.py       # Authentication tests
├── test_prediction.py # AI detection tests
├── test_api.py        # API endpoint tests
└── conftest.py        # Shared fixtures
```

**Sample Test**:
```python
import pytest
from fastapi.testclient import TestClient
from server import app

client = TestClient(app)

def test_login_success():
    response = client.post("/api/login", data={
        "username": "admin",
        "password": "admin123"
    })
    assert response.status_code == 200
    assert response.json()["status"] == "success"
```

---

## Deployment Process

### Replit Deployment

1. **Configure Environment**:
   - Add `GEMINI_API_KEY` to Replit Secrets
   - Verify `.replit` configuration is correct

2. **Deploy**:
   - Click "Deploy" button in Replit
   - Select "Autoscale" deployment
   - Confirm deployment settings

3. **Verify**:
   - Check `/health` endpoint returns success
   - Test login with admin credentials
   - Upload test image to verify AI connection

### Environment Variables
**Required**:
- `GEMINI_API_KEY`: Google Gemini API key from AI Studio

**Optional**:
- None currently defined

### Replit Configuration (.replit)
```toml
run = "python server.py"
entrypoint = "server.py"
modules = ["python-3.11"]

[nix]
channel = "stable-24_05"

[deployment]
run = ["sh", "-c", "python server.py"]
deploymentTarget = "autoscale"

[[ports]]
localPort = 5000
externalPort = 80
```

### Database Considerations
- **SQLite in Production**: Works for single-instance deployment
- **Data Persistence**: Database file persists across Replit deployments
- **Backup**: Manual process (download `users.db` file)
- **Scaling Limitation**: In-memory sessions don't work with autoscale (consider Redis)

### Performance Optimization
- **Image Resizing**: Auto-resize to 1024px before sending to Gemini
- **Model Selection**: Gemini 2.0 Flash (optimized for speed)
- **Prompt Length**: Concise prompts = faster responses
- **Static File Serving**: FastAPI's StaticFiles is efficient

---

## Git Workflow

### Current Branch
**Active Branch**: `claude/claude-md-mjsa1czgi7jd5yzv-FPuDK`

**Important**: All development must happen on this branch.

### Commit Conventions

**Good Commit Messages**:
- "Add user authentication system"
- "Fix confidence percentage calculation"
- "Remove detailed explanations from detection results"
- "Update dashboard to show recent detections"

**Bad Commit Messages**:
- "dfg" (meaningless)
- "changes" (too vague)
- "WIP" (incomplete work)

### Pushing Changes
**Always use**:
```bash
git push -u origin claude/claude-md-mjsa1czgi7jd5yzv-FPuDK
```

**Network Failure Handling**:
- Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- Branch must start with `claude/` and match session ID

### Creating Pull Requests
1. **Commit all changes** with descriptive messages
2. **Push to branch**
3. **Use gh CLI**:
```bash
gh pr create --title "Feature: Description" --body "$(cat <<'EOF'
## Summary
- Bullet point 1
- Bullet point 2

## Test plan
- [x] Manual testing completed
- [ ] Automated tests (if added)
EOF
)"
```

### Recent Commit History
```
37b1915 dfg
f7f84e3 Remove detailed explanations from detection results
cba1c84 Remove explanation from detection results to simplify output
114d431 Assistant checkpoint: Remove explanation from detection results
27604c6 Checkpoint before assistant change: Remove explanation from detection results
```

---

## AI Assistant Guidelines

### Understanding Context
1. **Read Before Modifying**: Always read files completely before editing
2. **Check Existing Patterns**: Match existing code style and conventions
3. **Verify Dependencies**: Ensure required packages are in `pyproject.toml`
4. **Test After Changes**: Run server and manually test modified features

### Making Changes Safely

#### Backend Changes
1. **Read server.py completely** to understand full context
2. **Identify the section** to modify (use line number comments as guide)
3. **Match existing patterns** (SQL queries, error handling, etc.)
4. **Test database queries** with sample data
5. **Verify API responses** match expected format

#### Frontend Changes
1. **Read HTML/CSS/JS files** for the page you're modifying
2. **Preserve existing styling** (purple theme, animations)
3. **Follow async/await pattern** for new API calls
4. **Test in browser** (both desktop and mobile)
5. **Check console for errors**

#### Database Changes
1. **ALWAYS backup users.db first**: `cp users.db users.db.backup`
2. **Write ALTER TABLE carefully** (SQLite has limited ALTER support)
3. **Test with small dataset first**
4. **Verify existing features still work**
5. **Document schema changes** in this file

### Common Pitfalls to Avoid

1. **Don't Lose Production Data**:
   - Never delete `users.db` without backup
   - Don't run destructive SQL without confirmation

2. **Don't Break Authentication**:
   - Session cookie settings are critical
   - Changing session logic affects all users

3. **Don't Expose Secrets**:
   - Never commit `GEMINI_API_KEY` to git
   - Keep API keys in environment variables

4. **Don't Break the AI Prompt**:
   - Changes to prompt affect detection accuracy
   - Test with multiple images after modifying

5. **Don't Add Unnecessary Dependencies**:
   - Keep package list minimal
   - Justify new dependencies

### When to Ask for Clarification

Ask the user if:
- Requirements are ambiguous (e.g., "make it better")
- Multiple approaches are possible (e.g., caching strategy)
- Changes might affect production data
- New dependencies are needed
- Breaking changes are required

### Code Review Checklist

Before completing a task:
- [ ] Code follows existing conventions
- [ ] No secrets or API keys in code
- [ ] SQL queries use parameterized statements
- [ ] Error handling is consistent
- [ ] Frontend matches purple theme
- [ ] Manual testing completed
- [ ] Commit message is descriptive
- [ ] This CLAUDE.md is updated (if structure changed)

### Useful Commands Reference

**Check Server Health**:
```bash
curl http://localhost:5000/health
```

**Query Database**:
```bash
sqlite3 users.db "SELECT COUNT(*) FROM users;"
```

**View Logs**:
```bash
python server.py  # Uvicorn logs to stdout
```

**List Static Files**:
```bash
ls -la static/
```

**Check Dependencies**:
```bash
uv pip list
```

---

## Quick Reference Card

### File Purposes
| File | Purpose |
|------|---------|
| `server.py` | FastAPI backend with all routes |
| `users.db` | SQLite database (users + history) |
| `static/index.html` | Main currency upload page |
| `static/dashboard.html` | Statistics dashboard |
| `static/history.html` | Detection history table |
| `pyproject.toml` | Python dependencies |
| `.replit` | Replit deployment config |

### Key Endpoints
| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/login` | POST | User login |
| `/api/register` | POST | User registration |
| `/predict` | POST | AI currency detection |
| `/api/dashboard-stats` | GET | Dashboard statistics |
| `/api/history` | GET | All detection history |
| `/health` | GET | Server health check |

### Database Tables
| Table | Columns |
|-------|---------|
| `users` | id, username, password_hash, created_at |
| `history` | id, username, image_data, result, confidence, explanation, timestamp |

### Default Credentials
- Username: `admin`
- Password: `admin123`

### Branch Information
- **Active Branch**: `claude/claude-md-mjsa1czgi7jd5yzv-FPuDK`
- **Push Command**: `git push -u origin claude/claude-md-mjsa1czgi7jd5yzv-FPuDK`

### Environment Setup
```bash
export GEMINI_API_KEY="your-key-here"
uv sync
python server.py
```

---

## Changelog

### 2025-12-30 (This Update)
- Created comprehensive CLAUDE.md for AI assistants
- Documented all codebase structures and conventions
- Added development workflows and common tasks
- Included security considerations and deployment process

### Recent Project Changes
- 2025-12-XX: Removed detailed explanations from detection results
- 2025-12-XX: Added Dashboard and History pages with navigation
- 2025-11-XX: Implemented user authentication system
- 2025-11-XX: Migrated to Replit environment
- 2025-11-14: Initial project creation with Gemini Vision integration

---

**Last Updated**: 2025-12-30
**Maintainer**: AI Assistant (Claude)
**Status**: Active Development
