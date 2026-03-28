<!DOCTYPE html>
<html>
<head>
<title>Duck Hunter Retro</title>

<style>
body {
    background: black;
    color: #00ffcc;
    font-family: monospace;
    text-align: center;
}

#gameCanvas {
    background: #111;
    display: none;
    margin: auto;
    border: 2px solid #00ffcc;
}

button {
    padding: 10px;
    background: #00ffcc;
    border: none;
    cursor: pointer;
}

</style>
</head>

<body>

<h1>🦆 DUCK HUNTER RETRO</h1>

<div id="menu">
    <p>Usa ⬅️ ➡️ para moverte</p>
    <p>Presiona ESPACIO para disparar</p>
    <button onclick="iniciar()">JUGAR</button>
</div>

<canvas id="gameCanvas" width="500" height="300"></canvas>

<script>
let canvas = document.getElementById("gameCanvas");
let ctx = canvas.getContext("2d");

let jugador = { x: 200, y: 250, w: 20, h: 40 };
let bala = null;
let pato = { x: 0, y: 50, w: 30, h: 20, dir: 1 };

let teclas = {};

document.addEventListener("keydown", e => teclas[e.key] = true);
document.addEventListener("keyup", e => teclas[e.key] = false);

function iniciar() {
    document.getElementById("menu").style.display = "none";
    canvas.style.display = "block";
    loop();
}

function dibujarJugador() {
    ctx.fillStyle = "#00ffcc";
    ctx.fillRect(jugador.x, jugador.y, jugador.w, jugador.h);
}

function dibujarPato() {
    ctx.fillStyle = "yellow";
    ctx.fillRect(pato.x, pato.y, pato.w, pato.h);
}

function dibujarBala() {
    if (bala) {
        ctx.fillStyle = "red";
        ctx.fillRect(bala.x, bala.y, 5, 10);
    }
}

function moverJugador() {
    if (teclas["ArrowLeft"]) jugador.x -= 5;
    if (teclas["ArrowRight"]) jugador.x += 5;
}

function disparar() {
    if (!bala) {
        bala = {
            x: jugador.x + 8,
            y: jugador.y
        };
    }
}

function moverBala() {
    if (bala) {
        bala.y -= 7;
        if (bala.y < 0) bala = null;
    }
}

function moverPato() {
    pato.x += pato.dir * 3;

    if (pato.x > 470 || pato.x < 0) {
        pato.dir *= -1;
    }
}

function colision() {
    if (bala &&
        bala.x < pato.x + pato.w &&
        bala.x + 5 > pato.x &&
        bala.y < pato.y + pato.h &&
        bala.y + 10 > pato.y
    ) {
        pato.x = Math.random() * 400;
        pato.y = Math.random() * 100;
        bala = null;
    }
}

document.addEventListener("keydown", function(e) {
    if (e.code === "Space") {
        disparar();
    }
});

function loop() {
    ctx.clearRect(0, 0, 500, 300);

    moverJugador();
    moverBala();
    moverPato();
    colision();

    dibujarJugador();
    dibujarPato();
    dibujarBala();

    requestAnimationFrame(loop);
}
</script>

</body>
</html>
