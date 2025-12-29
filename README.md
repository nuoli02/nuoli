<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grand Luxury Tree v5.1 (New Year Red & Champagne Gold)</title>
    <style>
        body { margin: 0; overflow: hidden; background-color: #0a0505; /* 深红调背景 */ font-family: 'Songti SC', 'SimSun', 'Times New Roman', serif; }
        #canvas-container { width: 100vw; height: 100vh; position: absolute; top: 0; left: 0; z-index: 1; }
        
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&display=swap');

        #ui-layer {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            z-index: 10; pointer-events: none;
        }
        
        .ui-hidden { opacity: 0; pointer-events: none !important; }
        .hidden { display: none !important; }

        #loader {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: #000; z-index: 100;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            transition: opacity 0.8s ease-out;
        }
        .loader-text {
            color: #d9b17a; /* 深香槟金加载文字 */ font-size: 14px; letter-spacing: 4px; margin-top: 20px;
            text-transform: uppercase; font-weight: 100;
        }
        .spinner {
            width: 40px; height: 40px; border: 1px solid rgba(217, 177, 122, 0.2); 
            border-top: 1px solid #f0d9b5; /* 香槟金加载动画 */ border-radius: 50%; 
            animation: spin 1s linear infinite;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        .error-text {
            color: #f0d9b5; /* 香槟金错误文字 */ font-size: 11px; margin-top: 10px;
            max-width: 500px; text-align: center; line-height: 1.6;
        }

        h1 { 
            position: absolute; top: 20px; width: 100%; text-align: center;
            color: #f0d9b5; font-size: 48px; margin: 0; font-weight: 400; 
            letter-spacing: 6px; pointer-events: none;
            text-shadow: 0 0 30px rgba(217, 177, 122, 0.8); /* 香槟金光晕 */
            background: linear-gradient(to bottom, #c81e1e, #f0d9b5); /* 红金渐变标题 */
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
            background-clip: text;
            font-family: 'Cinzel', serif; opacity: 0.9;
        }

        #top-right-controls {
            position: absolute; top: 30px; right: 30px;
            pointer-events: auto; z-index: 20;
        }

        .controls-container {
            position: absolute; bottom: 30px; left: 30px;
            pointer-events: auto;
            display: flex; flex-direction: column; gap: 15px;
            align-items: flex-start;
            transition: opacity 0.5s ease;
        }

        .elegant-btn {
            background: rgba(20, 5, 5, 0.8); /* 深红背景按钮 */
            border: 1px solid rgba(200, 30, 30, 0.8); /* 新年红边框 */
            color: #f0d9b5; /* 香槟金文字 */
            padding: 10px 20px; 
            cursor: pointer; 
            text-transform: uppercase; 
            letter-spacing: 2px; 
            font-size: 12px;
            transition: all 0.3s;
            display: inline-flex; align-items: center; justify-content: center;
            backdrop-filter: blur(5px);
            text-decoration: none;
            min-width: 100px;
            font-family: 'Microsoft YaHei', sans-serif;
        }
        .elegant-btn:hover { 
            background: #c81e1e; /* 新年红hover背景 */
            color: #f9e7c8; /* 浅香槟金 */
            box-shadow: 0 0 12px rgba(217, 177, 122, 0.9); /* 香槟金光晕 */
        }
        .elegant-btn input { display: none; }

        .hint-text {
            color: #d9b17a; /* 深香槟金提示文字 */ font-size: 10px; margin-top: 5px;
            letter-spacing: 1px;
        }

        #webcam-wrapper {
            position: absolute; bottom: 30px; right: 30px;
            width: 160px; height: 120px;
            border: 1px solid rgba(217, 177, 122, 0.8); /* 香槟金边框 */
            border-radius: 8px;
            box-shadow: 0 0 15px rgba(217, 177, 122, 0.5); /* 香槟金阴影 */
            overflow: hidden; z-index: 20; pointer-events: none;
            background: #0a0505; /* 深红背景 */
        }
        #webcam {
            width: 100%; height: 100%; object-fit: cover;
            transform: scaleX(-1);
            opacity: 0.75;
        }
        #cam-status {
            position: absolute; bottom: 5px; right: 5px;
            width: 8px; height: 8px; background: #d9b17a; /* 香槟金状态 */
            border-radius: 50%; box-shadow: 0 0 5px #f0d9b5; /* 香槟金光晕 */
        }
        #cam-status.active { 
            background: #f9e7c8; /* 浅香槟金激活状态 */
            box-shadow: 0 0 5px #f9e7c8; 
        }
        
        #gesture-hint {
            position: absolute; bottom: 10px; width: 100%; text-align: center;
            color: #f0d9b5; /* 香槟金提示文字 */ font-size: 12px; pointer-events: none;
            text-shadow: 0 0 5px #000;
        }

        #delete-manager {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(10,5,5,0.95); /* 深红半透明背景 */ z-index: 50;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            pointer-events: auto;
        }
        #photo-grid {
            display: flex; flex-wrap: wrap; gap: 20px; max-width: 80%; max-height: 70%;
            overflow-y: auto; justify-content: center; padding: 20px;
        }
        .photo-item {
            width: 100px; height: 100px; position: relative;
            border: 2px solid #f0d9b5; /* 香槟金边框 */
            box-shadow: 0 0 8px rgba(217, 177, 122, 0.7); /* 香槟金阴影 */
        }
        .photo-thumb { width: 100%; height: 100%; object-fit: cover; }
        .delete-x {
            position: absolute; top: -10px; right: -10px;
            width: 24px; height: 24px; background: #c81e1e;
            color: #f0d9b5; /* 香槟金X文字 */
            border-radius: 50%; text-align: center; line-height: 24px;
            cursor: pointer; font-weight: bold; border: 1px solid #f9e7c8; /* 浅香槟金边框 */
            box-shadow: 0 0 8px #f0d9b5; /* 香槟金光晕 */
        }
        .manager-title { color: #f0d9b5; /* 香槟金标题 */ font-size: 24px; margin-bottom: 20px; text-shadow: 0 0 6px rgba(217, 177, 122, 0.8); }
    </style>
</head>
<body>

    <div id="loader">
        <div class="spinner"></div>
        <div class="loader-text">Loading New Year Magic</div>
        <div class="error-text" id="error-msg"></div>
    </div>

    <div id="canvas-container"></div>

    <div id="ui-layer">
        <h1>Happy New Year</h1>
        
        <div id="top-right-controls">
            <button class="elegant-btn" id="fs-btn" onclick="toggleFullScreen()">
                ⛶ 全屏显示
            </button>
        </div>

        <div class="controls-container">
            <label class="elegant-btn">
                + 添加照片
                <input type="file" id="file-input" multiple accept="image/*">
            </label>
            
            <button class="elegant-btn" onclick="openDeleteManager()">
                - 管理照片
            </button>

            <label class="elegant-btn" id="music-btn-label">
                ♫ 添加音乐
                <input type="file" id="music-input" accept="audio/*">
            </label>
            
            <div class="hint-text">按 'H' 隐藏界面 | 1=树形 2=散开</div>
        </div>
    </div>
    
    <div id="gesture-hint">键盘控制: 1=树形, 2=散开, H=隐藏UI</div>

    <div id="webcam-wrapper">
        <video id="webcam" autoplay playsinline muted></video>
        <div id="cam-status"></div>
    </div>

    <div id="delete-manager" class="hidden">
        <div class="manager-title">点击红色按钮删除照片</div>
        <div id="photo-grid"></div>
        <button class="elegant-btn" style="margin-top: 20px;" onclick="closeDeleteManager()">完成 / 返回</button>
    </div>

    <script type="importmap">
    {
        "imports": {
            "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
            "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
        }
    }
    </script>

    <script type="module">
        import * as THREE from 'three';
        import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
        import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
        import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';

        window.THREE = THREE;

        function showError(msg) {
            console.error(msg);
            const errorEl = document.getElementById('error-msg');
            if(errorEl) errorEl.textContent = msg;
        }

        // 调整配色：增加红色占比，降低金色亮度
        const CONFIG = {
            colors: { 
                bg: 0x0a0505, // 深红背景
                champagneGold: 0xe0c080,     // 降低金色亮度
                richGold: 0xcaa060,          // 降低金色亮度
                brightGold: 0xd9b860,        // 降低亮金色亮度
                deepRed: 0xb71c1c,           // 新年深红 (主色)
                lightRed: 0xc81e1e,          // 新年正红 (高亮)
                accentRed: 0xbc4749,         // 红铜色 (增强红色层次)
                goldEmissive: 0xe0c080       // 降低金色自发光
            },
            particles: { 
                count: 1800,          // 粒子总数
                dustCount: 3000,      // 星尘数量
                treeHeight: 24, 
                treeRadius: 8,
                goldRatio: 0.35       // 降低金色粒子占比至35%，红色提升至65%
            },
            camera: { z: 50 },
            interaction: {
                rotationSpeed: 1.2,
                grabRadius: 0.55,
                zoomScale: 2.8
            }
        };

        const STATE = {
            mode: 'TREE',
            focusTarget: null,
            hand: { detected: false, x: 0, y: 0 },
            rotation: { x: 0, y: 0 } 
        };

        let scene, camera, renderer, composer;
        let mainGroup; 
        let clock;
        let particleSystem = []; 
        let photoMeshGroup;
        let caneTexture; 
        let bgmAudio = new Audio(); 
        bgmAudio.loop = true;
        let isMusicPlaying = false;

        async function init() {
            try {
                document.getElementById('error-msg').textContent = '初始化 3D 场景...';
                
                initThree();
                setupLights();
                createTextures();
                createParticles(); 
                createDust();      
                createDefaultPhotos();
                setupPostProcessing();
                setupEvents();
                
                document.getElementById('error-msg').textContent = '加载手势识别 (可选)...';
                
                initMediaPipeOptional();
                
                const loader = document.getElementById('loader');
                loader.style.opacity = 0;
                setTimeout(() => loader.remove(), 800);
                
                animate();
                
            } catch (error) {
                showError('❌ ' + error.message);
                console.error(error);
            }
        }

        function initThree() {
            const container = document.getElementById('canvas-container');
            scene = new THREE.Scene();
            scene.background = new THREE.Color(CONFIG.colors.bg);
            scene.fog = new THREE.FogExp2(CONFIG.colors.bg, 0.011);

            camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.set(0, 2, CONFIG.camera.z); 

            renderer = new THREE.WebGLRenderer({ 
                antialias: true, 
                alpha: false, 
                powerPreference: "high-performance" 
            });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.toneMapping = THREE.ReinhardToneMapping; 
            renderer.toneMappingExposure = 1.8; // 降低整体曝光度，减少金色过亮
            renderer.outputColorSpace = THREE.SRGBColorSpace; 
            container.appendChild(renderer.domElement);

            mainGroup = new THREE.Group();
            scene.add(mainGroup);
            
            clock = new THREE.Clock();
            photoMeshGroup = new THREE.Group();
        }

        // 调整灯光：增强红色灯光，降低金色灯光亮度
        function setupLights() {
            // 增强新年红环境光 
            scene.add(new THREE.AmbientLight(0xb71c1c, 0.8)); 
            
            // 增强新年红中心点主光源
            const innerRedLight = new THREE.PointLight(CONFIG.colors.lightRed, 3.5, 25);
            innerRedLight.position.set(0, 5, 0);
            mainGroup.add(innerRedLight);
            
            // 增强新年红聚光灯
            const spotRed = new THREE.SpotLight(CONFIG.colors.lightRed, 700);
            spotRed.position.set(30, 40, 40); 
            spotRed.angle = 0.7;
            spotRed.penumbra = 0.7;
            spotRed.castShadow = true;
            scene.add(spotRed);
            
            // 降低金色灯光亮度
            const spotGold1 = new THREE.SpotLight(CONFIG.colors.champagneGold, 400);
            spotGold1.position.set(-30, 20, -30); 
            spotGold1.angle = 0.7;
            spotGold1.penumbra = 0.7;
            scene.add(spotGold1);

            const spotGold2 = new THREE.SpotLight(CONFIG.colors.brightGold, 350);
            spotGold2.position.set(25, 30, -25); 
            spotGold2.angle = 0.6;
            spotGold2.penumbra = 0.6;
            scene.add(spotGold2);
            
            // 新增金色聚光灯（亮度降低）
            const spotGold3 = new THREE.SpotLight(CONFIG.colors.richGold, 300);
            spotGold3.position.set(-20, 35, 25); 
            spotGold3.angle = 0.8;
            spotGold3.penumbra = 0.8;
            scene.add(spotGold3);
            
            // 增强红铜色补光 
            const fillRed = new THREE.DirectionalLight(0xbc4749, 1.2);
            fillRed.position.set(0, 0, 50); 
            scene.add(fillRed);
            
            // 增强新年红点光源
            const redPoint1 = new THREE.PointLight(CONFIG.colors.lightRed, 2.5, 20);
            redPoint1.position.set(-5, 8, -5);
            mainGroup.add(redPoint1);
            
            const redPoint2 = new THREE.PointLight(CONFIG.colors.lightRed, 2.3, 20);
            redPoint2.position.set(5, 6, 5);
            mainGroup.add(redPoint2);
            
            const redPoint3 = new THREE.PointLight(CONFIG.colors.deepRed, 2.0, 20);
            redPoint3.position.set(0, 12, -3);
            mainGroup.add(redPoint3);
            
            // 降低金色点光源亮度
            const goldPoint1 = new THREE.PointLight(CONFIG.colors.richGold, 1.8, 25);
            goldPoint1.position.set(5, 10, 5);
            mainGroup.add(goldPoint1);
            
            const goldPoint2 = new THREE.PointLight(CONFIG.colors.champagneGold, 1.6, 25);
            goldPoint2.position.set(-5, 8, 5);
            mainGroup.add(goldPoint2);

            const goldPoint3 = new THREE.PointLight(CONFIG.colors.brightGold, 1.4, 20);
            goldPoint3.position.set(0, 15, 0); // 树顶金色光源
            mainGroup.add(goldPoint3);

            const goldPoint4 = new THREE.PointLight(CONFIG.colors.champagneGold, 1.2, 20);
            goldPoint4.position.set(8, 5, -8);
            mainGroup.add(goldPoint4);

            // 新增金色点光源（亮度降低）
            const goldPoint5 = new THREE.PointLight(CONFIG.colors.brightGold, 1.0, 18);
            goldPoint5.position.set(-8, 12, 4);
            mainGroup.add(goldPoint5);
        }

        function setupPostProcessing() {
            try {
                const renderScene = new RenderPass(scene, camera);
                const bloomPass = new UnrealBloomPass(
                    new THREE.Vector2(window.innerWidth, window.innerHeight), 
                    1.2, 0.5, 0.75 // 降低bloom强度，减少金色光晕
                );
                bloomPass.threshold = 0.4;
                bloomPass.strength = 0.4; // 降低bloom强度
                bloomPass.radius = 0.5;
                
                composer = new EffectComposer(renderer);
                composer.addPass(renderScene); 
                composer.addPass(bloomPass);
                
                console.log('✓ 后处理已启用');
            } catch (error) {
                console.warn('后处理初始化失败，使用标准渲染:', error);
                composer = null;
            }
        }

        // 调整红金拐杖糖纹理：红色更多，金色更暗
        function createTextures() {
            const canvas = document.createElement('canvas');
            canvas.width = 128; canvas.height = 128;
            const ctx = canvas.getContext('2d');
            // 红色为主，金色更暗
            ctx.fillStyle = CONFIG.colors.deepRed.toString().replace('0x', '#'); 
            ctx.fillRect(0,0,128,128);
            ctx.fillStyle = CONFIG.colors.champagneGold.toString().replace('0x', '#'); 
            ctx.globalAlpha = 0.6; // 降低金色透明度
            ctx.beginPath();
            for(let i=-128; i<256; i+=18) { // 减少金色条纹密度
                ctx.moveTo(i, 0); 
                ctx.lineTo(i+24, 128); 
                ctx.lineTo(i+12, 128); 
                ctx.lineTo(i-12, 0); 
            }
            ctx.fill();
            caneTexture = new THREE.CanvasTexture(canvas);
            caneTexture.wrapS = caneTexture.wrapT = THREE.RepeatWrapping;
            caneTexture.repeat.set(4, 4);
        }

        class Particle {
            constructor(mesh, type, isDust = false) {
                this.mesh = mesh;
                this.type = type;
                this.isDust = isDust;
                this.posTree = new THREE.Vector3();
                this.posScatter = new THREE.Vector3();
                this.baseScale = mesh.scale.x; 
                this.texture = null;

                const speedMult = (type === 'PHOTO') ? 0.3 : 2.0;
                this.spinSpeed = new THREE.Vector3(
                    (Math.random() - 0.5) * speedMult, 
                    (Math.random() - 0.5) * speedMult, 
                    (Math.random() - 0.5) * speedMult
                );
                this.calculatePositions();
            }

            calculatePositions() {
                const h = CONFIG.particles.treeHeight;
                let t = Math.pow(Math.random(), 0.8); 
                const y = (t * h) - (h/2);
                let rMax = Math.max(0.5, CONFIG.particles.treeRadius * (1.0 - t));
                const angle = t * 50 * Math.PI + Math.random() * Math.PI; 
                const r = rMax * (0.8 + Math.random() * 0.4); 
                this.posTree.set(Math.cos(angle) * r, y, Math.sin(angle) * r);

                let rScatter = this.isDust ? (12 + Math.random()*20) : (8 + Math.random()*12);
                const theta = Math.random() * Math.PI * 2;
                const phi = Math.acos(2 * Math.random() - 1);
                this.posScatter.set(
                    rScatter * Math.sin(phi) * Math.cos(theta),
                    rScatter * Math.sin(phi) * Math.sin(theta),
                    rScatter * Math.cos(phi)
                );
            }

            update(dt, mode, focusTargetMesh) {
                let target = this.posTree;
                
                if (mode === 'SCATTER') target = this.posScatter;
                else if (mode === 'FOCUS') {
                    if (this.mesh === focusTargetMesh) {
                        const desiredWorldPos = new THREE.Vector3(0, 1, 38); 
                        const invMatrix = new THREE.Matrix4().copy(mainGroup.matrixWorld).invert();
                        target = desiredWorldPos.applyMatrix4(invMatrix);
                    } else {
                        target = this.posScatter;
                    }
                }

                const lerpSpeed = (mode === 'FOCUS' && this.mesh === focusTargetMesh) ? 5.0 : 2.0; 
                this.mesh.position.lerp(target, lerpSpeed * dt);

                if (mode === 'SCATTER') {
                    this.mesh.rotation.x += this.spinSpeed.x * dt;
                    this.mesh.rotation.y += this.spinSpeed.y * dt;
                    this.mesh.rotation.z += this.spinSpeed.z * dt;
                } else if (mode === 'TREE') {
                    this.mesh.rotation.x = THREE.MathUtils.lerp(this.mesh.rotation.x, 0, dt);
                    this.mesh.rotation.z = THREE.MathUtils.lerp(this.mesh.rotation.z, 0, dt);
                    this.mesh.rotation.y += 0.5 * dt; 
                }
                
                if (mode === 'FOCUS' && this.mesh === focusTargetMesh) {
                    this.mesh.lookAt(camera.position); 
                }

                let s = this.baseScale;
                if (this.isDust) {
                    s = this.baseScale * (1.0 + 0.4 * Math.sin(clock.elapsedTime * 4 + this.mesh.id)); // 降低星尘闪烁强度
                    if (mode === 'TREE') s = this.baseScale * 0.6; 
                } else if (mode === 'SCATTER' && this.type === 'PHOTO') {
                    s = this.baseScale * 2.8; 
                } else if (mode === 'FOCUS') {
                    if (this.mesh === focusTargetMesh) s = CONFIG.interaction.zoomScale;
                    else s = this.baseScale * 1.0; 
                }
                
                this.mesh.scale.lerp(new THREE.Vector3(s,s,s), 4*dt);
            }
        }

        // 调整粒子材质占比：红色70%，金色30%
        function createParticles() {
            const sphereGeo = new THREE.SphereGeometry(0.45, 32, 32);
            const boxGeo = new THREE.BoxGeometry(0.5, 0.5, 0.5);
            const curve = new THREE.CatmullRomCurve3([
                new THREE.Vector3(0, -0.5, 0), 
                new THREE.Vector3(0, 0.3, 0),
                new THREE.Vector3(0.1, 0.5, 0), 
                new THREE.Vector3(0.3, 0.4, 0)
            ]);
            const candyGeo = new THREE.TubeGeometry(curve, 16, 0.08, 8, false);

            // 降低金色材质自发光和金属质感
            const goldMat = new THREE.MeshStandardMaterial({ 
                color: CONFIG.colors.champagneGold, 
                metalness: 0.8, 
                roughness: 0.1, // 提高粗糙度，降低金属光泽
                emissive: CONFIG.colors.goldEmissive, 
                emissiveIntensity: 0.6 // 降低自发光强度
            });
            
            const richGoldMat = new THREE.MeshStandardMaterial({ 
                color: CONFIG.colors.richGold, 
                metalness: 0.8, 
                roughness: 0.15, 
                emissive: CONFIG.colors.brightGold, 
                emissiveIntensity: 0.5 // 降低自发光强度
            });

            const brightGoldMat = new THREE.MeshStandardMaterial({ 
                color: CONFIG.colors.brightGold,
                metalness: 0.8,
                roughness: 0.08, // 提高粗糙度
                emissive: 0xe0c080,
                emissiveIntensity: 0.7 // 降低自发光强度
            });
            
            // 增强新年红材质
            const deepRedMat = new THREE.MeshStandardMaterial({ 
                color: CONFIG.colors.deepRed, 
                metalness: 0.6,
                roughness: 0.4, 
                emissive: 0xc81e1e, 
                emissiveIntensity: 0.8
            });
            
            const lightRedMat = new THREE.MeshPhysicalMaterial({ 
                color: CONFIG.colors.lightRed, 
                metalness: 0.7,
                roughness: 0.1, 
                clearcoat: 0.9,
                emissive: 0xd83e3e, 
                emissiveIntensity: 0.9
            });
            
            const copperMat = new THREE.MeshStandardMaterial({
                color: CONFIG.colors.accentRed,
                metalness: 0.9, 
                roughness: 0.1, 
                emissive: 0xdc8e90,
                emissiveIntensity: 0.6
            });
            
            const candyMat = new THREE.MeshStandardMaterial({ 
                map: caneTexture, 
                roughness: 0.15, 
                emissive: 0xc81e1e,
                emissiveIntensity: 0.5
            });

            for (let i = 0; i < CONFIG.particles.count; i++) {
                const rand = Math.random();
                let mesh, type;
                
                // 调整材质占比：红色70%，金色30%
                if (rand < 0.25) { // 25% 新年正红球体
                    mesh = new THREE.Mesh(sphereGeo, lightRedMat); 
                    type = 'LIGHT_RED_SPHERE'; 
                }
                else if (rand < 0.45) { // 20% 新年深红立方体
                    mesh = new THREE.Mesh(boxGeo, deepRedMat); 
                    type = 'RED_BOX'; 
                }
                else if (rand < 0.60) { // 15% 红铜色立方体
                    mesh = new THREE.Mesh(boxGeo, copperMat);
                    type = 'COPPER_BOX';
                }
                else if (rand < 0.72) { // 12% 香槟金立方体
                    mesh = new THREE.Mesh(boxGeo, goldMat); 
                    type = 'GOLD_BOX'; 
                }
                else if (rand < 0.83) { // 11% 深香槟金球体
                    mesh = new THREE.Mesh(sphereGeo, richGoldMat); 
                    type = 'RICH_GOLD_SPHERE'; 
                }
                else if (rand < 0.93) { // 10% 亮金色球体
                    mesh = new THREE.Mesh(sphereGeo, brightGoldMat);
                    type = 'BRIGHT_GOLD_SPHERE';
                }
                else { // 7% 红金拐杖糖
                    mesh = new THREE.Mesh(candyGeo, candyMat); 
                    type = 'CANE'; 
                }

                // 调整粒子大小：红色粒子更大
                let s = 0.45 + Math.random() * 0.45;
                if (type.includes('RED') || type.includes('COPPER')) {
                    s *= 1.2; // 红色粒子放大
                } else if (type.includes('GOLD')) {
                    s *= 0.9; // 金色粒子缩小
                }
                
                mesh.scale.set(s,s,s); 
                mesh.rotation.set(Math.random()*6, Math.random()*6, Math.random()*6);
                
                // 红色粒子分布更均匀
                if (type.includes('RED') || type.includes('COPPER')) {
                    const pos = new THREE.Vector3();
                    const h = CONFIG.particles.treeHeight;
                    const t = Math.pow(Math.random(), 0.7); 
                    const y = (t * h) - (h/3); 
                    pos.y = y;
                    mesh.position.y = pos.y;
                }
                
                mainGroup.add(mesh); 
                particleSystem.push(new Particle(mesh, type, false));
            }

            // 调整顶部星星的金色效果（降低亮度）
            const starGeo = new THREE.OctahedronGeometry(1.6, 0); // 星星略小
            const starMat = new THREE.MeshStandardMaterial({ 
                color: CONFIG.colors.brightGold, 
                emissive: CONFIG.colors.brightGold, 
                emissiveIntensity: 1.5, // 降低星星自发光
                metalness: 0.9, 
                roughness: 0.1 
            });
            const star = new THREE.Mesh(starGeo, starMat);
            star.position.set(0, CONFIG.particles.treeHeight/2 + 2.5, 0);
            // 降低星星光源亮度
            const starLight = new THREE.PointLight(CONFIG.colors.brightGold, 3.5, 20);
            starLight.position.set(0, CONFIG.particles.treeHeight/2 + 2.5, 0);
            mainGroup.add(starLight);
            mainGroup.add(star);
            
            mainGroup.add(photoMeshGroup);
        }

        // 调整星尘效果：红色更多，金色更暗
        function createDust() {
            const geo = new THREE.TetrahedronGeometry(0.11, 0); 
            // 降低金色星尘自发光
            const dustMat1 = new THREE.MeshBasicMaterial({ 
                color: CONFIG.colors.champagneGold, 
                transparent: true, 
                opacity: 0.7, // 降低金色透明度
                emissive: CONFIG.colors.goldEmissive,
                emissiveIntensity: 0.5 // 降低自发光
            });
            
            const dustMat2 = new THREE.MeshBasicMaterial({ 
                color: CONFIG.colors.lightRed, 
                transparent: true, 
                opacity: 0.9,
                emissive: CONFIG.colors.lightRed,
                emissiveIntensity: 0.7
            });
            
            // 金红比例 3:7，更多红色星尘
            for(let i=0; i<CONFIG.particles.dustCount; i++) {
                const mat = Math.random() > 0.7 ? dustMat1 : dustMat2;
                const mesh = new THREE.Mesh(geo, mat); 
                mesh.scale.setScalar(1.0 + Math.random() * 1.0); // 星尘略小
                mainGroup.add(mesh); 
                particleSystem.push(new Particle(mesh, 'DUST', true));
            }
        }

        // 调整默认照片的金色装饰（降低金色亮度）
        function createDefaultPhotos() {
            const canvas = document.createElement('canvas'); 
            canvas.width = 512; 
            canvas.height = 512;
            const ctx = canvas.getContext('2d');
            ctx.fillStyle = '#2a0505'; // 深红背景
            ctx.fillRect(0,0,512,512);
            
            // 红金双层描边，红色更宽
            ctx.strokeStyle = CONFIG.colors.lightRed.toString().replace('0x', '#'); 
            ctx.lineWidth = 22; // 红色描边更宽
            ctx.strokeRect(15,15,482,482);
            ctx.strokeStyle = CONFIG.colors.brightGold.toString().replace('0x', '#'); 
            ctx.lineWidth = 6; // 金色描边更窄
            ctx.strokeRect(25,25,462,462);
            
            // 红金文字，降低金色光晕
            ctx.font = '800 70px Times New Roman';
            ctx.fillStyle = CONFIG.colors.brightGold.toString().replace('0x', '#'); 
            ctx.shadowColor = CONFIG.colors.brightGold;
            ctx.shadowBlur = 8; // 降低金色光晕
            ctx.textAlign = 'center'; 
            ctx.fillText("HAPPY", 256, 220); 
            ctx.fillText("NEW YEAR", 256, 300);
            ctx.fillText("2025", 256, 380);
            
            // 减少金色装饰点数量，增加红色装饰点
            ctx.fillStyle = CONFIG.colors.champagneGold;
            for(let i=0; i<20; i++) { // 减少金色装饰点
                const x = 50 + Math.random() * 412;
                const y = 50 + Math.random() * 412;
                ctx.beginPath();
                ctx.arc(x, y, 2 + Math.random() * 4, 0, Math.PI * 2); 
                ctx.fill();
            }
            
            // 增加红色装饰点
            ctx.fillStyle = CONFIG.colors.lightRed;
            for(let i=0; i<60; i++) {
                const x = 50 + Math.random() * 412;
                const y = 50 + Math.random() * 412;
                ctx.beginPath();
                ctx.arc(x, y, 3 + Math.random() * 6, 0, Math.PI * 2);
                ctx.fill();
            }
            
            // 降低金色闪光效果
            ctx.fillStyle = CONFIG.colors.brightGold;
            for(let i=0; i<8; i++) {
                const x = 50 + Math.random() * 412;
                const y = 50 + Math.random() * 412;
                ctx.beginPath();
                ctx.arc(x, y, 1 + Math.random() * 1, 0, Math.PI * 2);
                ctx.fill();
            }
            
            const tex = new THREE.CanvasTexture(canvas);
            addPhotoToScene(tex);
        }

        function addPhotoToScene(texture) {
            // 调整相框金色效果（降低亮度）
            const frameGeo = new THREE.BoxGeometry(1.4, 1.4, 0.08);
            const frameMat = new THREE.MeshStandardMaterial({ 
                color: CONFIG.colors.brightGold, 
                metalness: 0.8, 
                roughness: 0.1, 
                emissive: CONFIG.colors.brightGold,
                emissiveIntensity: 0.5 // 降低相框自发光
            });
            const frame = new THREE.Mesh(frameGeo, frameMat);
            
            const photoGeo = new THREE.PlaneGeometry(1.2, 1.2);
            const photoMat = new THREE.MeshBasicMaterial({ 
                map: texture,
                transparent: true,
                opacity: 0.95 
            });
            const photo = new THREE.Mesh(photoGeo, photoMat);
            photo.position.z = 0.06;
            
            const group = new THREE.Group();
            group.add(frame); 
            group.add(photo);
            const s = 0.95; 
            group.scale.set(s,s,s);
            
            photoMeshGroup.add(group);
            const p = new Particle(group, 'PHOTO', false);
            p.texture = texture;
            particleSystem.push(p);
        }
        
        function setupEvents() {
            window.addEventListener('resize', () => {
                camera.aspect = window.innerWidth / window.innerHeight; 
                camera.updateProjectionMatrix();
                renderer.setSize(window.innerWidth, window.innerHeight); 
                if (composer) composer.setSize(window.innerWidth, window.innerHeight);
            });
            
            document.getElementById('file-input').addEventListener('change', (e) => {
                const files = e.target.files;
                if(!files.length) return;
                
                Array.from(files).forEach(f => {
                    const reader = new FileReader();
                    reader.onload = (ev) => { 
                        const img = new Image();
                        img.onload = () => {
                            const tex = new THREE.Texture(img);
                            tex.needsUpdate = true;
                            addPhotoToScene(tex);
                        };
                        img.src = ev.target.result;
                    }
                    reader.readAsDataURL(f);
                });
            });

            document.getElementById('music-input').addEventListener('change', (e) => {
                const file = e.target.files[0];
                if (file) {
                    bgmAudio.src = URL.createObjectURL(file);
                    bgmAudio.play().then(() => { 
                        isMusicPlaying = true; 
                        updateMusicButton(); 
                    }).catch(console.error);
                }
            });

            document.getElementById('music-btn-label').addEventListener('click', (e) => {
                if(e.target.id === 'music-input') return;
                if(bgmAudio.src) { 
                    e.preventDefault(); 
                    if(isMusicPlaying) { 
                        bgmAudio.pause(); 
                        isMusicPlaying = false; 
                    } else { 
                        bgmAudio.play(); 
                        isMusicPlaying = true; 
                    } 
                    updateMusicButton(); 
                }
            });
            
            window.addEventListener('keydown', (e) => { 
                if (e.key.toLowerCase() === 'h') {
                    document.querySelector('.controls-container').classList.toggle('ui-hidden');
                }
                if (e.key === '1') { STATE.mode = 'TREE'; STATE.focusTarget = null; }
                if (e.key === '2') { STATE.mode = 'SCATTER'; STATE.focusTarget = null; }
                // 亮度调节快捷键
                if (e.key === '+') {
                    renderer.toneMappingExposure = Math.min(3.0, renderer.toneMappingExposure + 0.1);
                }
                if (e.key === '-') {
                    renderer.toneMappingExposure = Math.max(1.0, renderer.toneMappingExposure - 0.1);
                }
                // 金色增强快捷键（效果减弱）
                if (e.key === 'g') {
                    // 临时提升金色灯光亮度（幅度降低）
                    mainGroup.children.forEach(child => {
                        if (child.isPointLight && child.color.getHex() === CONFIG.colors.brightGold) {
                            child.intensity = Math.min(5.0, child.intensity + 0.3);
                        }
                    });
                }
            });
        }

        window.toggleFullScreen = function() {
            if (!document.fullscreenElement) {
                document.documentElement.requestFullscreen();
                document.getElementById('fs-btn').innerText = "⛶ 退出全屏";
            } else {
                if (document.exitFullscreen) {
                    document.exitFullscreen();
                    document.getElementById('fs-btn').innerText = "⛶ 全屏显示";
                }
            }
        }

        window.openDeleteManager = function() {
            const modal = document.getElementById('delete-manager');
            const grid = document.getElementById('photo-grid');
            grid.innerHTML = '';
            
            const photos = particleSystem.filter(p => p.type === 'PHOTO');
            
            if(photos.length === 0) {
                grid.innerHTML = '<div style="color:#f0d9b5;">暂无照片</div>';
            } else {
                photos.forEach((p, index) => {
                    const div = document.createElement('div');
                    div.className = 'photo-item';
                    
                    const canvas = document.createElement('canvas');
                    canvas.width = 100;
                    canvas.height = 100;
                    const ctx = canvas.getContext('2d');
                    
                    if (p.texture && p.texture.image) {
                        ctx.drawImage(p.texture.image, 0, 0, 100, 100);
                    }
                    
                    const img = document.createElement('img');
                    img.className = 'photo-thumb';
                    img.src = canvas.toDataURL();
                    
                    const btn = document.createElement('div');
                    btn.className = 'delete-x';
                    btn.innerText = 'X';
                    btn.onclick = () => deletePhoto(p);
                    
                    div.appendChild(img);
                    div.appendChild(btn);
                    grid.appendChild(div);
                });
            }
            modal.classList.remove('hidden');
        }

        window.closeDeleteManager = function() {
            document.getElementById('delete-manager').classList.add('hidden');
        }

        function deletePhoto(particleRef) {
            photoMeshGroup.remove(particleRef.mesh);
            const idx = particleSystem.indexOf(particleRef);
            if (idx > -1) particleSystem.splice(idx, 1);
            
            if(STATE.focusTarget === particleRef.mesh) {
                STATE.mode = 'SCATTER';
                STATE.focusTarget = null;
            }

            window.openDeleteManager();
        }

        function updateMusicButton() {
            const label = document.getElementById('music-btn-label');
            const text = isMusicPlaying ? "❚❚ 暂停音乐" : "▶ 播放音乐";
            label.childNodes[0].textContent = text + " ";
        }

        // MediaPipe 手势识别 (可选)
        async function initMediaPipeOptional() {
            try {
                const { FilesetResolver, HandLandmarker } = await import('https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.3/+esm');
                
                const video = document.getElementById('webcam');
                const vision = await FilesetResolver.forVisionTasks(
                    "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.3/wasm"
                );
                
                const handLandmarker = await HandLandmarker.createFromOptions(vision, {
                    baseOptions: { 
                        modelAssetPath: 'https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task',
                        delegate: "GPU" 
                    },
                    runningMode: "VIDEO", 
                    numHands: 1
                });
                
                if (navigator.mediaDevices?.getUserMedia) {
                    const stream = await navigator.mediaDevices.getUserMedia({ video: true });
                    video.srcObject = stream;
                    
                    video.addEventListener("loadeddata", () => { 
                        document.getElementById('cam-status').classList.add('active');
                        document.getElementById('gesture-hint').textContent = '等待手势... (+/- 调节亮度, G=增强金色)';
                        startGestureDetection(handLandmarker, video);
                    });
                }
            } catch (error) {
                console.warn('手势识别不可用:', error);
                document.getElementById('gesture-hint').textContent = '键盘控制: 1=树形, 2=散开, H=隐藏UI (+/- 调节亮度, G=增强金色)';
            }
        }

        // 手势检测循环
        function startGestureDetection(handLandmarker, video) {
            let lastVideoTime = -1;
            
            function predict() {
                if (video.currentTime !== lastVideoTime) {
                    lastVideoTime = video.currentTime;
                    const result = handLandmarker.detectForVideo(video, performance.now());
                    processGestures(result);
                }
                requestAnimationFrame(predict);
            }
            
            predict();
        }

        function processGestures(result) {
            const hint = document.getElementById('gesture-hint');
            
            if (result.landmarks && result.landmarks.length > 0) {
                STATE.hand.detected = true;
                const lm = result.landmarks[0];
                STATE.hand.x = (lm[9].x - 0.5) * 2; 
                STATE.hand.y = (lm[9].y - 0.5) * 2;

                const thumb = lm[4]; 
                const index = lm[8]; 
                const wrist = lm[0];
                const pinchDist = Math.hypot(thumb.x - index.x, thumb.y - index.y);
                const tips = [lm[8], lm[12], lm[16], lm[20]];
                let openDist = 0; 
                tips.forEach(t => openDist += Math.hypot(t.x - wrist.x, t.y - wrist.y)); 
                openDist /= 4;

                // 捏合 (抓取照片)
                if (pinchDist < 0.05) {
                    hint.innerText = "状态: 抓取 / 查看 (+/- 调节亮度, G=增强金色)";
                    
                    if (STATE.mode !== 'FOCUS') {
                        const photos = particleSystem.filter(p => p.type === 'PHOTO');
                        let closestPhoto = null;
                        let minScreenDist = Infinity;

                        photos.forEach(p => {
                            p.mesh.updateMatrixWorld();
                            const pos = new THREE.Vector3();
                            p.mesh.getWorldPosition(pos);
                            const screenPos = pos.project(camera); 

                            const dist = Math.hypot(screenPos.x, screenPos.y);
                            
                            if (screenPos.z < 1 && dist < CONFIG.interaction.grabRadius && dist < minScreenDist) {
                                minScreenDist = dist;
                                closestPhoto = p.mesh;
                            }
                        });

                        if (closestPhoto) {
                            STATE.mode = 'FOCUS';
                            STATE.focusTarget = closestPhoto;
                        }
                    }
                } 
                // 握拳 (聚合成树)
                else if (openDist < 0.25) {
                    STATE.mode = 'TREE'; 
                    STATE.focusTarget = null;
                    hint.innerText = "状态: 聚合 (新年红金树) (+/- 调节亮度, G=增强金色)";
                } 
                // 张开手掌 (散开)
                else if (openDist > 0.4) {
                    STATE.mode = 'SCATTER'; 
                    STATE.focusTarget = null;
                    hint.innerText = "状态: 散开 (移动手至边缘旋转) (+/- 调节亮度, G=增强金色)";
                }
            } else {
                STATE.hand.detected = false;
                hint.innerText = "等待手势... (或按 1/2 键切换) (+/- 调节亮度, G=增强金色)";
            }
        }

        // 动画循环
        function animate() {
            requestAnimationFrame(animate);
            const dt = clock.getDelta();

            // 边缘旋转逻辑
            if (STATE.mode === 'SCATTER' && STATE.hand.detected) {
                const threshold = 0.3;
                const speed = CONFIG.interaction.rotationSpeed;
                
                if (STATE.hand.x > threshold) {
                    STATE.rotation.y += speed * dt * (STATE.hand.x - threshold);
                } else if (STATE.hand.x < -threshold) {
                    STATE.rotation.y += speed * dt * (STATE.hand.x + threshold);
                }

                if (STATE.hand.y > threshold) {
                    STATE.rotation.x += speed * dt * (STATE.hand.y - threshold);
                } else if (STATE.hand.y < -threshold) {
                    STATE.rotation.x += speed * dt * (STATE.hand.y + threshold);
                }
            } else {
                if(STATE.mode === 'TREE') {
                    STATE.rotation.y += 0.4 * dt; 
                    STATE.rotation.x += (0 - STATE.rotation.x) * 2.0 * dt;
                } else {
                    STATE.rotation.y += 0.2 * dt; 
                }
            }

            mainGroup.rotation.y = STATE.rotation.y;
            mainGroup.rotation.x = STATE.rotation.x;

            particleSystem.forEach(p => p.update(dt, STATE.mode, STATE.focusTarget));
            
            // 渲染
            if (composer) {
                composer.render();
            } else {
                renderer.render(scene, camera);
            }
        }

        // 页面加载后启动
        init();
    </script>
</body>
</html>
