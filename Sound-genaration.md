`<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>AI Voice Generator</title>

<style>
body{
  background:#0f172a;
  color:white;
  font-family:Arial;
  text-align:center;
  padding:20px;
}
textarea, select, button{
  width:95%;
  padding:12px;
  margin:10px 0;
  font-size:16px;
  border-radius:8px;
}
button{
  background:#22c55e;
  border:none;
  font-weight:bold;
  cursor:pointer;
}
</style>
</head>

<body>

<h2>🎤 AI Voice Generator (All Voices)</h2>

<textarea id="text" rows="4" placeholder="Text enter karo..."></textarea>

<select id="voiceSelect"></select>

<button onclick="speak()">🔊 Generate Voice</button>

<script>
let voices = [];

function loadVoices(){
  voices = speechSynthesis.getVoices();
  const select = document.getElementById("voiceSelect");
  select.innerHTML = "";

  voices.forEach((voice, i)=>{
    let option = document.createElement("option");
    option.value = i;
    option.text = voice.name + " | " + voice.lang;
    select.appendChild(option);
  });
}

speechSynthesis.onvoiceschanged = loadVoices;

function speak(){
  const text = document.getElementById("text").value;
  const voiceIndex = document.getElementById("voiceSelect").value;

  if(text === ""){
    alert("Text likho!");
    return;
  }

  let speech = new SpeechSynthesisUtterance(text);
  speech.voice = voices[voiceIndex];

  speech.rate = 1;    // speed
  speech.pitch = 1;   // pitch (child feel = 1.3)
  speech.volume = 1;

  speechSynthesis.speak(speech);
}
</script>

</body>
</html>`