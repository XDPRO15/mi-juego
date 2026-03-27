<!DOCTYPE html>
<html>
<head>
<title>Juego Pro</title>

<style>
body {
    background-color: black;
    color: #00ffcc;
    text-align: center;
    font-family: Arial;
}

#gameArea {
    width: 300px;
    height: 300px;
    background-color: #111;
    margin: 20px auto;
    position: relative;
    border: 2px solid #00ffcc;
}

#target {
    width: 40px;
    height: 40px;
    background-color: red;
    position: absolute;
    cursor: pointer;
}
</style>

</head>

<body>

<h1>🎮 Atrapa el Cuadrado</h1>

<p>⏱️ Tiempo: <span id="tiempo">15</span></p>
<p>🏆 Puntos: <span id="puntos">0</span></p>

<div id="gameArea">
    <div id="target" onclick="sumarPunto()"></div>
</div>

<button onclick="iniciar()">Iniciar</button>

<script>
let puntos = 0;
let tiempo = 15;
let intervalo;
let movimiento;

function mover() {
    let x = Math.random() * 260;
    let y = Math.random() * 260;

    document.getElementById("target").style.left = x + "px";
    document.getElementById("target").style.top = y + "px";
}

function sumarPunto() {
    puntos++;
    document.getElementById("puntos").innerHTML = puntos;
    mover();
}

function iniciar() {
    puntos = 0;
    tiempo = 15;

    document.getElementById("puntos").innerHTML = puntos;
    document.getElementById("tiempo").innerHTML = tiempo;

    mover();

    clearInterval(intervalo);
    intervalo = setInterval(() => {
        tiempo--;
        document.getElementById("tiempo").innerHTML = tiempo;

        if (tiempo <= 0) {
            clearInterval(intervalo);
            alert("💀 Tiempo terminado. Puntos: " + puntos);
        }
    }, 1000);

    clearInterval(movimiento);
    movimiento = setInterval(mover, 800);
}
</script>

</body>
</html>
