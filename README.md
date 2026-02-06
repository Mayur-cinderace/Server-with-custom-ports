# Mini Node.js Projects

A collection of three mini Node.js projects demonstrating core concepts like event handling, HTTP servers, and file I/O operations.

## Projects

### 1. Event Logger (`eventlogger/`)

A memory monitoring logger that tracks system memory usage and logs it to a file.

**Features:**
- Monitors memory usage every 5 seconds
- Uses Node.js EventEmitter for event-driven architecture
- Logs timestamped entries to `logFile.txt`
- Displays percentage of total system memory in use

**Usage:**
```bash
cd eventlogger
node logger.js
```

**Files:**
- `logger.js` - Main application file
- `logFile.txt` - Log output file

---

### 2. Nginx Server (`nginx/`)

A lightweight HTTP server that serves static HTML, CSS, and JavaScript files.

**Features:**
- Customizable port via command-line argument
- Serves HTML files with proper MIME types
- Default index file serving on root path
- 404 error handling for missing files

**Usage:**
```bash
cd nginx
node server.js 3000
```
Replace `3000` with your desired port number.

**Files:**
- `server.js` - HTTP server implementation
- `index.html` - Home page
- `hero.html` - Hero section page
- `navbar.html` - Navigation bar component

---

### 3. Todo Manager (`todo/`)

A command-line task manager for adding, listing, and removing tasks.

**Features:**
- Add new tasks
- List all tasks with numbering
- Remove tasks by index
- Persistent storage in JSON format

**Usage:**
```bash
cd todo

# Add a task
node todo.js add "Buy groceries"

# List all tasks
node todo.js list

# Remove a task (by index number)
node todo.js remove 1
```

**Files:**
- `todo.js` - CLI application
- `tasks.json` - Task storage file

---

## Requirements

- Node.js (v12 or higher)
- npm (if installing dependencies)

## Getting Started

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Mayur-cinderace/Mini-Node-js-projects.git
   cd Mini-Node-js-projects
   ```

2. Navigate to the project of your choice and follow its specific usage instructions above.

## Author

[Mayur-cinderace](https://github.com/Mayur-cinderace)

## License

MIT (or specify your preferred license)
