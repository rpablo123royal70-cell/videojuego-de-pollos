# videojuego-de-pollos
el mejor de pollos 
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <title>Escape de los Pollos 3D</title>
  <style>
    body { margin: 0; overflow: hidden; font-family: Arial, sans-serif; background: #87ceeb; }
    #hud {
      position: absolute; top: 15px; left: 15px; color: #fff;
      background: rgba(0, 0, 0, 0.55); padding: 12px 16px; border-radius: 8px;
      pointer-events: none; line-height: 1.5;
    }
    #gameover {
      display: none; position: absolute; inset: 0; background: rgba(0, 0, 0, 0.75);
      color: white; flex-direction: column; align-items: center; justify-content: center;
      font-size: 28px; text-align: center;
    }
    button {
      margin-top: 15px; padding: 10px 22px; font-size: 18px; cursor: pointer;
      border: none; border-radius: 6px; background: #ff9800; color: #fff; font-weight: bold;
    }
  </style>
</head>
<body>
  <div id="hud">
    <div><strong>Escape de los Pollos</strong></div>
    <div>Pollos derribados: <span id="score">0</span></div>
    <div>Vidas: <span id="lives">3</span></div>
    <hr style="border-color: rgba(255,255,255,0.2)">
    <div><strong>Controles:</strong></div>
    <div>A / D o Flechas: Esquivar a los lados</div>
    <div>W / S o Arriba / Abajo: Correr</div>
    <div>Espacio: Saltar sobre pollos</div>
    <div>Clic izquierdo o F: Disparar pistola de olla</div>
  </div>

  <div id="gameover">
    <div id="finalText">¡Te atraparon los pollos!</div>
    <button onclick="location.reload()">Jugar de nuevo</button>
  </div>

  <script src="https://cloudflare.com"></script>
  <script>
    // 1. ESCENA, CÁMARA Y RENDERER
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb);
    scene.fog = new THREE.Fog(0x87ceeb, 30, 140);

    const camera = new THREE.PerspectiveCamera(65, window.innerWidth / window.innerHeight, 0.1, 200);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.body.appendChild(renderer.domElement);

    // Luces
    scene.add(new THREE.AmbientLight(0xffffff, 0.65));
    const dirLight = new THREE.DirectionalLight(0xffffff, 0.85);
    dirLight.position.set(30, 50, 20);
    scene.add(dirLight);

    // 2. CIUDAD (SUELO, CALLE Y EDIFICIOS)
    const ground = new THREE.Mesh(
      new THREE.PlaneGeometry(300, 300),
      new THREE.MeshLambertMaterial({ color: 0x4caf50 })
    );
    ground.rotation.x = -Math.PI / 2;
    scene.add(ground);

    const road = new THREE.Mesh(
      new THREE.PlaneGeometry(24, 300),
      new THREE.MeshLambertMaterial({ color: 0x333333 })
    );
    road.rotation.x = -Math.PI / 2;
    road.position.y = 0.02;
    scene.add(road);

    const buildingColors = [0xd7ccc8, 0xb0bec5, 0xffe0b2, 0xcfd8dc, 0xf5f5f5];
    for (let z = -120; z <= 120; z += 18) {
      [-20, 20].forEach(x => {
        const h = 10 + Math.random() * 18;
        const b = new THREE.Mesh(
          new THREE.BoxGeometry(12, h, 12),
          new THREE.MeshLambertMaterial({ color: buildingColors[Math.floor(Math.random() * buildingColors.length)] })
        );
        b.position.set(x, h / 2, z);
        scene.add(b);
      });
    }

    // 3. JUGADOR Y PISTOLA DE OLLA
    const player = new THREE.Group();
    const body = new THREE.Mesh(
      new THREE.BoxGeometry(1, 1.8, 1),
      new THREE.MeshLambertMaterial({ color: 0x1e88e5 })
    );
    body.position.y = 0.9;
    player.add(body);

    // Pistola de olla en la mano derecha
    const potGun = new THREE.Group();
    const potBody = new THREE.Mesh(
      new THREE.CylinderGeometry(0.32, 0.28, 0.45, 16),
      new THREE.MeshStandardMaterial({ color: 0x616161, metalness: 0.7, roughness: 0.3 })
    );
    potBody.rotation.x = Math.PI / 2;
    const potHandle = new THREE.Mesh(
      new THREE.BoxGeometry(0.1, 0.1, 0.45),
      new THREE.MeshLambertMaterial({ color: 0x212121 })
    );
    potHandle.position.set(0, -0.1, 0.35);
    potGun.add(potBody, potHandle);
    potGun.position.set(0.75, 1.1, -0.5);
    player.add(potGun);

    player.position.set(0, 0, 20);
    scene.add(player);

    // 4. FUNCIONES PARA CREAR POLLOS Y PALOMAS
    const chickens = [];
    const bullets = [];
    const pigeons = [];

    function createChicken(x, z) {
      const g = new THREE.Group();
      const torso = new THREE.Mesh(
        new THREE.BoxGeometry(0.9, 0.8, 1.1),
        new THREE.MeshLambertMaterial({ color: 0xffffff })
      );
      torso.position.y = 0.6;
      const head = new THREE.Mesh(
        new THREE.BoxGeometry(0.45, 0.5, 0.45),
        new THREE.MeshLambertMaterial({ color: 0xffffff })
      );
      head.position.set(0, 1.1, 0.4);
      const beak = new THREE.Mesh(
        new THREE.ConeGeometry(0.15, 0.3, 4),
        new THREE.MeshLambertMaterial({ color: 0xff9800 })
      );
      beak.rotation.x = Math.PI / 2;
      beak.position.set(0, 1.05, 0.7);
      const comb = new THREE.Mesh(
        new THREE.BoxGeometry(0.12, 0.22, 0.3),
        new THREE.MeshLambertMaterial({ color: 0xe53935 })
      );
      comb.position.set(0, 1.4, 0.4);
      g.add(torso, head, beak, comb);
      g.position.set(x, 0, z);
      scene.add(g);
      chickens.push(g);
    }

    function createPigeon() {
      const p = new THREE.Group();
      const pBody = new THREE.Mesh(
        new THREE.BoxGeometry(0.5, 0.35, 0.7),
        new THREE.MeshLambertMaterial({ color: 0x90a4ae })
      );
      const wingL = new THREE.Mesh(
        new THREE.BoxGeometry(0.7, 0.06, 0.35),
        new THREE.MeshLambertMaterial({ color: 0xb0bec5 })
      );
      wingL.position.x = -0.5;
      const wingR = wingL.clone();
      wingR.position.x = 0.5;
      p.add(pBody, wingL, wingR);
      p.position.set((Math.random() - 0.5) * 40, 5 + Math.random() * 8, (Math.random() - 0.5) * 140);
      p.userData = {
        speedX: (Math.random() - 0.5) * 0.08,
        speedZ: (Math.random() - 0.5) * 0.08,
        wingL, wingR, phase: Math.random() * Math.PI * 2
      };
      scene.add(p);
      pigeons.push(p);
    }

    for (let i = 0; i < 18; i++) {
      createChicken((Math.random() - 0.5) * 18, -15 - Math.random() * 90);
    }
    for (let i = 0; i < 15; i++) {
      createPigeon();
    }

    // 5. CONTROLES Y DISPARO DE PISTOLA DE OLLA
    const keys = {};
    let velocityY = 0;
    let isGrounded = true;
    let score = 0;
    let lives = 3;
    let gameOver = false;
    let invulnerable = 0;

    window.addEventListener("keydown", e => {
      keys[e.code] = true;
      if (e.code === "Space" && isGrounded && !gameOver) {
        velocityY = 0.28;
        isGrounded = false;
      }
      if (e.code === "KeyF") shootPot();
    });
    window.addEventListener("keyup", e => keys[e.code] = false);
    window.addEventListener("mousedown", () => shootPot());

    function shootPot() {
      if (gameOver) return;
      // Proyectil (tapa/olla pequeña disparada desde la pistola de olla)
      const proj = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.28, 0.14, 14),
        new THREE.MeshStandardMaterial({ color: 0x9e9e9e, metalness: 0.8 })
      );
      proj.position.copy(player.position);
      proj.position.x += 0.75;
      proj.position.y += 1.1;
      proj.position.z -= 1.0;
      scene.add(proj);
      bullets.push(proj);
    }

    // 6. BUCLE PRINCIPAL DEL JUEGO
    function animate() {
      if (gameOver) return;
      requestAnimationFrame(animate);

      // Movimiento lateral (esquivar) y avance
      const speed = 0.22;
      if (keys["KeyA"] || keys["ArrowLeft"]) player.position.x -= speed;
      if (keys["KeyD"] || keys["ArrowRight"]) player.position.x += speed;
      if (keys["KeyW"] || keys["ArrowUp"]) player.position.z -= speed;
      if (keys["KeyS"] || keys["ArrowDown"]) player.position.z += speed;

      // Límites de la calle
      player.position.x = Math.max(-10.5, Math.min(10.5, player.position.x));
      player.position.z = Math.max(-110, Math.min(110, player.position.z));

      // Salto y gravedad
      player.position.y += velocityY;
      if (player.position.y > 0) {
        velocityY -= 0.014;
      } else {
        player.position.y = 0;
        velocityY = 0;
        isGrounded = true;
      }

      // Cámara siguiendo al jugador
      camera.position.set(player.position.x * 0.6, player.position.y + 4.5, player.position.z + 9);
      camera.lookAt(player.position.x, player.position.y + 1.2, player.position.z - 6);

      // Movimiento de palomas (solo decorativas, no hacen daño)
      pigeons.forEach(p => {
        p.position.x += p.userData.speedX;
        p.position.z += p.userData.speedZ;
        p.userData.phase += 0.18;
        p.userData.wingL.rotation.z = Math.sin(p.userData.phase) * 0.5;
        p.userData.wingR.rotation.z = -Math.sin(p.userData.phase) * 0.5;
        if (Math.abs(p.position.x) > 35) p.userData.speedX *= -1;
        if (Math.abs(p.position.z) > 110) p.userData.speedZ *= -1;
      });

      // Balas de la pistola de olla
      for (let i = bullets.length - 1; i >= 0; i--) {
        const b = bullets[i];
        b.position.z -= 0.95;
        b.rotation.y += 0.25;
        if (b.position.z < player.position.z - 80) {
          scene.remove(b);
          bullets.splice(i, 1);
        }
      }

      // Pollos persiguiendo al jugador
      if (invulnerable > 0) invulnerable--;
      for (let i = chickens.length - 1; i >= 0; i--) {
        const c = chickens[i];
        const dx = player.position.x - c.position.x;
        const dz = player.position.z - c.position.z;
        const dist = Math.hypot(dx, dz);

        if (dist > 0.1) {
          c.position.x += (dx / dist) * 0.095;
          c.position.z += (dz / dist) * 0.095;
          c.lookAt(player.position.x, 0, player.position.z);
        }

        // Colisión bala de olla vs pollo
        let hit = false;
        for (let j = bullets.length - 1; j >= 0; j--) {
          if (c.position.distanceTo(bullets[j].position) < 1.1) {
            scene.remove(bullets[j]);
            bullets.splice(j, 1);
            hit = true;
            break;
          }
        }

        if (hit) {
          score++;
          document.getElementById("score").textContent = score;
          // Reaparecer pollo más lejos
          c.position.set((Math.random() - 0.5) * 18, 0, player.position.z - 45 - Math.random() * 40);
          continue;
        }

        // Colisión pollo vs jugador (si saltas por encima en Y > 1.2, lo esquivas)
        if (dist < 1.15 && player.position.y < 1.2 && invulnerable === 0) {
          lives--;
          invulnerable = 60;
          document.getElementById("lives").textContent = lives;
          if (lives <= 0) {
            gameOver = true;
            document.getElementById("gameover").style.display = "flex";
          }
        }
      }

      renderer.render(scene, camera);
    }

    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>

