# MetaMech Simulation Studio - Deployment Guide

This guide covers deploying MetaMech Simulation Studio to production.

---

## Prerequisites

- Node.js 18+ installed on server
- PostgreSQL 14+ database
- Domain name configured (e.g., app.metamechsolutions.com)
- SSL certificate (Let's Encrypt recommended)
- Nginx or similar reverse proxy

---

## Step 1: Server Setup

### Create Application User

```bash
sudo useradd -m -s /bin/bash metamech
sudo su - metamech
```

### Install Dependencies

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js 18
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Install Nginx
sudo apt install -y nginx

# Install PM2 (process manager)
sudo npm install -g pm2
```

---

## Step 2: Database Setup

### Create Database and User

```bash
# Switch to postgres user
sudo -u postgres psql

# Create database and user
CREATE DATABASE metamech_production;
CREATE USER metamech_user WITH ENCRYPTED PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE metamech_production TO metamech_user;
\q
```

### Import Schema

```bash
cd /home/metamech
psql -U metamech_user -d metamech_production -f backend/schema.sql
```

---

## Step 3: Application Deployment

### Clone Repository

```bash
cd /home/metamech
git clone <repository-url> metamech-app
cd metamech-app
```

### Backend Setup

```bash
cd backend

# Install dependencies
npm install --production

# Create production .env
cat > .env << EOF
NODE_ENV=production
PORT=3001

DB_HOST=localhost
DB_PORT=5432
DB_NAME=metamech_production
DB_USER=metamech_user
DB_PASSWORD=your_secure_password

JWT_SECRET=$(openssl rand -base64 48)

FRONTEND_URL=https://app.metamechsolutions.com

# Email configuration (optional)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@example.com
EMAIL_PASSWORD=your_app_password
EMAIL_FROM=noreply@metamechsolutions.com

# File upload
MAX_FILE_SIZE=50000000
UPLOAD_DIR=/home/metamech/uploads
EOF

# Build backend
npm run build

# Create uploads directory
mkdir -p /home/metamech/uploads
```

### Frontend Setup

```bash
cd ../frontend

# Install dependencies
npm install

# Build for production
npm run build

# Output will be in frontend/dist/
```

---

## Step 4: Process Management with PM2

### Create PM2 Ecosystem File

```bash
cd /home/metamech/metamech-app

cat > ecosystem.config.js << EOF
module.exports = {
  apps: [{
    name: 'metamech-backend',
    cwd: '/home/metamech/metamech-app/backend',
    script: 'dist/server.js',
    instances: 2,
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3001
    },
    error_file: '/home/metamech/logs/backend-error.log',
    out_file: '/home/metamech/logs/backend-out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    merge_logs: true
  }]
};
EOF

# Create logs directory
mkdir -p /home/metamech/logs

# Start application
pm2 start ecosystem.config.js

# Save PM2 configuration
pm2 save

# Setup PM2 to start on boot
pm2 startup
# Follow the command it outputs
```

---

## Step 5: Nginx Configuration

### Create Nginx Configuration

```bash
sudo nano /etc/nginx/sites-available/metamech
```

**Add this configuration:**

```nginx
# Redirect HTTP to HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name app.metamechsolutions.com;
    return 301 https://$host$request_uri;
}

# HTTPS Server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name app.metamechsolutions.com;

    # SSL Configuration (Let's Encrypt)
    ssl_certificate /etc/letsencrypt/live/app.metamechsolutions.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.metamechsolutions.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Frontend
    location / {
        root /home/metamech/metamech-app/frontend/dist;
        try_files $uri $uri/ /index.html;
        
        # Cache static assets
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }

    # Backend API
    location /api {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        
        # Increase timeouts for video export
        proxy_connect_timeout 300s;
        proxy_send_timeout 300s;
        proxy_read_timeout 300s;
    }

    # Uploads
    location /uploads {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # Client max body size for uploads
    client_max_body_size 50M;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/json application/xml+rss;
}
```

### Enable Site and Restart Nginx

```bash
# Create symbolic link
sudo ln -s /etc/nginx/sites-available/metamech /etc/nginx/sites-enabled/

# Test configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx

# Enable Nginx on boot
sudo systemctl enable nginx
```

---

## Step 6: SSL Certificate with Let's Encrypt

```bash
# Install Certbot
sudo apt install -y certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d app.metamechsolutions.com

# Auto-renewal is configured automatically
# Test renewal
sudo certbot renew --dry-run
```

---

## Step 7: Firewall Configuration

```bash
# Allow SSH, HTTP, HTTPS
sudo ufw allow ssh
sudo ufw allow 'Nginx Full'
sudo ufw enable

# Check status
sudo ufw status
```

---

## Step 8: Monitoring Setup

### PM2 Monitoring

```bash
# Monitor processes
pm2 monit

# View logs
pm2 logs metamech-backend

# Check status
pm2 status
```

### System Monitoring

```bash
# Install monitoring tools
sudo apt install -y htop iotop nethogs

# Check system resources
htop
```

### PostgreSQL Monitoring

```bash
# Connect to database
psql -U metamech_user -d metamech_production

# Check connections
SELECT * FROM pg_stat_activity;

# Check database size
SELECT pg_size_pretty(pg_database_size('metamech_production'));
```

---

## Step 9: Backup Strategy

### Database Backups

```bash
# Create backup script
sudo nano /home/metamech/scripts/backup-db.sh
```

**Add:**

```bash
#!/bin/bash
BACKUP_DIR="/home/metamech/backups"
DATE=$(date +%Y%m%d_%H%M%S)
mkdir -p $BACKUP_DIR

# Backup database
pg_dump -U metamech_user -d metamech_production > "$BACKUP_DIR/metamech_db_$DATE.sql"

# Compress backup
gzip "$BACKUP_DIR/metamech_db_$DATE.sql"

# Keep only last 7 days
find $BACKUP_DIR -name "metamech_db_*.sql.gz" -mtime +7 -delete

echo "Backup completed: metamech_db_$DATE.sql.gz"
```

```bash
# Make executable
chmod +x /home/metamech/scripts/backup-db.sh

# Setup cron for daily backups at 2 AM
crontab -e
# Add: 0 2 * * * /home/metamech/scripts/backup-db.sh
```

### File Backups

```bash
# Backup uploads directory
rsync -avz /home/metamech/uploads/ /backup/uploads/
```

---

## Step 10: Updates and Maintenance

### Update Application

```bash
cd /home/metamech/metamech-app

# Pull latest changes
git pull origin main

# Backend update
cd backend
npm install --production
npm run build
pm2 restart metamech-backend

# Frontend update
cd ../frontend
npm install
npm run build

# Reload Nginx
sudo systemctl reload nginx
```

### Database Migrations

```bash
# Apply new migrations
psql -U metamech_user -d metamech_production -f backend/migrations/001_new_feature.sql
```

---

## Step 11: Health Checks

### Create Health Check Script

```bash
#!/bin/bash
# Check if backend is responding
curl -f http://localhost:3001/api/health || exit 1

# Check if frontend is serving
curl -f https://app.metamechsolutions.com || exit 1

# Check database connection
psql -U metamech_user -d metamech_production -c "SELECT 1" || exit 1

echo "All systems operational"
```

### Setup Monitoring Service

Consider using:
- **UptimeRobot** - External uptime monitoring
- **PM2 Plus** - Application monitoring
- **DataDog** or **New Relic** - Full-stack monitoring

---

## Troubleshooting

### Backend Not Starting

```bash
# Check logs
pm2 logs metamech-backend

# Check if port is in use
sudo lsof -i :3001

# Check environment variables
pm2 env 0
```

### Database Connection Issues

```bash
# Test connection
psql -U metamech_user -d metamech_production -h localhost

# Check PostgreSQL status
sudo systemctl status postgresql

# View PostgreSQL logs
sudo tail -f /var/log/postgresql/postgresql-14-main.log
```

### Nginx Issues

```bash
# Test configuration
sudo nginx -t

# Check error logs
sudo tail -f /var/log/nginx/error.log

# Restart Nginx
sudo systemctl restart nginx
```

### High Memory Usage

```bash
# Check processes
pm2 monit

# Restart backend
pm2 restart metamech-backend

# Clear PM2 logs
pm2 flush
```

---

## Performance Optimization

### PostgreSQL Tuning

```bash
sudo nano /etc/postgresql/14/main/postgresql.conf
```

**Recommended settings for 4GB RAM server:**

```conf
shared_buffers = 1GB
effective_cache_size = 3GB
maintenance_work_mem = 256MB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 5MB
min_wal_size = 1GB
max_wal_size = 4GB
max_worker_processes = 4
max_parallel_workers_per_gather = 2
max_parallel_workers = 4
```

### Nginx Caching

Add to Nginx config:

```nginx
# Cache zone
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api_cache:10m max_size=1g inactive=60m;

# In location /api
proxy_cache api_cache;
proxy_cache_valid 200 5m;
proxy_cache_use_stale error timeout updating;
```

---

## Security Checklist

- [ ] SSL certificate installed and auto-renewing
- [ ] Firewall configured (UFW)
- [ ] Database user has limited permissions
- [ ] JWT secret is strong (48+ characters)
- [ ] Environment variables secured
- [ ] Nginx security headers configured
- [ ] Regular backups configured
- [ ] Fail2ban installed (optional but recommended)
- [ ] Server updates automated
- [ ] Monitoring alerts configured

---

## Production Checklist

- [ ] Application builds successfully
- [ ] Database schema applied
- [ ] PM2 running and auto-starts on reboot
- [ ] Nginx configured and running
- [ ] SSL certificate valid
- [ ] DNS pointing to server
- [ ] Health checks passing
- [ ] Backups running daily
- [ ] Monitoring configured
- [ ] Documentation updated

---

## Support

For deployment assistance:
- Email: devops@metamechsolutions.com
- Internal Wiki: [Deployment Runbook]

---

**MetaMech Simulation Studio** - Production Deployment Complete ✅
