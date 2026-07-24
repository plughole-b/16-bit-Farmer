# 16-bit-Farmer

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>16-Bit Tractor Farmer</title>
    <style>
        body {
            background-color: #1a1a2e;
            color: #ffffff;
            font-family: 'Courier New', Courier, monospace;
            text-align: center;
            margin: 0;
            padding: 20px;
        }
        canvas {
            background-color: #5c4033;
            box-shadow: 0 0 20px rgba(0,0,0,0.8);
            image-rendering: pixelated; /* Gives it that retro 16-bit feel */
            border: 4px solid #fff;
        }
        #instructions {
            margin-bottom: 10px;
            font-size: 18px;
        }
        .highlight {
            color: #f39c12;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <h1>🚜 16-Bit Tractor Farmer</h1>
    <div id="instructions">
        Move: <span class="highlight">WASD</span> or <span class="highlight">Arrows</span> | 
        Plant/Harvest: <span class="highlight">SPACE</span> | 
        Upgrade Tractor: <span class="highlight">U</span>
    </div>
    
    <canvas id="gameCanvas" width="640" height="640"></canvas>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        // Game Constants
        const TILE_SIZE = 32;
        const COLS = 20;
        const ROWS = 20;
        const GROWTH_TIME = 4000; // 4 seconds to grow

        // Economy & Upgrades
        let money = 20;
        let tractorLevel = 1;
        const MAX_LEVEL = 3;
        const PLANT_COST = 2;
        const HARVEST_REWARD = 10;
        const UPGRADE_COSTS = { 2: 100, 3: 500 };

        // Player (Tractor) State
        let player = {
            x: 10,
            y: 10,
            dir: 'UP'
        };

        // Grid Initialization (0 = Dirt, 1 = Planted, 2 = Ready to Harvest)
        let grid = [];
        for (let y = 0; y < ROWS; y++) {
            let row = [];
            for (let x = 0; x < COLS; x++) {
                row.push({ state: 0, plantTime: 0 });
            }
            grid.push(row);
        }

        // Input Handling
        window.addEventListener('keydown', (e) => {
            let nextX = player.x;
            let nextY = player.y;

            if (e.key === 'w' || e.key === 'ArrowUp') { nextY--; player.dir = 'UP'; }
            if (e.key === 's' || e.key === 'ArrowDown') { nextY++; player.dir = 'DOWN'; }
            if (e.key === 'a' || e.key === 'ArrowLeft') { nextX--; player.dir = 'LEFT'; }
            if (e.key === 'd' || e.key === 'ArrowRight') { nextX++; player.dir = 'RIGHT'; }

            // Keep within bounds
            if (nextX >= 0 && nextX < COLS) player.x = nextX;
            if (nextY >= 0 && nextY < ROWS) player.y = nextY;

            if (e.key === ' ') interact();
            if (e.key === 'u' || e.key === 'U') buyUpgrade();
        });

        // Core Actions
        function interact() {
            let radius = tractorLevel - 1; // Lvl 1: 1x1, Lvl 2: 3x3, Lvl 3: 5x5
            
            for (let y = player.y - radius; y <= player.y + radius; y++) {
                for (let x = player.x - radius; x <= player.x + radius; x++) {
                    if (x >= 0 && x < COLS && y >= 0 && y < ROWS) {
                        let tile = grid[y][x];
                        
                        // Plant
                        if (tile.state === 0 && money >= PLANT_COST) {
                            tile.state = 1;
                            tile.plantTime = Date.now();
                            money -= PLANT_COST;
                        } 
                        // Harvest
                        else if (tile.state === 2) {
                            tile.state = 0;
                            money += HARVEST_REWARD;
                        }
                    }
                }
            }
        }

        function buyUpgrade() {
            if (tractorLevel >= MAX_LEVEL) return;
            
            let cost = UPGRADE_COSTS[tractorLevel + 1];
            if (money >= cost) {
                money -= cost;
                tractorLevel++;
            }
        }

        // Game Loop
        function update() {
            let now = Date.now();
            
            // Handle Crop Growth
            for (let y = 0; y < ROWS; y++) {
                for (let x = 0; x < COLS; x++) {
                    let tile = grid[y][x];
                    if (tile.state === 1 && now - tile.plantTime > GROWTH_TIME) {
                        tile.state = 2; // Crop is grown!
                    }
                }
            }
        }

        function draw() {
            // Clear Screen (Dirt Background is handled by canvas CSS, but we draw grid lines)
            ctx.fillStyle = '#8B5A2B'; // Base dirt
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Draw Grid & Crops
            for (let y = 0; y < ROWS; y++) {
                for (let x = 0; x < COLS; x++) {
                    let tile = grid[y][x];
                    let pX = x * TILE_SIZE;
                    let pY = y * TILE_SIZE;

                    // Grid border
                    ctx.strokeStyle = '#6e451e';
                    ctx.strokeRect(pX, pY, TILE_SIZE, TILE_SIZE);

                    if (tile.state === 1) {
                        // Planted (Seedlings)
                        ctx.fillStyle = '#228B22';
                        ctx.fillRect(pX + 12, pY + 12, 8, 8);
                    } else if (tile.state === 2) {
                        // Grown (Wheat/Corn)
                        ctx.fillStyle = '#FFD700';
                        ctx.fillRect(pX + 4, pY + 4, TILE_SIZE - 8, TILE_SIZE - 8);
                        ctx.fillStyle = '#DAA520';
                        ctx.fillRect(pX + 12, pY + 4, 8, TILE_SIZE - 8); // texture line
                    }
                }
            }

            // Draw Action Highlight (Shows tractor upgrade radius)
            let radius = tractorLevel - 1;
            ctx.fillStyle = 'rgba(255, 255, 255, 0.2)';
            for (let y = player.y - radius; y <= player.y + radius; y++) {
                for (let x = player.x - radius; x <= player.x + radius; x++) {
                    if (x >= 0 && x < COLS && y >= 0 && y < ROWS) {
                        ctx.fillRect(x * TILE_SIZE, y * TILE_SIZE, TILE_SIZE, TILE_SIZE);
                    }
                }
            }

            // Draw Tractor
            let tpX = player.x * TILE_SIZE;
            let tpY = player.y * TILE_SIZE;
            
            ctx.fillStyle = '#DC143C'; // Red Body
            ctx.fillRect(tpX + 4, tpY + 4, TILE_SIZE - 8, TILE_SIZE - 8);
            
            ctx.fillStyle = '#000000'; // Wheels
            if (player.dir === 'UP' || player.dir === 'DOWN') {
                ctx.fillRect(tpX, tpY + 6, 4, 20); // Left tire
                ctx.fillRect(tpX + 28, tpY + 6, 4, 20); // Right tire
            } else {
                ctx.fillRect(tpX + 6, tpY, 20, 4); // Top tire
                ctx.fillRect(tpX + 6, tpY + 28, 20, 4); // Bottom tire
            }

            ctx.fillStyle = '#87CEEB'; // Window
            ctx.fillRect(tpX + 10, tpY + 10, 12, 12);

            // Draw HUD (Heads Up Display)
            ctx.fillStyle = 'rgba(0, 0, 0, 0.7)';
            ctx.fillRect(0, 0, canvas.width, 40);

            ctx.fillStyle = '#FFFFFF';
            ctx.font = '20px Courier New';
            ctx.textAlign = 'left';
            ctx.fillText(`$$${money}`, 10, 26);

            ctx.textAlign = 'center';
            ctx.fillText(`Lvl ${tractorLevel} Tractor`, canvas.width / 2, 26);

            ctx.textAlign = 'right';
            if (tractorLevel < MAX_LEVEL) {
                let cost = UPGRADE_COSTS[tractorLevel + 1];
                ctx.fillStyle = money >= cost ? '#00FF00' : '#FF0000';
                ctx.fillText(`Press U to Upgrade ($${cost})`, canvas.width - 10, 26);
            } else {
                ctx.fillStyle = '#FFD700';
                ctx.fillText(`MAX LEVEL`, canvas.width - 10, 26);
            }
        }

        function loop() {
            update();
            draw();
            requestAnimationFrame(loop);
        }

        // Start Game
        loop();

    </script>
</body>
</html>
