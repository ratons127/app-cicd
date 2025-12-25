<<<<<<< HEAD
# PR1 Blog

Full-stack Node.js blog application using Express, MongoDB (Mongoose), JWT authentication, and EJS views. The API is REST-first and can be consumed by any client.

## Why EJS
EJS keeps the stack simple and beginner-friendly: it is server-rendered, requires no frontend build pipeline, and ships pages from the same Express app while still exposing REST APIs for external clients.

## Features
- JWT authentication (register, login, logout)
- Role-based access (admin, user)
- CRUD for blog posts
- Comments on posts
- Image upload for posts
- Pagination and search
- Input validation and centralized error handling
- Secure configuration with dotenv

## Project Structure
```
src/
  app.js
  server.js
  config/
  controllers/
  middleware/
  models/
  routes/
  services/
  utils/
  views/
  public/
.github/workflows/
```

## Local Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy and edit environment variables:
   ```bash
   cp .env.example .env
   ```
3. Start MongoDB locally.
4. Run the server:
   ```bash
   npm run dev
   ```
5. Open `http://localhost:3000`.

## API Endpoints (REST)
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/posts`
- `GET /api/posts/:id`
- `POST /api/posts` (auth)
- `PUT /api/posts/:id` (auth + owner/admin)
- `DELETE /api/posts/:id` (auth + owner/admin)
- `POST /api/posts/:postId/comments` (auth)
- `DELETE /api/comments/:commentId` (auth + owner/admin)

Query params for `GET /api/posts`:
- `page` (default 1)
- `limit` (default 10)
- `q` (search in title/content)

## Auth Notes
- The API returns a JWT and also sets a `token` cookie.
- For API clients, send `Authorization: Bearer <token>`.
- The demo EJS login/register pages store the token in localStorage.

## Production Deployment (PM2 + Nginx)
1. On the server, clone the repo and install dependencies:
   ```bash
   git clone <repo> /var/www/pr1-blog
   cd /var/www/pr1-blog
   npm ci --production
   ```
2. Create `.env` from `.env.example` and set production values.
3. Start with PM2:
   ```bash
   npx pm2 start ecosystem.config.js --env production
   npx pm2 save
   ```
4. Configure Nginx using `deploy/nginx.conf` and reload Nginx.

## GitHub Actions Deployment
See `.github/workflows/deploy.yml`. It:
- installs dependencies
- runs tests
- runs build script
- deploys to your Linux server via SSH and restarts PM2

### Required GitHub Secrets
In your GitHub repo settings > Secrets and variables > Actions:
- `SSH_HOST`: Server IP or hostname
- `SSH_USER`: SSH username
- `SSH_KEY`: Private SSH key (no passphrase)
- `SSH_PORT`: Optional, default 22
- `DEPLOY_PATH`: Server path (example `/var/www/pr1-blog`)

## Security Practices Included
- Helmet for secure headers
- Rate limiting
- Password hashing (bcrypt)
- JWT with HttpOnly cookies
- Input validation with express-validator

## Tests
```bash
npm test
```

## Environment Variables
See `.env.example`.
=======
# blog-app
blog-app
>>>>>>> e28dbedf0dea176596aa818e66ba47c629bea6db
>>>
>>>


• Here’s a clean, beginner‑friendly deployment guide for Ubuntu with MongoDB configured.

  1) Provision the server

  sudo apt update
  sudo apt install -y git nginx

  2) Install Node.js 20

  curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
  sudo apt install -y nodejs

  3) Install MongoDB
  Option A: MongoDB Community (local DB)

  curl -fsSL https://pgp.mongodb.com/server-7.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server.gpg --dearmor
  echo "deb [signed-by=/usr/share/keyrings/mongodb-server.gpg] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0
  multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
  sudo apt update
  sudo apt install -y mongodb-org
  sudo systemctl enable --now mongod

  Verify:

  mongosh

  4) Create DB user
  In mongosh:

  use admin
  db.createUser({ user: "blogadmin", pwd: "strongpassword", roles: [ { role: "userAdminAnyDatabase", db: "admin" },
  { role: "readWriteAnyDatabase", db: "admin" } ] })

  Enable auth (optional but recommended):

  sudo nano /etc/mongod.conf
  # add or ensure:
  security:
    authorization: enabled

  sudo systemctl restart mongod

  5) Deploy app

  sudo mkdir -p /var/www/pr1-blog
  sudo chown $USER:$USER /var/www/pr1-blog
  git clone <your-repo-url> /var/www/pr1-blog
  cd /var/www/pr1-blog
  cp .env.example .env

  Edit .env:

  PORT=3000
  MONGO_URI=mongodb://blogadmin:strongpassword@127.0.0.1:27017/pr1_blog?authSource=admin
  JWT_SECRET=your_production_secret
  NODE_ENV=production

  Install:

  npm ci --production

  6) Run with PM2

  sudo npm i -g pm2
  pm2 start ecosystem.config.js --env production
  pm2 save
  pm2 startup

  7) Nginx reverse proxy

  sudo nano /etc/nginx/sites-available/pr1-blog

  Paste:

  server {
    listen 80;
    server_name yourdomain.com;

    client_max_body_size 10M;

    location / {
      proxy_pass http://127.0.0.1:3000;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
  }

  Enable and reload:

  sudo ln -s /etc/nginx/sites-available/pr1-blog /etc/nginx/sites-enabled/pr1-blog
  sudo nginx -t
  sudo systemctl reload nginx

  8) (Optional) HTTPS

  sudo apt install -y certbot python3-certbot-nginx
  sudo certbot --nginx -d yourdomain.com

  If you want, I can tailor these steps to your exact Ubuntu version and domain, or configure MongoDB Atlas instead of
  local MongoDB.
