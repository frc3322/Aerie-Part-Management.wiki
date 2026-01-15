# Configuration Guide

This guide covers all configuration options for the Aerie Part Management System.

## Table of Contents

- [Configuration Methods](#configuration-methods)
- [Configuration Options](#configuration-options)
- [Environment Variables](#environment-variables)
- [Config File Reference](#config-file-reference)
- [Database Configuration](#database-configuration)
- [Onshape Integration](#onshape-integration)
- [Security Settings](#security-settings)
- [Logging Configuration](#logging-configuration)

## Quick Setup: Interactive Configuration Helper

**The easiest way to configure the application** is to use the built-in interactive configuration helper:

```bash
cd backend
uv run python create_config.py
```

This script will:
- ✅ Guide you through all configuration options with descriptions
- ✅ Automatically generate a secure `SECRET_KEY`
- ✅ Prompt for Onshape API credentials
- ✅ Set up database, CORS, and other settings
- ✅ Save the configuration to `backend/config.json`
- ✅ Load existing configuration if you've already set it up
- ✅ Allow you to use defaults for non-critical settings

**Example session:**
```
CONFIG HELPER: Part Management System Configuration Creator
============================================================
No existing config.json found. Starting with defaults...

Configuration Options:
------------------------------

SECRET_KEY:
  Description: Secret key for Flask sessions and security (should be random and kept secret)
  Default: a1b2c3d4e5f6g7h8...
  Current: Not set
  Enter new value (or press Enter for default): [Press Enter to use generated key]

ONSHAPE_ACCESS_KEY:
  Description: Onshape access key for drawing downloads
  Default:
  Current: Not set
  Enter new value (or press Enter for default): your_access_key_here

USE_DEFAULTS_FOR_REST:
  Description: Use default values for all remaining configuration settings
  Default: false (will prompt for each setting)
  Use defaults for remaining settings? (y/N): y

SUCCESS: Configuration saved to config.json
```

## Configuration Methods

The application supports multiple configuration methods with the following precedence (highest to lowest):

1. **Command-line arguments** (highest priority)
2. **Environment variables**
3. **config.json file** (recommended - use `create_config.py` to generate)
4. **Default values** (lowest priority)

### Example of Precedence

If you set `PORT=7000` in environment, `"PORT": 8000` in config.json, and `--port 9000` as CLI argument:
- The application will use port **9000** (CLI argument wins)

## Configuration Options

### Core Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `PORT` | integer | 8000 (prod), 5000 (dev) | Port to run the server on |
| `SECRET_KEY` | string | Auto-generated | Flask secret key for sessions |
| `FLASK_ENV` | string | "production" | Flask environment (development/production) |
| `DATABASE_URL` | string | "sqlite:///parts_prod.db" | Database connection string |
| `CORS_ORIGINS` | array | ["http://localhost:5000"] | Allowed CORS origins |
| `BASE_PATH` | string | "" | Base URL path for deployment (e.g., "/app") |
| `LOG_LEVEL` | string | "INFO" | Logging level (DEBUG/INFO/WARNING/ERROR) |

### Onshape Integration

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `ONSHAPE_ACCESS_KEY` | string | None | Onshape API access key |
| `ONSHAPE_SECRET_KEY` | string | None | Onshape API secret key |
| `ONSHAPE_BASE_URL` | string | "https://cad.onshape.com" | Onshape API base URL |

### Upload Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `UPLOAD_FOLDER` | string | "uploads" | Directory for uploaded files |
| `MAX_CONTENT_LENGTH` | integer | 100MB | Maximum upload file size |
| `ALLOWED_EXTENSIONS` | array | [".step", ".stp", ".glb"] | Allowed file extensions |

## Environment Variables

### Setting Environment Variables

**Linux/macOS:**
```bash
# Temporary (current session)
export SECRET_KEY="your-secret-key"
export PORT=8000

# Permanent (add to ~/.bashrc or ~/.zshrc)
echo 'export SECRET_KEY="your-secret-key"' >> ~/.bashrc
source ~/.bashrc
```

**Windows (PowerShell):**
```powershell
# Temporary (current session)
$env:SECRET_KEY = "your-secret-key"
$env:PORT = 8000

# Permanent (system-wide)
[System.Environment]::SetEnvironmentVariable('SECRET_KEY', 'your-secret-key', 'User')
```

**Windows (Command Prompt):**
```cmd
# Temporary (current session)
set SECRET_KEY=your-secret-key
set PORT=8000

# Permanent
setx SECRET_KEY "your-secret-key"
```

### Using .env Files

Create a `.env` file in the `backend` directory:

```bash
# .env
SECRET_KEY=your-secret-key-here
PORT=8000
DATABASE_URL=sqlite:///parts_prod.db
FLASK_ENV=production
LOG_LEVEL=INFO

# Onshape
ONSHAPE_ACCESS_KEY=your-access-key
ONSHAPE_SECRET_KEY=your-secret-key

# CORS
CORS_ORIGINS=["https://yourdomain.com"]
```

The application automatically loads `.env` files using python-dotenv.

**IMPORTANT**: Never commit `.env` files to version control! Add to `.gitignore`:

```bash
echo ".env" >> .gitignore
```

## Config File Reference

### Complete config.json Example

Create `backend/config.json`:

```json
{
  "SECRET_KEY": "change-this-to-a-random-secret-key",
  "PORT": 8000,
  "FLASK_ENV": "production",
  "DATABASE_URL": "sqlite:///parts_prod.db",
  "CORS_ORIGINS": [
    "https://yourdomain.com",
    "https://www.yourdomain.com"
  ],
  "BASE_PATH": "",
  "LOG_LEVEL": "INFO",

  "ONSHAPE_ACCESS_KEY": "your-onshape-access-key",
  "ONSHAPE_SECRET_KEY": "your-onshape-secret-key",
  "ONSHAPE_BASE_URL": "https://cad.onshape.com",

  "UPLOAD_FOLDER": "uploads",
  "MAX_CONTENT_LENGTH": 104857600,
  "ALLOWED_EXTENSIONS": [".step", ".stp", ".glb"],

  "API_KEY": "your-api-key-for-authentication"
}
```

### Development config.json

For local development:

```json
{
  "SECRET_KEY": "dev-secret-key",
  "PORT": 6060,
  "FLASK_ENV": "development",
  "DATABASE_URL": "sqlite:///parts_dev.db",
  "CORS_ORIGINS": [
    "http://localhost:5173",
    "http://localhost:6060"
  ],
  "LOG_LEVEL": "DEBUG",
  "ONSHAPE_ACCESS_KEY": "your-dev-access-key",
  "ONSHAPE_SECRET_KEY": "your-dev-secret-key"
}
```

### Production config.json

For production deployment:

```json
{
  "SECRET_KEY": "GENERATE-A-STRONG-RANDOM-KEY",
  "PORT": 8000,
  "FLASK_ENV": "production",
  "DATABASE_URL": "postgresql://user:password@localhost/parts_production",
  "CORS_ORIGINS": ["https://yourdomain.com"],
  "BASE_PATH": "",
  "LOG_LEVEL": "WARNING",
  "ONSHAPE_ACCESS_KEY": "your-production-access-key",
  "ONSHAPE_SECRET_KEY": "your-production-secret-key"
}
```

## Database Configuration

### SQLite (Default)

Best for:
- Single user or small teams
- Development
- Simple deployments

```json
{
  "DATABASE_URL": "sqlite:///parts_prod.db"
}
```

The database file will be created in the `backend` directory.

**Pros:**
- No setup required
- Simple and lightweight
- Good for getting started

**Cons:**
- Not ideal for concurrent writes
- Limited scalability

### PostgreSQL (Recommended for Production)

Best for:
- Multiple concurrent users
- Production deployments
- Teams with heavy usage

**Installation:**

```bash
# Ubuntu/Debian
sudo apt install postgresql postgresql-contrib

# macOS
brew install postgresql
```

**Setup:**

```bash
# Create database and user
sudo -u postgres psql
```

```sql
CREATE DATABASE parts_production;
CREATE USER partuser WITH PASSWORD 'secure_password';
GRANT ALL PRIVILEGES ON DATABASE parts_production TO partuser;
\q
```

**Configuration:**

```json
{
  "DATABASE_URL": "postgresql://partuser:secure_password@localhost/parts_production"
}
```

**Install PostgreSQL adapter:**

Add to `backend/pyproject.toml`:
```toml
dependencies = [
  # ... existing dependencies ...
  "psycopg2-binary==2.9.9"
]
```

Then run:
```bash
cd backend
uv sync --active
```

### MySQL/MariaDB (Alternative)

```json
{
  "DATABASE_URL": "mysql://user:password@localhost/parts_production"
}
```

Install MySQL adapter:
```bash
uv add pymysql
```

## Onshape Integration

### Getting API Keys

1. Visit [Onshape Developer Portal](https://dev-portal.onshape.com/)
2. Sign in with your Onshape account
3. Click "Create API Key"
4. Copy the Access Key and Secret Key
5. Store them securely

### Configuration

**Method 1: config.json**

```json
{
  "ONSHAPE_ACCESS_KEY": "your-access-key-here",
  "ONSHAPE_SECRET_KEY": "your-secret-key-here"
}
```

**Method 2: Environment Variables**

```bash
export ONSHAPE_ACCESS_KEY="your-access-key-here"
export ONSHAPE_SECRET_KEY="your-secret-key-here"
```

**Method 3: .env File**

```bash
ONSHAPE_ACCESS_KEY=your-access-key-here
ONSHAPE_SECRET_KEY=your-secret-key-here
```

### Testing Onshape Connection

```bash
# Test with curl (requires base64 encoding of credentials)
curl -X GET "https://cad.onshape.com/api/documents" \
  -u "ACCESS_KEY:SECRET_KEY"
```

## Security Settings

### Generating a Secure SECRET_KEY

**Python:**
```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

**OpenSSL:**
```bash
openssl rand -hex 32
```

**Result:**
```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1f2
```

Use this value for `SECRET_KEY` in your config.

### API Key Configuration

Set an API key for protecting endpoints:

```json
{
  "API_KEY": "your-secure-api-key"
}
```

Generate a secure API key:
```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Clients must include this in requests:
```bash
curl -H "X-API-Key: your-secure-api-key" http://localhost:8000/api/parts
```

### CORS Configuration

Control which origins can access your API:

**Single Origin:**
```json
{
  "CORS_ORIGINS": ["https://yourdomain.com"]
}
```

**Multiple Origins:**
```json
{
  "CORS_ORIGINS": [
    "https://yourdomain.com",
    "https://www.yourdomain.com",
    "https://app.yourdomain.com"
  ]
}
```

**Development (Allow Localhost):**
```json
{
  "CORS_ORIGINS": [
    "http://localhost:5173",
    "http://localhost:6060"
  ]
}
```

**Warning**: Never use `"*"` (allow all origins) in production!

## Logging Configuration

### Log Levels

| Level | When to Use | What's Logged |
|-------|-------------|---------------|
| DEBUG | Development only | Everything (very verbose) |
| INFO | Development & staging | General information |
| WARNING | Production | Warnings and errors |
| ERROR | Production (strict) | Errors only |
| CRITICAL | Production (minimal) | Critical errors only |

### Configuration

```json
{
  "LOG_LEVEL": "INFO"
}
```

### Log Files

Logs are written to:
- `backend/logs/app.log` - Application logs
- `backend/logs/deployment.log` - Deployment logs

### Log Rotation

Configure log rotation to prevent disk space issues:

Create `/etc/logrotate.d/part-management`:

```
/opt/part-management/backend/logs/*.log {
    daily
    rotate 30
    compress
    delaycompress
    notifempty
    create 0644 www-data www-data
    sharedscripts
    postrotate
        systemctl reload part-management > /dev/null 2>&1 || true
    endscript
}
```

## Advanced Configuration

### Custom Base Path

Deploy at a subpath (e.g., `https://yourdomain.com/parts`):

```json
{
  "BASE_PATH": "/parts"
}
```

**Important**: Also set `VITE_BASE_PATH` when building frontend:

```bash
VITE_BASE_PATH=/parts npm run build
```

### File Upload Limits

**Backend (config.json):**
```json
{
  "MAX_CONTENT_LENGTH": 104857600  # 100 MB in bytes
}
```

**Nginx:**
```nginx
client_max_body_size 100M;
```

**Apache:**
```apache
LimitRequestBody 104857600
```

### Worker Configuration

Control worker count via command line:

```bash
# 4 workers
uv run backend/deploy.py prod-multi --workers 4 --port 8000

# Auto-calculate: (2 × CPU cores) + 1
uv run backend/deploy.py prod-multi --workers $(python3 -c "import os; print((2 * os.cpu_count()) + 1)") --port 8000
```

## Configuration Examples

### Small Team (5-10 users)

```json
{
  "SECRET_KEY": "generated-secret-key",
  "PORT": 8000,
  "DATABASE_URL": "sqlite:///parts_prod.db",
  "CORS_ORIGINS": ["https://parts.frc3322.org"],
  "LOG_LEVEL": "INFO"
}
```

```bash
uv run backend/deploy.py prod-waitress --port 8000
```

### Large Team (20+ users)

```json
{
  "SECRET_KEY": "generated-secret-key",
  "PORT": 8000,
  "DATABASE_URL": "postgresql://partuser:password@localhost/parts_production",
  "CORS_ORIGINS": ["https://parts.frc3322.org"],
  "LOG_LEVEL": "WARNING"
}
```

```bash
uv run backend/deploy.py prod-multi --workers 8 --port 8000
```

### Development Environment

```json
{
  "SECRET_KEY": "dev-key",
  "PORT": 6060,
  "FLASK_ENV": "development",
  "DATABASE_URL": "sqlite:///parts_dev.db",
  "CORS_ORIGINS": ["http://localhost:5173"],
  "LOG_LEVEL": "DEBUG"
}
```

```bash
uv run backend/deploy.py dev --port 6060
```

## Troubleshooting

### Config File Not Loading

1. Check file exists: `ls -la backend/config.json`
2. Validate JSON syntax: `python3 -m json.tool backend/config.json`
3. Check file permissions: `chmod 644 backend/config.json`

### Environment Variables Not Working

1. Verify variable is set: `echo $SECRET_KEY`
2. Check spelling (case-sensitive)
3. Restart application after setting variables

### CORS Errors

1. Check browser console for exact error
2. Verify origin in `CORS_ORIGINS` matches exactly (including protocol and port)
3. Ensure no trailing slashes in origins

### Database Connection Issues

1. Test connection string manually
2. Verify database exists
3. Check user permissions
4. Ensure database driver is installed

---

For more information, see:
- [Installation Guide](Installation)
- [Deployment Guide](Deployment)
- [Security Best Practices](Security)
