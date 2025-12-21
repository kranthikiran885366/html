# 🛠️ Setup Guide

> **Quick Links:** [README](README.md) • [API Docs](API-DOCS.md) • [Examples](EXAMPLES.md) • [Contributing](CONTRIBUTING.md)

This guide will help you set up the HTML Web APIs Demo Collection on your local machine or deploy it to various hosting platforms.

## 💻 System Requirements

### Minimum Requirements
- **Operating System:** Windows 10+, macOS 10.14+, or Linux (Ubuntu 18.04+)
- **Browser:** Chrome 90+, Firefox 88+, Safari 14+, or Edge 90+
- **JavaScript:** Enabled (required for all demos)
- **Storage:** ~50MB free space

### Recommended Setup
- **Code Editor:** VS Code, Sublime Text, or similar
- **Extensions:** Live Server (VS Code), HTML/CSS/JS support
- **Network:** Internet connection for external resources

## 🚀 Installation Methods

### Method 1: Direct Download (Easiest)

1. **Download the Project**
   ```bash
   # Option A: Clone with Git
   git clone <repository-url>
   cd html
   
   # Option B: Download ZIP
   # Download from GitHub > Code > Download ZIP
   # Extract to desired location
   ```

2. **Open in Browser**
   ```bash
   # Navigate to the html folder
   cd html
   
   # Double-click any .html file
   # OR right-click > Open with > Browser
   ```

3. **Start Exploring**
   - Begin with `web-storage.html` for basics
   - Try `drag-drop.html` for interactions
   - Explore `html-canvas.html` for graphics

### Method 2: Local Development Server (Recommended)

#### Using Python (Built-in)
```bash
# Python 3.x (recommended)
python -m http.server 8000

# Python 2.x (legacy)
python -m SimpleHTTPServer 8000

# Access at: http://localhost:8000
```

#### Using Node.js
```bash
# Install serve globally
npm install -g serve

# Start server
serve . -p 8000

# Or use npx (no installation)
npx serve . -p 8000
```

#### Using PHP
```bash
# PHP 5.4+
php -S localhost:8000

# Access at: http://localhost:8000
```

#### Using Live Server (VS Code)
1. Install "Live Server" extension
2. Right-click any HTML file
3. Select "Open with Live Server"
4. Auto-reload on file changes

### Method 3: Docker Container

```bash
# Create Dockerfile
cat > Dockerfile << EOF
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
EOF

# Build and run
docker build -t html-apis-demo .
docker run -p 8080:80 html-apis-demo

# Access at: http://localhost:8080
```

## 🔧 Development Environment Setup

### VS Code Configuration

1. **Install Recommended Extensions**
   ```json
   {
     "recommendations": [
       "ritwickdey.liveserver",
       "ms-vscode.vscode-html-languageservice",
       "bradlc.vscode-tailwindcss",
       "formulahendry.auto-rename-tag",
       "christian-kohler.path-intellisense"
     ]
   }
   ```

2. **Workspace Settings**
   ```json
   {
     "liveServer.settings.port": 8000,
     "liveServer.settings.root": "/",
     "html.format.indentInnerHtml": true,
     "html.format.wrapLineLength": 80
   }
   ```

### Browser Developer Tools

1. **Enable Developer Mode**
   - Chrome: F12 or Ctrl+Shift+I
   - Firefox: F12 or Ctrl+Shift+I
   - Safari: Cmd+Option+I (enable in Preferences first)
   - Edge: F12 or Ctrl+Shift+I

2. **Useful Panels**
   - **Console:** View logs and errors
   - **Network:** Monitor API calls
   - **Application:** Inspect storage data
   - **Performance:** Analyze performance

## 🔒 Security & Permissions

### File System Access

Some demos require specific permissions:

```bash
# Ensure files are readable
chmod 644 *.html *.css *.js

# Make directories accessible
chmod 755 images/
```

### Browser Permissions

1. **Location Services** (for geolocation.html)
   - Chrome: Settings > Privacy > Location
   - Firefox: Preferences > Privacy > Location
   - Safari: Preferences > Websites > Location

2. **Local File Access** (for file APIs)
   - Some browsers restrict local file access
   - Use a local server for full functionality

3. **Storage Permissions**
   - Usually granted automatically
   - Check browser storage settings if issues occur

## 🌐 Network Configuration

### CORS Considerations

```javascript
// Some APIs require same-origin or CORS headers
// Use local server to avoid CORS issues

// Example: Fetch API calls
fetch('/api/data')
  .then(response => response.json())
  .catch(error => console.error('CORS Error:', error));
```

### Firewall Settings

If using a local server:
```bash
# Allow port 8000 through firewall
# Windows
netsh advfirewall firewall add rule name="HTML Demos" dir=in action=allow protocol=TCP localport=8000

# macOS
sudo pfctl -f /etc/pf.conf

# Linux (ufw)
sudo ufw allow 8000
```

## 📱 Mobile Testing

### Local Network Access

1. **Find Your IP Address**
   ```bash
   # Windows
   ipconfig
   
   # macOS/Linux
   ifconfig
   ```

2. **Access from Mobile**
   ```
   # Replace with your IP
   http://192.168.1.100:8000
   ```

3. **Mobile-Specific Features**
   - Touch events work automatically
   - Geolocation requires HTTPS in production
   - Some APIs have mobile limitations

## 🔍 Troubleshooting

### Common Issues

#### ❌ **"File not found" errors**
```bash
# Check file paths and permissions
ls -la *.html

# Ensure you're in the correct directory
pwd
```

#### ❌ **CORS errors in console**
```bash
# Solution: Use a local server instead of file:// protocol
python -m http.server 8000
```

#### ❌ **APIs not working**
```javascript
// Check browser support
if ('geolocation' in navigator) {
  console.log('Geolocation supported');
} else {
  console.log('Geolocation not supported');
}
```

#### ❌ **Storage quota exceeded**
```javascript
// Clear storage if needed
localStorage.clear();
sessionStorage.clear();
```

#### ❌ **Worker scripts not loading**
```bash
# Ensure worker files are in the same directory
# Use relative paths: new Worker('./worker.js')
```

### Browser-Specific Issues

#### Chrome
- **Issue:** Local file restrictions
- **Solution:** Use `--allow-file-access-from-files` flag or local server

#### Firefox
- **Issue:** Mixed content warnings
- **Solution:** Enable mixed content in address bar shield icon

#### Safari
- **Issue:** Developer tools disabled
- **Solution:** Enable in Preferences > Advanced > Show Develop menu

#### Edge
- **Issue:** Legacy compatibility mode
- **Solution:** Ensure modern Edge (Chromium-based)

## 📊 Performance Optimization

### Local Development

```bash
# Enable gzip compression (nginx example)
gzip on;
gzip_types text/html text/css application/javascript;

# Use browser caching
<meta http-equiv="Cache-Control" content="max-age=3600">
```

### Resource Loading

```html
<!-- Preload critical resources -->
<link rel="preload" href="style.css" as="style">
<link rel="preload" href="main.js" as="script">

<!-- Lazy load images -->
<img src="image.jpg" loading="lazy" alt="Description">
```

## 🔄 Updates & Maintenance

### Keeping Up to Date

```bash
# Pull latest changes
git pull origin main

# Check for new demos
ls -la *.html | wc -l

# Update documentation
git log --oneline -10
```

### Browser Updates

- **Chrome:** Auto-updates enabled by default
- **Firefox:** Check Help > About Firefox
- **Safari:** Updates with macOS
- **Edge:** Auto-updates with Windows

## 👥 Multi-User Setup

### Shared Development

```bash
# Set up shared directory
sudo mkdir /var/www/html-demos
sudo chown -R www-data:www-data /var/www/html-demos
sudo chmod -R 755 /var/www/html-demos

# Copy files
cp -r . /var/www/html-demos/
```

### Team Collaboration

1. **Version Control**
   ```bash
   git init
   git add .
   git commit -m "Initial setup"
   git remote add origin <team-repo-url>
   git push -u origin main
   ```

2. **Code Standards**
   - Use consistent indentation (2 or 4 spaces)
   - Follow naming conventions
   - Add comments for complex logic
   - Test in multiple browsers

## 📚 Additional Resources

### Learning Materials
- [MDN Web APIs](https://developer.mozilla.org/en-US/docs/Web/API)
- [JavaScript.info](https://javascript.info/)
- [Web.dev](https://web.dev/)
- [Can I Use](https://caniuse.com/)

### Development Tools
- [VS Code](https://code.visualstudio.com/)
- [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools)
- [Firefox Developer Tools](https://developer.mozilla.org/en-US/docs/Tools)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)

### Testing Platforms
- [BrowserStack](https://www.browserstack.com/)
- [CrossBrowserTesting](https://crossbrowsertesting.com/)
- [LambdaTest](https://www.lambdatest.com/)

---

## ❓ Need Help?

- **🐛 Issues:** [Report bugs](../../issues)
- **💬 Discussions:** [Ask questions](../../discussions)
- **📚 Documentation:** [Browse guides](./)
- **🚀 Contributing:** [Contribution guide](CONTRIBUTING.md)

**Happy coding! 🎉**