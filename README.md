
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>STARK INDUSTRIES | JARVIS</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;background:#050b12;color:#d9faff;
 font-family:Arial,sans-serif;overflow-x:hidden;
 background-image:
 radial-gradient(circle at center,#102b3b 0%,#050b12 65%);
}
header{
 text-align:center;padding:20px 10px;
 border-bottom:1px solid #16bfe0;
 letter-spacing:4px;color:#36dfff;
 text-shadow:0 0 12px #00cfff;
}
header h2{margin:0;font-size:22px}
header small{letter-spacing:3px;color:#8bb8c4}
.container{max-width:500px;margin:auto;padding:16px}
.status{
 display:flex;justify-content:space-between;
 color:#62d9ee;font-size:12px;margin:10px 0 20px;
}
.reactor{
 width:190px;height:190px;margin:25px auto;
 border:3px solid #25dfff;border-radius:50%;
 display:flex;align-items:center;justify-content:center;
 box-shadow:0 0 20px #00cfff,inset 0 0 25px #00cfff;
 animation:pulse 2s infinite;
 position:relative;
}
.reactor:before{
 content:"";position:absolute;width:145px;height:145px;
 border:2px dashed #8aefff;border-radius:50%;
 animation:spin 12s linear infinite;
}
.core{
 width:85px;height:85px;border-radius:50%;
 background:radial-gradient(circle,#fff,#00cfff 45%,#08728f);
 box-shadow:0 0 35px #00dfff;
}
@keyframes pulse{
 50%{box-shadow:0 0 40px #00cfff,inset 0 0 35px #00cfff}
}
@keyframes spin{to{transform:rotate(360deg)}}
.panel{
 border:1px solid #147b96;border-radius:12px;
 padding:15px;margin:14px 0;
 background:#071722dd;box-shadow:0 0 12px #063c50;
}
.panel h3{color:#39dfff;font-size:14px;letter-spacing:2px}
#reply{min-height:55px;line-height:1.5;color:#fff}
input{
 width:100%;padding:14px;background:#06121c;
 border:1px solid #1ca9c5;border-radius:8px;
 color:white;font-size:15px;outline:none;
}
button{
 border:1px solid #28cbea;background:#082b3b;
 color:#bff7ff;padding:13px;border-radius:8px;
 font-weight:bold;cursor:pointer;
}
button:active{background:#087d9c}
.controls{display:flex;gap:9px;margin-top:10px}
.controls button{flex:1}
.mic{
 display:block;width:100%;margin-top:12px;
 padding:16px;background:#06384b;
 font-size:16px;letter-spacing:2px;
}
footer{text-align:center;color:#52818d;font-size:11px;padding:20px}
</style>
</head>

<body>
<header>
 <h2>STARK INDUSTRIES</h2>
 <small>PERSONAL AI ASSISTANT</small>
</header>

<div class="container">

 <div class="status">
  <span>● SYSTEM ONLINE</span>
  <span id="clock">--:--:--</span>
 </div>

 <div class="reactor"><div class="core"></div></div>

 <div class="panel">
  <h3>JARVIS STATUS</h3>
  <div id="reply">Namaste Naitik! Main JARVIS hoon. Aapka system ready hai. Bataiye, main aapki kya help kar sakti hoon?</div>
 </div>

 <div class="panel">
  <h3>COMMAND CENTER</h3>
  <input id="command" placeholder="Yahan command likho...">
  <div class="controls">
   <button onclick="sendCommand()">SEND</button>
   <button onclick="clearChat()">CLEAR</button>
  </div>
  <button class="mic" onclick="listen()">🎙 VOICE COMMAND</button>
 </div>

 <div class="panel">
  <h3>SYSTEM DIAGNOSTICS</h3>
  <p>AI CORE: <span style="color:#39ff9b">ACTIVE</span></p>
  <p>VOICE SYSTEM: <span style="color:#39ff9b">READY</span></p>
  <p>INTERFACE: <span style="color:#39ff9b">ONLINE</span></p>
  <p>MODE: PERSONAL ASSISTANT</p>
 </div>

 <footer>STARK INDUSTRIES © 2026 | CREATED FOR NAITIK</footer>
</div>

<script>
const replyBox=document.getElementById("reply");

function speak(text){
 replyBox.innerText=text;
 const speech=new SpeechSynthesisUtterance(text);
 speech.lang="hi-IN";
 speech.rate=0.95;
 speech.pitch=1.15;

 const voices=speechSynthesis.getVoices();
 const hindiVoice=voices.find(v=>
  v.lang.toLowerCase().includes("hi") &&
  /female|woman|heera|kalpana/i.test(v.name)
 );
 const anyHindi=voices.find(v=>
  v.lang.toLowerCase().includes("hi")
 );

 if(hindiVoice) speech.voice=hindiVoice;
 else if(anyHindi) speech.voice=anyHindi;

 speechSynthesis.cancel();
 speechSynthesis.speak(speech);
}

function sendCommand(){
 const input=document.getElementById("command");
 const cmd=input.value.trim().toLowerCase();
 if(!cmd)return;

 let answer="Sorry Naitik, ye command abhi mere demo system mein available nahi hai.";

 if(cmd.includes("hello")||cmd.includes("namaste"))
  answer="Namaste Naitik! Main JARVIS hoon. Aapka din kaisa ja raha hai?";

 else if(cmd.includes("naam")||cmd.includes("who are you"))
  answer="Main JARVIS hoon, aapki personal AI assistant. Stark Industries system mein aapka swagat hai.";

 else if(cmd.includes("time")||cmd.includes("samay"))
  answer="Abhi ka time hai "+new Date().toLocaleTimeString("en-IN");

 else if(cmd.includes("date")||cmd.includes("tarikh"))
  answer="Aaj ki date hai "+new Date().toLocaleDateString("en-IN");

 else if(cmd.includes("youtube"))
  {answer="YouTube open kar rahi hoon.";window.open("https://youtube.com","_blank");}

 else if(cmd.includes("google"))
  {answer="Google open kar rahi hoon.";window.open("https://google.com","_blank");}

 else if(cmd.includes("thank"))
  answer="Aapka welcome Naitik! Main hamesha help ke liye ready hoon.";

 else if(cmd.includes("how are you")||cmd.includes("kaisi ho"))
  answer="Main bilkul ready hoon Naitik! Aapka next command kya hai?";

 else if(cmd.includes("goodbye")||cmd.includes("band"))
  answer="Theek hai Naitik. JARVIS standby mode mein ja rahi hai.";

 speak(answer);
 input.value="";
}

function listen(){
 const Recognition=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!Recognition){
  speak("Sorry Naitik, aapke browser mein voice recognition support nahi hai. Aap Chrome mein try kar sakte hain.");
  return;
 }
 const recognition=new Recognition();
 recognition.lang="hi-IN";
 recognition.interimResults=false;

 recognition.onstart=()=>replyBox.innerText="Listening... Boliye Naitik.";
 recognition.onresult=(event)=>{
  document.getElementById("command").value=
   event.results[0][0].transcript;
  sendCommand();
 };
 recognition.onerror=()=>speak("Voice command mein problem aa gayi. Microphone permission check kijiye.");
 recognition.start();
}

function clearChat(){
 document.getElementById("command").value="";
 replyBox.innerText="System clear ho gaya Naitik. Main ready hoon.";
}

function updateClock(){
 document.getElementById("clock").innerText=
 new Date().toLocaleTimeString("en-IN");
}
setInterval(updateClock,1000);
updateClock();

speechSynthesis.onvoiceschanged=()=>speechSynthesis.getVoices();
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>STARK INDUSTRIES | JARVIS</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;background:#050b12;color:#d9faff;
 font-family:Arial,sans-serif;overflow-x:hidden;
 background-image:
 radial-gradient(circle at center,#102b3b 0%,#050b12 65%);
}
header{
 text-align:center;padding:20px 10px;
 border-bottom:1px solid #16bfe0;
 letter-spacing:4px;color:#36dfff;
 text-shadow:0 0 12px #00cfff;
}
header h2{margin:0;font-size:22px}
header small{letter-spacing:3px;color:#8bb8c4}
.container{max-width:500px;margin:auto;padding:16px}
.status{
 display:flex;justify-content:space-between;
 color:#62d9ee;font-size:12px;margin:10px 0 20px;
}
.reactor{
 width:190px;height:190px;margin:25px auto;
 border:3px solid #25dfff;border-radius:50%;
 display:flex;align-items:center;justify-content:center;
 box-shadow:0 0 20px #00cfff,inset 0 0 25px #00cfff;
 animation:pulse 2s infinite;
 position:relative;
}
.reactor:before{
 content:"";position:absolute;width:145px;height:145px;
 border:2px dashed #8aefff;border-radius:50%;
 animation:spin 12s linear infinite;
}
.core{
 width:85px;height:85px;border-radius:50%;
 background:radial-gradient(circle,#fff,#00cfff 45%,#08728f);
 box-shadow:0 0 35px #00dfff;
}
@keyframes pulse{
 50%{box-shadow:0 0 40px #00cfff,inset 0 0 35px #00cfff}
}
@keyframes spin{to{transform:rotate(360deg)}}
.panel{
 border:1px solid #147b96;border-radius:12px;
 padding:15px;margin:14px 0;
 background:#071722dd;box-shadow:0 0 12px #063c50;
}
.panel h3{color:#39dfff;font-size:14px;letter-spacing:2px}
#reply{min-height:55px;line-height:1.5;color:#fff}
input{
 width:100%;padding:14px;background:#06121c;
 border:1px solid #1ca9c5;border-radius:8px;
 color:white;font-size:15px;outline:none;
}
button{
 border:1px solid #28cbea;background:#082b3b;
 color:#bff7ff;padding:13px;border-radius:8px;
 font-weight:bold;cursor:pointer;
}
button:active{background:#087d9c}
.controls{display:flex;gap:9px;margin-top:10px}
.controls button{flex:1}
.mic{
 display:block;width:100%;margin-top:12px;
 padding:16px;background:#06384b;
 font-size:16px;letter-spacing:2px;
}
footer{text-align:center;color:#52818d;font-size:11px;padding:20px}
</style>
</head>

<body>
<header>
 <h2>STARK INDUSTRIES</h2>
 <small>PERSONAL AI ASSISTANT</small>
</header>

<div class="container">

 <div class="status">
  <span>● SYSTEM ONLINE</span>
  <span id="clock">--:--:--</span>
 </div>

 <div class="reactor"><div class="core"></div></div>

 <div class="panel">
  <h3>JARVIS STATUS</h3>
  <div id="reply">Namaste Naitik! Main JARVIS hoon. Aapka system ready hai. Bataiye, main aapki kya help kar sakti hoon?</div>
 </div>

 <div class="panel">
  <h3>COMMAND CENTER</h3>
  <input id="command" placeholder="Yahan command likho...">
  <div class="controls">
   <button onclick="sendCommand()">SEND</button>
   <button onclick="clearChat()">CLEAR</button>
  </div>
  <button class="mic" onclick="listen()">🎙 VOICE COMMAND</button>
 </div>

 <div class="panel">
  <h3>SYSTEM DIAGNOSTICS</h3>
  <p>AI CORE: <span style="color:#39ff9b">ACTIVE</span></p>
  <p>VOICE SYSTEM: <span style="color:#39ff9b">READY</span></p>
  <p>INTERFACE: <span style="color:#39ff9b">ONLINE</span></p>
  <p>MODE: PERSONAL ASSISTANT</p>
 </div>

 <footer>STARK INDUSTRIES © 2026 | CREATED FOR NAITIK</footer>
</div>

<script>
const replyBox=document.getElementById("reply");

function speak(text){
 replyBox.innerText=text;
 const speech=new SpeechSynthesisUtterance(text);
 speech.lang="hi-IN";
 speech.rate=0.95;
 speech.pitch=1.15;

 const voices=speechSynthesis.getVoices();
 const hindiVoice=voices.find(v=>
  v.lang.toLowerCase().includes("hi") &&
  /female|woman|heera|kalpana/i.test(v.name)
 );
 const anyHindi=voices.find(v=>
  v.lang.toLowerCase().includes("hi")
 );

 if(hindiVoice) speech.voice=hindiVoice;
 else if(anyHindi) speech.voice=anyHindi;

 speechSynthesis.cancel();
 speechSynthesis.speak(speech);
}

function sendCommand(){
 const input=document.getElementById("command");
 const cmd=input.value.trim().toLowerCase();
 if(!cmd)return;

 let answer="Sorry Naitik, ye command abhi mere demo system mein available nahi hai.";

 if(cmd.includes("hello")||cmd.includes("namaste"))
  answer="Namaste Naitik! Main JARVIS hoon. Aapka din kaisa ja raha hai?";

 else if(cmd.includes("naam")||cmd.includes("who are you"))
  answer="Main JARVIS hoon, aapki personal AI assistant. Stark Industries system mein aapka swagat hai.";

 else if(cmd.includes("time")||cmd.includes("samay"))
  answer="Abhi ka time hai "+new Date().toLocaleTimeString("en-IN");

 else if(cmd.includes("date")||cmd.includes("tarikh"))
  answer="Aaj ki date hai "+new Date().toLocaleDateString("en-IN");

 else if(cmd.includes("youtube"))
  {answer="YouTube open kar rahi hoon.";window.open("https://youtube.com","_blank");}

 else if(cmd.includes("google"))
  {answer="Google open kar rahi hoon.";window.open("https://google.com","_blank");}

 else if(cmd.includes("thank"))
  answer="Aapka welcome Naitik! Main hamesha help ke liye ready hoon.";

 else if(cmd.includes("how are you")||cmd.includes("kaisi ho"))
  answer="Main bilkul ready hoon Naitik! Aapka next command kya hai?";

 else if(cmd.includes("goodbye")||cmd.includes("band"))
  answer="Theek hai Naitik. JARVIS standby mode mein ja rahi hai.";

 speak(answer);
 input.value="";
}

function listen(){
 const Recognition=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!Recognition){
  speak("Sorry Naitik, aapke browser mein voice recognition support nahi hai. Aap Chrome mein try kar sakte hain.");
  return;
 }
 const recognition=new Recognition();
 recognition.lang="hi-IN";
 recognition.interimResults=false;

 recognition.onstart=()=>replyBox.innerText="Listening... Boliye Naitik.";
 recognition.onresult=(event)=>{
  document.getElementById("command").value=
   event.results[0][0].transcript;
  sendCommand();
 };
 recognition.onerror=()=>speak("Voice command mein problem aa gayi. Microphone permission check kijiye.");
 recognition.start();
}

function clearChat(){
 document.getElementById("command").value="";
 replyBox.innerText="System clear ho gaya Naitik. Main ready hoon.";
}

function updateClock(){
 document.getElementById("clock").innerText=
 new Date().toLocaleTimeString("en-IN");
}
setInterval(updateClock,1000);
updateClock();

speechSynthesis.onvoiceschanged=()=>speechSynthesis.getVoices();
</script>
</body>
</html>
