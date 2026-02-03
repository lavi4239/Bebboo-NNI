# Bebboo-NNI
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bebboo ❤️ NNI 😘🧿</title>
<style>
  :root {
    --snap-yellow: #FFFC00;
    --primary: #ff4d94;
    --glass: rgba(0, 0, 0, 0.75);
  }

  body {
    margin: 0; padding: 0; font-family: 'Helvetica Neue', sans-serif;
    /* YOUR PHOTO AS THE BACKGROUND */
    background: url('https://output.lite.ai/api/v1/outputs/6d9f9575-b461-4560-8451-f76274472f88/0.png') no-repeat center center fixed;
    background-size: cover;
    color: white; text-align: center; overflow-x: hidden;
    min-height: 100vh; display: flex; flex-direction: column; align-items: center;
  }

  /* Overlay to make text readable over the photo */
  body::before {
    content: ""; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
    background: rgba(0,0,0,0.4); z-index: -1;
  }

  .snap-header {
    width: 100%; padding: 15px 0; background: var(--primary);
    box-shadow: 0 4px 15px rgba(0,0,0,0.3); font-weight: bold;
    display: flex; justify-content: center; align-items: center; gap: 10px;
    position: sticky; top: 0; z-index: 100;
  }

  .box {
    background: var(--glass); border-radius: 30px; padding: 25px; margin: 20px;
    width: 85%; max-width: 400px; backdrop-filter: blur(10px);
    border: 2px solid var(--primary);
    animation: slideUp 0.6s ease-out;
  }

  @keyframes slideUp { from { opacity: 0; transform: translateY(50px); } to { opacity: 1; transform: translateY(0); } }

  .snap-btn {
    background: white; color: black; border: none; padding: 15px 30px;
    border-radius: 15px; font-size: 16px; font-weight: 800; cursor: pointer;
    margin: 10px; width: 85%; transition: 0.2s;
    box-shadow: 0 4px 0px #bbb;
  }

  .snap-btn:active { transform: scale(0.95); box-shadow: 0 2px 0px #bbb; }

  /* FLOATING BITMOJI STYLE ORBS */
  .orb-container { display: flex; justify-content: space-around; width: 100%; margin: 20px 0; }
  .orb {
    width: 90px; height: 90px; border-radius: 50%;
    background: white; border: 3px solid var(--primary);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    color: black; font-size: 12px; font-weight: bold;
    animation: bounce 2s infinite alternate; box-shadow: 0 0 15px var(--primary);
  }
  .orb span { font-size: 40px; }

  @keyframes bounce { from { transform: translateY(0); } to { transform: translateY(-15px); } }

  .progress-fill { height: 8px; width: 0%; background: var(--primary); border-radius: 10px; transition: 0.4s; margin-bottom: 15px;}

  /* SCRATCH CARD */
  .scratch-wrap { position: relative; width: 260px; height: 130px; margin: 20px auto; background: white; border-radius: 15px; overflow: hidden; }
  .scratch-content { position: absolute; top: 0; left: 0; width: 100%; height: 100%; display: flex; flex-direction: column; align-items: center; justify-content: center; color: #ff4d94; font-weight: bold; padding: 10px; }
  #scratchCanvas { position: absolute; top: 0; left: 0; z-index: 2; cursor: crosshair; touch-action: none; }

  .emoji-pop { position: fixed; pointer-events: none; z-index: 100; font-size: 30px; animation: floatUp 1.5s ease-out forwards; }
  @keyframes floatUp { 0% { transform: scale(0.5) rotate(0deg); opacity: 1; } 100% { transform: scale(1.5) translateY(-200px) rotate(20deg); opacity: 0; } }

  .hidden { display: none; }
</style>
</head>
<body>

<div class="snap-header">
  <span>👻</span> Bebboo is typing... 🧿
</div>

<div id="startBox" class="box">
  <div style="font-size: 12px; color: var(--snap-yellow); margin-bottom: 10px;">🔥 BEST FRIENDS FOREVER 🔥</div>
  <div class="orb-container">
    <div class="orb"><span>🧔🏻‍♂️</span>Bebboo</div>
    <div class="orb"><span>👩🏻‍💼</span>NNI 😘</div>
  </div>
  <h2 style="font-size: 1.5rem;">New Story for NNI! ❤️</h2>
  <p>Hey NNI 😘, I made a special journey using our favorite Bitmojis! 🧿✨</p>
  <button class="snap-btn" onclick="startApp()" style="background: var(--snap-yellow);">Tap to View Story 📸</button>
</div>

<div id="questionBox" class="hidden box">
  <div style="font-size: 12px; margin-bottom: 5px;">Snap Streak: <span id="streak">521</span> 🔥</div>
  <div style="width:100%; background:#444; border-radius:10px;"><div class="progress-fill" id="progressFill"></div></div>
  <h3 id="questionText"></h3>
  <div id="options"></div>
</div>

<div id="final" class="hidden box">
  <div class="orb" style="width: 110px; height: 110px; margin: 0 auto 15px; background: white;"><span>🧿✨</span></div>
  <h2 style="color: var(--snap-yellow);">Streak Unlocked! 🔥</h2>
  <p>NNI, you are the magic in my life. 🧿 Scratch below for your prize!</p>
  <div class="scratch-wrap">
    <div class="scratch-content">
      <span>🎁 YOU WIN:</span>
      <span style="font-size: 13px;">1 Million Kisses & Lifetime Protection! 💋🧿💍</span>
    </div>
    <canvas id="scratchCanvas" width="260" height="130"></canvas>
  </div>
  <p><b>Forever Yours, Bebboo ❤️</b></p>
  <button class="snap-btn" onclick="location.reload()">Replay Story 🔄</button>
</div>

<script>
const questions = [
  { text: "Do you know that Bebboo loves NNI more than anything? 😘🧿", type: "yesno" },
  { text: "What is Bebboo's favorite view? 👀", type: "mcq", options: ["Mountains 🏔️", "Beach 🌊", "Looking at NNI's Smile 😊", "Sleeping 😴"], real: "Always your smile, NNI! 🧿❤️" },
  { text: "Who is the cutest person in this photo? 👩‍❤️‍👨", type: "mcq", options: ["Bebboo 🧔🏻‍♂️", "NNI 👩🏻‍💼", "Both of us! 😍", "The Ghosts 👻"], real: "Obviously US! The best jodi! 🧿🔥" },
  { text: "Will you promise to never leave Bebboo's side? 🤝🥺", type: "yesno" },
  { text: "Are you ready to be the Queen of my heart forever? 👑💍", type: "yesno" }
];

let index = 0;

function startApp() {
  document.getElementById("startBox").classList.add("hidden");
  document.getElementById("questionBox").classList.remove("hidden");
  showQuestion();
}

function showQuestion() {
  const q = questions[index];
  document.getElementById("questionText").innerText = q.text;
  const opt = document.getElementById("options");
  opt.innerHTML = "";
  
  const perc = Math.floor((index / questions.length) * 100);
  document.getElementById("progressFill").style.width = perc + "%";

  if (q.type === "yesno") {
    opt.innerHTML = `<button class="snap-btn" onclick="next()" style="background: #4CAF50; color: white;">YES! 😍🧿</button>
                     <button id="noBtn" class="snap-btn" onmouseover="moveNo()" style="background: #f44336; color: white;">No 🙄</button>`;
  } else {
    q.options.forEach(o => {
      const b = document.createElement("button");
      b.className = "snap-btn";
      b.innerText = o;
      b.onclick = () => reveal(q.real);
      opt.appendChild(b);
    });
  }
}

function moveNo() {
  const btn = document.getElementById("noBtn");
  btn.style.position = "fixed";
  btn.style.left = Math.random() * 70 + "%";
  btn.style.top = Math.random() * 70 + "%";
}

function reveal(txt) {
  document.getElementById("options").innerHTML = `<p style="margin:15px; font-weight:bold; color: var(--snap-yellow);">${txt}</p><button class="snap-btn" onclick="next()">Next Snap ➡️</button>`;
}

function next() {
  index++;
  burstEmoji();
  if (index < questions.length) { showQuestion(); } 
  else { 
    document.getElementById("questionBox").classList.add("hidden");
    document.getElementById("final").classList.remove("hidden");
    initScratch();
  }
}

function initScratch() {
  const canvas = document.getElementById("scratchCanvas");
  const ctx = canvas.getContext("2d");
  ctx.fillStyle = "#888"; 
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  ctx.fillStyle = "white"; ctx.font = "bold 14px Arial";
  ctx.fillText("SCRATCH TO SEE 🧿", 60, 75);

  let isDrawing = false;
  const scratch = (e) => {
    if (!isDrawing) return;
    e.preventDefault();
    const rect = canvas.getBoundingClientRect();
    const x = (e.clientX || (e.touches ? e.touches[0].clientX : 0)) - rect.left;
    const y = (e.clientY || (e.touches ? e.touches[0].clientY : 0)) - rect.top;
    ctx.globalCompositeOperation = 'destination-out';
    ctx.beginPath(); ctx.arc(x, y, 25, 0, Math.PI * 2); ctx.fill();
  };
  canvas.addEventListener("mousedown", () => isDrawing = true);
  canvas.addEventListener("mouseup", () => isDrawing = false);
  canvas.addEventListener("mousemove", scratch);
  canvas.addEventListener("touchstart", () => isDrawing = true);
  canvas.addEventListener("touchend", () => isDrawing = false);
  canvas.addEventListener("touchmove", scratch);
}

function burstEmoji() {
  /* USING EMOJIS FROM YOUR SNAP PHOTO */
  const emojis = ["❤️", "🔥", "🧿", "✨", "😘", "👻", "👩🏻‍💼", "🧔🏻‍♂️"];
  for(let i=0; i<10; i++) {
    const h = document.createElement("div");
    h.className = "emoji-pop";
    h.innerHTML = emojis[Math.floor(Math.random()*emojis.length)];
    h.style.left = Math.random() * 90 + "vw";
    h.style.top = "70vh";
    document.body.appendChild(h);
    setTimeout(() => h.remove(), 1500);
  }
}
</script>
</body>
</html>
