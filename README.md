<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bug Hunt: Code Defense</title>
  <style>
    :root {
      --bg: #0b1020;
      --panel: #121a33;
      --panel-2: #182242;
      --text: #e6ecff;
      --muted: #8fa0cc;
      --accent: #38bdf8;
      --green: #22c55e;
      --red: #ef4444;
      --yellow: #eab308;
      --border: #25335c;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      background: radial-gradient(circle at top, #131d3b, var(--bg) 65%);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 16px;
    }

    .game-container {
      width: 100%;
      max-width: 760px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
      overflow: hidden;
    }

    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 14px 20px;
      background: var(--panel-2);
      border-bottom: 1px solid var(--border);
    }

    .title {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--accent);
    }

    .stats {
      display: flex;
      gap: 16px;
      font-size: 0.9rem;
    }

    .stat span { color: var(--muted); }
    .stat strong { color: var(--text); }

    .arena {
      position: relative;
      height: 360px;
      background:
        linear-gradient(to right, rgba(56, 189, 248, 0.04) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(56, 189, 248, 0.04) 1px, transparent 1px),
        #0d1428;
      background-size: 32px 32px;
      overflow: hidden;
      border-bottom: 1px solid var(--border);
    }

    .danger-line {
      position: absolute;
      bottom: 24px;
      left: 0;
      right: 0;
      border-top: 2px dashed rgba(239, 68, 68, 0.55);
      pointer-events: none;
    }

    .danger-label {
      position: absolute;
      right: 10px;
      bottom: 28px;
      font-size: 0.72rem;
      color: rgba(239, 68, 68, 0.85);
      pointer-events: none;
    }

    .bug {
      position: absolute;
      transform: translateX(-50%);
      background: #1d1629;
      border: 1.5px solid #f43f5e;
      color: #fecdd3;
      padding: 7px 12px;
      border-radius: 8px;
      font-size: 0.85rem;
      font-weight: 700;
      box-shadow: 0 6px 18px rgba(244, 63, 94, 0.25);
      white-space: nowrap;
      user-select: none;
    }

    .bug small {
      display: block;
      font-size: 0.68rem;
      font-weight: 400;
      color: #fda4af;
      margin-top: 2px;
    }

    .controls {
      padding: 16px 20px;
    }

    .hint {
      font-size: 0.82rem;
      color: var(--muted);
      margin-bottom: 12px;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }

    @media (min-width: 600px) {
      .buttons { grid-template-columns: repeat(4, 1fr); }
    }

    button.patch-btn {
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px 10px;
      font-family: inherit;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.08s ease, border-color 0.15s ease, background 0.15s ease;
    }

    button.patch-btn:hover {
      border-color: var(--accent);
      background: #1e2b52;
    }

    button.patch-btn:active {
      transform: scale(0.97);
    }

    .key-badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.15);
      color: var(--accent);
      border-radius: 5px;
      padding: 1px 6px;
      font-size: 0.75rem;
      margin-right: 6px;
    }

    .overlay {
      position: absolute;
      inset: 0;
      background: rgba(11, 16, 32, 0.88);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 24px;
      gap: 14px;
      z-index: 10;
    }

    .overlay h2 { font-size: 1.5rem; color: var(--accent); }
    .overlay p { max-width: 440px; color: var(--muted); font-size: 0.92rem; line-height: 1.5; }

    .primary-btn {
      background: var(--green);
      color: #052e16;
      border: none;
      border-radius: 10px;
      padding: 11px 22px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
    }

    .primary-btn:hover { filter: brightness(1.08); }

    .flash-good { box-shadow: inset 0 0 28px rgba(34, 197, 94, 0.28) !important; }
    .flash-bad  { box-shadow: inset 0 0 28px rgba(239, 68, 68, 0.35) !important; }
  </style>
</head>
<body>
  <div class="game-container">
    <header>
      <div class="title">&lt;/&gt; Bug Hunt: Code Defense</div>
      <div class="stats">
        <div class="stat"><span>Ball:</span> <strong id="score">0</strong></div>
        <div class="stat"><span>Combo:</span> <strong id="combo">x1</strong></div>
        <div class="stat"><span>Level:</span> <strong id="level">1</strong></div>
        <div class="stat"><span>Jon:</span> <strong id="lives">5</strong></div>
      </div>
    </header>

    <div class="arena" id="arena">
      <div class="danger-line"></div>
      <div class="danger-label">PRODUCTION CRASH LINE</div>

      <div class="overlay" id="overlay">
        <h2 id="overlayTitle">Bug Hunt: Code Defense</h2>
        <p id="overlayDesc">
          Pastga tushayotgan dasturlash bug‘lariga mos keluvchi <strong>Fix</strong>ni tanlang!
          Klaviatura (<strong>1–4</strong>) yoki tugmalar orqali o‘ynang. Eng pastdagi bug‘ birinchi nishonga olinadi.
        </p>
        <button class="primary-btn" id="startBtn">O‘yinni boshlash</button>
      </div>
    </div>

    <div class="controls">
      <div class="hint">
        Mos fixni bosing: <strong>1</strong> — Syntax Fix, <strong>2</strong> — Null Guard, <strong>3</strong> — Mutex Lock, <strong>4</strong> — GC Cleanup
      </div>
      <div class="buttons">
        <button class="patch-btn" data-fix="syntax"><span class="key-badge">1</span>Syntax Fix</button>
        <button class="patch-btn" data-fix="null"><span class="key-badge">2</span>Null Guard</button>
        <button class="patch-btn" data-fix="race"><span class="key-badge">3</span>Mutex Lock</button>
        <button class="patch-btn" data-fix="leak"><span class="key-badge">4</span>GC Cleanup</button>
      </div>
    </div>
  </div>

  <script>
    const BUG_TYPES = [
      { type: "syntax", name: "SyntaxError", tip: "missing ';'" },
      { type: "null",   name: "NullPointer", tip: "undefined obj" },
      { type: "race",   name: "RaceCondition", tip: "shared state" },
      { type: "leak",   name: "MemoryLeak", tip: "unclosed ref" }
    ];

    const arena = document.getElementById("arena");
    const overlay = document.getElementById("overlay");
    const overlayTitle = document.getElementById("overlayTitle");
    const overlayDesc = document.getElementById("overlayDesc");
    const startBtn = document.getElementById("startBtn");

    const scoreEl = document.getElementById("score");
    const comboEl = document.getElementById("combo");
    const levelEl = document.getElementById("level");
    const livesEl = document.getElementById("lives");

    let running = false;
    let score = 0;
    let combo = 0;
    let level = 1;
    let lives = 5;
    let bugs = [];
    let lastTime = 0;
    let spawnTimer = 0;
    let animId = null;

    function updateHud() {
      scoreEl.textContent = score;
      comboEl.textContent = `x${Math.max(1, Math.floor(combo / 3) + 1)}`;
      levelEl.textContent = level;
      livesEl.textContent = lives;
    }

    function flashArena(good) {
      arena.classList.remove("flash-good", "flash-bad");
      void arena.offsetWidth;
      arena.classList.add(good ? "flash-good" : "flash-bad");
    }

    function spawnBug() {
      const template = BUG_TYPES[Math.floor(Math.random() * BUG_TYPES.length)];
      const el = document.createElement("div");
      el.className = "bug";
      el.innerHTML = `${template.name}<small>${template.tip}</small>`;

      const padding = 75;
      const width = arena.clientWidth;
      const x = padding + Math.random() * Math.max(80, width - padding * 2);
      const y = -36;
      const speed = 42 + level * 11 + Math.random() * 18;

      el.style.left = `${x}px`;
      el.style.top = `${y}px`;
      arena.appendChild(el);

      bugs.push({ el, type: template.type, x, y, speed });
    }

    function applyFix(fixType) {
      if (!running || bugs.length === 0) return;

      // Eng pastga tushgan (eng xavfli) bug'ni topamiz
      bugs.sort((a, b) => b.y - a.y);
      const target = bugs[0];

      if (target.type === fixType) {
        target.el.remove();
        bugs.shift();
        combo += 1;
        const mult = Math.max(1, Math.floor(combo / 3) + 1);
        score += 10 * mult;
        level = Math.floor(score / 120) + 1;
        flashArena(true);
      } else {
        combo = 0;
        lives -= 1;
        flashArena(false);
        if (lives <= 0) {
          endGame();
          return;
        }
      }
      updateHud();
    }

    function loop(timestamp) {
      if (!running) return;
      if (!lastTime) lastTime = timestamp;
      const dt = (timestamp - lastTime) / 1000;
      lastTime = timestamp;

      const spawnInterval = Math.max(0.55, 1.75 - level * 0.12);
      spawnTimer += dt;
      if (spawnTimer >= spawnInterval) {
        spawnTimer = 0;
        spawnBug();
      }

      const crashY = arena.clientHeight - 58;
      for (let i = bugs.length - 1; i >= 0; i--) {
        const b = bugs[i];
        b.y += b.speed * dt;
        b.el.style.top = `${b.y}px`;

        if (b.y >= crashY) {
          b.el.remove();
          bugs.splice(i, 1);
          combo = 0;
          lives -= 1;
          flashArena(false);
          updateHud();
          if (lives <= 0) {
            endGame();
            return;
          }
        }
      }

      animId = requestAnimationFrame(loop);
    }

    function startGame() {
      bugs.forEach(b => b.el.remove());
      bugs = [];
      score = 0;
      combo = 0;
      level = 1;
      lives = 5;
      spawnTimer = 1.2; // Birinchi bug tezroq chiqishi uchun
      lastTime = 0;
      running = true;
      updateHud();
      overlay.style.display = "none";
      cancelAnimationFrame(animId);
      animId = requestAnimationFrame(loop);
    }

    function endGame() {
      running = false;
      cancelAnimationFrame(animId);
      overlayTitle.textContent = "Production Crash!";
      overlayDesc.innerHTML = `Siz <strong>${score}</strong> ball to‘pladingiz va <strong>Level ${level}</strong>ga yetdingiz. Yana bir bor sinab ko‘rasizmi?`;
      startBtn.textContent = "Qayta o‘ynash";
      overlay.style.display = "flex";
    }

    document.querySelectorAll(".patch-btn").forEach(btn => {
      btn.addEventListener("click", () => applyFix(btn.dataset.fix));
    });

    window.addEventListener("keydown", (e) => {
      if (!running) return;
      const map = { "1": "syntax", "2": "null", "3": "race", "4": "leak" };
      if (map[e.key]) applyFix(map[e.key]);
    });

    startBtn.addEventListener("click", startGame);
  </script>
</body>
</html>
