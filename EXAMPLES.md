# Usage Examples

For API documentation, see [API-DOCS.md](API-DOCS.md). For setup and contributing, see [SETUP.md](SETUP.md).


## Web Storage Examples

### User Preferences
```javascript
// Save user settings
const settings = {theme: 'dark', lang: 'en'};
localStorage.setItem('userSettings', JSON.stringify(settings));

// Load settings
const saved = JSON.parse(localStorage.getItem('userSettings') || '{}');
```

### Session Data
```javascript
// Temporary cart data
sessionStorage.setItem('cart', JSON.stringify(cartItems));
```

## Web Workers Examples

### Heavy Computation
```javascript
// Main thread
const worker = new Worker('calc-worker.js');
worker.postMessage({numbers: [1,2,3,4,5]});
worker.onmessage = (e) => console.log('Result:', e.data);

// calc-worker.js
self.onmessage = function(e) {
    const sum = e.data.numbers.reduce((a,b) => a+b, 0);
    self.postMessage(sum);
};
```

### Image Processing
```javascript
// Send image data to worker
const imageData = canvas.getContext('2d').getImageData(0,0,w,h);
worker.postMessage({imageData, filter: 'grayscale'});
```

## Server-Sent Events Examples

### Live Updates
```javascript
const events = new EventSource('/live-data');
events.onmessage = (e) => {
    const data = JSON.parse(e.data);
    updateUI(data);
};
```

### Custom Events
```javascript
events.addEventListener('notification', (e) => {
    showNotification(JSON.parse(e.data));
});
```

## Canvas Examples

### Drawing Shapes
```javascript
const ctx = canvas.getContext('2d');

// Rectangle
ctx.fillStyle = '#ff0000';
ctx.fillRect(10, 10, 100, 50);

// Circle
ctx.beginPath();
ctx.arc(75, 75, 50, 0, 2 * Math.PI);
ctx.fill();
```

### Animation
```javascript
function animate() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    // Draw frame
    requestAnimationFrame(animate);
}
animate();
```

## Geolocation Examples

### Current Position
```javascript
navigator.geolocation.getCurrentPosition(
    (pos) => {
        const {latitude, longitude} = pos.coords;
        showMap(latitude, longitude);
    },
    (err) => console.error('Location error:', err)
);
```

### Watch Position
```javascript
const watchId = navigator.geolocation.watchPosition(updateLocation);
// Later: navigator.geolocation.clearWatch(watchId);
```

## Drag & Drop Examples

### File Upload
```javascript
dropZone.addEventListener('drop', (e) => {
    e.preventDefault();
    const files = Array.from(e.dataTransfer.files);
    files.forEach(processFile);
});
```

### Sortable Lists
```javascript
item.addEventListener('dragstart', (e) => {
    e.dataTransfer.setData('text/plain', item.id);
});
```