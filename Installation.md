# Installation Guide

This guide will walk you through installing the Aerie Part Management System from scratch.

## Prerequisites

Before you begin, ensure you have the following installed:

### Required Software

1. **Python 3.12**
   - Download from [python.org](https://www.python.org/downloads/)
   - Verify installation: `python --version` or `python3 --version`

2. **Node.js 16 or higher**
   - Download from [nodejs.org](https://nodejs.org/)
   - Verify installation: `node --version` and `npm --version`

3. **uv (Python Package Manager)**
   - Install on macOS/Linux:
     ```bash
     curl -LsSf https://astral.sh/uv/install.sh | sh
     ```
   - Install on Windows:
     ```powershell
     powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
     ```
   - Verify installation: `uv --version`

### Optional (Recommended)

- **Git**: For cloning the repository
- **VS Code** or your preferred code editor

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/frc3322/part-management-system.git
cd part-management-system
```

Or download and extract the ZIP file from GitHub.

### 2. Install Backend Dependencies

The deployment script will automatically install dependencies, but you can also do it manually:

```bash
cd backend
uv sync --active
cd ..
```

### 3. Install Frontend Dependencies

```bash
npm install
```

### 4. Configure the Application (Recommended)

#### Option 1: Interactive Configuration Helper (Recommended)

Use the built-in configuration helper to create your `config.json`:

```bash
cd backend
uv run python create_config.py
```

This interactive script will guide you through:
- Generating a secure `SECRET_KEY`
- Setting up Onshape API credentials
- Configuring database connection
- Setting CORS origins
- Customizing upload settings

The script will save your configuration to `backend/config.json`.

#### Option 2: Manual Configuration

Alternatively, create a `config.json` file manually in the `backend` directory:

```json
{
  "SECRET_KEY": "your-secret-key-here",
  "DATABASE_URL": "sqlite:///parts_prod.db",
  "CORS_ORIGINS": ["http://localhost:5000"],
  "PORT": 5000,
  "ONSHAPE_ACCESS_KEY": "your-onshape-access-key",
  "ONSHAPE_SECRET_KEY": "your-onshape-secret-key"
}
```

**Note**: Generate a secure `SECRET_KEY` with:
```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

See the [Configuration Guide](Configuration) for all available options.

### 5. Run the Application

#### Production Mode (Recommended)

This builds the frontend and runs the backend with the built files:

```bash
uv run backend/deploy.py prod-multi --port 5000
```

The application will be available at `http://localhost:5000`.

#### Development Mode

For development with hot reloading:

**Terminal 1 - Backend:**
```bash
uv run backend/deploy.py dev --port 6060
```

**Terminal 2 - Frontend:**
```bash
npm run dev
```

Access the development server at `http://localhost:5173`.

## Deployment Modes

The `deploy.py` script supports multiple deployment modes:

| Mode | Description | Platform | Best For |
|------|-------------|----------|----------|
| `dev` | Development server with Flask built-in server | All | Local development |
| `prod-multi` | Gunicorn with multiple workers | Linux/macOS | Production on Unix systems |
| `prod-waitress` | Waitress server (thread-based) | All | Production on Windows |
| `prod-eventlet` | Gunicorn with eventlet (async) | Linux/macOS | High concurrency on Unix |
| `prod-gevent` | Gunicorn with gevent (async) | Linux/macOS | WebSocket support on Unix |

### Examples

```bash
# Production with 4 workers on port 8000
uv run backend/deploy.py prod-multi --workers 4 --port 8000

# Production on Windows
uv run backend/deploy.py prod-waitress --port 5000

# Development mode
uv run backend/deploy.py dev --port 6060
```

## Verification

After starting the application, verify it's working:

1. Open your browser to the application URL
2. You should see the part management interface
3. Try creating a test part to verify database functionality
4. Check the browser console for any errors

## Onshape Integration Setup

To enable Onshape integration:

1. Create an Onshape API key:
   - Go to [Onshape Developer Portal](https://dev-portal.onshape.com/)
   - Create a new API key
   - Copy the Access Key and Secret Key

2. Add credentials to your `config.json`:
   ```json
   {
     "ONSHAPE_ACCESS_KEY": "your-access-key",
     "ONSHAPE_SECRET_KEY": "your-secret-key"
   }
   ```

3. Or set environment variables:
   ```bash
   export ONSHAPE_ACCESS_KEY="your-access-key"
   export ONSHAPE_SECRET_KEY="your-secret-key"
   ```

## Database Setup

### SQLite (Default)

The system uses SQLite by default. The database file is created automatically at `backend/parts_prod.db`.

### PostgreSQL (Optional)

For production deployments with multiple users:

1. Install PostgreSQL
2. Create a database:
   ```sql
   CREATE DATABASE parts_management;
   ```

3. Update `config.json`:
   ```json
   {
     "DATABASE_URL": "postgresql://username:password@localhost/parts_management"
   }
   ```

## Troubleshooting

### Port Already in Use

If you see "Port already in use" error:

```bash
# Find and kill the process using the port (Linux/macOS)
lsof -ti:5000 | xargs kill -9

# On Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### Python Version Issues

Ensure you're using Python 3.12:

```bash
python --version  # or python3 --version
```

If you have multiple Python versions, use:

```bash
python3.12 -m uv run backend/deploy.py prod-multi --port 5000
```

### uv Not Found

If `uv` command is not found after installation:

1. Restart your terminal
2. On Windows, you may need to add uv to your PATH manually
3. Try the full path: `~/.cargo/bin/uv` (Linux/macOS) or `%USERPROFILE%\.cargo\bin\uv` (Windows)

### npm Install Fails

Try clearing the npm cache:

```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

## Next Steps

- Read the [User Guide](User-Guide) to learn how to use the system
- Check out the [Configuration Guide](Configuration) for customization options
- See [Deployment Guide](Deployment) for production deployment best practices
- Review [Security](Security) for securing your installation

## Need Help?

- Check [Troubleshooting](Troubleshooting) for common issues
- Open an [Issue](https://github.com/frc3322/part-management-system/issues) on GitHub
- Contact Team 3322 for support
