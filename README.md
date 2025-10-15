# 🚀 Frappe/ERPNext Development Environment

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://python.org)
[![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org)
[![Docker](https://img.shields.io/badge/Docker-Enabled-blue.svg)](https://docker.com)
[![VS Code](https://img.shields.io/badge/VS%20Code-DevContainer-purple.svg)](https://code.visualstudio.com)

A complete, containerized development environment for Frappe Framework and ERPNext with automated setup, debugging capabilities, and production-ready configuration.

## ✨ Features

- 🐳 **Docker-based development environment** with MariaDB and Redis
- 🔧 **Automated installation script** for quick setup
- 🎯 **VS Code DevContainer** integration with debugging support
- 📦 **Pre-configured apps** (Frappe + ERPNext)
- 🗄️ **Database support** for MariaDB and PostgreSQL
- 🔍 **Built-in debugging** configuration for VS Code
- 📚 **Comprehensive documentation** and troubleshooting guides
- ⚡ **Hot reload** and development optimizations

## 🚀 Quick Start

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [VS Code](https://code.visualstudio.com/) with [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

### 1. Clone and Open

```bash
git clone https://github.com/YOUR_USERNAME/frappe-erpnext-devcontainer.git
cd frappe-erpnext-devcontainer
code .
```

### 2. Open in DevContainer

1. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on Mac)
2. Select "Dev Containers: Reopen in Container"
3. Wait for the container to build and start

### 3. Run the Installer

```bash
python3 installer.py
```

### 4. Access Your Application

- **URL**: http://development.localhost:8000
- **Username**: `administrator`
- **Password**: `admin`

## 📁 Project Structure

```
frappe-erpnext-devcontainer/
├── .devcontainer/                 # VS Code DevContainer configuration
│   ├── devcontainer.json         # DevContainer settings
│   └── docker-compose.yml        # Docker services (MariaDB, Redis)
├── development/
│   ├── apps-example.json         # Apps configuration
│   ├── installer.py              # Automated setup script
│   ├── docs/                     # Documentation
│   │   ├── devcontainer_setup.md
│   │   ├── frappe_setup.md
│   │   └── debug_setup.md
│   └── vscode-example/           # VS Code debugging config
│       └── launch.json
└── README.md                     # This file
```

## 🛠️ Configuration

### Customizing Apps

Edit `development/apps-example.json` to include additional Frappe apps:

```json
[
    {
        "url": "https://github.com/frappe/erpnext.git",
        "branch": "version-15"
    },
    {
        "url": "https://github.com/frappe/hrms.git",
        "branch": "version-15"
    }
]
```

### Database Options

The installer supports both MariaDB and PostgreSQL:

```bash
# MariaDB (default)
python3 installer.py --db-type mariadb

# PostgreSQL
python3 installer.py --db-type postgresql
```

### Advanced Options

```bash
python3 installer.py --help
```

Available options:
- `--bench-name`: Custom bench directory name
- `--site-name`: Custom site name
- `--frappe-branch`: Frappe version branch
- `--py-version`: Python version
- `--node-version`: Node.js version
- `--admin-password`: Admin password
- `--verbose`: Detailed output

## 🐛 Debugging

### VS Code Debugging

1. **Set breakpoints** in your Python code
2. **Press F5** to start debugging
3. **Select debug configuration**:
   - `Bench Web Server` - Debug web requests
   - `Bench Workers` - Debug background jobs
   - `Debug Current File` - Debug individual scripts

### Debug Configurations Available

- 🌐 **Bench Web Server**: Debug web requests and API calls
- ⚙️ **Bench Workers**: Debug background jobs (short, default, long)
- 📄 **Debug Current File**: Debug individual Python scripts
- 🔧 **Debug Custom App**: Debug Frappe console commands
- 🚀 **Start All Services**: Launch web server and workers together

## 📚 Documentation

- 📖 [DevContainer Setup Guide](development/docs/devcontainer_setup.md)
- 🚀 [Frappe Setup Guide](development/docs/frappe_setup.md)
- 🐛 [Debug Setup Guide](development/docs/debug_setup.md)

## 🔧 Development Commands

### Daily Workflow

```bash
# Start development server
bench --site development.localhost start

# After making changes
bench --site development.localhost migrate
bench --site development.localhost build

# Check logs
bench --site development.localhost logs --follow

# Stop server
bench --site development.localhost stop
```

### Useful Commands

```bash
# Check site status
bench --site development.localhost status

# Clear cache
bench --site development.localhost clear-cache

# Update apps
bench update

# Install new app
bench get-app <app-name>
bench --site development.localhost install-app <app-name>

# Create new app
bench new-app <app-name>
```

## 🐳 Docker Services

The development environment includes:

- **MariaDB 11.8**: Database server
- **Redis Cache**: Caching layer
- **Redis Queue**: Background job processing
- **Frappe Container**: Development environment

### Service URLs

- **MariaDB**: `mariadb:3306`
- **Redis Cache**: `redis-cache:6379`
- **Redis Queue**: `redis-queue:6379`
- **Frappe Web**: `http://development.localhost:8000`

## 🔧 Troubleshooting

### Common Issues

<details>
<summary><strong>Database Connection Issues</strong></summary>

```bash
# Check MariaDB is running
mysql -h mariadb -u root -p123 -e "SHOW DATABASES;"

# Check site configuration
cat frappe-bench/sites/development.localhost/site_config.json
```
</details>

<details>
<summary><strong>Port Already in Use</strong></summary>

```bash
# Use different port
bench --site development.localhost start --port 8001
```
</details>

<details>
<summary><strong>Migration Errors</strong></summary>

```bash
# Reset and rerun migrations
bench --site development.localhost migrate --reset
bench --site development.localhost migrate
```
</details>

<details>
<summary><strong>Build Errors</strong></summary>

```bash
# Clear cache and rebuild
bench --site development.localhost clear-cache
bench --site development.localhost build --force
```
</details>

## 🚀 Production Deployment

This setup is optimized for development. For production deployment:

1. **Follow Frappe's production guide**: https://frappeframework.com/docs/user/en/installation
2. **Set up proper database backups**
3. **Configure SSL certificates**
4. **Use production-grade database settings**
5. **Set up monitoring and logging**

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Frappe Framework](https://frappeframework.com/) - The amazing Python web framework
- [ERPNext](https://erpnext.com/) - The comprehensive ERP solution
- [VS Code Dev Containers](https://code.visualstudio.com/docs/remote/containers) - Containerized development

## 📞 Support

- 📖 **Frappe Documentation**: https://frappeframework.com/docs
- 📖 **ERPNext Documentation**: https://docs.erpnext.com
- 💬 **Community Forum**: https://discuss.frappe.io
- 🐛 **GitHub Issues**: https://github.com/frappe/frappe/issues

---

**Ready to start developing with Frappe/ERPNext! 🚀**

Made with ❤️ for the Frappe community
