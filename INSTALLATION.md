# Installation Guide

This guide provides detailed instructions for setting up the VPMT BPM system in development and production environments.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [System Requirements](#system-requirements)
3. [Installation Methods](#installation-methods)
4. [Local Development Setup](#local-development-setup)
5. [Docker Setup](#docker-setup)
6. [Database Setup](#database-setup)
7. [LDAP Configuration](#ldap-configuration)
8. [Initial Data Setup](#initial-data-setup)
9. [Verification](#verification)
10. [Next Steps](#next-steps)

## Prerequisites

### Required Software

- **Python**: 3.11 or higher
- **PostgreSQL**: 14 or higher
- **Git**: Latest version
- **pip**: Python package installer (included with Python)

### Optional Software

- **Docker**: 20.10 or higher (for containerized development)
- **Docker Compose**: 2.0 or higher
- **Visual C++ Build Tools**: Required for python-ldap on Windows (for LDAP authentication)
- **virtualenv** or **venv**: For Python virtual environment management

### Operating System

The system works on:
- **Windows**: Windows 10/11, Windows Server 2016+
- **Linux**: Ubuntu 20.04+, CentOS 8+, Debian 11+
- **macOS**: macOS 11+

## System Requirements

### Minimum Requirements

- **CPU**: 2 cores
- **RAM**: 4 GB
- **Disk Space**: 10 GB free space
- **Network**: LAN/VPN access for internal deployment

### Recommended Requirements (Production)

- **CPU**: 4+ cores
- **RAM**: 8+ GB
- **Disk Space**: 50+ GB free space (depending on data volume)
- **Network**: Dedicated network interface, firewall configured

## Installation Methods

Choose one of the following installation methods:

1. **Local Development**: Direct installation on your machine
2. **Docker**: Containerized development environment (recommended for consistency)
3. **Production**: Server deployment with Gunicorn and Nginx

## Local Development Setup

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd vpmt_bpm
```

### Step 2: Create Virtual Environment

**On Linux/macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

**On Windows:**

```cmd
python -m venv venv
venv\Scripts\activate
```

### Step 3: Install Python Dependencies

```bash
# Upgrade pip
pip install --upgrade pip

# Install core dependencies
pip install -r requirements.txt
```

**Note on LDAP Support (Windows):**

The `python-ldap` package requires compilation and needs Microsoft Visual C++ Build Tools on Windows:

1. Download and install [Build Tools for Visual Studio](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022)
2. Select "Desktop development with C++" workload
3. Install the package:

```bash
pip install python-ldap django-auth-ldap
```

For development without LDAP, you can skip this step and use local authentication only.

### Step 4: Configure Environment Variables

```bash
# Copy the example environment file
cp .env.example .env
```

Edit `.env` with your settings:

```ini
# Core Settings
DEBUG=True
SECRET_KEY=your-secret-key-here-change-in-production
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
DATABASE_URL=postgresql://vpmt_user:vpmt_password@localhost:5432/vpmt_bpm_db

# Logging
DJANGO_LOG_LEVEL=INFO

# LDAP (optional)
LDAP_ENABLED=False
LDAP_SERVER_URI=ldap://your-ldap-server:389
LDAP_BASE_DN=dc=example,dc=com
LDAP_BIND_DN=cn=admin,dc=example,dc=com
LDAP_BIND_PASSWORD=admin-password
```

**Generate a secure SECRET_KEY:**

```python
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

### Step 5: Setup PostgreSQL Database

See [Database Setup](#database-setup) section below.

### Step 6: Run Migrations

```bash
# Create all database tables
python manage.py migrate

# Verify migrations
python manage.py showmigrations
```

### Step 7: Create Superuser

```bash
python manage.py createsuperuser
```

Enter username, email, and password when prompted.

### Step 8: Collect Static Files

```bash
python manage.py collectstatic --noinput
```

### Step 9: Create Log Directory

```bash
# On Linux/macOS
mkdir -p logs

# On Windows
mkdir logs
```

### Step 10: Run Development Server

```bash
python manage.py runserver
```

Access the application at: http://localhost:8000

## Docker Setup

Docker provides a consistent development environment across all platforms.

### Step 1: Install Docker

- **Windows/macOS**: Install [Docker Desktop](https://www.docker.com/products/docker-desktop)
- **Linux**: Follow [Docker Engine installation](https://docs.docker.com/engine/install/)

### Step 2: Clone Repository

```bash
git clone <repository-url>
cd vpmt_bpm
```

### Step 3: Configure Environment

```bash
cp .env.example .env
# Edit .env as needed
```

### Step 4: Build and Start Services

```bash
# Build images
docker-compose build

# Start services in background
docker-compose up -d

# View logs
docker-compose logs -f
```

### Step 5: Run Migrations

```bash
docker-compose exec web python manage.py migrate
```

### Step 6: Create Superuser

```bash
docker-compose exec web python manage.py createsuperuser
```

### Step 7: Access Application

Open http://localhost:8000

### Docker Commands Reference

```bash
# Start services
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs -f [service-name]

# Restart service
docker-compose restart [service-name]

# Execute command in container
docker-compose exec web python manage.py [command]

# Access PostgreSQL
docker-compose exec db psql -U vpmt_user -d vpmt_bpm_db

# Rebuild after dependency changes
docker-compose build --no-cache
docker-compose up -d
```

## Database Setup

### PostgreSQL Installation

**On Ubuntu/Debian:**

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**On CentOS/RHEL:**

```bash
sudo yum install postgresql-server postgresql-contrib
sudo postgresql-setup initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**On Windows:**

Download and install from [PostgreSQL official site](https://www.postgresql.org/download/windows/)

**On macOS:**

```bash
brew install postgresql
brew services start postgresql
```

### Create Database and User

```bash
# Access PostgreSQL as postgres user
sudo -u postgres psql

# Or on Windows (from psql command line)
psql -U postgres
```

Run the following SQL commands:

```sql
-- Create database
CREATE DATABASE vpmt_bpm_db;

-- Create user
CREATE USER vpmt_user WITH PASSWORD 'vpmt_password';

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE vpmt_bpm_db TO vpmt_user;

-- Set connection parameters
ALTER ROLE vpmt_user SET client_encoding TO 'utf8';
ALTER ROLE vpmt_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE vpmt_user SET timezone TO 'Asia/Ho_Chi_Minh';

-- Exit
\q
```

### Configure PostgreSQL for Local Access

Edit `pg_hba.conf` (location varies by OS):

```conf
# IPv4 local connections:
host    vpmt_bpm_db    vpmt_user    127.0.0.1/32    md5
host    vpmt_bpm_db    vpmt_user    ::1/128         md5
```

Restart PostgreSQL:

```bash
# Linux
sudo systemctl restart postgresql

# macOS
brew services restart postgresql

# Windows (as Administrator)
net stop postgresql-x64-14
net start postgresql-x64-14
```

### Test Database Connection

```bash
psql -h localhost -U vpmt_user -d vpmt_bpm_db
```

Enter password when prompted. If successful, you'll see the PostgreSQL prompt.

### Database Backup Setup

```bash
# Create backup directory
mkdir -p backups

# Manual backup
pg_dump -h localhost -U vpmt_user vpmt_bpm_db > backups/vpmt_bpm_$(date +%Y%m%d_%H%M%S).sql

# Restore from backup
psql -h localhost -U vpmt_user vpmt_bpm_db < backups/vpmt_bpm_20240101_120000.sql
```

## LDAP Configuration

### Prerequisites

- Access to Active Directory/LDAP server
- LDAP server URI and credentials
- Base DN for user search

### Install LDAP Dependencies

```bash
# On Linux
pip install python-ldap django-auth-ldap

# On Windows (requires Visual C++ Build Tools)
pip install python-ldap django-auth-ldap
```

### Configure LDAP in .env

```ini
LDAP_ENABLED=True
LDAP_SERVER_URI=ldap://your-ldap-server.company.com:389
LDAP_BASE_DN=dc=company,dc=com
LDAP_BIND_DN=cn=service-account,dc=company,dc=com
LDAP_BIND_PASSWORD=service-account-password

# User search filter (for Active Directory)
LDAP_USER_SEARCH_FILTER=(sAMAccountName=%(user)s)

# LDAP timeout (seconds)
LDAP_TIMEOUT_SECONDS=5

# TLS/SSL settings
LDAP_START_TLS=False
LDAP_TLS_VERIFY=True
LDAP_CA_CERT_FILE=/path/to/ca-cert.pem

# Auto-create users
LDAP_AUTO_CREATE_USERS=True
```

### Test LDAP Connection

```python
# Run Django shell
python manage.py shell

# Test LDAP authentication
from apps.accounts.ldap.backend import LDAPBackend
backend = LDAPBackend()
user = backend.authenticate(None, username='testuser', password='testpassword')
print(user)
```

### Troubleshooting LDAP

If LDAP authentication fails:

1. Verify LDAP server is accessible:
   ```bash
   telnet your-ldap-server.com 389
   ```

2. Test with ldapsearch (Linux):
   ```bash
   ldapsearch -H ldap://your-ldap-server.com:389 -D "cn=service-account,dc=company,dc=com" -W -b "dc=company,dc=com" "(sAMAccountName=testuser)"
   ```

3. Check Django logs:
   ```bash
   tail -f logs/django.log
   ```

4. Enable debug logging in `.env`:
   ```ini
   DJANGO_LOG_LEVEL=DEBUG
   ```

## Initial Data Setup

### Load System Settings

```bash
# Load default system settings
python manage.py loaddata apps/common_settings/fixtures/initial_settings.json
```

### Create Default Permission Groups

```bash
# Create default permission groups
python manage.py create_default_groups
```

### Load Sample Data (Optional)

```bash
# Load sample organizational data
python manage.py loaddata apps/organization/fixtures/sample_organizations.json

# Load sample users
python manage.py loaddata apps/accounts/fixtures/sample_users.json
```

## Verification

### 1. Check Database Connection

```bash
python manage.py dbshell
```

You should connect to PostgreSQL. Type `\q` to exit.

### 2. Run Tests

```bash
# Run all tests
pytest

# Run specific app tests
pytest apps/core/tests.py
```

All tests should pass.

### 3. Access Admin Interface

1. Navigate to http://localhost:8000/admin/
2. Login with superuser credentials
3. Verify you can access the admin panel

### 4. Check Static Files

Navigate to http://localhost:8000 and verify:
- Bootstrap CSS is loaded
- Icons are displayed
- UI Shell (sidebar, header) renders correctly

### 5. Test Authentication

1. Logout from admin
2. Navigate to http://localhost:8000/accounts/login/
3. Login with superuser credentials
4. Verify successful login

### 6. Check Logs

```bash
# Check for errors
tail -f logs/django_error.log

# Check general logs
tail -f logs/django.log
```

No critical errors should appear during normal operation.

## Next Steps

After successful installation:

1. **Configure System Settings**: Access Admin → Common Settings → System Settings
2. **Create Organizational Units**: Set up your organizational hierarchy
3. **Create Departments**: Define business departments
4. **Configure User Roles**: Set up permission groups and assign users
5. **Configure Regional Reporting**: Create report regions and versions
6. **Review Documentation**: Read [CONFIGURATION.md](CONFIGURATION.md) for detailed settings

## Common Installation Issues

### Issue: psycopg2 installation fails

**Solution:**

```bash
# Install PostgreSQL development files
# Ubuntu/Debian:
sudo apt install libpq-dev python3-dev

# CentOS/RHEL:
sudo yum install postgresql-devel python3-devel

# Then reinstall psycopg2
pip install psycopg2-binary
```

### Issue: python-ldap installation fails on Windows

**Solution:**
Install Visual C++ Build Tools or use pre-built wheels:

```bash
pip install python-ldap --only-binary :all:
```

### Issue: Permission denied on logs directory

**Solution:**

```bash
# Linux/macOS
chmod 755 logs
chown -R $USER:$USER logs

# Windows (run as Administrator)
icacls logs /grant Users:F
```

### Issue: Database encoding errors

**Solution:**
Ensure PostgreSQL uses UTF-8:

```sql
UPDATE pg_database SET datcollate='en_US.UTF-8', datctype='en_US.UTF-8' WHERE datname='vpmt_bpm_db';
```

For more troubleshooting, see [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Support

For installation issues:
1. Check the [TROUBLESHOOTING.md](TROUBLESHOOTING.md) guide
2. Review logs in `logs/` directory
3. Contact the development team
4. Create an issue in the repository
