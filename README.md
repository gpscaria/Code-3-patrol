# Code-3-patrol
Police simulator game
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>CODE 3: PATROL — Tactical Police Sandbox</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    html, body {
      margin: 0; padding: 0;
      width: 100vw; height: 100vh;
      overflow: hidden;
      background: #0b1019;
      font-family: 'Inter', sans-serif;
      color: #f1f5f9;
    }
    canvas#gameCanvas {
      display: block;
      width: 100vw;
      height: 100vh;
      cursor: crosshair;
    }
    .font-mono-tech { font-family: 'JetBrains Mono', monospace; }
    .glass-panel {
      background: rgba(11, 16, 28, 0.78);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border: 1px solid rgba(148, 163, 184, 0.22);
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
    }
    @keyframes pulseRedBlue {
      0%, 100% { border-color: rgba(239, 68, 68, 0.85); box-shadow: 0 0 18px rgba(239, 68, 68, 0.35); }
      50% { border-color: rgba(59, 130, 246, 0.85); box-shadow: 0 0 18px rgba(59, 130, 246, 0.35); }
    }
    .dispatch-active {
      animation: pulseRedBlue 1.1s infinite ease-in-out;
    }
    .key-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 2px 7px;
      font-size: 11px;
      font-weight: 700;
      font-family: 'JetBrains Mono', monospace;
      background: rgba(30, 41, 59, 0.9);
      border: 1px solid rgba(148, 163, 184, 0.35);
      border-bottom: 2px solid rgba(100, 116, 139, 0.6);
      border-radius: 6px;
      color: #e2e8f0;
    }
    .scanlines {
      pointer-events: none;
      position: fixed;
      inset: 0;
      background: repeating-linear-gradient(
        0deg,
        rgba(0, 0, 0, 0.04) 0px,
        rgba(0, 0, 0, 0.04) 1px,
        transparent 1px,
        transparent 3px
      );
      z-index: 5;
    }
  </style>
</head>
<body>
  <canvas id="gameCanvas"></canvas>
  <div class="scanlines"></div>

  <!-- START OVERLAY -->
  <div id="startOverlay" class="fixed inset-0 z-30 flex items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4">
    <div class="glass-panel rounded-2xl max-w-lg w-full p-7 sm:p-8 text-center border border-slate-700/80">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-500/15 border border-blue-400/30 text-blue-300 text-xs font-mono-tech font-bold tracking-widest mb-4">
        <span class="w-2 h-2 rounded-full bg-red-500 animate-ping"></span>
        DISPATCH ACTIVE // SECTOR 4
      </div>
      <h1 class="text-4xl sm:text-5xl font-black tracking-tight text-white mb-2">
        CODE 3: <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 via-sky-200 to-red-400">PATROL</span>
      </h1>
      <p class="text-slate-300 text-sm sm:text-base mb-6">
        Respond to high-speed pursuits, execute PIT maneuvers, deploy your taser, and make the arrest.
      </p>

      <div class="grid grid-cols-2 gap-2.5 text-left text-xs bg-slate-900/70 rounded-xl p-4 border border-slate-800 mb-6">
        <div class="flex items-center gap-2"><span class="key-badge">WASD</span><span class="text-slate-300">Drive / Move</span></div>
        <div class="flex items-center gap-2"><span class="key-badge">F</span><span class="text-slate-300">Enter / Exit Car</span></div>
        <div class="flex items-center gap-2"><span class="key-badge">L</span><span class="text-slate-300">Siren & Lightbar</span></div>
        <div class="flex items-center gap-2"><span class="key-badge">SPACE</span><span class="text-slate-300">Drift / Tackle / Cuff</span></div>
        <div class="flex items-center gap-2"><span class="key-badge">CLICK</span><span class="text-slate-300">Fire Taser (On Foot)</span></div>
        <div class="flex items-center gap-2"><span class="key-badge">R</span><span class="text-slate-300">Next Dispatch Call</span></div>
      </div>

      <button id="startBtn" class="w-full py-3.5 px-6 rounded-xl font-black tracking-wider text-base text-white bg-gradient-to-r from-blue-600 via-indigo-600 to-red-600 hover:brightness-110 active:scale-[0.98] transition-all shadow-lg shadow-blue-900/40 cursor-pointer">
        START SHIFT
      </button>
    </div>
  </div>

  <!-- HUD (Hidden until started) -->
  <div id="hud" class="fixed inset-0 pointer-events-none z-20 hidden p-3 sm:p-4 flex flex-col justify-between">
    <!-- Top Row: Dispatch + Minimap -->
    <div class="flex items-start justify-between gap-3">
      <!-- Dispatch Panel -->
      <div id="dispatchPanel" class="glass-panel rounded-xl px-4 py-3 max-w-xs sm:max-w-sm transition-all">
        <div class="flex items-center justify-between gap-3 mb-1">
          <div class="flex items-center gap-2">
            <span id="dispatchDot" class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>
            <span id="dispatchCode" class="font-mono-tech text-xs font-bold tracking-wider text-blue-300">10-8 // ON PATROL</span>
          </div>
          <span id="dispatchDist" class="font-mono-tech text-xs text-slate-400">-- m</span>
        </div>
        <div id="dispatchTitle" class="text-sm font-bold text-white leading-snug">Awaiting Callout</div>
        <div id="dispatchDesc" class="text-xs text-slate-300 mt-0.5 leading-snug">Press [R] to request immediate dispatch.</div>
      </div>

      <!-- Minimap -->
      <div class="glass-panel rounded-2xl p-1.5 relative">
        <canvas id="minimapCanvas" width="150" height="150" class="rounded-xl block w-[112px] h-[112px] sm:w-[150px] sm:h-[150px]"></canvas>
        <div class="absolute bottom-2.5 right-2.5 px-1.5 py-0.5 rounded bg-slate-950/80 text-[10px] font-mono-tech font-bold text-slate-300 border border-slate-700/60">
          N ↑
        </div>
      </div>
    </div>

    <!-- Bottom Row: Stats + Control Badges -->
    <div class="flex flex-col sm:flex-row items-center sm:items-end justify-between gap-3">
      <!-- Stats Panel -->
      <div class="glass-panel rounded-xl px-4 py-2.5 flex items-center gap-4 sm:gap-5">
        <div>
          <div class="text-[10px] font-mono-tech uppercase tracking-wider text-slate-400">Arrests</div>
          <div id="statArrests" class="text-lg font-black font-mono-tech text-emerald-400 leading-none">0</div>
        </div>
        <div class="h-7 w-px bg-slate-700/70"></div>
        <div>
          <div class="text-[10px] font-mono-tech uppercase tracking-wider text-slate-400">Score</div>
          <div id="statScore" class="text-lg font-black font-mono-tech text-white leading-none">0</div>
        </div>
        <div class="h-7 w-px bg-slate-700/70"></div>
        <div>
          <div class="text-[10px] font-mono-tech uppercase tracking-wider text-slate-400">Shift</div>
          <div id="statTimer" class="text-lg font-black font-mono-tech text-sky-300 leading-none">00:00</div>
        </div>
        <div class="h-7 w-px bg-slate-700/70"></div>
        <div class="min-w-[68px]">
          <div class="text-[10px] font-mono-tech uppercase tracking-wider text-slate-400">Speed</div>
          <div class="flex items-baseline gap-1">
            <span id="statSpeed" class="text-lg font-black font-mono-tech text-amber-300 leading-none">0</span>
            <span class="text-[10px] font-mono-tech text-slate-400">MPH</span>
          </div>
        </div>
        <div class="h-7 w-px bg-slate-700/70 hidden sm:block"></div>
        <div class="hidden sm:block">
          <div class="text-[10px] font-mono-tech uppercase tracking-wider text-slate-400 mb-1">Cruiser</div>
          <div class="w-16 h-2 rounded-full bg-slate-800 overflow-hidden border border-slate-700">
            <div id="statHpBar" class="h-full bg-emerald-400 transition-all duration-150" style="width: 100%;"></div>
          </div>
        </div>
      </div>

      <!-- Compact Control Badges -->
      <div class="glass-panel rounded-xl px-3 py-2 hidden md:flex items-center gap-3 text-[11px] text-slate-300">
        <span class="flex items-center gap-1"><span class="key-badge">WASD</span> Move</span>
        <span class="flex items-center gap-1"><span class="key-badge">F</span> Car</span>
        <span class="flex items-center gap-1"><span class="key-badge">L</span> Siren</span>
        <span class="flex items-center gap-1"><span class="key-badge">SPACE</span> <span id="spaceActionLabel">Drift</span></span>
        <span class="flex items-center gap-1"><span class="key-badge">CLICK</span> Taser</span>
      </div>
    </div>
  </div>

  <!-- Toast Banner for Arrest / PIT / Callout Events -->
  <div id="toastBanner" class="fixed top-20 left-1/2 -translate-x-1/2 z-20 pointer-events-none opacity-0 transition-all duration-300 scale-95">
    <div id="toastText" class="px-5 py-2 rounded-full font-black text-sm tracking-wider uppercase shadow-2xl border border-white/25 bg-blue-600/90 text-white">
      SUSPECT IN CUSTODY!
    </div>
  </div>

  <script>
  (() => {
    "use strict";

    // =========================================================================
    // 1. AUDIO ENGINE (Procedural Web Audio API)
    // =========================================================================
    const AudioSys = {
      ctx: null,
      sirenOsc: null,
      sirenGain: null,
      sirenOn: false,
      engineOsc: null,
      engineGain: null,
      screechGain: null,
      screechNoise: null,
      t: 0,

      init() {
        if (this.ctx) {
          if (this.ctx.state === "suspended") this.ctx.resume();
          return;
        }
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        this.ctx = new AudioCtx();

        // Siren oscillator
        this.sirenOsc = this.ctx.createOscillator();
        this.sirenOsc.type = "sawtooth";
        this.sirenGain = this.ctx.createGain();
        this.sirenGain.gain.value = 0;
        const sirenFilter = this.ctx.createBiquadFilter();
        sirenFilter.type = "lowpass";
        sirenFilter.frequency.value = 1800;
        this.sirenOsc.connect(sirenFilter);
        sirenFilter.connect(this.sirenGain);
        this.sirenGain.connect(this.ctx.destination);
        this.sirenOsc.start();

        // Engine oscillator
        this.engineOsc = this.ctx.createOscillator();
        this.engineOsc.type = "triangle";
        this.engineGain = this.ctx.createGain();
        this.engineGain.gain.value = 0;
        const engFilter = this.ctx.createBiquadFilter();
        engFilter.type = "lowpass";
        engFilter.frequency.value = 320;
        this.engineOsc.connect(engFilter);
        engFilter.connect(this.engineGain);
        this.engineGain.connect(this.ctx.destination);
        this.engineOsc.start();

        // Tire screech noise buffer
        const bufSize = this.ctx.sampleRate * 1.5;
        const noiseBuf = this.ctx.createBuffer(1, bufSize, this.ctx.sampleRate);
        const data = noiseBuf.getChannelData(0);
        for (let i = 0; i < bufSize; i++) data[i] = Math.random() * 2 - 1;
        this.screechNoise = this.ctx.createBufferSource();
        this.screechNoise.buffer = noiseBuf;
        this.screechNoise.loop = true;
        const bp = this.ctx.createBiquadFilter();
        bp.type = "bandpass";
        bp.frequency.value = 1400;
        bp.Q.value = 4.5;
        this.screechGain = this.ctx.createGain();
        this.screechGain.gain.value = 0;
        this.screechNoise.connect(bp);
        bp.connect(this.screechGain);
        this.screechGain.connect(this.ctx.destination);
        this.screechNoise.start();
      },

      update(dt, sirenActive, inCar, speedRatio, drifting) {
        if (!this.ctx) return;
        this.t += dt;
        const now = this.ctx.currentTime;

        // Siren wail
        if (sirenActive) {
          const wail = Math.sin(this.t * 3.8) * 0.5 + 0.5;
          const freq = 580 + wail * 560;
          this.sirenOsc.frequency.setTargetAtTime(freq, now, 0.04);
          this.sirenGain.gain.setTargetAtTime(0.055, now, 0.06);
        } else {
          this.sirenGain.gain.setTargetAtTime(0, now, 0.06);
        }

        // Engine hum
        if (inCar) {
          const freq = 48 + Math.min(1, speedRatio) * 115;
          this.engineOsc.frequency.setTargetAtTime(freq, now, 0.05);
          this.engineGain.gain.setTargetAtTime(0.045 + Math.min(1, speedRatio) * 0.045, now, 0.08);
        } else {
          this.engineGain.gain.setTargetAtTime(0, now, 0.08);
        }

        // Tire screech
        const screechVol = (inCar && drifting && speedRatio > 0.25) ? Math.min(0.06, speedRatio * 0.06) : 0;
        this.screechGain.gain.setTargetAtTime(screechVol, now, 0.05);
      },

      playRadioBeep() {
        if (!this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(1150, now);
        osc.frequency.setValueAtTime(880, now + 0.07);
        gain.gain.setValueAtTime(0.09, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.19);
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.2);
      },

      playTaser() {
        if (!this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = "sawtooth";
        osc.frequency.setValueAtTime(220, now);
        osc.frequency.linearRampToValueAtTime(80, now + 0.22);
        gain.gain.setValueAtTime(0.11, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.24);
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.25);
      },

      playArrest() {
        if (!this.ctx) return;
        const now = this.ctx.currentTime;
        [523.25, 659.25, 783.99].forEach((freq, i) => {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "triangle";
          osc.frequency.setValueAtTime(freq, now + i * 0.07);
          gain.gain.setValueAtTime(0.09, now + i * 0.07);
          gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.07 + 0.35);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now + i * 0.07);
          osc.stop(now + i * 0.07 + 0.36);
        });
      },

      playImpact(strength = 0.6) {
        if (!this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = "square";
        osc.frequency.setValueAtTime(110, now);
        osc.frequency.exponentialRampToValueAtTime(32, now + 0.14);
        gain.gain.setValueAtTime(Math.min(0.14, 0.05 + strength * 0.09), now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.16);
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.18);
      },

      playStep() {
        if (!this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(120 + Math.random() * 40, now);
        osc.frequency.exponentialRampToValueAtTime(55, now + 0.04);
        gain.gain.setValueAtTime(0.03, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.045);
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.05);
      },

      playDoor() {
        if (!this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = "triangle";
        osc.frequency.setValueAtTime(180, now);
        osc.frequency.exponentialRampToValueAtTime(60, now + 0.08);
        gain.gain.setValueAtTime(0.08, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.1);
      }
    };

    // =========================================================================
    // 2. WORLD CONSTANTS & GENERATION (4x4 City Block Grid)
    // =========================================================================
    const GRID_BLOCKS = 4;
    const ROAD_WIDTH = 160;
    const SIDEWALK = 26;
    const BLOCK_SIZE = 420;
    const STRIDE = ROAD_WIDTH + BLOCK_SIZE; // 580
    const WORLD_SIZE = GRID_BLOCKS * STRIDE + ROAD_WIDTH; // 2480

    const roadCenters = [];
    for (let i = 0; i <= GRID_BLOCKS; i++) {
      roadCenters.push(ROAD_WIDTH / 2 + i * STRIDE);
    }

    const buildings = [];
    const trees = [];
    const streetlights = [];

    function generateCity() {
      const buildingPalettes = [
        { wall: "#1e293b", roof: "#334155", accent: "#38bdf8" },
        { wall: "#1f2438", roof: "#2d3550", accent: "#f43f5e" },
        { wall: "#27272a", roof: "#3f3f46", accent: "#fbbf24" },
        { wall: "#162032", roof: "#22314a", accent: "#818cf8" },
        { wall: "#242c37", roof: "#374352", accent: "#34d399" }
      ];

      for (let gx = 0; gx < GRID_BLOCKS; gx++) {
        for (let gy = 0; gy < GRID_BLOCKS; gy++) {
          const bx = ROAD_WIDTH + gx * STRIDE;
          const by = ROAD_WIDTH + gy * STRIDE;
          const isPark = (gx === 1 && gy === 2) || (gx === 2 && gy === 1);

          // Streetlights at corners of every block
          streetlights.push(
            { x: bx + 8, y: by + 8 },
            { x: bx + BLOCK_SIZE - 8, y: by + 8 },
            { x: bx + 8, y: by + BLOCK_SIZE - 8 },
            { x: bx + BLOCK_SIZE - 8, y: by + BLOCK_SIZE - 8 }
          );

          if (isPark) {
            // Add lush park trees
            const innerX = bx + SIDEWALK + 35;
            const innerY = by + SIDEWALK + 35;
            const span = BLOCK_SIZE - (SIDEWALK + 35) * 2;
            for (let tx = 0; tx < 3; tx++) {
              for (let ty = 0; ty < 3; ty++) {
                if (tx === 1 && ty === 1) continue; // open fountain plaza
                trees.push({
                  x: innerX + (tx / 2) * span + (Math.random() - 0.5) * 24,
                  y: innerY + (ty / 2) * span + (Math.random() - 0.5) * 24,
                  r: 22 + Math.random() * 12
                });
              }
            }
          } else {
            // Subdivide block into 2-4 crisp buildings with alleyways
            const pal = buildingPalettes[(gx * 3 + gy * 2) % buildingPalettes.length];
            const inner = BLOCK_SIZE - SIDEWALK * 2;
            const ix = bx + SIDEWALK;
            const iy = by + SIDEWALK;
            const gap = 24;

            if ((gx + gy) % 2 === 0) {
              // Two vertical-ish towers + plaza
              const w1 = Math.floor((inner - gap) * 0.52);
              const w2 = inner - gap - w1;
              buildings.push({
                x: ix, y: iy, w: w1, h: inner,
                height: 44 + ((gx * 7 + gy * 13) % 34),
                ...pal,
                hasSign: true
              });
              const hTop = Math.floor((inner - gap) * 0.48);
              buildings.push({
                x: ix + w1 + gap, y: iy, w: w2, h: hTop,
                height: 30 + ((gx * 5 + gy * 11) % 28),
                ...buildingPalettes[(gx + gy + 1) % buildingPalettes.length],
                hasSign: false
              });
              buildings.push({
                x: ix + w1 + gap, y: iy + hTop + gap, w: w2, h: inner - hTop - gap,
                height: 38 + ((gx * 3 + gy * 9) % 26),
                ...buildingPalettes[(gx + gy + 2) % buildingPalettes.length],
                hasSign: false
              });
            } else {
              // 2x2 grid of smaller urban buildings
              const bw = Math.floor((inner - gap) / 2);
              const bh = Math.floor((inner - gap) / 2);
              for (let sx = 0; sx < 2; sx++) {
                for (let sy = 0; sy < 2; sy++) {
                  buildings.push({
                    x: ix + sx * (bw + gap),
                    y: iy + sy * (bh + gap),
                    w: bw, h: bh,
                    height: 28 + ((gx * 11 + gy * 7 + sx * 17 + sy * 19) % 36),
                    ...buildingPalettes[(gx + gy + sx + sy) % buildingPalettes.length],
                    hasSign: (sx === 0 && sy === 0)
                  });
                }
              }
            }
          }
        }
      }
    }
    generateCity();

    // =========================================================================
    // 3. CANVAS & INPUT STATE
    // =========================================================================
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");
    const miniCanvas = document.getElementById("minimapCanvas");
    const mctx = miniCanvas.getContext("2d");

    let viewW = window.innerWidth;
    let viewH = window.innerHeight;
    let dpr = Math.min(window.devicePixelRatio || 1, 2);

    function resize() {
      viewW = window.innerWidth;
      viewH = window.innerHeight;
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = Math.floor(viewW * dpr);
      canvas.height = Math.floor(viewH * dpr);
      canvas.style.width = viewW + "px";
      canvas.style.height = viewH + "px";
    }
    window.addEventListener("resize", resize);
    resize();

    const keys = {};
    const mouse = { x: viewW / 2, y: viewH / 2, worldX: 0, worldY: 0 };

    window.addEventListener("keydown", (e) => {
      const k = e.key.toLowerCase();
      if (["arrowup", "arrowdown", "arrowleft", "arrowright", " "].includes(k)) {
        e.preventDefault();
      }
      keys[k] = true;

      if (!game.started) return;

      if (k === "f" || (k === "e" && game.player.inCar)) {
        toggleVehicle();
      } else if (k === "l" || k === "q") {
        toggleSiren();
      } else if (k === "r") {
        if (!game.callout) spawnCallout();
      } else if (k === "e" && !game.player.inCar) {
        fireTaser();
      } else if (k === " " && !game.player.inCar) {
        tryTackleOrCuff();
      }
    });

    window.addEventListener("keyup", (e) => {
      keys[e.key.toLowerCase()] = false;
    });

    canvas.addEventListener("mousemove", (e) => {
      mouse.x = e.clientX;
      mouse.y = e.clientY;
    });

    canvas.addEventListener("mousedown", (e) => {
      if (e.button !== 0 || !game.started) return;
      if (!game.player.inCar) {
        fireTaser();
      }
    });

    // =========================================================================
    // 4. GAME STATE & ENTITIES
    // =========================================================================
    const game = {
      started: false,
      time: 0,
      shiftTimer: 0,
      score: 0,
      arrests: 0,
      shake: 0,
      sirenPhase: 0,
      camX: roadCenters[2],
      camY: roadCenters[2],
      zoom: 1,
      toastTimer: 0,
      dispatchCooldown: 2.0,
      callout: null,
      player: {
        x: roadCenters[2] + 38,
        y: roadCenters[2] + 100,
        vx: 0, vy: 0,
        angle: -Math.PI / 2,
        inCar: true,
        taserCooldown: 0,
        tackleTimer: 0,
        stepTimer: 0
      },
      cruiser: {
        x: roadCenters[2] + 38,
        y: roadCenters[2] + 100,
        vx: 0, vy: 0,
        angle: -Math.PI / 2,
        speed: 0,
        w: 28, h: 52,
        sirenOn: false,
        hp: 100,
        maxHp: 100,
        drifting: false
      },
      skidMarks: [],
      particles: [],
      taserBolts: [],
      floatingTexts: [],
      traffic: [],
      pedestrians: [],
      suspects: []
    };

    // Helpers
    function clamp(v, min, max) { return Math.max(min, Math.min(max, v)); }
    function dist(x1, y1, x2, y2) { return Math.hypot(x2 - x1, y2 - y1); }
    function angleDiff(a, b) {
      let d = b - a;
      while (d > Math.PI) d -= Math.PI * 2;
      while (d < -Math.PI) d += Math.PI * 2;
      return d;
    }

    function showToast(text, color = "bg-blue-600/90") {
      const el = document.getElementById("toastBanner");
      const tx = document.getElementById("toastText");
      tx.textContent = text;
      tx.className = `px-5 py-2 rounded-full font-black text-sm tracking-wider uppercase shadow-2xl border border-white/25 text-white ${color}`;
      el.classList.remove("opacity-0", "scale-95");
      el.classList.add("opacity-100", "scale-100");
      game.toastTimer = 2.4;
    }

    function addFloatingText(x, y, text, color = "#38bdf8") {
      game.floatingTexts.push({ x, y, text, color, life: 1.2, maxLife: 1.2 });
    }

    function spawnSparks(x, y, count = 8, color = "#fbbf24") {
      for (let i = 0; i < count; i++) {
        const a = Math.random() * Math.PI * 2;
        const spd = 60 + Math.random() * 190;
        game.particles.push({
          x, y,
          vx: Math.cos(a) * spd,
          vy: Math.sin(a) * spd,
          life: 0.25 + Math.random() * 0.25,
          maxLife: 0.5,
          r: 2 + Math.random() * 2.5,
          color
        });
      }
    }

    // Spawn Civilian Traffic
    const carColors = ["#94a3b8", "#e2e8f0", "#ef4444", "#f59e0b", "#10b981", "#6366f1", "#ec4899", "#64748b"];
    function spawnTraffic() {
      game.traffic = [];
      for (let i = 0; i < 16; i++) {
        const horizontal = i % 2 === 0;
        const roadIdx = Math.floor(Math.random() * roadCenters.length);
        const dir = Math.random() < 0.5 ? 1 : -1;
        const laneOffset = 38 * dir;
        let x, y, angle;
        if (horizontal) {
          x = 120 + Math.random() * (WORLD_SIZE - 240);
          y = roadCenters[roadIdx] + (dir === 1 ? 38 : -38);
          angle = dir === 1 ? 0 : Math.PI;
        } else {
          x = roadCenters[roadIdx] + (dir === 1 ? -38 : 38);
          y = 120 + Math.random() * (WORLD_SIZE - 240);
          angle = dir === 1 ? Math.PI / 2 : -Math.PI / 2;
        }
        game.traffic.push({
          x, y, angle,
          speed: 140 + Math.random() * 70,
          baseSpeed: 140 + Math.random() * 70,
          dir, horizontal,
          w: 26, h: 46,
          color: carColors[i % carColors.length],
          yielding: false
        });
      }
    }

    // Spawn Pedestrians on Sidewalks
    function spawnPedestrians() {
      game.pedestrians = [];
      const shirts = ["#cbd5e1", "#fca5a5", "#93c5fd", "#fde047", "#86efac", "#d8b4fe"];
      for (let i = 0; i < 26; i++) {
        const gx = Math.floor(Math.random() * GRID_BLOCKS);
        const gy = Math.floor(Math.random() * GRID_BLOCKS);
        const bx = ROAD_WIDTH + gx * STRIDE;
        const by = ROAD_WIDTH + gy * STRIDE;
        const side = i % 4;
        let x = bx + 12, y = by + 12, vx = 0, vy = 0;
        const spd = 34 + Math.random() * 18;
        if (side === 0) { x = bx + 20 + Math.random() * (BLOCK_SIZE - 40); y = by + 12; vx = spd; }
        if (side === 1) { x = bx + 20 + Math.random() * (BLOCK_SIZE - 40); y = by + BLOCK_SIZE - 12; vx = -spd; }
        if (side === 2) { x = bx + 12; y = by + 20 + Math.random() * (BLOCK_SIZE - 40); vy = -spd; }
        if (side === 3) { x = bx + BLOCK_SIZE - 12; y = by + 20 + Math.random() * (BLOCK_SIZE - 40); vy = spd; }
        game.pedestrians.push({
          x, y, vx, vy,
          bx, by,
          color: shirts[i % shirts.length],
          phase: Math.random() * Math.PI * 2
        });
      }
    }

    spawnTraffic();
    spawnPedestrians();

    // =========================================================================
    // 5. DISPATCH & CALLOUT SYSTEM
    // =========================================================================
    function spawnCallout() {
      const types = ["pursuit", "foot", "reckless"];
      const type = types[Math.floor(Math.random() * types.length)];
      AudioSys.playRadioBeep();

      // Pick a road spot somewhat away from player
      let sx = roadCenters[0], sy = roadCenters[0];
      for (let tries = 0; tries < 20; tries++) {
        const rIdx = Math.floor(Math.random() * roadCenters.length);
        const horiz = Math.random() < 0.5;
        const rx = horiz ? (220 + Math.random() * (WORLD_SIZE - 440)) : roadCenters[rIdx] + 38;
        const ry = horiz ? roadCenters[rIdx] + 38 : (220 + Math.random() * (WORLD_SIZE - 440));
        if (dist(rx, ry, game.player.x, game.player.y) > 480) {
          sx = rx; sy = ry;
          break;
        }
      }

      game.suspects = [];
      if (type === "pursuit") {
        game.callout = {
          type,
          code: "10-80 // HIGH-SPEED PURSUIT",
          title: "Fleeing Suspect Vehicle",
          desc: "Ram / PIT maneuver their rear panel to disable, then cuff!"
        };
        game.suspects.push({
          kind: "car",
          x: sx, y: sy,
          vx: 0, vy: 0,
          angle: Math.random() < 0.5 ? 0 : Math.PI / 2,
          speed: 260,
          hp: 100,
          maxHp: 100,
          color: "#dc2626",
          stunned: 0,
          arrested: false,
          aiTurnTimer: 1.5
        });
        showToast("10-80: HIGH-SPEED PURSUIT", "bg-red-600/90");
      } else if (type === "reckless") {
        game.callout = {
          type,
          code: "10-50 // RECKLESS DRIVER",
          title: "Suspect Running Lights",
          desc: "Activate siren [L] nearby or box them in to force a stop."
        };
        game.suspects.push({
          kind: "car",
          x: sx, y: sy,
          vx: 0, vy: 0,
          angle: Math.random() < 0.5 ? 0 : Math.PI / 2,
          speed: 215,
          hp: 75,
          maxHp: 75,
          color: "#f59e0b",
          stunned: 0,
          arrested: false,
          aiTurnTimer: 1.8
        });
        showToast("10-50: RECKLESS DRIVER", "bg-amber-600/90");
      } else {
        game.callout = {
          type,
          code: "10-31 // FOOT PURSUIT",
          title: "Fleeing Shoplifter",
          desc: "Exit car [F], stun with Taser [CLICK] or tackle [SPACE]."
        };
        game.suspects.push({
          kind: "foot",
          x: sx, y: sy,
          vx: 0, vy: 0,
          angle: 0,
          speed: 148,
          stunned: 0,
          arrested: false,
          phase: 0
        });
        showToast("10-31: FOOT PURSUIT", "bg-purple-600/90");
      }
      updateDispatchUI();
    }

    function completeCallout(bonusText) {
      game.arrests++;
      game.score += 500;
      AudioSys.playArrest();
      showToast(bonusText || "SUSPECT IN CUSTODY +500", "bg-emerald-600/90");
      game.callout = null;
      game.suspects = [];
      game.dispatchCooldown = 4.0;
      updateDispatchUI();
    }

    // =========================================================================
    // 6. PLAYER ACTIONS
    // =========================================================================
    function toggleVehicle() {
      const p = game.player;
      const c = game.cruiser;
      if (p.inCar) {
        p.inCar = false;
        p.x = c.x - Math.cos(c.angle + Math.PI / 2) * 34;
        p.y = c.y - Math.sin(c.angle + Math.PI / 2) * 34;
        p.angle = c.angle;
        AudioSys.playDoor();
        document.getElementById("spaceActionLabel").textContent = "Tackle/Cuff";
      } else {
        if (dist(p.x, p.y, c.x, c.y) < 78) {
          p.inCar = true;
          AudioSys.playDoor();
          document.getElementById("spaceActionLabel").textContent = "Drift";
        } else {
          addFloatingText(p.x, p.y - 18, "TOO FAR FROM CAR", "#f87171");
        }
      }
    }

    function toggleSiren() {
      game.cruiser.sirenOn = !game.cruiser.sirenOn;
      addFloatingText(
        game.cruiser.x, game.cruiser.y - 28,
        game.cruiser.sirenOn ? "CODE 3 SIREN ON" : "SIREN OFF",
        game.cruiser.sirenOn ? "#60a5fa" : "#94a3b8"
      );
    }

    function fireTaser() {
      const p = game.player;
      if (p.taserCooldown > 0) return;
      p.taserCooldown = 0.65;
      AudioSys.playTaser();

      const aimAngle = Math.atan2(mouse.worldY - p.y, mouse.worldX - p.x);
      p.angle = aimAngle;
      const maxRange = 220;
      let hitX = p.x + Math.cos(aimAngle) * maxRange;
      let hitY = p.y + Math.sin(aimAngle) * maxRange;

      for (const s of game.suspects) {
        if (s.kind !== "foot" || s.arrested) continue;
        const d = dist(p.x, p.y, s.x, s.y);
        if (d <= maxRange + 16) {
          const toS = Math.atan2(s.y - p.y, s.x - p.x);
          if (Math.abs(angleDiff(aimAngle, toS)) < 0.42) {
            s.stunned = 4.2;
            hitX = s.x; hitY = s.y;
            spawnSparks(s.x, s.y, 12, "#38bdf8");
            addFloatingText(s.x, s.y - 22, "STUNNED!", "#38bdf8");
            game.shake = Math.max(game.shake, 4);
            break;
          }
        }
      }

      game.taserBolts.push({ x1: p.x, y1: p.y, x2: hitX, y2: hitY, life: 0.16 });
    }

    function tryTackleOrCuff() {
      const p = game.player;
      p.tackleTimer = 0.24;
      p.vx += Math.cos(p.angle) * 260;
      p.vy += Math.sin(p.angle) * 260;

      for (const s of game.suspects) {
        if (s.arrested) continue;
        if (s.kind === "foot") {
          const d = dist(p.x, p.y, s.x, s.y);
          if (d < 56) {
            s.arrested = true;
            completeCallout("SUSPECT IN CUSTODY +500");
            return;
          }
        }
      }
    }

    // =========================================================================
    // 7. COLLISIONS
    // =========================================================================
    function resolveCircleBuildings(ent, radius) {
      ent.x = clamp(ent.x, radius + 6, WORLD_SIZE - radius - 6);
      ent.y = clamp(ent.y, radius + 6, WORLD_SIZE - radius - 6);

      for (const b of buildings) {
        const cx = clamp(ent.x, b.x, b.x + b.w);
        const cy = clamp(ent.y, b.y, b.y + b.h);
        const dx = ent.x - cx;
        const dy = ent.y - cy;
        const d2 = dx * dx + dy * dy;
        if (d2 < radius * radius) {
          const d = Math.sqrt(d2) || 0.001;
          const overlap = radius - d;
          ent.x += (dx / d) * overlap;
          ent.y += (dy / d) * overlap;
          return { hit: true, nx: dx / d, ny: dy / d };
        }
      }
      return { hit: false };
    }

    // =========================================================================
    // 8. UPDATE LOOP
    // =========================================================================
    function update(dt) {
      game.time += dt;
      game.sirenPhase += dt * 11;
      if (game.shake > 0) game.shake = Math.max(0, game.shake - dt * 28);

      if (game.toastTimer > 0) {
        game.toastTimer -= dt;
        if (game.toastTimer <= 0) {
          const el = document.getElementById("toastBanner");
          el.classList.add("opacity-0", "scale-95");
          el.classList.remove("opacity-100", "scale-100");
        }
      }

      if (!game.started) {
        // Gentle idle camera pan over city
        game.camX = roadCenters[2] + Math.cos(game.time * 0.25) * 160;
        game.camY = roadCenters[2] + Math.sin(game.time * 0.25) * 110;
        return;
      }

      game.shiftTimer += dt;

      // Auto dispatch if idle
      if (!game.callout) {
        game.dispatchCooldown -= dt;
        if (game.dispatchCooldown <= 0) spawnCallout();
      }

      // ---- Player Cruiser Physics ----
      const c = game.cruiser;
      let speedRatio = Math.abs(c.speed) / 480;
      c.drifting = false;

      if (game.player.inCar) {
        const accel = (keys["w"] || keys["arrowup"]) ? 1 : (keys["s"] || keys["arrowdown"]) ? -1 : 0;
        const steer = (keys["d"] || keys["arrowright"]) ? 1 : (keys["a"] || keys["arrowleft"]) ? -1 : 0;
        const handbrake = !!keys[" "];

        const maxFwd = 490;
        const maxRev = -180;
        const power = accel > 0 ? 520 : 390;

        if (accel !== 0) {
          c.speed += accel * power * dt;
        } else {
          c.speed *= Math.pow(0.22, dt);
        }

        if (handbrake) {
          c.speed *= Math.pow(0.32, dt);
          c.drifting = Math.abs(c.speed) > 90;
        }

        c.speed = clamp(c.speed, maxRev, maxFwd);

        const steerStrength = (Math.abs(c.speed) > 25 ? 1 : 0) * (c.speed >= 0 ? 1 : -1);
        const turnRate = handbrake ? 3.8 : 2.75;
        c.angle += steer * turnRate * steerStrength * Math.min(1, Math.abs(c.speed) / 140) * dt;

        const targetVx = Math.cos(c.angle) * c.speed;
        const targetVy = Math.sin(c.angle) * c.speed;
        const grip = handbrake ? 3.2 : 8.5;
        c.vx += (targetVx - c.vx) * Math.min(1, grip * dt);
        c.vy += (targetVy - c.vy) * Math.min(1, grip * dt);

        c.x += c.vx * dt;
        c.y += c.vy * dt;

        // Leave skid marks on drift or hard turn
        const slip = Math.hypot(c.vx - targetVx, c.vy - targetVy);
        if (handbrake && Math.abs(c.speed) > 80 || slip > 65) {
          c.drifting = true;
          const backX = c.x - Math.cos(c.angle) * 18;
          const backY = c.y - Math.sin(c.angle) * 18;
          const sideX = Math.cos(c.angle + Math.PI / 2) * 10;
          const sideY = Math.sin(c.angle + Math.PI / 2) * 10;
          game.skidMarks.push({ x: backX + sideX, y: backY + sideY, a: 0.45 });
          game.skidMarks.push({ x: backX - sideX, y: backY - sideY, a: 0.45 });
          if (game.skidMarks.length > 360) game.skidMarks.splice(0, 2);
        }

        const hitB = resolveCircleBuildings(c, 22);
        if (hitB.hit && Math.abs(c.speed) > 90) {
          c.speed *= -0.35;
          c.vx *= 0.2; c.vy *= 0.2;
          c.hp = Math.max(15, c.hp - 4);
          game.shake = Math.max(game.shake, 7);
          spawnSparks(c.x - hitB.nx * 18, c.y - hitB.ny * 18, 9);
          AudioSys.playImpact(0.7);
        }

        game.player.x = c.x;
        game.player.y = c.y;
        game.player.angle = c.angle;
      } else {
        // Car slows down gently when parked
        c.speed *= Math.pow(0.08, dt);
        c.vx *= Math.pow(0.08, dt);
        c.vy *= Math.pow(0.08, dt);
        c.x += c.vx * dt;
        c.y += c.vy * dt;

        // ---- Player On-Foot Movement ----
        const p = game.player;
        if (p.taserCooldown > 0) p.taserCooldown -= dt;
        if (p.tackleTimer > 0) p.tackleTimer -= dt;

        let mx = 0, my = 0;
        if (keys["w"] || keys["arrowup"]) my -= 1;
        if (keys["s"] || keys["arrowdown"]) my += 1;
        if (keys["a"] || keys["arrowleft"]) mx -= 1;
        if (keys["d"] || keys["arrowright"]) mx += 1;

        const mag = Math.hypot(mx, my);
        const moveSpeed = keys["shift"] ? 215 : 148;
        if (mag > 0) {
          mx /= mag; my /= mag;
          p.vx += (mx * moveSpeed - p.vx) * Math.min(1, 14 * dt);
          p.vy += (my * moveSpeed - p.vy) * Math.min(1, 14 * dt);
          p.stepTimer -= dt;
          if (p.stepTimer <= 0) {
            AudioSys.playStep();
            p.stepTimer = keys["shift"] ? 0.21 : 0.31;
          }
        } else {
          p.vx *= Math.pow(0.004, dt);
          p.vy *= Math.pow(0.004, dt);
        }

        p.x += p.vx * dt;
        p.y += p.vy * dt;
        resolveCircleBuildings(p, 11);

        // Face mouse cursor when on foot
        p.angle = Math.atan2(mouse.worldY - p.y, mouse.worldX - p.x);

        // Auto-cuff if tackling right into a stunned/close suspect
        if (p.tackleTimer > 0) {
          for (const s of game.suspects) {
            if (s.kind === "foot" && !s.arrested && dist(p.x, p.y, s.x, s.y) < 36) {
              s.arrested = true;
              completeCallout("TACKLED & ARRESTED +500");
            }
          }
        }
      }

      speedRatio = Math.hypot(c.vx, c.vy) / 480;
      AudioSys.update(dt, c.sirenOn, game.player.inCar, speedRatio, c.drifting);

      // ---- Update Traffic ----
      for (const t of game.traffic) {
        const dPlayer = dist(t.x, t.y, c.x, c.y);
        t.yielding = c.sirenOn && dPlayer < 260;
        const targetSpd = t.yielding ? 18 : t.baseSpeed;
        t.speed += (targetSpd - t.speed) * Math.min(1, 3.5 * dt);

        t.x += Math.cos(t.angle) * t.speed * dt;
        t.y += Math.sin(t.angle) * t.speed * dt;

        // Wrap cleanly around world
        if (t.x < -60) t.x = WORLD_SIZE + 50;
        if (t.x > WORLD_SIZE + 60) t.x = -50;
        if (t.y < -60) t.y = WORLD_SIZE + 50;
        if (t.y > WORLD_SIZE + 60) t.y = -50;

        // Collision with player cruiser
        if (dPlayer < 36) {
          const dx = c.x - t.x;
          const dy = c.y - t.y;
          const d = Math.hypot(dx, dy) || 1;
          const nx = dx / d, ny = dy / d;
          c.x += nx * 4; c.y += ny * 4;
          t.x -= nx * 4; t.y -= ny * 4;
          c.speed *= 0.65;
          game.shake = Math.max(game.shake, 5);
          spawnSparks((c.x + t.x) / 2, (c.y + t.y) / 2, 6);
          AudioSys.playImpact(0.45);
        }
      }

      // ---- Update Pedestrians ----
      for (const ped of game.pedestrians) {
        ped.phase += dt * 7;
        ped.x += ped.vx * dt;
        ped.y += ped.vy * dt;
        const minX = ped.bx + 12, maxX = ped.bx + BLOCK_SIZE - 12;
        const minY = ped.by + 12, maxY = ped.by + BLOCK_SIZE - 12;
        if (ped.x > maxX) { ped.x = maxX; ped.vx = 0; ped.vy = 40; }
        else if (ped.y > maxY) { ped.y = maxY; ped.vy = 0; ped.vx = -40; }
        else if (ped.x < minX) { ped.x = minX; ped.vx = 0; ped.vy = -40; }
        else if (ped.y < minY) { ped.y = minY; ped.vy = 0; ped.vx = 40; }
      }

      // ---- Update Suspects ----
      for (const s of game.suspects) {
        if (s.arrested) continue;

        if (s.kind === "car") {
          const dToPlayer = dist(s.x, s.y, c.x, c.y);

          // Reckless driver yields if siren is right behind them long enough
          if (game.callout && game.callout.type === "reckless" && c.sirenOn && dToPlayer < 170) {
            s.hp -= dt * 28;
          }

          // Fleeing car AI steers along roads away from player
          s.aiTurnTimer -= dt;
          if (s.aiTurnTimer <= 0) {
            s.aiTurnTimer = 1.2 + Math.random() * 1.4;
            const awayAngle = Math.atan2(s.y - c.y, s.x - c.x);
            // Snap gently toward cardinal road directions
            const cardinal = Math.round(awayAngle / (Math.PI / 2)) * (Math.PI / 2);
            s.angle = cardinal;
          }

          s.vx = Math.cos(s.angle) * s.speed;
          s.vy = Math.sin(s.angle) * s.speed;
          s.x += s.vx * dt;
          s.y += s.vy * dt;

          const hitB = resolveCircleBuildings(s, 22);
          if (hitB.hit) {
            s.angle += Math.PI * 0.5;
          }

          // Player Cruiser vs Suspect Car (PIT / Ram!)
          if (dToPlayer < 40) {
            const dx = s.x - c.x;
            const dy = s.y - c.y;
            const d = Math.hypot(dx, dy) || 1;
            const nx = dx / d, ny = dy / d;
            s.x += nx * 10; s.y += ny * 10;
            c.x -= nx * 5; c.y -= ny * 5;

            const impact = Math.max(12, Math.abs(c.speed) * 0.085);
            s.hp -= impact;
            s.angle += (Math.random() - 0.5) * 0.9; // Spin out!
            game.shake = Math.max(game.shake, 9);
            spawnSparks((c.x + s.x) / 2, (c.y + s.y) / 2, 14, "#fb923c");
            AudioSys.playImpact(0.95);
            addFloatingText(s.x, s.y - 26, impact > 24 ? "PIT MANEUVER!" : "CONTACT!", "#fbbf24");
          }

          // Suspect bails out on foot if disabled
          if (s.hp <= 0) {
            s.kind = "foot";
            s.stunned = 1.6;
            s.speed = 132;
            s.phase = 0;
            spawnSparks(s.x, s.y, 18, "#ef4444");
            addFloatingText(s.x, s.y - 24, "SUSPECT BAILING OUT!", "#f87171");
            showToast("SUSPECT ON FOOT! CHASE & CUFF", "bg-orange-600/90");
          }
        } else {
          // On-foot fleeing suspect
          if (s.stunned > 0) {
            s.stunned -= dt;
          } else {
            s.phase += dt * 11;
            const away = Math.atan2(s.y - game.player.y, s.x - game.player.x);
            s.angle = away + Math.sin(game.time * 3) * 0.35;
            s.x += Math.cos(s.angle) * s.speed * dt;
            s.y += Math.sin(s.angle) * s.speed * dt;
            resolveCircleBuildings(s, 11);
          }
        }
      }

      // ---- Particles / Floating Texts / Bolts ----
      for (let i = game.particles.length - 1; i >= 0; i--) {
        const pt = game.particles[i];
        pt.x += pt.vx * dt; pt.y += pt.vy * dt;
        pt.vx *= 0.92; pt.vy *= 0.92;
        pt.life -= dt;
        if (pt.life <= 0) game.particles.splice(i, 1);
      }
      for (let i = game.taserBolts.length - 1; i >= 0; i--) {
        game.taserBolts[i].life -= dt;
        if (game.taserBolts[i].life <= 0) game.taserBolts.splice(i, 1);
      }
      for (let i = game.floatingTexts.length - 1; i >= 0; i--) {
        const ft = game.floatingTexts[i];
        ft.y -= dt * 32;
        ft.life -= dt;
        if (ft.life <= 0) game.floatingTexts.splice(i, 1);
      }

      // ---- Camera Follow with Look-Ahead & Dynamic Zoom ----
      const targetZoom = game.player.inCar ? (1.0 - Math.min(0.24, speedRatio * 0.24)) : 1.12;
      game.zoom += (targetZoom - game.zoom) * Math.min(1, 3.5 * dt);

      const lookX = game.player.inCar ? c.vx * 0.28 : 0;
      const lookY = game.player.inCar ? c.vy * 0.28 : 0;
      const tgtX = game.player.x + lookX;
      const tgtY = game.player.y + lookY;
      game.camX += (tgtX - game.camX) * Math.min(1, 6.5 * dt);
      game.camY += (tgtY - game.camY) * Math.min(1, 6.5 * dt);

      mouse.worldX = game.camX + (mouse.x - viewW / 2) / game.zoom;
      mouse.worldY = game.camY + (mouse.y - viewH / 2) / game.zoom;

      // Update HUD DOM
      updateHUD();
    }

    function updateDispatchUI() {
      const panel = document.getElementById("dispatchPanel");
      const dot = document.getElementById("dispatchDot");
      const code = document.getElementById("dispatchCode");
      const title = document.getElementById("dispatchTitle");
      const desc = document.getElementById("dispatchDesc");

      if (game.callout) {
        panel.classList.add("dispatch-active");
        dot.className = "w-2.5 h-2.5 rounded-full bg-red-500 animate-ping";
        code.textContent = game.callout.code;
        title.textContent = game.callout.title;
        desc.textContent = game.callout.desc;
      } else {
        panel.classList.remove("dispatch-active");
        dot.className = "w-2.5 h-2.5 rounded-full bg-emerald-400";
        code.textContent = "10-8 // ON PATROL";
        title.textContent = "Awaiting Next Callout";
        desc.textContent = "Press [R] to request immediate dispatch.";
      }
    }

    function updateHUD() {
      document.getElementById("statArrests").textContent = game.arrests;
      document.getElementById("statScore").textContent = game.score;
      const mins = String(Math.floor(game.shiftTimer / 60)).padStart(2, "0");
      const secs = String(Math.floor(game.shiftTimer % 60)).padStart(2, "0");
      document.getElementById("statTimer").textContent = `${mins}:${secs}`;
      const mph = Math.round(Math.hypot(game.cruiser.vx, game.cruiser.vy) * 0.16);
      document.getElementById("statSpeed").textContent = game.player.inCar ? mph : 0;
      const hpBar = document.getElementById("statHpBar");
      const hpPct = clamp((game.cruiser.hp / game.cruiser.maxHp) * 100, 0, 100);
      hpBar.style.width = hpPct + "%";
      hpBar.className = `h-full transition-all duration-150 ${hpPct > 50 ? "bg-emerald-400" : hpPct > 25 ? "bg-amber-400" : "bg-red-500"}`;

      const distEl = document.getElementById("dispatchDist");
      if (game.suspects.length > 0 && !game.suspects[0].arrested) {
        const d = Math.round(dist(game.player.x, game.player.y, game.suspects[0].x, game.suspects[0].y) / 4);
        distEl.textContent = d + " m";
      } else {
        distEl.textContent = "-- m";
      }
    }

    // =========================================================================
    // 9. RENDERING (Crisp Dusk City + Pseudo-3D Parallax Buildings + Lights)
    // =========================================================================
    function render() {
      ctx.save();
      ctx.scale(dpr, dpr);

      // Base background
      ctx.fillStyle = "#101724";
      ctx.fillRect(0, 0, viewW, viewH);

      const shakeX = (Math.random() - 0.5) * game.shake;
      const shakeY = (Math.random() - 0.5) * game.shake;

      ctx.save();
      ctx.translate(viewW / 2 + shakeX, viewH / 2 + shakeY);
      ctx.scale(game.zoom, game.zoom);
      ctx.translate(-game.camX, -game.camY);

      // Asphalt surface
      ctx.fillStyle = "#1a2230";
      ctx.fillRect(0, 0, WORLD_SIZE, WORLD_SIZE);

      // Draw Road Markings (yellow double center + crosswalks)
      ctx.strokeStyle = "#eab308";
      ctx.lineWidth = 2.5;
      for (const rc of roadCenters) {
        // Horizontal centerlines
        ctx.beginPath();
        ctx.moveTo(0, rc - 3); ctx.lineTo(WORLD_SIZE, rc - 3);
        ctx.moveTo(0, rc + 3); ctx.lineTo(WORLD_SIZE, rc + 3);
        ctx.stroke();
        // Vertical centerlines
        ctx.beginPath();
        ctx.moveTo(rc - 3, 0); ctx.lineTo(rc - 3, WORLD_SIZE);
        ctx.moveTo(rc + 3, 0); ctx.lineTo(rc + 3, WORLD_SIZE);
        ctx.stroke();
      }

      // Draw Sidewalk Blocks & Parks
      for (let gx = 0; gx < GRID_BLOCKS; gx++) {
        for (let gy = 0; gy < GRID_BLOCKS; gy++) {
          const bx = ROAD_WIDTH + gx * STRIDE;
          const by = ROAD_WIDTH + gy * STRIDE;
          const isPark = (gx === 1 && gy === 2) || (gx === 2 && gy === 1);

          // Sidewalk base
          ctx.fillStyle = "#3b475a";
          ctx.fillRect(bx, by, BLOCK_SIZE, BLOCK_SIZE);

          // Curb highlight
          ctx.strokeStyle = "#64748b";
          ctx.lineWidth = 3;
          ctx.strokeRect(bx + 1.5, by + 1.5, BLOCK_SIZE - 3, BLOCK_SIZE - 3);

          if (isPark) {
            ctx.fillStyle = "#14532d";
            ctx.fillRect(bx + SIDEWALK, by + SIDEWALK, BLOCK_SIZE - SIDEWALK * 2, BLOCK_SIZE - SIDEWALK * 2);
            // Fountain plaza
            ctx.fillStyle = "#475569";
            ctx.beginPath();
            ctx.arc(bx + BLOCK_SIZE / 2, by + BLOCK_SIZE / 2, 54, 0, Math.PI * 2);
            ctx.fill();
            ctx.fillStyle = "#0ea5e9";
            ctx.beginPath();
            ctx.arc(bx + BLOCK_SIZE / 2, by + BLOCK_SIZE / 2, 32, 0, Math.PI * 2);
            ctx.fill();
          } else {
            ctx.fillStyle = "#263042";
            ctx.fillRect(bx + SIDEWALK, by + SIDEWALK, BLOCK_SIZE - SIDEWALK * 2, BLOCK_SIZE - SIDEWALK * 2);
          }
        }
      }

      // Crosswalks at intersections
      ctx.fillStyle = "rgba(226, 232, 240, 0.45)";
      for (const rx of roadCenters) {
        for (const ry of roadCenters) {
          for (let s = -58; s <= 58; s += 18) {
            ctx.fillRect(rx - ROAD_WIDTH / 2 - 22, ry + s - 4, 18, 8);
            ctx.fillRect(rx + ROAD_WIDTH / 2 + 4, ry + s - 4, 18, 8);
            ctx.fillRect(rx + s - 4, ry - ROAD_WIDTH / 2 - 22, 8, 18);
            ctx.fillRect(rx + s - 4, ry + ROAD_WIDTH / 2 + 4, 8, 18);
          }
        }
      }

      // Tire Skid Marks
      ctx.fillStyle = "rgba(10, 14, 22, 0.55)";
      for (const m of game.skidMarks) {
        ctx.fillRect(m.x - 3, m.y - 3, 6, 6);
      }

      // Dynamic Siren Ground Reflections
      if (game.cruiser.sirenOn) {
        const flashRed = Math.sin(game.sirenPhase) > 0;
        const grad = ctx.createRadialGradient(
          game.cruiser.x, game.cruiser.y, 10,
          game.cruiser.x, game.cruiser.y, 175
        );
        if (flashRed) {
          grad.addColorStop(0, "rgba(239, 68, 68, 0.38)");
          grad.addColorStop(1, "rgba(239, 68, 68, 0)");
        } else {
          grad.addColorStop(0, "rgba(59, 130, 246, 0.42)");
          grad.addColorStop(1, "rgba(59, 130, 246, 0)");
        }
        ctx.fillStyle = grad;
        ctx.beginPath();
        ctx.arc(game.cruiser.x, game.cruiser.y, 175, 0, Math.PI * 2);
        ctx.fill();
      }

      // Civilian Traffic
      for (const t of game.traffic) {
        drawCar(t.x, t.y, t.angle, t.w, t.h, t.color, false, false);
      }

      // Police Cruiser
      drawCar(
        game.cruiser.x, game.cruiser.y, game.cruiser.angle,
        game.cruiser.w, game.cruiser.h, "#f8fafc", true, game.cruiser.sirenOn
      );

      // Pedestrians
      for (const ped of game.pedestrians) {
        ctx.fillStyle = ped.color;
        ctx.beginPath();
        ctx.arc(ped.x, ped.y, 6, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = "#1e293b";
        ctx.beginPath();
        ctx.arc(ped.x, ped.y, 3.2, 0, Math.PI * 2);
        ctx.fill();
      }

      // Suspects
      for (const s of game.suspects) {
        if (s.arrested) continue;
        if (s.kind === "car") {
          drawCar(s.x, s.y, s.angle, 28, 50, s.color, false, false);
          // Health bar above suspect vehicle
          const pct = clamp(s.hp / s.maxHp, 0, 1);
          ctx.fillStyle = "rgba(0,0,0,0.6)";
          ctx.fillRect(s.x - 22, s.y - 36, 44, 6);
          ctx.fillStyle = pct > 0.4 ? "#f59e0b" : "#ef4444";
          ctx.fillRect(s.x - 21, s.y - 35, 42 * pct, 4);
        } else {
          // Fleeing on-foot suspect
          ctx.fillStyle = s.stunned > 0 ? "#38bdf8" : "#ef4444";
          ctx.beginPath();
          ctx.arc(s.x, s.y, 9, 0, Math.PI * 2);
          ctx.fill();
          ctx.strokeStyle = "#fff";
          ctx.lineWidth = 2;
          ctx.stroke();
          if (s.stunned > 0) {
            ctx.strokeStyle = "#bae6fd";
            ctx.beginPath();
            ctx.arc(s.x, s.y, 15 + Math.sin(game.time * 25) * 3, 0, Math.PI * 2);
            ctx.stroke();
          }
        }
      }

      // On-Foot Player Officer
      if (!game.player.inCar) {
        const p = game.player;
        ctx.save();
        ctx.translate(p.x, p.y);
        ctx.rotate(p.angle);
        // Shadow
        ctx.fillStyle = "rgba(0,0,0,0.35)";
        ctx.beginPath(); ctx.ellipse(2, 3, 10, 12, 0, 0, Math.PI * 2); ctx.fill();
        // Shoulders (Navy uniform)
        ctx.fillStyle = "#1e3a8a";
        ctx.beginPath(); ctx.roundRect(-7, -11, 14, 22, 6); ctx.fill();
        // Head & police cap
        ctx.fillStyle = "#fde68a";
        ctx.beginPath(); ctx.arc(1, 0, 6, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = "#0f172a";
        ctx.beginPath(); ctx.arc(-1, 0, 6.2, Math.PI * 0.5, Math.PI * 1.5); ctx.fill();
        // Taser arm
        ctx.fillStyle = "#facc15";
        ctx.fillRect(6, 5, 10, 3.5);
        ctx.restore();
      }

      // Taser Bolts
      for (const b of game.taserBolts) {
        ctx.strokeStyle = "#7dd3fc";
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(b.x1, b.y1);
        const midX = (b.x1 + b.x2) / 2 + (Math.random() - 0.5) * 18;
        const midY = (b.y1 + b.y2) / 2 + (Math.random() - 0.5) * 18;
        ctx.lineTo(midX, midY);
        ctx.lineTo(b.x2, b.y2);
        ctx.stroke();
      }

      // Particles
      for (const pt of game.particles) {
        ctx.globalAlpha = clamp(pt.life / pt.maxLife, 0, 1);
        ctx.fillStyle = pt.color;
        ctx.beginPath();
        ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.globalAlpha = 1;

      // Park Trees
      for (const tr of trees) {
        ctx.fillStyle = "rgba(0,0,0,0.3)";
        ctx.beginPath(); ctx.arc(tr.x + 6, tr.y + 8, tr.r, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = "#166534";
        ctx.beginPath(); ctx.arc(tr.x, tr.y, tr.r, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = "#15803d";
        ctx.beginPath(); ctx.arc(tr.x - 4, tr.y - 4, tr.r * 0.68, 0, Math.PI * 2); ctx.fill();
      }

      // Pseudo-3D Parallax Buildings!
      for (const b of buildings) {
        const cx = b.x + b.w / 2;
        const cy = b.y + b.h / 2;
        const px = (cx - game.camX) * (b.height * 0.0022);
        const py = (cy - game.camY) * (b.height * 0.0022);
        const rx = b.x + px;
        const ry = b.y + py;

        // Ground shadow
        ctx.fillStyle = "rgba(5, 8, 16, 0.55)";
        ctx.fillRect(b.x + 12, b.y + 14, b.w, b.h);

        // Building base walls
        ctx.fillStyle = b.wall;
        ctx.fillRect(b.x, b.y, b.w, b.h);

        // Extruded roof sides (connecting base to shifted roof)
        ctx.fillStyle = b.wall;
        ctx.beginPath();
        ctx.moveTo(b.x, b.y); ctx.lineTo(rx, ry);
        ctx.lineTo(rx + b.w, ry); ctx.lineTo(b.x + b.w, b.y);
        ctx.closePath(); ctx.fill();

        ctx.beginPath();
        ctx.moveTo(b.x, b.y + b.h); ctx.lineTo(rx, ry + b.h);
        ctx.lineTo(rx + b.w, ry + b.h); ctx.lineTo(b.x + b.w, b.y + b.h);
        ctx.closePath(); ctx.fill();

        ctx.beginPath();
        ctx.moveTo(b.x, b.y); ctx.lineTo(rx, ry);
        ctx.lineTo(rx, ry + b.h); ctx.lineTo(b.x, b.y + b.h);
        ctx.closePath(); ctx.fill();

        ctx.beginPath();
        ctx.moveTo(b.x + b.w, b.y); ctx.lineTo(rx + b.w, ry);
        ctx.lineTo(rx + b.w, ry + b.h); ctx.lineTo(b.x + b.w, b.y + b.h);
        ctx.closePath(); ctx.fill();

        // Roof surface
        ctx.fillStyle = b.roof;
        ctx.fillRect(rx, ry, b.w, b.h);
        ctx.strokeStyle = "rgba(255,255,255,0.09)";
        ctx.lineWidth = 2;
        ctx.strokeRect(rx, ry, b.w, b.h);

        // Subtle rooftop AC/details
        ctx.fillStyle = "rgba(15,23,42,0.45)";
        ctx.fillRect(rx + 16, ry + 16, 28, 20);
        if (b.hasSign) {
          ctx.fillStyle = b.accent;
          ctx.fillRect(rx + 14, ry + b.h - 10, 46, 4);
        }
      }

      // Warm Streetlight Glow Pools
      for (const sl of streetlights) {
        const g = ctx.createRadialGradient(sl.x, sl.y, 2, sl.x, sl.y, 52);
        g.addColorStop(0, "rgba(253, 224, 71, 0.22)");
        g.addColorStop(1, "rgba(253, 224, 71, 0)");
        ctx.fillStyle = g;
        ctx.beginPath();
        ctx.arc(sl.x, sl.y, 52, 0, Math.PI * 2);
        ctx.fill();
      }

      // Floating world-space texts
      ctx.font = "900 13px 'JetBrains Mono', monospace";
      ctx.textAlign = "center";
      for (const ft of game.floatingTexts) {
        ctx.globalAlpha = clamp(ft.life / ft.maxLife, 0, 1);
        ctx.fillStyle = ft.color;
        ctx.fillText(ft.text, ft.x, ft.y);
      }
      ctx.globalAlpha = 1;

      // Contextual Enter Car Prompt
      if (!game.player.inCar && dist(game.player.x, game.player.y, game.cruiser.x, game.cruiser.y) < 78) {
        ctx.fillStyle = "rgba(15,23,42,0.85)";
        ctx.fillRect(game.cruiser.x - 42, game.cruiser.y - 46, 84, 20);
        ctx.fillStyle = "#e2e8f0";
        ctx.font = "700 11px 'JetBrains Mono', monospace";
        ctx.fillText("[F] ENTER", game.cruiser.x, game.cruiser.y - 32);
      }

      // Directional Waypoint Arrow toward Active Suspect
      if (game.suspects.length > 0 && !game.suspects[0].arrested) {
        const s = game.suspects[0];
        const ang = Math.atan2(s.y - game.player.y, s.x - game.player.x);
        const ax = game.player.x + Math.cos(ang) * 76;
        const ay = game.player.y + Math.sin(ang) * 76;
        ctx.save();
        ctx.translate(ax, ay);
        ctx.rotate(ang);
        ctx.fillStyle = Math.sin(game.sirenPhase) > 0 ? "#ef4444" : "#3b82f6";
        ctx.beginPath();
        ctx.moveTo(12, 0); ctx.lineTo(-8, -7); ctx.lineTo(-4, 0); ctx.lineTo(-8, 7);
        ctx.closePath();
        ctx.fill();
        ctx.restore();
      }

      ctx.restore(); // end world transform
      ctx.restore(); // end dpr scale

      renderMinimap();
    }

    function drawCar(x, y, angle, w, h, color, isPolice, sirenOn) {
      ctx.save();
      ctx.translate(x, y);
      ctx.rotate(angle);

      // Headlight cones
      const hg = ctx.createLinearGradient(h / 2, 0, h / 2 + 125, 0);
      hg.addColorStop(0, "rgba(254, 249, 195, 0.34)");
      hg.addColorStop(1, "rgba(254, 249, 195, 0)");
      ctx.fillStyle = hg;
      ctx.beginPath();
      ctx.moveTo(h / 2 - 2, -w / 2 + 3);
      ctx.lineTo(h / 2 + 125, -w * 1.45);
      ctx.lineTo(h / 2 + 125, w * 1.45);
      ctx.lineTo(h / 2 - 2, w / 2 - 3);
      ctx.closePath();
      ctx.fill();

      // Drop shadow
      ctx.fillStyle = "rgba(0, 0, 0, 0.45)";
      ctx.beginPath();
      ctx.roundRect(-h / 2 + 3, -w / 2 + 4, h, w, 6);
      ctx.fill();

      // Body
      ctx.fillStyle = color;
      ctx.beginPath();
      ctx.roundRect(-h / 2, -w / 2, h, w, 6);
      ctx.fill();

      if (isPolice) {
        // Black hood & trunk panels for iconic cruiser look
        ctx.fillStyle = "#0f172a";
        ctx.fillRect(-h / 2 + 1, -w / 2 + 1, 13, w - 2);
        ctx.fillRect(h / 2 - 15, -w / 2 + 1, 14, w - 2);
      }

      // Windshield & rear glass
      ctx.fillStyle = "#0f172a";
      ctx.fillRect(-9, -w / 2 + 4, 21, w - 8);
      ctx.fillStyle = "#334155";
      ctx.fillRect(-4, -w / 2 + 5, 11, w - 10);

      // Taillights
      ctx.fillStyle = "#ef4444";
      ctx.fillRect(-h / 2, -w / 2 + 2, 3, 6);
      ctx.fillRect(-h / 2, w / 2 - 8, 3, 6);

      // Lightbar on police cruiser
      if (isPolice) {
        const redOn = sirenOn && Math.sin(game.sirenPhase) > 0;
        const blueOn = sirenOn && !redOn;
        ctx.fillStyle = redOn ? "#ff2a2a" : "#7f1d1d";
        ctx.fillRect(-2, -w / 2 + 4, 5, 9);
        ctx.fillStyle = blueOn ? "#38bdf8" : "#1e3a8a";
        ctx.fillRect(-2, 1, 5, 9);
      }

      ctx.restore();
    }

    function renderMinimap() {
      const mw = miniCanvas.width;
      const mh = miniCanvas.height;
      const s = mw / WORLD_SIZE;

      mctx.fillStyle = "#0f172a";
      mctx.fillRect(0, 0, mw, mh);

      // Roads
      mctx.fillStyle = "#334155";
      for (const rc of roadCenters) {
        mctx.fillRect(0, (rc - ROAD_WIDTH / 2) * s, mw, ROAD_WIDTH * s);
        mctx.fillRect((rc - ROAD_WIDTH / 2) * s, 0, ROAD_WIDTH * s, mh);
      }

      // Civilian traffic dots
      mctx.fillStyle = "#94a3b8";
      for (const t of game.traffic) {
        mctx.fillRect(t.x * s - 1.5, t.y * s - 1.5, 3, 3);
      }

      // Active suspect blip
      for (const sp of game.suspects) {
        if (sp.arrested) continue;
        mctx.fillStyle = Math.sin(game.sirenPhase) > 0 ? "#ef4444" : "#3b82f6";
        mctx.beginPath();
        mctx.arc(sp.x * s, sp.y * s, 5, 0, Math.PI * 2);
        mctx.fill();
      }

      // Player dot
      mctx.fillStyle = "#38bdf8";
      mctx.beginPath();
      mctx.arc(game.player.x * s, game.player.y * s, 4, 0, Math.PI * 2);
      mctx.fill();
      mctx.strokeStyle = "#fff";
      mctx.lineWidth = 1.5;
      mctx.stroke();
    }

    // =========================================================================
    // 10. MAIN LOOP & START
    // =========================================================================
    let lastTime = performance.now();
    function loop(now) {
      const dt = Math.min(0.05, (now - lastTime) / 1000);
      lastTime = now;
      update(dt);
      render();
      requestAnimationFrame(loop);
    }

    document.getElementById("startBtn").addEventListener("click", () => {
      AudioSys.init();
      game.started = true;
      document.getElementById("startOverlay").classList.add("hidden");
      document.getElementById("hud").classList.remove("hidden");
      game.cruiser.sirenOn = true;
      spawnCallout();
    });

    window.onload = () => {
      requestAnimationFrame(loop);
    };
  })();
  </script>
</body>
</html>
