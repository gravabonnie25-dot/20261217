---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://gravabonnie25-dot.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://gravabonnie25-dot.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/gravabonnie25-dot/20261217
📝 **HackMD 筆記**：https://hackmd.io/@Hccyyuc/B1Mj0b-ZXg
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:29:44

:::success
```tex!
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，另外開一個書店，進入之後，可以有簡單的加減乘除數學題目
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】滑鼠按到哪，主角就會走到那裡，方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>3D 小鎮冒險：電玩店與書店</title>
  <style>
    /* 網頁全螢幕，禁止捲軸與手機長按選取文字 */
    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    html, body {
      margin: 0; padding: 0; width: 100%; height: 100%;
      overflow: hidden; background: #87ceeb;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }
    canvas { display: block; width: 100%; height: 100%; }

    /* 畫面黑幕轉場 */
    #fade-overlay {
      position: fixed; inset: 0; background: #000;
      opacity: 0; pointer-events: none; z-index: 30;
      transition: opacity 0.6s ease;
    }
    #fade-overlay.active { opacity: 1; pointer-events: auto; }

    /* 提示文字（電腦版：下方中央） */
    #hint-box {
      position: fixed; left: 50%; bottom: 28px; transform: translateX(-50%);
      background: rgba(20, 24, 38, 0.85); color: #fff;
      padding: 12px 24px; border-radius: 999px; font-size: 18px;
      letter-spacing: 1px; z-index: 20; display: none;
      border: 2px solid #ffd54f; box-shadow: 0 4px 16px rgba(0,0,0,0.35);
      white-space: nowrap;
    }

    /* 過關橫幅（畫面上方中央） */
    #banner {
      position: fixed; left: 50%; top: 24px; transform: translateX(-50%);
      background: linear-gradient(135deg, #ff7043, #ffca28);
      color: #222; font-weight: bold; font-size: 24px;
      padding: 14px 32px; border-radius: 16px; z-index: 25;
      display: none; box-shadow: 0 6px 24px rgba(0,0,0,0.35);
      border: 3px solid #fff; white-space: nowrap;
    }

    /* 電玩店 p5.js 遊戲全螢幕 iframe */
    #game-iframe {
      position: fixed; inset: 0; width: 100%; height: 100%;
      border: none; z-index: 40; display: none; background: #222;
    }

    /* 書店加減乘除測驗全螢幕介面 */
    #bookstore-ui {
      position: fixed; inset: 0; z-index: 40; display: none;
      background: linear-gradient(160deg, #3e2723 0%, #5d4037 50%, #4e342e 100%);
      color: #fff; flex-direction: column; align-items: center; justify-content: center;
      padding: 20px;
    }
    .book-card {
      background: #fff8e1; color: #3e2723; border-radius: 20px;
      padding: 28px 32px; width: 100%; max-width: 480px;
      box-shadow: 0 12px 36px rgba(0,0,0,0.45);
      text-align: center; border: 4px solid #d7ccc8;
    }
    .book-title { font-size: 22px; font-weight: bold; margin-bottom: 8px; color: #6d4c41; }
    .book-progress { font-size: 15px; color: #8d6e63; margin-bottom: 16px; }
    .book-question { font-size: 38px; font-weight: bold; margin: 16px 0 24px; color: #2e1c17; }
    .book-options {
      display: grid; grid-template-columns: 1fr 1fr; gap: 12px;
    }
    .book-btn {
      padding: 16px; font-size: 22px; font-weight: bold; border: none;
      border-radius: 12px; background: #ffe082; color: #3e2723;
      cursor: pointer; transition: transform 0.1s, background 0.15s;
    }
    .book-btn:hover, .book-btn:active { background: #ffca28; transform: scale(0.97); }
    .book-feedback { margin-top: 16px; font-size: 18px; font-weight: bold; min-height: 26px; }

    /* 手機觸控按鈕容器（預設隱藏，觸控裝置或小螢幕顯示） */
    #mobile-controls {
      position: fixed; inset: 0; pointer-events: none; z-index: 22; display: none;
    }
    .dpad {
      position: fixed; left: 20px; bottom: 20px;
      display: grid; grid-template-columns: 56px 56px 56px;
      grid-template-rows: 56px 56px 56px; gap: 6px;
      pointer-events: auto;
    }
    .dpad button, #btn-action {
      background: rgba(255, 255, 255, 0.72); border: 2px solid rgba(0,0,0,0.25);
      border-radius: 14px; font-size: 24px; font-weight: bold; color: #222;
      touch-action: none; display: flex; align-items: center; justify-content: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }
    .dpad button:active, #btn-action:active { background: rgba(255, 213, 79, 0.92); }
    #btn-up { grid-column: 2; grid-row: 1; }
    #btn-left { grid-column: 1; grid-row: 2; }
    #btn-down { grid-column: 2; grid-row: 3; }
    #btn-right { grid-column: 3; grid-row: 2; }

    /* 右下角圓形「E」按鈕 */
    #btn-action {
      position: fixed; right: 24px; bottom: 32px;
      width: 76px; height: 76px; border-radius: 50%;
      font-size: 28px; pointer-events: auto;
      background: rgba(255, 202, 40, 0.85); border-color: #fff;
    }

    /* 手機版面：提示文字改放畫面上方，顯示觸控按鈕 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls { display: block; }
      #hint-box { top: 20px; bottom: auto; font-size: 16px; padding: 10px 20px; }
      #banner { top: 72px; font-size: 20px; padding: 10px 22px; }
    }
  </style>
</head>
<body>
  <!-- 畫面轉場黑幕 -->
  <div id="fade-overlay"></div>

  <!-- 靠近門口的互動提示 -->
  <div id="hint-box">按 E 開門</div>

  <!-- 過關橫幅 -->
  <div id="banner"></div>

  <!-- 手機觸控控制（左下方向鍵、右下 E 按鈕） -->
  <div id="mobile-controls">
    <div class="dpad">
      <button id="btn-up" aria-label="前進">↑</button>
      <button id="btn-left" aria-label="左轉">←</button>
      <button id="btn-down" aria-label="後退">↓</button>
      <button id="btn-right" aria-label="右轉">→</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <!-- 電玩店 p5.js 遊戲 iframe -->
  <iframe id="game-iframe" src="about:blank" title="角色闖關測驗"></iframe>

  <!-- 書店加減乘除測驗介面 -->
  <div id="bookstore-ui">
    <div class="book-card">
      <div class="book-title">📚 小鎮書店・數學小測驗</div>
      <div class="book-progress" id="book-progress">第 1 / 3 題</div>
      <div class="book-question" id="book-question">1 + 1 = ?</div>
      <div class="book-options" id="book-options"></div>
      <div class="book-feedback" id="book-feedback"></div>
    </div>
  </div>

  <script type="module">
    // 載入專案本機的 Three.js 模組（離線與 GitHub Pages 皆可用）
    import * as THREE from './lib/three.module.js';

    // ===== 1. 基本場景、相機與渲染器設定 =====
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x8ecae6);
    scene.fog = new THREE.Fog(0x8ecae6, 35, 85);

    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 200);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    document.body.appendChild(renderer.domElement);

    // 燈光設定：環境光＋太陽方向光
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);
    const dirLight = new THREE.DirectionalLight(0xfff5e0, 0.9);
    dirLight.position.set(18, 28, 16);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 2048;
    dirLight.shadow.mapSize.height = 2048;
    dirLight.shadow.camera.near = 5;
    dirLight.shadow.camera.far = 80;
    const d = 28;
    dirLight.shadow.camera.left = -d;
    dirLight.shadow.camera.right = d;
    dirLight.shadow.camera.top = d;
    dirLight.shadow.camera.bottom = -d;
    scene.add(dirLight);

    // ===== 2. 小鎮邊界、地面與道路 =====
    const TOWN_HALF = 22; // 小鎮活動範圍 -22 ~ 22

    // 草地地面
    const groundGeo = new THREE.PlaneGeometry(TOWN_HALF * 2.4, TOWN_HALF * 2.4);
    const groundMat = new THREE.MeshStandardMaterial({ color: 0x7cb342 });
    const ground = new THREE.Mesh(groundGeo, groundMat);
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    // 主幹道（東西向）
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x4a4e57 });
    const mainRoad = new THREE.Mesh(new THREE.PlaneGeometry(TOWN_HALF * 2.2, 6), roadMat);
    mainRoad.rotation.x = -Math.PI / 2;
    mainRoad.position.set(0, 0.01, 2);
    mainRoad.receiveShadow = true;
    scene.add(mainRoad);

    // 道路中央白色虛線
    const lineMat = new THREE.MeshStandardMaterial({ color: 0xffffff });
    for (let x = -20; x <= 20; x += 4) {
      const dash = new THREE.Mesh(new THREE.PlaneGeometry(2, 0.2), lineMat);
      dash.rotation.x = -Math.PI / 2;
      dash.position.set(x, 0.02, 2);
      scene.add(dash);
    }

    // 小鎮外圍矮圍籬（提示不可走出小鎮）
    const fenceMat = new THREE.MeshStandardMaterial({ color: 0xd7ccc8 });
    function addFence(x, z, w, dLen) {
      const f = new THREE.Mesh(new THREE.BoxGeometry(w, 0.9, dLen), fenceMat);
      f.position.set(x, 0.45, z);
      f.castShadow = true;
      f.receiveShadow = true;
      scene.add(f);
    }
    addFence(0, -TOWN_HALF - 0.5, TOWN_HALF * 2 + 1, 0.5);
    addFence(0, TOWN_HALF + 0.5, TOWN_HALF * 2 + 1, 0.5);
    addFence(-TOWN_HALF - 0.5, 0, 0.5, TOWN_HALF * 2 + 1);
    addFence(TOWN_HALF + 0.5, 0, 0.5, TOWN_HALF * 2 + 1);

    // ===== 3. 文字招牌貼圖產生器 =====
    function makeSignTexture(bgColor, borderColor, textColor, title, sub) {
      const c = document.createElement('canvas');
      c.width = 512; c.height = 160;
      const ctx = c.getContext('2d');
      ctx.fillStyle = bgColor;
      ctx.fillRect(0, 0, c.width, c.height);
      ctx.strokeStyle = borderColor;
      ctx.lineWidth = 12;
      ctx.strokeRect(8, 8, c.width - 16, c.height - 16);
      ctx.fillStyle = textColor;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.font = 'bold 64px "Microsoft JhengHei", sans-serif';
      ctx.fillText(title, c.width / 2, sub ? 66 : 82);
      if (sub) {
        ctx.font = 'bold 30px "Microsoft JhengHei", sans-serif';
        ctx.fillText(sub, c.width / 2, 124);
      }
      return new THREE.CanvasTexture(c);
    }

    // ===== 4. 建築物、碰撞盒與可互動的門 =====
    const colliders = []; // 房子碰撞盒清單（不可穿過）
    const doors = [];     // 可開關的門（電玩店、書店）

    function createHouse({ x, z, w, h, dLen, wallColor, roofColor, hasDoor = false, doorId = null, signTex = null, doorColor = 0x5d4037 }) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 牆體
      const wall = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, dLen),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      wall.position.y = h / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      group.add(wall);

      // 屋頂（斜屋頂/裝飾邊）
      const roof = new THREE.Mesh(
        new THREE.BoxGeometry(w + 0.6, 0.8, dLen + 0.6),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = h + 0.4;
      roof.castShadow = true;
      group.add(roof);

      // 窗戶裝飾
      const winMat = new THREE.MeshStandardMaterial({ color: 0xbbdefb, emissive: 0x1565c0, emissiveIntensity: 0.25 });
      const winOffsets = hasDoor ? [-w * 0.3, w * 0.3] : [-w * 0.26, w * 0.26];
      winOffsets.forEach(ox => {
        const win = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.1, 0.12), winMat);
        win.position.set(ox, h * 0.55, dLen / 2 + 0.05);
        group.add(win);
      });

      // 招牌
      if (signTex) {
        const sign = new THREE.Mesh(
          new THREE.BoxGeometry(w * 0.82, 1.45, 0.25),
          new THREE.MeshStandardMaterial({ map: signTex, emissive: 0xffffff, emissiveMap: signTex, emissiveIntensity: 0.25 })
        );
        sign.position.set(0, h + 1.55, dLen / 2 + 0.1);
        group.add(sign);
      }

      // 門（以門的左邊為轉軸，才能真正「繞著門邊轉開」）
      if (hasDoor) {
        const doorW = 1.6, doorH = 2.6;
        // 門框後方暗色門洞
        const doorway = new THREE.Mesh(
          new THREE.PlaneGeometry(doorW, doorH),
          new THREE.MeshBasicMaterial({ color: 0x111111 })
        );
        doorway.position.set(0, doorH / 2, dLen / 2 + 0.02);
        group.add(doorway);

        // 門樞紐（位於門洞左緣）
        const pivot = new THREE.Group();
        pivot.position.set(-doorW / 2, 0, dLen / 2 + 0.08);
        const doorMesh = new THREE.Mesh(
          new THREE.BoxGeometry(doorW, doorH, 0.14),
          new THREE.MeshStandardMaterial({ color: doorColor })
        );
        doorMesh.position.set(doorW / 2, doorH / 2, 0);
        doorMesh.castShadow = true;
        pivot.add(doorMesh);
        // 門把
        const knob = new THREE.Mesh(
          new THREE.SphereGeometry(0.1, 12, 12),
          new THREE.MeshStandardMaterial({ color: 0xffd54f, metalness: 0.6, roughness: 0.3 })
        );
        knob.position.set(doorW - 0.25, doorH * 0.48, 0.12);
        pivot.add(knob);
        group.add(pivot);

        // 記錄門的世界座標與狀態
        doors.push({
          id: doorId,
          pivot,
          worldPos: new THREE.Vector3(x, 0, z + dLen / 2), // 門前位置
          insidePos: new THREE.Vector3(x, 0, z + dLen / 2 - 1.4), // 走進門內位置
          outsidePos: new THREE.Vector3(x, 0, z + dLen / 2 + 2.4), // 跑出門外位置
          angle: 0,
          targetAngle: 0
        });
      }

      scene.add(group);
      // 記錄軸對齊碰撞盒
      colliders.push({
        minX: x - w / 2 - 0.55,
        maxX: x + w / 2 + 0.55,
        minZ: z - dLen / 2 - 0.55,
        maxZ: z + dLen / 2 + 0.55
      });
    }

    // 第 1 棟：電玩店（明顯霓虹感招牌）
    createHouse({
      x: -7, z: -6.5, w: 6.5, h: 4.6, dLen: 5.2,
      wallColor: 0x3949ab, roofColor: 0x1a237e,
      hasDoor: true, doorId: 'arcade', doorColor: 0x00e5ff,
      signTex: makeSignTexture('#1a103d', '#00e5ff', '#ffea00', '🎮 電玩店', 'ARCADE GAME')
    });

    // 第 2 棟：書店（溫馨木質色調）
    createHouse({
      x: 7, z: -6.5, w: 6.5, h: 4.5, dLen: 5.2,
      wallColor: 0x8d6e63, roofColor: 0x4e342e,
      hasDoor: true, doorId: 'bookstore', doorColor: 0xffe082,
      signTex: makeSignTexture('#4e342e', '#ffe082', '#fff8e1', '📚 小鎮書店', 'MATH QUIZ')
    });

    // 第 3 棟：民宅（馬路對面）
    createHouse({
      x: -7, z: 11.5, w: 6, h: 4.2, dLen: 4.8,
      wallColor: 0xffcc80, roofColor: 0xd84315
    });

    // 第 4 棟：咖啡小屋（馬路對面）
    createHouse({
      x: 7, z: 11.5, w: 5.5, h: 3.9, dLen: 4.5,
      wallColor: 0xf8bbd0, roofColor: 0xad1457,
      signTex: makeSignTexture('#880e4f', '#f8bbd0', '#ffffff', '☕ 轉角小屋', 'WELCOME')
    });

    // 種一些樹裝飾小鎮
    const trunkMat = new THREE.MeshStandardMaterial({ color: 0x6d4c41 });
    const leafMat = new THREE.MeshStandardMaterial({ color: 0x2e7d32 });
    const treePositions = [
      [-15, -6], [-15, 2], [-15, 11], [15, -6], [15, 11],
      [0, -10], [0, 12], [-12, -14], [12, -14], [0, -16]
    ];
    treePositions.forEach(([tx, tz]) => {
      const tree = new THREE.Group();
      tree.position.set(tx, 0, tz);
      const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.42, 2.2, 8), trunkMat);
      trunk.position.y = 1.1;
      trunk.castShadow = true;
      tree.add(trunk);
      const leaves = new THREE.Mesh(new THREE.ConeGeometry(1.7, 3.6, 8), leafMat);
      leaves.position.y = 3.5;
      leaves.castShadow = true;
      tree.add(leaves);
      scene.add(tree);
    });

    // ===== 5. 主角模型（含可擺動的手腳） =====
    const hero = new THREE.Group();
    hero.position.set(0, 0, 2); // 出生在馬路中央
    hero.rotation.y = Math.PI;  // 預設面向房子（-Z）

    const skinMat = new THREE.MeshStandardMaterial({ color: 0xffdcb8 });
    const shirtMat = new THREE.MeshStandardMaterial({ color: 0x1e88e5 });
    const pantsMat = new THREE.MeshStandardMaterial({ color: 0x263238 });
    const hatMat = new THREE.MeshStandardMaterial({ color: 0xe53935 });

    // 身體
    const body = new THREE.Mesh(new THREE.BoxGeometry(0.75, 0.95, 0.45), shirtMat);
    body.position.y = 1.25;
    body.castShadow = true;
    hero.add(body);

    // 頭與帽子
    const head = new THREE.Mesh(new THREE.BoxGeometry(0.62, 0.62, 0.62), skinMat);
    head.position.y = 2.05;
    head.castShadow = true;
    hero.add(head);
    const hat = new THREE.Mesh(new THREE.BoxGeometry(0.68, 0.24, 0.72), hatMat);
    hat.position.set(0, 2.42, 0.04);
    hero.add(hat);

    // 左手、右手（樞紐放在肩膀位置）
    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.5, 1.65, 0);
    const leftArm = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.75, 0.24), skinMat);
    leftArm.position.y = -0.32;
    leftArmPivot.add(leftArm);
    hero.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.5, 1.65, 0);
    const rightArm = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.75, 0.24), skinMat);
    rightArm.position.y = -0.32;
    rightArmPivot.add(rightArm);
    hero.add(rightArmPivot);

    // 左腳、右腳（樞紐放在髖部位置）
    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.2, 0.8, 0);
    const leftLeg = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.8, 0.28), pantsMat);
    leftLeg.position.y = -0.4;
    leftLegPivot.add(leftLeg);
    hero.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.2, 0.8, 0);
    const rightLeg = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.8, 0.28), pantsMat);
    rightLeg.position.y = -0.4;
    rightLegPivot.add(rightLeg);
    hero.add(rightLegPivot);

    scene.add(hero);

    // ===== 6. 控制狀態與 DOM 參考 =====
    const keys = { up: false, down: false, left: false, right: false };
    let moveTarget = null;     // 滑鼠點擊地面的移動目標
    let mode = 'walk';         // 'walk' | 'entering' | 'ingame' | 'exiting'
    let activeDoor = null;     // 目前正在進出的門
    let nearbyDoor = null;     // 主角靠近 2 公尺內的門
    let walkTime = 0;          // 走路擺動計時
    let exitTimer = 0;         // 走出門並跳躍歡呼的計時

    const hintBox = document.getElementById('hint-box');
    const banner = document.getElementById('banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameIframe = document.getElementById('game-iframe');
    const bookstoreUI = document.getElementById('bookstore-ui');

    // 鍵盤事件：方向鍵、WASD 與 E 鍵開門
    window.addEventListener('keydown', (e) => {
      if (mode !== 'walk') return;
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') { keys.up = true; moveTarget = null; }
      if (k === 'arrowdown' || k === 's') { keys.down = true; moveTarget = null; }
      if (k === 'arrowleft' || k === 'a') { keys.left = true; moveTarget = null; }
      if (k === 'arrowright' || k === 'd') { keys.right = true; moveTarget = null; }
      if (k === 'e' && nearbyDoor) tryOpenDoor(nearbyDoor);
    });
    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.up = false;
      if (k === 'arrowdown' || k === 's') keys.down = false;
      if (k === 'arrowleft' || k === 'a') keys.left = false;
      if (k === 'arrowright' || k === 'd') keys.right = false;
    });

    // 滑鼠點擊地面：主角自動走到點擊的位置
    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    renderer.domElement.addEventListener('pointerdown', (e) => {
      if (mode !== 'walk') return;
      pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
      pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);
      const hits = raycaster.intersectObject(ground);
      if (hits.length > 0) {
        const p = hits[0].point;
        moveTarget = new THREE.Vector3(
          Math.max(-TOWN_HALF, Math.min(TOWN_HALF, p.x)),
          0,
          Math.max(-TOWN_HALF, Math.min(TOWN_HALF, p.z))
        );
      }
    });

    // 手機觸控按鈕綁定
    function bindHoldButton(id, keyName) {
      const btn = document.getElementById(id);
      const down = (e) => { e.preventDefault(); keys[keyName] = true; moveTarget = null; };
      const up = (e) => { e.preventDefault(); keys[keyName] = false; };
      btn.addEventListener('touchstart', down, { passive: false });
      btn.addEventListener('touchend', up, { passive: false });
      btn.addEventListener('mousedown', down);
      btn.addEventListener('mouseup', up);
      btn.addEventListener('mouseleave', up);
    }
    bindHoldButton('btn-up', 'up');
    bindHoldButton('btn-down', 'down');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');
    document.getElementById('btn-action').addEventListener('click', () => {
      if (mode === 'walk' && nearbyDoor) tryOpenDoor(nearbyDoor);
    });

    // ===== 7. 碰撞檢查：不能穿過房子、也不能走出小鎮 =====
    function canStandAt(x, z) {
      if (x < -TOWN_HALF || x > TOWN_HALF || z < -TOWN_HALF || z > TOWN_HALF) return false;
      for (const c of colliders) {
        if (x > c.minX && x < c.maxX && z > c.minZ && z < c.maxZ) return false;
      }
      return true;
    }

    // ===== 8. 開門、進入遊戲與回到小鎮 =====
    function tryOpenDoor(door) {
      mode = 'entering';
      activeDoor = door;
      moveTarget = null;
      hintBox.style.display = 'none';
      door.targetAngle = -Math.PI * 0.58; // 門繞著門邊向外轉開
      setTimeout(() => {
        fadeOverlay.classList.add('active'); // 畫面變黑
      }, 450);
      setTimeout(() => {
        mode = 'ingame';
        if (door.id === 'arcade') {
          // 載入電玩店 p5.js 遊戲並讓 iframe 取得鍵盤焦點
          gameIframe.style.display = 'block';
          gameIframe.src = 'game/index.html?' + Date.now();
          gameIframe.onload = () => {
            gameIframe.focus();
            if (gameIframe.contentWindow) gameIframe.contentWindow.focus();
          };
        } else if (door.id === 'bookstore') {
          startBookstoreQuiz();
        }
        fadeOverlay.classList.remove('active');
      }, 1150);
    }

    // 過關後回到小鎮：主角從門裡跑出來、跳一下舉起雙手、顯示橫幅
    function returnFromGame(score, label = '闖關完成！') {
      gameIframe.style.display = 'none';
      gameIframe.src = 'about:blank';
      bookstoreUI.style.display = 'none';

      // 主角重置在門內準備跑出來
      hero.position.copy(activeDoor.insidePos);
      hero.rotation.y = 0; // 面向馬路（+Z）
      mode = 'exiting';
      exitTimer = 0;

      // 顯示過關橫幅
      banner.textContent = `${label} 得分 ${score} / 3`;
      banner.style.display = 'block';
      setTimeout(() => { banner.style.display = 'none'; }, 4000);
    }

    // 監聽電玩店 p5.js 遊戲傳回的 postMessage
    window.addEventListener('message', (e) => {
      if (e.data && e.data.type === 'game-cleared') {
        returnFromGame(e.data.score ?? 0, '闖關完成！');
      }
    });

    // ===== 9. 書店加減乘除數學小測驗 =====
    let bookStep = 0;
    let bookScore = 0;
    let bookCurrentAns = 0;

    function startBookstoreQuiz() {
      bookStep = 0;
      bookScore = 0;
      bookstoreUI.style.display = 'flex';
      nextBookQuestion();
    }

    function nextBookQuestion() {
      const progressEl = document.getElementById('book-progress');
      const questionEl = document.getElementById('book-question');
      const optionsEl = document.getElementById('book-options');
      const feedbackEl = document.getElementById('book-feedback');
      feedbackEl.textContent = '';

      // 隨機產生一題加減乘除
      const ops = ['+', '-', '×', '÷'];
      const op = ops[Math.floor(Math.random() * ops.length)];
      let a = 0, b = 0, ans = 0;
      if (op === '+') { a = Math.floor(Math.random() * 20) + 1; b = Math.floor(Math.random() * 20) + 1; ans = a + b; }
      if (op === '-') { a = Math.floor(Math.random() * 20) + 10; b = Math.floor(Math.random() * 10) + 1; ans = a - b; }
      if (op === '×') { a = Math.floor(Math.random() * 9) + 2; b = Math.floor(Math.random() * 9) + 2; ans = a * b; }
      if (op === '÷') { b = Math.floor(Math.random() * 8) + 2; ans = Math.floor(Math.random() * 9) + 2; a = b * ans; }

      bookCurrentAns = ans;
      progressEl.textContent = `第 ${bookStep + 1} / 3 題（目前得分：${bookScore}）`;
      questionEl.textContent = `${a} ${op} ${b} = ?`;

      // 產生 4 個不重複選項
      const opts = new Set([ans]);
      while (opts.size < 4) {
        const delta = (Math.floor(Math.random() * 5) + 1) * (Math.random() > 0.5 ? 1 : -1);
        const candidate = ans + delta;
        if (candidate >= 0) opts.add(candidate);
      }
      const shuffled = Array.from(opts).sort(() => Math.random() - 0.5);

      optionsEl.innerHTML = '';
      shuffled.forEach(val => {
        const btn = document.createElement('button');
        btn.className = 'book-btn';
        btn.textContent = val;
        btn.onclick = () => {
          Array.from(optionsEl.children).forEach(b => b.disabled = true);
          if (val === bookCurrentAns) {
            bookScore++;
            feedbackEl.textContent = '✅ 答對了！';
            feedbackEl.style.color = '#2e7d32';
          } else {
            feedbackEl.textContent = `❌ 正確答案是 ${bookCurrentAns}`;
            feedbackEl.style.color = '#c62828';
          }
          setTimeout(() => {
            bookStep++;
            if (bookStep < 3) nextBookQuestion();
            else returnFromGame(bookScore, '書店闖關完成！');
          }, 900);
        };
        optionsEl.appendChild(btn);
      });
    }

    // ===== 10. 主動畫迴圈 =====
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 門的旋轉動畫
      for (const door of doors) {
        door.angle += (door.targetAngle - door.angle) * Math.min(1, dt * 6);
        door.pivot.rotation.y = door.angle;
      }

      let isMoving = false;

      if (mode === 'walk') {
        const moveSpeed = 6.2;
        const turnSpeed = 2.6;

        // 鍵盤/手機按鈕控制轉彎與前進後退
        if (keys.left) hero.rotation.y += turnSpeed * dt;
        if (keys.right) hero.rotation.y -= turnSpeed * dt;

        let forward = 0;
        if (keys.up) forward += 1;
        if (keys.down) forward -= 1;

        if (forward !== 0) {
          const nextX = hero.position.x + Math.sin(hero.rotation.y) * forward * moveSpeed * dt;
          const nextZ = hero.position.z + Math.cos(hero.rotation.y) * forward * moveSpeed * dt;
          if (canStandAt(nextX, nextZ)) {
            hero.position.x = nextX;
            hero.position.z = nextZ;
            isMoving = true;
          }
        } else if (moveTarget) {
          // 滑鼠點擊自動走到目標點
          const dx = moveTarget.x - hero.position.x;
          const dz = moveTarget.z - hero.position.z;
          const dist = Math.hypot(dx, dz);
          if (dist < 0.25) {
            moveTarget = null;
          } else {
            hero.rotation.y = Math.atan2(dx, dz);
            const nextX = hero.position.x + (dx / dist) * moveSpeed * dt;
            const nextZ = hero.position.z + (dz / dist) * moveSpeed * dt;
            if (canStandAt(nextX, nextZ)) {
              hero.position.x = nextX;
              hero.position.z = nextZ;
              isMoving = true;
            } else {
              moveTarget = null; // 碰到房子停住
            }
          }
        }

        // 偵測是否靠近電玩店或書店門口（2 公尺內）
        nearbyDoor = null;
        for (const door of doors) {
          if (hero.position.distanceTo(door.worldPos) <= 2.3) {
            nearbyDoor = door;
            break;
          }
        }
        if (nearbyDoor) {
          hintBox.textContent = nearbyDoor.id === 'arcade' ? '按 E 開門（進入電玩店）' : '按 E 開門（進入書店）';
          hintBox.style.display = 'block';
        } else {
          hintBox.style.display = 'none';
        }

      } else if (mode === 'entering' && activeDoor) {
        // 自動走進門裡
        hero.position.lerp(activeDoor.insidePos, Math.min(1, dt * 3));
        isMoving = true;

      } else if (mode === 'exiting' && activeDoor) {
        // 過關後從門裡往外跑，最後跳一下並舉起雙手
        exitTimer += dt;
        if (exitTimer < 0.7) {
          hero.position.lerp(activeDoor.outsidePos, Math.min(1, dt * 5));
          isMoving = true;
        } else if (exitTimer < 1.5) {
          const jumpProgress = (exitTimer - 0.7) / 0.8;
          hero.position.y = Math.sin(jumpProgress * Math.PI) * 1.3;
          leftArmPivot.rotation.x = -Math.PI * 0.85;
          rightArmPivot.rotation.x = -Math.PI * 0.85;
        } else {
          hero.position.y = 0;
          activeDoor.targetAngle = 0; // 關門
          mode = 'walk';
          activeDoor = null;
        }
      }

      // 主角手腳擺動動畫（走路時擺動，停止時歸位）
      if (isMoving && mode !== 'exiting') {
        walkTime += dt * 10;
        const swing = Math.sin(walkTime) * 0.65;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else if (mode === 'walk') {
        leftArmPivot.rotation.x *= 0.85;
        rightArmPivot.rotation.x *= 0.85;
        leftLegPivot.rotation.x *= 0.85;
        rightLegPivot.rotation.x *= 0.85;
      }

      // 相機在主角後上方平滑跟隨
      const camOffset = new THREE.Vector3(0, 5.8, -9.5).applyAxisAngle(new THREE.Vector3(0, 1, 0), hero.rotation.y);
      const desiredCamPos = hero.position.clone().add(camOffset);
      camera.position.lerp(desiredCamPos, Math.min(1, dt * 6));
      camera.lookAt(hero.position.x, hero.position.y + 1.5, hero.position.z);

      renderer.render(scene, camera);
    }

    animate();

    // 視窗縮放時自動調整比例
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 15:26:18）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
