<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Aimbot System - Professional UI</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', 'Poppins', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            overflow: hidden;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 100%);
        }

        /* UI Container */
        .ui-container {
            position: fixed;
            bottom: 30px;
            left: 30px;
            right: 30px;
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            gap: 20px;
            z-index: 1000;
            pointer-events: none;
        }

        /* Painel de Controle */
        .control-panel {
            background: rgba(20, 20, 35, 0.85);
            backdrop-filter: blur(12px);
            border-radius: 20px;
            padding: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
            pointer-events: auto;
            min-width: 280px;
        }

        /* Botão Aimbot */
        .aimbot-btn {
            background: linear-gradient(135deg, #ff416c, #ff4b2b);
            border: none;
            padding: 14px 28px;
            border-radius: 50px;
            font-size: 18px;
            font-weight: 600;
            color: white;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(255, 65, 108, 0.3);
            width: 100%;
            font-family: inherit;
            letter-spacing: 1px;
        }

        .aimbot-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(255, 65, 108, 0.5);
        }

        .aimbot-btn.active {
            background: linear-gradient(135deg, #00b4db, #0083b0);
            box-shadow: 0 4px 15px rgba(0, 180, 219, 0.3);
        }

        /* Status Indicator */
        .status {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 15px;
            padding: 10px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 12px;
        }

        .status-led {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: #ff416c;
            transition: all 0.3s ease;
            box-shadow: 0 0 8px #ff416c;
        }

        .status-led.active {
            background: #00ff88;
            box-shadow: 0 0 12px #00ff88;
        }

        .status-text {
            color: #fff;
            font-size: 14px;
            font-weight: 500;
        }

        /* TextBox */
        .notes-area {
            margin-top: 15px;
        }

        .notes-area label {
            color: #aaa;
            font-size: 12px;
            display: block;
            margin-bottom: 8px;
            letter-spacing: 0.5px;
        }

        textarea {
            width: 100%;
            background: rgba(0, 0, 0, 0.5);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            padding: 12px;
            color: white;
            font-family: 'Inter', monospace;
            font-size: 13px;
            resize: vertical;
            transition: all 0.3s ease;
        }

        textarea:focus {
            outline: none;
            border-color: #ff416c;
            background: rgba(0, 0, 0, 0.7);
        }

        /* Info Panel */
        .info-panel {
            background: rgba(20, 20, 35, 0.85);
            backdrop-filter: blur(12px);
            border-radius: 20px;
            padding: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            pointer-events: auto;
            text-align: center;
        }

        .info-panel h3 {
            color: #fff;
            font-size: 14px;
            margin-bottom: 10px;
        }

        .controls-info {
            color: #aaa;
            font-size: 11px;
            line-height: 1.6;
        }

        /* Círculo Central Aimbot */
        .aim-circle {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 100px;
            height: 100px;
            border-radius: 50%;
            border: 3px solid rgba(255, 65, 108, 0.8);
            pointer-events: none;
            z-index: 999;
            transition: all 0.2s ease;
            box-shadow: 0 0 20px rgba(255, 65, 108, 0.4);
            display: none;
        }

        .aim-circle.active {
            display: block;
            animation: pulse 1.5s ease-in-out infinite;
        }

        .aim-circle::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 4px;
            height: 4px;
            background: #ff416c;
            border-radius: 50%;
            box-shadow: 0 0 8px #ff416c;
        }

        .aim-circle::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 0;
            right: 0;
            height: 1px;
            background: rgba(255, 65, 108, 0.5);
        }

        @keyframes pulse {
            0% {
                transform: translate(-50%, -50%) scale(1);
                opacity: 0.8;
            }
            50% {
                transform: translate(-50%, -50%) scale(1.05);
                opacity: 1;
            }
            100% {
                transform: translate(-50%, -50%) scale(1);
                opacity: 0.8;
            }
        }

        /* Crosshair adicional */
        .crosshair {
            position: fixed;
            top: 50%;
            left: 50%;
            width: 20px;
            height: 20px;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 1000;
        }

        .crosshair::before,
        .crosshair::after {
            content: '';
            position: absolute;
            background: rgba(255, 255, 255, 0.5);
        }

        .crosshair::before {
            top: 50%;
            left: 0;
            right: 0;
            height: 1px;
        }

        .crosshair::after {
            left: 50%;
            top: 0;
            bottom: 0;
            width: 1px;
        }
    </style>
</head>
<body>
    <div class="ui-container">
        <div class="control-panel">
            <button class="aimbot-btn" id="aimbotBtn">🎯 ATIVAR AIMBOT</button>
            
            <div class="status">
                <div class="status-led" id="statusLed"></div>
                <div class="status-text" id="statusText">Aimbot: DESATIVADO</div>
            </div>
            
            <div class="notes-area">
                <label>📝 CONFIGURAÇÕES / NOTAS</label>
                <textarea id="notesBox" rows="3" placeholder="Digite suas configurações aqui...&#10;Ex: Sensibilidade: 0.8&#10;Aimbot FOV: 100px&#10;Target: Head"></textarea>
            </div>
        </div>
        
        <div class="info-panel">
            <h3>🎮 CONTROLES</h3>
            <div class="controls-info">
                WASD - Movimentar<br>
                Mouse - Olhar ao redor<br>
                🎯 Aimbot trava na cabeça quando ativo
            </div>
        </div>
    </div>
    
    <div class="aim-circle" id="aimCircle"></div>
    <div class="crosshair"></div>

    <script type="importmap">
        {
            "imports": {
                "three": "https://unpkg.com/three@0.128.0/build/three.module.js"
            }
        }
    </script>

    <script type="module">
        import * as THREE from 'three';
        import { OrbitControls } from 'https://unpkg.com/three@0.128.0/examples/jsm/controls/OrbitControls.js';
        
        // --- Configuração da Cena ---
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x050510);
        scene.fog = new THREE.FogExp2(0x050510, 0.008);
        
        // Câmera em primeira pessoa
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.set(0, 1.6, 5);
        
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.shadowMap.enabled = true;
        renderer.setPixelRatio(window.devicePixelRatio);
        document.body.appendChild(renderer.domElement);
        
        // --- Iluminação Profissional ---
        // Ambiente
        const ambientLight = new THREE.AmbientLight(0x404060);
        scene.add(ambientLight);
        
        // Luz principal
        const mainLight = new THREE.DirectionalLight(0xffffff, 1);
        mainLight.position.set(5, 10, 7);
        mainLight.castShadow = true;
        mainLight.receiveShadow = true;
        scene.add(mainLight);
        
        // Luz de preenchimento
        const fillLight = new THREE.PointLight(0x4466cc, 0.3);
        fillLight.position.set(-2, 3, 4);
        scene.add(fillLight);
        
        // Luz de fundo
        const backLight = new THREE.PointLight(0xff6644, 0.2);
        backLight.position.set(0, 2, -5);
        scene.add(backLight);
        
        // Luz de chão
        const groundLight = new THREE.PointLight(0x44aaff, 0.2);
        groundLight.position.set(0, -1, 0);
        scene.add(groundLight);
        
        // --- Chão com grid profissional ---
        const gridHelper = new THREE.GridHelper(30, 20, 0x88aaff, 0x335588);
        gridHelper.position.y = -1.2;
        gridHelper.material.transparent = true;
        gridHelper.material.opacity = 0.3;
        scene.add(gridHelper);
        
        // Plano de chão transparente para sombras
        const groundPlane = new THREE.Mesh(
            new THREE.PlaneGeometry(25, 25),
            new THREE.ShadowMaterial({ opacity: 0.5, color: 0x000000, transparent: true, side: THREE.DoubleSide })
        );
        groundPlane.rotation.x = -Math.PI / 2;
        groundPlane.position.y = -1.2;
        groundPlane.receiveShadow = true;
        scene.add(groundPlane);
        
        // Partículas de fundo
        const particleCount = 800;
        const particlesGeometry = new THREE.BufferGeometry();
        const particlesPositions = new Float32Array(particleCount * 3);
        for (let i = 0; i < particleCount; i++) {
            particlesPositions[i*3] = (Math.random() - 0.5) * 200;
            particlesPositions[i*3+1] = (Math.random() - 0.5) * 50;
            particlesPositions[i*3+2] = (Math.random() - 0.5) * 100 - 50;
        }
        particlesGeometry.setAttribute('position', new THREE.BufferAttribute(particlesPositions, 3));
        const particlesMaterial = new THREE.PointsMaterial({ color: 0x88aaff, size: 0.1, transparent: true, opacity: 0.5 });
        const particles = new THREE.Points(particlesGeometry, particlesMaterial);
        scene.add(particles);
        
        // --- Criação da Cabeça Humana (Modelo Estilizado) ---
        const headGroup = new THREE.Group();
        
        // Cabeça principal
        const headGeometry = new THREE.SphereGeometry(0.45, 64, 64);
        const headMaterial = new THREE.MeshStandardMaterial({ color: 0xffccaa, roughness: 0.3, metalness: 0.1 });
        const head = new THREE.Mesh(headGeometry, headMaterial);
        head.castShadow = true;
        head.receiveShadow = true;
        headGroup.add(head);
        
        // Olhos
        const eyeWhiteMat = new THREE.MeshStandardMaterial({ color: 0xffffff });
        const leftEyeWhite = new THREE.Mesh(new THREE.SphereGeometry(0.12, 32, 32), eyeWhiteMat);
        leftEyeWhite.position.set(-0.18, 0.15, 0.45);
        headGroup.add(leftEyeWhite);
        
        const rightEyeWhite = new THREE.Mesh(new THREE.SphereGeometry(0.12, 32, 32), eyeWhiteMat);
        rightEyeWhite.position.set(0.18, 0.15, 0.45);
        headGroup.add(rightEyeWhite);
        
        // Pupilas
        const pupilMat = new THREE.MeshStandardMaterial({ color: 0x000000 });
        const leftPupil = new THREE.Mesh(new THREE.SphereGeometry(0.07, 32, 32), pupilMat);
        leftPupil.position.set(-0.18, 0.13, 0.56);
        headGroup.add(leftPupil);
        
        const rightPupil = new THREE.Mesh(new THREE.SphereGeometry(0.07, 32, 32), pupilMat);
        rightPupil.position.set(0.18, 0.13, 0.56);
        headGroup.add(rightPupil);
        
        // Nariz
        const noseMat = new THREE.MeshStandardMaterial({ color: 0xffaa88 });
        const nose = new THREE.Mesh(new THREE.ConeGeometry(0.1, 0.15, 32), noseMat);
        nose.position.set(0, 0, 0.52);
        headGroup.add(nose);
        
        // Sobrancelhas
        const browMat = new THREE.MeshStandardMaterial({ color: 0x8b5a2b });
        const leftBrow = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.06, 0.08), browMat);
        leftBrow.position.set(-0.2, 0.32, 0.48);
        headGroup.add(leftBrow);
        
        const rightBrow = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.06, 0.08), browMat);
        rightBrow.position.set(0.2, 0.32, 0.48);
        headGroup.add(rightBrow);
        
        // Boca (sorriso simples)
        const mouthMat = new THREE.MeshStandardMaterial({ color: 0xcc8866 });
        const mouth = new THREE.Mesh(new THREE.TorusGeometry(0.12, 0.03, 16, 64, Math.PI), mouthMat);
        mouth.rotation.x = 0.2;
        mouth.position.set(0, -0.12, 0.52);
        headGroup.add(mouth);
        
        // Cabelo
        const hairMat = new THREE.MeshStandardMaterial({ color: 0x4a2c1a });
        const hair = new THREE.Mesh(new THREE.SphereGeometry(0.48, 32, 32), hairMat);
        hair.position.set(0, 0.25, -0.1);
        hair.scale.set(1.05, 0.6, 1.1);
        headGroup.add(hair);
        
        // Pescoço
        const neckMat = new THREE.MeshStandardMaterial({ color: 0xffccaa });
        const neck = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.3, 0.4, 16), neckMat);
        neck.position.set(0, -0.45, 0);
        headGroup.add(neck);
        
        headGroup.position.set(0, 0.5, -2);
        headGroup.castShadow = true;
        scene.add(headGroup);
        
        // Adicionar um contorno brilhante na cabeça para destaque
        const outlineMat = new THREE.MeshBasicMaterial({ color: 0xffaa66, transparent: true, opacity: 0.15, side: THREE.BackSide });
        const outline = new THREE.Mesh(new THREE.SphereGeometry(0.48, 32, 32), outlineMat);
        headGroup.add(outline);
        
        // --- Movimento da Cabeça (patrulha suave) ---
        let headAngle = 0;
        let headRadius = 2.5;
        let headCenterX = 0;
        let headCenterZ = -2;
        
        // --- Controles de Movimento (WASD) ---
        const keyState = {
            KeyW: false, KeyS: false, KeyA: false, KeyD: false
        };
        
        let moveSpeed = 3.5;
        let mouseX = 0, mouseY = 0;
        let cameraRotationX = 0;
        let cameraRotationY = 0;
        
        // Travar mouse para controles FPS
        renderer.domElement.style.cursor = 'crosshair';
        renderer.domElement.addEventListener('click', () => {
            renderer.domElement.requestPointerLock();
        });
        
        document.addEventListener('pointerlockchange', lockChange);
        document.addEventListener('mozpointerlockchange', lockChange);
        
        function lockChange() {
            if (document.pointerLockElement === renderer.domElement) {
                document.addEventListener('mousemove', onMouseMove);
            } else {
                document.removeEventListener('mousemove', onMouseMove);
            }
        }
        
        function onMouseMove(e) {
            if (!document.pointerLockElement) return;
            cameraRotationY -= e.movementX * 0.002;
            cameraRotationX -= e.movementY * 0.002;
            cameraRotationX = Math.max(-Math.PI / 2.2, Math.min(Math.PI / 2.2, cameraRotationX));
        }
        
        window.addEventListener('keydown', (e) => {
            if (keyState.hasOwnProperty(e.code)) keyState[e.code] = true;
        });
        
        window.addEventListener('keyup', (e) => {
            if (keyState.hasOwnProperty(e.code)) keyState[e.code] = false;
        });
        
        // --- Sistema Aimbot ---
        let aimbotActive = false;
        const aimCircle = document.getElementById('aimCircle');
        const aimbotBtn = document.getElementById('aimbotBtn');
        const statusLed = document.getElementById('statusLed');
        const statusText = document.getElementById('statusText');
        const notesBox = document.getElementById('notesBox');
        
        // Função para verificar se a cabeça está dentro do círculo central
        function isHeadInCircle() {
            if (!aimbotActive) return false;
            
            // Obtém a posição da cabeça em coordenadas de tela
            const headWorldPos = headGroup.position.clone();
            const headScreenPos = headWorldPos.project(camera);
            
            // Coordenadas normalizadas (-1 a 1) para coordenadas de tela
            const x = (headScreenPos.x * 0.5 + 0.5) * window.innerWidth;
            const y = (-headScreenPos.y * 0.5 + 0.5) * window.innerHeight;
            
            // Centro da tela
            const centerX = window.innerWidth / 2;
            const centerY = window.innerHeight / 2;
            
            // Raio do círculo em pixels (50px de raio para um círculo de 100px diâmetro)
            const circleRadius = 50;
            
            // Distância do centro da tela
            const distance = Math.sqrt(Math.pow(x - centerX, 2) + Math.pow(y - centerY, 2));
            
            return distance < circleRadius;
        }
        
        // Função para cravar a câmera na cabeça
        let isLockedOn = false;
        
        function lockCameraOnHead() {
            if (!aimbotActive) return false;
            
            const headPos = headGroup.position.clone();
            const direction = new THREE.Vector3().subVectors(headPos, camera.position).normalize();
            
            // Calcula os ângulos para mirar na cabeça
            const targetRotationX = -Math.asin(direction.y);
            const targetRotationY = Math.atan2(direction.x, direction.z);
            
            // Aplica suavidade (lerp) para movimento mais natural, mas rápido
            cameraRotationY += (targetRotationY - cameraRotationY) * 0.25;
            cameraRotationX += (targetRotationX - cameraRotationX) * 0.25;
            
            return true;
        }
        
        // Eventos da UI
        aimbotBtn.addEventListener('click', () => {
            aimbotActive = !aimbotActive;
            
            if (aimbotActive) {
                aimCircle.classList.add('active');
                aimbotBtn.classList.add('active');
                aimbotBtn.innerHTML = '🎯 DESATIVAR AIMBOT';
                statusLed.classList.add('active');
                statusText.innerHTML = 'Aimbot: ATIVADO 🎯';
                aimbotBtn.style.background = 'linear-gradient(135deg, #00b4db, #0083b0)';
            } else {
                aimCircle.classList.remove('active');
                aimbotBtn.classList.remove('active');
                aimbotBtn.innerHTML = '🎯 ATIVAR AIMBOT';
                statusLed.classList.remove('active');
                statusText.innerHTML = 'Aimbot: DESATIVADO';
                aimbotBtn.style.background = 'linear-gradient(135deg, #ff416c, #ff4b2b)';
                isLockedOn = false;
            }
        });
        
        // Salvar notas automaticamente no localStorage
        if (localStorage.getItem('aimbot_notes')) {
            notesBox.value = localStorage.getItem('aimbot_notes');
        }
        
        notesBox.addEventListener('input', () => {
            localStorage.setItem('aimbot_notes', notesBox.value);
        });
        
        // --- Animação da Cabeça (movimento suave) ---
        let headMoveTime = 0;
        
        // --- Loop Principal ---
        let lastTime = performance.now();
        
        function animate() {
            const now = performance.now();
            let delta = Math.min(0.033, (now - lastTime) / 1000);
            lastTime = now;
            
            // Movimento da cabeça (patrulha circular suave)
            headMoveTime += delta * 0.8;
            headGroup.position.x = Math.sin(headMoveTime) * 2.2;
            headGroup.position.z = -2 + Math.cos(headMoveTime * 0.7) * 1.2;
            headGroup.position.y = 0.5 + Math.sin(headMoveTime * 1.5) * 0.05;
            
            // Rotaçao da cabeça para olhar em volta
            headGroup.rotation.y = Math.sin(headMoveTime * 0.5) * 0.5;
            headGroup.rotation.x = Math.sin(headMoveTime * 0.8) * 0.1;
            
            // Movimento do jogador (WASD)
            if (document.pointerLockElement === renderer.domElement) {
                const forward = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
                const right = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion);
                forward.y = 0;
                forward.normalize();
                right.y = 0;
                right.normalize();
                
                let move = new THREE.Vector3(0, 0, 0);
                if (keyState.KeyW) move.z -= 1;
                if (keyState.KeyS) move.z += 1;
                if (keyState.KeyA) move.x -= 1;
                if (keyState.KeyD) move.x += 1;
                move.normalize();
                
                let moveDelta = move.multiplyScalar(moveSpeed * delta);
                camera.position.x += moveDelta.x;
                camera.position.z += moveDelta.z;
                
                // Limites do mapa
                camera.position.x = Math.max(-12, Math.min(12, camera.position.x));
                camera.position.z = Math.max(-12, Math.min(8, camera.position.z));
            }
            
            // Atualizar rotação da câmera (com aimbot se aplicável)
            if (aimbotActive && isHeadInCircle()) {
                lockCameraOnHead();
                isLockedOn = true;
                // Feedback visual: círculo fica verde quando travado
                aimCircle.style.borderColor = 'rgba(0, 255, 136, 0.9)';
                aimCircle.style.boxShadow = '0 0 25px rgba(0, 255, 136, 0.6)';
            } else {
                if (isLockedOn) isLockedOn = false;
                aimCircle.style.borderColor = 'rgba(255, 65, 108, 0.8)';
                aimCircle.style.boxShadow = '0 0 20px rgba(255, 65, 108, 0.4)';
            }
            
            // Aplicar rotação da câmera
            const euler = new THREE.Euler(cameraRotationX, cameraRotationY, 0, 'YXZ');
            camera.quaternion.setFromEuler(euler);
            
            // Animar partículas
            particles.rotation.y += 0.001;
            particles.rotation.x += 0.0005;
            
            // Renderizar
            renderer.render(scene, camera);
            requestAnimationFrame(animate);
        }
        
        // Iniciar animação
        animate();
        
        // Ajustar tela quando redimensionar
        window.addEventListener('resize', onWindowResize, false);
        function onWindowResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }
        
        // Pequeno atraso para instruções
        setTimeout(() => {
            console.log('🎮 Aimbot System Ready | Clique na tela para travar o mouse | Use WASD para mover');
        }, 1000);
    </script>
</body>
</html>
