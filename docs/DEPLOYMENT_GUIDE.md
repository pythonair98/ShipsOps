# Ships Management System - Deployment Guide

## Overview

This guide covers the deployment of the Ships Management System to production environments, including server setup, security configurations, and maintenance procedures.

## System Requirements

### Hardware Requirements

**Minimum Production Setup:**
- CPU: 2 cores, 2.4 GHz
- RAM: 4 GB
- Storage: 50 GB SSD
- Network: 100 Mbps

**Recommended Production Setup:**
- CPU: 4 cores, 2.8 GHz
- RAM: 8 GB
- Storage: 100 GB SSD
- Network: 1 Gbps

### Software Requirements

- **Operating System**: Ubuntu 20.04 LTS or CentOS 8
- **Python**: 3.8+
- **Database**: PostgreSQL 12+ or MySQL 8.0+
- **Web Server**: Nginx 1.18+
- **Application Server**: Gunicorn or uWSGI
- **Cache**: Redis 6.0+
- **Process Manager**: Supervisor or systemd

## Pre-Deployment Setup

### 1. Server Preparation

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y python3 python3-pip python3-venv git nginx postgresql postgresql-contrib redis-server supervisor

# Create application user
sudo adduser --system --group --shell /bin/bash ships
sudo mkdir -p /var/www/ships
sudo chown ships:ships /var/www/ships
```

### 2. Database Setup

#### PostgreSQL Configuration

```bash
# Switch to postgres user
sudo -u postgres psql

# Create database and user
CREATE DATABASE ships_management;
CREATE USER ships_user WITH ENCRYPTED PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE ships_management TO ships_user;
ALTER USER ships_user CREATEDB;
\q

# Configure PostgreSQL
sudo nano /etc/postgresql/12/main/pg_hba.conf
# Add line: local   ships_management    ships_user                     md5

sudo systemctl restart postgresql
```

### 3. Redis Configuration

```bash
# Configure Redis
sudo nano /etc/redis/redis.conf

# Set the following:
# maxmemory 256mb
# maxmemory-policy allkeys-lru
# requirepass your_redis_password

sudo systemctl restart redis-server
sudo systemctl enable redis-server
```

## Application Deployment

### 1. Clone and Setup Application

```bash
# Switch to ships user
sudo -u ships -i

# Clone repository
cd /var/www/ships
git clone https://github.com/your-org/ships-management.git .

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
pip install gunicorn psycopg2-binary
```

### 2. Environment Configuration

```bash
# Create environment file
sudo -u ships nano /var/www/ships/.env
```

```env
# .env file content
DEBUG=False
SECRET_KEY=your_very_secure_secret_key_here
ALLOWED_HOSTS=your-domain.com,www.your-domain.com,127.0.0.1

# Database Configuration
DATABASE_ENGINE=django.db.backends.postgresql
DATABASE_NAME=ships_management
DATABASE_USER=ships_user
DATABASE_PASSWORD=your_secure_password
DATABASE_HOST=localhost
DATABASE_PORT=5432

# Redis Configuration
REDIS_URL=redis://:your_redis_password@127.0.0.1:6379/1

# Email Configuration
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.your-email-provider.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@domain.com
EMAIL_HOST_PASSWORD=your_email_password
DEFAULT_FROM_EMAIL=noreply@your-domain.com

# File Storage
MEDIA_ROOT=/var/www/ships/media
STATIC_ROOT=/var/www/ships/staticfiles

# Security Settings
SECURE_SSL_REDIRECT=True
SECURE_HSTS_SECONDS=31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS=True
SECURE_HSTS_PRELOAD=True
SECURE_CONTENT_TYPE_NOSNIFF=True
SECURE_BROWSER_XSS_FILTER=True
SESSION_COOKIE_SECURE=True
CSRF_COOKIE_SECURE=True

# Logging
LOG_LEVEL=INFO
LOG_FILE=/var/log/ships/django.log
```

### 3. Django Configuration Updates

```python
# settings.py additions for production
import os
from decouple import config

# Load environment variables
SECRET_KEY = config('SECRET_KEY')
DEBUG = config('DEBUG', default=False, cast=bool)
ALLOWED_HOSTS = config('ALLOWED_HOSTS', default='').split(',')

# Database configuration
DATABASES = {
    'default': {
        'ENGINE': config('DATABASE_ENGINE'),
        'NAME': config('DATABASE_NAME'),
        'USER': config('DATABASE_USER'),
        'PASSWORD': config('DATABASE_PASSWORD'),
        'HOST': config('DATABASE_HOST', default='localhost'),
        'PORT': config('DATABASE_PORT', default='5432'),
        'OPTIONS': {
            'charset': 'utf8mb4',
        },
    }
}

# Redis configuration
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': config('REDIS_URL'),
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
        }
    }
}

# Session configuration
SESSION_ENGINE = 'django.contrib.sessions.backends.cache'
SESSION_CACHE_ALIAS = 'default'

# Security settings
SECURE_SSL_REDIRECT = config('SECURE_SSL_REDIRECT', default=True, cast=bool)
SECURE_HSTS_SECONDS = config('SECURE_HSTS_SECONDS', default=31536000, cast=int)
SECURE_HSTS_INCLUDE_SUBDOMAINS = config('SECURE_HSTS_INCLUDE_SUBDOMAINS', default=True, cast=bool)
SECURE_HSTS_PRELOAD = config('SECURE_HSTS_PRELOAD', default=True, cast=bool)
SECURE_CONTENT_TYPE_NOSNIFF = config('SECURE_CONTENT_TYPE_NOSNIFF', default=True, cast=bool)
SECURE_BROWSER_XSS_FILTER = config('SECURE_BROWSER_XSS_FILTER', default=True, cast=bool)
SESSION_COOKIE_SECURE = config('SESSION_COOKIE_SECURE', default=True, cast=bool)
CSRF_COOKIE_SECURE = config('CSRF_COOKIE_SECURE', default=True, cast=bool)

# Static and media files
STATIC_URL = '/static/'
STATIC_ROOT = config('STATIC_ROOT', default='/var/www/ships/staticfiles')
MEDIA_URL = '/media/'
MEDIA_ROOT = config('MEDIA_ROOT', default='/var/www/ships/media')

# Logging configuration
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '{levelname} {asctime} {module} {process:d} {thread:d} {message}',
            'style': '{',
        },
        'simple': {
            'format': '{levelname} {message}',
            'style': '{',
        },
    },
    'handlers': {
        'file': {
            'level': config('LOG_LEVEL', default='INFO'),
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': config('LOG_FILE', default='/tmp/django.log'),
            'maxBytes': 1024*1024*15,  # 15MB
            'backupCount': 10,
            'formatter': 'verbose',
        },
        'console': {
            'level': 'DEBUG',
            'class': 'logging.StreamHandler',
            'formatter': 'simple'
        },
    },
    'root': {
        'handlers': ['console', 'file'],
        'level': 'INFO',
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'level': config('LOG_LEVEL', default='INFO'),
            'propagate': False,
        },
        'ShipOps': {
            'handlers': ['file'],
            'level': 'DEBUG',
            'propagate': False,
        },
        'ShipsAuth': {
            'handlers': ['file'],
            'level': 'DEBUG',
            'propagate': False,
        },
    },
}
```

### 4. Database Migration and Static Files

```bash
# Activate virtual environment
source /var/www/ships/venv/bin/activate

# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Collect static files
python manage.py collectstatic --noinput

# Create log directory
sudo mkdir -p /var/log/ships
sudo chown ships:ships /var/log/ships
```

## Web Server Configuration

### 1. Gunicorn Setup

```bash
# Create Gunicorn configuration
sudo -u ships nano /var/www/ships/gunicorn.conf.py
```

```python
# gunicorn.conf.py
import multiprocessing

bind = "127.0.0.1:8000"
workers = multiprocessing.cpu_count() * 2 + 1
worker_class = "gevent"
worker_connections = 1000
max_requests = 1000
max_requests_jitter = 100
timeout = 30
keepalive = 2
preload_app = True
user = "ships"
group = "ships"
tmp_upload_dir = None
errorlog = "/var/log/ships/gunicorn_error.log"
accesslog = "/var/log/ships/gunicorn_access.log"
access_log_format = '%(h)s %(l)s %(u)s %(t)s "%(r)s" %(s)s %(b)s "%(f)s" "%(a)s" %(D)s'
loglevel = "info"
```

### 2. Supervisor Configuration

```bash
# Create supervisor configuration
sudo nano /etc/supervisor/conf.d/ships.conf
```

```ini
[program:ships]
command=/var/www/ships/venv/bin/gunicorn ShipsManagment.wsgi:application -c /var/www/ships/gunicorn.conf.py
directory=/var/www/ships
user=ships
autostart=true
autorestart=true
redirect_stderr=true
stdout_logfile=/var/log/ships/gunicorn_supervisor.log
environment=PATH="/var/www/ships/venv/bin"
```

```bash
# Start and enable supervisor
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start ships
sudo supervisorctl status
```

### 3. Nginx Configuration

```bash
# Create Nginx configuration
sudo nano /etc/nginx/sites-available/ships
```

```nginx
upstream ships_app {
    server 127.0.0.1:8000;
}

server {
    listen 80;
    server_name your-domain.com www.your-domain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com www.your-domain.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self';" always;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/x-javascript application/xml+rss application/javascript application/json;

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

    # Client upload limit
    client_max_body_size 100M;

    # Static files
    location /static/ {
        alias /var/www/ships/staticfiles/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Media files
    location /media/ {
        alias /var/www/ships/media/;
        expires 1y;
        add_header Cache-Control "public";
    }

    # Rate limiting for login
    location /login/ {
        limit_req zone=login burst=3 nodelay;
        proxy_pass http://ships_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # API endpoints
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        proxy_pass http://ships_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Main application
    location / {
        proxy_pass http://ships_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    # Health check endpoint
    location /health/ {
        access_log off;
        proxy_pass http://ships_app;
        proxy_set_header Host $host;
    }
}
```

```bash
# Enable site and restart Nginx
sudo ln -s /etc/nginx/sites-available/ships /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx
```

## SSL Certificate Setup

### Using Let's Encrypt

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Obtain SSL certificate
sudo certbot --nginx -d your-domain.com -d www.your-domain.com

# Test automatic renewal
sudo certbot renew --dry-run

# Set up automatic renewal
sudo crontab -e
# Add line: 0 12 * * * /usr/bin/certbot renew --quiet
```

## Monitoring and Logging

### 1. Log Rotation

```bash
# Create logrotate configuration
sudo nano /etc/logrotate.d/ships
```

```
/var/log/ships/*.log {
    daily
    missingok
    rotate 52
    compress
    delaycompress
    notifempty
    create 0644 ships ships
    postrotate
        supervisorctl restart ships
    endscript
}
```

### 2. System Monitoring Script

```bash
# Create monitoring script
sudo nano /usr/local/bin/ships-monitor.sh
```

```bash
#!/bin/bash

# Ships Management System Monitor
LOGFILE="/var/log/ships/monitor.log"
DATE=$(date '+%Y-%m-%d %H:%M:%S')

echo "[$DATE] Starting system check..." >> $LOGFILE

# Check if application is running
if ! supervisorctl status ships | grep -q RUNNING; then
    echo "[$DATE] ERROR: Ships application is not running" >> $LOGFILE
    supervisorctl restart ships
fi

# Check database connection
if ! sudo -u ships /var/www/ships/venv/bin/python /var/www/ships/manage.py check --database default; then
    echo "[$DATE] ERROR: Database connection failed" >> $LOGFILE
fi

# Check disk space
DISK_USAGE=$(df /var/www/ships | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $DISK_USAGE -gt 80 ]; then
    echo "[$DATE] WARNING: Disk usage is ${DISK_USAGE}%" >> $LOGFILE
fi

# Check memory usage
MEM_USAGE=$(free | awk 'NR==2{printf "%.2f", $3*100/$2}')
if (( $(echo "$MEM_USAGE > 80" | bc -l) )); then
    echo "[$DATE] WARNING: Memory usage is ${MEM_USAGE}%" >> $LOGFILE
fi

echo "[$DATE] System check completed" >> $LOGFILE
```

```bash
# Make script executable
sudo chmod +x /usr/local/bin/ships-monitor.sh

# Add to crontab
sudo crontab -e
# Add line: */5 * * * * /usr/local/bin/ships-monitor.sh
```

### 3. Application Health Check

```python
# Add to Django urls.py
from django.http import JsonResponse
from django.db import connection

def health_check(request):
    """Health check endpoint for monitoring"""
    try:
        # Check database
        with connection.cursor() as cursor:
            cursor.execute("SELECT 1")
            
        # Check cache
        from django.core.cache import cache
        cache.set('health_check', 'ok', 10)
        cache_status = cache.get('health_check')
        
        return JsonResponse({
            'status': 'healthy',
            'database': 'ok',
            'cache': 'ok' if cache_status == 'ok' else 'error',
            'timestamp': timezone.now().isoformat()
        })
    except Exception as e:
        return JsonResponse({
            'status': 'unhealthy',
            'error': str(e),
            'timestamp': timezone.now().isoformat()
        }, status=503)

# Add to urlpatterns
urlpatterns = [
    # ... other patterns
    path('health/', health_check, name='health_check'),
]
```

## Backup Strategy

### 1. Database Backup Script

```bash
# Create backup script
sudo nano /usr/local/bin/ships-backup.sh
```

```bash
#!/bin/bash

# Ships Management System Backup Script
BACKUP_DIR="/var/backups/ships"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="ships_management"
DB_USER="ships_user"

# Create backup directory
mkdir -p $BACKUP_DIR/database
mkdir -p $BACKUP_DIR/media

# Database backup
echo "Starting database backup..."
PGPASSWORD="your_secure_password" pg_dump -h localhost -U $DB_USER $DB_NAME > $BACKUP_DIR/database/ships_db_$DATE.sql

# Compress database backup
gzip $BACKUP_DIR/database/ships_db_$DATE.sql

# Media files backup
echo "Starting media files backup..."
tar -czf $BACKUP_DIR/media/ships_media_$DATE.tar.gz -C /var/www/ships media/

# Application backup (excluding sensitive files)
echo "Starting application backup..."
tar -czf $BACKUP_DIR/ships_app_$DATE.tar.gz -C /var/www/ships \
    --exclude='venv' \
    --exclude='*.pyc' \
    --exclude='__pycache__' \
    --exclude='.env' \
    --exclude='media' \
    --exclude='staticfiles' \
    .

# Remove backups older than 30 days
find $BACKUP_DIR -name "*.sql.gz" -mtime +30 -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete

echo "Backup completed: $DATE"
```

```bash
# Make script executable and schedule
sudo chmod +x /usr/local/bin/ships-backup.sh

# Add to crontab for daily backups at 2 AM
sudo crontab -e
# Add line: 0 2 * * * /usr/local/bin/ships-backup.sh
```

### 2. Backup Restoration

```bash
# Database restoration
sudo -u postgres psql
DROP DATABASE ships_management;
CREATE DATABASE ships_management;
GRANT ALL PRIVILEGES ON DATABASE ships_management TO ships_user;
\q

# Restore from backup
gunzip -c /var/backups/ships/database/ships_db_YYYYMMDD_HHMMSS.sql.gz | sudo -u postgres psql ships_management

# Media files restoration
cd /var/www/ships
sudo tar -xzf /var/backups/ships/media/ships_media_YYYYMMDD_HHMMSS.tar.gz
sudo chown -R ships:ships media/
```

## Performance Optimization

### 1. Database Optimization

```sql
-- PostgreSQL performance tuning
-- Add to postgresql.conf

shared_buffers = 256MB
effective_cache_size = 1GB
maintenance_work_mem = 64MB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 4MB
min_wal_size = 1GB
max_wal_size = 4GB

-- Create indexes for better performance
CREATE INDEX idx_contract_status ON shipops_contract(status);
CREATE INDEX idx_contract_created_at ON shipops_contract(created_at);
CREATE INDEX idx_invoice_status ON shipops_invoice(status);
CREATE INDEX idx_notification_user_read ON shipops_notification(user_id, is_read);
```

### 2. Caching Configuration

```python
# Additional caching settings
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': 'redis://127.0.0.1:6379/1',
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
            'CONNECTION_POOL_KWARGS': {
                'max_connections': 50,
                'retry_on_timeout': True
            }
        }
    }
}

# Cache timeout settings
CACHE_MIDDLEWARE_SECONDS = 300
CACHE_MIDDLEWARE_KEY_PREFIX = 'ships'

# Template caching
TEMPLATES[0]['OPTIONS']['loaders'] = [
    ('django.template.loaders.cached.Loader', [
        'django.template.loaders.filesystem.Loader',
        'django.template.loaders.app_directories.Loader',
    ]),
]
```

## Security Hardening

### 1. Firewall Configuration

```bash
# Configure UFW firewall
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

### 2. Fail2Ban Setup

```bash
# Install and configure Fail2Ban
sudo apt install fail2ban

# Create custom configuration
sudo nano /etc/fail2ban/jail.local
```

```ini
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5

[sshd]
enabled = true

[nginx-http-auth]
enabled = true

[nginx-limit-req]
enabled = true
filter = nginx-limit-req
action = iptables-multiport[name=ReqLimit, port="http,https", protocol=tcp]
logpath = /var/log/nginx/*error.log
findtime = 600
bantime = 7200
maxretry = 10
```

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

## Continuous Deployment

### 1. Deployment Script

```bash
# Create deployment script
sudo nano /usr/local/bin/ships-deploy.sh
```

```bash
#!/bin/bash

# Ships Management System Deployment Script
APP_DIR="/var/www/ships"
BACKUP_DIR="/var/backups/ships/deployments"
DATE=$(date +%Y%m%d_%H%M%S)

echo "Starting deployment: $DATE"

# Create backup of current deployment
mkdir -p $BACKUP_DIR
tar -czf $BACKUP_DIR/pre_deploy_$DATE.tar.gz -C $APP_DIR .

# Switch to ships user and app directory
cd $APP_DIR
sudo -u ships git pull origin main

# Activate virtual environment and install dependencies
sudo -u ships -H bash -c "source venv/bin/activate && pip install -r requirements.txt"

# Run Django management commands
sudo -u ships -H bash -c "source venv/bin/activate && python manage.py migrate"
sudo -u ships -H bash -c "source venv/bin/activate && python manage.py collectstatic --noinput"

# Restart application
sudo supervisorctl restart ships

# Wait for application to start
sleep 10

# Health check
if curl -f http://localhost:8000/health/ > /dev/null 2>&1; then
    echo "Deployment successful: $DATE"
    # Clean up old deployment backups (keep last 5)
    ls -t $BACKUP_DIR/pre_deploy_*.tar.gz | tail -n +6 | xargs -r rm
else
    echo "Deployment failed: $DATE"
    echo "Rolling back..."
    # Rollback to previous version
    cd $APP_DIR
    sudo -u ships git reset --hard HEAD~1
    sudo supervisorctl restart ships
    exit 1
fi
```

### 2. Zero-Downtime Deployment

```bash
# Blue-Green deployment setup
# Create additional gunicorn configuration for blue-green deployment

# Create secondary instance
sudo -u ships nano /var/www/ships/gunicorn-secondary.conf.py
```

```python
# Secondary instance on different port
bind = "127.0.0.1:8001"
# ... other configurations same as primary
```

## Troubleshooting

### Common Issues and Solutions

#### 1. Application Won't Start

```bash
# Check supervisor logs
sudo tail -f /var/log/ships/gunicorn_supervisor.log

# Check gunicorn logs
sudo tail -f /var/log/ships/gunicorn_error.log

# Check Django logs
sudo tail -f /var/log/ships/django.log

# Test configuration
sudo -u ships -H bash -c "cd /var/www/ships && source venv/bin/activate && python manage.py check"
```

#### 2. Database Connection Issues

```bash
# Test database connection
sudo -u ships -H bash -c "cd /var/www/ships && source venv/bin/activate && python manage.py dbshell"

# Check PostgreSQL status
sudo systemctl status postgresql
sudo tail -f /var/log/postgresql/postgresql-12-main.log
```

#### 3. Performance Issues

```bash
# Monitor system resources
htop
iotop
netstat -tulpn

# Check slow queries
sudo tail -f /var/log/postgresql/postgresql-12-main.log | grep "slow query"

# Monitor Redis
redis-cli info
redis-cli monitor
```

#### 4. SSL Certificate Issues

```bash
# Check certificate status
sudo certbot certificates

# Test SSL configuration
openssl s_client -connect your-domain.com:443

# Renew certificate manually
sudo certbot renew --force-renewal
```

## Maintenance Tasks

### Regular Maintenance Checklist

**Daily:**
- [ ] Check application health
- [ ] Monitor disk space
- [ ] Review error logs
- [ ] Verify backups completed

**Weekly:**
- [ ] Update system packages
- [ ] Review performance metrics
- [ ] Clean up old log files
- [ ] Check SSL certificate expiry

**Monthly:**
- [ ] Security updates
- [ ] Database maintenance
- [ ] Review and rotate secrets
- [ ] Performance optimization review

**Quarterly:**
- [ ] Full security audit
- [ ] Disaster recovery testing
- [ ] Update documentation
- [ ] Review monitoring and alerting

This deployment guide provides a comprehensive setup for production deployment of the Ships Management System with security, monitoring, and maintenance considerations.