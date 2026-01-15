# Development Guide

This guide covers everything you need to know to contribute to the Aerie Part Management System.

## Table of Contents

- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Code Standards](#code-standards)
- [Testing](#testing)
- [Building](#building)
- [Contributing](#contributing)

## Development Setup

### Prerequisites

- Python 3.12
- Node.js 16+
- uv package manager
- Git
- Code editor (VS Code recommended)

### Initial Setup

1. **Fork and Clone**
   ```bash
   git clone https://github.com/YOUR-USERNAME/part-management-system.git
   cd part-management-system
   ```

2. **Install Dependencies**
   ```bash
   # Backend dependencies
   cd backend
   uv sync --active
   cd ..

   # Frontend dependencies
   npm install
   ```

3. **Set Up Configuration**

   **Option 1: Interactive Configuration (Quick)**

   Use the configuration helper:
   ```bash
   cd backend
   uv run python create_config.py
   ```

   When prompted, set:
   - FLASK_ENV: `development`
   - DATABASE_URL: `sqlite:///parts_dev.db`
   - CORS_ORIGINS: `http://localhost:5173`
   - LOG_LEVEL: `DEBUG`

   **Option 2: Manual Configuration**

   Create `backend/config.json` for local development:
   ```json
   {
     "SECRET_KEY": "dev-secret-key-change-in-production",
     "DATABASE_URL": "sqlite:///parts_dev.db",
     "FLASK_ENV": "development",
     "CORS_ORIGINS": ["http://localhost:5173"],
     "LOG_LEVEL": "DEBUG"
   }
   ```

### Running in Development Mode

You'll need two terminal windows:

**Terminal 1 - Backend (Port 6060):**
```bash
uv run backend/deploy.py dev --port 6060
```

**Terminal 2 - Frontend Dev Server (Port 5173):**
```bash
npm run dev
```

The frontend dev server proxies API requests to the backend on port 6060 (configured in `vite.config.js`).

Access the application at `http://localhost:5173`.

## Project Structure

```
part-management-system/
├── backend/                 # Flask backend
│   ├── app/                # Flask application
│   │   └── __init__.py     # App factory
│   ├── models/             # Database models
│   │   ├── __init__.py
│   │   └── part.py         # Part model
│   ├── routes/             # API routes
│   │   ├── __init__.py
│   │   └── parts.py        # Parts endpoints
│   ├── utils/              # Utility modules
│   │   ├── auth.py         # Authentication
│   │   ├── logging.py      # Logging setup
│   │   ├── onshape_drawing.py  # Onshape integration
│   │   ├── step_converter.py   # STEP to GLB conversion
│   │   └── validation.py   # Input validation
│   ├── config.py           # Configuration loader
│   ├── deploy.py           # Deployment script
│   ├── run.py              # Development server
│   ├── run_prod.py         # Production server entry
│   └── pyproject.toml      # Python dependencies
│
├── src/                    # Frontend source
│   ├── components/         # Reusable components
│   │   └── threeDViewer.js # 3D model viewer
│   ├── core/               # Core functionality
│   │   ├── api/            # API client
│   │   │   ├── apiClient.js
│   │   │   ├── endpoints.js
│   │   │   └── partsApi.js
│   │   ├── auth/           # Authentication
│   │   │   └── auth.js
│   │   ├── dom/            # DOM utilities
│   │   │   ├── eventDelegation.js
│   │   │   ├── modalManager.js
│   │   │   ├── notificationManager.js
│   │   │   └── templateHelpers.js
│   │   ├── state/          # State management
│   │   │   └── reactiveState.js
│   │   └── utils/          # Utilities
│   │       ├── fileValidation.js
│   │       └── helpers.js
│   ├── css/                # Stylesheets
│   ├── features/           # Feature modules
│   └── templates/          # Handlebars templates
│
├── dist/                   # Built frontend (generated)
├── .wiki/                  # Wiki documentation
├── index.html              # Main HTML file
├── package.json            # Node.js dependencies
├── vite.config.js          # Vite configuration
└── README.md               # Project README
```

## Development Workflow

### Making Changes

1. **Create a Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Your Changes**
   - Edit backend code in `backend/`
   - Edit frontend code in `src/`
   - Backend auto-reloads on save in dev mode
   - Frontend hot-reloads via Vite

3. **Test Your Changes**
   - Manually test in the browser
   - Check browser console for errors
   - Test API endpoints with tools like Postman or curl

4. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "Brief description of changes"
   ```

5. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   ```
   Then create a Pull Request on GitHub.

### Backend Development

#### Adding a New API Endpoint

1. **Define the route** in `backend/routes/parts.py` or create a new route file:

   ```python
   from flask import Blueprint, jsonify, request
   from utils.auth import require_secret_key

   @parts_bp.route('/api/parts/custom', methods=['GET'])
   @require_secret_key
   def custom_endpoint():
       # Your logic here
       return jsonify({"message": "Success"})
   ```

2. **Register the blueprint** in `backend/app/__init__.py` if needed

3. **Add validation** using functions from `utils/validation.py`

4. **Test** the endpoint with curl or Postman:
   ```bash
   curl http://localhost:6060/api/parts/custom \
     -H "X-API-Key: your-api-key"
   ```

#### Database Changes

1. **Modify the model** in `backend/models/part.py`:

   ```python
   class Part(db.Model):
       # Add new column
       new_field = db.Column(db.String(100), nullable=True)
   ```

2. **Migrate the database** (in development, you can delete the DB and start fresh):
   ```bash
   rm backend/parts_dev.db
   # Restart the backend - it will create a new DB
   ```

   For production, consider using Flask-Migrate or Alembic.

### Frontend Development

#### Adding a New Feature Module

1. **Create module file** in `src/features/`:

   ```javascript
   // src/features/myFeature/myFeature.js
   export function initMyFeature() {
       console.log('Feature initialized');
   }
   ```

2. **Import and use** in `src/main.js` or relevant file

3. **Add styles** if needed in `src/css/`

#### Working with the 3D Viewer

The 3D viewer is in `src/components/threeDViewer.js`:

```javascript
import { create3DViewer } from './components/threeDViewer.js';

// Usage
const viewer = create3DViewer(containerElement);
viewer.loadModel('/path/to/model.glb');
```

#### State Management

Use the reactive state system from `src/core/state/reactiveState.js`:

```javascript
import { createState } from './core/state/reactiveState.js';

const state = createState({
    parts: [],
    selectedPart: null
});

// Subscribe to changes
state.subscribe('parts', (newParts) => {
    console.log('Parts updated:', newParts);
});

// Update state
state.set('parts', [...newParts]);
```

## Code Standards

### Python (Backend)

- **Style**: Follow PEP 8
- **Formatting**: Use 4 spaces for indentation
- **Imports**: Group imports (standard library, third-party, local)
- **Docstrings**: Use for all functions and classes
- **Type Hints**: Recommended for new code

Example:
```python
from typing import Optional, Dict, Any

def process_part(part_id: int) -> Optional[Dict[str, Any]]:
    """Process a part by ID.

    Args:
        part_id: The unique identifier for the part

    Returns:
        Part data dictionary or None if not found
    """
    # Implementation
    pass
```

### JavaScript (Frontend)

- **Style**: Prettier config in `package.json`
- **Formatting**: 4 spaces (configured in prettier)
- **ES6+**: Use modern JavaScript features
- **Modules**: Use ES6 imports/exports
- **Comments**: JSDoc for complex functions

Example:
```javascript
/**
 * Fetch and display part details
 * @param {number} partId - The part ID to fetch
 * @returns {Promise<Object>} Part data
 */
async function fetchPartDetails(partId) {
    const response = await fetch(`/api/parts/${partId}`);
    return await response.json();
}
```

### Git Commit Messages

Follow this format:

```
Type: Brief description (50 chars or less)

More detailed explanation if needed (72 chars per line).
- Bullet points are okay
- Use present tense: "Add feature" not "Added feature"

Types: feat, fix, docs, style, refactor, test, chore
```

Examples:
- `feat: Add export to CSV functionality`
- `fix: Resolve 3D viewer loading issue`
- `docs: Update installation instructions`
- `refactor: Simplify part status logic`

## Testing

### Manual Testing

1. **Test in Multiple Browsers**
   - Chrome
   - Firefox
   - Safari
   - Edge

2. **Test Responsive Design**
   - Desktop (1920x1080)
   - Tablet (768x1024)
   - Mobile (375x667)

3. **Test API Endpoints**
   ```bash
   # Example: Test create part
   curl -X POST http://localhost:6060/api/parts \
     -H "Content-Type: application/json" \
     -H "X-API-Key: your-key" \
     -d '{"name": "Test Part", "subsystem": "Drive"}'
   ```

### Future: Automated Testing

We plan to add:
- Backend: pytest for unit and integration tests
- Frontend: Vitest for component testing
- E2E: Playwright for end-to-end tests

## Building

### Production Build

Build the frontend for production:

```bash
npm run build
```

This creates optimized files in the `dist/` directory with:
- Minified JavaScript and CSS
- Compressed assets (gzip and brotli)
- Cache-friendly filenames with hashes
- Code splitting for optimal loading

### Build Analysis

Analyze bundle size:

```bash
npm run build:analyze
```

Opens `dist/stats.html` with a visual bundle analyzer.

## Contributing

### Pull Request Process

1. **Fork** the repository
2. **Create** a feature branch
3. **Make** your changes
4. **Test** thoroughly
5. **Commit** with clear messages
6. **Push** to your fork
7. **Create** a Pull Request with:
   - Clear description of changes
   - Screenshots for UI changes
   - Reference to any related issues

### Code Review

All PRs require:
- Code review from a maintainer
- All conversations resolved
- Clean commit history
- Passing builds (when CI/CD is set up)

### Getting Help

- **Questions**: Open a [Discussion](https://github.com/frc3322/part-management-system/discussions)
- **Bugs**: Open an [Issue](https://github.com/frc3322/part-management-system/issues)
- **Chat**: Join the Team 3322 Discord

## Development Tips

### Hot Reload Not Working?

- Ensure you're accessing `http://localhost:5173` (frontend dev server)
- Check that backend is running on port 6060
- Verify proxy configuration in `vite.config.js`

### Database Changes Not Reflecting?

In development, you can reset the database:
```bash
rm backend/parts_dev.db
# Restart backend to create fresh DB
```

### CORS Errors?

Ensure `CORS_ORIGINS` in config includes `http://localhost:5173`:
```json
{
  "CORS_ORIGINS": ["http://localhost:5173"]
}
```

### 3D Models Not Loading?

- Check file format (should be STEP or GLB)
- Verify STEP conversion is working (requires cascadio)
- Check browser console for errors
- Ensure files are in correct upload directory

---

Happy coding! If you have questions or need help, don't hesitate to ask in [Discussions](https://github.com/frc3322/part-management-system/discussions) or open an [Issue](https://github.com/frc3322/part-management-system/issues).
