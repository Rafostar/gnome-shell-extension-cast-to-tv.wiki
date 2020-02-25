```javascript
const http = require('http');

const postData = {
  selection: {
    streamType: 'VIDEO',
    transcodeAudio: false,
    subsPath: "",
    filePath: "/path/to/first_video.mp4"
  },
  playlist: [
    "/path/to/first_video.mp4",
    "/path/to/second_video.mp4"
  ]
};

const options = {
  host: '127.0.0.1',
  port: 4000,
  path: '/temp/playback-data',
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  }
};

var req = http.request(options);
req.write(JSON.stringify(postData));
req.end();
```