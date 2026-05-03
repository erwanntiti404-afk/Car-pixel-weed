# Car-pixel-weed
Course poursuite 
<!DOCTYPE html><html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pixel Car Chase - Jeu</title>
<style>
body { margin:0; background:#111; color:#fff; font-family:Arial; text-align:center; }
#menu, #ui { position:absolute; width:100%; }
button { padding:10px 20px; margin:8px; font-size:16px; }
canvas { background:#222; display:block; margin:0 auto; }
#topBar { position:absolute; top:10px; left:10px; }
</style>
</head>
<body><div id="menu">
<h1>🚓 Pixel Car Chase</h1>
<button onclick="startGame()">Jouer</button>
<button onclick="openShop()">Boutique</button>
<button onclick="spinWheel()">Roue</button>
</div><div id="topBar">
Score: <span id="score">0</span> | Pièces: <span id="coins">0</span>
</div><canvas id="gameCanvas" width="400" height="600"></canvas>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

let gameRunning = false;
let player = { x: 180, y: 500, w: 40, h: 60, speed: 5 };
let policeCars = [];
let keys = {};
let score = 0;
let coins = 0;

// INPUT
window.addEventListener("keydown", e => keys[e.key] = true);
window.addEventListener("keyup", e => keys[e.key] = false);

function startGame() {
  document.getElementById("menu").style.display = "none";
  gameRunning = true;
  player.x = 180;
  policeCars = [];
  score = 0;
  loop();
}

function spawnPolice() {
  policeCars.push({
    x: Math.random() * 360,
    y: -60,
    w: 40,
    h: 60,
    speed: 2 + Math.random() * 2
  });
}

function update() {
  // mouvement joueur
  if (keys["ArrowLeft"]) player.x -= player.speed;
  if (keys["ArrowRight"]) player.x += player.speed;

  player.x = Math.max(0, Math.min(canvas.width - player.w, player.x));

  // ennemis
  policeCars.forEach(p => {
    p.y += p.speed;

    // collision
    if (
      player.x < p.x + p.w &&
      player.x + player.w > p.x &&
      player.y < p.y + p.h &&
      player.y + player.h > p.y
    ) {
      gameOver();
    }
  });

  // nettoyage
  policeCars = policeCars.filter(p => p.y < canvas.height);

  // score
  score++;
  if (score % 100 === 0) coins += 50;

  document.getElementById("score").innerText = score;
  document.getElementById("coins").innerText = coins;

  // spawn
  if (Math.random() < 0.03) spawnPolice();
}

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // joueur
  ctx.fillStyle = "white";
  ctx.fillRect(player.x, player.y, player.w, player.h);

  // bandes rouges
  ctx.fillStyle = "red";
  ctx.fillRect(player.x + 5, player.y, 5, player.h);
  ctx.fillRect(player.x + 30, player.y, 5, player.h);

  // police
  ctx.fillStyle = "blue";
  policeCars.forEach(p => ctx.fillRect(p.x, p.y, p.w, p.h));
}

function loop() {
  if (!gameRunning) return;
  update();
  draw();
  requestAnimationFrame(loop);
}

function gameOver() {
  gameRunning = false;
  alert("Game Over - Score: " + score);
  document.getElementById("menu").style.display = "block";
}

// SHOP (simple)
function openShop() {
  alert("Boutique à améliorer (prochaine étape)");
}

// ROUE
let lastSpin = 0;
function spinWheel() {
  let now = Date.now();
  if (now - lastSpin < 86400000) {
    alert("Déjà utilisé aujourd'hui");
    return;
  }
  lastSpin = now;
  let gain = Math.floor(Math.random() * 200) + 100;
  coins += gain;
  alert("Tu gagnes " + gain + " pièces");
}

</script></body>
</html>
