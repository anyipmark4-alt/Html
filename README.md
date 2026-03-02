<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Danger Strike - Tactical FPS</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Black+Ops+One&family=Roboto+Mono:wght@400;700&display=swap');
        
        body { margin: 0; overflow: hidden; background: #000; font-family: 'Roboto Mono', monospace; }
        #gameCanvas { display: block; }
        
        .cod-font { font-family: 'Black Ops One', cursive; }
        
        .hud-text {
            text-shadow: 0 0 10px rgba(0, 255, 0, 0.8);
        }
        
        .damage-overlay {
            background: radial-gradient(circle, transparent 50%, rgba(255,0,0,0.8) 100%);
            opacity: 0;
            transition: opacity 0.3s;
            pointer-events: none;
        }
        
        .weapon-recoil {
            animation: recoil 0.1s ease-out;
        }
        
        @keyframes recoil {
            0% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-20px) scale(1.1); }
            100% { transform: translateY(0) scale(1); }
        }
        
        .crosshair {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 20px;
            height: 20px;
            pointer-events: none;
        }
        
        .crosshair::before, .crosshair::after {
            content: '';
            position: absolute;
            background: rgba(0, 255, 0, 0.8);
            box-shadow: 0 0 10px rgba(0, 255, 0, 0.8);
        }
        
        .crosshair::before { width: 2px; height: 20px; left: 9px; top: 0; }
        .crosshair::after { width: 20px; height: 2px; left: 0; top: 9px; }
        
        .menu-bg {
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
        }
        
        .btn-tactical {
            background: linear-gradient(135deg, #e94560 0%, #c23a51 100%);
            border: 2px solid #ff6b6b;
            box-shadow: 0 4px 15px rgba(233, 69, 96, 0.4);
            transition: all 0.3s;
        }
        
        .btn-tactical:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(233, 69, 96, 0.6);
        }
        
        .kill-feed-item {
            animation: slideIn 0.5s ease-out;
        }
        
        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        
        #minimap {
            background: rgba(0, 20, 0, 0.8);
            border: 2px solid rgba(0, 255, 0, 0.5);
            border-radius: 50%;
        }
    </style>
</head>
<body class="text-white select-none">

    <!-- Main Menu -->
    <div id="mainMenu" class="fixed inset-0 menu-bg z-50 flex flex-col items-center justify-center">
        <div class="text-center mb-12">
            <h1 class="cod-font text-7xl md:text-9xl mb-4 tracking-wider" style="color: #e94560; text-shadow: 0 0 30px rgba(233, 69, 96, 0.8);">
                DANGER STRIKE
            </h1>
            <p class="text-xl text-gray-400 tracking-[0.3em]">TACTICAL COMBAT SIMULATION</p>
        </div>
        
        <div class="space-y-4 w-80">
            <button onclick="startGame('adventure')" class="btn-tactical w-full py-4 text-xl font-bold rounded uppercase tracking-wider">
                Adventure Mode
            </button>
            <button onclick="showMultiplayerMenu()" class="btn-tactical w-full py-4 text-xl font-bold rounded uppercase tracking-wider">
                Multiplayer
            </button>
            <button onclick="openSettings()" class="bg-gray-800 border-2 border-gray-600 w-full py-3 text-lg font-bold rounded uppercase tracking-wider hover:bg-gray-700 transition">
                Settings
            </button>
        </div>
        
        <div class="mt-12 text-sm text-gray-500">
            v1.0.0 Alpha Build • WebGL Enabled
        </div>
    </div>

    <!-- Multiplayer Menu -->
    <div id="multiplayerMenu" class="hidden fixed inset-0 menu-bg z-50 flex flex-col items-center justify-center">
        <h2 class="cod-font text-5xl mb-8 text-red-500">MULTIPLAYER</h2>
        
        <div class="bg-gray-900/80 p-8 rounded-lg border border-gray-700 max-w-2xl w-full mx-4">
            <div class="flex justify-between items-center mb-6">
                <span class="text-2xl">Server Browser</span>
                <span class="text-green-400">● Online</span>
            </div>
            
            <div class="space-y-3 mb-6" id="serverList">
                <div class="bg-gray-800 p-4 rounded flex justify-between items-center cursor-pointer hover:bg-gray-700 transition" onclick="joinServer('server1')">
                    <div>
                        <div class="font-bold text-lg">[EU] Danger Zone - TDM</div>
                        <div class="text-sm text-gray-400">Map: Urban Assault | Players: 12/16</div>
                    </div>
                    <div class="text-green-400 text-sm">32ms</div>
                </div>
                <div class="bg-gray-800 p-4 rounded flex justify-between items-center cursor-pointer hover:bg-gray-700 transition" onclick="joinServer('server2')">
                    <div>
                        <div class="font-bold text-lg">[US] Spec Ops - Hardcore</div>
                        <div class="text-sm text-gray-400">Map: Desert Storm | Players: 8/16</div>
                    </div>
                    <div class="text-yellow-400 text-sm">68ms</div>
                </div>
                <div class="bg-gray-800 p-4 rounded flex justify-between items-center cursor-pointer hover:bg-gray-700 transition" onclick="joinServer('server3')">
                    <div>
                        <div class="font-bold text-lg">[ASIA] Rapid Fire</div>
                        <div class="text-sm text-gray-400">Map: Shipment | Players: 14/16</div>
                    </div>
                    <div class="text-red-400 text-sm">124ms</div>
                </div>
            </div>
            
            <div class="flex gap-4">
                <button onclick="createPrivateMatch()" class="flex-1 bg-blue-600 hover:bg-blue-700 py-3 rounded font-bold transition">
                    Create Private Match
                </button>
                <button onclick="backToMain()" class="px-6 bg-gray-700 hover:bg-gray-600 py-3 rounded font-bold transition">
                    Back
                </button>
            </div>
        </div>
    </div>

    <!-- HUD -->
    <div id="hud" class="hidden fixed inset-0 pointer-events-none z-40">
        <!-- Damage Overlay -->
        <div id="damageOverlay" class="damage-overlay fixed inset-0"></div>
        
        <!-- Crosshair -->
        <div class="crosshair"></div>
        
        <!-- Ammo Counter -->
        <div class="absolute bottom-8 right-8 text-right">
            <div class="text-6xl font-bold hud-text" id="ammoCount">30</div>
            <div class="text-xl text-gray-400" id="reserveAmmo">/ 120</div>
            <div class="text-sm text-green-400 mt-1" id="weaponName">M4A1-ASSAULT</div>
        </div>
        
        <!-- Health & Armor -->
        <div class="absolute bottom-8 left-8">
            <div class="flex items-end gap-4">
                <div>
                    <div class="text-xs text-gray-400 mb-1">HEALTH</div>
                    <div class="w-48 h-6 bg-gray-900 border border-gray-600 rounded overflow-hidden">
                        <div id="healthBar" class="h-full bg-gradient-to-r from-red-600 to-red-400 transition-all duration-300" style="width: 100%"></div>
                    </div>
                </div>
                <div>
                    <div class="text-xs text-gray-400 mb-1">ARMOR</div>
                    <div class="w-32 h-6 bg-gray-900 border border-gray-600 rounded overflow-hidden">
                        <div id="armorBar" class="h-full bg-gradient-to-r from-blue-600 to-blue-400 transition-all duration-300" style="width: 100%"></div>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- Minimap -->
        <div class="absolute top-8 right-8">
            <canvas id="minimap" width="150" height="150" class="shadow-lg"></canvas>
            <div class="text-center text-xs text-green-400 mt-1">RADAR</div>
        </div>
        
        <!-- Score -->
        <div class="absolute top-8 left-1/2 transform -translate-x-1/2 text-center">
            <div class="bg-black/50 px-6 py-2 rounded-lg border border-gray-600">
                <div class="text-3xl font-bold hud-text">
                    <span id="teamScore" class="text-blue-400">0</span> - <span id="enemyScore" class="text-red-400">0</span>
                </div>
                <div class="text-xs text-gray-400 mt-1">TEAM DEATHMATCH</div>
            </div>
        </div>
        
        <!-- Kill Feed -->
        <div id="killFeed" class="absolute top-20 right-8 w-64 space-y-2 text-right">
        </div>
        
        <!-- Weapon -->
        <div id="weaponView" class="absolute bottom-0 left-1/2 transform -translate-x-1/2 translate-y-20 transition-transform duration-100">
            <div class="w-96 h-64 bg-gradient-to-t from-gray-800 to-gray-700 rounded-t-3xl border-t-4 border-gray-600 relative">
                <div class="absolute top-4 left-1/2 transform -translate-x-1/2 w-32 h-8 bg-gray-900 rounded"></div>
                <div class="absolute bottom-0 left-1/2 transform -translate-x-1/2 w-16 h-32 bg-gray-900 rounded-t-lg"></div>
            </div>
        </div>
        
        <!-- Hit Marker -->
        <div id="hitMarker" class="hidden absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2">
            <svg width="40" height="40" viewBox="0 0 40 40">
                <path d="M20 0 L20 10 M20 30 L20 40 M0 20 L10 20 M30 20 L40 20" stroke="white" stroke-width="2"/>
                <path d="M20 0 L20 10 M20 30 L20 40 M0 20 L10 20 M30 20 L40 20" stroke="red" stroke-width="2" transform="rotate(45 20 20)"/>
            </svg>
        </div>
    </div>

    <!-- Pause Menu -->
    <div id="pauseMenu" class="hidden fixed inset-0 bg-black/90 z-50 flex items-center justify-center">
        <div class="text-center">
            <h2 class="cod-font text-5xl mb-8">PAUSED</h2>
            <div class="space-y-4">
                <button onclick="resumeGame()" class="btn-tactical px-12 py-3 rounded text-xl font-bold block w-full">RESUME</button>
                <button onclick="backToMain()" class="bg-gray-800 border-2 border-gray-600 px-12 py-3 rounded text-xl font-bold block w-full hover:bg-gray-700">QUIT</button>
            </div>
        </div>
    </div>

    <!-- Game Canvas -->
    <canvas id="gameCanvas" class="hidden"></canvas>

    <script>
        // Game State
        const gameState = {
            mode: null,
            isPlaying: false,
            isPaused: false,
            health: 100,
            armor: 100,
            ammo: 30,
            reserveAmmo: 120,
            score: 0,
            kills: 0,
            deaths: 0,
            wave: 1
        };

        // Three.js Setup
        let scene, camera, renderer;
        let player, weapon;
        let enemies = [];
        let bullets = [];
        let particles = [];
        let moveForward = false, moveBackward = false, moveLeft = false, moveRight = false;
        let canShoot = true;
        let isAiming = false;
        let lastTime = performance.now();

        // Audio Context
        let synth, noiseSynth;
        let audioInitialized = false;

        async function initAudio() {
            if (audioInitialized) return;
            await Tone.start();
            
            // Gunshot sound
            noiseSynth = new Tone.NoiseSynth({
                noise: { type: 'white' },
                envelope: { attack: 0.001, decay: 0.1, sustain: 0 }
            }).toDestination();
            noiseSynth.volume.value = -10;
            
            // Hit sound
            synth = new Tone.PolySynth(Tone.Synth).toDestination();
            synth.volume.value = -15;
            
            audioInitialized = true;
        }

        function playShootSound() {
            if (!audioInitialized) return;
            noiseSynth.triggerAttackRelease("8n");
        }

        function playHitSound() {
            if (!audioInitialized) return;
            synth.triggerAttackRelease(["C5", "E5"], "16n");
        }

        function playReloadSound() {
            if (!audioInitialized) return;
            const reloadSynth = new Tone.MembraneSynth().toDestination();
            reloadSynth.triggerAttackRelease("C2", "8n");
            setTimeout(() => reloadSynth.triggerAttackRelease("E2", "8n"), 200);
        }

        // Initialize Three.js
        function initThree() {
            const canvas = document.getElementById('gameCanvas');
            canvas.classList.remove('hidden');
            
            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x87CEEB);
            scene.fog = new THREE.Fog(0x87CEEB, 10, 100);
            
            camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.y = 2;
            
            renderer = new THREE.WebGLRenderer({ canvas: canvas, antialias: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.shadowMap.enabled = true;
            
            // Lighting
            const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
            scene.add(ambientLight);
            
            const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
            dirLight.position.set(50, 100, 50);
            dirLight.castShadow = true;
            scene.add(dirLight);
            
            createEnvironment();
            createWeapon();
            
            window.addEventListener('resize', onWindowResize, false);
            document.addEventListener('keydown', onKeyDown, false);
            document.addEventListener('keyup', onKeyUp, false);
            document.addEventListener('mousedown', onMouseDown, false);
            document.addEventListener('mouseup', onMouseUp, false);
            document.addEventListener('mousemove', onMouseMove, false);
            document.addEventListener('pointerlockchange', onPointerLockChange, false);
        }

        function createEnvironment() {
            // Ground
            const groundGeometry = new THREE.PlaneGeometry(200, 200);
            const groundMaterial = new THREE.MeshStandardMaterial({ 
                color: 0x3d3d3d,
                roughness: 0.8
            });
            const ground = new THREE.Mesh(groundGeometry, groundMaterial);
            ground.rotation.x = -Math.PI / 2;
            ground.receiveShadow = true;
            scene.add(ground);
            
            // Grid helper for tactical look
            const gridHelper = new THREE.GridHelper(200, 50, 0x555555, 0x444444);
            scene.add(gridHelper);
            
            // Buildings/Obstacles
            for (let i = 0; i < 20; i++) {
                const height = Math.random() * 10 + 2;
                const geometry = new THREE.BoxGeometry(
                    Math.random() * 10 + 5,
                    height,
                    Math.random() * 10 + 5
                );
                const material = new THREE.MeshStandardMaterial({ 
                    color: Math.random() > 0.5 ? 0x666666 : 0x555555 
                });
                const building = new THREE.Mesh(geometry, material);
                building.position.set(
                    (Math.random() - 0.5) * 150,
                    height / 2,
                    (Math.random() - 0.5) * 150
                );
                building.castShadow = true;
                building.receiveShadow = true;
                scene.add(building);
            }
            
            // Enemy spawn points
            spawnEnemies();
        }

        function createWeapon() {
            const weaponGroup = new THREE.Group();
            
            // Gun body
            const bodyGeo = new THREE.BoxGeometry(0.1, 0.15, 0.6);
            const bodyMat = new THREE.MeshStandardMaterial({ color: 0x2a2a2a });
            const body = new THREE.Mesh(bodyGeo, bodyMat);
            weaponGroup.add(body);
            
            // Barrel
            const barrelGeo = new THREE.CylinderGeometry(0.02, 0.02, 0.3);
            const barrelMat = new THREE.MeshStandardMaterial({ color: 0x1a1a1a });
            const barrel = new THREE.Mesh(barrelGeo, barrelMat);
            barrel.rotation.x = Math.PI / 2;
            barrel.position.z = -0.4;
            weaponGroup.add(barrel);
            
            // Magazine
            const magGeo = new THREE.BoxGeometry(0.08, 0.2, 0.15);
            const magMat = new THREE.MeshStandardMaterial({ color: 0x1a1a1a });
            const mag = new THREE.Mesh(magGeo, magMat);
            mag.position.y = -0.15;
            mag.position.z = 0.1;
            mag.rotation.x = 0.2;
            weaponGroup.add(mag);
            
            weaponGroup.position.set(0.3, -0.2, -0.5);
            camera.add(weaponGroup);
            scene.add(camera);
            
            weapon = weaponGroup;
        }

        function spawnEnemies() {
            for (let i = 0; i < 5; i++) {
                createEnemy();
            }
        }

        function createEnemy() {
            const enemyGroup = new THREE.Group();
            
            // Body
            const bodyGeo = new THREE.CapsuleGeometry(0.5, 1.5, 4, 8);
            const bodyMat = new THREE.MeshStandardMaterial({ color: 0x8B0000 });
            const body = new THREE.Mesh(bodyGeo, bodyMat);
            body.position.y = 1;
            enemyGroup.add(body);
            
            // Head
            const headGeo = new THREE.SphereGeometry(0.3, 8, 8);
            const headMat = new THREE.MeshStandardMaterial({ color: 0xff0000 });
            const head = new THREE.Mesh(headGeo, headMat);
            head.position.y = 2;
            enemyGroup.add(head);
            
            // Random position away from player
            let x, z;
            do {
                x = (Math.random() - 0.5) * 100;
                z = (Math.random() - 0.5) * 100;
            } while (Math.sqrt(x*x + z*z) < 10);
            
            enemyGroup.position.set(x, 0, z);
            enemyGroup.userData = { 
                health: 100, 
                speed: 0.05 + Math.random() * 0.05,
                lastShot: 0
            };
            
            scene.add(enemyGroup);
            enemies.push(enemyGroup);
        }

        function shoot() {
            if (!canShoot || gameState.ammo <= 0) {
                if (gameState.ammo <= 0) reload();
                return;
            }
            
            gameState.ammo--;
            updateHUD();
            playShootSound();
            
            // Recoil animation
            const weaponView = document.getElementById('weaponView');
            weaponView.classList.remove('weapon-recoil');
            void weaponView.offsetWidth;
            weaponView.classList.add('weapon-recoil');
            
            // Muzzle flash
            const flash = new THREE.PointLight(0xffff00, 2, 10);
            flash.position.set(0, 0, -1);
            camera.add(flash);
            setTimeout(() => camera.remove(flash), 50);
            
            // Raycasting for hit detection
            const raycaster = new THREE.Raycaster();
            raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
            
            const intersects = raycaster.intersectObjects(enemies, true);
            
            if (intersects.length > 0) {
                const hitObject = intersects[0].object.parent;
                const damage = Math.random() > 0.8 ? 100 : 34; // Headshot or body
                
                hitObject.userData.health -= damage;
                
                // Hit marker
                const hitMarker = document.getElementById('hitMarker');
                hitMarker.classList.remove('hidden');
                setTimeout(() => hitMarker.classList.add('hidden'), 100);
                
                playHitSound();
                
                // Blood particle effect
                createBloodEffect(intersects[0].point);
                
                if (hitObject.userData.health <= 0) {
                    killEnemy(hitObject);
                }
            }
            
            canShoot = false;
            setTimeout(() => canShoot = true, 100); // Fire rate
        }

        function createBloodEffect(position) {
            for (let i = 0; i < 10; i++) {
                const particle = new THREE.Mesh(
                    new THREE.BoxGeometry(0.05, 0.05, 0.05),
                    new THREE.MeshBasicMaterial({ color: 0x8B0000 })
                );
                particle.position.copy(position);
                particle.velocity = new THREE.Vector3(
                    (Math.random() - 0.5) * 0.5,
                    Math.random() * 0.5,
                    (Math.random() - 0.5) * 0.5
                );
                scene.add(particle);
                particles.push(particle);
            }
        }

        function killEnemy(enemy) {
            scene.remove(enemy);
            enemies = enemies.filter(e => e !== enemy);
            gameState.kills++;
            gameState.score += 100;
            
            addKillFeed("You", "Enemy", "M4A1");
            
            // Respawn enemy
            setTimeout(createEnemy, 3000);
            
            // Check wave completion
            if (enemies.length === 0) {
                gameState.wave++;
                setTimeout(spawnEnemies, 2000);
            }
        }

        function reload() {
            if (gameState.reserveAmmo <= 0 || gameState.ammo === 30) return;
            
            playReloadSound();
            canShoot = false;
            
            const needed = 30 - gameState.ammo;
            const available = Math.min(needed, gameState.reserveAmmo);
            
            setTimeout(() => {
                gameState.ammo += available;
                gameState.reserveAmmo -= available;
                canShoot = true;
                updateHUD();
            }, 1500);
        }

        function updateEnemies() {
            const time = performance.now() * 0.001;
            
            enemies.forEach(enemy => {
                if (!enemy.parent) return;
                
                // Simple AI: Move toward player
                const direction = new THREE.Vector3();
                direction.subVectors(camera.position, enemy.position);
                direction.y = 0;
                direction.normalize();
                
                const distance = enemy.position.distanceTo(camera.position);
                
                if (distance > 2) {
                    enemy.position.add(direction.multiplyScalar(enemy.userData.speed));
                    enemy.lookAt(camera.position.x, enemy.position.y, camera.position.z);
                }
                
                // Enemy shooting
                if (distance < 20 && time - enemy.userData.lastShot > 2) {
                    enemy.userData.lastShot = time;
                    takeDamage(10);
                }
            });
        }

        function takeDamage(amount) {
            if (gameState.armor > 0) {
                gameState.armor -= amount;
                if (gameState.armor < 0) {
                    gameState.health += gameState.armor;
                    gameState.armor = 0;
                }
            } else {
                gameState.health -= amount;
            }
            
            // Damage overlay
            const overlay = document.getElementById('damageOverlay');
            overlay.style.opacity = '1';
            setTimeout(() => overlay.style.opacity = '0', 300);
            
            updateHUD();
            
            if (gameState.health <= 0) {
                respawn();
            }
        }

        function respawn() {
            gameState.deaths++;
            gameState.health = 100;
            gameState.armor = 100;
            camera.position.set(0, 2, 0);
            updateHUD();
        }

        function updateParticles() {
            particles.forEach((p, index) => {
                p.position.add(p.velocity);
                p.velocity.y -= 0.01; // Gravity
                p.scale.multiplyScalar(0.95);
                
                if (p.scale.x < 0.01) {
                    scene.remove(p);
                    particles.splice(index, 1);
                }
            });
        }

        function updateMovement() {
            const speed = 0.15;
            const direction = new THREE.Vector3();
            
            if (moveForward) direction.z -= 1;
            if (moveBackward) direction.z += 1;
            if (moveLeft) direction.x -= 1;
            if (moveRight) direction.x += 1;
            
            if (direction.length() > 0) {
                direction.normalize();
                direction.applyQuaternion(camera.quaternion);
                direction.y = 0;
                camera.position.add(direction.multiplyScalar(speed));
            }
            
            // Boundary check
            camera.position.x = Math.max(-95, Math.min(95, camera.position.x));
            camera.position.z = Math.max(-95, Math.min(95, camera.position.z));
        }

        function updateMinimap() {
            const canvas = document.getElementById('minimap');
            const ctx = canvas.getContext('2d');
            
            ctx.fillStyle = 'rgba(0, 20, 0, 0.8)';
            ctx.fillRect(0, 0, 150, 150);
            
            const scale = 0.5;
            const offsetX = 75;
            const offsetY = 75;
            
            // Draw player
            ctx.fillStyle = '#00ff00';
            ctx.beginPath();
            ctx.arc(offsetX, offsetY, 4, 0, Math.PI * 2);
            ctx.fill();
            
            // Draw enemies
            ctx.fillStyle = '#ff0000';
            enemies.forEach(enemy => {
                const x = offsetX + (enemy.position.x - camera.position.x) * scale;
                const y = offsetY + (enemy.position.z - camera.position.z) * scale;
                ctx.beginPath();
                ctx.arc(x, y, 3, 0, Math.PI * 2);
                ctx.fill();
            });
        }

        function animate() {
            if (!gameState.isPlaying || gameState.isPaused) return;
            
            requestAnimationFrame(animate);
            
            updateMovement();
            updateEnemies();
            updateParticles();
            updateMinimap();
            
            renderer.render(scene, camera);
        }

        function updateHUD() {
            document.getElementById('ammoCount').textContent = gameState.ammo;
            document.getElementById('reserveAmmo').textContent = '/ ' + gameState.reserveAmmo;
            document.getElementById('healthBar').style.width = gameState.health + '%';
            document.getElementById('armorBar').style.width = gameState.armor + '%';
            document.getElementById('teamScore').textContent = gameState.kills;
        }

        function addKillFeed(killer, victim, weapon) {
            const feed = document.getElementById('killFeed');
            const item = document.createElement('div');
            item.className = 'kill-feed-item bg-black/50 px-3 py-1 rounded text-sm';
            item.innerHTML = `<span class="text-blue-400">${killer}</span> <span class="text-gray-400">[${weapon}]</span> <span class="text-red-400">${victim}</span>`;
            feed.appendChild(item);
            
            if (feed.children.length > 5) feed.removeChild(feed.firstChild);
            setTimeout(() => item.remove(), 5000);
        }

        // Input Handling
        function onKeyDown(event) {
            switch (event.code) {
                case 'KeyW': moveForward = true; break;
                case 'KeyS': moveBackward = true; break;
                case 'KeyA': moveLeft = true; break;
                case 'KeyD': moveRight = true; break;
                case 'KeyR': reload(); break;
                case 'Escape': togglePause(); break;
            }
        }

        function onKeyUp(event) {
            switch (event.code) {
                case 'KeyW': moveForward = false; break;
                case 'KeyS': moveBackward = false; break;
                case 'KeyA': moveLeft = false; break;
                case 'KeyD': moveRight = false; break;
            }
        }

        let isPointerLocked = false;

        function onMouseDown(event) {
            if (event.button === 0 && gameState.isPlaying && !gameState.isPaused) {
                shoot();
            }
        }

        function onMouseUp(event) {
            // Auto-fire handling if needed
        }

        function onMouseMove(event) {
            if (!isPointerLocked || !gameState.isPlaying) return;
            
            const sensitivity = 0.002;
            camera.rotation.y -= event.movementX * sensitivity;
            camera.rotation.x -= event.movementY * sensitivity;
            camera.rotation.x = Math.max(-Math.PI / 2, Math.min(Math.PI / 2, camera.rotation.x));
        }

        function onPointerLockChange() {
            isPointerLocked = document.pointerLockElement === document.getElementById('gameCanvas');
        }

        function onWindowResize() {
            if (!camera || !renderer) return;
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }

        // Menu Functions
        async function startGame(mode) {
            await initAudio();
            gameState.mode = mode;
            gameState.isPlaying = true;
            
            document.getElementById('mainMenu').classList.add('hidden');
            document.getElementById('hud').classList.remove('hidden');
            
            initThree();
            document.getElementById('gameCanvas').requestPointerLock();
            animate();
        }

        function showMultiplayerMenu() {
            document.getElementById('mainMenu').classList.add('hidden');
            document.getElementById('multiplayerMenu').classList.remove('hidden');
        }

        function joinServer(serverId) {
            // Simulate multiplayer connection
            alert(`Connecting to server ${serverId}...\n(In a real implementation, this would use WebRTC/WebSockets)`);
            startGame('multiplayer');
        }

        function createPrivateMatch() {
            const code = Math.random().toString(36).substring(2, 8).toUpperCase();
            alert(`Private Match Created!\nCode: ${code}\nShare this with friends to join.`);
            startGame('multiplayer');
        }

        function backToMain() {
            gameState.isPlaying = false;
            document.getElementById('multiplayerMenu').classList.add('hidden');
            document.getElementById('pauseMenu').classList.add('hidden');
            document.getElementById('hud').classList.add('hidden');
            document.getElementById('mainMenu').classList.remove('hidden');
            
            if (renderer) {
                renderer.dispose();
                document.getElementById('gameCanvas').classList.add('hidden');
            }
        }

        function togglePause() {
            if (!gameState.isPlaying) return;
            
            gameState.isPaused = !gameState.isPaused;
            const pauseMenu = document.getElementById('pauseMenu');
            
            if (gameState.isPaused) {
                pauseMenu.classList.remove('hidden');
                document.exitPointerLock();
            } else {
                pauseMenu.classList.add('hidden');
                document.getElementById('gameCanvas').requestPointerLock();
                animate();
            }
        }

        function resumeGame() {
            togglePause();
        }

        function openSettings() {
            alert('Settings:\n- Mouse Sensitivity: Medium\n- Graphics: High\n- Audio: Enabled\n- Crosshair: Green\n\n(Visual settings menu would go here)');
        }

        // Initialize
        window.onload = () => {
            // Pre-load any assets if needed
        };
    </script>
</body>
</html>
