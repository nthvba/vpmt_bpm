# Deployment Guide

This guide covers production deployment of the VPMT BPM system on internal servers accessible via LAN/VPN.

## Table of Contents

1. [Deployment Overview](#deployment-overview)
2. [Server Requirements](#server-requirements)
3. [Pre-Deployment Checklist](#pre-deployment-checklist)
4. [Server Setup](#server-setup)
5. [Application Deployment](#application-deployment)
6. [Nginx Configuration](#nginx-configuration)
7. [SSL/TLS Setup](#ssltls-setup)
8. [Database Configuration](#database-configuration)
9. [Systemd Service](#systemd-service)
10. [Monitoring and Logging](#monitoring-and-logging)
11. [Backup Strategy](#backup-strategy)
12. [Performance Optimization](#performance-optimization)
13. [Security Hardening](#security-hardening)
14. [Maintenance](#maintenance)

## Deployment Overview

The recommended production architecture:

```
Client (Browser)
    ↓
Nginx (Reverse Proxy + Static Files)
    ↓
Gunicorn (WSGI Server)
    ↓
Django Application
    ↓
PostgreSQL Database
```

**Key Components:**
- **Nginx**: Reverse proxy, SSL termination, static file serving
- **Gunicorn**: Python WSGI HTTP server
- **PostgreSQL**: Primary database
- **Systemd**: Service management

## Server Requirements

### Production Server Specifications

**Minimum:**
- **CPU**: 4 cores (2.5 GHz+)
- **RAM**: 8 GB
- **Disk**: 100 GB SSD
- **OS**: Ubuntu 20.04 LTS or CentOS 8+
- **Network**: 1 Gbps internal network

**Recommended:**
- **CPU**: 8+ cores (3.0 GHz+)
- **RAM**: 16+ GB
- **Disk**: 250+ GB SSD (or separate data volume)
- **OS**: Ubuntu 22.04 LTS
- **Network**: 1 Gbps internal network with dedicated VLAN

### Software Requirements

- **Python**: 3.11+
- **PostgreSQL**: 14+
- **Nginx**: 1.18+
- **Git**: Latest
- **Supervisor or Systemd**: Process management

## Pre-Deployment Checklist

Before deploying to production:

- [ ] All tests pass in development environment
- [ ] Database migrations are tested
- [ ] Backup and restore procedures are tested
- [ ] SSL certificates are obtained
- [ ] Environment variables are configured
- [ ] Static files are collected
- [ ] LDAP connectivity is verified (if applicable)
- [ ] Security audit is completed
- [ ] Performance testing is done
- [ ] Documentation is up to date
- [ ] Rollback plan is prepared

## Server Setup

### 1. Update System

```bash
# Ubuntu/Debian
sudo apt update
sudo apt upgrade -y

# CentOS/RHEL
sudo yum update -y
```

### 2. Install System Dependencies

```bash
# Ubuntu/Debian
sudo apt install -y python3.11 python3.11-venv python3-pip \
    postgresql postgresql-contrib nginx git \
    libpq-dev python3-dev build-essential \
    supervisor

# CentOS/RHEL
sudo yum install -y python311 python311-devel postgresql-server \
    postgresql-contrib nginx git gcc \
    postgresql-devel supervisor
```

### 3. Create Application User

```bash
# Create dedicated user for the application
sudo useradd -m -s /bin/bash vpmt

# Add to necessary groups
sudo usermod -aG www-data vpmt
```

### 4. Setup Application Directory

```bash
# Create application directory
sudo mkdir -p /opt/vpmt_bpm
sudo chown vpmt:vpmt /opt/vpmt_bpm

# Create additional directories
sudo mkdir -p /var/log/vpmt_bpm
sudo chown vpmt:vpmt /var/log/vpmt_bpm

sudo mkdir -p /var/lib/vpmt_bpm/media
sudo chown vpmt:vpmt /var/lib/vpmt_bpm/media
```

## Application Deployment

### 1. Clone Repository

```bash
# Switch to application user
sudo su - vpmt

# Clone repository
cd /opt/vpmt_bpm
git clone <repository-url> .

# Or deploy from release package
# tar -xzf vpmt_bpm-v1.0.0.tar.gz -C /opt/vpmt_bpm
```

### 2. Create Virtual Environment

```bash
cd /opt/vpmt_bpm
python3.11 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
# Upgrade pip
pip install --upgrade pip

# Install production dependencies
pip install -r requirements.txt

# Install Gunicorn
pip install gunicorn

# Install LDAP support (if needed)
pip install python-ldap django-auth-ldap
```

### 4. Configure Environment

```bash
# Create .env file
nano .env
```

Production `.env` configuration:

```ini
# Core Settings
DEBUG=False
SECRET_KEY=<secure-random-secret-key>
ALLOWED_HOSTS=vpmt.company.local,10.0.1.100

# Database
DATABASE_URL=postgresql://vpmt_user:secure_password@localhost:5432/vpmt_bpm_db

# Static and Media Files
STATIC_ROOT=/opt/vpmt_bpm/staticfiles
MEDIA_ROOT=/var/lib/vpmt_bpm/media

# Logging
DJANGO_LOG_LEVEL=INFO

# LDAP
LDAP_ENABLED=True
LDAP_SERVER_URI=ldap://ad.company.local:389
LDAP_BASE_DN=dc=company,dc=local
LDAP_BIND_DN=cn=service_vpmt,ou=service-accounts,dc=company,dc=local
LDAP_BIND_PASSWORD=<ldap-service-password>
LDAP_USER_SEARCH_FILTER=(sAMAccountName=%(user)s)
LDAP_AUTO_CREATE_USERS=True

# Security
SECURE_SSL_REDIRECT=True
SESSION_COOKIE_SECURE=True
CSRF_COOKIE_SECURE=True
SECURE_HSTS_SECONDS=31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS=True
```

**Security Note:** Never commit `.env` to version control. Use secure methods to transfer sensitive configuration.

### 5. Collect Static Files

```bash
python manage.py collectstatic --noinput
```

### 6. Run Migrations

```bash
python manage.py migrate
```

### 7. Create Superuser

```bash
python manage.py createsuperuser
```

### 8. Load Initial Data

```bash
# Load system settings
python manage.py loaddata apps/common_settings/fixtures/initial_settings.json

# Create default permission groups
python manage.py create_default_groups
```

### 9. Test Gunicorn

```bash
# Test Gunicorn with the application
gunicorn --bind 0.0.0.0:8000 config.wsgi:application

# Access http://<server-ip>:8000 from your browser
# Press Ctrl+C to stop
```

## Nginx Configuration

### 1. Create Nginx Configuration

```bash
sudo nano /etc/nginx/sites-available/vpmt_bpm
```

**Configuration:**

```nginx
upstream vpmt_bpm {
    server unix:/opt/vpmt_bpm/gunicorn.sock fail_timeout=0;
}

server {
    listen 80;
    server_name vpmt.company.local 10.0.1.100;

    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name vpmt.company.local 10.0.1.100;

    # SSL Configuration
    ssl_certificate /etc/ssl/certs/vpmt_bpm.crt;
    ssl_certificate_key /etc/ssl/private/vpmt_bpm.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Logging
    access_log /var/log/nginx/vpmt_bpm_access.log;
    error_log /var/log/nginx/vpmt_bpm_error.log;

    # Client upload size
    client_max_body_size 50M;

    # Static files
    location /static/ {
        alias /opt/vpmt_bpm/staticfiles/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Media files
    location /media/ {
        alias /var/lib/vpmt_bpm/media/;
        expires 7d;
        add_header Cache-Control "public";
    }

    # Application
    location / {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_redirect off;
        proxy_pass http://vpmt_bpm;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
}
```

### 2. Enable Site

```bash
# Create symbolic link
sudo ln -s /etc/nginx/sites-available/vpmt_bpm /etc/nginx/sites-enabled/

# Remove default site
sudo rm /etc/nginx/sites-enabled/default

# Test configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

## SSL/TLS Setup

### Option 1: Self-Signed Certificate (Internal Use)

```bash
# Generate self-signed certificate
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/ssl/private/vpmt_bpm.key \
    -out /etc/ssl/certs/vpmt_bpm.crt

# Set permissions
sudo chmod 600 /etc/ssl/private/vpmt_bpm.key
```

### Option 2: Company CA Certificate

If your organization has an internal CA:

```bash
# Copy certificate and key
sudo cp vpmt_bpm.crt /etc/ssl/certs/
sudo cp vpmt_bpm.key /etc/ssl/private/
sudo chmod 600 /etc/ssl/private/vpmt_bpm.key

# Copy CA certificate (if needed)
sudo cp company_ca.crt /etc/ssl/certs/
```

### Option 3: Let's Encrypt (If accessible from internet)

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d vpmt.company.com

# Auto-renewal is configured automatically
```

## Database Configuration

### 1. Optimize PostgreSQL for Production

Edit `/etc/postgresql/14/main/postgresql.conf`:

```ini
# Memory settings (adjust based on server RAM)
shared_buffers = 2GB
effective_cache_size = 6GB
work_mem = 32MB
maintenance_work_mem = 512MB

# Connections
max_connections = 100

# Logging
logging_collector = on
log_directory = 'log'
log_filename = 'postgresql-%Y-%m-%d.log'
log_rotation_age = 1d
log_line_prefix = '%t [%p]: [%l-1] user=%u,db=%d,app=%a,client=%h '

# Performance
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200

# Locale
lc_messages = 'en_US.UTF-8'
lc_monetary = 'en_US.UTF-8'
lc_numeric = 'en_US.UTF-8'
lc_time = 'en_US.UTF-8'

# Time zone
timezone = 'Asia/Ho_Chi_Minh'
```

### 2. Configure Connection Security

Edit `/etc/postgresql/14/main/pg_hba.conf`:

```conf
# Local connections
local   all             postgres                                peer
local   vpmt_bpm_db     vpmt_user                              md5

# IPv4 local connections
host    vpmt_bpm_db     vpmt_user       127.0.0.1/32          md5
host    vpmt_bpm_db     vpmt_user       10.0.1.0/24           md5

# IPv6 local connections
host    vpmt_bpm_db     vpmt_user       ::1/128               md5
```

### 3. Restart PostgreSQL

```bash
sudo systemctl restart postgresql
```

## Systemd Service

### 1. Create Gunicorn Socket

```bash
sudo nano /etc/systemd/system/vpmt_bpm.socket
```

```ini
[Unit]
Description=vpmt_bpm gunicorn socket

[Socket]
ListenStream=/opt/vpmt_bpm/gunicorn.sock

[Install]
WantedBy=sockets.target
```

### 2. Create Gunicorn Service

```bash
sudo nano /etc/systemd/system/vpmt_bpm.service
```

```ini
[Unit]
Description=VPMT BPM Gunicorn Service
Requires=vpmt_bpm.socket
After=network.target postgresql.service

[Service]
Type=notify
User=vpmt
Group=www-data
WorkingDirectory=/opt/vpmt_bpm
Environment="PATH=/opt/vpmt_bpm/venv/bin"
EnvironmentFile=/opt/vpmt_bpm/.env
ExecStart=/opt/vpmt_bpm/venv/bin/gunicorn \
    --workers 4 \
    --worker-class sync \
    --timeout 60 \
    --bind unix:/opt/vpmt_bpm/gunicorn.sock \
    --access-logfile /var/log/vpmt_bpm/gunicorn_access.log \
    --error-logfile /var/log/vpmt_bpm/gunicorn_error.log \
    --log-level info \
    config.wsgi:application
ExecReload=/bin/kill -s HUP $MAINPID
KillMode=mixed
TimeoutStopSec=5
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

### 3. Enable and Start Services

```bash
# Reload systemd
sudo systemctl daemon-reload

# Start socket
sudo systemctl start vpmt_bpm.socket
sudo systemctl enable vpmt_bpm.socket

# Start service
sudo systemctl start vpmt_bpm.service
sudo systemctl enable vpmt_bpm.service

# Check status
sudo systemctl status vpmt_bpm.service
sudo systemctl status vpmt_bpm.socket
```

### 4. Service Management Commands

```bash
# Restart application
sudo systemctl restart vpmt_bpm

# Stop application
sudo systemctl stop vpmt_bpm

# View logs
sudo journalctl -u vpmt_bpm.service -f

# Reload application (graceful restart)
sudo systemctl reload vpmt_bpm
```

## Monitoring and Logging

### 1. Application Logs

```bash
# Django logs
tail -f /opt/vpmt_bpm/logs/django.log
tail -f /opt/vpmt_bpm/logs/django_error.log

# Gunicorn logs
tail -f /var/log/vpmt_bpm/gunicorn_access.log
tail -f /var/log/vpmt_bpm/gunicorn_error.log

# Nginx logs
tail -f /var/log/nginx/vpmt_bpm_access.log
tail -f /var/log/nginx/vpmt_bpm_error.log

# System logs
sudo journalctl -u vpmt_bpm -f
```

### 2. Log Rotation

Create `/etc/logrotate.d/vpmt_bpm`:

```conf
/var/log/vpmt_bpm/*.log {
    daily
    rotate 30
    compress
    delaycompress
    notifempty
    create 0640 vpmt www-data
    sharedscripts
    postrotate
        systemctl reload vpmt_bpm > /dev/null 2>&1 || true
    endscript
}

/opt/vpmt_bpm/logs/*.log {
    daily
    rotate 30
    compress
    delaycompress
    notifempty
    create 0640 vpmt vpmt
    sharedscripts
}
```

### 3. Health Monitoring Script

Create `/opt/vpmt_bpm/scripts/health_check.sh`:

```bash
#!/bin/bash

# Health check script
URL="https://vpmt.company.local/health/"
TIMEOUT=10

response=$(curl -s -o /dev/null -w "%{http_code}" --max-time $TIMEOUT $URL)

if [ $response -eq 200 ]; then
    echo "OK: Application is healthy"
    exit 0
else
    echo "CRITICAL: Application returned HTTP $response"
    exit 2
fi
```

Add to crontab:

```bash
*/5 * * * * /opt/vpmt_bpm/scripts/health_check.sh >> /var/log/vpmt_bpm/health_check.log 2>&1
```

## Backup Strategy

### 1. Database Backup Script

Create `/opt/vpmt_bpm/scripts/backup_db.sh`:

```bash
#!/bin/bash

BACKUP_DIR="/var/backups/vpmt_bpm/db"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
DB_NAME="vpmt_bpm_db"
DB_USER="vpmt_user"
RETENTION_DAYS=30

# Create backup directory
mkdir -p $BACKUP_DIR

# Backup database
pg_dump -h localhost -U $DB_USER $DB_NAME | gzip > $BACKUP_DIR/${DB_NAME}_${TIMESTAMP}.sql.gz

# Remove old backups
find $BACKUP_DIR -name "${DB_NAME}_*.sql.gz" -mtime +$RETENTION_DAYS -delete

echo "Database backup completed: ${DB_NAME}_${TIMESTAMP}.sql.gz"
```

### 2. Media Files Backup

Create `/opt/vpmt_bpm/scripts/backup_media.sh`:

```bash
#!/bin/bash

BACKUP_DIR="/var/backups/vpmt_bpm/media"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
MEDIA_DIR="/var/lib/vpmt_bpm/media"
RETENTION_DAYS=7

# Create backup directory
mkdir -p $BACKUP_DIR

# Backup media files
tar -czf $BACKUP_DIR/media_${TIMESTAMP}.tar.gz -C $MEDIA_DIR .

# Remove old backups
find $BACKUP_DIR -name "media_*.tar.gz" -mtime +$RETENTION_DAYS -delete

echo "Media backup completed: media_${TIMESTAMP}.tar.gz"
```

### 3. Schedule Backups

```bash
# Edit crontab
sudo crontab -e

# Add backup jobs
# Database backup daily at 2 AM
0 2 * * * /opt/vpmt_bpm/scripts/backup_db.sh >> /var/log/vpmt_bpm/backup.log 2>&1

# Media backup weekly on Sunday at 3 AM
0 3 * * 0 /opt/vpmt_bpm/scripts/backup_media.sh >> /var/log/vpmt_bpm/backup.log 2>&1
```

### 4. Restore Procedures

**Database restore:**

```bash
# Stop application
sudo systemctl stop vpmt_bpm

# Restore database
gunzip -c /var/backups/vpmt_bpm/db/vpmt_bpm_db_20240101_020000.sql.gz | \
    psql -h localhost -U vpmt_user vpmt_bpm_db

# Start application
sudo systemctl start vpmt_bpm
```

**Media restore:**

```bash
# Extract media files
sudo tar -xzf /var/backups/vpmt_bpm/media/media_20240101_030000.tar.gz \
    -C /var/lib/vpmt_bpm/media/

# Fix permissions
sudo chown -R vpmt:vpmt /var/lib/vpmt_bpm/media/
```

## Performance Optimization

### 1. Gunicorn Workers

Calculate optimal workers:

```
workers = (2 × CPU cores) + 1
```

For 4 CPU cores: `--workers 9`

### 2. Database Connection Pooling

Install pgbouncer:

```bash
sudo apt install pgbouncer
```

Configure `/etc/pgbouncer/pgbouncer.ini`:

```ini
[databases]
vpmt_bpm_db = host=localhost port=5432 dbname=vpmt_bpm_db

[pgbouncer]
listen_addr = 127.0.0.1
listen_port = 6432
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction
max_client_conn = 100
default_pool_size = 20
```

Update `.env`:

```ini
DATABASE_URL=postgresql://vpmt_user:password@localhost:6432/vpmt_bpm_db
```

### 3. Caching

Install Redis:

```bash
sudo apt install redis-server
```

Update `settings.py`:

```python
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.redis.RedisCache',
        'LOCATION': 'redis://127.0.0.1:6379/1',
    }
}
```

### 4. Static File Compression

Enable gzip in Nginx (already in config above):

```nginx
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 6;
gzip_types text/plain text/css text/xml text/javascript application/json application/javascript application/xml+rss;
```

## Security Hardening

### 1. Firewall Configuration

```bash
# UFW (Ubuntu)
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# Firewalld (CentOS)
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
```

### 2. Fail2ban for SSH Protection

```bash
sudo apt install fail2ban
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

### 3. Regular Updates

```bash
# Create update script
cat > /opt/vpmt_bpm/scripts/update_system.sh << 'EOF'
#!/bin/bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
EOF

chmod +x /opt/vpmt_bpm/scripts/update_system.sh

# Schedule monthly updates
sudo crontab -e
# 0 3 1 * * /opt/vpmt_bpm/scripts/update_system.sh >> /var/log/system_updates.log 2>&1
```

### 4. Audit Django Security Settings

```bash
python manage.py check --deploy
```

## Maintenance

### Application Updates

```bash
# 1. Backup database and media
/opt/vpmt_bpm/scripts/backup_db.sh
/opt/vpmt_bpm/scripts/backup_media.sh

# 2. Switch to application user
sudo su - vpmt
cd /opt/vpmt_bpm
source venv/bin/activate

# 3. Pull updates
git pull origin main

# 4. Install dependencies
pip install -r requirements.txt

# 5. Run migrations
python manage.py migrate

# 6. Collect static files
python manage.py collectstatic --noinput

# 7. Restart application
sudo systemctl restart vpmt_bpm

# 8. Verify
curl -I https://vpmt.company.local
```

### Zero-Downtime Deployment

For production systems requiring zero downtime, use blue-green deployment or rolling updates with load balancer.

## Troubleshooting Production Issues

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for detailed troubleshooting guide.

**Quick checks:**

```bash
# Check service status
sudo systemctl status vpmt_bpm
sudo systemctl status nginx
sudo systemctl status postgresql

# Check logs
sudo journalctl -u vpmt_bpm -n 50
tail -f /opt/vpmt_bpm/logs/django_error.log

# Check ports
sudo netstat -tuln | grep -E ':(80|443|5432|8000)'

# Check disk space
df -h

# Check memory
free -h

# Check processes
ps aux | grep -E '(gunicorn|nginx|postgres)'
```

## Support

For deployment issues:
- Review logs in `/var/log/vpmt_bpm/` and `/opt/vpmt_bpm/logs/`
- Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
- Contact the operations team
- Escalate to the development team if needed
