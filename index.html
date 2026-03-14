<!DOCTYPE html>
<html>
<head>
    <title>Class Presentation: Camera Access</title>
    <style>
        body { font-family: sans-serif; text-align: center; padding: 20px; }
        video, canvas { width: 100%; max-width: 400px; border: 2px solid #333; border-radius: 10px; }
        button { padding: 10px 20px; font-size: 16px; cursor: pointer; margin: 10px; }
    </style>
</head>
<body>
    <h2>Presentation Camera Tool</h2>
    <video id="video" autoplay playsinline></video>
    <br>
    <button id="start">1. Start Camera</button>
    <button id="snap">2. Take Photo</button>
    <br>
    <canvas id="canvas" style="display:none;"></canvas>
    <h3>Captured Image:</h3>
    <img id="photo" alt="The screen capture will appear here.">

    <script>
        const video = document.getElementById('video');
        const canvas = document.getElementById('canvas');
        const photo = document.getElementById('photo');
        const startBtn = document.getElementById('start');
        const snapBtn = document.getElementById('snap');

        // Request permission and start the stream
        startBtn.addEventListener('click', async () => {
            try {
                const stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: false });
                video.srcObject = stream;
            } catch (err) {
                console.error("Error accessing camera: ", err);
                alert("Camera access denied or not available.");
            }
        });

        // Capture a frame from the video
        snapBtn.addEventListener('click', () => {
            const context = canvas.getContext('2d');
            canvas.width = video.videoWidth;
            canvas.height = video.videoHeight;
            context.drawImage(video, 0, 0, canvas.width, canvas.height);
            
            const data = canvas.toDataURL('image/png');
            photo.setAttribute('src', data);
        });
    </script>
</body>
</html>
