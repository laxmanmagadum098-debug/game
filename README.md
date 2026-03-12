<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pong Game</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            font-family: 'Arial', sans-serif;
        }

        .container {
            text-align: center;
        }

        h1 {
            color: white;
            margin-bottom: 20px;
            font-size: 2.5em;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        .game-wrapper {
            background: #1a1a1a;
            border: 3px solid #fff;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }

        canvas {
            display: block;
            background: #000;
            cursor: none;
        }

        .scoreboard {
            background: #222;
            color: white;
            padding: 15px;
            display: flex;
            justify-content: space-around;
            font-size: 1.5em;
            font-weight: bold;
        }

        .score-section {
            flex: 1;
        }

        .score-label {
            font-size: 0.8em;
            opacity: 0.7;
            margin-bottom: 5px;
        }

        .score-value {
            font-size: 2em;
            color: #4CAF50;
        }

        .instructions {
            color: white;
            margin-top: 20px;
            font-size: 0.9em;
            line-height: 1.6;
        }

        .controls {
            margin-bottom: 20px;
        }

        .controls p {
            margin: 5px 0;
        }

        .key {
            background: #667eea;
            padding: 3px 8px;
            border-radius: 4px;
            font-weight: bold;
        }

        .reset-button {
            margin-top: 15px;
            padding: 10px 20px;
            background: #4CAF50;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 1em;
            cursor: pointer;
            transition: background 0.3s ease;
        }

        .reset-button:hover {
            background: #45a049;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎮 PONG GAME 🎮</h1>
        <div class="game-wrapper">
            <canvas id="gameCanvas" width="800" height="400"></canvas>
            <div class="scoreboard">
                <div class="score-section">
                    <div class="score-label">PLAYER</div>
                    <div class="score-value" id="playerScore">0</div>
                </div>
                <div class="score-section">
                    <div class="score-label">COMPUTER</div>
                    <div class="score-value" id="computerScore">0</div>
                </div>
            </div>
        </div>
        <div class="instructions">
            <div class="controls">
                <p><span class="key">↑ UP</span> / <span class="key">↓ DOWN</span> - Move left paddle</p>
                <p><span class="key">MOUSE</span> - Move left paddle (Y-axis)</p>
                <p>First to 5 points wins!</p>
            </div>
            <button class="reset-button" onclick="resetGame()">Reset Game</button>
        </div>
    </div>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        // Game objects
        const paddleWidth = 10;
        const paddleHeight = 80;
        const ballSize = 8;

        let playerScore = 0;
        let computerScore = 0;

        // Player paddle (left side)
        const player = {
            x: 15,
            y: canvas.height / 2 - paddleHeight / 2,
            width: paddleWidth,
            height: paddleHeight,
            dy: 0,
            maxSpeed: 6
        };

        // Computer paddle (right side)
        const computer = {
            x: canvas.width - 25,
            y: canvas.height / 2 - paddleHeight / 2,
            width: paddleWidth,
            height: paddleHeight,
            dy: 0,
            speed: 4
        };

        // Ball
        const ball = {
            x: canvas.width / 2,
            y: canvas.height / 2,
            size: ballSize,
            dx: 5,
            dy: 5,
            maxSpeed: 8
        };

        // Keyboard input
        const keys = {};

        window.addEventListener('keydown', (e) => {
            keys[e.key.toLowerCase()] = true;

            if (e.key.toLowerCase() === 'arrowup' || e.key.toLowerCase() === 'w') {
                player.dy = -player.maxSpeed;
            }
            if (e.key.toLowerCase() === 'arrowdown' || e.key.toLowerCase() === 's') {
                player.dy = player.maxSpeed;
            }
        });

        window.addEventListener('keyup', (e) => {
            if (e.key.toLowerCase() === 'arrowup' || e.key.toLowerCase() === 'w' ||
                e.key.toLowerCase() === 'arrowdown' || e.key.toLowerCase() === 's') {
                player.dy = 0;
            }
        });

        // Mouse control
        canvas.addEventListener('mousemove', (e) => {
            const rect = canvas.getBoundingClientRect();
            const mouseY = e.clientY - rect.top;
            const paddleCenter = player.height / 2;

            // Smooth mouse following
            if (mouseY < player.y + paddleCenter) {
                player.dy = -player.maxSpeed;
            } else if (mouseY > player.y + paddleCenter) {
                player.dy = player.maxSpeed;
            } else {
                player.dy = 0;
            }

            // Update paddle position directly
            player.y = mouseY - paddleCenter;
        });

        // Update game state
        function update() {
            // Update player paddle
            player.y += player.dy;

            // Player paddle boundary
            if (player.y < 0) player.y = 0;
            if (player.y + player.height > canvas.height) {
                player.y = canvas.height - player.height;
            }

            // Computer AI
            const computerCenter = computer.y + computer.height / 2;
            const ballCenter = ball.y;

            if (computerCenter < ballCenter - 35) {
                computer.dy = computer.speed;
            } else if (computerCenter > ballCenter + 35) {
                computer.dy = -computer.speed;
            } else {
                computer.dy = 0;
            }

            computer.y += computer.dy;

            // Computer paddle boundary
            if (computer.y < 0) computer.y = 0;
            if (computer.y + computer.height > canvas.height) {
                computer.y = canvas.height - computer.height;
            }

            // Update ball position
            ball.x += ball.dx;
            ball.y += ball.dy;

            // Ball collision with top and bottom walls
            if (ball.y - ball.size < 0 || ball.y + ball.size > canvas.height) {
                ball.dy = -ball.dy;
                ball.y = Math.max(ball.size, Math.min(canvas.height - ball.size, ball.y));
            }

            // Ball collision with paddles
            if (ball.x - ball.size < player.x + player.width &&
                ball.y > player.y &&
                ball.y < player.y + player.height) {
                ball.dx = -ball.dx;
                ball.dx *= 1.05; // Slight speed increase
                ball.x = player.x + player.width + ball.size;

                // Add spin based on where ball hits the paddle
                const deltaY = ball.y - (player.y + player.height / 2);
                ball.dy += deltaY * 0.1;
            }

            if (ball.x + ball.size > computer.x &&
                ball.y > computer.y &&
                ball.y < computer.y + computer.height) {
                ball.dx = -ball.dx;
                ball.dx *= 1.05; // Slight speed increase
                ball.x = computer.x - ball.size;

                // Add spin based on where ball hits the paddle
                const deltaY = ball.y - (computer.y + computer.height / 2);
                ball.dy += deltaY * 0.1;
            }

            // Ball out of bounds (scoring)
            if (ball.x < 0) {
                computerScore++;
                document.getElementById('computerScore').textContent = computerScore;
                resetBall();
                checkWin();
            }

            if (ball.x > canvas.width) {
                playerScore++;
                document.getElementById('playerScore').textContent = playerScore;
                resetBall();
                checkWin();
            }

            // Speed limit
            const speed = Math.sqrt(ball.dx * ball.dx + ball.dy * ball.dy);
            if (speed > ball.maxSpeed) {
                ball.dx = (ball.dx / speed) * ball.maxSpeed;
                ball.dy = (ball.dy / speed) * ball.maxSpeed;
            }
        }

        // Draw game
        function draw() {
            // Clear canvas
            ctx.fillStyle = '#000';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Draw center line
            ctx.strokeStyle = '#fff';
            ctx.setLineDash([10, 10]);
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(canvas.width / 2, 0);
            ctx.lineTo(canvas.width / 2, canvas.height);
            ctx.stroke();
            ctx.setLineDash([]);

            // Draw paddles
            ctx.fillStyle = '#fff';
            ctx.fillRect(player.x, player.y, player.width, player.height);
            ctx.fillRect(computer.x, computer.y, computer.width, computer.height);

            // Draw ball with glow effect
            ctx.shadowColor = '#4CAF50';
            ctx.shadowBlur = 15;
            ctx.fillStyle = '#4CAF50';
            ctx.beginPath();
            ctx.arc(ball.x, ball.y, ball.size, 0, Math.PI * 2);
            ctx.fill();
            ctx.shadowBlur = 0;
        }

        // Reset ball
        function resetBall() {
            ball.x = canvas.width / 2;
            ball.y = canvas.height / 2;
            ball.dx = (Math.random() > 0.5 ? 1 : -1) * 5;
            ball.dy = (Math.random() - 0.5) * 8;
        }

        // Check for win condition
        function checkWin() {
            if (playerScore >= 5 || computerScore >= 5) {
                setTimeout(() => {
                    const winner = playerScore >= 5 ? 'You Win! 🎉' : 'Computer Wins! 🤖';
                    alert(winner + '\nFinal Score: ' + playerScore + ' - ' + computerScore);
                    resetGame();
                }, 300);
            }
        }

        // Reset game
        function resetGame() {
            playerScore = 0;
            computerScore = 0;
            document.getElementById('playerScore').textContent = playerScore;
            document.getElementById('computerScore').textContent = computerScore;
            resetBall();
        }

        // Game loop
        function gameLoop() {
            update();
            draw();
            requestAnimationFrame(gameLoop);
        }

        // Start game
        gameLoop();
    </script>
</body>
</html>
