# Configuration Guide

This guide covers all configuration options for the VPMT BPM system.

## Table of Contents

1. [Configuration Overview](#configuration-overview)
2. [Environment Variables](#environment-variables)
3. [Database Configuration](#database-configuration)
4. [LDAP Configuration](#ldap-configuration)
5. [Email Configuration](#email-configuration)
6. [Internationalization](#internationalization)
7. [Security Settings](#security-settings)
8. [Logging Configuration](#logging-configuration)
9. [Static and Media Files](#static-and-media-files)
10. [Session Configuration](#session-configuration)
11. [Performance Settings](#performance-settings)
12. [System Settings](#system-settings)

## Configuration Overview

The VPMT BPM system uses multiple configuration layers:

1. **Environment Variables** (`.env` file): Infrastructure settings, secrets, deployment-specific values
2. **Django Settings** (`config/settings.py`): Application configuration
3. **System Settings** (Database): Runtime configurable settings via admin interface

**Configuration Priority:**
```
Environment Variables > Django Settings > System Settings (Database) > Defaults
```

## Environment Variables

All environment variables are defined in the `.env` file. Use `.env.example` as a template.

### Core Settings

#### DEBUG
- **Description**: Enable debug mode
- **Type**: Boolean
- **Default**: `False`
- **Values**: `True`, `False`
- **Production**: Must be `False`

```ini
DEBUG=False
```

#### SECRET_KEY
- **Description**: Django secret key for cryptographic signing
- **Type**: String
- **Required**: Yes
- **Production**: Must be unique and secure

```ini
SECRET_KEY=your-very-secure-random-secret-key-here
```

**Generate a secure key:**
```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

#### ALLOWED_HOSTS
- **Description**: Comma-separated list of allowed hostnames
- **Type**: List
- **Default**: `[]`
- **Production**: Must include all valid hostnames/IPs

```ini
ALLOWED_HOSTS=vpmt.company.local,10.0.1.100,localhost
```

### Database Configuration

#### DATABASE_URL
- **Description**: PostgreSQL connection string
- **Type**: URL
- **Format**: `postgresql://USER:PASSWORD@HOST:PORT/DATABASE`
- **Required**: Yes

```ini
DATABASE_URL=postgresql://vpmt_user:secure_password@localhost:5432/vpmt_bpm_db
```

**Components:**
- `USER`: Database username
- `PASSWORD`: Database password
- `HOST`: Database host (use `localhost` for local, IP/hostname for remote)
- `PORT`: Database port (default: 5432)
- `DATABASE`: Database name

**Examples:**

```ini
# Local development
DATABASE_URL=postgresql://postgres:123456@localhost:5432/vpmt_bpm_dev

# Production with IP
DATABASE_URL=postgresql://vpmt_user:ComplexP@ssw0rd@10.0.1.50:5432/vpmt_bpm_db

# With pgbouncer
DATABASE_URL=postgresql://vpmt_user:password@localhost:6432/vpmt_bpm_db

# Docker Compose
DATABASE_URL=postgresql://vpmt_user:password@db:5432/vpmt_bpm_db
```

### LDAP Configuration

#### LDAP_ENABLED
- **Description**: Enable LDAP/Active Directory authentication
- **Type**: Boolean
- **Default**: `False`

```ini
LDAP_ENABLED=True
```

#### LDAP_SERVER_URI
- **Description**: LDAP server URI
- **Type**: String
- **Format**: `ldap://hostname:port` or `ldaps://hostname:port`
- **Required**: Yes (if LDAP_ENABLED=True)

```ini
LDAP_SERVER_URI=ldap://ad.company.local:389
# Or with SSL/TLS:
LDAP_SERVER_URI=ldaps://ad.company.local:636
```

#### LDAP_BASE_DN
- **Description**: LDAP base distinguished name for user searches
- **Type**: String
- **Required**: Yes (if LDAP_ENABLED=True)

```ini
LDAP_BASE_DN=dc=company,dc=local
```

#### LDAP_BIND_DN
- **Description**: Distinguished name of service account for LDAP binding
- **Type**: String
- **Required**: Yes (if LDAP_ENABLED=True)

```ini
LDAP_BIND_DN=cn=service_vpmt,ou=service-accounts,dc=company,dc=local
```

#### LDAP_BIND_PASSWORD
- **Description**: Password for LDAP service account
- **Type**: String
- **Required**: Yes (if LDAP_ENABLED=True)

```ini
LDAP_BIND_PASSWORD=secure_service_password
```

#### LDAP_USER_SEARCH_FILTER
- **Description**: LDAP filter for finding users
- **Type**: String
- **Default**: `(sAMAccountName=%(user)s)`
- **Note**: `%(user)s` is replaced with the login username

```ini
# Active Directory (default)
LDAP_USER_SEARCH_FILTER=(sAMAccountName=%(user)s)

# OpenLDAP
LDAP_USER_SEARCH_FILTER=(uid=%(user)s)

# Email-based login
LDAP_USER_SEARCH_FILTER=(mail=%(user)s)
```

#### LDAP_TIMEOUT_SECONDS
- **Description**: LDAP connection timeout
- **Type**: Integer
- **Default**: `5`
- **Unit**: Seconds

```ini
LDAP_TIMEOUT_SECONDS=10
```

#### LDAP_START_TLS
- **Description**: Use STARTTLS for LDAP connection encryption
- **Type**: Boolean
- **Default**: `False`

```ini
LDAP_START_TLS=True
```

#### LDAP_TLS_VERIFY
- **Description**: Verify LDAP server certificate
- **Type**: Boolean
- **Default**: `True`

```ini
LDAP_TLS_VERIFY=True
```

#### LDAP_CA_CERT_FILE
- **Description**: Path to CA certificate file for LDAP SSL/TLS verification
- **Type**: String
- **Default**: Empty

```ini
LDAP_CA_CERT_FILE=/etc/ssl/certs/company_ca.pem
```

#### LDAP_AUTO_CREATE_USERS
- **Description**: Automatically create Django users from LDAP on first login
- **Type**: Boolean
- **Default**: `False`

```ini
LDAP_AUTO_CREATE_USERS=True
```

#### LDAP_CLIENT
- **Description**: LDAP client type (for testing)
- **Type**: String
- **Default**: `real`
- **Values**: `real`, `fake`
- **Note**: Use `fake` for testing without real LDAP server

```ini
# Production
LDAP_CLIENT=real

# Testing
LDAP_CLIENT=fake
```

**Complete LDAP Example:**

```ini
LDAP_ENABLED=True
LDAP_SERVER_URI=ldaps://ad.company.local:636
LDAP_BASE_DN=dc=company,dc=local
LDAP_BIND_DN=cn=svc_vpmt_bpm,ou=ServiceAccounts,dc=company,dc=local
LDAP_BIND_PASSWORD=P@ssw0rd!2024
LDAP_USER_SEARCH_FILTER=(sAMAccountName=%(user)s)
LDAP_TIMEOUT_SECONDS=10
LDAP_START_TLS=False
LDAP_TLS_VERIFY=True
LDAP_CA_CERT_FILE=/etc/ssl/certs/company_root_ca.crt
LDAP_AUTO_CREATE_USERS=True
LDAP_CLIENT=real
```

### Email Configuration

Configure email for notifications and password reset (future feature).

#### EMAIL_BACKEND
- **Description**: Email backend class
- **Type**: String
- **Default**: `django.core.mail.backends.smtp.EmailBackend`

```ini
# Production (SMTP)
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend

# Development (console)
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend

# File-based (testing)
EMAIL_BACKEND=django.core.mail.backends.filebased.EmailBackend
```

#### EMAIL_HOST
- **Description**: SMTP server hostname
- **Type**: String

```ini
EMAIL_HOST=smtp.company.local
```

#### EMAIL_PORT
- **Description**: SMTP server port
- **Type**: Integer
- **Default**: `25`

```ini
EMAIL_PORT=587
```

#### EMAIL_USE_TLS
- **Description**: Use TLS for SMTP
- **Type**: Boolean
- **Default**: `False`

```ini
EMAIL_USE_TLS=True
```

#### EMAIL_USE_SSL
- **Description**: Use SSL for SMTP
- **Type**: Boolean
- **Default**: `False`

```ini
EMAIL_USE_SSL=False
```

#### EMAIL_HOST_USER
- **Description**: SMTP authentication username
- **Type**: String

```ini
EMAIL_HOST_USER=vpmt@company.local
```

#### EMAIL_HOST_PASSWORD
- **Description**: SMTP authentication password
- **Type**: String

```ini
EMAIL_HOST_PASSWORD=smtp_password
```

#### DEFAULT_FROM_EMAIL
- **Description**: Default sender email address
- **Type**: String

```ini
DEFAULT_FROM_EMAIL=VPMT BPM System <noreply@company.local>
```

**Complete Email Example:**

```ini
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.office365.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_USE_SSL=False
EMAIL_HOST_USER=vpmt.system@company.com
EMAIL_HOST_PASSWORD=EmailP@ssw0rd
DEFAULT_FROM_EMAIL=VPMT BPM <vpmt.system@company.com>
```

### Logging Configuration

#### DJANGO_LOG_LEVEL
- **Description**: Django logging level
- **Type**: String
- **Default**: `INFO`
- **Values**: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`

```ini
# Production
DJANGO_LOG_LEVEL=INFO

# Development
DJANGO_LOG_LEVEL=DEBUG

# Errors only
DJANGO_LOG_LEVEL=ERROR
```

**Log Levels:**
- `DEBUG`: Detailed diagnostic information
- `INFO`: General informational messages
- `WARNING`: Warning messages
- `ERROR`: Error messages
- `CRITICAL`: Critical error messages

### Static and Media Files

#### STATIC_ROOT
- **Description**: Directory for collected static files
- **Type**: Path
- **Default**: `BASE_DIR / "staticfiles"`

```ini
STATIC_ROOT=/opt/vpmt_bpm/staticfiles
```

#### STATIC_URL
- **Description**: URL prefix for static files
- **Type**: String
- **Default**: `/static/`

```ini
STATIC_URL=/static/
```

#### MEDIA_ROOT
- **Description**: Directory for user-uploaded files
- **Type**: Path
- **Default**: `BASE_DIR / "media"`

```ini
MEDIA_ROOT=/var/lib/vpmt_bpm/media
```

#### MEDIA_URL
- **Description**: URL prefix for media files
- **Type**: String
- **Default**: `/media/`

```ini
MEDIA_URL=/media/
```

### Security Settings

#### SECURE_SSL_REDIRECT
- **Description**: Redirect all HTTP requests to HTTPS
- **Type**: Boolean
- **Default**: `False`
- **Production**: Should be `True`

```ini
SECURE_SSL_REDIRECT=True
```

#### SESSION_COOKIE_SECURE
- **Description**: Only send session cookie over HTTPS
- **Type**: Boolean
- **Default**: `False`
- **Production**: Should be `True`

```ini
SESSION_COOKIE_SECURE=True
```

#### CSRF_COOKIE_SECURE
- **Description**: Only send CSRF cookie over HTTPS
- **Type**: Boolean
- **Default**: `False`
- **Production**: Should be `True`

```ini
CSRF_COOKIE_SECURE=True
```

#### SECURE_HSTS_SECONDS
- **Description**: HTTP Strict Transport Security max-age
- **Type**: Integer
- **Default**: `0`
- **Production**: Recommended `31536000` (1 year)

```ini
SECURE_HSTS_SECONDS=31536000
```

#### SECURE_HSTS_INCLUDE_SUBDOMAINS
- **Description**: Include subdomains in HSTS
- **Type**: Boolean
- **Default**: `False`

```ini
SECURE_HSTS_INCLUDE_SUBDOMAINS=True
```

**Production Security Example:**

```ini
SECURE_SSL_REDIRECT=True
SESSION_COOKIE_SECURE=True
CSRF_COOKIE_SECURE=True
SECURE_HSTS_SECONDS=31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS=True
```

## Database Configuration

### Connection Pooling

For production, use pgbouncer for connection pooling:

```ini
# Without pooling
DATABASE_URL=postgresql://user:pass@localhost:5432/vpmt_bpm_db

# With pgbouncer
DATABASE_URL=postgresql://user:pass@localhost:6432/vpmt_bpm_db
```

### Read Replicas

If using read replicas, configure in `settings.py`:

```python
DATABASES = {
    'default': env.db('DATABASE_URL'),
    'replica': env.db('DATABASE_REPLICA_URL', default=env.db('DATABASE_URL'))
}
```

```ini
DATABASE_URL=postgresql://user:pass@primary:5432/vpmt_bpm_db
DATABASE_REPLICA_URL=postgresql://user:pass@replica:5432/vpmt_bpm_db
```

## Internationalization

### Language Configuration

Configured in `config/settings.py`:

```python
LANGUAGE_CODE = "vi"  # Default language

LANGUAGES = [
    ('vi', 'Tiếng Việt'),
    ('en', 'English'),
]

LOCALE_PATHS = [BASE_DIR / "locale"]
```

### Timezone Configuration

```python
TIME_ZONE = "Asia/Ho_Chi_Minh"
USE_TZ = True
```

**Available Timezones:**
- `Asia/Ho_Chi_Minh` (Vietnam)
- `Asia/Bangkok` (Thailand)
- `Asia/Singapore` (Singapore)
- `UTC` (Coordinated Universal Time)

### Translation Management

```bash
# Extract translatable strings
python manage.py makemessages -l vi
python manage.py makemessages -l en

# Compile translations
python manage.py compilemessages
```

## Security Settings

### Password Validation

Configured in `config/settings.py`:

```python
AUTH_PASSWORD_VALIDATORS = [
    {'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator'},
    {'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator'},
    {'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator'},
    {'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator'},
]
```

### Session Configuration

```python
# Session settings
SESSION_COOKIE_AGE = 1209600  # 2 weeks in seconds
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = 'Lax'

# Session engine
SESSION_ENGINE = 'django.contrib.sessions.backends.db'  # Database-backed sessions
```

**Available Session Engines:**
- `django.contrib.sessions.backends.db` - Database (default, recommended)
- `django.contrib.sessions.backends.cache` - Cache only (fast, non-persistent)
- `django.contrib.sessions.backends.cached_db` - Cache with DB fallback
- `django.contrib.sessions.backends.file` - File-based

### CSRF Protection

```python
CSRF_COOKIE_HTTPONLY = True
CSRF_COOKIE_SAMESITE = 'Strict'
CSRF_USE_SESSIONS = False
```

## Logging Configuration

### Log Files

Logs are stored in the `logs/` directory:
- `django.log` - General application logs
- `django_error.log` - Error logs only

### Log Format

Configured in `config/settings.py`:

```python
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '{levelname} {asctime} {module} {message}',
            'style': '{',
        },
    },
    'handlers': {
        'file': {
            'level': 'DEBUG',
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': BASE_DIR / 'logs' / 'django.log',
            'maxBytes': 1024 * 1024 * 15,  # 15MB
            'backupCount': 10,
            'formatter': 'verbose',
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'level': env('DJANGO_LOG_LEVEL', default='INFO'),
            'propagate': False,
        },
    },
}
```

### Log Rotation

Log files automatically rotate when they reach 15MB, keeping 10 backups.

For system-level log rotation, use logrotate (see DEPLOYMENT.md).

## Performance Settings

### Caching

#### Redis Cache (Recommended for Production)

Install redis:
```bash
pip install django-redis
```

Configure in `settings.py`:
```python
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': 'redis://127.0.0.1:6379/1',
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
        }
    }
}
```

Add to `.env`:
```ini
REDIS_URL=redis://127.0.0.1:6379/1
```

#### Database Cache

```python
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.db.DatabaseCache',
        'LOCATION': 'cache_table',
    }
}
```

Create cache table:
```bash
python manage.py createcachetable
```

#### Local Memory Cache (Development Only)

```python
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.locmem.LocMemCache',
        'LOCATION': 'unique-snowflake',
    }
}
```

### Database Connection Settings

Add to `.env`:
```ini
# Maximum database connections
DB_CONN_MAX_AGE=600

# Connection timeout
DB_CONN_TIMEOUT=20
```

## System Settings

Runtime-configurable settings stored in the database via the System Settings module.

### Accessing System Settings

**Via Admin Interface:**
1. Login to admin panel
2. Navigate to Common Settings → System Settings
3. Edit settings

**Via Code:**

```python
from apps.common_settings.services.settings import get_setting, set_setting

# Get setting
value = get_setting('app_name', default='VPMT BPM')

# Set setting
set_setting('app_name', 'My Custom BPM', 'Application name')
```

### Available System Settings

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `app_name` | String | VPMT BPM System | Application display name |
| `org_name` | String | - | Organization name |
| `org_logo_url` | String | - | URL to organization logo |
| `support_email` | String | - | Support contact email |
| `support_phone` | String | - | Support contact phone |
| `default_language` | String | vi | Default language code |
| `enable_audit_logging` | Boolean | True | Enable audit logging |
| `session_timeout_minutes` | Integer | 60 | Session timeout in minutes |
| `max_upload_size_mb` | Integer | 50 | Maximum file upload size |
| `date_format` | String | d/m/Y | Date display format |
| `datetime_format` | String | d/m/Y H:i | Datetime display format |
| `pagination_size` | Integer | 25 | Default pagination page size |

### Creating Custom Settings

```python
from apps.common_settings.services.settings import set_setting

set_setting(
    key='custom_setting_key',
    value='custom_value',
    description='Description of this setting',
    setting_type='string'  # string, integer, boolean, json
)
```

## Configuration Examples

### Development Configuration

`.env`:
```ini
DEBUG=True
SECRET_KEY=dev-secret-key-not-for-production
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/vpmt_bpm_dev
DJANGO_LOG_LEVEL=DEBUG
LDAP_ENABLED=False
```

### Production Configuration

`.env`:
```ini
DEBUG=False
SECRET_KEY=<secure-random-secret-key>
ALLOWED_HOSTS=vpmt.company.local,10.0.1.100
DATABASE_URL=postgresql://vpmt_user:SecureP@ss@localhost:6432/vpmt_bpm_db
DJANGO_LOG_LEVEL=INFO

# LDAP
LDAP_ENABLED=True
LDAP_SERVER_URI=ldaps://ad.company.local:636
LDAP_BASE_DN=dc=company,dc=local
LDAP_BIND_DN=cn=svc_vpmt,ou=ServiceAccounts,dc=company,dc=local
LDAP_BIND_PASSWORD=LdapServiceP@ss
LDAP_AUTO_CREATE_USERS=True

# Security
SECURE_SSL_REDIRECT=True
SESSION_COOKIE_SECURE=True
CSRF_COOKIE_SECURE=True
SECURE_HSTS_SECONDS=31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS=True

# Paths
STATIC_ROOT=/opt/vpmt_bpm/staticfiles
MEDIA_ROOT=/var/lib/vpmt_bpm/media

# Email
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.company.local
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=vpmt@company.local
EMAIL_HOST_PASSWORD=EmailP@ss
DEFAULT_FROM_EMAIL=VPMT BPM <vpmt@company.local>
```

### Docker Configuration

`.env`:
```ini
DEBUG=False
SECRET_KEY=docker-secret-key
ALLOWED_HOSTS=*
DATABASE_URL=postgresql://vpmt_user:vpmt_password@db:5432/vpmt_bpm_db
DJANGO_LOG_LEVEL=INFO
LDAP_ENABLED=False
```

## Configuration Validation

### Check Configuration

```bash
# Check for deployment issues
python manage.py check --deploy

# Check database connectivity
python manage.py dbshell

# Test settings loading
python manage.py shell
>>> from django.conf import settings
>>> print(settings.DEBUG)
>>> print(settings.DATABASES)
```

### Common Configuration Issues

1. **SECRET_KEY not set**: Generates a temporary key with warning
2. **ALLOWED_HOSTS empty in production**: Raises error when DEBUG=False
3. **Database connection fails**: Check DATABASE_URL format and credentials
4. **LDAP connection fails**: Check LDAP_SERVER_URI accessibility and credentials
5. **Static files not loading**: Run `python manage.py collectstatic`

## Security Best Practices

1. **Never commit `.env` to version control**
2. **Use strong SECRET_KEY** (minimum 50 characters, random)
3. **Keep DEBUG=False in production**
4. **Use HTTPS in production** (enable SSL redirect)
5. **Restrict ALLOWED_HOSTS** to actual hostnames
6. **Use strong database passwords**
7. **Secure LDAP credentials** (use service account with minimal permissions)
8. **Enable audit logging** for compliance
9. **Regular security updates** (Django, dependencies, OS)
10. **Monitor logs** for suspicious activity

## Configuration Checklist

### Development
- [ ] DEBUG=True
- [ ] SECRET_KEY set (can be simple)
- [ ] Database configured
- [ ] ALLOWED_HOSTS includes localhost
- [ ] Log level set to DEBUG or INFO

### Production
- [ ] DEBUG=False
- [ ] Strong SECRET_KEY
- [ ] Database with strong password
- [ ] ALLOWED_HOSTS restricted to actual hosts
- [ ] LDAP configured and tested
- [ ] SSL/TLS enabled
- [ ] Security settings enabled
- [ ] Log level set to INFO or WARNING
- [ ] Email configured
- [ ] Static/media paths configured
- [ ] Backup strategy implemented
- [ ] Monitoring configured

## Support

For configuration issues:
- Review this document
- Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
- Review Django logs in `logs/` directory
- Contact system administrator
