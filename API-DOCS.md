# API Documentation

For setup instructions, see [SETUP.md](SETUP.md). For project overview, see [README.md](README.md). For code samples, see [EXAMPLES.md](EXAMPLES.md).

## Web Storage API

### localStorage Methods
- `setItem(key, value)` - Store data
- `getItem(key)` - Retrieve data
- `removeItem(key)` - Delete item
- `clear()` - Clear all data

### sessionStorage Methods
Same as localStorage but session-scoped.

**Example:**
```javascript
localStorage.setItem('user', JSON.stringify({name: 'John'}));
const user = JSON.parse(localStorage.getItem('user'));
```

## Web Workers API

### Creating Workers
```javascript
const worker = new Worker('worker.js');
worker.postMessage({command: 'start', data: payload});
worker.onmessage = (e) => console.log(e.data);
```

### Worker Script Structure
```javascript
self.onmessage = function(e) {
    const {command, data} = e.data;
    // Process data
    self.postMessage(result);
};
```

## Server-Sent Events API

### Client Connection
```javascript
const eventSource = new EventSource('/events');
eventSource.onmessage = (e) => console.log(e.data);
eventSource.addEventListener('custom', handler);
```

### Event Format
```
data: {"message": "Hello"}

event: custom
data: {"type": "notification"}
```

## Canvas API

### Basic Drawing
```javascript
const ctx = canvas.getContext('2d');
ctx.fillRect(x, y, width, height);
ctx.arc(x, y, radius, 0, 2 * Math.PI);
ctx.stroke();
```

## Geolocation API

### Get Position
```javascript
navigator.geolocation.getCurrentPosition(
    (position) => console.log(position.coords),
    (error) => console.error(error)
);
```

## Drag & Drop API

### Drop Zone Setup
```javascript
element.addEventListener('dragover', (e) => e.preventDefault());
element.addEventListener('drop', (e) => {
    e.preventDefault();
    const files = e.dataTransfer.files;
});
```

---

For more API usage examples, see [EXAMPLES.md](EXAMPLES.md).