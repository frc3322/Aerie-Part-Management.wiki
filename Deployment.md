# Deployment Guide

This guide covers deploying the Aerie Part Management System in production environments.

## Table of Contents

- [Deployment Options](#deployment-options)
- [Linux Server Deployment (Automated)](#linux-server-deployment-automated)
- [Cloudflare Tunnel Deployment](#cloudflare-tunnel-deployment)
- [Manual Production Setup](#manual-production-setup)
- [Server Deployment with Systemd](#server-deployment-with-systemd)
- [Docker Deployment](#docker-deployment)
- [Reverse Proxy Setup](#reverse-proxy-setup)
- [SSL/TLS Configuration](#ssltls-configuration)
- [Performance Optimization](#performance-optimization)
- [Monitoring](#monitoring)
- [Backup & Recovery](#backup--recovery)

## Deployment Options

The application supports multiple deployment modes via the `deploy.py` script:

| Mode | Server | Workers | Platform | Best For |
|------|--------|---------|----------|----------|
| `dev` | Development server with Flask built-in server | All | Local development |
| `prod-multi` | Gunicorn with multiple workers | Linux/macOS | Production on Unix systems |
| `prod-waitress` | Waitress server (thread-based) | All | Production on Windows |
| `prod-eventlet` | Gunicorn with eventlet (async) | Linux/macOS | High concurrency on Unix |
| `prod-gevent` | Gunicorn with gevent (async) | Linux/macOS | WebSocket support on Unix |

## Linux Server Deployment (Automated)

**For Linux servers, we provide an automated setup script that handles everything for you.**

### Prerequisites

- Ubuntu 20.04+ or Debian 11+ (recommended)
- Root access
- Internet connection

### Quick Deploy (Recommended)

1. **Clone the repository**:
   ```bash
   cd ~
   git clone https://github.com/frc3322/part-management-system.git Aerie-Part-Management
   cd Aerie-Part-Management
   ```

2. **Run the setup script** (must be run as root):
   ```bash
   sudo bash backend/setup_backend_service.sh
   ```

**What the setup script does:**
- ✅ Installs `uv` package manager if not present
- ✅ Installs Node.js and npm if not present
- ✅ Installs all Python dependencies via uv
- ✅ Installs all frontend dependencies via npm
- ✅ Creates systemd service for automatic startup
- ✅ Enables and starts the service on port 5000

3. **Verify the service is running**:
   ```bash
   sudo systemctl status part-management-backend
   ```

4. **Access your application**:
   Open your browser to `http://your-server-ip:5000`

### Service Management

After setup, manage the service with systemd:

```bash
# Check status
sudo systemctl status part-management-backend

# Stop service
sudo systemctl stop part-management-backend

# Start service
sudo systemctl start part-management-backend

# Restart service
sudo systemctl restart part-management-backend

# View logs
sudo journalctl -u part-management-backend -f
```

### Customizing the Service

The setup script creates a service file at `/etc/systemd/system/part-management-backend.service`.

To customize (e.g., change port, workers):

1. Edit the service file:
   ```bash
   sudo nano /etc/systemd/system/part-management-backend.service
   ```

2. Modify the `ExecStart` line:
   ```ini
   ExecStart=/root/.local/bin/uv run python /root/Aerie-Part-Management/backend/deploy.py prod-multi --port 8000 --workers 8
   ```

3. Reload and restart:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart part-management-backend
   ```

## Manual Production Setup

If you prefer manual setup or are using a different platform:

### System Requirements

**Minimum:**
- 2 CPU cores
- 2 GB RAM
- 10 GB disk space
- Python 3.12
- Node.js 16+

**Recommended:**
- 4+ CPU cores
- 4+ GB RAM
- 20+ GB disk space
- SSD storage
- Linux server (Ubuntu 22.04 or newer)

### Pre-Deployment Checklist

- [ ] Server OS updated and secured
- [ ] Firewall configured (ports 80, 443 open)
- [ ] Python 3.12 installed
- [ ] Node.js 16+ installed
- [ ] uv package manager installed
- [ ] Domain name configured (if using)
- [ ] SSL certificate obtained (if using HTTPS)
- [ ] Database backup strategy planned
- [ ] Monitoring tools set up

### Manual Installation Steps

1. **Prepare the Server**

   ```bash
   # Update system packages (Ubuntu/Debian)
   sudo apt update && sudo apt upgrade -y

   # Install required packages
   sudo apt install -y python3.12 python3.12-venv git nginx

   # Install Node.js 18 LTS
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt install -y nodejs

   # Install uv
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

2. **Clone and Set Up Application**

   ```bash
   # Create application directory
   sudo mkdir -p /opt/part-management
   sudo chown $USER:$USER /opt/part-management
   cd /opt/part-management

   # Clone repository
   git clone https://github.com/frc3322/part-management-system.git .

   # Install dependencies
   cd backend
   uv sync --active
   cd ..
   npm install
   ```

3. **Configure Production Settings**

   **Option 1: Interactive Configuration (Recommended)**

   Use the built-in configuration helper:
   ```bash
   cd /opt/part-management/backend
   uv run python create_config.py
   ```

   This will guide you through setting up all required configuration options including:
   - Secret key (automatically generated)
   - Onshape API credentials
   - Database settings
   - CORS origins for your domain

   **Option 2: Manual Configuration**

   Alternatively, create `backend/config.json` manually:

   ```json
   {
     "SECRET_KEY": "CHANGE-THIS-TO-A-RANDOM-SECRET-KEY",
     "DATABASE_URL": "sqlite:///parts_prod.db",
     "FLASK_ENV": "production",
     "PORT": 8000,
     "CORS_ORIGINS": ["https://yourdomain.com"],
     "BASE_PATH": "",
     "LOG_LEVEL": "INFO",
     "ONSHAPE_ACCESS_KEY": "your-onshape-access-key",
     "ONSHAPE_SECRET_KEY": "your-onshape-secret-key"
   }
   ```

   **IMPORTANT**: Generate a secure secret key:
   ```bash
   python3 -c "import secrets; print(secrets.token_hex(32))"
   ```

4. **Deploy the Application**

   #### Linux/macOS with Gunicorn (Recommended)

   ```bash
   # Multi-worker mode (4 workers)
   uv run backend/deploy.py prod-multi --workers 4 --port 8000
   ```

   #### Windows with Waitress

   ```bash
   # Thread-based server
   uv run backend/deploy.py prod-waitress --port 8000
   ```

   #### High Concurrency with Eventlet

   ```bash
   # Async server with eventlet
   uv run backend/deploy.py prod-eventlet --port 8000
   ```

## Server Deployment with Systemd

### Manual Systemd Service Setup

Create `/etc/systemd/system/part-management.service`:

```ini
[Unit]
Description=Aerie Part Management System
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/opt/part-management/backend
Environment="PATH=/home/www-data/.cargo/bin:/usr/local/bin:/usr/bin:/bin"
ExecStart=/home/www-data/.cargo/bin/uv run gunicorn -w 4 -b 0.0.0.0:8000 run_prod:app
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable part-management
sudo systemctl start part-management
sudo systemctl status part-management
```

### PM2 (Node.js Process Manager)

Alternative process manager:

```bash
# Install PM2
npm install -g pm2

# Create PM2 ecosystem file
cat > ecosystem.config.js << EOF
module.exports = {
  apps: [{
    name: 'part-management',
    cwd: '/opt/part-management/backend',
    script: '/home/$USER/.cargo/bin/uv',
    args: 'run gunicorn -w 4 -b 0.0.0.0:8000 run_prod:app',
    instances: 1,
    autorestart: true,
    watch: false,
    max_memory_restart: '1G',
    env: {
      NODE_ENV: 'production'
    }
  }]
};
EOF

# Start with PM2
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

## Docker Deployment

### Create Dockerfile

Create `Dockerfile` in the project root:

```dockerfile
FROM python:3.12-slim

# Install Node.js
RUN curl -fsSL https://deb.nodesource.com/setup_18.x | bash - && \
    apt-get install -y nodejs && \
    rm -rf /var/lib/apt/lists/*

# Install uv
RUN curl -LsSf https://astral.sh/uv/install.sh | sh

# Set working directory
WORKDIR /app

# Copy project files
COPY . .

# Install dependencies
RUN cd backend && ~/.cargo/bin/uv sync --active && cd ..
RUN npm install

# Build frontend
RUN npm run build

# Expose port
EXPOSE 8000

# Set environment
ENV PATH="/root/.cargo/bin:${PATH}"

# Run application
CMD ["uv", "run", "backend/deploy.py", "prod-waitress", "--port", "8000"]
```

### Create docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./backend/config.json:/app/backend/config.json:ro
      - part-data:/app/backend
    environment:
      - FLASK_ENV=production
    restart: unless-stopped

volumes:
  part-data:
```

### Deploy with Docker

```bash
# Build and run
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

## Reverse Proxy Setup

### Nginx Configuration

Create `/etc/nginx/sites-available/part-management`:

```nginx
upstream part_management {
    server 127.0.0.1:5000;
}

server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;

    # SSL configuration (see SSL/TLS section)
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Max upload size (for STEP files)
    client_max_body_size 100M;

    # Proxy to backend
    location / {
        proxy_pass http://part_management;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (if using eventlet/gevent)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    # Static files caching
    location /assets {
        proxy_pass http://part_management;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/part-management /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Apache Configuration

Create `/etc/apache2/sites-available/part-management.conf`:

```apache
<VirtualHost *:80>
    ServerName yourdomain.com
    Redirect permanent / https://yourdomain.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName yourdomain.com

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/yourdomain.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/yourdomain.com/privkey.pem

    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:5000/
    ProxyPassReverse / http://127.0.0.1:5000/

    # WebSocket support
    RewriteEngine on
    RewriteCond %{HTTP:Upgrade} websocket [NC]
    RewriteRule /(.*) ws://127.0.0.1:5000/$1 [P,L]
</VirtualHost>
```

Enable modules and site:

```bash
sudo a2enmod proxy proxy_http proxy_wstunnel ssl rewrite
sudo a2ensite part-management
sudo systemctl reload apache2
```

## SSL/TLS Configuration

### Let's Encrypt (Free SSL)

```bash
# Install Certbot
sudo apt install -y certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com

# Auto-renewal (already set up by certbot)
sudo certbot renew --dry-run
```

### Manual SSL Certificate

If you have your own certificate:

```bash
# Copy certificates
sudo mkdir -p /etc/ssl/part-management
sudo cp your-cert.pem /etc/ssl/part-management/
sudo cp your-key.pem /etc/ssl/part-management/
sudo chmod 600 /etc/ssl/part-management/your-key.pem
```

Update Nginx config to use your certificates.

## Performance Optimization

### Application Optimization

1. **Use Production Mode**: Always use `prod-*` deployment modes
2. **Enable Compression**: Nginx/Apache gzip compression
3. **Static File Caching**: Set long cache headers for assets
4. **Database Optimization**: Use PostgreSQL for multi-user scenarios
5. **CDN**: Use a CDN for static assets (optional)

### Nginx Caching

Add to Nginx config:

```nginx
# Cache configuration
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=part_cache:10m max_size=1g inactive=60m;

location /api {
    # Cache GET requests for 5 minutes
    proxy_cache part_cache;
    proxy_cache_valid 200 5m;
    proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;

    proxy_pass http://part_management;
}
```

### Worker Configuration

**Gunicorn workers** = (2 × CPU cores) + 1

For a 4-core server:
```bash
uv run backend/deploy.py prod-multi --workers 9 --port 8000
```

## Monitoring

### Application Logs

```bash
# Systemd service logs
sudo journalctl -u part-management-backend -f

# Application logs
tail -f backend/logs/app.log
```

### System Monitoring

```bash
# Install monitoring tools
sudo apt install -y htop iotop

# Monitor resources
htop

# Monitor disk I/O
sudo iotop
```

### Uptime Monitoring

Consider using:
- **UptimeRobot** (free)
- **Pingdom**
- **StatusCake**

### Application Performance Monitoring (APM)

Consider integrating:
- **New Relic**
- **Datadog**
- **Sentry** (for error tracking)

## Backup & Recovery

### Database Backup

**SQLite:**
```bash
#!/bin/bash
# backup-db.sh
BACKUP_DIR="/opt/backups/part-management"
mkdir -p $BACKUP_DIR
cp /opt/part-management/backend/parts_prod.db \
   $BACKUP_DIR/parts_$(date +%Y%m%d_%H%M%S).db

# Keep only last 30 days
find $BACKUP_DIR -name "parts_*.db" -mtime +30 -delete
```

**PostgreSQL:**
```bash
#!/bin/bash
# backup-postgres.sh
BACKUP_DIR="/opt/backups/part-management"
mkdir -p $BACKUP_DIR
pg_dump -U username parts_management | gzip > \
  $BACKUP_DIR/parts_$(date +%Y%m%d_%H%M%S).sql.gz

# Keep only last 30 days
find $BACKUP_DIR -name "parts_*.sql.gz" -mtime +30 -delete
```

### Automated Backups

Add to crontab:
```bash
# Edit crontab
crontab -e

# Add daily backup at 2 AM
0 2 * * * /opt/scripts/backup-db.sh
```

### File Backups

Backup uploaded files and configurations:
```bash
#!/bin/bash
tar -czf /opt/backups/part-management-files_$(date +%Y%m%d).tar.gz \
  /opt/part-management/backend/uploads \
  /opt/part-management/backend/config.json
```

## Troubleshooting

### Application Won't Start

1. Check logs: `sudo journalctl -u part-management-backend -n 50`
2. Verify config.json is valid JSON
3. Check port availability: `sudo netstat -tulpn | grep 5000`
4. Verify Python version: `python3 --version`

### High Memory Usage

1. Reduce number of workers
2. Check for memory leaks in logs
3. Restart service periodically: `sudo systemctl restart part-management-backend`

### Slow Performance

1. Check database size and optimize
2. Increase worker count
3. Enable caching in Nginx/Apache
4. Monitor with APM tools

### SSL Certificate Issues

1. Verify certificate files exist and are readable
2. Check certificate expiration: `sudo certbot certificates`
3. Renew if needed: `sudo certbot renew`

## Security Best Practices

1. **Change default SECRET_KEY**
2. **Use HTTPS only in production**
3. **Keep system and dependencies updated**
4. **Configure firewall** (UFW, firewalld)
5. **Use strong API keys**
6. **Regular backups**
7. **Monitor logs for suspicious activity**
8. **Limit file upload sizes**
9. **Keep Onshape API keys secure**
10. **Use environment variables for secrets**

## Scaling

### Horizontal Scaling

For multiple servers:
1. Use PostgreSQL instead of SQLite
2. Set up shared file storage (NFS, S3)
3. Use load balancer (HAProxy, Nginx)
4. Session storage in Redis

### Vertical Scaling

For single server:
1. Increase worker count
2. Upgrade server resources
3. Optimize database queries
4. Enable caching

---

For more information, see:
- [Configuration Guide](Configuration)
- [Security Best Practices](Security)
- [Backup & Recovery](Backup-Recovery)
