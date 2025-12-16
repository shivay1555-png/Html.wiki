``<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>AI Image → Video → Voice</title>
  <style>
    body { background:#111; color:#fff; font-family:Arial; text-align:center; }
    textarea, input { width:90%; margin:10px; padding:10px; }
    button { padding:10px 20px; margin:10px; }
    img, video { max-width:90%; margin-top:15px; }
  </style>
</head>
<body>

<h2>AI Image → Video → Voice</h2>

<textarea id="prompt" placeholder="3D image prompt"></textarea>
<button onclick="generateImage()">Generate Image</button>
<br>
<img id="img" />

<hr>
<button onclick="imageToVideo()">Animate Video</button>
<br>
<video id="video" controls></video>

<hr>
<textarea id="voiceText" placeholder="Voice text"></textarea>
<button onclick="addVoice()">Add Voice</button>

<script>
async function generateImage() {
  const prompt = document.getElementById('prompt').value;
  const res = await fetch('/generate-image', {
    method:'POST', headers:{'Content-Type':'application/json'},
    body: JSON.stringify({prompt})
  });
  const data = await res.json();
  document.getElementById('img').src = data.image;
}

async function imageToVideo() {
  const res = await fetch('/image-to-video');
  const data = await res.json();
  document.getElementById('video').src = data.video;
}

async function addVoice() {
  const text = document.getElementById('voiceText').value;
  await fetch('/voice', {
    method:'POST', headers:{'Content-Type':'application/json'},
    body: JSON.stringify({text})
  });
  alert('Voice Generated');
}
</script>

</body>
</html>