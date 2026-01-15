# Aerie Part Management Wiki

Welcome to the Aerie Part Management System documentation! This wiki provides comprehensive guides for installation, development, deployment, and usage.

## 📚 Documentation

### Getting Started
- **[Installation Guide](Installation)** - Set up the system for the first time
- **[Quick Start](#quick-start)** - Get up and running in minutes

### For Users
- **[User Guide](User-Guide)** - How to use the part management system
- **[Configuration](Configuration)** - Customize the system for your team
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### For Developers
- **[Development Guide](Development)** - Set up your development environment
- **[API Reference](API-Reference)** - Complete API documentation
- **[Architecture](Architecture)** - System design and structure

### For Administrators
- **[Deployment Guide](Deployment)** - Production deployment options
- **[Security](Security)** - Security best practices
- **[Backup & Recovery](Backup-Recovery)** - Data protection strategies

## Quick Start

### Production (Recommended for Teams)

Run the complete application on port 5000:

```bash
uv run backend/deploy.py prod-multi --port 5000
```

Open your browser to `http://localhost:5000`.

### Development (For Contributors)

1. Start the backend (port 6060):
   ```bash
   uv run backend/deploy.py dev --port 6060
   ```

2. Start the frontend dev server (port 5173):
   ```bash
   npm install
   npm run dev
   ```

3. Open `http://localhost:5173` in your browser.

## Key Features

- **Streamlined Workflow**: Part lifecycle management (Review → CNC/Hand Fab → Completed)
- **Onshape Integration**: Direct CAD model links and data sync
- **3D Visualization**: In-browser STEP file viewing with automatic GLB conversion
- **Advanced Search**: Filter by subsystem, material, student, and status
- **Secure Authentication**: API key-based protection
- **Responsive Design**: Works on desktop, tablet, and mobile

## System Requirements

- **Python**: 3.12
- **Node.js**: 16 or higher
- **uv**: Python package manager
- **Operating System**: Windows, macOS, or Linux
- **Browser**: Modern browser with WebGL support (Chrome, Firefox, Safari, Edge)

## Support

- **Issues**: Report bugs or request features on [GitHub Issues](https://github.com/frc3322/part-management-system/issues)
- **Discussions**: Ask questions in [GitHub Discussions](https://github.com/frc3322/part-management-system/discussions)
- **Email**: Contact Team 3322 for direct support

## Contributing

We welcome contributions! Please read the [Development Guide](Development) for information on:
- Setting up your development environment
- Code structure and conventions
- Submitting pull requests
- Testing guidelines

## License

This project is licensed under the ISC License.

---

Built with ❤️ by **FRC Team 3322 (Eagle Evolution)**
