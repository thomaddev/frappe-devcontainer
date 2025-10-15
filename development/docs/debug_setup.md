# Frappe Debug Setup Guide

This guide will walk you through setting up VS Code debugging for Frappe development, including web server, workers, and custom apps.

## Prerequisites

- VS Code with Python extension installed
- Frappe development environment set up (see [Frappe Setup Guide](./frappe_setup.md))
- Debugpy extension installed in VS Code

## Quick Setup (One Command)

If you want to get started quickly:

```bash
# Copy the example debug configuration
cp vscode-example/launch.json .vscode/launch.json

# Install required VS Code extensions (if not already installed)
# - Python (by Microsoft)
# - Python Debugger (by Microsoft)
```

Then press `F5` in VS Code and select "Bench Web Server" to start debugging!

## Step 1: Install Required VS Code Extensions

Install these extensions in VS Code:

1. **Python** (by Microsoft)
2. **Python Debugger** (by Microsoft) 
3. **Python Docstring Generator** (optional but helpful)

## Step 2: Create Debug Configuration

### 2.1 Create .vscode Directory

```bash
mkdir -p .vscode
```

### 2.2 Create launch.json

You can either copy from the example folder or create manually:

#### Copy from Example (Recommended)
```bash
# Copy the example launch.json to .vscode folder
cp vscode-example/launch.json .vscode/launch.json
```

## Step 3: Debug Configuration Explained

### 3.1 Bench Web Server
- **Purpose**: Debug the Frappe web server
- **Port**: 8000 (default)
- **Features**: Breakpoints in web requests, API calls, and server logic

### 3.2 Worker Configurations
- **Short Worker**: Handles quick tasks (email sending, notifications)
- **Default Worker**: Handles standard background jobs
- **Long Worker**: Handles time-intensive tasks (reports, data processing)

### 3.3 Custom App Debug
- **Purpose**: Debug custom app code and Frappe console commands
- **Use Case**: Testing custom functions and API endpoints

### 3.4 Compound Configurations
- **Start All Services**: Launches web server and workers simultaneously
- **Stop All**: Stops all debug sessions when one stops

## Step 4: Setting Up Debugging

### 4.1 Start Debugging Web Server

1. **Set Breakpoints**:
   - Open any Python file in your Frappe app
   - Click on the line number to set a breakpoint (red dot)
   - Or press `F9` on the current line

2. **Start Debug Session**:
   - Press `F5` or go to Run → Start Debugging
   - Select "Bench Web Server" from the dropdown
   - Wait for the server to start

3. **Access the Application**:
   - Open browser to `http://development.localhost:8000`
   - Trigger the code path with your breakpoint
   - Debugger will pause execution at the breakpoint

### 4.2 Debug Workers

1. **Set Breakpoints in Worker Code**:
   ```python
   # Example: In your custom app's hooks.py
   def before_save(doc, method):
       # Set breakpoint here
       import pdb; pdb.set_trace()  # Alternative to VS Code breakpoints
       print("Before save triggered")
   ```

2. **Start Worker Debug**:
   - Select "Bench Default Worker" from debug dropdown
   - Press `F5` to start
   - Trigger worker tasks to hit breakpoints

### 4.3 Debug Custom Apps

1. **Create Test Script**:
   ```python
   # test_debug.py
   import frappe
   
   def test_function():
       # Set breakpoint here
       doc = frappe.get_doc("User", "Administrator")
       print(doc.name)
   ```

2. **Debug the Script**:
   - Open the test file
   - Set breakpoints
   - Press `F5` and select "Debug Current Python File"

## Step 5: Debugging Techniques

### 5.1 Setting Breakpoints

```python
# Method 1: VS Code breakpoints (recommended)
def my_function():
    # Click on line number or press F9
    result = some_calculation()
    return result

# Method 2: Programmatic breakpoints
def my_function():
    import pdb; pdb.set_trace()  # Will pause execution
    result = some_calculation()
    return result

# Method 3: Conditional breakpoints
def my_function(user_id):
    # Right-click on breakpoint → Edit Breakpoint → Add condition
    # Condition: user_id == "Administrator"
    result = some_calculation()
    return result
```

### 5.2 Debug Console Commands

While debugging, use the Debug Console:

```python
# Inspect variables
frappe.get_all("User", limit=5)

# Execute Frappe commands
frappe.get_doc("User", "Administrator")

# Check current context
frappe.local.site
frappe.local.user
```

### 5.3 Watch Variables

1. **Add to Watch**:
   - Right-click on variable → "Add to Watch"
   - Or use the Watch panel

2. **Common Variables to Watch**:
   ```python
   # In web requests
   frappe.local.request
   frappe.local.form_dict
   frappe.local.user
   
   # In workers
   frappe.local.job
   frappe.local.task
   ```

## Step 6: Advanced Debugging

### 6.1 Debugging API Endpoints

```python
# In your custom app's API file
@frappe.whitelist()
def my_api_function():
    # Set breakpoint here
    data = frappe.get_all("User")
    return data
```

### 6.2 Debugging Hooks

```python
# In hooks.py
def before_save(doc, method):
    # Set breakpoint to debug document saves
    if doc.doctype == "User":
        # Debug user creation/modification
        pass
```

### 6.3 Debugging Client-Side Code

For JavaScript debugging:

1. **Set Breakpoints in Browser**:
   - Open Developer Tools (F12)
   - Go to Sources tab
   - Set breakpoints in JavaScript files

2. **Debug Frappe Client Code**:
   ```javascript
   // In your custom app's JS files
   frappe.ui.form.on('User', {
       refresh: function(frm) {
           // Set breakpoint here
           console.log('User form refreshed');
       }
   });
   ```

## Step 7: Debugging Best Practices

### 7.1 Performance Considerations

- **Use `justMyCode: false`** to debug into Frappe framework code
- **Disable reload** (`--noreload`) for consistent debugging
- **Use conditional breakpoints** to avoid unnecessary pauses

### 7.2 Debugging Tips

1. **Start Simple**: Begin with web server debugging
2. **Use Logging**: Combine debugging with logging for complex flows
3. **Test in Isolation**: Debug individual functions before full workflows
4. **Use Debug Console**: Execute commands during debugging sessions

### 7.3 Common Debug Scenarios

```python
# Debugging document creation
def before_insert(doc, method):
    # Set breakpoint here
    print(f"Creating {doc.doctype}: {doc.name}")

# Debugging API calls
@frappe.whitelist()
def debug_api():
    # Set breakpoint here
    return {"status": "success"}

# Debugging background jobs
def execute():
    # Set breakpoint here
    frappe.publish_realtime("progress", {"progress": 50})
```

## Troubleshooting Debug Issues

### Common Problems

1. **Debugger Won't Start**:
   ```bash
   # Check Python path
   which python3
   
   # Verify debugpy installation
   pip install debugpy
   ```

2. **Breakpoints Not Hit**:
   - Ensure code is actually executed
   - Check file paths match exactly
   - Verify `justMyCode: false` is set

3. **Port Conflicts**:
   ```bash
   # Check if port 8000 is in use
   netstat -tulpn | grep :8000
   
   # Use different port in launch.json
   "args": ["frappe", "serve", "--port", "8001", "--noreload", "--nothreading"]
   ```

## Next Steps

1. **Practice Debugging**: Start with simple breakpoints in web requests
2. **Debug Custom Apps**: Set up debugging for your custom applications
3. **Advanced Techniques**: Learn debugging workers and background jobs
4. **Performance Debugging**: Use profiling tools for performance analysis

## Support

- **VS Code Debugging**: https://code.visualstudio.com/docs/python/debugging
- **Python Debugpy**: https://github.com/microsoft/debugpy
- **Frappe Documentation**: https://frappeframework.com/docs

---

**Happy Debugging! 🐛🔍**
