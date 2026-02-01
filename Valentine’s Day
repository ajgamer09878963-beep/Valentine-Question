<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Valentine Surprise</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;600&display=swap" rel="stylesheet">

<style>
:root {
  --radius: 18px;
  --shadow: 0 20px 40px rgba(0,0,0,0.15);
  --transition: all 0.6s ease;
}

* {
  box-sizing: border-box;
  font-family: 'Poppins', sans-serif;
}

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #ffdde1, #ee9ca7);
  transition: background 1s ease;
  overflow: hidden;
}

.container {
  background: rgba(255,255,255,0.95);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: 3rem 2.5rem;
  text-align: center;
  width: min(90%, 420px);
  position: relative;
  transition: var(--transition);
}

.hidden {
  opacity: 0;
  pointer-events: none;
  transform: scale(0.95);
}

h1 {
  margin-top: 0;
  font-weight: 600;
}

p {
  color: #555;
}

button {
  border: none;
  border-radius: 999px;
  padding: 0.8rem 1.8rem;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  margin: 0.5rem;
  box-shadow: 0 8px 18px rgba(0,0,0,0.15);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 22px rgba(0,0,0,0.2);
}

.refresh {
  background: #ff7a9e;
  color: white;
}

.yes {
  background: #7ed957;
  color: #0b3d02;
}

.no {
  background: #ff5c5c;
  color: white;
  position: absolute;
}

.actions {
  margin-top: 1.5rem;
  position: relative;
  height: 80px;
}

.emoji {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.message {
  margin-top: 1.5rem;
  white-space: pre-line;
}

canvas {
  position: fixed;
  top: 0;
  left: 0;
  pointer-events: none;
}
</style>
</head>

<body>

<canvas id="confetti"></canvas>

<div class="container" id="screen404">
  <div class="emoji">🚧</div>
  <h1>404</h1>
  <p>Oops! Page Not Found</p>
  <button class="refresh" id="refreshBtn">Refresh</button>
</div>

<div class="container hidden" id="valentine">
  <div class="emoji" id="heartEmoji">💔</div>
  <h1>Will you be my Valentine?</h1>

  <div class="actions">
    <button class="yes" id="yesBtn">YES</button>
    <button class="no" id="noBtn">NO</button>
  </div>

  <div class="message hidden" id="yesMessage">
By clicking YES you agree to:

- Unlimited cuddles
- Lifetime supply of bad puns
- Mutual pizza stealing rights

Effective immediately! 🚀
  </div>
</div>

<script>
const screen404 = document.getElementById('screen404');
const valentine = document.getElementById('valentine');
const refreshBtn = document.getElementById('refreshBtn');
const yesBtn = document.getElementById('yesBtn');
const noBtn = document.getElementById('noBtn');
const message = document.getElementById('yesMessage');
const heartEmoji = document.getElementById('heartEmoji');

let noClicks = 0;

// Transition to Valentine screen
refreshBtn.onclick = () => {
  screen404.classList.add('hidden');
  setTimeout(() => valentine.classList.remove('hidden'), 400);
};

// YES behavior
yesBtn.onclick = () => {
  message.classList.remove('hidden');

  setTimeout(() => {
    yesBtn.style.opacity = 0;
    noBtn.style.opacity = 0;
  }, 1000);

  startConfetti(5000);
};

// NO behavior
noBtn.onclick = () => {
  noClicks++;

  const x = Math.random() * (window.innerWidth - 120);
  const y = Math.random() * (window.innerHeight - 120);
  noBtn.style.left = x + 'px';
  noBtn.style.top = y + 'px';

  document.body.style.background =
    `linear-gradient(135deg,
    hsl(${Math.random()*360},70%,85%),
    hsl(${Math.random()*360},70%,75%))`;

  if (noClicks >= 2) {
    heartEmoji.textContent = '😭';
  }
};

// Confetti
const canvas = document.getElementById('confetti');
const ctx = canvas.getContext('2d');
let confetti = [];

function resizeCanvas() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}
window.addEventListener('resize', resizeCanvas);
resizeCanvas();

function startConfetti(duration) {
  const end = Date.now() + duration;

  confetti = Array.from({ length: 150 }, () => ({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    r: Math.random() * 6 + 4,
    d: Math.random() * duration,
    color: `hsl(${Math.random()*360}, 70%, 60%)`,
    tilt: Math.random() * 10
  }));

  function draw() {
    ctx.clearRect(0,0,canvas.width,canvas.height);
    confetti.forEach(c => {
      ctx.beginPath();
      ctx.fillStyle = c.color;
      ctx.arc(c.x, c.y, c.r, 0, Math.PI * 2);
      ctx.fill();

      c.y += 2;
      c.x += Math.sin(c.tilt);
    });

    if (Date.now() < end) {
      requestAnimationFrame(draw);
    } else {
      ctx.clearRect(0,0,canvas.width,canvas.height);
    }
  }
  draw();
}
</script>

</body>
</html>
