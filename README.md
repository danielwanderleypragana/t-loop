# t-loop


 <!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Protocolo Senescência - Núcleo e Derme</title>
    <style>
        :root {
            --ouro-colageno: #D4AF37;
            --azul-telomero: #00BFFF;
            --rubi-ancora: #E23636;
            --vazio-fundo: #05050A;
        }
        body {
            margin: 0; overflow: hidden; background-color: var(--vazio-fundo);
            font-family: 'Times New Roman', serif; color: #fff; user-select: none;
        }
        #canvas-container { width: 100vw; height: 100vh; position: absolute; z-index: 1; cursor: grab; }
        #canvas-container:active { cursor: grabbing; }
        
        #ui-layer {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            z-index: 2; pointer-events: none; padding: 40px; box-sizing: border-box;
            display: flex; flex-direction: column; justify-content: space-between;
        }
        .header h1 { margin: 0; font-size: 3rem; color: var(--ouro-colageno); text-shadow: 0 0 20px rgba(212,175,55,0.4); letter-spacing: 2px; }
        .header p { margin-top: 5px; font-family: Arial; font-size: 0.8rem; letter-spacing: 5px; color: var(--azul-telomero); text-transform: uppercase; }
        
        .legend {
            background: rgba(5,5,10,0.8); border-left: 3px solid var(--azul-telomero); padding: 20px;
            backdrop-filter: blur(10px); pointer-events: auto; font-family: Arial;
        }
        .legend-item { display: flex; align-items: center; margin: 10px 0; font-size: 0.75rem; letter-spacing: 1px; text-transform: uppercase; }
        .color-box { width: 10px; height: 10px; border-radius: 50%; margin-right: 15px; box-shadow: 0 0 10px currentColor; }
    </style>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
</head>
<body>

    <div id="canvas-container"></div>

    <div id="ui-layer">
        <div class="header">
            <h1>Senescência Reversa</h1>
            <p>Integração: T-Loop (DNA) & Tripla Hélice (Derme)</p>
        </div>
        <div class="legend">
            <div class="legend-item">
                <div class="color-box" style="background: #00BFFF; color: #00BFFF;"></div>
                <span>Curvatura T-Loop (Pi: 85/27)</span>
            </div>
            <div class="legend-item">
                <div class="color-box" style="background: #D4AF37; color: #D4AF37;"></div>
                <span>Tripla Hélice Colágeno (Tensegridade 54/13)</span>
            </div>
            <div class="legend-item">
                <div class="color-box" style="background: #E23636; color: #E23636;"></div>
                <span>Vértice de Ancoragem (Shelterin)</span>
            </div>
        </div>
    </div>

    <script>
        const scene = new THREE.Scene();
        scene.fog = new THREE.FogExp2(0x05050A, 0.015);
        const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.set(0, 0, 80);

        const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(window.devicePixelRatio);
        document.getElementById('canvas-container').appendChild(renderer.domElement);

        const controls = new THREE.OrbitControls(camera, renderer.domElement);
        controls.enableDamping = true; controls.dampingFactor = 0.05; controls.autoRotate = true; controls.autoRotateSpeed = 1.0;

        const light1 = new THREE.PointLight(0xD4AF37, 2, 100); light1.position.set(30, 30, 20); scene.add(light1);
        const light2 = new THREE.PointLight(0x00BFFF, 2.5, 100); light2.position.set(-30, -30, -20); scene.add(light2);
        scene.add(new THREE.AmbientLight(0xffffff, 0.2));

        const matCollagen = new THREE.MeshPhysicalMaterial({ color: 0xD4AF37, metalness: 0.6, roughness: 0.2 });
        const matDNA = new THREE.MeshPhysicalMaterial({ color: 0x00BFFF, metalness: 0.8, roughness: 0.1, emissive: 0x002244 });
        const matAnchor = new THREE.MeshPhysicalMaterial({ color: 0xE23636, metalness: 0.4, emissive: 0x550000 });

        const structure = new THREE.Group();

        // 1. O NÚCLEO: T-Loop do Telômero (DNA)
        const tLoopCurve = new THREE.CatmullRomCurve3([
            new THREE.Vector3(0, -20, 0),
            new THREE.Vector3(5, -10, 5),
            new THREE.Vector3(10, 0, 0),
            new THREE.Vector3(0, 10, -10),
            new THREE.Vector3(-10, 0, 0), // O Loop faz a volta (Curvatura Pi)
            new THREE.Vector3(0, -5, 5),
            new THREE.Vector3(2, -15, 0) // Invasão da fita dupla
        ]);
        
        const dnaTube = new THREE.Mesh(new THREE.TubeGeometry(tLoopCurve, 64, 1.2, 16, false), matDNA);
        structure.add(dnaTube);

        const anchorPoint = new THREE.Mesh(new THREE.SphereGeometry(2.5, 32, 32), matAnchor);
        anchorPoint.position.copy(tLoopCurve.points[5]); // Ponto de invasão e proteção Shelterin
        structure.add(anchorPoint);
        const glowAnchor = new THREE.PointLight(0xE23636, 2, 20);
        glowAnchor.position.copy(anchorPoint.position);
        structure.add(glowAnchor);

        // 2. A MATRIZ: Tripla Hélice de Colágeno (Tensegridade)
        const colHeight = 50;
        const colRadius = 12;
        const colTurns = 3;
        const colPoints = 100;
        
        for(let helix = 0; helix < 3; helix++) {
            const offset = (Math.PI * 2 / 3) * helix;
            const points = [];
            for(let i = 0; i <= colPoints; i++) {
                const t = i / colPoints;
                const angle = t * Math.PI * 2 * colTurns + offset;
                const y = (t - 0.5) * colHeight;
                // Efeito de "aperto" topológico no centro (saturação 0.9963)
                const currentRadius = colRadius * (1 - 0.4 * Math.sin(t * Math.PI)); 
                const x = Math.cos(angle) * currentRadius;
                const z = Math.sin(angle) * currentRadius;
                points.push(new THREE.Vector3(x, y, z));
            }
            const colCurve = new THREE.CatmullRomCurve3(points);
            const colTube = new THREE.Mesh(new THREE.TubeGeometry(colCurve, 100, 0.6, 8, false), matCollagen);
            structure.add(colTube);
        }

        // Partículas Estromais
        const partsGeo = new THREE.BufferGeometry();
        const partsCount = 500;
        const posArray = new Float32Array(partsCount * 3);
        for(let i=0; i<partsCount*3; i+=3) {
            posArray[i] = (Math.random() - 0.5) * 40;
            posArray[i+1] = (Math.random() - 0.5) * 60;
            posArray[i+2] = (Math.random() - 0.5) * 40;
        }
        partsGeo.setAttribute('position', new THREE.BufferAttribute(posArray, 3));
        const partsMat = new THREE.PointsMaterial({ size: 0.2, color: 0xD4AF37, transparent: true, opacity: 0.4 });
        const partsMesh = new THREE.Points(partsGeo, partsMat);
        structure.add(partsMesh);

        scene.add(structure);

        function animate() {
            requestAnimationFrame(animate);
            controls.update();
            structure.position.y = Math.sin(Date.now() * 0.001) * 1.5; // Respiração tecidual
            partsMesh.rotation.y -= 0.002;
            renderer.render(scene, camera);
        }
        
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
        animate();
    </script>
</body>
</html>
