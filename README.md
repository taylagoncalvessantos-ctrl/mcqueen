<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Relâmpago McQueen: Corrida</title>
  <style>
    body {
      background-color: #1a1a1a;
      color: #fff;
      text-align: center;
      font-family: Arial, sans-serif;
    }
    canvas {
      background: #444;
      display: block;
      margin: 20px auto;
      border: 4px solid #e10600;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <h1>⚡ Relâmpago McQueen: Corrida ⚡</h1>
  <p>Use as setas ⬅️ e ➡️ do teclado para desviar dos obstáculos!</p>
  <canvas id="gameCanvas" width="400" height="500"></canvas>

  <script>
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");

    // Configuração do Jogador (McQueen)
    let mcqueen = { x: 175, y: 400, width: 50, height: 80, speed: 6 };
    let rightPressed = false;
    let leftPressed = false;

    // Configuração do Rival / Obstáculo
    let obstacle = { x: Math.random() * 350, y: -100, width: 50, height: 80, speed: 4 };
    let score = 0;
    let gameOver = false;

    // Controles
    document.addEventListener("keydown", (e) => {
      if (e.key === "ArrowRight") rightPressed = true;
      if (e.key === "ArrowLeft") leftPressed = true;
    });

    document.addEventListener("keyup", (e) => {
      if (e.key === "ArrowRight") rightPressed = false;
      if (e.key === "ArrowLeft") leftPressed = false;
    });

    // Lógica do Jogo
    function update() {
      if (gameOver) return;

      // Movimentação
      if (rightPressed && mcqueen.x < canvas.width - mcqueen.width) mcqueen.x += mcqueen.speed;
      if (leftPressed && mcqueen.x > 0) mcqueen.x -= mcqueen.speed;

      // Movimento do Obstáculo
      obstacle.y += obstacle.speed;
      if (obstacle.y > canvas.height) {
        obstacle.y = -100;
        obstacle.x = Math.random() * (canvas.width - obstacle.width);
        score += 10;
        obstacle.speed += 0.3; // Fica mais rápido com o tempo
      }

      // Detecção de Colisão
      if (
        mcqueen.x < obstacle.x + obstacle.width &&
        mcqueen.x + mcqueen.width > obstacle.x &&
        mcqueen.y < obstacle.y + obstacle.height &&
        mcqueen.y + mcqueen.height > obstacle.y
      ) {
        gameOver = true;
      }
    }

    // Desenho na Tela
    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Pista de Corrida
      ctx.strokeStyle = "#fff";
      ctx.setLineDash([20, 20]);
      ctx.beginPath();
      ctx.moveTo(200, 0);
      ctx.lineTo(200, 500);
      ctx.stroke();
      ctx.setLineDash([]);

      // McQueen (Vermelho com número 95 estilizado)
      ctx.fillStyle = "#e10600";
      ctx.fillRect(mcqueen.x, mcqueen.y, mcqueen.width, mcqueen.height);
      ctx.fillStyle = "#ffcc00"; // Relâmpago/Detalhe Amarelo
      ctx.fillRect(mcqueen.x + 10, mcqueen.y + 30, 30, 20);

      // Obstáculo (Carro Rival)
      ctx.fillStyle = "#222";
      ctx.fillRect(obstacle.x, obstacle.y, obstacle.width, obstacle.height);

      // Placar
      ctx.fillStyle = "#fff";
      ctx.font = "20px Arial";
      ctx.fillText(`Pontuação: ${score}`, 10, 30);

      // Tela de Fim de Jogo
      if (gameOver) {
        ctx.fillStyle = "#ff2222";
        ctx.font = "26px Arial";
        ctx.fillText("KACHOW! Fim de Jogo!", 65, 250);
        ctx.font = "16px Arial";
        ctx.fillStyle = "#fff";
        ctx.fillText("Recarregue a página para tentar de novo", 55, 280);
      }
    }

    function gameLoop() {
      update();
      draw();
      if (!gameOver) requestAnimationFrame(gameLoop);
    }

    gameLoop();
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Relâmpago McQueen: Corrida</title>
  <style>
    body {
      background-color: #1a1a1a;
      color: #fff;
      text-align: center;
      font-family: Arial, sans-serif;
    }
    canvas {
      background: #444;
      display: block;
      margin: 20px auto;
      border: 4px solid #e10600;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <h1>⚡ Relâmpago McQueen: Corrida ⚡</h1>
  <p>Use as setas ⬅️ e ➡️ do teclado para desviar dos obstáculos!</p>
  <canvas id="gameCanvas" width="400" height="500"></canvas>

  <script>
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");

    // Configuração do Jogador (McQueen)
    let mcqueen = { x: 175, y: 400, width: 50, height: 80, speed: 6 };
    let rightPressed = false;
    let leftPressed = false;

    // Configuração do Rival / Obstáculo
    let obstacle = { x: Math.random() * 350, y: -100, width: 50, height: 80, speed: 4 };
    let score = 0;
    let gameOver = false;

    // Controles
    document.addEventListener("keydown", (e) => {
      if (e.key === "ArrowRight") rightPressed = true;
      if (e.key === "ArrowLeft") leftPressed = true;
    });

    document.addEventListener("keyup", (e) => {
      if (e.key === "ArrowRight") rightPressed = false;
      if (e.key === "ArrowLeft") leftPressed = false;
    });

    // Lógica do Jogo
    function update() {
      if (gameOver) return;

      // Movimentação
      if (rightPressed && mcqueen.x < canvas.width - mcqueen.width) mcqueen.x += mcqueen.speed;
      if (leftPressed && mcqueen.x > 0) mcqueen.x -= mcqueen.speed;

      // Movimento do Obstáculo
      obstacle.y += obstacle.speed;
      if (obstacle.y > canvas.height) {
        obstacle.y = -100;
        obstacle.x = Math.random() * (canvas.width - obstacle.width);
        score += 10;
        obstacle.speed += 0.3; // Fica mais rápido com o tempo
      }

      // Detecção de Colisão
      if (
        mcqueen.x < obstacle.x + obstacle.width &&
        mcqueen.x + mcqueen.width > obstacle.x &&
        mcqueen.y < obstacle.y + obstacle.height &&
        mcqueen.y + mcqueen.height > obstacle.y
      ) {
        gameOver = true;
      }
    }

    // Desenho na Tela
    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Pista de Corrida
      ctx.strokeStyle = "#fff";
      ctx.setLineDash([20, 20]);
      ctx.beginPath();
      ctx.moveTo(200, 0);
      ctx.lineTo(200, 500);
      ctx.stroke();
      ctx.setLineDash([]);

      // McQueen (Vermelho com número 95 estilizado)
      ctx.fillStyle = "#e10600";
      ctx.fillRect(mcqueen.x, mcqueen.y, mcqueen.width, mcqueen.height);
      ctx.fillStyle = "#ffcc00"; // Relâmpago/Detalhe Amarelo
      ctx.fillRect(mcqueen.x + 10, mcqueen.y + 30, 30, 20);

      // Obstáculo (Carro Rival)
      ctx.fillStyle = "#222";
      ctx.fillRect(obstacle.x, obstacle.y, obstacle.width, obstacle.height);

      // Placar
      ctx.fillStyle = "#fff";
      ctx.font = "20px Arial";
      ctx.fillText(`Pontuação: ${score}`, 10, 30);

      // Tela de Fim de Jogo
      if (gameOver) {
        ctx.fillStyle = "#ff2222";
        ctx.font = "26px Arial";
        ctx.fillText("KACHOW! Fim de Jogo!", 65, 250);
        ctx.font = "16px Arial";
        ctx.fillStyle = "#fff";
        ctx.fillText("Recarregue a página para tentar de novo", 55, 280);
      }
    }

    function gameLoop() {
      update();
      draw();
      if (!gameOver) requestAnimationFrame(gameLoop);
    }

    gameLoop();
  </script>
</body>
</html>
