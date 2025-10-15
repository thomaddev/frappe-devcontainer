# DevContainer Setup Guide

This guide will walk you through setting up the development container environment for Frappe development.

## Prerequisites

- Git installed on your system
- Docker Desktop installed and running
- VS Code (or any IDE that supports devcontainers)
- Dev Containers extension installed in VS Code

## Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd <repository-name>
```

## Step 2: Install Dev Container Extension

### For VS Code:
1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X)
3. Search for "Dev Containers"
4. Install the "Dev Containers" extension by Microsoft

### For other IDEs:
- **JetBrains IDEs**: Install the "Dev Containers" plugin
- **Vim/Neovim**: Use `devcontainer-cli` or similar tools

## Step 3: Open in Dev Container

### Using VS Code:
1. Open the cloned repository folder in VS Code
2. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on Mac)
3. Type "Dev Containers: Reopen in Container"
4. Select it and wait for the container to build and start

### Using Command Line:
```bash
# If you have devcontainer CLI installed
devcontainer up --workspace-folder .
```

## Step 4: Verify Dev Container Environment

Once inside the devcontainer, verify the environment:

```bash
# Check if you're in the container
whoami
# Should show: vscode or similar container user

# Check Python version
python3 --version

# Check Node.js version
node --version

# Check if bench is available
bench --version
```

## Step 5: Verify Container Services

Check that all required services are running:

```bash
# Check MariaDB connection
mysql -h mariadb -u root -p123 -e "SHOW DATABASES;"

# Check Redis connections
redis-cli -h redis-cache ping
redis-cli -h redis-queue ping
```

Expected output:
- MariaDB: Should show system databases (information_schema, mysql, performance_schema, sys)
- Redis: Should respond with "PONG" for both cache and queue

## Troubleshooting DevContainer Issues

### Container Won't Start

1. **Check Docker is running**:
   ```bash
   docker --version
   docker ps
   ```

2. **Check devcontainer configuration**:
   ```bash
   cat .devcontainer/devcontainer.json
   ```

3. **Rebuild container**:
   - In VS Code: `Ctrl+Shift+P` → "Dev Containers: Rebuild Container"

### Permission Issues

If you encounter permission issues inside the container:

```bash
# Check current user
whoami

# Check file permissions
ls -la

# Fix permissions if needed (run from host)
sudo chown -R $(whoami):$(whoami) .
```

### Service Connection Issues

If services (MariaDB, Redis) are not accessible:

1. **Check service status**:
   ```bash
   # Check if services are running
   docker ps | grep -E "(mariadb|redis)"
   ```

2. **Check network connectivity**:
   ```bash
   # Test network connectivity
   ping mariadb
   ping redis-cache
   ping redis-queue
   ```

3. **Restart services**:
   ```bash
   # From host system
   docker-compose restart mariadb redis-cache redis-queue
   ```

### Port Conflicts

If ports are already in use:

1. **Check what's using the ports**:
   ```bash
   # Check port usage
   netstat -tulpn | grep :8000
   netstat -tulpn | grep :3306
   netstat -tulpn | grep :6379
   ```

2. **Stop conflicting services**:
   ```bash
   # Stop services using conflicting ports
   sudo systemctl stop apache2  # if using port 8000
   sudo systemctl stop mysql    # if using port 3306
   ```

## DevContainer Configuration

### Understanding .devcontainer/devcontainer.json

The devcontainer configuration typically includes:

```json
{
  "name": "Frappe Development",
  "dockerComposeFile": "docker-compose.yml",
  "service": "frappe",
  "workspaceFolder": "/workspace/development",
  "features": {
    "ghcr.io/devcontainers/features/python:1": {
      "version": "3.11"
    },
    "ghcr.io/devcontainers/features/node:1": {
      "version": "18"
    }
  },
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-python.python",
        "ms-python.pylint",
        "ms-vscode.vscode-json"
      ]
    }
  }
}
```

### Customizing the DevContainer

1. **Add additional tools**:
   ```json
   "features": {
     "ghcr.io/devcontainers/features/git:1": {},
     "ghcr.io/devcontainers/features/github-cli:1": {}
   }
   ```

2. **Install additional VS Code extensions**:
   ```json
   "customizations": {
     "vscode": {
       "extensions": [
         "ms-python.python",
         "ms-python.pylint",
         "ms-vscode.vscode-json",
         "bradlc.vscode-tailwindcss"
       ]
     }
   }
   ```

## Next Steps

Once your devcontainer is set up and running properly:

1. **Proceed to Frappe Setup**: Follow the [Frappe Setup Guide](./frappe_setup.md)
2. **Verify Environment**: Ensure all services are accessible
3. **Start Development**: Begin working with the Frappe framework

## Support

- **Dev Containers Documentation**: https://containers.dev/
- **VS Code Dev Containers**: https://code.visualstudio.com/docs/devcontainers/containers
- **Docker Documentation**: https://docs.docker.com/

---

**DevContainer setup complete! 🐳**
