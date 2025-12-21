# Deployment Guide

## Overview

This guide covers various deployment options for the HTML Web APIs Demo Project, from simple static hosting to advanced CI/CD setups.

## Quick Deployment Options

### 1. GitHub Pages (Recommended for demos)

**Setup:**
```bash
# Push to GitHub repository
git add .
git commit -m "Deploy to GitHub Pages"
git push origin main

# Enable GitHub Pages in repository settings
# Source: Deploy from a branch → main → / (root)
```

**Custom Domain (Optional):**
```bash
# Add CNAME file
echo "your-domain.com" > CNAME
git add CNAME
git commit -m "Add custom domain"
git push
```

**Access:** `https://username.github.io/repository-name`

### 2. Netlify

**Drag & Drop:**
1. Visit [netlify.com](https://netlify.com)
2. Drag project folder to deploy area
3. Get instant URL: `https://random-name.netlify.app`

**Git Integration:**
```bash
# Connect repository in Netlify dashboard
# Build settings:
# Build command: (leave empty)
# Publish directory: . (root)
```

**Custom Domain:**
```bash
# In Netlify dashboard:
# Site settings → Domain management → Add custom domain
```

### 3. Vercel

**CLI Deployment:**
```bash
npm i -g vercel
cd html
vercel --prod
```

**Git Integration:**
- Connect GitHub repository
- Auto-deploy on push to main branch
- Custom domains available

### 4. Firebase Hosting

**Setup:**
```bash
npm install -g firebase-tools
firebase login
firebase init hosting

# Select project or create new
# Public directory: . (current directory)
# Single-page app: No
# Overwrite index.html: No

firebase deploy
```

**Custom Domain:**
```bash
firebase hosting:channel:deploy production --expires 30d
```

## Advanced Deployment

### 1. Docker Container

**Dockerfile:**
```dockerfile
FROM nginx:alpine

# Copy HTML files
COPY . /usr/share/nginx/html

# Custom nginx config (optional)
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**nginx.conf (Optional):**
```nginx
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    
    server {
        listen 80;
        server_name localhost;
        
        location / {
            root /usr/share/nginx/html;
            index index.html;
            try_files $uri $uri/ =404;
        }
        
        # Security headers
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-XSS-Protection "1; mode=block" always;
    }
}
```

**Build & Run:**
```bash
docker build -t html-apis-demo .
docker run -p 8080:80 html-apis-demo
```

### 2. Kubernetes Deployment

**deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: html-apis-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: html-apis-demo
  template:
    metadata:
      labels:
        app: html-apis-demo
    spec:
      containers:
      - name: html-apis-demo
        image: html-apis-demo:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: html-apis-demo-service
spec:
  selector:
    app: html-apis-demo
  ports:
  - port: 80
    targetPort: 80
  type: LoadBalancer
```

**Deploy:**
```bash
kubectl apply -f deployment.yaml
kubectl get services
```

## CI/CD Pipeline

### GitHub Actions

**.github/workflows/deploy.yml:**
```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: |
        npm install -g html-validate
        npm install -g lighthouse-ci
    
    - name: Validate HTML
      run: html-validate *.html
    
    - name: Run Lighthouse CI
      run: lhci autorun
      env:
        LHCI_GITHUB_APP_TOKEN: ${{ secrets.LHCI_GITHUB_APP_TOKEN }}
    
    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      if: github.ref == 'refs/heads/main'
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: .
```

### Netlify Build

**netlify.toml:**
```toml
[build]
  publish = "."
  
[build.environment]
  NODE_VERSION = "18"

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "SAMEORIGIN"
    X-Content-Type-Options = "nosniff"
    X-XSS-Protection = "1; mode=block"
    Referrer-Policy = "strict-origin-when-cross-origin"

[[redirects]]
  from = "/api/*"
  to = "/.netlify/functions/:splat"
  status = 200
```

## Production Optimizations

### 1. Performance

**HTML Minification:**
```bash
npm install -g html-minifier
html-minifier --collapse-whitespace --remove-comments --minify-css --minify-js *.html
```

**Image Optimization:**
```bash
# Install imagemin
npm install -g imagemin-cli imagemin-webp imagemin-mozjpeg imagemin-pngquant

# Optimize images
imagemin images/*.jpg --out-dir=images/optimized --plugin=mozjpeg
imagemin images/*.png --out-dir=images/optimized --plugin=pngquant
```

**Gzip Compression:**
```nginx
# In nginx.conf
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml+rss application/json;
```

### 2. Security Headers

**Content Security Policy:**
```html
<meta http-equiv="Content-Security-Policy" content="
  default-src 'self';
  script-src 'self' 'unsafe-inline';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: blob:;
  connect-src 'self';
  font-src 'self';
  media-src 'self' blob:;
">
```

**Additional Headers:**
```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

### 3. Caching Strategy

**Service Worker (sw.js):**
```javascript
const CACHE_NAME = 'html-apis-demo-v1';
const urlsToCache = [
  '/',
  '/style.css',
  '/web-storage.html',
  '/web-workers.html',
  '/html-canvas.html',
  // Add all HTML files
];

self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => cache.addAll(urlsToCache))
  );
});

self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request)
      .then(response => response || fetch(event.request))
  );
});
```

**Register Service Worker:**
```html
<script>
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js');
}
</script>
```

## Monitoring & Analytics

### 1. Google Analytics

```html
<!-- Global site tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### 2. Performance Monitoring

```javascript
// Web Vitals
import {getCLS, getFID, getFCP, getLCP, getTTFB} from 'web-vitals';

getCLS(console.log);
getFID(console.log);
getFCP(console.log);
getLCP(console.log);
getTTFB(console.log);
```

### 3. Error Tracking

```javascript
// Simple error tracking
window.addEventListener('error', (e) => {
  console.error('Global error:', e.error);
  // Send to monitoring service
});

window.addEventListener('unhandledrejection', (e) => {
  console.error('Unhandled promise rejection:', e.reason);
  // Send to monitoring service
});
```

## Environment-Specific Configurations

### Development
```javascript
const config = {
  apiUrl: 'http://localhost:3000',
  debug: true,
  analytics: false
};
```

### Staging
```javascript
const config = {
  apiUrl: 'https://staging-api.example.com',
  debug: true,
  analytics: false
};
```

### Production
```javascript
const config = {
  apiUrl: 'https://api.example.com',
  debug: false,
  analytics: true
};
```

## Troubleshooting

### Common Issues

**HTTPS Required:**
- Many APIs require HTTPS in production
- Use Let's Encrypt for free SSL certificates
- Test locally with `mkcert` for HTTPS development

**CORS Issues:**
- Configure proper CORS headers
- Use same-origin for API calls when possible
- Consider proxy setup for development

**Mobile Compatibility:**
- Test on actual devices
- Use responsive design principles
- Consider touch interactions

### Performance Issues

**Large Bundle Size:**
- Minimize and compress assets
- Use lazy loading for images
- Implement code splitting

**Slow Loading:**
- Enable gzip compression
- Use CDN for static assets
- Optimize images and fonts

## Backup & Recovery

### Automated Backups
```bash
# Daily backup script
#!/bin/bash
DATE=$(date +%Y%m%d)
tar -czf "backup-$DATE.tar.gz" .
aws s3 cp "backup-$DATE.tar.gz" s3://your-backup-bucket/
```

### Version Control
```bash
# Tag releases
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0
```

## Support

For deployment issues:
- Check browser console for errors
- Verify all file paths are correct
- Test in multiple browsers
- Review server logs if applicable

Happy deploying! 🚀