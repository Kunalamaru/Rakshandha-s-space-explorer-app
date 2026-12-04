/* =========================================================
   Cosmic Explorer — Rakshandha's 8th Birthday Gift Module
   Wishes from: Tanish, Komal Masi & Kunal Masa
   ========================================================= */
(function () {
  // Set to false after her birthday weekend to return the main URL to normal.
  // Even when false, ?gift=rakshandha will ALWAYS open her birthday edition!
  const ALWAYS_SHOW_BIRTHDAY = true;

  const CHILD_NAME = "Rakshandha";
  const CHILD_AGE = 8;
  const FROM_TEXT = "Tanish, Komal Masi & Kunal Masa";
  const SPOKEN_WISH =
    "Happy 8th Birthday, Rakshandha! Wishing you a magical universe full of twinkling stars, giggles, and exciting space adventures! Lots of love and cosmic hugs from Tanish, Komal Masi, and Kunal Masa!";

  const params = new URLSearchParams(window.location.search);
  const giftParam = (params.get("gift") || params.get("bday") || "").toLowerCase();
  const isBirthdayActive = ALWAYS_SHOW_BIRTHDAY || giftParam === "rakshandha";

  if (!isBirthdayActive) return;

  /* -------------------------------------------------------
     1. Pre-seed Explorer Name ("Rakshandha") & Lab Age (8)
        Runs BEFORE labs.js and app.js read localStorage!
     ------------------------------------------------------- */
  const APP_KEY = "cosmic_explorer_progress_v3";
  const LAB_KEY = "cosmic_explorer_labs_v1";
  const BDAY_BONUS_KEY = "rakshandha_bday8_bonus_v1";

  try {
    const rawApp = localStorage.getItem(APP_KEY);
    if (rawApp) {
      const parsed = JSON.parse(rawApp);
      if (!parsed.name || parsed.name === "Space Explorer" || giftParam === "rakshandha") {
        parsed.name = CHILD_NAME;
        localStorage.setItem(APP_KEY, JSON.stringify(parsed));
      }
    } else {
      localStorage.setItem(APP_KEY, JSON.stringify({ name: CHILD_NAME }));
    }

    const rawLab = localStorage.getItem(LAB_KEY);
    if (rawLab) {
      const pLab = JSON.parse(rawLab);
      if (giftParam === "rakshandha" || !pLab.age || pLab.age === 7) {
        pLab.age = CHILD_AGE;
        localStorage.setItem(LAB_KEY, JSON.stringify(pLab));
      }
    } else {
      localStorage.setItem(LAB_KEY, JSON.stringify({ age: CHILD_AGE, weightKg: 25, selectedWorld: "moon" }));
    }
  } catch (_) {}

  /* -------------------------------------------------------
     2. Self-Contained Birthday CSS (Zero edits to styles.css)
     ------------------------------------------------------- */
  function injectStyles() {
    if (document.getElementById("bday-gift-styles")) return;
    const style = document.createElement("style");
    style.id = "bday-gift-styles";
    style.textContent = `
      .bday-backdrop {
        position: fixed;
        inset: 0;
        z-index: 9999;
        background: rgba(5, 8, 28, 0.86);
        backdrop-filter: blur(8px);
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 14px;
        animation: bdayFadeIn 0.35s ease;
      }
      .bday-backdrop.hidden { display: none !important; }
      #bday-fireworks-canvas {
        position: fixed;
        inset: 0;
        width: 100%;
        height: 100%;
        pointer-events: none;
        z-index: 0;
      }
      .bday-card {
        position: relative;
        z-index: 2;
        width: 100%;
        max-width: 560px;
        max-height: 92vh;
        overflow-y: auto;
        background: linear-gradient(155deg, #1b1448 0%, #2a1863 52%, #111b48 100%);
        border: 3px solid #ffd54f;
        border-radius: 26px;
        padding: 22px 20px 20px;
        text-align: center;
        color: #ffffff;
        box-shadow: 0 24px 65px rgba(0, 0, 0, 0.65), 0 0 36px rgba(255, 196, 0, 0.32);
        animation: bdayPop 0.4s cubic-bezier(0.22, 1, 0.36, 1);
      }
      .bday-close {
        position: absolute;
        top: 12px;
        right: 12px;
        width: 34px;
        height: 34px;
        border-radius: 50%;
        border: 1.5px solid rgba(255,255,255,0.35);
        background: rgba(255,255,255,0.12);
        color: #fff;
        font-size: 1rem;
        cursor: pointer;
      }
      .bday-ribbon {
        display: inline-block;
        background: linear-gradient(135deg, #ff6b9d, #ffb800);
        color: #240b18;
        font-family: 'Fredoka', sans-serif;
        font-weight: 700;
        font-size: 0.84rem;
        letter-spacing: 0.5px;
        padding: 5px 14px;
        border-radius: 999px;
        margin-bottom: 8px;
      }
      .bday-title {
        font-family: 'Fredoka', sans-serif;
        font-size: clamp(1.55rem, 4.5vw, 2.05rem);
        line-height: 1.18;
        margin: 4px 0 8px;
        background: linear-gradient(90deg, #fff5b8, #ffd43b, #ff8fab, #7df9ff);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
      }
      .bday-msg {
        font-family: 'Nunito', sans-serif;
        font-size: 0.96rem;
        line-height: 1.5;
        color: #e6ecff;
        margin: 0 auto 12px;
        max-width: 470px;
      }
      .bday-from-box {
        background: rgba(255, 213, 79, 0.14);
        border: 1.5px solid rgba(255, 213, 79, 0.55);
        border-radius: 16px;
        padding: 10px 14px;
        margin: 0 auto 14px;
        max-width: 440px;
      }
      .bday-from-label {
        font-size: 0.78rem;
        color: #ffd54f;
        text-transform: uppercase;
        letter-spacing: 0.8px;
        font-weight: 800;
      }
      .bday-from-names {
        font-family: 'Fredoka', sans-serif;
        font-size: 1.18rem;
        color: #ffffff;
        margin-top: 2px;
      }

      /* Interactive 8-Candle Birthday Cake */
      .bday-cake-wrap {
        background: rgba(8, 12, 36, 0.52);
        border: 1.5px solid rgba(167, 139, 250, 0.4);
        border-radius: 20px;
        padding: 14px 10px 12px;
        margin-bottom: 14px;
      }
      .bday-cake-hint {
        font-family: 'Fredoka', sans-serif;
        font-size: 0.88rem;
        color: #ffe066;
        margin-bottom: 10px;
      }
      .bday-candles-row {
        display: flex;
        justify-content: center;
        align-items: flex-end;
        gap: 10px;
        height: 68px;
        margin-bottom: -4px;
        position: relative;
        z-index: 2;
      }
      .bday-candle {
        position: relative;
        width: 18px;
        height: 40px;
        border: none;
        border-radius: 5px 5px 2px 2px;
        cursor: pointer;
        padding: 0;
        background: repeating-linear-gradient(
          -45deg,
          var(--c1, #ff6b9d),
          var(--c1, #ff6b9d) 5px,
          #ffffff 5px,
          #ffffff 10px
        );
        box-shadow: 0 3px 8px rgba(0, 0, 0, 0.35);
        transition: transform 0.15s ease;
      }
      .bday-candle:hover { transform: scale(1.1); }
      .bday-flame {
        position: absolute;
        top: -22px;
        left: 50%;
        width: 13px;
        height: 20px;
        transform: translateX(-50%);
        border-radius: 50% 50% 50% 50% / 65% 65% 35% 35%;
        background: radial-gradient(circle at 50% 70%, #ffffff 10%, #ffe066 45%, #ff6b00 95%);
        box-shadow: 0 0 14px #ffb800, 0 0 24px rgba(255, 140, 0, 0.7);
        animation: bdayFlicker 0.38s infinite alternate;
      }
      .bday-candle.out .bday-flame {
        display: none;
      }
      .bday-candle.out::after {
        content: "💨";
        position: absolute;
        top: -22px;
        left: 50%;
        transform: translateX(-50%);
        font-size: 13px;
        opacity: 0.75;
      }
      .bday-cake-body {
        width: 248px;
        max-width: 90%;
        margin: 0 auto;
        border-radius: 14px 14px 18px 18px;
        overflow: hidden;
        box-shadow: 0 8px 20px rgba(0, 0, 0, 0.45);
      }
      .bday-cake-icing {
        height: 20px;
        background: linear-gradient(90deg, #ff8fab, #ffb3c6, #ffd6e0, #ff8fab);
        border-bottom: 4px dotted #fff5f8;
      }
      .bday-cake-sponge {
        height: 44px;
        background: linear-gradient(180deg, #7c3aed, #5b21b6);
        display: flex;
        align-items: center;
        justify-content: center;
        font-family: 'Fredoka', sans-serif;
        font-size: 0.98rem;
        color: #ffe066;
        letter-spacing: 0.6px;
      }
      .bday-actions {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 9px;
      }
      .bday-btn {
        border: none;
        border-radius: 999px;
        padding: 10px 18px;
        font-family: 'Fredoka', sans-serif;
        font-size: 0.95rem;
        cursor: pointer;
        transition: transform 0.14s ease, filter 0.15s ease;
      }
      .bday-btn:hover { transform: translateY(-2px); filter: brightness(1.06); }
      .bday-btn-song {
        background: linear-gradient(135deg, #ff6b9d, #ff8e53);
        color: #fff;
      }
      .bday-btn-blow {
        background: linear-gradient(135deg, #38bdf8, #6366f1);
        color: #fff;
      }
      .bday-btn-go {
        background: linear-gradient(135deg, #ffd43b, #ff9900);
        color: #1f1200;
        font-weight: 700;
        padding: 11px 22px;
      }
      .bday-nav-pill {
        background: linear-gradient(135deg, #ff6b9d, #ffb800) !important;
        color: #1f0a16 !important;
        border-color: #ffe28a !important;
        font-weight: 800 !important;
      }
      @keyframes bdayFlicker {
        0% { transform: translateX(-50%) scale(0.94) rotate(-3deg); }
        100% { transform: translateX(-50%) scale(1.07) rotate(3deg); }
      }
      @keyframes bdayFadeIn {
        from { opacity: 0; } to { opacity: 1; }
      }
      @keyframes bdayPop {
        from { opacity: 0; transform: scale(0.88) translateY(16px); }
        to { opacity: 1; transform: scale(1) translateY(0); }
      }
    `;
    document.head.appendChild(style);
  }

  /* -------------------------------------------------------
     3. Music-Box "Happy Birthday" Synthesizer (Web Audio)
     ------------------------------------------------------- */
  let songCtx = null;
  let songPlaying = false;
  let songTimers = [];

  function stopBirthdaySong() {
    songTimers.forEach((t) => clearTimeout(t));
    songTimers = [];
    songPlaying = false;
    if (songCtx) {
      try { songCtx.close(); } catch (_) {}
      songCtx = null;
    }
  }

  function playBirthdaySong(onComplete) {
    stopBirthdaySong();
    const AC = window.AudioContext || window.webkitAudioContext;
    if (!AC) {
      if (onComplete) onComplete();
      return;
    }
    songCtx = new AC();
    songPlaying = true;

    // Key of F major (sparkly cosmic music-box octave)
    const notes = [
      // Happy Birthday to you
      [523.25, 0.26], [523.25, 0.16], [587.33, 0.42], [523.25, 0.42], [698.46, 0.42], [659.25, 0.78],
      // Happy Birthday to you
      [523.25, 0.26], [523.25, 0.16], [587.33, 0.42], [523.25, 0.42], [783.99, 0.42], [698.46, 0.78],
      // Happy Birthday dear Rakshandha
      [523.25, 0.26], [523.25, 0.16], [1046.50, 0.42], [880.00, 0.42], [698.46, 0.42], [659.25, 0.42], [587.33, 0.78],
      // Happy Birthday to you!
      [932.33, 0.26], [932.33, 0.16], [880.00, 0.42], [698.46, 0.42], [783.99, 0.42], [698.46, 0.9]
    ];

    let offset = songCtx.currentTime + 0.08;
    notes.forEach(([freq, dur]) => {
      const osc = songCtx.createOscillator();
      const g = songCtx.createGain();
      osc.type = "triangle";
      osc.frequency.setValueAtTime(freq, offset);
      g.gain.setValueAtTime(0.001, offset);
      g.gain.linearRampToValueAtTime(0.16, offset + 0.025);
      g.gain.exponentialRampToValueAtTime(0.001, offset + dur * 0.94);
      osc.connect(g).connect(songCtx.destination);
      osc.start(offset);
      osc.stop(offset + dur);
      offset += dur;
    });

    const totalMs = Math.round((offset - songCtx.currentTime) * 1000) + 150;
    songTimers.push(
      setTimeout(() => {
        songPlaying = false;
        if (onComplete) onComplete();
      }, totalMs)
    );
  }

  /* -------------------------------------------------------
     4. Fireworks & Confetti Canvas Engine
     ------------------------------------------------------- */
  let fwAnimId = null;
  let particles = [];
  let fwCanvas = null;

  function burstFirework(x, y, count = 34) {
    const colors = ["#ffe066", "#ff6b9d", "#38bdf8", "#a78bfa", "#34d399", "#fb923c", "#ffffff"];
    for (let i = 0; i < count; i++) {
      const ang = (Math.PI * 2 * i) / count + Math.random() * 0.25;
      const spd = 70 + Math.random() * 190;
      particles.push({
        x,
        y,
        vx: Math.cos(ang) * spd,
        vy: Math.sin(ang) * spd - 35,
        r: 2.5 + Math.random() * 3.5,
        color: colors[i % colors.length],
        life: 1
      });
    }
  }

  function startFireworks(canvas) {
    fwCanvas = canvas;
    stopFireworks();
    const ctx = canvas.getContext("2d");

    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    resize();
    window.addEventListener("resize", resize);

    let last = performance.now();
    let timer = 0;
    burstFirework(canvas.width * 0.25, canvas.height * 0.25, 36);
    burstFirework(canvas.width * 0.75, canvas.height * 0.28, 36);

    function loop(ts) {
      const backdrop = document.getElementById("bday-modal-backdrop");
      if (!backdrop || backdrop.classList.contains("hidden")) {
        stopFireworks();
        return;
      }
      const dt = Math.min(0.05, (ts - last) / 1000 || 0.016);
      last = ts;
      timer += dt;

      if (timer > 0.85) {
        timer = 0;
        burstFirework(
          canvas.width * (0.12 + Math.random() * 0.76),
          canvas.height * (0.12 + Math.random() * 0.55),
          28
        );
      }

      ctx.clearRect(0, 0, canvas.width, canvas.height);
      for (const p of particles) {
        p.x += p.vx * dt;
        p.y += p.vy * dt;
        p.vy += 120 * dt;
        p.life -= dt * 0.72;
        if (p.life > 0) {
          ctx.globalAlpha = Math.max(0, p.life);
          ctx.fillStyle = p.color;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fill();
        }
      }
      ctx.globalAlpha = 1;
      particles = particles.filter((p) => p.life > 0);
      fwAnimId = requestAnimationFrame(loop);
    }

    fwAnimId = requestAnimationFrame(loop);
  }

  function stopFireworks() {
    if (fwAnimId) {
      cancelAnimationFrame(fwAnimId);
      fwAnimId = null;
    }
  }

  /* -------------------------------------------------------
     5. Build & Mount Birthday Celebration Overlay + Top Pill
     ------------------------------------------------------- */
  function buildBirthdayUI() {
    injectStyles();

    // Update page title for WhatsApp / browser tab
    document.title = `🎂 Happy 8th Birthday ${CHILD_NAME}! — Cosmic Explorer`;

    // Add a replay "🎂 Birthday" pill into the top bar
    const controls = document.querySelector(".controls-cluster");
    if (controls && !document.getElementById("btn-bday-replay")) {
      const pill = document.createElement("button");
      pill.id = "btn-bday-replay";
      pill.type = "button";
      pill.className = "icon-pill bday-nav-pill";
      pill.title = `Replay ${CHILD_NAME}'s 8th Birthday Card`;
      pill.innerHTML = `<span>🎂</span><span class="pill-label">8th B'day!</span>`;
      pill.addEventListener("click", () => openBirthdayModal(true));
      controls.prepend(pill);
    }

    // Create Birthday Modal Backdrop
    const backdrop = document.createElement("div");
    backdrop.id = "bday-modal-backdrop";
    backdrop.className = "bday-backdrop hidden";
    backdrop.setAttribute("role", "dialog");
    backdrop.setAttribute("aria-modal", "true");

    const candleColors = ["#ff6b9d", "#38bdf8", "#ffd43b", "#34d399", "#c084fc", "#fb923c", "#f472b6", "#22d3ee"];

    backdrop.innerHTML = `
      <canvas id="bday-fireworks-canvas" aria-hidden="true"></canvas>
      <div class="bday-card">
        <button type="button" id="bday-close-btn" class="bday-close" aria-label="Close">✕</button>
        <div class="bday-ribbon">✨ SPECIAL 8TH BIRTHDAY SPACE GIFT ✨</div>
        <h2 class="bday-title">🎉 Happy 8th Birthday,<br/>Captain ${CHILD_NAME}! 🚀</h2>
        <p class="bday-msg">
          Welcome to your very own animated <strong>Space Learning Library</strong>!
          May your 8th year shine brighter than a supernova and take you on amazing adventures across the universe!
        </p>

        <div class="bday-from-box">
          <div class="bday-from-label">💛 Birthday Wishes &amp; Hugs From</div>
          <div class="bday-from-names">${FROM_TEXT}</div>
        </div>

        <div class="bday-cake-wrap">
          <div id="bday-cake-hint" class="bday-cake-hint">🕯️ Tap all 8 candles to make a cosmic wish! (8 lit)</div>
          <div class="bday-candles-row" id="bday-candles-row">
            ${candleColors
              .map(
                (col, i) => `
              <button type="button" class="bday-candle" data-candle="${i}" style="--c1:${col}" aria-label="Candle ${i + 1}">
                <span class="bday-flame"></span>
              </button>
            `
              )
              .join("")}
          </div>
          <div class="bday-cake-body">
            <div class="bday-cake-icing"></div>
            <div class="bday-cake-sponge">🎂 ${CHILD_NAME} Turns 8! 🎂</div>
          </div>
        </div>

        <div class="bday-actions">
          <button type="button" id="bday-btn-song" class="bday-btn bday-btn-song">🎵 Play Birthday Song &amp; Wish</button>
          <button type="button" id="bday-btn-blow" class="bday-btn bday-btn-blow">💨 Blow Out All 8 Candles</button>
          <button type="button" id="bday-btn-start" class="bday-btn bday-btn-go">🚀 Open My Space Books!</button>
        </div>
      </div>
    `;

    document.body.appendChild(backdrop);

    const hintEl = backdrop.querySelector("#bday-cake-hint");
    const candles = Array.from(backdrop.querySelectorAll(".bday-candle"));
    let celebratedBlow = false;

    function checkAllBlown() {
      const lit = candles.filter((c) => !c.classList.contains("out")).length;
      if (lit === 0) {
        hintEl.textContent = `🌟 YAY!! Happy 8th Birthday, ${CHILD_NAME}! Make a big space wish!`;
        if (!celebratedBlow) {
          celebratedBlow = true;
          if (fwCanvas) {
            burstFirework(fwCanvas.width * 0.3, fwCanvas.height * 0.3, 45);
            burstFirework(fwCanvas.width * 0.7, fwCanvas.height * 0.3, 45);
            burstFirework(fwCanvas.width * 0.5, fwCanvas.height * 0.22, 50);
          }
          playBirthdaySong(() => {
            if (window.CosmicApp) window.CosmicApp.speak(SPOKEN_WISH);
          });
        }
      } else {
        hintEl.textContent = `🕯️ Tap the candles to blow them out! (${lit} left)`;
      }
    }

    candles.forEach((c) => {
      c.addEventListener("click", () => {
        if (c.classList.contains("out")) return;
        c.classList.add("out");
        if (window.CosmicApp) window.CosmicApp.sfx("sparkle");
        if (fwCanvas) {
          const rect = c.getBoundingClientRect();
          burstFirework(rect.left + rect.width / 2, rect.top, 18);
        }
        checkAllBlown();
      });
    });

    backdrop.querySelector("#bday-btn-blow").addEventListener("click", () => {
      candles.forEach((c) => c.classList.add("out"));
      if (window.CosmicApp) window.CosmicApp.sfx("fanfare");
      checkAllBlown();
    });

    backdrop.querySelector("#bday-btn-song").addEventListener("click", () => {
      if (fwCanvas) burstFirework(fwCanvas.width * 0.5, fwCanvas.height * 0.25, 42);
      playBirthdaySong(() => {
        if (window.CosmicApp) window.CosmicApp.speak(SPOKEN_WISH);
      });
    });

    function closeBirthday() {
      stopBirthdaySong();
      stopFireworks();
      backdrop.classList.add("hidden");

      // Award +8 Birthday Bonus Stars once
      try {
        if (!localStorage.getItem(BDAY_BONUS_KEY) && window.CosmicApp) {
          localStorage.setItem(BDAY_BONUS_KEY, "1");
          window.CosmicApp.addLabStars(8, `Happy 8th Birthday ${CHILD_NAME}! (+8 Stars)`);
        }
      } catch (_) {}

      // Cosmo greets Rakshandha warmly!
      if (window.CosmicMascot) {
        window.CosmicMascot.cheer(
          `Happy 8th Birthday, Captain ${CHILD_NAME}! Pick any Space Book to begin your adventure!`
        );
      }
      // Refresh library modal so her +8 bonus stars & name are immediately visible
      if (window.CosmicApp && typeof window.CosmicApp.openLibrary === "function") {
        window.CosmicApp.openLibrary();
      }
    }

    backdrop.querySelector("#bday-close-btn").addEventListener("click", closeBirthday);
    backdrop.querySelector("#bday-btn-start").addEventListener("click", closeBirthday);

    window._openRakshandhaBday = function (relight) {
      if (relight) {
        celebratedBlow = false;
        candles.forEach((c) => c.classList.remove("out"));
        hintEl.textContent = "🕯️ Tap all 8 candles to make a cosmic wish! (8 lit)";
      }
      if (window.CosmicApp && typeof window.CosmicApp.stopSpeech === "function") {
        window.CosmicApp.stopSpeech();
      }
      backdrop.classList.remove("hidden");
      startFireworks(backdrop.querySelector("#bday-fireworks-canvas"));
    };
  }

  function openBirthdayModal(relight = false) {
    if (typeof window._openRakshandhaBday === "function") {
      window._openRakshandhaBday(relight);
    }
  }

  document.addEventListener("DOMContentLoaded", () => {
    setTimeout(() => {
      buildBirthdayUI();
      openBirthdayModal(true);
    }, 220);
  });
})();