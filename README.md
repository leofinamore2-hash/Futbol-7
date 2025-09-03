# Futbol-7<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Cancha Fútbol 7</title>
  <style>
    body {
      display: flex;
      flex-direction: column;
      align-items: center;
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      margin: 0;
      padding: 20px;
    }
    #field {
      position: relative;
      width: 600px;  /* Escalado proporcional: 60m */
      height: 400px; /* Escalado proporcional: 40m */
      background: green;
      border: 3px solid white;
      margin-bottom: 20px;
    }
    .player {
      position: absolute;
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: yellow;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      border: 2px solid black;
    }
    .player input {
      width: 30px;
      border: none;
      text-align: center;
      font-size: 12px;
      background: transparent;
      outline: none;
    }
    button {
      margin: 5px;
      padding: 10px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    #controls {
      display: flex;
      gap: 10px;
    }
  </style>
</head>
<body>
  <h1>Cancha Fútbol 7 (60x40)</h1>
  <div id="field"></div>
  <div id="controls">
    <button onclick="saveFormation()">💾 Guardar</button>
    <button onclick="loadFormation()">📂 Cargar</button>
    <button onclick="downloadFormation()">⬇️ Descargar Imagen</button>
  </div>

  <script>
    const field = document.getElementById("field");
    const players = [];

    // Posiciones iniciales (7 jugadores)
    const initialPositions = [
      {x: 280, y: 350}, // Arquero
      {x: 150, y: 250},
      {x: 420, y: 250},
      {x: 80, y: 150},
      {x: 280, y: 150},
      {x: 520, y: 150},
      {x: 280, y: 50}, // Delantero
    ];

    initialPositions.forEach((pos, i) => {
      const player = document.createElement("div");
      player.className = "player";
      player.style.left = pos.x + "px";
      player.style.top = pos.y + "px";

      const input = document.createElement("input");
      input.value = "J" + (i+1);
      player.appendChild(input);

      // Drag & drop
      let offsetX, offsetY;
      player.onmousedown = (e) => {
        offsetX = e.offsetX;
        offsetY = e.offsetY;
        document.onmousemove = (ev) => {
          player.style.left = (ev.pageX - field.offsetLeft - offsetX) + "px";
          player.style.top = (ev.pageY - field.offsetTop - offsetY) + "px";
        };
        document.onmouseup = () => document.onmousemove = null;
      };

      field.appendChild(player);
      players.push(player);
    });

    // Guardar formación en localStorage
    function saveFormation() {
      const formation = players.map(p => ({
        name: p.querySelector("input").value,
        x: p.style.left,
        y: p.style.top
      }));
      localStorage.setItem("formation", JSON.stringify(formation));
      alert("Formación guardada ✅");
    }

    // Cargar formación
    function loadFormation() {
      const data = JSON.parse(localStorage.getItem("formation"));
      if (!data) return alert("No hay formación guardada");
      data.forEach((d, i) => {
        players[i].querySelector("input").value = d.name;
        players[i].style.left = d.x;
        players[i].style.top = d.y;
      });
      alert("Formación cargada 📂");
    }

    // Descargar imagen (simple: captura del campo)
    function downloadFormation() {
      html2canvas(field).then(canvas => {
        const link = document.createElement("a");
        link.download = "formacion.png";
        link.href = canvas.toDataURL();
        link.click();
      });
    }
  </script>
  <!-- Librería para capturas -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
</body>
</html>
