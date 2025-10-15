# Frappe Setup Guide

This guide will walk you through setting up Frappe and ERPNext in your development environment. **Prerequisites**: Make sure you have completed the [DevContainer Setup Guide](./devcontainer_setup.md) first.

## Prerequisites

- DevContainer environment is running
- MariaDB and Redis services are accessible
- Python 3.11+ and Node.js 18+ are installed
- Bench CLI is available

## Step 1: Run the Installer Script

Execute the automated installer script:

```bash
python3 installer.py
```
or 

```bash
python installer.py
```

This script will:
- Create a `frappe-bench` directory
- Initialize the Frappe bench
- Create a `development.localhost` site
- Configure database connections (MariaDB)
- Set up Redis connections
- Install Frappe and ERPNext apps

## Step 2: Verify Apps Installation

Check that Frappe and ERPNext apps are properly installed:

```bash
cd frappe-bench
bench --site development.localhost list-apps
```

Expected output:
```
frappe  15.86.0 version-15
erpnext 15.83.0 version-15
```

### Verify Apps Directory

Ensure the apps directory contains the required folders:

```bash
ls -la frappe-bench/apps/
```

You should see:
- `frappe/` directory
- `erpnext/` directory

## Step 3: Database Migration

Run database migrations to set up the database schema:

```bash
bench --site development.localhost migrate
```

This command will:
- Create all necessary database tables
- Set up initial data
- Configure database indexes

## Step 4: Build the Site

Build the site assets (CSS, JS, etc.):

```bash
bench --site development.localhost build
```

This process will:
- Compile JavaScript and CSS files
- Generate static assets
- Optimize frontend resources

## Step 5: Start the Frappe Server

Start the development server:

```bash
bench --site development.localhost start
```

The server will start on `http://development.localhost:8000`

## Step 6: Access the Application

1. Open your browser
2. Navigate to: `http://development.localhost:8000`
3. Login with:
   - **Username**: `administrator`
   - **Password**: `admin`

## Troubleshooting

### Database Connection Issues

If you encounter database connection errors:

1. **Check MariaDB is running**:
   ```bash
   mysql -h mariadb -u root -p123 -e "SHOW DATABASES;"
   ```

2. **Check site configuration**:
   ```bash
   cat frappe-bench/sites/development.localhost/site_config.json
   ```

3. **Recreate site if needed**:
   ```bash
   cd frappe-bench
   bench drop-site development.localhost --force
   bench new-site development.localhost --db-root-username=root --db-host=mariadb --db-type=mariadb --mariadb-user-host-login-scope=% --db-root-password=123 --admin-password=admin --force
   ```

### Database Already Exists Error

If you get "Database already exists" error:

```bash
# Check existing databases
mysql -h mariadb -u root -p123 -e "SHOW DATABASES;"

# Drop the specific database if needed
mysql -h mariadb -u root -p123 -e "DROP DATABASE IF EXISTS _54cc49b9a1aab38b;"

# Recreate the site
bench new-site development.localhost --db-root-username=root --db-host=mariadb --db-type=mariadb --mariadb-user-host-login-scope=% --db-root-password=123 --admin-password=admin --force
```

### Port Already in Use

If port 8000 is already in use:

```bash
bench --site development.localhost start --port 8001
```

Then access via `http://development.localhost:8001`

### Redis Connection Issues

Check Redis connections:

```bash
redis-cli -h redis-cache ping
redis-cli -h redis-queue ping
```

Both should respond with "PONG"

### Migration Errors

If migration fails:

```bash
# Check migration status
bench --site development.localhost migrate --dry-run

# Reset migrations
bench --site development.localhost migrate --reset

# Run migrations again
bench --site development.localhost migrate
```

### Build Errors

If build fails:

```bash
# Clear cache and rebuild
bench --site development.localhost clear-cache
bench --site development.localhost build --force

# Check for missing dependencies
cd frappe-bench
pip install -r requirements.txt
npm install
```

### Permission Issues

If you encounter permission issues:

```bash
sudo chown -R $(whoami):$(whoami) frappe-bench/
```

## Development Commands

### Useful Bench Commands

```bash
# Check site status
bench --site development.localhost status

# Restart the site
bench --site development.localhost restart

# Clear cache
bench --site development.localhost clear-cache

# Update apps
bench update

# Install new app
bench get-app <app-name>

# Install app to site
bench --site development.localhost install-app <app-name>
```

### Logs and Debugging

```bash
# View site logs
bench --site development.localhost logs

# View worker logs
bench --site development.localhost worker --queue default

# Enable developer mode (if not already enabled)
bench --site development.localhost set-config developer_mode 1

# View detailed logs
bench --site development.localhost logs --follow
```

### Database Management

```bash
# Backup database
bench --site development.localhost backup

# Restore database
bench --site development.localhost restore <backup-file>

# Check database size
bench --site development.localhost mariadb --execute "SELECT table_schema AS 'Database', ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS 'Size (MB)' FROM information_schema.tables GROUP BY table_schema;"
```

## Site Configuration

### Common Configuration Changes

```bash
# Enable developer mode
bench --site development.localhost set-config developer_mode 1

# Set email settings
bench --site development.localhost set-config mail_server "smtp.gmail.com"
bench --site development.localhost set-config mail_port 587

# Configure file storage
bench --site development.localhost set-config file_storage_location "/home/frappe/frappe-bench/sites/development.localhost/private/files"
```

### Environment Variables

```bash
# Set environment variables
export FRAPPE_SITE=development.localhost
export FRAPPE_SITES_PATH=/workspace/development/frappe-bench/sites
```

## Debugging Setup

### Quick Debug Setup

1. **Install VS Code Extensions**:
   - Python (by Microsoft)
   - Python Debugger (by Microsoft)

2. **Debug Configuration**:
   - Your `.vscode/launch.json` is already configured with Frappe debug options
   - Press `F5` to start debugging
   - Select "Bench Web Server" to debug the web application

3. **Start Debugging**:
   ```bash
   # Set breakpoints in your code
   # Press F5 in VS Code
   # Select "Bench Web Server" from dropdown
   # Access http://development.localhost:8000
   ```

### Debug Options Available

- **Bench Web Server**: Debug web requests and API calls
- **Bench Workers**: Debug background jobs (short, default, long)
- **Debug Current File**: Debug individual Python scripts
- **Debug Custom App**: Debug Frappe console commands
- **Start All Services**: Launch web server and workers together

For detailed debugging instructions, see the [Debug Setup Guide](./debug_setup.md).

## Next Steps

1. **Customize your development environment**:
   - Modify `apps-example.json` to include additional apps
   - Update `installer.py` for custom configurations

2. **Start developing**:
   - Create custom apps: `bench new-app <app-name>`
   - Develop customizations in your apps
   - Use the Frappe framework documentation
   - Set up debugging for your custom code

3. **Production deployment**:
   - Follow Frappe's production deployment guide
   - Set up proper database backups
   - Configure SSL certificates

## Development Workflow

### Daily Development Commands

```bash
# Start your day
bench --site development.localhost start

# Make changes to your code
# ... edit files ...

# After making changes
bench --site development.localhost migrate
bench --site development.localhost build

# Check logs if needed
bench --site development.localhost logs --follow

# End of day
bench --site development.localhost stop
```

### Creating Custom Apps

```bash
# Create a new app
bench new-app my_custom_app

# Install it to your site
bench --site development.localhost install-app my_custom_app

# Start developing
cd frappe-bench/apps/my_custom_app
```

## Support

- **Frappe Documentation**: https://frappeframework.com/docs
- **ERPNext Documentation**: https://docs.erpnext.com
- **Community Forum**: https://discuss.frappe.io
- **GitHub Issues**: https://github.com/frappe/frappe/issues

---

**Frappe setup complete! Ready to start developing! 🚀**
