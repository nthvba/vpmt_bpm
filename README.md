# VPMT BPM System

A comprehensive Business Performance Management (BPM) system built with Django 4.2+, PostgreSQL, Bootstrap 5, and HTMX. The system provides organizational performance tracking, regional reporting, flexible indicator management, and dynamic report generation.

## Features

### Implemented (foundation, P0 baseline)

- **User & Role Management**: Custom `User` model with a 4-dimensional
  permission system (Function × Unit × Data × Time) and effective-date
  scoping, with role-based access control and organizational scope
  management.
- **LDAP/AD Integration**: `LDAPBackend` with TLS options and fallback to
  local authentication. The LDAP backend is unit-tested against a fake
  client; running against a real AD server requires `python-ldap` /
  `django-auth-ldap` (Visual C++ Build Tools on Windows).
- **Common-Settings Department Catalog**: `Department` is a shared catalog
  (per-user assignment) deliberately decoupled from the network org tree,
  as required by the V3 spec.
- **Organizational Hierarchy**: `Unit` (path-based tree) and `Position`
  models. **Note:** `Unit.unit_type` currently uses a generic
  `COMPANY/DIVISION/DEPARTMENT/TEAM` set and has *not* yet been aligned to
  the 3-tier branch model (Branch Type 1 → Head Office / Branch Type 2 →
  Transaction Office) required by the V3 spec — see
  `docs/gap_analysis.md` §2.1.
- **Audit Logging**: Immutable `AuditLog` (ORM- and manager-level update/
  delete protection) with a generic FK, IP/UA capture, and change
  tracking.
- **Internationalization**: Vietnamese (default) and English configured;
  translation files present under `locale/`.
- **Dynamic Settings**: `SystemSetting` with typed values, validation
  rules, and optimistic locking.
- **Responsive UI**: Carbon Design System-inspired interface with
  Bootstrap 5 and HTMX.
- **Testing Framework**: pytest + pytest-django + hypothesis. P0 baseline:
  ~970 tests pass, 0 collection errors.

### Not yet implemented (see `docs/gap_analysis.md`)

- Indicator catalog / dynamic indicator sets, reporting periods, TOP-DOWN
  planning, a safe formula engine, performance data + two-role approval
  workflow, Excel/CSV import, a unified report engine (tabular / narrative
  / regional) with XLSX/PDF/DOCX export, ranking, explanations, alerts,
  notifications, dashboard, and backup/restore.
- Department approval workflow and two-role approval process (pending the
  `approvals` module).
- Regional versioning / snapshot semantics (pending the `regional_reporting`
  upgrade).

## Technology Stack

- **Backend**: Django 4.2+ with Python 3.11+
- **Database**: PostgreSQL 14+
- **Frontend**: Django Templates + Bootstrap 5 + HTMX
- **Authentication**: Django Auth + LDAP/Active Directory
- **Testing**: pytest + pytest-django + hypothesis
- **Configuration**: django-environ
- **WSGI Server**: Gunicorn (production)
- **Containerization**: Docker + Docker Compose

## Project Structure

```
vpmt_bpm/
├── apps/                           # Django applications
│   ├── core/                       # Core functionality, UI Shell, base views
│   ├── accounts/                   # User management, authentication, LDAP
│   ├── organization/               # Organization units, network hierarchy
│   ├── auditlog/                   # Audit logging service
│   ├── common_settings/            # System-wide settings
│   └── regional_reporting/         # Regional reporting and versioning
├── config/                         # Project configuration
│   ├── settings/                   # Settings package (base / dev / prod)
│   │   ├── __init__.py            # Default target -> config.settings (base)
│   │   ├── base.py                # Shared, environment-driven config
│   │   ├── dev.py                 # Development overrides
│   │   └── prod.py                # Production hardening
│   ├── urls.py                     # URL routing
│   └── wsgi.py                    # WSGI configuration
├── docs/                           # Design and architecture documentation
│   ├── gap_analysis.md            # Spec vs. current state (start here)
│   ├── references/               # Sample reports (SLCN.pdf, BaocaoCN.pdf)
│   └── historical/               # Archived task/summary reports
├── locale/                         # Internationalization files
├── logs/                           # Application logs
├── media/                          # User-uploaded files
├── static/                         # Static assets (CSS, JS, images)
├── staticfiles/                    # Collected static files (production)
├── templates/                      # Global templates
├── tests/                          # Integration tests
├── .env                            # Environment variables (not in git)
├── .env.example                    # Environment variables template
├── docker-compose.yml              # Docker Compose configuration
├── Dockerfile                      # Docker image definition
├── manage.py                       # Django management script
├── pytest.ini                      # Pytest configuration
└── requirements.txt                # Python dependencies
```

## Quick Start

### Prerequisites

- Python 3.11 or higher
- PostgreSQL 14 or higher
- Docker and Docker Compose (optional, for containerized development)
- Git

### Installation

See [INSTALLATION.md](INSTALLATION.md) for detailed setup instructions.

**Quick setup:**

```bash
# Clone the repository
git clone <repository-url>
cd vpmt_bpm

# Create and activate a virtual environment
python -m venv venv
# Windows (PowerShell):
#   .\venv\Scripts\Activate.ps1
# Linux/macOS:
#   source venv/bin/activate

# Copy environment file
cp .env.example .env

# Edit .env with your configuration
# nano .env

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Run development server (uses dev settings profile)
set DJANGO_SETTINGS_MODULE=config.settings.dev   # Windows
python manage.py runserver
```

> **Settings profiles** — the project ships three profiles under
> `config/settings/`. `DJANGO_SETTINGS_MODULE=config.settings` (the default,
> used by `manage.py`) loads `base`. Point at `config.settings.dev` for
> development and `config.settings.prod` for the hardened LAN/VPN
> deployment. `DATABASE_URL` and a real `SECRET_KEY` must always come from
> the environment / `.env` — they are no longer hardcoded.

Access the application at http://localhost:8000

## Configuration

The system uses environment variables for configuration. See [CONFIGURATION.md](CONFIGURATION.md) for detailed configuration options.

**Key settings:**

- `DEBUG`: Enable debug mode (default: False)
- `SECRET_KEY`: Django secret key (required)
- `DATABASE_URL`: PostgreSQL connection string
- `ALLOWED_HOSTS`: Comma-separated list of allowed hosts
- `LDAP_ENABLED`: Enable LDAP authentication
- `DJANGO_LOG_LEVEL`: Logging level (DEBUG, INFO, ERROR)

## Development

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=apps --cov-report=html

# Run specific test file
pytest apps/core/tests.py

# Run with verbose output
pytest -v
```

### Docker Development

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Run migrations
docker-compose exec web python manage.py migrate

# Create superuser
docker-compose exec web python manage.py createsuperuser

# Stop services
docker-compose down
```

### Code Quality

```bash
# Run linting (if configured)
flake8 apps/

# Format code (if using black)
black apps/

# Type checking (if using mypy)
mypy apps/
```

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for production deployment instructions including:

- Server setup and configuration
- Nginx configuration
- SSL/TLS setup
- Database optimization
- Monitoring and logging
- Backup strategies

## Internationalization

The system supports Vietnamese (default) and English.

```bash
# Update translation files
python manage.py makemessages -l vi
python manage.py makemessages -l en

# Compile translations
python manage.py compilemessages
```

## Troubleshooting

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for common issues and solutions.

## Documentation

- [Installation Guide](INSTALLATION.md) - Detailed setup instructions
- [Configuration Guide](CONFIGURATION.md) - Configuration options and settings
- [Deployment Guide](DEPLOYMENT.md) - Production deployment
- [Troubleshooting](TROUBLESHOOTING.md) - Common issues and solutions
- [Architecture Documentation](docs/architecture.md) - System architecture
- [API Documentation](docs/api.md) - API reference (if applicable)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

[Specify your license here]

## Support

For issues and questions:
- Create an issue in the repository
- Contact the development team
- Refer to the documentation in the `docs/` directory

## Acknowledgments

- Built with [Django](https://www.djangoproject.com/)
- UI inspired by [Carbon Design System](https://carbondesignsystem.com/)
- Icons from [Bootstrap Icons](https://icons.getbootstrap.com/)
