# SKILL - 13: Deployment of Full-Stack Application (Spring Boot + React)

**Date of Session:** __________ / __________ / __________  
**Time of Session:** __________ to __________

---

## 🎯 Objective

Deploy a production-ready full-stack application by:
1. Generating the React production build
2. Packaging the Spring Boot backend as a JAR file
3. Configuring environment variables in the React build
4. Running the backend JAR and verifying APIs
5. Deploying React via Nginx OR Spring Boot's static folder
6. Testing frontend–backend integration in a browser

---

## 📁 Project Structure

```
skill13/
├── backend/                          ← Spring Boot (Java)
│   ├── pom.xml
│   └── src/
│       └── main/
│           ├── java/com/example/demo/
│           │   ├── DemoApplication.java
│           │   ├── controller/ProductController.java
│           │   └── model/Product.java
│           └── resources/
│               └── application.properties
│
├── frontend/                         ← React Application
│   ├── package.json
│   ├── .env.development              ← Dev environment variables
│   ├── .env.production               ← Prod environment variables
│   └── src/
│       ├── App.js
│       ├── App.css
│       ├── index.js
│       └── services/api.js           ← Axios API client
│
├── nginx-config/
│   └── nginx.conf                    ← Nginx reverse proxy config
│
├── deploy.sh                         ← One-click deployment script
└── README.md                         ← This file
```

---

## Prerequisites

| Tool | Version | Check Command |
|------|---------|---------------|
| Java (JDK) | 17+ | `java -version` |
| Maven | 3.8+ | `mvn -version` |
| Node.js | 18+ | `node -v` |
| npm | 9+ | `npm -v` |
| Nginx | Any | `nginx -v` |

---

## TASK 1: Generate the React Production Build

### Step 1.1 — Install Dependencies
```bash
cd frontend
npm install
```

### Step 1.2 — Run in Development Mode (Optional, to test first)
```bash
npm start
# Opens http://localhost:3000
```

### Step 1.3 — Create the Production Build
```bash
npm run build
```

**What happens:**
- React compiles all JSX, CSS, and JS into optimized static files
- Output goes to `frontend/build/` folder
- Files are minified, tree-shaken, and hashed for cache-busting

**Expected output:**
```
Creating an optimized production build...
Compiled successfully.

File sizes after gzip:
  46.6 kB  build/static/js/main.abc123.js
  1.4 kB   build/static/css/main.def456.css

The build folder is ready to be deployed.
```

---

## TASK 2: Package the Spring Boot Backend as a JAR

### Step 2.1 — Navigate to Backend
```bash
cd backend
```

### Step 2.2 — Build the JAR (skip tests for speed)
```bash
mvn clean package -DskipTests
```

### Step 2.3 — Verify the JAR was created
```bash
ls -lh target/*.jar
```

**Expected output:**
```
-rw-r--r-- 1 user user 18M demo-0.0.1-SNAPSHOT.jar
```

### What is inside the JAR?
The Spring Boot Maven plugin creates a **fat JAR** (also called an uber-JAR) that bundles:
- Your compiled Java classes
- All dependency JARs (Spring, Jackson, Tomcat, etc.)
- An embedded Tomcat server
- The `application.properties` config

This means you **do not need a separate Tomcat installation** to run the app.

---

## TASK 3: Configure Environment Variables in React Build

### Method A — Using .env files (Recommended)

React uses `.env` files to inject variables at **build time** (not runtime).

**Rules:**
- All custom variables **must** start with `REACT_APP_`
- `.env.development` → used when you run `npm start`
- `.env.production` → used when you run `npm run build`

**Edit `.env.production`:**
```env
REACT_APP_API_URL=http://YOUR_SERVER_IP:8080/api
REACT_APP_APP_NAME=FullStack Demo
REACT_APP_VERSION=1.0.0
```

Then rebuild:
```bash
npm run build
```

### Method B — Inline at Build Time
```bash
REACT_APP_API_URL=http://192.168.1.10:8080/api npm run build
```

### How variables are used in React code:
```javascript
// src/services/api.js
const BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:8080/api';
```

> ⚠️ **Important:** Environment variables are **baked in at build time**. If you change them, you must rebuild the React app.

---

## TASK 4: Run the Backend JAR and Verify APIs

### Step 4.1 — Run the JAR
```bash
java -jar backend/target/demo-0.0.1-SNAPSHOT.jar
```

Run on a custom port:
```bash
java -jar demo-0.0.1-SNAPSHOT.jar --server.port=8080
```

Run as a background process (Linux):
```bash
nohup java -jar demo-0.0.1-SNAPSHOT.jar > app.log 2>&1 &
echo "Backend PID: $!"
```

### Step 4.2 — Verify APIs Using curl

```bash
# Health check
curl http://localhost:8080/api/health
# Expected: API is running successfully!

# Get all products
curl http://localhost:8080/api/products
# Expected: JSON array of products

# Get product by ID
curl http://localhost:8080/api/products/1
```

### Step 4.3 — Verify Using Browser

Open `http://localhost:8080/api/products` in your browser.

---

## TASK 5: Deploy React Build

### Option A — Deploy with Nginx (Production-Grade)

**Step 5A.1 — Install Nginx (Ubuntu/Debian)**
```bash
sudo apt update
sudo apt install nginx -y
```

**Step 5A.2 — Copy React build to web directory**
```bash
sudo mkdir -p /var/www/fullstack-app
sudo cp -r frontend/build/* /var/www/fullstack-app/
sudo chown -R www-data:www-data /var/www/fullstack-app
```

**Step 5A.3 — Copy and enable Nginx config**
```bash
sudo cp nginx-config/nginx.conf /etc/nginx/sites-available/fullstack-app
sudo ln -s /etc/nginx/sites-available/fullstack-app /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default   # Remove default site
```

**Step 5A.4 — Test and restart Nginx**
```bash
sudo nginx -t          # Must say: syntax is ok
sudo systemctl restart nginx
sudo systemctl enable nginx  # Start on boot
```

**How Nginx serves the app:**
- All regular requests (HTML, CSS, JS) → served from `/var/www/fullstack-app`
- All `/api/*` requests → proxied to `http://localhost:8080`
- Unknown routes → returns `index.html` (React Router support)

---

### Option B — Serve React via Spring Boot Static Folder

Copy the React build into the Spring Boot `resources/static` folder before packaging:

```bash
# Copy React build into backend static folder
cp -r frontend/build/* backend/src/main/resources/static/

# Rebuild the JAR (now it includes the React files!)
cd backend
mvn clean package -DskipTests

# Run — Spring Boot now serves BOTH the API and the frontend
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

Access at: `http://localhost:8080` (frontend) and `http://localhost:8080/api/products` (backend)

> ℹ️ **Option B** is simpler for small apps (single JAR serves everything). **Option A** (Nginx) is recommended for production as it's faster for static files and provides better separation.

---

## TASK 6: Test the Deployed Application

### Browser Testing Checklist

| Test | URL | Expected Result |
|------|-----|----------------|
| Frontend loads | `http://localhost` (Nginx) or `http://localhost:8080` | React app appears |
| Health check | `http://localhost:8080/api/health` | "API is running successfully!" |
| Products API | `http://localhost:8080/api/products` | JSON list of 5 products |
| Frontend fetches data | Open app in browser | Products table populated |
| Page refresh (React Router) | Refresh any page | App reloads correctly |

### Automated Verification
```bash
# Check Nginx is running
sudo systemctl status nginx

# Check backend process
ps aux | grep java

# Check backend logs
tail -f /opt/fullstack-app/app.log

# Test frontend via Nginx
curl -I http://localhost
# Expected: HTTP/1.1 200 OK

# Test API via Nginx proxy
curl http://localhost/api/health
```

---

## 🚨 Common Issues and Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| `CORS error` in browser console | Backend not allowing frontend origin | Add `@CrossOrigin(origins = "*")` on controller |
| Products not loading | Wrong `REACT_APP_API_URL` | Check `.env.production`, rebuild React |
| `404 on page refresh` | Nginx not handling React Router | Add `try_files $uri /index.html` in nginx.conf |
| `Port 8080 already in use` | Another process on port | Run `lsof -i :8080` and kill it |
| Nginx `502 Bad Gateway` | Backend not running | Start JAR: `java -jar app.jar &` |
| JAR build fails | Java version mismatch | Use JDK 17+: `java -version` |

---

## 📊 Architecture Diagram

```
Browser
   │
   ▼
[Nginx :80]
   │
   ├── Static files (/, /static/*) ──► React Build (/var/www/fullstack-app)
   │                                        (HTML, CSS, JS)
   │
   └── API calls (/api/*) ──────────► [Spring Boot :8080]
                                            │
                                            ├── GET /api/health
                                            ├── GET /api/products
                                            └── POST /api/products
```

---

## Summary

| Task | Command |
|------|---------|
| React dev server | `npm start` |
| React production build | `npm run build` |
| Package Spring Boot JAR | `mvn clean package -DskipTests` |
| Run Spring Boot JAR | `java -jar target/demo-0.0.1-SNAPSHOT.jar` |
| Deploy React via Nginx | Copy build/ to `/var/www/` + nginx.conf |
| Test backend API | `curl http://localhost:8080/api/health` |
| One-click deploy | `./deploy.sh` |
