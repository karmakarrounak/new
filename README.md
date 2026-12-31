<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#170927">
<title>A Little Journey Together ✨</title>
<style>
:root{--bg:#170927;--pink:#f0449b;--gold:#ffd16b;--lav:#dcb9f4;--paper:#fff0e7}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 50% 45%,#32134c 0,#170927 65%);color:#fff;font-family:Georgia,serif;min-height:100vh;overflow-x:hidden}
#sky{position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:0}
main{position:relative;z-index:1;min-height:100svh;display:grid;place-items:center;padding:22px 15px 42px}
.screen{display:none;width:min(100%,510px);min-height:calc(100svh - 64px);align-items:center;justify-content:center;flex-direction:column;text-align:center;animation:appear .7s ease both}.screen.active{display:flex}
@keyframes appear{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
.eyebrow{font:10px Arial,sans-serif;letter-spacing:3px;text-transform:uppercase;color:#d6b6ed;margin-bottom:12px}
h1,h2{font-weight:400;font-style:italic;color:var(--gold);text-shadow:0 0 22px #ffbd6755;margin:0}h1{font-size:clamp(43px,11vw,66px);line-height:1.06}h2{font-size:clamp(30px,8vw,43px)}
.sub{font:12px Arial,sans-serif;color:#d6c5e2;line-height:1.6;margin:12px 0 23px}
.name{font-style:italic;color:#f5b9dd;font-size:20px;margin-top:10px}
.btn{border:0;border-radius:30px;padding:13px 24px;background:linear-gradient(110deg,#ff72ad,#df328b);color:white;font:600 12px Arial,sans-serif;box-shadow:0 6px 22px #e9369855;cursor:pointer;transition:.2s}.btn:hover{transform:translateY(-2px);filter:brightness(1.1)}
.outline{background:transparent;border:1px solid #82569e;color:#f2dafa;box-shadow:none;margin:5px}
.panel{width:min(100%,440px);background:#28133bdf;border:1px solid #754b8b;border-radius:18px;padding:22px;text-align:left;box-shadow:0 18px 50px #0005}
label{display:block;font:11px Arial,sans-serif;color:#e6d3ef;margin:13px 0 6px}
input[type=text],input[type=url],textarea{width:100%;border:1px solid #76528b;border-radius:9px;padding:12px;background:#170b27;color:#fff;font:13px Arial,sans-serif;outline:none}
input:focus,textarea:focus{border-color:#f47db4}
input[type=file]{width:100%;font:11px Arial,sans-serif;color:#d9c8e5}
.hint{font:10px Arial,sans-serif;color:#b9a5c8;line-height:1.5;margin-top:5px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.roadbox{width:min(100%,360px);height:440px;position:relative;margin:5px auto 12px}
.roadbox svg{width:100%;height:100%;overflow:visible}
.roadbase{fill:none;stroke:#5d2b83;stroke-width:29;stroke-linecap:round}
.roadgold{fill:none;stroke:#ffd16b;stroke-width:2.5;stroke-linecap:round}
.road-dash{fill:none;stroke:#fff0ad;stroke-width:1.3;stroke-dasharray:7 10}
.marker{position:absolute;left:50%;transform:translate(-50%,-50%);border-radius:22px;padding:6px 11px;background:#f3479d;color:#fff;font:10px Arial,sans-serif;box-shadow:0 0 18px #f3479d;white-space:nowrap;transition:top 5s cubic-bezier(.2,.7,.2,1)}
.marker.you{background:#ffd16b;color:#47234e;box-shadow:0 0 18px #ffd16b}
.marker.one{top:9%}.marker.two{top:17%}
.road-label{position:absolute;top:0;left:50%;transform:translateX(-50%);border:2px solid var(--gold);border-radius:16px 16px 0 0;color:var(--gold);padding:7px 16px;font-size:17px;background:#2a1240}
.envelope{width:min(82vw,340px);height:190px;margin:28px auto 22px;position:relative;background:linear-gradient(140deg,#59267e,#371653);border-radius:5px;box-shadow:0 15px 35px #0007;overflow:visible}
.envelope:before{content:"";position:absolute;inset:0;background:linear-gradient(145deg,transparent 49%,#713a94 50%);border-radius:5px}
.flap{position:absolute;z-index:2;top:0;left:0;width:0;height:0;border-left:calc(min(82vw,340px)/2) solid transparent;border-right:calc(min(82vw,340px)/2) solid transparent;border-top:110px solid #7a3c9f;transform-origin:top;transition:transform .8s}
.envelope.open .flap{transform:rotateX(180deg)}
.seal{position:absolute;z-index:3;left:50%;top:55%;transform:translate(-50%,-50%);border:0;border-radius:50%;width:58px;height:58px;background:linear-gradient(140deg,#ff8abb,#ed318b);color:white;font-size:25px;box-shadow:0 0 25px #ff4c9b88;cursor:pointer}
.letter{display:none;background:var(--paper);color:#50384b;width:min(92%,390px);padding:23px;text-align:left;line-height:1.7;font-size:14px;box-shadow:0 15px 35px #0007;transform:rotate(-1deg);margin:16px auto}
.letter .salute{font-style:italic;font-size:18px}.letter .sign{text-align:right;font-style:italic;margin-top:18px}
.gallery{width:min(82vw,330px);height:min(103vw,390px);max-height:390px;background:#fff0eb;padding:12px 12px 35px;box-shadow:0 15px 35px #0008;transform:rotate(-1deg);margin:23px auto 16px}
.gallery img{width:100%;height:100%;object-fit:cover;background:#e5d6eb}.caption{color:#73586e;font:11px Arial,sans-serif;margin-top:7px}
.dots{display:flex;gap:7px;justify-content:center;margin:0 0 17px}.dot{width:6px;height:6px;border-radius:50%;background:#76518c}.dot.on{background:#ff8fbe}
.heartstage{height:210px;width:min(90vw,300px);margin:16px auto}.heartstage svg{width:100%;height:100%;overflow:visible}.hp{fill:#ffe2f1;filter:drop-shadow(0 0 4px #ffb8e2)}
.footer{position:fixed;bottom:8px;left:0;right:0;text-align:center;color:#806b93;font:9px Arial,sans-serif;z-index:2;pointer-events:none}
#musicToggle{position:fixed;right:12px;top:12px;z-index:5;border:1px solid #80529b;background:#26103b;color:#f8d6ec;border-radius:25px;padding:9px 12px;font:11px Arial,sans-serif;display:none}
@media(min-width:650px){.screen{min-height:650px}}
</style>
</head>
<body>
<canvas id="sky"></canvas><button id="musicToggle" onclick="toggleMusic()">♫ Music: off</button>
<main>
<section class="screen active" id="setup">
 <div class="eyebrow">Create your own little surprise</div><h2>Make it personal ♡</h2>
 <p class="sub">Fill in your details, add three photos and a song. Your personalized New Year journey will begin right after you press the button.</p>
 <div class="panel">
  <label for="sender">1. Your name</label><input id="sender" type="text" placeholder="Enter your name" maxlength="35" required>
  <label for="receiver">2. Their name</label><input id="receiver" type="text" placeholder="Enter their name" maxlength="35" required>
  <label>3. Add three memory photos</label>
  <div class="two"><div><label>Photo 1</label><input id="photo1" type="file" accept="image/*"></div><div><label>Photo 2</label><input id="photo2" type="file" accept="image/*"></div></div>
  <label>Photo 3</label><input id="photo3" type="file" accept="image/*">
  <p class="hint">Choose up to three photos from your device. They are displayed locally in this browser and are not uploaded to a server.</p>
  <label for="song">4. Romantic song link (optional)</label><input id="song" type="url" placeholder="Paste a direct MP3 / audio file URL">
  <p class="hint">Use a direct .mp3, .m4a or .ogg audio URL. YouTube and Spotify page links generally cannot be played as direct audio here. Music starts after a tap because browsers block autoplay.</p>
  <label for="message">Optional personal message</label><textarea id="message" rows="3" placeholder="Write a few words from your heart..."></textarea>
  <div style="text-align:center;margin-top:19px"><button class="btn" onclick="createJourney()">Create our journey ✨</button></div>
 </div>
 <p class="hint">Tip: this setup is completed separately by each visitor on their own device.</p>
</section>

<section class="screen" id="journey">
 <div class="eyebrow">A little journey together...</div><h2>Our path to 2027</h2>
 <p class="sub">Two names, one beautiful journey.</p>
 <div class="roadbox">
  <div class="road-label">2027</div>
  <svg viewBox="0 0 320 440" aria-label="Golden winding road">
   <path class="roadbase" d="M160 22 C160 105 252 105 222 174 S65 237 104 306 S252 351 220 420"/>
   <path class="roadgold" d="M160 22 C160 105 252 105 222 174 S65 237 104 306 S252 351 220 420"/>
   <path class="road-dash" d="M160 22 C160 105 252 105 222 174 S65 237 104 306 S252 351 220 420"/>
  </svg>
  <div class="marker one" id="markerThem">Them ♥</div><div class="marker you" id="markerYou">You</div>
 </div>
 <p class="sub">Every step leads to another memory.</p>
 <button class="btn" onclick="go('welcome')">Continue ✨</button>
</section>

<section class="screen" id="welcome">
 <div class="eyebrow">Welcome, 2027</div><h1>Happy<br>New Year!</h1><div class="name" id="welcomeTo">Their name</div>
 <p class="sub">A new year, a new chapter, more memories.</p><button class="btn" onclick="go('memories')">See our memories ♡</button>
</section>

<section class="screen" id="memories">
 <div class="eyebrow">A few moments to keep forever</div><h2>Cute Memories</h2><p class="sub">Every picture holds a little piece of a story.</p>
 <div class="gallery"><img id="memoryImg" alt="Your memory photo"><div class="caption" id="memoryCaption">Memory 1 ♡</div></div>
 <div class="dots"><span class="dot on"></span><span class="dot"></span><span class="dot"></span></div>
 <button class="btn" onclick="nextMemory()">Next memory →</button>
 <p class="hint" id="photoHint"></p>
</section>

<section class="screen" id="letterScreen">
 <div class="eyebrow">A little something from my heart</div><h2>A Letter for You</h2><p class="sub">Tap the heart to open your letter.</p>
 <div class="envelope" id="envelope"><div class="flap"></div><button class="seal" onclick="openLetter()">♥</button></div>
 <button class="btn" onclick="openLetter()">Open your letter</button>
 <div class="letter" id="letter"><div class="salute">Dear <span class="their"></span>,</div><p id="letterBody"></p><p>May this year bring you happiness, beautiful surprises, and countless reasons to smile. Here's to more laughter and more memories together.</p><div class="sign">With love,<br><span class="mine"></span> ♡</div></div>
 <button class="btn" id="finalBtn" style="display:none" onclick="go('final')">One last thing ♥</button>
</section>

<section class="screen" id="final">
 <div class="eyebrow">A wish for the year ahead</div><h2>Happy New Year,<br><span class="their"></span>!</h2>
 <div class="heartstage"><svg id="heart" viewBox="0 0 300 210"></svg></div>
 <p class="sub">May your year sparkle as brightly as you do.</p><button class="btn" onclick="sparkle()">Make a wish ✨</button>
 <div style="margin-top:20px"><button class="btn outline" onclick="go('welcome')">Watch again</button></div>
 <p class="sub">With love, <span class="mine"></span> ♡</p>
</section>
</main>
<div class="footer">A LITTLE JOURNEY TOGETHER · 2027</div>
<audio id="music" loop></audio>
<script>
let senderName='',receiverName='',photos=[],photoIndex=0,objectUrls=[],musicOn=false;
const $=id=>document.getElementById(id);
function go(id){document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));$(id).classList.add('active');window.scrollTo({top:0,behavior:'smooth'});}
function createJourney(){
 senderName=$('sender').value.trim();receiverName=$('receiver').value.trim();
 if(!senderName||!receiverName){alert('Please enter both names first.');return;}
 photos=[];objectUrls.forEach(URL.revokeObjectURL);objectUrls=[];
 for(let i=1;i<=3;i++){const f=$('photo'+i).files[0];if(f){const u=URL.createObjectURL(f);objectUrls.push(u);photos.push({src:u,caption:'A memory with '+receiverName+' ♡'});}}
 if(!photos.length)photos=[{src:placeholder(1),caption:'A little memory ♡'},{src:placeholder(2),caption:'A moment to remember ♡'},{src:placeholder(3),caption:'More memories ahead ♡'}];
 $('markerThem').textContent=receiverName+' ♥';$('markerYou').textContent=senderName;
 $('welcomeTo').textContent=receiverName;
 document.querySelectorAll('.their').forEach(e=>e.textContent=receiverName);
 document.querySelectorAll('.mine').forEach(e=>e.textContent=senderName);
 $('letterBody').textContent=$('message').value.trim()||('As 2027 begins, I just want you to know how grateful I am for every little moment, every smile, and every memory. Thank you for being part of this journey.');
 photoIndex=0;showPhoto();
 const song=$('song').value.trim();if(song){$('music').src=song;$('musicToggle').style.display='block';$('musicToggle').textContent='♫ Tap for music';}else{$('music').removeAttribute('src');$('musicToggle').style.display='none';}
 go('journey');
 setTimeout(()=>{$('markerThem').style.top='79%';$('markerYou').style.top='88%';},250);
}
function placeholder(n){return 'data:image/svg+xml;charset=UTF-8,'+encodeURIComponent(`<svg xmlns="http://www.w3.org/2000/svg" width="600" height="800"><defs><linearGradient id="g" x2="1" y2="1"><stop stop-color="#42205d"/><stop offset="1" stop-color="#e36ba9"/></linearGradient></defs><rect width="100%" height="100%" fill="url(#g)"/><text x="50%" y="48%" text-anchor="middle" fill="#fff0d2" font-size="42" font-family="Georgia">Memory ${n}</text><text x="50%" y="56%" text-anchor="middle" fill="#fff" font-size="24">♡</text></svg>`);}
function showPhoto(){const p=photos[photoIndex];$('memoryImg').src=p.src;$('memoryCaption').textContent=p.caption;document.querySelectorAll('.dot').forEach((d,i)=>d.classList.toggle('on',i===photoIndex));$('photoHint').textContent=photos[0].src.startsWith('data:')?'No photos selected — sample memory cards are shown.':'';}
function nextMemory(){if(photoIndex<2){photoIndex++;showPhoto();}else go('letterScreen');}
function openLetter(){$('envelope').classList.add('open');$('letter').style.display='block';$('finalBtn').style.display='inline-block';$('envelope').style.marginBottom='12px';}
async function toggleMusic(){const a=$('music');try{if(a.paused){await a.play();musicOn=true;$('musicToggle').textContent='♫ Music: on';}else{a.pause();musicOn=false;$('musicToggle').textContent='♫ Music: off';}}catch(e){alert('This audio link could not be played. Please check that it is a direct audio-file URL.');}}
function sparkle(){for(let i=0;i<85;i++){let e=document.createElement('span');e.textContent=Math.random()>.5?'♥':'✦';e.style.cssText=`position:fixed;z-index:9;left:50%;top:52%;color:${Math.random()>.5?'#ff8fc6':'#ffdb83'};font-size:${10+Math.random()*17}px;pointer-events:none;transition:transform 1.5s,opacity 1.5s`;document.body.append(e);requestAnimationFrame(()=>{e.style.transform=`translate(${(Math.random()-.5)*innerWidth}px,${(Math.random()-.5)*innerHeight}px) rotate(${Math.random()*300}deg)`;e.style.opacity=0;});setTimeout(()=>e.remove(),1600);}}
const svg=$('heart');for(let i=0;i<150;i++){let t=Math.PI*2*i/150,x=150+16*Math.pow(Math.sin(t),3)*6.2,y=100-(13*Math.cos(t)-5*Math.cos(2*t)-2*Math.cos(3*t)-Math.cos(4*t))*5.8,c=document.createElementNS('http://www.w3.org/2000/svg','circle');c.setAttribute('cx',x);c.setAttribute('cy',y);c.setAttribute('r',Math.random()*1.8+.7);c.setAttribute('class','hp');svg.append(c);}
const canvas=$('sky'),ctx=canvas.getContext('2d');let stars=[];
function resize(){canvas.width=innerWidth*devicePixelRatio;canvas.height=innerHeight*devicePixelRatio;ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);stars=Array.from({length:Math.floor(innerWidth/4)},()=>({x:Math.random()*innerWidth,y:Math.random()*innerHeight,r:Math.random()*1.4+.3,a:Math.random(),v:Math.random()*.012+.003}));}
function draw(){ctx.clearRect(0,0,innerWidth,innerHeight);stars.forEach(s=>{s.a+=s.v;if(s.a>1||s.a<.15)s.v*=-1;ctx.globalAlpha=s.a;ctx.fillStyle='#f8d8ff';ctx.beginPath();ctx.arc(s.x,s.y,s.r,0,Math.PI*2);ctx.fill();});ctx.globalAlpha=1;requestAnimationFrame(draw);}
addEventListener('resize',resize);resize();draw();
</script>
</body>
</html>