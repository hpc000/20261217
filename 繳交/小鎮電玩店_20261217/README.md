---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://hpc000.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://hpc000.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/hpc000/20261217
📝 **HackMD 筆記**：https://hackmd.io/@hhpc/HyIiRb--ml
:::

## 詢問AI_1

> 需求卡｜結果：部分成功｜2026/12/17 14:29:20

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，另外開一個書店，進入之後，可以有簡單的數學加減法
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂，多邊形方塊與圓形都採淡粉色與白色組成）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子；遊戲在 game/index.html
數學題目內容寫在math/index.html
【互動】滑鼠按到哪，主角就走到哪，方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**index/index (2).html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 歡樂小鎮｜電玩店與數學書店</title>

  <!-- 使用 importmap 指定本機 lib/three.module.js，不連外部 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 全螢幕設定與基本字體 */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #1b2432;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布容器 */
    #scene-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    /* 畫面上方提示與通關得分橫幅 */
    #top-hud {
      position: fixed;
      top: 18px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 20;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      pointer-events: none;
      width: 92%;
      max-width: 680px;
    }

    #status-banner {
      background: rgba(20, 24, 38, 0.86);
      color: #fff;
      border: 2px solid rgba(255, 182, 222, 0.75);
      border-radius: 999px;
      padding: 10px 22px;
      font-size: 16px;
      font-weight: 700;
      letter-spacing: 0.5px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
      opacity: 0;
      transform: translateY(-10px);
      transition: opacity 0.25s ease, transform 0.25s ease;
      text-align: center;
    }

    #status-banner.show {
      opacity: 1;
      transform: translateY(0);
    }

    #interact-prompt {
      background: rgba(255, 248, 220, 0.96);
      color: #231942;
      border: 2px solid #ff5da2;
      border-radius: 14px;
      padding: 10px 18px;
      font-size: 15px;
      font-weight: 700;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.25);
      display: none;
      text-align: center;
    }

    /* 左上角簡短操作說明 */
    #help-card {
      position: fixed;
      top: 18px;
      left: 18px;
      z-index: 15;
      background: rgba(255, 255, 255, 0.88);
      color: #222;
      padding: 10px 14px;
      border-radius: 12px;
      font-size: 13px;
      line-height: 1.55;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.18);
      pointer-events: none;
    }

    /* 進店時的黑幕轉場層 */
    #blackout-overlay {
      position: fixed;
      inset: 0;
      background: #000;
      z-index: 40;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.35s ease;
    }

    #blackout-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 內嵌小遊戲 / 數學書店的 iframe 視窗 */
    #activity-modal {
      position: fixed;
      inset: 0;
      background: rgba(10, 12, 20, 0.94);
      z-index: 50;
      display: none;
      flex-direction: column;
    }

    #activity-modal.open {
      display: flex;
    }

    #activity-toolbar {
      height: 46px;
      background: #161b2e;
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 16px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
      font-size: 14px;
    }

    #close-activity-btn {
      background: #ff4d8d;
      color: #fff;
      border: none;
      border-radius: 8px;
      padding: 6px 12px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
    }

    #activity-frame {
      flex: 1;
      width: 100%;
      height: calc(100% - 46px);
      border: none;
      background: #111;
    }

    /* 手機 / 觸控 / F12 行動裝置模式控制按鈕 */
    #mobile-controls {
      position: fixed;
      inset: 0;
      z-index: 25;
      pointer-events: none;
      display: none;
    }

    body.mobile-mode #mobile-controls {
      display: block;
    }

    .dpad-group {
      position: fixed;
      left: 20px;
      bottom: 22px;
      width: 156px;
      height: 156px;
      pointer-events: auto;
    }

    .pad-btn {
      position: absolute;
      width: 50px;
      height: 50px;
      border-radius: 14px;
      border: 2px solid rgba(255, 255, 255, 0.75);
      background: rgba(30, 36, 58, 0.78);
      color: #fff;
      font-size: 20px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    }

    .pad-btn:active, .pad-btn.pressed {
      background: #ff5da2;
      transform: scale(0.95);
    }

    #btn-up    { left: 53px; top: 0; }
    #btn-down  { left: 53px; bottom: 0; }
    #btn-left  { left: 0; top: 53px; }
    #btn-right { right: 0; top: 53px; }

    #btn-action-e {
      position: fixed;
      right: 24px;
      bottom: 36px;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      border: 3px solid #fff;
      background: linear-gradient(135deg, #ff5da2, #7b2cbf);
      color: #fff;
      font-size: 20px;
      font-weight: 800;
      pointer-events: auto;
      touch-action: none;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
    }

    #btn-action-e:active, #btn-action-e.pressed {
      transform: scale(0.93);
    }
  </style>
</head>
<body>
  <!-- 3D 場景畫布 -->
  <div id="scene-container"></div>

  <!-- 左上角操作提示 -->
  <div id="help-card">
    <div><strong>移動：</strong>WASD / 方向鍵 / 點擊草地與道路</div>
    <div><strong>開門：</strong>靠近門口 2 公尺內按 <strong>E</strong></div>
    <div><strong>商店：</strong>深紫色「GAME 電玩店」｜淡粉白「數學書店」</div>
  </div>

  <!-- 上方狀態與互動提示 -->
  <div id="top-hud">
    <div id="status-banner"></div>
    <div id="interact-prompt"></div>
  </div>

  <!-- 進門黑幕 -->
  <div id="blackout-overlay"></div>

  <!-- 遊戲 / 數學書店嵌入容器 -->
  <div id="activity-modal">
    <div id="activity-toolbar">
      <span id="activity-title">互動視窗</span>
      <button id="close-activity-btn" type="button">返回小鎮</button>
    </div>
    <iframe id="activity-frame" title="互動內容"></iframe>
  </div>

  <!-- 手機版方向鍵與 E 開門鍵 -->
  <div id="mobile-controls">
    <div class="dpad-group">
      <button id="btn-up" class="pad-btn" type="button" aria-label="向上">▲</button>
      <button id="btn-down" class="pad-btn" type="button" aria-label="向下">▼</button>
      <button id="btn-left" class="pad-btn" type="button" aria-label="向左">◀</button>
      <button id="btn-right" class="pad-btn" type="button" aria-label="向右">▶</button>
    </div>
    <button id="btn-action-e" type="button" aria-label="開門 E">E</button>
  </div>

  <script type="module">
    import * as THREE from "three";

    // =========================================================
    // 1. 場景、相機、渲染器與燈光初始化
    // =========================================================
    const container = document.getElementById("scene-container");
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x9bd7ff);
    scene.fog = new THREE.Fog(0x9bd7ff, 35, 85);

    const camera = new THREE.PerspectiveCamera(
      55,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // 環境光與方向光（投射陰影）
    const hemiLight = new THREE.HemisphereLight(0xffffff, 0x7ec87e, 0.85);
    hemiLight.position.set(0, 30, 0);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xfff6e5, 1.15);
    dirLight.position.set(18, 28, 16);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 2048;
    dirLight.shadow.mapSize.height = 2048;
    dirLight.shadow.camera.near = 2;
    dirLight.shadow.camera.far = 80;
    const d = 26;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // =========================================================
    // 2. 40×40 草地與十字道路
    // =========================================================
    const TOWN_HALF = 20; // 40x40 草地範圍為 [-20, 20]
    const groundGroup = new THREE.Group();
    scene.add(groundGroup);

    const grassMesh = new THREE.Mesh(
      new THREE.BoxGeometry(40, 1, 40),
      new THREE.MeshStandardMaterial({ color: 0x74c67a, roughness: 0.9 })
    );
    grassMesh.position.set(0, -0.5, 0);
    grassMesh.receiveShadow = true;
    groundGroup.add(grassMesh);

    const roadMat = new THREE.MeshStandardMaterial({ color: 0x4b5262, roughness: 0.85 });
    const lineMat = new THREE.MeshStandardMaterial({ color: 0xfff3b0, roughness: 0.6 });

    // 東西向道路與南北向道路形成十字路
    const roadNS = new THREE.Mesh(new THREE.BoxGeometry(4.4, 0.06, 40), roadMat);
    roadNS.position.set(0, 0.03, 0);
    roadNS.receiveShadow = true;
    groundGroup.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.BoxGeometry(40, 0.06, 4.4), roadMat);
    roadEW.position.set(0, 0.03, 0);
    roadEW.receiveShadow = true;
    groundGroup.add(roadEW);

    // 道路虛線標記
    for (let p = -17; p <= 17; p += 4) {
      if (Math.abs(p) < 2.5) continue;
      const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.08, 1.6), lineMat);
      dashNS.position.set(0, 0.04, p);
      groundGroup.add(dashNS);

      const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.08, 0.18), lineMat);
      dashEW.position.set(p, 0.04, 0);
      groundGroup.add(dashEW);
    }

    // =========================================================
    // 3. 製作招牌文字的 CanvasTexture 輔助函式
    // =========================================================
    function createSignTexture(title, subtitle, bgColor, textColor, borderColor) {
      const canvas = document.createElement("canvas");
      canvas.width = 512;
      canvas.height = 160;
      const ctx = canvas.getContext("2d");

      ctx.fillStyle = bgColor;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.strokeStyle = borderColor;
      ctx.lineWidth = 10;
      ctx.strokeRect(10, 10, canvas.width - 20, canvas.height - 20);

      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.fillStyle = textColor;
      ctx.shadowColor = textColor;
      ctx.shadowBlur = 18;
      ctx.font = "bold 56px 'Microsoft JhengHei', sans-serif";
      ctx.fillText(title, canvas.width / 2, subtitle ? 60 : 82);

      if (subtitle) {
        ctx.shadowBlur = 8;
        ctx.font = "bold 28px 'Microsoft JhengHei', sans-serif";
        ctx.fillText(subtitle, canvas.width / 2, 118);
      }

      const tex = new THREE.CanvasTexture(canvas);
      tex.needsUpdate = true;
      return tex;
    }

    // =========================================================
    // 4. 建立 4 棟房子（含深紫色 GAME 電玩店、數學書店、2 棟淡粉白房子）
    //    每棟房子包含：碰撞箱、可繞門軸轉動的門、門口互動點
    // =========================================================
    const colliders = []; // { minX, maxX, minZ, maxZ }
    const doors = [];     // 可互動商店門資料

    function createHouse({
      name,
      x,
      z,
      width,
      depth,
      wallHeight,
      roofHeight,
      wallColor,
      roofColor,
      facingY = 0, // 0 表示門朝 +Z
      hasDoor = false,
      doorId = null,
      signConfig = null
    }) {
      const houseGroup = new THREE.Group();
      houseGroup.position.set(x, 0, z);
      houseGroup.rotation.y = facingY;
      scene.add(houseGroup);

      // 房子主體（方塊）
      const bodyMesh = new THREE.Mesh(
        new THREE.BoxGeometry(width, wallHeight, depth),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.7 })
      );
      bodyMesh.position.y = wallHeight / 2;
      bodyMesh.castShadow = true;
      bodyMesh.receiveShadow = true;
      houseGroup.add(bodyMesh);

      // 四角錐屋頂（ConeGeometry 4 邊即為四角錐）
      const roofRadius = Math.hypot(width, depth) * 0.54;
      const roofMesh = new THREE.Mesh(
        new THREE.ConeGeometry(roofRadius, roofHeight, 4),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.65 })
      );
      roofMesh.position.y = wallHeight + roofHeight / 2;
      roofMesh.rotation.y = Math.PI / 4;
      roofMesh.castShadow = true;
      houseGroup.add(roofMesh);

      // 窗戶裝飾（淡粉/白框）
      const winMat = new THREE.MeshStandardMaterial({ color: 0xfff5fa, emissive: 0x221122 });
      const leftWin = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.1, 0.16), winMat);
      leftWin.position.set(-width * 0.28, wallHeight * 0.55, depth / 2 + 0.05);
      houseGroup.add(leftWin);

      const rightWin = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.1, 0.16), winMat);
      rightWin.position.set(width * 0.28, wallHeight * 0.55, depth / 2 + 0.05);
      houseGroup.add(rightWin);

      // 屋頂招牌
      if (signConfig) {
        const signTex = createSignTexture(
          signConfig.title,
          signConfig.subtitle,
          signConfig.bg,
          signConfig.fg,
          signConfig.border
        );
        const signBoard = new THREE.Mesh(
          new THREE.BoxGeometry(Math.min(width * 0.92, 5.6), 1.35, 0.24),
          new THREE.MeshStandardMaterial({
            map: signTex,
            emissive: new THREE.Color(0xffffff),
            emissiveMap: signTex,
            emissiveIntensity: 0.35
          })
        );
        signBoard.position.set(0, wallHeight + 0.45, depth / 2 + 0.15);
        houseGroup.add(signBoard);
      }

      // 可轉動的門（以門框左邊緣為轉軸 pivot）
      let doorPivot = null;
      if (hasDoor && doorId) {
        const doorW = 1.35;
        const doorH = 2.3;
        const doorZ = depth / 2 + 0.08;

        doorPivot = new THREE.Group();
        doorPivot.position.set(-doorW / 2, 0, doorZ);
        houseGroup.add(doorPivot);

        const doorLeaf = new THREE.Mesh(
          new THREE.BoxGeometry(doorW, doorH, 0.14),
          new THREE.MeshStandardMaterial({ color: 0xffd6e7, roughness: 0.5 })
        );
        doorLeaf.position.set(doorW / 2, doorH / 2, 0);
        doorLeaf.castShadow = true;
        doorPivot.add(doorLeaf);

        // 計算世界座標下的門前位置（供 2 公尺距離判斷與進出動畫）
        houseGroup.updateMatrixWorld(true);
        const localFront = new THREE.Vector3(0, 0, depth / 2 + 1.15);
        const worldFront = localFront.applyMatrix4(houseGroup.matrixWorld);

        const localInside = new THREE.Vector3(0, 0, depth / 2 - 0.6);
        const worldInside = localInside.applyMatrix4(houseGroup.matrixWorld);

        doors.push({
          id: doorId,
          name,
          pivot: doorPivot,
          angle: 0,
          targetAngle: 0,
          frontPos: new THREE.Vector3(worldFront.x, 0, worldFront.z),
          insidePos: new THREE.Vector3(worldInside.x, 0, worldInside.z),
          facingY
        });
      }

      // 計算世界座標下的建築碰撞範圍
      houseGroup.updateMatrixWorld(true);
      const box = new THREE.Box3().setFromObject(bodyMesh);
      colliders.push({
        minX: box.min.x - 0.35,
        maxX: box.max.x + 0.35,
        minZ: box.min.z - 0.35,
        maxZ: box.max.z + 0.35
      });

      return houseGroup;
    }

    // 1. 深紫色大房子：GAME 電玩店（霓虹粉紅字招牌）
    createHouse({
      name: "GAME 電玩店",
      x: -8.5,
      z: -8.5,
      width: 6.6,
      depth: 6.2,
      wallHeight: 4.2,
      roofHeight: 2.6,
      wallColor: 0x3b1566,
      roofColor: 0xffb3d9,
      facingY: Math.PI / 4, // 朝向十字路口方向
      hasDoor: true,
      doorId: "game-shop",
      signConfig: {
        title: "GAME 電玩店",
        subtitle: "闖關挑戰",
        bg: "#1b0933",
        fg: "#ff4fd8",
        border: "#ff85e4"
      }
    });

    // 2. 數學書店（淡粉色與白色組成，進入後可做簡單加減法）
    createHouse({
      name: "數學書店",
      x: 8.5,
      z: -8.5,
      width: 5.4,
      depth: 5.2,
      wallHeight: 3.5,
      roofHeight: 2.2,
      wallColor: 0xffdce8,
      roofColor: 0xffffff,
      facingY: -Math.PI / 4,
      hasDoor: true,
      doorId: "math-shop",
      signConfig: {
        title: "數學書店",
        subtitle: "加減法教室",
        bg: "#fff5f9",
        fg: "#d63384",
        border: "#f7a8c4"
      }
    });

    // 3. 淡粉色房子
    createHouse({
      name: "粉紅小屋",
      x: -9.0,
      z: 9.0,
      width: 4.8,
      depth: 4.8,
      wallHeight: 3.2,
      roofHeight: 2.0,
      wallColor: 0xffc8dd,
      roofColor: 0xfff0f5,
      facingY: (3 * Math.PI) / 4
    });

    // 4. 白色小屋
    createHouse({
      name: "白雪小屋",
      x: 9.0,
      z: 9.0,
      width: 4.8,
      depth: 4.8,
      wallHeight: 3.2,
      roofHeight: 2.0,
      wallColor: 0xffffff,
      roofColor: 0xffb3c6,
      facingY: (-3 * Math.PI) / 4
    });

    // =========================================================
    // 5. 建立 8 棵樹（圓柱樹幹 + 圓錐/球形樹冠 + 碰撞範圍）
    // =========================================================
    const treeCoords = [
      [-15, -14], [-3.8, -14], [3.8, -14], [15, -14],
      [-15, 14],  [-3.8, 14],  [3.8, 14],  [15, 14]
    ];

    const trunkMat = new THREE.MeshStandardMaterial({ color: 0x8d5b4c, roughness: 0.9 });
    const leafMat = new THREE.MeshStandardMaterial({ color: 0x4caf50, roughness: 0.8 });

    treeCoords.forEach(([tx, tz], idx) => {
      const tree = new THREE.Group();
      tree.position.set(tx, 0, tz);

      const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.42, 1.8, 10), trunkMat);
      trunk.position.y = 0.9;
      trunk.castShadow = true;
      tree.add(trunk);

      const crown =
        idx % 2 === 0
          ? new THREE.Mesh(new THREE.ConeGeometry(1.55, 3.2, 8), leafMat)
          : new THREE.Mesh(new THREE.DodecahedronGeometry(1.45, 0), leafMat);
      crown.position.y = 2.9;
      crown.castShadow = true;
      tree.add(crown);

      scene.add(tree);

      colliders.push({
        minX: tx - 0.65,
        maxX: tx + 0.65,
        minZ: tz - 0.65,
        maxZ: tz + 0.65
      });
    });

    // =========================================================
    // 6. 建立主角（方塊身體、球形頭、圓柱手腳、紅色帽子）
    // =========================================================
    const heroGroup = new THREE.Group();
    heroGroup.position.set(0, 0, 5.5);
    scene.add(heroGroup);

    const heroVisual = new THREE.Group(); // 用於跳躍與舉手慶祝
    heroGroup.add(heroVisual);

    const bodyMat = new THREE.MeshStandardMaterial({ color: 0x4ea8de, roughness: 0.6 });
    const skinMat = new THREE.MeshStandardMaterial({ color: 0xffdbac, roughness: 0.7 });
    const limbMat = new THREE.MeshStandardMaterial({ color: 0x2b2d42, roughness: 0.7 });
    const hatMat = new THREE.MeshStandardMaterial({ color: 0xe63946, roughness: 0.5 });

    // 方塊身體
    const torso = new THREE.Mesh(new THREE.BoxGeometry(0.9, 1.05, 0.55), bodyMat);
    torso.position.y = 1.25;
    torso.castShadow = true;
    heroVisual.add(torso);

    // 球形頭
    const head = new THREE.Mesh(new THREE.SphereGeometry(0.46, 18, 18), skinMat);
    head.position.y = 2.18;
    head.castShadow = true;
    heroVisual.add(head);

    // 紅色帽子（帽身 + 帽簷）
    const hatCap = new THREE.Mesh(new THREE.CylinderGeometry(0.48, 0.5, 0.34, 18), hatMat);
    hatCap.position.y = 2.52;
    hatCap.castShadow = true;
    heroVisual.add(hatCap);

    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.62, 0.62, 0.06, 18), hatMat);
    hatBrim.position.set(0, 2.38, 0.12);
    hatBrim.castShadow = true;
    heroVisual.add(hatBrim);

    // 左右手臂關節（方便擺動與慶祝舉手）
    function createLimb(radius, length) {
      const pivot = new THREE.Group();
      const mesh = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, length, 10),
        limbMat
      );
      mesh.position.y = -length / 2;
      mesh.castShadow = true;
      pivot.add(mesh);
      return pivot;
    }

    const leftArm = createLimb(0.14, 0.85);
    leftArm.position.set(-0.62, 1.72, 0);
    heroVisual.add(leftArm);

    const rightArm = createLimb(0.14, 0.85);
    rightArm.position.set(0.62, 1.72, 0);
    heroVisual.add(rightArm);

    const leftLeg = createLimb(0.16, 0.75);
    leftLeg.position.set(-0.24, 0.75, 0);
    heroVisual.add(leftLeg);

    const rightLeg = createLimb(0.16, 0.75);
    rightLeg.position.set(0.24, 0.75, 0);
    heroVisual.add(rightLeg);

    // =========================================================
    // 7. 碰撞偵測與邊界限制（不穿過房子、不出 40x40 草地）
    // =========================================================
    const HERO_RADIUS = 0.45;

    function isBlocked(x, z) {
      const limit = TOWN_HALF - 0.8;
      if (x < -limit || x > limit || z < -limit || z > limit) {
        return true;
      }
      for (const c of colliders) {
        if (
          x + HERO_RADIUS > c.minX &&
          x - HERO_RADIUS < c.maxX &&
          z + HERO_RADIUS > c.minZ &&
          z - HERO_RADIUS < c.maxZ
        ) {
          return true;
        }
      }
      return false;
    }

    function moveHeroWithCollision(dx, dz) {
      let moved = false;
      const nextX = heroGroup.position.x + dx;
      if (!isBlocked(nextX, heroGroup.position.z)) {
        heroGroup.position.x = nextX;
        moved = true;
      }
      const nextZ = heroGroup.position.z + dz;
      if (!isBlocked(heroGroup.position.x, nextZ)) {
        heroGroup.position.z = nextZ;
        moved = true;
      }
      return moved;
    }

    // =========================================================
    // 8. 提示橫幅、門前偵測、進店與通關出店流程
    // =========================================================
    const statusBanner = document.getElementById("status-banner");
    const interactPrompt = document.getElementById("interact-prompt");
    const blackoutOverlay = document.getElementById("blackout-overlay");
    const activityModal = document.getElementById("activity-modal");
    const activityTitle = document.getElementById("activity-title");
    const activityFrame = document.getElementById("activity-frame");
    const closeActivityBtn = document.getElementById("close-activity-btn");

    let bannerTimer = null;
    function showBanner(msg, duration = 4500) {
      statusBanner.textContent = msg;
      statusBanner.classList.add("show");
      clearTimeout(bannerTimer);
      bannerTimer = setTimeout(() => {
        statusBanner.classList.remove("show");
      }, duration);
    }

    // 遊戲狀態機：free | entering | inside | exiting
    let gameState = "free";
    let activeDoor = null;
    let clickTarget = null;
    let celebrateTimer = 0;

    // 滑鼠點擊地面目標指示器
    const targetRing = new THREE.Mesh(
      new THREE.RingGeometry(0.25, 0.45, 24),
      new THREE.MeshBasicMaterial({ color: 0xffe066, side: THREE.DoubleSide })
    );
    targetRing.rotation.x = -Math.PI / 2;
    targetRing.position.y = 0.05;
    targetRing.visible = false;
    scene.add(targetRing);

    function findNearbyDoor() {
      let closest = null;
      let minDist = 2.0; // 門口 2 公尺內
      for (const d of doors) {
        const dist = Math.hypot(
          heroGroup.position.x - d.frontPos.x,
          heroGroup.position.z - d.frontPos.z
        );
        if (dist <= minDist) {
          minDist = dist;
          closest = d;
        }
      }
      return closest;
    }

    async function startEnterShop(door) {
      if (gameState !== "free") return;
      gameState = "entering";
      activeDoor = door;
      clickTarget = null;
      targetRing.visible = false;

      // 1. 門繞著門軸轉開
      door.targetAngle = -Math.PI * 0.55;
      await new Promise((r) => setTimeout(r, 420));

      // 2. 主角自動走進門裡並拉起黑幕
      const startPos = heroGroup.position.clone();
      const endPos = door.insidePos.clone();
      const walkDuration = 650;
      const t0 = performance.now();

      blackoutOverlay.classList.add("active");

      await new Promise((resolve) => {
        function step(now) {
          const t = Math.min(1, (now - t0) / walkDuration);
          heroGroup.position.lerpVectors(startPos, endPos, t);
          const dir = new THREE.Vector3().subVectors(endPos, startPos);
          if (dir.lengthSq() > 0.0001) {
            heroGroup.rotation.y = Math.atan2(dir.x, dir.z);
          }
          if (t < 1) {
            requestAnimationFrame(step);
          } else {
            resolve();
          }
        }
        requestAnimationFrame(step);
      });

      // 3. 載入對應頁面並確保取得鍵盤焦點
      gameState = "inside";
      if (door.id === "game-shop") {
        activityTitle.textContent = "GAME 電玩店 — p5.js 闖關測驗";
        activityFrame.src = "game/index.html";
      } else {
        activityTitle.textContent = "數學書店 — 簡單加減法挑戰";
        activityFrame.src = "math/index.html";
      }

      activityModal.classList.add("open");
      activityFrame.onload = () => {
        try {
          activityFrame.contentWindow.focus();
        } catch (_) {}
      };
      setTimeout(() => {
        try {
          activityFrame.contentWindow.focus();
        } catch (_) {}
      }, 120);
    }

    function closeActivityModal() {
      activityModal.classList.remove("open");
      activityFrame.src = "about:blank";
      blackoutOverlay.classList.remove("active");
    }

    closeActivityBtn.addEventListener("click", () => {
      if (gameState === "inside") {
        closeActivityModal();
        if (activeDoor) {
          activeDoor.targetAngle = 0;
          heroGroup.position.copy(activeDoor.frontPos);
        }
        gameState = "free";
      }
    });

    async function handleCleared(messageText) {
      if (gameState !== "inside" && !activityModal.classList.contains("open")) return;
      gameState = "exiting";
      closeActivityModal();

      const door = activeDoor || doors[0];
      door.targetAngle = -Math.PI * 0.55;

      // 主角從門裡往外跑
      heroGroup.position.copy(door.insidePos);
      const outPos = door.frontPos.clone();
      const outDir = new THREE.Vector3().subVectors(outPos, door.insidePos);
      if (outDir.lengthSq() > 0.0001) {
        heroGroup.rotation.y = Math.atan2(outDir.x, outDir.z);
      }

      const runStart = performance.now();
      const runMs = 600;
      await new Promise((resolve) => {
        function runStep(now) {
          const p = Math.min(1, (now - runStart) / runMs);
          heroGroup.position.lerpVectors(door.insidePos, outPos, p);
          if (p < 1) requestAnimationFrame(runStep);
          else resolve();
        }
        requestAnimationFrame(runStep);
      });

      // 跳一下、舉起雙手、上方顯示得分
      celebrateTimer = 1.4;
      showBanner(messageText, 5000);

      await new Promise((r) => setTimeout(r, 1100));

      // 門關上、恢復自由走動
      door.targetAngle = 0;
      gameState = "free";
    }

    // 監聽來自 p5.js 遊戲或數學書店的 postMessage
    window.addEventListener("message", (event) => {
      const data = event.data;
      if (!data || typeof data !== "object") return;

      if (data.type === "game-cleared") {
        const score = data.score ?? 0;
        handleCleared(`闖關完成！得分 ${score} / 3`);
      } else if (data.type === "math-cleared") {
        const score = data.score ?? 0;
        const total = data.total ?? 3;
        handleCleared(`數學挑戰完成！得分 ${score} / ${total}`);
      }
    });

    // =========================================================
    // 9. 鍵盤、滑鼠點擊與手機模式控制
    // =========================================================
    const keys = {
      up: false,
      down: false,
      left: false,
      right: false
    };

    window.addEventListener("keydown", (e) => {
      if (gameState === "inside") return;

      const k = e.key.toLowerCase();
      if (e.key === "ArrowUp" || k === "w") {
        keys.up = true;
        clickTarget = null;
        targetRing.visible = false;
      } else if (e.key === "ArrowDown" || k === "s") {
        keys.down = true;
        clickTarget = null;
        targetRing.visible = false;
      } else if (e.key === "ArrowLeft" || k === "a") {
        keys.left = true;
        clickTarget = null;
        targetRing.visible = false;
      } else if (e.key === "ArrowRight" || k === "d") {
        keys.right = true;
        clickTarget = null;
        targetRing.visible = false;
      } else if (k === "e" && gameState === "free") {
        const nearDoor = findNearbyDoor();
        if (nearDoor) {
          startEnterShop(nearDoor);
        }
      }
    });

    window.addEventListener("keyup", (e) => {
      const k = e.key.toLowerCase();
      if (e.key === "ArrowUp" || k === "w") keys.up = false;
      if (e.key === "ArrowDown" || k === "s") keys.down = false;
      if (e.key === "ArrowLeft" || k === "a") keys.left = false;
      if (e.key === "ArrowRight" || k === "d") keys.right = false;
    });

    // 滑鼠點擊地面行走（Raycaster）
    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();

    renderer.domElement.addEventListener("pointerdown", (e) => {
      if (gameState !== "free" || e.button !== 0) return;

      const rect = renderer.domElement.getBoundingClientRect();
      pointer.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
      pointer.y = -((e.clientY - rect.top) / rect.height) * 2 + 1;

      raycaster.setFromCamera(pointer, camera);
      const hits = raycaster.intersectObjects(groundGroup.children, true);
      if (hits.length > 0) {
        const pt = hits[0].point;
        if (!isBlocked(pt.x, pt.z)) {
          clickTarget = new THREE.Vector3(pt.x, 0, pt.z);
          targetRing.position.set(pt.x, 0.05, pt.z);
          targetRing.visible = true;
        }
      }
    });

    // 手機模式偵測（F12 切換裝置模擬或窄螢幕/觸控裝置時顯示按鈕）
    function syncMobileMode() {
      const isNarrow = window.innerWidth <= 900;
      const isTouch = "ontouchstart" in window || navigator.maxTouchPoints > 0;
      if (isNarrow || isTouch) {
        document.body.classList.add("mobile-mode");
      } else {
        document.body.classList.remove("mobile-mode");
      }
    }
    syncMobileMode();
    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
      syncMobileMode();
    });

    function bindHoldButton(id, keyName) {
      const btn = document.getElementById(id);
      const press = (ev) => {
        ev.preventDefault();
        keys[keyName] = true;
        clickTarget = null;
        targetRing.visible = false;
        btn.classList.add("pressed");
      };
      const release = (ev) => {
        ev.preventDefault();
        keys[keyName] = false;
        btn.classList.remove("pressed");
      };
      btn.addEventListener("pointerdown", press);
      btn.addEventListener("pointerup", release);
      btn.addEventListener("pointerleave", release);
      btn.addEventListener("pointercancel", release);
    }

    bindHoldButton("btn-up", "up");
    bindHoldButton("btn-down", "down");
    bindHoldButton("btn-left", "left");
    bindHoldButton("btn-right", "right");

    const btnActionE = document.getElementById("btn-action-e");
    btnActionE.addEventListener("pointerdown", (ev) => {
      ev.preventDefault();
      btnActionE.classList.add("pressed");
      if (gameState === "free") {
        const nearDoor = findNearbyDoor();
        if (nearDoor) {
          startEnterShop(nearDoor);
        } else {
          showBanner("請先走到電玩店或數學書店門口附近喔！", 2000);
        }
      }
    });
    btnActionE.addEventListener("pointerup", () => btnActionE.classList.remove("pressed"));
    btnActionE.addEventListener("pointerleave", () => btnActionE.classList.remove("pressed"));

    // =========================================================
    // 10. 主迴圈：移動、手腳擺動、門軸動畫、慶祝動作與相機跟隨
    // =========================================================
    const clock = new THREE.Clock();
    let walkPhase = 0;

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      let moveX = 0;
      let moveZ = 0;
      const moveSpeed = 6.2;

      if (gameState === "free") {
        if (keys.up) moveZ -= 1;
        if (keys.down) moveZ += 1;
        if (keys.left) moveX -= 1;
        if (keys.right) moveX += 1;

        if (moveX === 0 && moveZ === 0 && clickTarget) {
          const toTarget = new THREE.Vector3().subVectors(clickTarget, heroGroup.position);
          toTarget.y = 0;
          const dist = toTarget.length();
          if (dist < 0.25) {
            clickTarget = null;
            targetRing.visible = false;
          } else {
            toTarget.normalize();
            moveX = toTarget.x;
            moveZ = toTarget.z;
          }
        }
      }

      const inputLen = Math.hypot(moveX, moveZ);
      let isMoving = false;

      if (inputLen > 0) {
        const nx = moveX / inputLen;
        const nz = moveZ / inputLen;
        heroGroup.rotation.y = Math.atan2(nx, nz);
        isMoving = moveHeroWithCollision(nx * moveSpeed * dt, nz * moveSpeed * dt);
      }

      // 走路時手腳擺動；停下時歸位
      if (isMoving || gameState === "entering" || gameState === "exiting") {
        walkPhase += dt * 11;
        const swing = Math.sin(walkPhase) * 0.7;
        leftArm.rotation.x = swing;
        rightArm.rotation.x = -swing;
        leftLeg.rotation.x = -swing;
        rightLeg.rotation.x = swing;
      } else {
        leftArm.rotation.x *= 0.82;
        rightArm.rotation.x *= 0.82;
        leftLeg.rotation.x *= 0.82;
        rightLeg.rotation.x *= 0.82;
      }

      // 闖關/挑戰完成後的「跳一下＋舉起雙手」動畫
      if (celebrateTimer > 0) {
        celebrateTimer -= dt;
        const progress = 1 - Math.max(0, celebrateTimer / 1.4);
        const jumpArc = Math.sin(Math.min(1, progress * 2) * Math.PI);
        heroVisual.position.y = jumpArc * 0.9;
        // 雙手向上舉起
        leftArm.rotation.x = -Math.PI * 0.85;
        rightArm.rotation.x = -Math.PI * 0.85;
      } else {
        heroVisual.position.y *= 0.8;
      }

      // 更新每扇門的開關角度（繞門邊轉軸）
      for (const d of doors) {
        d.angle += (d.targetAngle - d.angle) * Math.min(1, dt * 8);
        d.pivot.rotation.y = d.angle;
      }

      // 門口 2 公尺內顯示「按 E 開門」提示
      if (gameState === "free") {
        const nearDoor = findNearbyDoor();
        if (nearDoor) {
          interactPrompt.style.display = "block";
          interactPrompt.textContent = `按 E 開門進入「${nearDoor.name}」`;
        } else {
          interactPrompt.style.display = "none";
        }
      } else {
        interactPrompt.style.display = "none";
      }

      // 相機平滑跟隨在主角後方
      const desiredCamPos = new THREE.Vector3(
        heroGroup.position.x,
        heroGroup.position.y + 6.5,
        heroGroup.position.z + 9.5
      );
      camera.position.lerp(desiredCamPos, Math.min(1, dt * 6));
      camera.lookAt(
        heroGroup.position.x,
        heroGroup.position.y + 1.3,
        heroGroup.position.z - 1.5
      );

      renderer.render(scene, camera);
    }

    animate();
  </script>
</body>
</html>
```
:::
:::info
**math/gemini-code-1797489427842.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>數學書店｜簡單加減法挑戰</title>
  <style>
    /* 版面與卡片樣式 */
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(135deg, #ffeef4, #e7f0ff);
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      color: #222;
    }

    .card {
      width: 92%;
      max-width: 440px;
      background: #fff;
      border-radius: 20px;
      padding: 28px 24px;
      box-shadow: 0 14px 36px rgba(0, 0, 0, 0.12);
      text-align: center;
    }

    h1 {
      margin: 0 0 8px;
      font-size: 24px;
      color: #c92a6d;
    }

    .progress {
      font-size: 14px;
      color: #666;
      margin-bottom: 18px;
    }

    .question-box {
      font-size: 38px;
      font-weight: 800;
      background: #fff5f8;
      border: 2px solid #ffc2d4;
      border-radius: 14px;
      padding: 18px;
      margin-bottom: 18px;
    }

    .options {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
      margin-bottom: 14px;
    }

    .opt-btn {
      padding: 14px;
      font-size: 22px;
      font-weight: 700;
      border: 2px solid #d0d7de;
      border-radius: 12px;
      background: #f8fafc;
      cursor: pointer;
      transition: transform 0.1s ease, background 0.15s ease;
    }

    .opt-btn:hover {
      background: #ffe3ec;
      border-color: #ff75a0;
      transform: translateY(-2px);
    }

    #feedback {
      min-height: 26px;
      font-size: 16px;
      font-weight: 700;
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>📘 數學書店加減法</h1>
    <div id="progress" class="progress">第 1 / 3 題｜目前得分：0</div>
    <div id="question-text" class="question-box">載入題目中...</div>
    <div id="options-box" class="options"></div>
    <div id="feedback"></div>
  </div>

  <script>
    // =========================================================
    // 1. 產生 3 題簡單加減法題目
    // =========================================================
    function randInt(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    function generateProblems(count = 3) {
      const list = [];
      for (let i = 0; i < count; i++) {
        const isAdd = Math.random() < 0.5;
        let a, b, answer, expr;

        if (isAdd) {
          a = randInt(1, 15);
          b = randInt(1, 14);
          answer = a + b;
          expr = `${a} + ${b} = ?`;
        } else {
          a = randInt(6, 20);
          b = randInt(1, a - 1);
          answer = a - b;
          expr = `${a} - ${b} = ?`;
        }

        const choiceSet = new Set([answer]);
        while (choiceSet.size < 4) {
          const offset = randInt(-4, 4);
          const candidate = Math.max(0, answer + offset);
          choiceSet.add(candidate);
        }

        const choices = Array.from(choiceSet).sort(() => Math.random() - 0.5);
        list.push({ expr, answer, choices });
      }
      return list;
    }

    // =========================================================
    // 2. 作答流程與通知主視窗回傳得分
    // =========================================================
    const problems = generateProblems(3);
    let currentIdx = 0;
    let score = 0;
    let locked = false;

    const progressEl = document.getElementById("progress");
    const questionEl = document.getElementById("question-text");
    const optionsEl = document.getElementById("options-box");
    const feedbackEl = document.getElementById("feedback");

    function renderQuestion() {
      locked = false;
      feedbackEl.textContent = "";
      const p = problems[currentIdx];
      progressEl.textContent = `第 ${currentIdx + 1} / ${problems.length} 題｜目前得分：${score}`;
      questionEl.textContent = p.expr;
      optionsEl.innerHTML = "";

      p.choices.forEach((val) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "opt-btn";
        btn.textContent = String(val);
        btn.addEventListener("click", () => handleAnswer(val));
        optionsEl.appendChild(btn);
      });
    }

    function handleAnswer(chosen) {
      if (locked) return;
      locked = true;

      const correct = problems[currentIdx].answer;
      if (chosen === correct) {
        score += 1;
        feedbackEl.style.color = "#198754";
        feedbackEl.textContent = "答對了！太棒囉！";
      } else {
        feedbackEl.style.color = "#dc3545";
        feedbackEl.textContent = `再接再厲，正確答案是 ${correct}`;
      }

      currentIdx += 1;
      setTimeout(() => {
        if (currentIdx < problems.length) {
          renderQuestion();
        } else {
          progressEl.textContent = `完成挑戰！最終得分：${score} / ${problems.length}`;
          questionEl.textContent = "準備回到 3D 小鎮...";
          optionsEl.innerHTML = "";
          window.parent.postMessage(
            { type: "math-cleared", score, total: problems.length },
            "*"
          );
        }
      }, 750);
    }

    // 讓 iframe 內也能按數字鍵 1~4 作答
    window.addEventListener("keydown", (e) => {
      const idx = ["1", "2", "3", "4"].indexOf(e.key);
      const btns = optionsEl.querySelectorAll("button");
      if (idx >= 0 && btns[idx]) {
        btns[idx].click();
      }
    });

    window.focus();
    renderQuestion();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 1 / 8 項（打包時間：2026/12/17 15:26:21）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
