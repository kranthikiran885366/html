# Setup Guide

For a full project overview, see [README.md](README.md). For API usage, see [API-DOCS.md](API-DOCS.md). For code samples, see [EXAMPLES.md](EXAMPLES.md).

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
1. Create a new HTML file for your demo.
2. Include base CSS: `<link rel="stylesheet" href="style.css">`
3. Follow existing code and folder structure.
4. Update [README.md](README.md) and [EXAMPLES.md](EXAMPLES.md) with your new demo.

### Code Style
- Use ES6+ features
- Include error handling and comments
- Add progress indicators where needed
- Ensure responsive design

### Contributing
Contributions are welcome! Please fork the repository, create a feature branch, and submit a pull request. For major changes, open an issue first to discuss what you would like to change.