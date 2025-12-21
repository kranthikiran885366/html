# Setup Guide

## Requirements

- Modern web browser (Chrome 60+, Firefox 55+, Safari 12+, Edge 79+)
- No server installation required
- JavaScript enabled

## Installation

1. **Clone/Download Project**
   ```bash
   git clone <repository-url>
   cd html
   ```

2. **Open Files**
   - Double-click any `.html` file
   - Or use browser: `File > Open > Select HTML file`

3. **Optional: Local Server**
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Node.js
   npx serve .
   
   # PHP
   php -S localhost:8000
   ```

## File Permissions

Ensure files have read permissions:
```bash
chmod 644 *.html *.css
```

## Browser Settings

- Enable JavaScript
- Allow local file access (for file APIs)
- Enable location services (for geolocation)

## Troubleshooting

**CORS Issues:** Use local server for fetch operations
**File Access:** Some APIs require HTTPS in production
**Storage Limits:** Browser storage ~5-10MB per origin

## Development

### Adding New Demos
1. Create new HTML file
2. Include base CSS: `<link rel="stylesheet" href="style.css">`
3. Follow existing code patterns
4. Update README.md

### Code Style
- Use ES6+ features
- Include error handling
- Add progress indicators
- Responsive design