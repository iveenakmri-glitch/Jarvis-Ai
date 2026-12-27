<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Jarvis assistant</title>
<style>
:root{--bg:#eef3f2;--ink:#10292c;--card:#fff;--line:#c5d5d3;--brass:#8a5f0a}
@media (prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#0d2326;--ink:#e6f0ee;--card:#163337;--line:#2d5055;--brass:#e8b859}}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--ink);font:16px/1.55 system-ui,sans-serif}
main{max-width:680px;height:100%;margin:auto;padding:16px;display:flex;flex-direction:column;gap:12px}
h1{margin:0}
canvas{width:100%;height:64px;flex:none}
#log{flex:1;overflow:auto;display:flex;flex-direction:column;gap:12px}
.msg{white-space:pre-wrap;overflow-wrap:anywhere;max-width:90%}
.me{align-self:flex-end;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:8px 14px}
.bot{border-left:3px solid var(--brass);padding-left:12px}
button{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:10px;padding:10px 14px;cursor:pointer}
#talk{background:var(--brass);color:var(--bg);font-size:1.25rem;padding:18px}
#status{margin:0;min-height:1.5em}
</style>
</head>
<body>
<main>
<h1>Jarvis</h1>
<canvas id="wave"></canvas>
<div id="log"><div class="msg bot">At your service. Tap Start talking, then speak.</div></div>
<p id="status"></p>
<button id="talk">Start talking</button>
<button id="key">Change API key</button>
</main>
<script>
const $=id=>document.getElementById(id);
const history=[];
const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
let rec=null,busy=false,on=false,energy=0.1;
const rules="You are Jarvis, a polite, sharp, slightly witty personal assistant. Reply in the user's language, briefly, in plain text without markdown. You can only chat: you cannot control devices, send messages, set alarms or see live data. Say so if asked. Current date and time: ";

function add(cls,text){
  const d=document.createElement("div");
  d.className="msg "+cls;d.textContent=text;
  $("log").appendChild(d);$("log").scrollTop=$("log").scrollHeight;
  return d;
}
const note=t=>$("status").textContent=t;

function say(text){
  return new Promise(done=>{
    if(!window.speechSynthesis){done();return}
    speechSynthesis.cancel();
    const u=new SpeechSynthesisUtterance(text);
    if(/[\u0900-\u097F]/.test(text))u.lang="hi-IN";
    u.onboundary=()=>energy=1;
    const t=setTimeout(done,3000+text.length*120);
    u.onend=u.onerror=()=>{clearTimeout(t);done()};
    speechSynthesis.speak(u);
  });
}

async function ask(text){
  busy=true;note("Thinking…");
  add("me",text);const out=add("bot","…");
  history.push({role:"user",parts:[{text}]});
  try{
    const res=await fetch("https://generativelanguage.googleapis.com/v1beta/models/gemini-flash-latest:generateContent",{
      method:"POST",
      headers:{"Content-Type":"application/json","x-goog-api-key":getKey()},
      body:JSON.stringify({systemInstruction:{parts:[{text:rules+new Date().toString()}]},contents:history.slice(-11)})
    });
    const data=await res.json();
    if(!res.ok)throw new Error(data.error?.message||res.status);
    const reply=data.candidates[0].content.parts.map(p=>p.text||"").join("");
    out.textContent=reply;history.push({role:"model",parts:[{text:reply}]});
    note("Speaking…");await say(reply);
  }catch(e){
    history.pop();out.textContent="No reply: "+e.message;
  }
  busy=false;
  if(on)listen();else note("");
}

function getKey(){try{return localStorage.getItem("gkey")||""}catch(e){return window.gkey||""}}
function setKey(){
  const k=(prompt("Paste your Gemini API key. It is saved only in this browser.")||"").trim();
  if(k){window.gkey=k;try{localStorage.setItem("gkey",k)}catch(e){}}
}
function stop(msg){
  on=false;$("talk").textContent="Start talking";note(msg||"");
  if(rec)rec.abort();
  if(window.speechSynthesis)speechSynthesis.cancel();
}
function listen(){
  if(!on||busy)return;
  let said="";const r=new SR();rec=r;
  r.lang=navigator.language||"en-IN";
  r.onresult=e=>{said=e.results[0][0].transcript;energy=1};
  r.onerror=e=>{if(["not-allowed","audio-capture","service-not-allowed","network"].includes(e.error))stop("Mic problem: "+e.error)};
  r.onend=()=>{if(!on||busy||rec!==r)return;if(said)ask(said);else setTimeout(listen,400)};
  note("Listening…");r.start();
}

$("key").onclick=setKey;
$("talk").onclick=()=>{
  if(on){stop();return}
  if(!SR){note("Voice input needs the Chrome browser.");return}
  if(!getKey())setKey();
  if(!getKey())return;
  on=true;$("talk").textContent="Stop";
  if(window.speechSynthesis)speechSynthesis.speak(new SpeechSynthesisUtterance(""));
  if(!busy)listen();
};

const c=$("wave"),g=c.getContext("2d");
function draw(t){
  c.width=c.clientWidth;c.height=64;
  g.strokeStyle=getComputedStyle(document.documentElement).getPropertyValue("--brass");
  g.lineWidth=2;g.beginPath();
  for(let x=0;x<=c.width;x+=3){
    const env=Math.sin(Math.PI*x/c.width);
    g.lineTo(x,32+Math.sin(x/22-t/180)*Math.sin(x/57+t/410)*28*env*energy);
  }
  g.stroke();
  energy=Math.max(.12,energy*.97);
  requestAnimationFrame(draw);
}
requestAnimationFrame(draw);
</script>
</body>
</html>
