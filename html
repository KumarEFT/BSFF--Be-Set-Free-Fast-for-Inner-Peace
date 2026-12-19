
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#e8eee5">
<title>Inner Peace – BSFF</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#edf1e9;
 color:#344638;
}
header{
 text-align:center;
 padding:30px 15px 22px;
 background:linear-gradient(145deg,#dce9dc,#f3eee8);
}
.logo{font-size:38px}
h1{font-family:Georgia,serif;font-size:32px;margin:8px 0}
.tagline{letter-spacing:3px;font-size:11px;color:#718574}
main{max-width:520px;margin:auto;padding:18px}
.card{
 background:#fff;
 border-radius:22px;
 padding:21px;
 margin-bottom:17px;
 box-shadow:0 5px 20px #52634b12;
}
h2{font-family:Georgia,serif;font-size:22px;margin:4px 0 12px}
p{line-height:1.6;color:#69766b}
.hero{
 background:linear-gradient(150deg,#c8d9c7,#e9e5d8);
 text-align:center;
 padding:28px 18px;
 border-radius:22px;
 margin-bottom:17px;
}
.hero .flower{font-size:55px}
button{
 border:0;
 border-radius:30px;
 padding:13px 20px;
 background:#647e68;
 color:white;
 font-size:14px;
 font-weight:bold;
 cursor:pointer;
 margin:4px;
}
button.secondary{background:#e8eee6;color:#405b45}
button:disabled{opacity:.5}
input,select{
 width:100%;
 padding:13px;
 border:1px solid #d5dfd4;
 border-radius:12px;
 background:#fafbf9;
 color:#344638;
 font-size:16px;
 margin:8px 0 14px;
}
label{font-size:14px;font-weight:bold}
.rating{display:flex;justify-content:space-between;gap:5px}
.rating button{flex:1;padding:12px 2px;margin:3px;background:#e8eee6;color:#425a45}
.rating button.selected{background:#647e68;color:white}
#status{
 padding:13px;
 background:#f1f5ef;
 border-radius:12px;
 min-height:45px;
 text-align:center;
 color:#526b56;
 margin:15px 0;
}
footer{text-align:center;font-size:12px;color:#829084;padding:20px}
.hidden{display:none}
</style>
</head>
<body>

<header>
 <div class="logo">🌿</div>
 <h1>Inner Peace</h1>
 <div class="tagline">RELEASE · RELAX · RENEW</div>
</header>

<main>

<section class="hero">
 <div class="flower">🪷</div>
 <h2>A gentle moment for yourself</h2>
 <p>Slow down. Breathe. Let yourself rest.</p>
 <button onclick="showSection('relax')">Begin Relaxation</button>
</section>

<section class="card">
 <h2>🌸 How are you feeling?</h2>
 <p>Take a moment to check in with yourself.</p>
 <label>Choose a feeling</label>
 <select id="feeling">
  <option>Anxious</option>
  <option>Stressed</option>
  <option>Worried</option>
  <option>Overthinking</option>
  <option>Fearful</option>
  <option>Angry</option>
  <option>Sad</option>
  <option>Emotionally tired</option>
  <option>Relaxed</option>
 </select>
 <label>How intense does it feel? (1–10)</label>
 <div class="rating" id="ratings"></div>
 <button onclick="saveCheckin()">Save check-in</button>
 <p id="checkinMessage"></p>
</section>

<section class="card" id="relax">
 <h2>🕊️ Your guided relaxation</h2>
 <p>Choose a cue word that feels comforting to you.</p>
 <label>My personal cue word</label>
 <input id="cue" value="Calm" maxlength="25">
 <label>Voice</label>
 <select id="voiceChoice">
  <option value="female">Warm female voice (if available)</option>
  <option value="any">Any available voice</option>
 </select>
 <p>Find a comfortable position. When you're ready, begin.</p>
 <div id="status">Your relaxation guide is ready 🌿</div>
 <button onclick="startSession()">▶ Begin session</button>
 <button class="secondary" onclick="pauseSpeech()">Pause</button>
 <button class="secondary" onclick="resumeSpeech()">Resume</button>
 <button class="secondary" onclick="stopSpeech()">Stop</button>
 <button class="secondary" onclick="repeatSession()">Restart</button>
</section>

<section class="card">
 <h2>🌙 Bedtime relaxation</h2>
 <p>A gentle reminder to put the day aside and allow yourself to rest.</p>
 <button onclick="startBedtime()">Start bedtime guide</button>
</section>

<section class="card">
 <h2>🌷 My progress</h2>
 <p>Your saved emotional check-ins stay on this device.</p>
 <div id="history">No check-ins recorded yet.</div>
</section>

<section class="card">
 <h2>About this practice</h2>
 <p>This app offers gentle relaxation and cue-word exercises inspired by BSFF concepts. These introductory exercises are not the complete original BSFF protocol and are not a substitute for professional mental health care.</p>
</section>

</main>

<footer>
Take your time. Be gentle with yourself. ❤️
</footer>

<script>
let selectedRating=5;
let lastScript=[];

const ratings=document.getElementById("ratings");
for(let i=1;i<=10;i++){
 let b=document.createElement("button");
 b.textContent=i;
 b.onclick=()=>{
  selectedRating=i;
  document.querySelectorAll(".rating button").forEach(x=>x.classList.remove("selected"));
  b.classList.add("selected");
 };
 if(i===5)b.classList.add("selected");
 ratings.appendChild(b);
}

function showSection(id){
 document.getElementById(id).scrollIntoView({behavior:"smooth"});
}

function saveCheckin(){
 let feeling=document.getElementById("feeling").value;
 let data=JSON.parse(localStorage.getItem("innerPeace")||"[]");
 data.unshift({feeling,rating:selectedRating,date:new Date().toLocaleString()});
 localStorage.setItem("innerPeace",JSON.stringify(data));
 document.getElementById("checkinMessage").textContent="Your check-in has been saved. Thank you for taking a moment for yourself.";
 showHistory();
}

function showHistory(){
 let data=JSON.parse(localStorage.getItem("innerPeace")||"[]");
 document.getElementById("history").innerHTML=data.length?
 data.slice(0,8).map(x=>"<p>🌿 "+x.feeling+" — "+x.rating+"/10<br><small>"+x.date+"</small></p>").join(""):
 "No check-ins recorded yet.";
}
showHistory();

function speak(text){
 if(!("speechSynthesis" in window)){
  document.getElementById("status").textContent="Voice playback is not supported by this browser.";
  return;
 }
 speechSynthesis.cancel();
 let utterance=new SpeechSynthesisUtterance(text);
 utterance.rate=0.82;
 utterance.pitch=1.03;
 utterance.volume=1;
 let voices=speechSynthesis.getVoices();
 let female=voices.find(v=>/female|samantha|victoria|zira|karen|moira|tessa/i.test(v.name));
 if(document.getElementById("voiceChoice").value==="female"&&female){
  utterance.voice=female;
 }else{
  utterance.voice=voices.find(v=>v.lang.startsWith("en"))||null;
 }
 utterance.onstart=()=>document.getElementById("status").textContent="Your guide is speaking… 🌸";
 utterance.onend=()=>document.getElementById("status").textContent="Beautiful. Take a peaceful moment.";
 utterance.onerror=()=>document.getElementById("status").textContent="Voice playback stopped. Please try again.";
 speechSynthesis.speak(utterance);
}

function startSession(){
 let cue=document.getElementById("cue").value.trim()||"Calm";
 lastScript=[
 "Welcome to Inner Peace. Find a comfortable position. Allow your hands to rest gently.",
 "Take a slow breath in. And gently breathe out. There is nothing you need to accomplish right now.",
 "Soften your forehead. Relax your jaw. Allow your shoulders to become heavy. Let your body settle.",
 "Now gently notice how you are feeling. You do not need to fight the feeling or understand everything about it.",
 "If it feels comfortable, say quietly to yourself: I acknowledge how I feel, and I can treat myself with kindness.",
 "Choose your personal cue word. Your word is "+cue+".",
 "As you breathe in, gently notice your body. As you breathe out, say "+cue+". Let this word remind you to pause, breathe and soften.",
 "Repeat gently. "+cue+". I am giving myself permission to rest. "+cue+". I can take this moment one breath at a time.",
 "You do not need to force a change. Simply notice whether your body feels a little more comfortable.",
 "Take one final slow breath. When you are ready, gently open your eyes. Welcome back to Inner Peace."
 ];
 runScript(lastScript);
}

function runScript(script){
 if(!("speechSynthesis" in window)){
  document.getElementById("status").textContent="Voice playback is unavailable in this browser.";
  return;
 }
 speechSynthesis.cancel();
 let i=0;
 function next(){
  if(i>=script.length)return;
  let u=new SpeechSynthesisUtterance(script[i++]);
  u.rate=0.82;
  u.pitch=1.03;
  u.onend=()=>setTimeout(next,1300);
  u.onerror=()=>document.getElementById("status").textContent="Playback stopped.";
  let voices=speechSynthesis.getVoices();
  let v=voices.find(x=>/female|samantha|victoria|zira|karen|moira|tessa/i.test(x.name));
  if(v&&document.getElementById("voiceChoice").value==="female")u.voice=v;
  else u.voice=voices.find(x=>x.lang.startsWith("en"))||null;
  speechSynthesis.speak(u);
 }
 document.getElementById("status").textContent="Your guided relaxation is beginning…";
 next();
}

function pauseSpeech(){
 if("speechSynthesis" in window&&speechSynthesis.speaking){
  speechSynthesis.pause();
  document.getElementById("status").textContent="Session paused.";
 }
}
function resumeSpeech(){
 if("speechSynthesis" in window){
  speechSynthesis.resume();
  document.getElementById("status").textContent="Welcome back. 🌿";
 }
}
function stopSpeech(){
 if("speechSynthesis" in window)speechSynthesis.cancel();
 document.getElementById("status").textContent="Session stopped. Take a breath.";
}
function repeatSession(){
 if(lastScript.length)runScript(lastScript);
 else startSession();
}
function startBedtime(){
 runScript([
 "Welcome to your bedtime relaxation.",
 "Allow your body to settle into the bed.",
 "Let your breathing become gentle and natural.",
 "Release the need to solve anything tonight.",
 "With every breath, allow yourself to become more comfortable.",
 "You have done enough for today.",
 "Rest peacefully. Good night."
 ]);
}
</script>
</body>
</html>
