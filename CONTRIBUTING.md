# Contributing Guide

## How to Contribute

We welcome contributions to improve the HTML Web APIs Demo Project! Here's how you can help:

## Getting Started

1. **Fork the Repository**
   ```bash
   git fork <repository-url>
   cd html
   ```

2. **Create a Branch**
   ```bash
   git checkout -b feature/new-api-demo
   ```

## Adding New API Demos

### File Structure
- Create new HTML files following the naming pattern: `api-name.html`
- Include comprehensive examples and explanations
- Add proper error handling and browser compatibility checks

### Code Standards

#### HTML Structure
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>API Name Demo</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>API Name Demo</h1>
        <!-- Content -->
    </div>
</body>
</html>
```

#### JavaScript Guidelines
- Use ES6+ features (const/let, arrow functions, async/await)
- Include comprehensive error handling
- Add progress indicators for long operations
- Provide clear user feedback
- Check browser compatibility before using APIs

#### CSS Guidelines
- Use existing CSS classes from `style.css`
- Follow responsive design principles
- Maintain consistent styling across demos

### Required Sections

Each demo should include:

1. **Information Box** - Explain the API purpose and features
2. **Browser Support Check** - Verify API availability
3. **Multiple Demos** - Show different use cases
4. **Error Handling** - Graceful failure handling
5. **Best Practices** - Usage recommendations

### Example Template

```html
<div class="info-box">
    <h3>About [API Name]</h3>
    <p>Brief description of the API and its capabilities.</p>
    <ul>
        <li><strong>Feature 1:</strong> Description</li>
        <li><strong>Feature 2:</strong> Description</li>
    </ul>
</div>

<div class="demo-section">
    <h2>Demo 1: Basic Usage</h2>
    <p>Description of what this demo shows.</p>
    
    <div class="button-group">
        <button onclick="demoFunction()">Action Button</button>
    </div>
    
    <div id="demoResults"></div>
</div>
```

## Documentation Updates

When adding new demos:

1. **Update README.md** - Add to features list and file structure
2. **Update API-DOCS.md** - Add API methods and examples
3. **Update EXAMPLES.md** - Add usage examples
4. **Update SETUP.md** - Add any new requirements

## Testing Guidelines

### Browser Testing
Test your demos in:
- Chrome (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest version)
- Edge (latest version)

### Feature Testing
- Verify all interactive elements work
- Test error scenarios
- Confirm responsive design
- Validate accessibility features

### Performance Testing
- Check for memory leaks
- Verify smooth animations
- Test with large datasets
- Monitor CPU usage

## Code Review Process

1. **Self Review**
   - Test all functionality
   - Check code formatting
   - Verify documentation updates
   - Run accessibility checks

2. **Submit Pull Request**
   - Clear description of changes
   - Reference any related issues
   - Include screenshots if applicable
   - List testing performed

3. **Review Criteria**
   - Code quality and standards
   - Browser compatibility
   - Documentation completeness
   - User experience

## API Priority List

High-priority APIs to implement:
- **Intersection Observer API** - Lazy loading, infinite scroll
- **Resize Observer API** - Element size monitoring
- **Payment Request API** - Web payments
- **Web Bluetooth API** - Device connectivity
- **Web USB API** - USB device access
- **Broadcast Channel API** - Cross-tab communication
- **Background Sync API** - Offline synchronization
- **Push API** - Web push notifications

## Bug Reports

When reporting bugs:
1. **Browser and version**
2. **Steps to reproduce**
3. **Expected vs actual behavior**
4. **Console errors (if any)**
5. **Screenshots (if helpful)**

## Feature Requests

For new features:
1. **Use case description**
2. **API documentation reference**
3. **Browser support status**
4. **Implementation complexity estimate**

## Style Guide

### Naming Conventions
- **Files:** `kebab-case.html`
- **Functions:** `camelCase`
- **Variables:** `camelCase`
- **Constants:** `UPPER_SNAKE_CASE`
- **CSS Classes:** `kebab-case`

### Comments
```javascript
// Single line comments for brief explanations

/**
 * Multi-line comments for function documentation
 * @param {string} param - Parameter description
 * @returns {boolean} Return value description
 */
```

### Error Handling
```javascript
try {
    // API usage
    const result = await someAPI();
    showSuccess('Operation completed');
} catch (error) {
    console.error('API Error:', error);
    showError(`Error: ${error.message}`);
}
```

## Resources

- [MDN Web APIs](https://developer.mozilla.org/en-US/docs/Web/API)
- [Can I Use](https://caniuse.com/) - Browser compatibility
- [Web.dev](https://web.dev/) - Best practices
- [W3C Specifications](https://www.w3.org/TR/)

## Questions?

Feel free to open an issue for:
- Implementation questions
- API clarifications
- Documentation improvements
- General project discussion

Thank you for contributing! 🚀