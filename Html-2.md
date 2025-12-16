const express = require('express');
const fetch = require('node-fetch');
const fs = require('fs');
const app = express();

app.use(express.json());
app.use(express.static(__dirname));

// IMAGE GENERATION
app.post('/generate-image', async (req, res) => {
  const prompt = req.body.prompt;

  const response = await fetch(
    'https://api-inference.huggingface.co/models/stabilityai/stable-diffusion-xl-base-1.0',
    {
      method: 'POST',
      headers: {
        'Authorization': 'Bearer YOUR_HF_TOKEN',
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ inputs: prompt })
    }
  );

  const buffer = await response.arrayBuffer();
  const base64 = Buffer.from(buffer).toString('base64');
  res.json({ image: `data:image/png;base64,${base64}` });
});

// IMAGE TO VIDEO (DUMMY)
app.get('/image-to-video', (req, res) => {
  res.json({ video: 'sample.mp4' });
});

// VOICE (TEXT ONLY PLACEHOLDER)
app.post('/voice', (req, res) => {
  const text = req.body.text;
  fs.writeFileSync('voice.txt', text);
  res.json({ success: true });
});

app.listen(3000, ()=>console.log('Server running on 3000'));