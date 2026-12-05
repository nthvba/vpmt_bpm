# Troubleshooting Guide

This guide helps diagnose and resolve common issues with the VPMT BPM system.

## Table of Contents

1. [General Troubleshooting](#general-troubleshooting)
2. [Installation Issues](#installation-issues)
3. [Database Issues](#database-issues)
4. [LDAP Authentication Issues](#ldap-authentication-issues)
5. [Application Errors](#application-errors)
6. [Performance Issues](#performance-issues)
7. [Static Files Issues](#static-files-issues)
8. [Docker Issues](#docker-issues)
9. [Deployment Issues](#deployment-issues)
10. [Logging and Debugging](#logging-and-debugging)

## General Troubleshooting

### Quick Diagnostic Commands

```bash
# Check service status
sudo systemctl status vpmt_bpm
sudo systemctl status postgresql
sudo systemctl status nginx

# Check application logs
tail -f logs/django.log
tail -f logs/django_error.log

# Check system logs
sudo journalctl -u vpmt_bpm -n 50 --no-pager

# Test database connection
python manage.py dbshell

# Run Django checks
python manage.py check
python manage.py check --deploy

# Test application
curl -I http://localhost:8000
```

### Basic Troubleshooting Steps

1. **Check logs** - Always start by checking logs
2. **Verify configuration** - Ensure `.env` is properly configured
3. **Check services** - Verify all required services are running
4. **Test connectivity** - Check database, LDAP, network connectivity
5. **Review recent changes** - What changed before the issue started?

## Installation Issues

### Issue: pip install fails with compilation errors

**Symptoms:**
```
error: Microsoft Visual C++ 14.0 or greater is required
```

**Solution (Windows):**
1. Install [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
2. Select "Desktop development with C++"
3. Restart terminal
4. Retry: `pip install -r requirements.txt`

**Solution (Linux):**
```bash
# Ubuntu/Debian
sudo apt install build-essential python3-dev libpq-dev

# CentOS/RHEL
sudo yum install gcc python3-devel postgresql-devel

# Retry installation
pip install -r requirements.txt
```

### Issue: python-ldap installation fails

**Symptoms:**
```
error: command 'gcc' failed with exit status 1
```

**Solution (Windows):**
```bash
# Skip LDAP for development
pip install -r requirements.txt --ignore-requires-python

# Or use pre-built wheel
pip install python-ldap --only-binary :all:
```

**Solution (Linux):**
```bash
# Install LDAP development files
sudo apt install libldap2-dev libsasl2-dev

# Retry
pip install python-ldap
```

### Issue: Virtual environment activation fails

**Symptoms (Windows):**
```
venv\Scripts\activate : File cannot be loaded because running scripts is disabled
```

**Solution:**
```powershell
# Run as Administrator
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Then activate
venv\Scripts\activate
```

**Symptoms (Linux/Mac):**
```
bash: venv/bin/activate: Permission denied
```

**Solution:**
```bash
chmod +x venv/bin/activate
source venv/bin/activate
```

### Issue: Module not found after installation

**Symptoms:**
```
ModuleNotFoundError: No module named 'django'
```

**Solution:**
```bash
# Verify virtual environment is activated
which python  # Should show venv path

# If not activated
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate      # Windows

# Reinstall dependencies
pip install -r requirements.txt

# Verify installation
pip list | grep Django
```

## Database Issues

### Issue: Cannot connect to PostgreSQL

**Symptoms:**
```
django.db.utils.OperationalError: could not connect to server: Connection refused
```

**Diagnostic Steps:**
```bash
# Check if PostgreSQL is running
sudo systemctl status postgresql

# Check if PostgreSQL is listening
sudo netstat -tuln | grep 5432

# Try direct connection
psql -h localhost -U vpmt_user -d vpmt_bpm_db
```

**Solution 1: PostgreSQL not running**
```bash
# Start PostgreSQL
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**Solution 2: Wrong connection parameters**
```bash
# Check .env file
cat .env | grep DATABASE_URL

# Format should be:
DATABASE_URL=postgresql://user:password@host:port/database

# Test connection
psql -h localhost -U vpmt_user -d vpmt_bpm_db
```

**Solution 3: Authentication failed**

Edit `pg_hba.conf`:
```bash
sudo nano /etc/postgresql/14/main/pg_hba.conf
```

Add or modify:
```conf
# TYPE  DATABASE        USER            ADDRESS                 METHOD
host    vpmt_bpm_db     vpmt_user       127.0.0.1/32            md5
```

Restart PostgreSQL:
```bash
sudo systemctl restart postgresql
```

### Issue: Database encoding errors

**Symptoms:**
```
UnicodeDecodeError: 'utf-8' codec can't decode byte
```

**Solution:**
```sql
-- Check database encoding
SELECT datname, pg_encoding_to_char(encoding) FROM pg_database;

-- If not UTF8, recreate database with correct encoding
DROP DATABASE vpmt_bpm_db;
CREATE DATABASE vpmt_bpm_db 
    WITH ENCODING 'UTF8' 
    LC_COLLATE='en_US.UTF-8' 
    LC_CTYPE='en_US.UTF-8' 
    TEMPLATE=template0;
```

### Issue: Migration conflicts

**Symptoms:**
```
django.db.migrations.exceptions.InconsistentMigrationHistory
```

**Solution:**
```bash
# Check migration status
python manage.py showmigrations

# If testing/development, reset database
python manage.py migrate --fake app_name zero
python manage.py migrate app_name

# If production, contact database administrator
# Never use --fake in production without understanding impact
```

### Issue: Database connection pool exhausted

**Symptoms:**
```
django.db.utils.OperationalError: FATAL: sorry, too many clients already
```

**Solution:**

Edit PostgreSQL configuration:
```bash
sudo nano /etc/postgresql/14/main/postgresql.conf
```

```ini
max_connections = 100  # Increase if needed
```

Or use connection pooling with pgbouncer (see DEPLOYMENT.md).

### Issue: Slow database queries

**Diagnostic:**
```bash
# Enable query logging
nano .env
```

```ini
DJANGO_LOG_LEVEL=DEBUG
```

```bash
# Check slow queries in logs
tail -f logs/django.log | grep "SELECT"
```

**Solution:**
```sql
-- Check missing indexes
SELECT schemaname, tablename, indexname 
FROM pg_indexes 
WHERE schemaname = 'public';

-- Analyze slow queries
EXPLAIN ANALYZE SELECT * FROM ...;
```

## LDAP Authentication Issues

### Issue: LDAP authentication fails

**Symptoms:**
```
Cannot connect to LDAP server
```

**Diagnostic Steps:**
```bash
# Test LDAP connectivity
telnet ad.company.local 389

# Test LDAP search (Linux)
ldapsearch -H ldap://ad.company.local:389 \
    -D "cn=service,dc=company,dc=local" \
    -W -b "dc=company,dc=local" \
    "(sAMAccountName=testuser)"
```

**Solution 1: LDAP server unreachable**
```bash
# Check network connectivity
ping ad.company.local

# Check firewall
sudo ufw status

# Verify LDAP_SERVER_URI in .env
cat .env | grep LDAP_SERVER_URI
```

**Solution 2: Invalid credentials**
```ini
# Verify LDAP bind credentials in .env
LDAP_BIND_DN=cn=service_account,ou=ServiceAccounts,dc=company,dc=local
LDAP_BIND_PASSWORD=correct_password
```

**Solution 3: Invalid user search filter**
```ini
# For Active Directory
LDAP_USER_SEARCH_FILTER=(sAMAccountName=%(user)s)

# For OpenLDAP
LDAP_USER_SEARCH_FILTER=(uid=%(user)s)

# Test with Django shell
python manage.py shell
>>> from apps.accounts.ldap.backend import LDAPBackend
>>> backend = LDAPBackend()
>>> user = backend.authenticate(None, username='testuser', password='testpass')
>>> print(user)
```

### Issue: LDAP timeout

**Symptoms:**
```
ldap.TIMEOUT: {'desc': 'Timeout', 'info': 'Search timed out'}
```

**Solution:**
```ini
# Increase timeout in .env
LDAP_TIMEOUT_SECONDS=30
```

### Issue: SSL certificate verification fails

**Symptoms:**
```
ldap.SERVER_DOWN: {'desc': 'Can\'t contact LDAP server', 'info': 'TLS handshake failed'}
```

**Solution:**
```ini
# Option 1: Disable verification (not recommended for production)
LDAP_TLS_VERIFY=False

# Option 2: Provide CA certificate
LDAP_CA_CERT_FILE=/etc/ssl/certs/company_ca.crt
LDAP_TLS_VERIFY=True
```

### Issue: User not auto-created from LDAP

**Symptoms:**
- LDAP authentication succeeds
- User not created in Django

**Solution:**
```ini
# Enable auto-creation in .env
LDAP_AUTO_CREATE_USERS=True
```

Check logs:
```bash
tail -f logs/django.log | grep -i ldap
```

## Application Errors

### Issue: 500 Internal Server Error

**Diagnostic:**
```bash
# Check error logs
tail -f logs/django_error.log

# Check application logs
tail -f logs/django.log

# Check system logs
sudo journalctl -u vpmt_bpm -n 50
```

**Common Causes:**

1. **Missing environment variable**
```bash
# Check .env file exists and is readable
ls -la .env

# Verify required variables
cat .env | grep -E "(SECRET_KEY|DATABASE_URL)"
```

2. **Database connectivity issue**
```bash
python manage.py dbshell
```

3. **Missing migrations**
```bash
python manage.py migrate
```

4. **Permission issues**
```bash
# Check file permissions
ls -la logs/
ls -la media/

# Fix permissions
chmod 755 logs/
chmod 755 media/
```

### Issue: 404 Not Found for static files

**Symptoms:**
- CSS/JS not loading
- Images missing
- Bootstrap styles not applied

**Solution:**
```bash
# Collect static files
python manage.py collectstatic --noinput

# Verify static files directory
ls -la staticfiles/

# Check STATIC_ROOT in .env
cat .env | grep STATIC_ROOT

# Check Nginx configuration (production)
sudo nginx -t
```

### Issue: CSRF verification failed

**Symptoms:**
```
CSRF verification failed. Request aborted.
```

**Solution:**

1. **Clear browser cookies**
2. **Check CSRF settings in .env**
```ini
# Development
CSRF_COOKIE_SECURE=False

# Production with HTTPS
CSRF_COOKIE_SECURE=True
```

3. **Verify ALLOWED_HOSTS**
```ini
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
```

4. **Check form has CSRF token**
```html
<form method="post">
    {% csrf_token %}
    <!-- form fields -->
</form>
```

### Issue: Permission denied errors

**Symptoms:**
```
PermissionError: [Errno 13] Permission denied: '/path/to/file'
```

**Solution:**
```bash
# Check file ownership
ls -la logs/
ls -la media/

# Fix ownership (replace 'vpmt' with your user)
sudo chown -R vpmt:vpmt logs/
sudo chown -R vpmt:vpmt media/

# Fix permissions
chmod 755 logs/
chmod 755 media/
```

### Issue: Template does not exist

**Symptoms:**
```
django.template.exceptions.TemplateDoesNotExist: app_name/template.html
```

**Solution:**
```bash
# Check template exists
find . -name "template.html"

# Check TEMPLATES configuration in settings.py
python manage.py shell
>>> from django.conf import settings
>>> print(settings.TEMPLATES)

# Verify APP_DIRS is True
# Verify app is in INSTALLED_APPS
```

## Performance Issues

### Issue: Slow page load times

**Diagnostic:**
```bash
# Enable DEBUG logging
nano .env
DJANGO_LOG_LEVEL=DEBUG

# Monitor queries
tail -f logs/django.log | grep "SELECT"

# Check database performance
psql -U vpmt_user -d vpmt_bpm_db
SELECT * FROM pg_stat_activity WHERE state = 'active';
```

**Solutions:**

1. **Add database indexes**
```bash
# Check for missing indexes
python manage.py migrate --plan
```

2. **Enable query caching**
```python
# Install redis
pip install django-redis

# Configure in settings.py (see CONFIGURATION.md)
```

3. **Optimize queries**
```python
# Use select_related for foreign keys
queryset = Model.objects.select_related('foreign_key')

# Use prefetch_related for many-to-many
queryset = Model.objects.prefetch_related('many_to_many')

# Use only() to fetch specific fields
queryset = Model.objects.only('field1', 'field2')
```

4. **Enable gzip compression in Nginx**
(See DEPLOYMENT.md)

### Issue: High memory usage

**Diagnostic:**
```bash
# Check memory usage
free -h

# Check process memory
ps aux | grep gunicorn | awk '{print $6}'

# Check Django memory
python manage.py shell
>>> import sys
>>> sys.getsizeof(object)
```

**Solution:**
```bash
# Adjust Gunicorn workers
# In systemd service file:
# --workers = (2 × CPU cores) + 1

# Monitor and restart if needed
sudo systemctl restart vpmt_bpm
```

### Issue: Database connection leaks

**Symptoms:**
- "Too many clients" errors
- Increasing number of database connections

**Solution:**
```python
# Close connections properly
from django.db import connection
connection.close()

# Or use connection pooling with pgbouncer
```

## Static Files Issues

### Issue: Static files not loading in production

**Symptoms:**
- Bootstrap CSS not applied
- Images not displaying
- JavaScript not working

**Diagnostic:**
```bash
# Check static files collected
ls -la staticfiles/

# Check Nginx configuration
sudo nginx -t
cat /etc/nginx/sites-enabled/vpmt_bpm | grep static

# Check permissions
ls -la staticfiles/
```

**Solution:**
```bash
# Collect static files
python manage.py collectstatic --noinput --clear

# Verify STATIC_ROOT
python manage.py shell
>>> from django.conf import settings
>>> print(settings.STATIC_ROOT)

# Check Nginx serves static files
curl -I https://yourdomain.com/static/css/bootstrap.min.css

# Fix permissions
sudo chown -R vpmt:www-data staticfiles/
chmod -R 755 staticfiles/
```

### Issue: Static files modified but not updating

**Solution:**
```bash
# Clear cached static files
python manage.py collectstatic --noinput --clear

# Clear browser cache
# Chrome: Ctrl+Shift+R
# Firefox: Ctrl+F5

# Version static files in production
# Add version to STATIC_URL or use django-compressor
```

## Docker Issues

### Issue: Docker container won't start

**Diagnostic:**
```bash
# Check container logs
docker-compose logs web

# Check container status
docker-compose ps

# Check system resources
docker system df
```

**Solution:**
```bash
# Rebuild containers
docker-compose down
docker-compose build --no-cache
docker-compose up -d

# Check resource limits
docker system prune -a
```

### Issue: Database container not ready

**Symptoms:**
```
django.db.utils.OperationalError: could not connect to server
```

**Solution:**

Add healthcheck and depends_on in `docker-compose.yml`:
```yaml
services:
  db:
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U vpmt_user"]
      interval: 5s
      timeout: 5s
      retries: 5
  
  web:
    depends_on:
      db:
        condition: service_healthy
```

### Issue: Permission denied in Docker volumes

**Solution:**
```bash
# Fix volume permissions
docker-compose exec web chown -R vpmt:vpmt /app/logs
docker-compose exec web chmod -R 755 /app/logs
```

### Issue: Docker build fails

**Diagnostic:**
```bash
# Build with verbose output
docker-compose build --no-cache --progress=plain
```

**Common Solutions:**
1. Clear Docker cache: `docker system prune -a`
2. Check Dockerfile syntax
3. Verify base image is accessible
4. Check network connectivity

## Deployment Issues

### Issue: Gunicorn won't start

**Diagnostic:**
```bash
# Check service status
sudo systemctl status vpmt_bpm

# Check logs
sudo journalctl -u vpmt_bpm -n 50

# Test Gunicorn manually
source venv/bin/activate
gunicorn --bind 0.0.0.0:8000 config.wsgi:application
```

**Common Causes:**

1. **Python path issues**
```bash
# Check virtual environment path in service file
sudo nano /etc/systemd/system/vpmt_bpm.service
# Environment="PATH=/opt/vpmt_bpm/venv/bin"
```

2. **Working directory incorrect**
```bash
# Check WorkingDirectory in service file
# WorkingDirectory=/opt/vpmt_bpm
```

3. **Socket permission issues**
```bash
# Check socket permissions
ls -la /opt/vpmt_bpm/gunicorn.sock

# Fix permissions
sudo chown vpmt:www-data /opt/vpmt_bpm/gunicorn.sock
```

### Issue: Nginx shows 502 Bad Gateway

**Diagnostic:**
```bash
# Check Nginx error log
sudo tail -f /var/log/nginx/vpmt_bpm_error.log

# Check Gunicorn is running
sudo systemctl status vpmt_bpm

# Check socket exists
ls -la /opt/vpmt_bpm/gunicorn.sock
```

**Solution:**
```bash
# Restart services
sudo systemctl restart vpmt_bpm
sudo systemctl restart nginx

# Check Nginx configuration
sudo nginx -t

# Verify upstream configuration
sudo cat /etc/nginx/sites-enabled/vpmt_bpm | grep upstream
```

### Issue: SSL certificate errors

**Symptoms:**
```
NET::ERR_CERT_AUTHORITY_INVALID
```

**Solution:**

1. **For self-signed certificates:**
   - Add certificate to browser trusted certificates
   - Or use proper CA-signed certificate

2. **For Let's Encrypt:**
```bash
# Renew certificate
sudo certbot renew

# Restart Nginx
sudo systemctl restart nginx
```

3. **Check certificate files:**
```bash
# Verify files exist and are readable
sudo ls -la /etc/ssl/certs/vpmt_bpm.crt
sudo ls -la /etc/ssl/private/vpmt_bpm.key

# Check certificate validity
openssl x509 -in /etc/ssl/certs/vpmt_bpm.crt -noout -dates
```

## Logging and Debugging

### Enable Debug Mode

**Development:**
```ini
# .env
DEBUG=True
DJANGO_LOG_LEVEL=DEBUG
```

**Warning:** Never enable DEBUG in production!

### View Real-time Logs

```bash
# Application logs
tail -f logs/django.log
tail -f logs/django_error.log

# Gunicorn logs (production)
tail -f /var/log/vpmt_bpm/gunicorn_error.log

# Nginx logs (production)
sudo tail -f /var/log/nginx/vpmt_bpm_error.log

# System logs
sudo journalctl -u vpmt_bpm -f

# Docker logs
docker-compose logs -f web
```

### Django Shell Debugging

```bash
python manage.py shell

# Test database connection
>>> from django.db import connection
>>> connection.ensure_connection()
>>> print("Connected!")

# Test LDAP
>>> from apps.accounts.ldap.backend import LDAPBackend
>>> backend = LDAPBackend()
>>> user = backend.authenticate(None, username='test', password='pass')

# Test settings
>>> from django.conf import settings
>>> print(settings.DEBUG)
>>> print(settings.DATABASES)

# Test model
>>> from apps.accounts.models import User
>>> User.objects.all()
```

### SQL Query Debugging

```python
# In Django shell or view
from django.db import connection
from django.db import reset_queries

# Enable query logging
from django.conf import settings
settings.DEBUG = True

# Your code here
queryset = Model.objects.filter(...)

# Print queries
from django.db import connection
for query in connection.queries:
    print(query['sql'])
```

### Performance Profiling

```bash
# Install django-debug-toolbar
pip install django-debug-toolbar

# Add to INSTALLED_APPS and middleware
# See Django Debug Toolbar documentation
```

## Common Error Messages

### "No such table"

**Solution:**
```bash
python manage.py migrate
```

### "The SECRET_KEY setting must not be empty"

**Solution:**
```bash
# Check .env file
cat .env | grep SECRET_KEY

# Generate new key if needed
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"

# Add to .env
echo "SECRET_KEY=generated-key-here" >> .env
```

### "ALLOWED_HOSTS must not be empty"

**Solution:**
```ini
# In .env
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com,localhost
```

### "Port already in use"

**Solution:**
```bash
# Find process using port
sudo lsof -i :8000
# or
sudo netstat -tuln | grep 8000

# Kill process
kill -9 <PID>

# Or use different port
python manage.py runserver 0.0.0.0:8001
```

## Getting Help

### Information to Provide

When seeking help, provide:

1. **Error message** (full text)
2. **Log files** (relevant portions)
3. **Environment** (OS, Python version, Django version)
4. **Steps to reproduce**
5. **What you've tried**
6. **Configuration** (without secrets)

### Collect Diagnostic Information

```bash
# System information
uname -a
python --version
pip list

# Django information
python manage.py --version
python manage.py check

# Service status
sudo systemctl status vpmt_bpm
sudo systemctl status postgresql
sudo systemctl status nginx

# Recent logs
tail -100 logs/django_error.log > diagnostic_logs.txt

# Configuration (remove secrets!)
cat .env | sed 's/PASSWORD=.*/PASSWORD=***/' > config.txt
```

### Support Channels

1. **Check documentation**: README.md, INSTALLATION.md, CONFIGURATION.md, DEPLOYMENT.md
2. **Review logs**: Check application and system logs
3. **Search issues**: Check if similar issue was reported
4. **Contact team**: Email support or create issue with diagnostic information
5. **Emergency**: Contact system administrator for critical production issues

## Preventive Measures

### Regular Maintenance

```bash
# Update system packages
sudo apt update && sudo apt upgrade

# Update Python packages
pip install --upgrade pip
pip list --outdated

# Check disk space
df -h

# Check logs size
du -sh logs/

# Rotate logs if needed
logrotate -f /etc/logrotate.d/vpmt_bpm

# Backup database
/opt/vpmt_bpm/scripts/backup_db.sh

# Check application health
curl -I https://yourdomain.com/health/
```

### Monitoring Setup

1. **Set up health checks** (see DEPLOYMENT.md)
2. **Configure alerts** for critical errors
3. **Monitor disk space**, memory, CPU
4. **Review logs regularly**
5. **Test backups** periodically

### Best Practices

1. **Keep logs** for at least 30 days
2. **Regular backups** (daily database, weekly media)
3. **Test in staging** before production deployment
4. **Document changes** in deployment log
5. **Have rollback plan** ready
6. **Monitor performance** metrics
7. **Keep dependencies updated**
8. **Regular security audits**

## Still Having Issues?

If you've tried the solutions in this guide and still have issues:

1. **Enable debug logging** and collect detailed logs
2. **Check official Django documentation**
3. **Search Django/PostgreSQL forums**
4. **Contact development team** with:
   - Detailed error description
   - Full error messages and logs
   - Environment information
   - Steps to reproduce
   - What you've tried

Remember: Most issues are configuration-related. Double-check all settings in `.env` and verify services are running correctly.
