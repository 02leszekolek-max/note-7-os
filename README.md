# note-7-os
os made by ai
<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>Symulator Temperatury Samsunga Galaxy Note 7</title>
<style>
  :root {
    --bg-outer: #0b0e14;
    --panel-bg: #131824;
    --panel-border: #252e42;
    --text-main: #eef2f7;
    --text-muted: #9aa7bd;
    --accent: #3b82f6;
  }

  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
    user-select: none;
  }

  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    background: var(--bg-outer);
    color: var(--text-main);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans", sans-serif;
    overflow-x: hidden;
  }

  .app-wrap {
    min-height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    padding: 12px;
    gap: 12px;
  }

  .controls-bar {
    width: 100%;
    max-width: 440px;
    background: var(--panel-bg);
    border: 1px solid var(--panel-border);
    border-radius: 10px;
    padding: 10px 12px;
    display: flex;
    flex-direction: column;
    gap: 8px;
    z-index: 50;
  }

  .temp-header {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 8px;
  }

  .temp-readout {
    font-size: 20px;
    font-weight: 700;
    letter-spacing: 0.3px;
    font-variant-numeric: tabular-nums;
  }

  .kelvin-readout {
    font-size: 12px;
    color: var(--text-muted);
    font-variant-numeric: tabular-nums;
  }

  .slider-row {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  input[type="range"] {
    -webkit-appearance: none;
    appearance: none;
    flex: 1;
    min-width: 0;
    height: 28px;
    background: transparent;
    cursor: pointer;
    margin: 0;
  }
  input[type="range"]::-webkit-slider-runnable-track {
    height: 10px;
    border-radius: 6px;
    background: linear-gradient(90deg, #60a5fa 0%, #38bdf8 35%, #22c55e 66%, #f59e0b 80%, #ef4444 100%);
  }
  input[type="range"]::-moz-range-track {
    height: 10px;
    border-radius: 6px;
    background: linear-gradient(90deg, #60a5fa 0%, #38bdf8 35%, #22c55e 66%, #f59e0b 80%, #ef4444 100%);
  }
  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 26px;
    height: 26px;
    margin-top: -8px;
    border-radius: 50%;
    background: #ffffff;
    border: 3px solid #3b82f6;
    box-shadow: 0 1px 6px rgba(0, 0, 0, 0.6);
  }
  input[type="range"]::-moz-range-thumb {
    width: 20px;
    height: 20px;
    border-radius: 50%;
    background: #ffffff;
    border: 3px solid #3b82f6;
  }
  .step-btn {
    width: 34px;
    height: 30px;
    font-size: 16px;
    padding: 0;
    flex-shrink: 0;
  }
  .phone-slider-box {
    position: absolute;
    left: 8px;
    right: 8px;
    top: 24px;
    z-index: 3;
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 2px 8px;
    border-radius: 14px;
    background: rgba(0, 0, 0, 0.45);
    font-size: 12px;
    font-weight: 700;
  }
  .phone-slider-box .pt-label {
    min-width: 42px;
    text-align: right;
    font-variant-numeric: tabular-nums;
  }
  .controls-bar {
    position: sticky;
    top: 6px;
  }

  .btn-row {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 6px;
  }

  button {
    background: #1d2638;
    color: var(--text-main);
    border: 1px solid #303d57;
    border-radius: 7px;
    padding: 6px 8px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
  }

  button:hover {
    background: #27344d;
  }

  button.danger-btn {
    background: #3a161b;
    border-color: #7f1d1d;
    color: #fecaca;
  }

  button.danger-btn:hover {
    background: #521c24;
  }

  button.cold-btn {
    background: #102a3c;
    border-color: #1d4ed8;
    color: #bae6fd;
  }

  button.cold-btn:hover {
    background: #163a52;
  }

  .phone-stage {
    position: relative;
    width: 100%;
    max-width: 390px;
    aspect-ratio: 9 / 17.5;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .note7-frame {
    position: relative;
    width: 100%;
    height: 100%;
    background: #11151d;
    border-radius: 10px;
    border: 2px solid #394458;
    padding: 10px 6px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    box-shadow: inset 3px 0 0 rgba(200, 225, 255, 0.14), inset -3px 0 0 rgba(200, 225, 255, 0.14);
    overflow: hidden;
  }

  .top-bezel {
    height: 18px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    flex-shrink: 0;
  }

  .speaker-slot {
    width: 44px;
    height: 4px;
    border-radius: 2px;
    background: #2b3342;
  }

  .sensor-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: #1e293b;
    border: 1px solid #475569;
  }

  .screen-wrap {
    position: relative;
    flex: 1;
    width: 100%;
    border-radius: 6px;
    overflow: hidden;
    background: #04060b;
    touch-action: none;
  }

  canvas.layer-canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    display: block;
  }

  #bgCanvas { z-index: 1; }
  #uiCanvas { z-index: 2; cursor: pointer; }
  #fxCanvas { z-index: 3; pointer-events: none; }

  .app-modal {
    position: absolute;
    inset: 0;
    z-index: 4;
    background: #0b101b;
    display: none;
    flex-direction: column;
  }

  .app-modal.open {
    display: flex;
  }

  .app-topbar {
    height: 38px;
    padding: 0 10px;
    background: #141c2d;
    border-bottom: 1px solid #26324a;
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 13px;
    font-weight: 700;
    flex-shrink: 0;
  }

  .app-body {
    flex: 1;
    padding: 10px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 10px;
    font-size: 12.5px;
  }

  .card {
    background: #131b2c;
    border: 1px solid #25324c;
    border-radius: 8px;
    padding: 10px;
  }

  .row-flex {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    align-items: center;
  }

  .game-arena {
    position: relative;
    width: 100%;
    height: 250px;
    background: #070b14;
    border: 1px solid #293856;
    border-radius: 8px;
    overflow: hidden;
    touch-action: none;
  }

  #gameCanvas {
    width: 100%;
    height: 100%;
    display: block;
  }

  .nav-bar {
    height: 46px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 14px;
    flex-shrink: 0;
  }

  .nav-btn {
    width: 56px;
    height: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: transparent;
    border: none;
    padding: 0;
    border-radius: 8px;
    color: #7d8aa3;
  }

  .nav-btn svg {
    width: 22px;
    height: 22px;
    stroke: currentColor;
    fill: none;
    stroke-width: 1.8;
    stroke-linecap: round;
    stroke-linejoin: round;
  }

  .nav-btn:active {
    color: #dbeafe;
    background: rgba(255, 255, 255, 0.08);
  }

  .nav-btn.home-btn {
    width: 62px;
    height: 26px;
    border-radius: 14px;
    border: 2px solid #4a566e;
    background: linear-gradient(180deg, #232b3c, #141a26);
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.12), 0 1px 4px rgba(0, 0, 0, 0.6);
  }

  .nav-btn.home-btn:active {
    background: linear-gradient(180deg, #2f394f, #1b2333);
    border-color: #7d8aa3;
  }


  .app-light {
    position: relative;
    margin: -10px;
    flex: 1;
    min-height: 0;
    background: #ffffff;
    color: #1f2937;
    display: flex;
    flex-direction: column;
    user-select: none;
  }
  .app-light button {
    background: transparent;
    border: none;
    color: inherit;
    font-family: inherit;
  }
  .app-light button:hover { background: transparent; }

  .dial-tabs { display: flex; border-bottom: 1px solid #e5e7eb; flex-shrink: 0; }
  .dial-tab { flex: 1; padding: 9px 0; font-size: 12px; font-weight: 700; color: #9ca3af; border-bottom: 3px solid transparent !important; border-radius: 0 !important; }
  .dial-tab.active { color: #16a34a; border-bottom-color: #16a34a !important; }
  .dial-display { height: 54px; display: flex; align-items: center; justify-content: center; position: relative; font-size: 28px; font-weight: 300; letter-spacing: 1px; color: #111827; flex-shrink: 0; }
  .dial-del { position: absolute; right: 10px; top: 12px; width: 34px; height: 30px; color: #6b7280; font-size: 18px; }
  .dial-name { font-size: 11px; color: #16a34a; text-align: center; height: 14px; flex-shrink: 0; }
  .dial-pad { display: grid; grid-template-columns: repeat(3, 1fr); padding: 4px 18px 0; flex-shrink: 0; }
  .dial-key { height: 50px; display: flex; flex-direction: column; align-items: center; justify-content: center; border-radius: 10px !important; }
  .dial-key:active { background: #eef2f7 !important; }
  .dial-key b { font-size: 22px; font-weight: 400; line-height: 1; }
  .dial-key small { font-size: 8px; letter-spacing: 1.5px; color: #9ca3af; height: 10px; line-height: 10px; }
  .dial-call-row { display: flex; justify-content: center; padding: 6px 0 8px; flex-shrink: 0; }
  .call-btn { width: 54px; height: 54px; border-radius: 50% !important; background: #22c55e !important; box-shadow: 0 3px 8px rgba(34, 197, 94, 0.45); display: flex; align-items: center; justify-content: center; }
  .call-btn svg, .end-btn svg { width: 24px; height: 24px; fill: #fff; }
  .list-row { display: flex; align-items: center; gap: 10px; padding: 9px 14px; border-bottom: 1px solid #f1f5f9; width: 100%; text-align: left; }
  .list-row:active { background: #f3f4f6 !important; }
  .avatar { width: 34px; height: 34px; border-radius: 50%; color: #fff; display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 14px; flex-shrink: 0; }
  .list-sub { font-size: 11px; color: #9ca3af; }
  .list-sub.miss { color: #ef4444; }
  .call-screen { position: absolute; inset: 0; z-index: 5; background: linear-gradient(180deg, #1e3a5f, #0b1220); color: #fff; display: none; flex-direction: column; align-items: center; padding-top: 44px; }
  .call-screen.show { display: flex; }
  .call-screen .avatar { width: 76px; height: 76px; font-size: 30px; margin-bottom: 14px; }
  .end-btn { margin-top: auto; margin-bottom: 40px; width: 60px; height: 60px; border-radius: 50% !important; background: #ef4444 !important; display: flex; align-items: center; justify-content: center; }
  .end-btn svg { transform: rotate(135deg); }

  .calc-wrap { position: relative; margin: -10px; flex: 1; min-height: 0; display: flex; flex-direction: column; background: #f3f4f6; user-select: none; }
  .calc-display { flex: 1; min-height: 90px; padding: 10px 16px 8px; display: flex; flex-direction: column; justify-content: flex-end; align-items: flex-end; background: #f3f4f6; color: #111827; overflow: hidden; }
  .calc-prev { font-size: 14px; color: #9ca3af; min-height: 18px; }
  .calc-main { font-weight: 300; line-height: 1.1; word-break: break-all; text-align: right; }
  .calc-keys { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1px; background: #e5e7eb; flex-shrink: 0; }
  .calc-key { height: 54px; background: #ffffff !important; border: none !important; border-radius: 0 !important; font-size: 22px; color: #1f2937; display: flex; align-items: center; justify-content: center; }
  .calc-key:active { background: #e5e7eb !important; }
  .calc-key.op { color: #0d9488; font-size: 26px; }
  .calc-key.fn { color: #f97316; font-size: 18px; font-weight: 600; }
  .calc-key.eq { background: #0d9488 !important; color: #ffffff; font-size: 26px; }
  .calc-key.eq:active { background: #0f766e !important; }
</style>
</head>
<body>
<div class="app-wrap">
  <div class="controls-bar">
    <div class="temp-header">
      <div class="temp-readout" id="tempLabel">20°C</div>
      <div class="kelvin-readout" id="kelvinLabel">293.15 K • Stan normalny</div>
    </div>
    <div class="slider-row">
      <button type="button" class="step-btn" id="btnMinus" aria-label="Zmniejsz temperaturę">−</button>
      <input id="tempSlider" type="range" min="-273" max="150" step="1" value="20" aria-label="Temperatura" />
      <button type="button" class="step-btn" id="btnPlus" aria-label="Zwiększ temperaturę">+</button>
    </div>
    <div class="btn-row">
      <button type="button" class="cold-btn" id="btnZeroK">-273°C (0 K)</button>
      <button type="button" id="btnReset">Reset 20°C</button>
      <button type="button" class="danger-btn" id="btnHot95">95°C Krytyczne</button>
      <button type="button" class="danger-btn" id="btnBoom125">125°C Rozpad</button>
    </div>
  </div>

  <div class="phone-stage">
    <div class="note7-frame" id="phoneFrame">
      <div class="top-bezel">
        <div class="sensor-dot"></div>
        <div class="speaker-slot"></div>
        <div class="sensor-dot"></div>
      </div>

      <div class="screen-wrap" id="screenWrap">
        <canvas id="bgCanvas" class="layer-canvas"></canvas>
        <canvas id="uiCanvas" class="layer-canvas"></canvas>
        <canvas id="fxCanvas" class="layer-canvas"></canvas>
        <div class="phone-slider-box" id="phoneSliderBox">
          <span>🌡</span>
          <input id="phoneSlider" type="range" min="-273" max="150" step="1" value="20" aria-label="Temperatura w telefonie" />
          <span class="pt-label" id="phoneTempLabel">20°</span>
        </div>

        <div class="app-modal" id="appModal">
          <div class="app-topbar">
            <span id="modalTitle">Aplikacja</span>
            <button type="button" id="closeModalBtn">Zamknij</button>
          </div>
          <div class="app-body" id="modalBody"></div>
        </div>
      </div>

      <div class="nav-bar">
        <button type="button" class="nav-btn" id="navRecents" title="Ostatnie" aria-label="Ostatnie aplikacje">
          <svg viewBox="0 0 24 24"><path d="M4 8h13M14 5l3 3-3 3"/><path d="M20 16H7M10 13l-3 3 3 3"/></svg>
        </button>
        <button type="button" class="nav-btn home-btn" id="navHome" title="Home" aria-label="Przycisk Home"></button>
        <button type="button" class="nav-btn" id="navBack" title="Wstecz" aria-label="Wstecz">
          <svg viewBox="0 0 24 24"><path d="M20 6v7a3 3 0 0 1-3 3H5M9 11l-5 5 5 5"/></svg>
        </button>
      </div>
    </div>
  </div>
</div>

<script>
(() => {
  const bgCanvas = document.getElementById('bgCanvas');
  const uiCanvas = document.getElementById('uiCanvas');
  const fxCanvas = document.getElementById('fxCanvas');
  const bgCtx = bgCanvas.getContext('2d');
  const uiCtx = uiCanvas.getContext('2d');
  const fxCtx = fxCanvas.getContext('2d');

  const screenWrap = document.getElementById('screenWrap');
  const phoneFrame = document.getElementById('phoneFrame');
  const tempSlider = document.getElementById('tempSlider');
  const phoneSlider = document.getElementById('phoneSlider');
  const phoneTempLabel = document.getElementById('phoneTempLabel');
  const tempLabel = document.getElementById('tempLabel');
  const kelvinLabel = document.getElementById('kelvinLabel');
  const appModal = document.getElementById('appModal');
  const modalTitle = document.getElementById('modalTitle');
  const modalBody = document.getElementById('modalBody');

  const state = {
    temp: 20,
    locked: true,
    page: 0,
    dragStartX: null,
    dragStartY: null,
    dragDeltaY: 0,
    isDraggingLock: false,
    shattered: false,
    shatterTriggeredForHighTemp: false,
    pieces: [],
    sparks: [],
    smokes: [],
    shockwaves: [],
    flashAlpha: 0,
    shakePower: 0,
    nekoCount: 0,
    notes: [
      'Sprawdzić temperaturę rdzenia przed dłuższą grą.',
      'Rysik S-Pen gotowy do notatek.'
    ],
    calcExpr: '0',
    audioCtx: null,
    hitTargets: [],
    gameLoopId: null
  };

  const APPS = [
    { id: 'phone', name: 'Telefon', tile: '#4cc95e', accent: '#ffffff', symbol: 'phone' },
    { id: 'messages', name: 'Wiadomości', tile: '#f6a53b', accent: '#ffffff', symbol: 'msg' },
    { id: 'game3d', name: 'Gra 3D', tile: '#7a6cf0', accent: '#ffffff', symbol: 'game' },
    { id: 'emulator', name: 'Emulator', tile: '#f8fafc', accent: '#16a34a', symbol: 'emu' },
    { id: 'camera', name: 'Aparat', tile: '#6b7280', accent: '#ffffff', symbol: 'cam' },
    { id: 'gallery', name: 'Galeria', tile: '#f8fafc', accent: '#f5b82e', symbol: 'gal' },
    { id: 'settings', name: 'Ustawienia', tile: '#f8fafc', accent: '#3b6fd8', symbol: 'set' },
    { id: 'calendar', name: 'Kalendarz', tile: '#2fb5c4', accent: '#ffffff', symbol: 'cal' },
    { id: 'calc', name: 'Kalkulator', tile: '#6cc644', accent: '#ffffff', symbol: 'calc' },
    { id: 'notes', name: 'Notatki', tile: '#f0623f', accent: '#ffffff', symbol: 'notes' },
    { id: 'clock', name: 'Zegar', tile: '#f8fafc', accent: '#374151', symbol: 'clock' },
    { id: 'browser', name: 'Internet', tile: '#f8fafc', accent: '#4285f4', symbol: 'web' },
    { id: 'google', name: 'Google', tile: '#f8fafc', accent: '#4285f4', symbol: 'goog' }
  ];

  function playExplosionSound() {
    try {
      const AudioContext = window.AudioContext || window.webkitAudioContext;
      if (!AudioContext) return;
      if (!state.audioCtx) state.audioCtx = new AudioContext();
      if (state.audioCtx.state === 'suspended') state.audioCtx.resume();

      const ctx = state.audioCtx;
      const now = ctx.currentTime;

      const osc = ctx.createOscillator();
      const oscGain = ctx.createGain();
      osc.type = 'sawtooth';
      osc.frequency.setValueAtTime(135, now);
      osc.frequency.exponentialRampToValueAtTime(28, now + 0.65);
      oscGain.gain.setValueAtTime(0.32, now);
      oscGain.gain.exponentialRampToValueAtTime(0.001, now + 0.7);
      osc.connect(oscGain).connect(ctx.destination);
      osc.start(now);
      osc.stop(now + 0.72);

      const bufferSize = Math.floor(ctx.sampleRate * 0.55);
      const buffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
      const data = buffer.getChannelData(0);
      for (let i = 0; i < bufferSize; i++) {
        data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (ctx.sampleRate * 0.16));
      }
      const noise = ctx.createBufferSource();
      noise.buffer = buffer;
      const filter = ctx.createBiquadFilter();
      filter.type = 'lowpass';
      filter.frequency.setValueAtTime(1400, now);
      filter.frequency.exponentialRampToValueAtTime(160, now + 0.55);

      const nGain = ctx.createGain();
      nGain.gain.setValueAtTime(0.35, now);
      nGain.gain.exponentialRampToValueAtTime(0.001, now + 0.55);

      noise.connect(filter).connect(nGain).connect(ctx.destination);
      noise.start(now);
    } catch (_) {}
  }

  function resizeCanvases() {
    const rect = screenWrap.getBoundingClientRect();
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    const w = Math.max(200, Math.floor(rect.width));
    const h = Math.max(320, Math.floor(rect.height));

    [bgCanvas, uiCanvas, fxCanvas].forEach((c) => {
      c.width = Math.floor(w * dpr);
      c.height = Math.floor(h * dpr);
      const ctx = c.getContext('2d');
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    });
  }

  function getLogicalSize() {
    const rect = screenWrap.getBoundingClientRect();
    return { width: rect.width, height: rect.height };
  }

  function drawSquirclePath(ctx, x, y, size, radius) {
    const r = Math.min(radius, size * 0.45);
    ctx.beginPath();
    ctx.moveTo(x + r, y);
    ctx.lineTo(x + size - r, y);
    ctx.quadraticCurveTo(x + size, y, x + size, y + r);
    ctx.lineTo(x + size, y + size - r);
    ctx.quadraticCurveTo(x + size, y + size, x + size - r, y + size);
    ctx.lineTo(x + r, y + size);
    ctx.quadraticCurveTo(x, y + size, x, y + size - r);
    ctx.lineTo(x, y + r);
    ctx.quadraticCurveTo(x, y, x + r, y);
    ctx.closePath();
  }

  function drawIconSymbol(ctx, app, x, y, size) {
    const cx = x + size * 0.5;
    const cy = y + size * 0.5;
    const s = size * 0.26;
    ctx.save();
    ctx.strokeStyle = app.accent;
    ctx.fillStyle = app.accent;
    ctx.lineWidth = Math.max(2, size * 0.06);
    ctx.lineCap = 'round';
    ctx.lineJoin = 'round';
    switch (app.symbol) {
      case 'phone': {
        ctx.beginPath();
        ctx.moveTo(cx - s * 0.75, cy - s * 0.55);
        ctx.quadraticCurveTo(cx - s * 0.9, cy + s * 0.5, cx + s * 0.2, cy + s * 0.9);
        ctx.lineTo(cx + s * 0.75, cy + s * 0.5);
        ctx.lineTo(cx + s * 0.3, cy + s * 0.1);
        ctx.lineTo(cx, cy + s * 0.3);
        ctx.quadraticCurveTo(cx - s * 0.35, cy + s * 0.05, cx - s * 0.3, cy - s * 0.3);
        ctx.lineTo(cx - s * 0.1, cy - s * 0.6);
        ctx.lineTo(cx - s * 0.45, cy - s * 0.95);
        ctx.closePath();
        ctx.fill();
        break;
      }
      case 'msg': {
        ctx.beginPath();
        ctx.roundRect(cx - s * 1.05, cy - s * 0.8, s * 2.1, s * 1.5, 6);
        ctx.fill();
        ctx.beginPath();
        ctx.moveTo(cx - s * 0.5, cy + s * 0.6);
        ctx.lineTo(cx - s * 0.7, cy + s * 1.1);
        ctx.lineTo(cx - s * 0.05, cy + s * 0.65);
        ctx.fill();
        ctx.fillStyle = app.tile;
        for (let i = -1; i <= 1; i++) {
          ctx.beginPath();
          ctx.arc(cx + i * s * 0.55, cy - s * 0.05, Math.max(1.6, size * 0.04), 0, Math.PI * 2);
          ctx.fill();
        }
        break;
      }
      case 'game': {
        ctx.beginPath();
        ctx.arc(cx, cy, s * 1.05, 0, Math.PI * 2);
        ctx.stroke();
        ctx.beginPath();
        ctx.moveTo(cx - s * 0.4, cy + s * 0.4);
        ctx.lineTo(cx + s * 0.45, cy - s * 0.45);
        ctx.moveTo(cx + s * 0.45, cy - s * 0.45);
        ctx.lineTo(cx - s * 0.05, cy - s * 0.45);
        ctx.moveTo(cx + s * 0.45, cy - s * 0.45);
        ctx.lineTo(cx + s * 0.45, cy + s * 0.05);
        ctx.stroke();
        break;
      }
      case 'emu': {
        const L = s * 0.95;
        const tri = (c, p) => {
          ctx.fillStyle = c;
          ctx.beginPath();
          p.forEach((q, i) => (i ? ctx.lineTo(cx + q[0] * L, cy + q[1] * L) : ctx.moveTo(cx + q[0] * L, cy + q[1] * L)));
          ctx.closePath();
          ctx.fill();
        };
        tri('#00b0ff', [[-0.7, -1], [0.1, 0], [-0.7, 1]]);
        tri('#00c853', [[-0.7, -1], [0.9, -0.1], [0.1, 0]]);
        tri('#ffc107', [[0.9, -0.1], [0.9, 0.1], [0.1, 0]]);
        tri('#f44336', [[-0.7, 1], [0.9, 0.1], [0.1, 0]]);
        break;
      }
      case 'cam': {
        ctx.beginPath();
        ctx.roundRect(cx - s * 1.0, cy - s * 0.6, s * 2.0, s * 1.4, 5);
        ctx.stroke();
        ctx.beginPath();
        ctx.moveTo(cx - s * 0.4, cy - s * 0.6);
        ctx.lineTo(cx - s * 0.2, cy - s * 0.95);
        ctx.lineTo(cx + s * 0.2, cy - s * 0.95);
        ctx.lineTo(cx + s * 0.4, cy - s * 0.6);
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(cx, cy + s * 0.1, s * 0.42, 0, Math.PI * 2);
        ctx.stroke();
        break;
      }
      case 'gal': {
        for (let i = 0; i < 6; i++) {
          const ang = (i / 6) * Math.PI * 2;
          ctx.beginPath();
          ctx.arc(cx + Math.cos(ang) * s * 0.55, cy + Math.sin(ang) * s * 0.55, s * 0.5, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.fillStyle = '#f8fafc';
        ctx.beginPath();
        ctx.arc(cx, cy, s * 0.28, 0, Math.PI * 2);
        ctx.fill();
        break;
      }
      case 'set': {
        ctx.beginPath();
        for (let i = 0; i < 8; i++) {
          const ang = (i / 8) * Math.PI * 2;
          ctx.moveTo(cx + Math.cos(ang) * s * 0.75, cy + Math.sin(ang) * s * 0.75);
          ctx.lineTo(cx + Math.cos(ang) * s * 1.1, cy + Math.sin(ang) * s * 1.1);
        }
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(cx, cy, s * 0.75, 0, Math.PI * 2);
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(cx, cy, s * 0.28, 0, Math.PI * 2);
        ctx.stroke();
        break;
      }
      case 'cal': {
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.font = `700 ${Math.max(7, Math.floor(size * 0.15))}px sans-serif`;
        ctx.fillText('PON', cx, cy - size * 0.17);
        ctx.font = `600 ${Math.max(12, Math.floor(size * 0.38))}px sans-serif`;
        ctx.fillText('22', cx, cy + size * 0.1);
        break;
      }
      case 'calc': {
        ctx.beginPath();
        ctx.moveTo(cx - s * 0.9, cy - s * 0.55); ctx.lineTo(cx - s * 0.3, cy - s * 0.55);
        ctx.moveTo(cx - s * 0.6, cy - s * 0.85); ctx.lineTo(cx - s * 0.6, cy - s * 0.25);
        ctx.moveTo(cx + s * 0.3, cy - s * 0.55); ctx.lineTo(cx + s * 0.9, cy - s * 0.55);
        ctx.moveTo(cx - s * 0.9, cy + s * 0.6); ctx.lineTo(cx - s * 0.3, cy + s * 0.6);
        ctx.moveTo(cx + s * 0.35, cy + s * 0.3); ctx.lineTo(cx + s * 0.85, cy + s * 0.85);
        ctx.moveTo(cx + s * 0.85, cy + s * 0.3); ctx.lineTo(cx + s * 0.35, cy + s * 0.85);
        ctx.stroke();
        break;
      }
      case 'notes': {
        ctx.beginPath();
        ctx.roundRect(cx - s * 0.7, cy - s * 0.95, s * 1.4, s * 1.9, 3);
        ctx.stroke();
        ctx.beginPath();
        ctx.moveTo(cx - s * 0.3, cy - s * 0.4); ctx.lineTo(cx + s * 0.3, cy - s * 0.4);
        ctx.moveTo(cx - s * 0.3, cy); ctx.lineTo(cx + s * 0.3, cy);
        ctx.moveTo(cx - s * 0.3, cy + s * 0.4); ctx.lineTo(cx + s * 0.1, cy + s * 0.4);
        ctx.stroke();
        break;
      }
      case 'clock': {
        ctx.beginPath();
        ctx.arc(cx, cy, s * 0.95, 0, Math.PI * 2);
        ctx.stroke();
        ctx.beginPath();
        ctx.moveTo(cx, cy - s * 0.6);
        ctx.lineTo(cx, cy);
        ctx.lineTo(cx + s * 0.45, cy + s * 0.2);
        ctx.stroke();
        break;
      }
      case 'goog': {
        ctx.font = `700 ${Math.floor(size * 0.6)}px sans-serif`;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillStyle = '#4285f4';
        ctx.fillText('G', cx, cy + size * 0.03);
        break;
      }
      case 'web': {
        const cols = ['#ea4335', '#fbbc05', '#34a853'];
        for (let i = 0; i < 3; i++) {
          ctx.beginPath();
          ctx.strokeStyle = cols[i];
          ctx.arc(cx, cy, s * 0.95, -Math.PI / 2 + i * 2.094, -Math.PI / 2 + (i + 1) * 2.094);
          ctx.stroke();
        }
        ctx.fillStyle = '#4285f4';
        ctx.beginPath();
        ctx.arc(cx, cy, s * 0.42, 0, Math.PI * 2);
        ctx.fill();
        break;
      }
      default: break;
    }
    ctx.restore();
  }

  function drawWallpaper(width, height) {
    bgCtx.clearRect(0, 0, width, height);
    bgCtx.fillStyle = '#000000';
    bgCtx.fillRect(0, 0, width, height);

    const th = 0.29;
    const hw = width * 0.029;
    const len = height * 1.6;
    const tops = [];
    for (let i = 0; i < 10; i++) tops.push([width * (0.097 + i * 0.0759), height * 0.255]);
    tops.push([width * 0.816, height * 0.318]);
    tops.push([width * 0.777, height * 0.456]);

    tops.forEach(([tx, ty]) => {
      bgCtx.save();
      bgCtx.translate(tx, ty);
      bgCtx.rotate(th);
      const gr = bgCtx.createLinearGradient(0, 0, 0, height * 0.95);
      gr.addColorStop(0, '#e2aaff');
      gr.addColorStop(0.35, '#a65be6');
      gr.addColorStop(0.7, '#4b1d9c');
      gr.addColorStop(1, '#16165f');
      bgCtx.fillStyle = gr;
      bgCtx.beginPath();
      bgCtx.moveTo(0, 0);
      bgCtx.quadraticCurveTo(hw * 0.9, hw * 1.6, hw, hw * 5);
      bgCtx.lineTo(hw, len);
      bgCtx.lineTo(-hw, len);
      bgCtx.lineTo(-hw, hw * 5);
      bgCtx.quadraticCurveTo(-hw * 0.9, hw * 1.6, 0, 0);
      bgCtx.closePath();
      bgCtx.fill();
      bgCtx.restore();
    });

    if (state.temp < 0) {
      const coldAlpha = Math.min(0.75, (Math.abs(state.temp) / 120) * 0.75);
      bgCtx.fillStyle = `rgba(56, 189, 248, ${coldAlpha.toFixed(3)})`;
      bgCtx.fillRect(0, 0, width, height);
    } else if (state.temp > 35) {
      const heatAlpha = Math.min(0.8, ((state.temp - 35) / 65) * 0.8);
      bgCtx.fillStyle = `rgba(239, 68, 68, ${heatAlpha.toFixed(3)})`;
      bgCtx.fillRect(0, 0, width, height);
    }
  }

  function drawStatusBar(width) {
    uiCtx.save();
    uiCtx.fillStyle = 'rgba(255, 255, 255, 0.92)';
    uiCtx.font = '600 11px sans-serif';
    uiCtx.textBaseline = 'middle';
    uiCtx.textAlign = 'left';
    uiCtx.fillText('11:42', 12, 13);

    uiCtx.textAlign = 'right';
    uiCtx.fillText(`${state.temp}°C  •  88%`, width - 12, 13);
    uiCtx.restore();
  }

  function drawSquircleCard(app, x, y, size, label) {
    uiCtx.save();
    uiCtx.shadowColor = 'rgba(0, 0, 0, 0.35)';
    uiCtx.shadowBlur = 6;
    uiCtx.shadowOffsetY = 2;
    drawSquirclePath(uiCtx, x, y, size, size * 0.34);
    uiCtx.fillStyle = app.tile || '#f8fafc';
    uiCtx.fill();
    uiCtx.restore();

    drawIconSymbol(uiCtx, app, x, y, size);

    if (label) {
      uiCtx.fillStyle = '#ffffff';
      uiCtx.font = '600 10.5px sans-serif';
      uiCtx.textAlign = 'center';
      uiCtx.textBaseline = 'top';
      uiCtx.fillText(label, x + size * 0.5, y + size + 4);
    }

    state.hitTargets.push({
      x,
      y: y - 2,
      w: size,
      h: size + (label ? 18 : 4),
      app
    });
  }

  function drawHomeAndDrawer(width, height) {
    state.hitTargets = [];
    drawStatusBar(width);

    if (state.page === 0) {
      uiCtx.save();
      uiCtx.fillStyle = '#ffffff';
      uiCtx.textAlign = 'center';
      uiCtx.font = '200 64px sans-serif';
      uiCtx.fillText(`${Math.round(state.temp)}°`, width * 0.5, height * 0.19);

      uiCtx.font = '500 13px sans-serif';
      uiCtx.fillStyle = '#dbeafe';
      uiCtx.fillText('Galaxy Note 7 • temperatura rdzenia', width * 0.5, height * 0.255);
      uiCtx.restore();

      const cols = 4;
      const iconSize = Math.min(54, Math.floor((width - 64) / cols));
      const gapX = Math.floor((width - cols * iconSize) / (cols + 1));
      const startY = Math.floor(height * 0.39);
      const rowStep = iconSize + 28;

      APPS.slice(0, 8).forEach((app, idx) => {
        const col = idx % cols;
        const row = Math.floor(idx / cols);
        const x = gapX + col * (iconSize + gapX);
        const y = startY + row * rowStep;
        drawSquircleCard(app, x, y, iconSize, app.name);
      });

      const pillW = width - 28;
      const pillH = 34;
      const pillX = 14;
      const pillY = height - 128;
      uiCtx.save();
      uiCtx.shadowColor = 'rgba(0, 0, 0, 0.4)';
      uiCtx.shadowBlur = 8;
      uiCtx.shadowOffsetY = 2;
      uiCtx.fillStyle = '#ffffff';
      drawSquirclePath(uiCtx, pillX, pillY, pillW, 3);
      uiCtx.beginPath();
      uiCtx.roundRect(pillX, pillY, pillW, pillH, 4);
      uiCtx.fill();
      uiCtx.restore();

      uiCtx.save();
      uiCtx.textBaseline = 'middle';
      uiCtx.textAlign = 'left';
      uiCtx.font = '600 15px sans-serif';
      let gx = pillX + 12;
      [['G', '#4285f4'], ['o', '#ea4335'], ['o', '#fbbc05'], ['g', '#4285f4'], ['l', '#34a853'], ['e', '#ea4335']].forEach(([ch, col]) => {
        uiCtx.fillStyle = col;
        uiCtx.fillText(ch, gx, pillY + pillH * 0.5 + 1);
        gx += uiCtx.measureText(ch).width;
      });
      uiCtx.fillStyle = '#4285f4';
      uiCtx.beginPath();
      uiCtx.roundRect(pillX + pillW - 24, pillY + 9, 6, 11, 3);
      uiCtx.fill();
      uiCtx.strokeStyle = '#4285f4';
      uiCtx.lineWidth = 1.6;
      uiCtx.beginPath();
      uiCtx.arc(pillX + pillW - 21, pillY + 17, 7, 0, Math.PI);
      uiCtx.moveTo(pillX + pillW - 21, pillY + 24);
      uiCtx.lineTo(pillX + pillW - 21, pillY + 27);
      uiCtx.stroke();
      uiCtx.restore();

      state.hitTargets.push({ x: pillX, y: pillY, w: pillW, h: pillH, action: 'openGoogle' });

      uiCtx.save();
      uiCtx.strokeStyle = 'rgba(255,255,255,0.85)';
      uiCtx.lineWidth = 2;
      uiCtx.lineCap = 'round';
      uiCtx.beginPath();
      uiCtx.moveTo(width - 34, pillY - 8);
      uiCtx.lineTo(width - 28, pillY - 14);
      uiCtx.lineTo(width - 22, pillY - 8);
      uiCtx.stroke();
      uiCtx.restore();
      state.hitTargets.push({ x: width - 48, y: pillY - 28, w: 40, h: 26, action: 'openDrawer' });

      [0, 1].forEach((i) => {
        uiCtx.fillStyle = i === 0 ? 'rgba(255,255,255,0.95)' : 'rgba(255,255,255,0.45)';
        uiCtx.beginPath();
        uiCtx.arc(width * 0.5 - 6 + i * 12, pillY - 12, 2.5, 0, Math.PI * 2);
        uiCtx.fill();
      });

      const dockSize = Math.min(46, Math.floor((width - 40) / 5.6));
      const dockGap = Math.floor((width - 5 * dockSize) / 6);
      const dockY = height - 72;
      [0, 1, 2, 3, 4].forEach((idx) => {
        const x = dockGap + idx * (dockSize + dockGap);
        drawSquircleCard(APPS[idx], x, dockY, dockSize, '');
      });
    } else {
      uiCtx.save();
      uiCtx.fillStyle = '#e2e8f0';
      uiCtx.font = '700 13px sans-serif';
      uiCtx.textAlign = 'left';
      uiCtx.fillText('Aplikacje', 16, 42);
      uiCtx.restore();

      const cols = 4;
      const iconSize = Math.min(54, Math.floor((width - 64) / cols));
      const gapX = Math.floor((width - cols * iconSize) / (cols + 1));
      const startY = 62;
      const rowStep = iconSize + 28;

      APPS.forEach((app, idx) => {
        const col = idx % cols;
        const row = Math.floor(idx / cols);
        const x = gapX + col * (iconSize + gapX);
        const y = startY + row * rowStep;
        drawSquircleCard(app, x, y, iconSize, app.name);
      });
    }
  }

  function drawLockScreen(width, height) {
    const offsetY = Math.min(0, state.dragDeltaY);
    uiCtx.save();
    uiCtx.translate(0, offsetY);

    drawStatusBar(width);

    uiCtx.fillStyle = '#ffffff';
    uiCtx.textAlign = 'center';
    uiCtx.font = '200 72px sans-serif';
    uiCtx.fillText(`${Math.round(state.temp)}°`, width * 0.5, height * 0.24);

    uiCtx.font = '500 13px sans-serif';
    uiCtx.fillStyle = '#cbd5e1';
    uiCtx.fillText('11:42 • Niedziela, 13 grudnia', width * 0.5, height * 0.31);

    const barW = 150;
    const barH = 4;
    const barX = (width - barW) * 0.5;
    const barY = height - 68;

    uiCtx.fillStyle = 'rgba(255, 255, 255, 0.75)';
    uiCtx.fillRect(barX, barY, barW, barH);

    uiCtx.font = '600 12px sans-serif';
    uiCtx.fillStyle = '#f8fafc';
    uiCtx.fillText('Przeciągnij w górę, aby odblokować', width * 0.5, height - 46);

    uiCtx.restore();
  }

  const rnd = (min, max) => min + Math.random() * (max - min);

  function triggerExplosion(width, height) {
    if (state.boom) return;
    const cx = width * 0.5;
    const cy = height * 0.6;
    const big = Math.max(width, height);
    const cracks = [];
    const n = 11;
    for (let i = 0; i < n; i++) {
      let ang = (i / n) * Math.PI * 2 + rnd(-0.2, 0.2);
      let x = cx;
      let y = cy;
      const pts = [[x, y]];
      const segs = 6 + Math.floor(Math.random() * 4);
      for (let k = 0; k < segs; k++) {
        ang += rnd(-0.35, 0.35);
        const l = (big * 0.9 / segs) * rnd(0.7, 1.3);
        x += Math.cos(ang) * l;
        y += Math.sin(ang) * l;
        pts.push([x, y]);
        if (k >= 1 && Math.random() < 0.6) {
          const ba = ang + (Math.random() < 0.5 ? -1 : 1) * rnd(0.6, 1.2);
          const bl = big * rnd(0.05, 0.12);
          const mx = x + Math.cos(ba) * bl;
          const my = y + Math.sin(ba) * bl;
          cracks.push({ pts: [[x, y], [mx, my], [mx + Math.cos(ba + 0.4) * bl, my + Math.sin(ba + 0.4) * bl]], w: 1, delay: (k / segs) * 0.7 });
        }
      }
      cracks.push({ pts, w: 2, delay: 0 });
    }
    state.boom = { f: 0, f2: 0, pre: 30, cx, cy, cracks, shards: [], fire: [], embers: [], debris: [], smoke: [], rings: [], scorch: 0, freeze: 0 };
    state.shakePower = 4;
  }

  function drawPartial(ctx, pts, p) {
    let total = 0;
    for (let i = 1; i < pts.length; i++) total += Math.hypot(pts[i][0] - pts[i - 1][0], pts[i][1] - pts[i - 1][1]);
    let remain = total * p;
    ctx.beginPath();
    ctx.moveTo(pts[0][0], pts[0][1]);
    for (let i = 1; i < pts.length && remain > 0; i++) {
      const dx = pts[i][0] - pts[i - 1][0];
      const dy = pts[i][1] - pts[i - 1][1];
      const seg = Math.hypot(dx, dy);
      const k = Math.min(1, remain / seg);
      ctx.lineTo(pts[i - 1][0] + dx * k, pts[i - 1][1] + dy * k);
      remain -= seg;
    }
    ctx.stroke();
  }

  function blast(b, width, height) {
    state.shattered = true;
    state.flashAlpha = 1;
    state.shakePower = 30;
    b.freeze = 4;
    playExplosionSound();
    const { cx, cy } = b;
    const big = Math.max(width, height);

    const cols = 6;
    const rows = 10;
    const grid = [];
    for (let r = 0; r <= rows; r++) {
      grid[r] = [];
      for (let c = 0; c <= cols; c++) {
        const edgeX = c === 0 || c === cols;
        const edgeY = r === 0 || r === rows;
        grid[r][c] = [
          (c / cols) * width + (edgeX ? 0 : rnd(-0.3, 0.3) * (width / cols)),
          (r / rows) * height + (edgeY ? 0 : rnd(-0.3, 0.3) * (height / rows))
        ];
      }
    }
    const palette = ['#0d1322', '#18203a', '#2a1f4d', '#3c2a78', '#141a2e', '#5b2fa0'];
    const addShard = (p1, p2, p3) => {
      const mx = (p1[0] + p2[0] + p3[0]) / 3;
      const my = (p1[1] + p2[1] + p3[1]) / 3;
      const dist = Math.hypot(mx - cx, my - cy);
      const ang = Math.atan2(my - cy, mx - cx) + rnd(-0.25, 0.25);
      const speed = rnd(5, 12) * (1.35 - Math.min(1, dist / big)) + 2;
      b.shards.push({
        x: mx, y: my,
        v: [[p1[0] - mx, p1[1] - my], [p2[0] - mx, p2[1] - my], [p3[0] - mx, p3[1] - my]],
        vx: Math.cos(ang) * speed,
        vy: Math.sin(ang) * speed - 3,
        rot: 0, vr: rnd(-0.22, 0.22),
        sc: 1, vz: rnd(0.01, 0.045),
        color: palette[Math.floor(Math.random() * palette.length)],
        hot: Math.random() < 0.45
      });
    };
    for (let r = 0; r < rows; r++) {
      for (let c = 0; c < cols; c++) {
        const A = grid[r][c], B = grid[r][c + 1], C = grid[r + 1][c + 1], D = grid[r + 1][c];
        if (Math.random() < 0.5) { addShard(A, B, C); addShard(A, C, D); } else { addShard(A, B, D); addShard(B, C, D); }
      }
    }

    for (let i = 0; i < 100; i++) {
      const a = Math.random() * Math.PI * 2;
      const sp = Math.random() * Math.random() * 11;
      b.fire.push({ x: cx + rnd(-20, 20), y: cy + rnd(-20, 20), vx: Math.cos(a) * sp, vy: Math.sin(a) * sp - 1, r: rnd(18, 44), life: 0, max: rnd(28, 70) });
    }
    for (let i = 0; i < 120; i++) {
      const a = Math.random() * Math.PI * 2;
      const sp = rnd(3, 17);
      b.embers.push({ x: cx, y: cy, px: cx, py: cy, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp - 3, life: 1, decay: rnd(0.008, 0.02) });
    }
    for (let i = 0; i < 10; i++) {
      const a = Math.random() * Math.PI * 2;
      const sp = rnd(5, 13);
      b.debris.push({ x: cx, y: cy, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp - 4, rot: 0, vr: rnd(-0.3, 0.3), w: rnd(8, 22), h: rnd(5, 12), cell: i === 0 });
    }
    for (let i = 0; i < 36; i++) {
      b.smoke.push({ x: cx + rnd(-50, 50), y: cy + rnd(-50, 50), vx: rnd(-1.5, 1.5), vy: rnd(-2.6, -0.5), r: rnd(20, 40), alpha: rnd(0.45, 0.8) });
    }
    b.rings = [
      { r: 8, sp: 18, alpha: 1, col: '255,235,170', lw: 7, delay: 0 },
      { r: 0, sp: 12, alpha: 0.8, col: '255,140,40', lw: 4, delay: 4 },
      { r: 0, sp: 8, alpha: 0.55, col: '255,255,255', lw: 2, delay: 9 }
    ];
  }

  function drawBoom(width, height) {
    const b = state.boom;
    if (!b) return;
    const ctx = fxCtx;

    if (!state.shattered) {
      const p = b.f / b.pre;
      ctx.save();
      ctx.globalCompositeOperation = 'lighter';
      const gr = ctx.createRadialGradient(b.cx, b.cy, 0, b.cx, b.cy, 20 + p * p * Math.max(width, height) * 0.55);
      gr.addColorStop(0, `rgba(255, 240, 200, ${(0.3 + p * 0.6).toFixed(2)})`);
      gr.addColorStop(0.4, `rgba(255, 120, 30, ${(0.25 + p * 0.35).toFixed(2)})`);
      gr.addColorStop(1, 'rgba(255, 60, 0, 0)');
      ctx.fillStyle = gr;
      ctx.fillRect(0, 0, width, height);
      ctx.restore();

      ctx.save();
      ctx.lineCap = 'round';
      b.cracks.forEach((c) => {
        const pr = Math.max(0, Math.min(1, p * 1.25 - c.delay));
        if (pr <= 0) return;
        ctx.strokeStyle = 'rgba(0, 0, 0, 0.75)';
        ctx.lineWidth = c.w + 2;
        drawPartial(ctx, c.pts, pr);
        ctx.strokeStyle = 'rgba(255, 245, 225, 0.95)';
        ctx.lineWidth = c.w;
        drawPartial(ctx, c.pts, pr);
      });
      ctx.restore();

      if (Math.random() < 0.25 + p * 0.4) {
        ctx.fillStyle = `rgba(255, 255, 255, ${(0.08 + Math.random() * 0.18).toFixed(2)})`;
        ctx.fillRect(0, Math.random() * height, width, 2 + Math.random() * 10);
      }
      if (b.f % 2 === 0) {
        state.sparks.push({ x: b.cx + rnd(-15, 15), y: b.cy, vx: rnd(-1.5, 1.5), vy: rnd(-9, -3), life: 1, decay: 0.03, color: '#fde047' });
      }
      state.shakePower = Math.max(state.shakePower, 3 + p * 12);
      phoneFrame.style.boxShadow = `0 0 ${30 + p * 50}px ${p * 12}px rgba(255, 160, 50, ${(0.3 + p * 0.5).toFixed(2)})`;
      b.f++;
      if (b.f >= b.pre) blast(b, width, height);
      return;
    }

    const frozen = b.freeze > 0;
    if (frozen) b.freeze--;
    else b.f2++;
    const f2 = b.f2;

    if (!frozen) b.scorch += (1 - b.scorch) * 0.035;
    ctx.fillStyle = `rgba(10, 5, 5, ${(0.9 * b.scorch).toFixed(3)})`;
    ctx.fillRect(0, 0, width, height);
    if (f2 < 260) {
      ctx.save();
      ctx.globalCompositeOperation = 'lighter';
      const g2 = ctx.createRadialGradient(b.cx, b.cy, 0, b.cx, b.cy, 160);
      const a2 = 0.55 * (1 - f2 / 260);
      g2.addColorStop(0, `rgba(255, 120, 30, ${a2.toFixed(3)})`);
      g2.addColorStop(1, 'rgba(255, 60, 0, 0)');
      ctx.fillStyle = g2;
      ctx.fillRect(0, 0, width, height);
      ctx.restore();
    }

    b.smoke.forEach((sm) => {
      if (!frozen) {
        sm.x += sm.vx; sm.y += sm.vy; sm.r += 0.55; sm.alpha *= 0.989; sm.vx *= 0.99;
      }
      if (sm.alpha > 0.02) {
        ctx.fillStyle = `rgba(28, 28, 34, ${sm.alpha.toFixed(3)})`;
        ctx.beginPath();
        ctx.arc(sm.x, sm.y, sm.r, 0, Math.PI * 2);
        ctx.fill();
      }
    });
    b.smoke = b.smoke.filter((sm) => sm.alpha > 0.02);
    if (!frozen && ((f2 < 240 && Math.random() < 0.5) || (f2 >= 240 && Math.random() < 0.08))) {
      b.smoke.push({ x: b.cx + rnd(-60, 60), y: b.cy + rnd(-30, 30), vx: rnd(-0.6, 0.6), vy: rnd(-1.8, -0.6), r: rnd(14, 28), alpha: f2 < 240 ? 0.5 : 0.22 });
    }

    b.shards.forEach((sh) => {
      if (!frozen) {
        sh.x += sh.vx; sh.y += sh.vy; sh.vy += 0.3; sh.vx *= 0.995;
        sh.rot += sh.vr; sh.sc = Math.min(2.3, sh.sc + sh.vz); sh.vz *= 0.97;
      }
      ctx.save();
      ctx.translate(sh.x, sh.y);
      ctx.rotate(sh.rot);
      ctx.scale(sh.sc, sh.sc);
      ctx.beginPath();
      ctx.moveTo(sh.v[0][0], sh.v[0][1]);
      ctx.lineTo(sh.v[1][0], sh.v[1][1]);
      ctx.lineTo(sh.v[2][0], sh.v[2][1]);
      ctx.closePath();
      ctx.fillStyle = sh.color;
      ctx.fill();
      ctx.lineJoin = 'round';
      ctx.lineWidth = 1.2;
      ctx.strokeStyle = 'rgba(210, 230, 255, 0.8)';
      ctx.stroke();
      if (sh.hot && f2 < 70) {
        ctx.lineWidth = 2.4;
        ctx.strokeStyle = `rgba(255, 150, 50, ${(0.8 * (1 - f2 / 70)).toFixed(2)})`;
        ctx.stroke();
      }
      ctx.restore();
    });
    b.shards = b.shards.filter((sh) => sh.y < height + 120);

    b.debris.forEach((d) => {
      if (!frozen) {
        d.x += d.vx; d.y += d.vy; d.vy += 0.32; d.rot += d.vr;
      }
      ctx.save();
      ctx.translate(d.x, d.y);
      ctx.rotate(d.rot);
      ctx.fillStyle = d.cell ? '#cbd5e1' : '#0f172a';
      ctx.strokeStyle = 'rgba(255, 140, 40, 0.9)';
      ctx.lineWidth = 1.5;
      ctx.fillRect(-d.w / 2, -d.h / 2, d.w, d.h);
      ctx.strokeRect(-d.w / 2, -d.h / 2, d.w, d.h);
      ctx.restore();
    });
    b.debris = b.debris.filter((d) => d.y < height + 60);

    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    b.fire.forEach((fp) => {
      if (!frozen) {
        fp.x += fp.vx; fp.y += fp.vy;
        fp.vx *= 0.95; fp.vy = fp.vy * 0.95 - 0.06;
        fp.r *= 1.012; fp.life++;
      }
      const t = fp.life / fp.max;
      if (t >= 1) return;
      let col;
      if (t < 0.25) col = '255, 245, 200';
      else if (t < 0.55) col = '255, 160, 40';
      else if (t < 0.8) col = '220, 60, 15';
      else col = '90, 40, 30';
      const al = (1 - t) * 0.85;
      const g = ctx.createRadialGradient(fp.x, fp.y, 0, fp.x, fp.y, fp.r);
      g.addColorStop(0, `rgba(${col}, ${al.toFixed(3)})`);
      g.addColorStop(1, `rgba(${col}, 0)`);
      ctx.fillStyle = g;
      ctx.beginPath();
      ctx.arc(fp.x, fp.y, fp.r, 0, Math.PI * 2);
      ctx.fill();
    });
    ctx.restore();
    b.fire = b.fire.filter((fp) => fp.life < fp.max);
    if (!frozen && f2 < 110 && Math.random() < 0.6) {
      b.fire.push({ x: b.cx + rnd(-70, 70), y: b.cy + rnd(-20, 30), vx: rnd(-0.8, 0.8), vy: rnd(-2.4, -0.6), r: rnd(12, 26), life: 0, max: rnd(22, 40) });
    }

    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    ctx.lineCap = 'round';
    b.embers.forEach((e) => {
      if (!frozen) {
        e.px = e.x; e.py = e.y;
        e.x += e.vx; e.y += e.vy; e.vy += 0.16; e.vx *= 0.99;
        e.life -= e.decay;
      }
      if (e.life > 0) {
        ctx.strokeStyle = `rgba(255, ${Math.round(120 + e.life * 100)}, 50, ${Math.min(1, e.life * 1.3).toFixed(2)})`;
        ctx.lineWidth = 1 + e.life * 2.2;
        ctx.beginPath();
        ctx.moveTo(e.px, e.py);
        ctx.lineTo(e.x, e.y);
        ctx.stroke();
      }
    });
    ctx.restore();
    b.embers = b.embers.filter((e) => e.life > 0);

    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    b.rings.forEach((rg) => {
      if (!frozen) {
        if (rg.delay > 0) { rg.delay--; return; }
        rg.r += rg.sp; rg.sp *= 0.965; rg.alpha *= 0.94;
      }
      if (rg.delay <= 0 && rg.alpha > 0.03) {
        ctx.strokeStyle = `rgba(${rg.col}, ${rg.alpha.toFixed(3)})`;
        ctx.lineWidth = rg.lw * rg.alpha + 1;
        ctx.beginPath();
        ctx.arc(b.cx, b.cy, rg.r, 0, Math.PI * 2);
        ctx.stroke();
      }
    });
    ctx.restore();

    if (f2 < 90 && !frozen) {
      phoneFrame.style.boxShadow = `0 0 80px 24px rgba(255, 140, 40, ${(0.9 * (1 - f2 / 90)).toFixed(2)})`;
    } else if (f2 === 90) {
      phoneFrame.style.boxShadow = '0 0 26px 4px rgba(255, 90, 20, 0.3)';
    }
  }

  function restoreDevice() {
    state.boom = null;
    phoneFrame.style.boxShadow = '';
    state.shattered = false;
    state.shatterTriggeredForHighTemp = false;
    state.pieces = [];
    state.sparks = [];
    state.smokes = [];
    state.shockwaves = [];
    state.flashAlpha = 0;
    state.shakePower = 0;
    phoneFrame.style.transform = '';
  }

  function applyTempGlow(clamped) {
    const heat = Math.max(0, Math.min(1, (clamped - 30) / 70));
    const cold = Math.max(0, Math.min(1, -clamped / 100));
    if (heat > 0) {
      phoneFrame.style.boxShadow = `0 0 ${20 + heat * 70}px ${heat * 18}px rgba(255, ${Math.round(140 - heat * 100)}, 40, ${(0.25 + heat * 0.6).toFixed(2)})`;
    } else if (cold > 0) {
      phoneFrame.style.boxShadow = `0 0 ${20 + cold * 60}px ${cold * 14}px rgba(125, 211, 252, ${(0.25 + cold * 0.6).toFixed(2)})`;
    } else {
      phoneFrame.style.boxShadow = '';
    }

  }

  function updateTemperature(newTemp) {
    const clamped = Math.max(-273, Math.min(150, Number(newTemp)));
    state.temp = clamped;
    tempSlider.value = String(clamped);
    phoneSlider.value = String(clamped);
    phoneTempLabel.textContent = Math.round(clamped) + '°';

    const kelvin = (clamped + 273.15).toFixed(2);
    let statusText = 'Stan normalny';
    let color = '#eef2f7';

    if (clamped <= -200) {
      statusText = 'Ekstremalne zimno';
      color = '#38bdf8';
    } else if (clamped < 10) {
      statusText = 'Chłodzenie';
      color = '#7dd3fc';
    } else if (clamped >= 100) {
      statusText = 'Przegrzanie krytyczne (>100°C)';
      color = '#f87171';
    } else if (clamped >= 70) {
      statusText = 'Wysoka temperatura';
      color = '#fb923c';
    }

    tempLabel.textContent = `${clamped}°C`;
    tempLabel.style.color = color;
    kelvinLabel.textContent = `${kelvin} K • ${statusText}`;

    const { width, height } = getLogicalSize();
    if (clamped > 100) {
      if (!state.shatterTriggeredForHighTemp || !state.shattered) {
        state.shatterTriggeredForHighTemp = true;
        triggerExplosion(width, height);
      }
    } else {
      state.shatterTriggeredForHighTemp = false;
      if (state.shattered || state.boom) {
        restoreDevice();
      }
    }
    if (!(state.boom && clamped > 100)) applyTempGlow(clamped);
  }

  function stepEffects(width, height) {
    fxCtx.clearRect(0, 0, width, height);
    drawBoom(width, height);

    if (!state.shattered) {
      const t = state.temp;
      if (t > 60 && Math.random() < Math.min(0.9, (t - 60) / 40)) {
        state.smokes.push({ x: width * (0.2 + Math.random() * 0.6), y: height * 0.85, vx: (Math.random() - 0.5) * 0.6, vy: -0.8 - Math.random() * 0.9, r: 6 + Math.random() * 8, alpha: 0.16 + Math.min(0.2, (t - 60) / 200) });
      }
      if (t > 85 && Math.random() < 0.25) {
        state.sparks.push({ x: width * (0.3 + Math.random() * 0.4), y: height * (0.4 + Math.random() * 0.3), vx: (Math.random() - 0.5) * 4, vy: -1.5 - Math.random() * 3, life: 1, decay: 0.03, color: Math.random() < 0.5 ? '#fbbf24' : '#fb923c' });
      }
      if (t > 40) {
        state.shakePower = Math.max(state.shakePower, (t - 40) / 12);
      }
      if (t < 0) {
        const k = Math.min(1, -t / 100);
        const fg = fxCtx.createRadialGradient(width / 2, height / 2, height * 0.2, width / 2, height / 2, height * 0.7);
        fg.addColorStop(0, 'rgba(224, 242, 254, 0)');
        fg.addColorStop(1, `rgba(224, 242, 254, ${(k * 0.85).toFixed(2)})`);
        fxCtx.fillStyle = fg;
        fxCtx.fillRect(0, 0, width, height);
        if (Math.random() < 0.35 * k + 0.05) {
          state.smokes.push({ x: Math.random() * width, y: -4, vx: (Math.random() - 0.5) * 0.4, vy: 0.9 + Math.random() * 0.8, r: 1.5 + Math.random() * 2, alpha: 0.7 });
        }
      }
    }

    if (state.shakePower > 0.2) {
      const sx = (Math.random() - 0.5) * state.shakePower;
      const sy = (Math.random() - 0.5) * state.shakePower;
      phoneFrame.style.transform = `translate(${sx.toFixed(1)}px, ${sy.toFixed(1)}px)`;
      state.shakePower *= 0.86;
    } else {
      phoneFrame.style.transform = '';
      state.shakePower = 0;
    }

    if (state.flashAlpha > 0.01) {
      fxCtx.fillStyle = `rgba(255, 245, 220, ${state.flashAlpha.toFixed(3)})`;
      fxCtx.fillRect(0, 0, width, height);
      state.flashAlpha *= 0.84;
    }

    state.shockwaves.forEach((sw) => {
      sw.r += 14;
      sw.alpha *= 0.91;
      if (sw.alpha > 0.02) {
        fxCtx.save();
        fxCtx.strokeStyle = `rgba(251, 146, 60, ${sw.alpha.toFixed(3)})`;
        fxCtx.lineWidth = 4;
        fxCtx.beginPath();
        fxCtx.arc(sw.x, sw.y, sw.r, 0, Math.PI * 2);
        fxCtx.stroke();
        fxCtx.restore();
      }
    });
    state.shockwaves = state.shockwaves.filter((sw) => sw.alpha > 0.02 && sw.r < sw.maxR);

    if (state.shattered) {
      state.pieces.forEach((p) => {
        p.x += p.vx;
        p.y += p.vy;
        p.vy += 0.34;
        p.rot += p.vRot;

        if (p.x < p.w * 0.5 || p.x > width - p.w * 0.5) {
          p.vx *= -0.65;
          p.x = Math.max(p.w * 0.5, Math.min(width - p.w * 0.5, p.x));
        }
        if (p.y > height - p.h * 0.5) {
          p.y = height - p.h * 0.5;
          p.vy *= -0.45;
          p.vx *= 0.82;
        }

        fxCtx.save();
        fxCtx.translate(p.x, p.y);
        fxCtx.rotate(p.rot);
        fxCtx.fillStyle = p.color;
        fxCtx.strokeStyle = p.border;
        fxCtx.lineWidth = 1.2;
        fxCtx.fillRect(-p.w * 0.5, -p.h * 0.5, p.w, p.h);
        fxCtx.strokeRect(-p.w * 0.5, -p.h * 0.5, p.w, p.h);
        fxCtx.restore();
      });
    }

    state.smokes.forEach((sm) => {
      sm.x += sm.vx;
      sm.y += sm.vy;
      sm.r += 0.45;
      sm.alpha *= 0.985;
      if (sm.alpha > 0.02) {
        fxCtx.save();
        fxCtx.fillStyle = `rgba(148, 163, 184, ${sm.alpha.toFixed(3)})`;
        fxCtx.beginPath();
        fxCtx.arc(sm.x, sm.y, sm.r, 0, Math.PI * 2);
        fxCtx.fill();
        fxCtx.restore();
      }
    });
    state.smokes = state.smokes.filter((sm) => sm.alpha > 0.02);

    state.sparks.forEach((sp) => {
      sp.x += sp.vx;
      sp.y += sp.vy;
      sp.vy += 0.22;
      sp.life -= sp.decay;
      if (sp.life > 0) {
        fxCtx.save();
        fxCtx.fillStyle = sp.color;
        fxCtx.globalAlpha = Math.max(0, sp.life);
        fxCtx.fillRect(sp.x - 2.5, sp.y - 2.5, 5, 5);
        fxCtx.restore();
      }
    });
    state.sparks = state.sparks.filter((sp) => sp.life > 0);
  }

  function renderFrame() {
    const { width, height } = getLogicalSize();
    drawWallpaper(width, height);

    uiCtx.clearRect(0, 0, width, height);
    if (!state.shattered) {
      if (state.locked) {
        drawLockScreen(width, height);
      } else {
        drawHomeAndDrawer(width, height);
      }
    }

    stepEffects(width, height);
    requestAnimationFrame(renderFrame);
  }

  function getPointerPos(evt) {
    const rect = screenWrap.getBoundingClientRect();
    const clientX = evt.touches ? evt.touches[0].clientX : evt.clientX;
    const clientY = evt.touches ? evt.touches[0].clientY : evt.clientY;
    return {
      x: clientX - rect.left,
      y: clientY - rect.top
    };
  }

  function onPointerDown(evt) {
    if (state.shattered || appModal.classList.contains('open')) return;
    const pos = getPointerPos(evt);
    state.dragStartX = pos.x;
    state.dragStartY = pos.y;
    state.dragDeltaY = 0;

    if (state.locked) {
      state.isDraggingLock = true;
    }
  }

  function onPointerMove(evt) {
    if (!state.isDraggingLock || !state.locked) return;
    const pos = getPointerPos(evt);
    state.dragDeltaY = pos.y - state.dragStartY;
  }

  function onPointerUp(evt) {
    if (state.shattered || appModal.classList.contains('open')) return;

    if (state.isDraggingLock && state.locked) {
      if (state.dragDeltaY < -45) {
        state.locked = false;
        state.page = 0;
      }
      state.isDraggingLock = false;
      state.dragDeltaY = 0;
      return;
    }

    if (!state.locked) {
      const rect = screenWrap.getBoundingClientRect();
      const touch = evt.changedTouches ? evt.changedTouches[0] : evt;
      const x = touch.clientX - rect.left;
      const y = touch.clientY - rect.top;

      const moved =
        state.dragStartX !== null &&
        Math.hypot(x - state.dragStartX, y - state.dragStartY) > 10;
      if (moved) return;

      for (const t of state.hitTargets) {
        if (x >= t.x && x <= t.x + t.w && y >= t.y && y <= t.y + t.h) {
          if (t.action === 'openGoogle') {
            openApp(APPS.find((a) => a.id === 'google'));
          } else if (t.action === 'openDrawer') {
            state.page = 1;
          } else if (t.app) {
            openApp(t.app);
          }
          break;
        }
      }
    }
  }

  function openApp(app) {
    stopMiniGame();
    modalTitle.textContent = app.name;
    appModal.classList.add('open');

    if (app.id === 'google') {
      modalBody.innerHTML = `
        <div style="text-align:center; font-size:34px; font-weight:700; margin:6px 0 10px; letter-spacing:1px;">
          <span style="color:#4285f4">G</span><span style="color:#ea4335">o</span><span style="color:#fbbc05">o</span><span style="color:#4285f4">g</span><span style="color:#34a853">l</span><span style="color:#ea4335">e</span>
        </div>
        <div class="row-flex">
          <input id="gQuery" type="text" placeholder="Szukaj w Google" autocomplete="off"
            style="flex:1; min-width:0; padding:9px 12px; border-radius:20px; border:1px solid #475569; background:#fff; color:#111; font-size:14px; user-select:text; -webkit-user-select:text;" />
          <button type="button" id="gSearchBtn">Szukaj</button>
        </div>
        <div id="gChips" class="row-flex" style="flex-wrap:wrap; margin-top:8px;"></div>
        <div id="gResult" style="margin-top:10px;"></div>
      `;
      const gq = document.getElementById('gQuery');
      const gres = document.getElementById('gResult');
      const KB = [
        { k: ['note 7', 'note7', 'galaxy note', 'samsung note'], t: 'Samsung Galaxy Note 7', x: 'Telefon zaprezentowany w sierpniu 2016 roku. Miał ekran Super AMOLED 5,7 cala z zakrzywionymi bokami, rysik S Pen, skaner tęczówki, złącze USB-C i baterię 3500 mAh. Po zgłoszeniach o przegrzewających się i zapalających bateriach Samsung wycofał model ze sprzedaży jesienią 2016 roku.' },
        { k: ['temperatura', 'temp', 'ciepło', 'gorąco', 'przegrzew', 'gorący'], t: 'Temperatura pracy telefonu', x: 'Smartfony najlepiej działają w przedziale około 0–35°C. Przy wyższej temperaturze telefon zwalnia i ogranicza ładowanie, a powyżej około 60°C bateria litowo-jonowa może się trwale uszkodzić. W skrajnym przypadku dochodzi do niekontrolowanego wzrostu temperatury ogniwa i pożaru.' },
        { k: ['bateria', 'akumulator', 'litowo', 'ogniwo', 'wybuch', 'ładowanie'], t: 'Bateria litowo-jonowa', x: 'Ogniwo składa się z anody, katody, separatora i palnego elektrolitu. Uszkodzony separator, zbyt szybkie ładowanie lub wysoka temperatura mogą doprowadzić do zwarcia wewnątrz ogniwa, nagrzania i gwałtownego wydzielania gazów. Dlatego nie wolno zostawiać telefonu w gorącym aucie ani ładować go uszkodzoną ładowarką.' },
        { k: ['zero absolutne', 'kelwin', 'kelvin', '0 k', '-273', '273'], t: 'Zero absolutne', x: 'Zero absolutne to 0 K, czyli −273,15°C. Jest to najniższa możliwa temperatura, w której ruch cieplny cząsteczek praktycznie ustaje. Aby przeliczyć stopnie Celsjusza na kelwiny, dodaj 273,15.' },
        { k: ['s pen', 'spen', 'rysik', 'pióro'], t: 'S Pen', x: 'Rysik dołączany do telefonów z serii Galaxy Note. W Note 7 miał 4096 poziomów nacisku, działał też pod wodą i pozwalał robić notatki na wygaszonym ekranie.' },
        { k: ['android', 'nougat', 'marshmallow', 'system'], t: 'Android', x: 'Android to system operacyjny od Google. Kolejne wersje miały nazwy słodyczy: Marshmallow (6.0), Nougat (7.0), Oreo (8.0). Samsung nakładał na niego własną nakładkę, w 2016 roku zwaną Samsung Experience.' },
        { k: ['samsung', 'korea'], t: 'Samsung', x: 'Południowokoreańska firma założona w 1938 roku, jeden z największych producentów elektroniki i smartfonów na świecie. Linia Galaxy powstała w 2009 roku.' },
        { k: ['pogoda', 'prognoza'], t: 'Pogoda', x: 'Ten symulator nie ma dostępu do internetu, więc nie pokaże prawdziwej prognozy. Użyj linku poniżej, aby sprawdzić ją w Google.' },
        { k: ['s8', 'galaxy s8', 'experience'], t: 'Samsung Experience', x: 'Nakładka systemowa Samsunga stosowana w telefonach z 2016–2018 roku, m.in. w Note 7 i Galaxy S8. Charakteryzowała się zaokrąglonymi, białymi ikonami i niebieskim tłem pulpitu.' }
      ];
      const localAnswer = (query) => {
        const q = query.toLowerCase();
        let best = null;
        let bestScore = 0;
        KB.forEach((e) => {
          const sc = e.k.reduce((n, kw) => n + (q.includes(kw) ? kw.length : 0), 0);
          if (sc > bestScore) { bestScore = sc; best = e; }
        });
        return best;
      };
      let sampleFn;
      const getSample = async () => {
        if (sampleFn !== undefined) return sampleFn;
        try {
          sampleFn = window.claude ? await window.claude.use('sample') : null;
        } catch (_) {
          sampleFn = null;
        }
        return sampleFn;
      };
      const doSearch = async (q) => {
        const query = (q || gq.value).trim();
        if (!query) { gq.focus(); return; }
        gq.value = query;
        const url = 'https://www.google.com/search?q=' + encodeURIComponent(query);
        gres.innerHTML = '';
        const card = document.createElement('div');
        card.className = 'card';
        const head = document.createElement('div');
        head.style.cssText = 'color:#94a3b8; font-size:12px; margin-bottom:6px;';
        head.textContent = 'Wyniki dla: ' + query;
        const out = document.createElement('div');
        out.style.cssText = 'line-height:1.45; white-space:pre-wrap; user-select:text; -webkit-user-select:text;';
        out.textContent = 'Szukam…';
        const link = document.createElement('a');
        link.href = url;
        link.target = '_blank';
        link.rel = 'noopener noreferrer';
        link.textContent = 'Zobacz też w Google ↗';
        link.style.cssText = 'display:inline-block; margin-top:8px; color:#93c5fd; font-weight:700; text-decoration:none;';
        card.append(head, out, link);
        gres.appendChild(card);

        const sample = await getSample();
        const showLocal = () => {
          const hit = localAnswer(query);
          head.textContent = 'Wyniki dla: ' + query + ' • tryb offline';
          if (hit) {
            out.textContent = '';
            const ttl = document.createElement('div');
            ttl.style.cssText = 'font-weight:700; color:#e2e8f0; margin-bottom:4px;';
            ttl.textContent = hit.t;
            const body = document.createElement('div');
            body.textContent = hit.x;
            out.append(ttl, body);
          } else {
            out.textContent = 'Brak wyników w pamięci telefonu. Spróbuj hasła: Note 7, temperatura, bateria, S Pen, zero absolutne, Android. Albo otwórz zapytanie w Google linkiem poniżej.';
          }
        };
        if (!sample) {
          showLocal();
          return;
        }
        try {
          await sample(
            'Jesteś wyszukiwarką wbudowaną w telefon Samsung Galaxy Note 7 w symulatorze. ' +
            'Odpowiedz po polsku, zwięźle (maksymalnie 6 zdań), jak pierwszy wynik wyszukiwania. Bez markdown. Zapytanie: ' + query,
            { cache: false, onText: ({ text }) => { out.textContent = text; } }
          );
        } catch (err) {
          showLocal();
        }
      };
      document.getElementById('gSearchBtn').addEventListener('click', () => doSearch());
      gq.addEventListener('keydown', (e) => { if (e.key === 'Enter') doSearch(); });
      ['Galaxy Note 7', 'temperatura telefonu', 'bateria litowo-jonowa', 'zero absolutne'].forEach((c) => {
        const b = document.createElement('button');
        b.type = 'button';
        b.textContent = c;
        b.addEventListener('click', () => doSearch(c));
        document.getElementById('gChips').appendChild(b);
      });
    } else if (app.id === 'game3d') {
      modalBody.innerHTML = `
        <div class="card row-flex" style="justify-content:space-between;">
          <span><strong>Gra zręcznościowa 3D</strong> • Unikaj czerwonych rdzeni</span>
          <button type="button" id="startGameBtn">Graj</button>
        </div>
        <div class="game-arena">
          <canvas id="gameCanvas"></canvas>
        </div>
        <div class="row-flex">
          <button type="button" id="moveLeftBtn">◀ Lewo</button>
          <button type="button" id="moveRightBtn">Prawo ▶</button>
        </div>
      `;
      setupMiniGame();
    } else if (app.id === 'settings') {
      modalBody.innerHTML = `
        <div class="card">
          <div><strong>Informacje o telefonie</strong></div>
          <div style="color:#94a3b8; margin-top:4px;">Model: SM-N930F • Samsung Experience</div>
          <div style="margin-top:8px; cursor:pointer; color:#93c5fd;" id="nougatEggTrigger">
            Wersja systemu Android: <strong>7.0 Nougat</strong> (kliknij kilka razy)
          </div>
          <div id="nougatBox" style="margin-top:8px;"></div>
        </div>
      `;
      let taps = 0;
      document.getElementById('nougatEggTrigger').addEventListener('click', () => {
        taps += 1;
        const box = document.getElementById('nougatBox');
        if (taps >= 3) {
          box.innerHTML = `
            <div class="card" style="background:#19122b; border-color:#7c3aed;">
              <div style="font-weight:700; color:#e9d5ff;">Android 7.0 Nougat — Neko</div>
              <div style="margin-top:6px;">Złapane kotki: <strong id="nekoScore">${state.nekoCount}</strong></div>
              <button type="button" id="spawnNekoBtn" style="margin-top:8px;">Przywołaj kotka Neko</button>
            </div>
          `;
          document.getElementById('spawnNekoBtn').addEventListener('click', () => {
            state.nekoCount += 1;
            const sc = document.getElementById('nekoScore');
            if (sc) sc.textContent = String(state.nekoCount);
          });
        } else {
          box.textContent = `Pozostało kliknięć: ${3 - taps}`;
        }
      });
    } else if (app.id === 'emulator') {
      modalBody.innerHTML = `
        <div class="card">
          <div><strong>Emulator wielosystemowy</strong></div>
          <div style="color:#94a3b8; margin-top:4px;">Wybierz platformę i uruchom test obciążenia:</div>
          <div class="row-flex" style="margin-top:8px;">
            <button type="button" class="emu-sys" data-sys="PC">PC</button>
            <button type="button" class="emu-sys" data-sys="PS4">PS4</button>
            <button type="button" class="emu-sys" data-sys="Xbox One">Xbox One</button>
          </div>
          <div id="emuStatus" class="card" style="margin-top:8px; background:#0d1422;">Gotowy do uruchomienia.</div>
        </div>
      `;
      modalBody.querySelectorAll('.emu-sys').forEach((btn) => {
        btn.addEventListener('click', () => {
          const sys = btn.getAttribute('data-sys');
          updateTemperature(Math.min(150, state.temp + 25));
          document.getElementById('emuStatus').textContent =
            `Uruchomiono profil ${sys} — temperatura wzrosła do ${state.temp}°C.`;
        });
      });
    } else if (app.id === 'phone') {
      const CONTACTS = [
        { n: 'Mama', t: '600 123 456', c: '#ec4899' },
        { n: 'Jan Kowalski', t: '512 987 321', c: '#3b82f6' },
        { n: 'Serwis Samsung', t: '801 172 678', c: '#0ea5e9' },
        { n: 'Anna Nowak', t: '698 444 210', c: '#f59e0b' },
        { n: 'Tata', t: '501 222 333', c: '#10b981' }
      ];
      const RECENT = [
        { n: 'Serwis Samsung', t: '801 172 678', when: 'Dziś 10:12', miss: true },
        { n: 'Mama', t: '600 123 456', when: 'Dziś 08:40', miss: false },
        { n: 'Jan Kowalski', t: '512 987 321', when: 'Wczoraj', miss: false }
      ];
      const handset = '<svg viewBox="0 0 24 24"><path d="M6.6 10.8a15.1 15.1 0 0 0 6.6 6.6l2.2-2.2a1 1 0 0 1 1-.25c1.1.37 2.3.57 3.6.57a1 1 0 0 1 1 1V20a1 1 0 0 1-1 1A17 17 0 0 1 3 4a1 1 0 0 1 1-1h3.5a1 1 0 0 1 1 1c0 1.25.2 2.45.57 3.6a1 1 0 0 1-.25 1z"/></svg>';
      modalBody.innerHTML = `
        <div class="app-light" id="phoneApp">
          <div class="dial-tabs">
            <button type="button" class="dial-tab active" data-tab="pad">KLAWIATURA</button>
            <button type="button" class="dial-tab" data-tab="recent">OSTATNIE</button>
            <button type="button" class="dial-tab" data-tab="contacts">KONTAKTY</button>
          </div>
          <div id="phoneTab" style="flex:1; min-height:0; overflow-y:auto; display:flex; flex-direction:column;"></div>
          <div class="call-screen" id="callScreen">
            <div class="avatar" id="callAvatar" style="background:#3b82f6">?</div>
            <div id="callName" style="font-size:22px; font-weight:500;">Numer</div>
            <div id="callNumber" style="font-size:13px; color:#9db2d3; margin-top:2px;"></div>
            <div id="callStatus" style="margin-top:12px; font-size:14px; color:#cbd5e1;">Dzwonienie…</div>
            <button type="button" class="end-btn" id="endCallBtn" aria-label="Zakończ">${handset}</button>
          </div>
        </div>
      `;
      const tabBox = document.getElementById('phoneTab');
      const callScreen = document.getElementById('callScreen');
      let dialed = '';
      const findName = (num) => {
        const c = CONTACTS.find((x) => x.t.replace(/\s/g, '') === num.replace(/\s/g, ''));
        return c ? c.n : '';
      };
      const fmt = (d) => (d.length > 9 ? d : d.replace(/(\d{3})(?=\d)/g, '$1 '));
      const startCall = (num, name, color) => {
        if (!num) return;
        document.getElementById('callName').textContent = name || fmt(num);
        document.getElementById('callNumber').textContent = name ? num : '';
        const av = document.getElementById('callAvatar');
        av.style.background = color || '#64748b';
        av.textContent = name ? name.charAt(0).toUpperCase() : '☎';
        const st = document.getElementById('callStatus');
        st.textContent = 'Dzwonienie…';
        callScreen.classList.add('show');
        clearInterval(state.callTimer);
        let sec = 0;
        let ticks = 0;
        state.callTimer = setInterval(() => {
          ticks += 1;
          if (ticks <= 4) return;
          if (ticks % 2 === 1) return;
          sec += 1;
          const m = String(Math.floor(sec / 60)).padStart(2, '0');
          const r = String(sec % 60).padStart(2, '0');
          st.textContent = `${m}:${r}`;
        }, 500);
      };
      document.getElementById('endCallBtn').addEventListener('click', () => {
        clearInterval(state.callTimer);
        callScreen.classList.remove('show');
      });

      const renderPad = () => {
        const keys = [['1', ''], ['2', 'ABC'], ['3', 'DEF'], ['4', 'GHI'], ['5', 'JKL'], ['6', 'MNO'], ['7', 'PQRS'], ['8', 'TUV'], ['9', 'WXYZ'], ['*', ''], ['0', '+'], ['#', '']];
        tabBox.innerHTML = `
          <div class="dial-display"><span id="dialNum">${fmt(dialed)}</span><button type="button" class="dial-del" id="dialDel" style="display:${dialed ? 'block' : 'none'}" aria-label="Usuń">⌫</button></div>
          <div class="dial-name" id="dialName">${findName(dialed)}</div>
          <div class="dial-pad">${keys.map((k) => `<button type="button" class="dial-key" data-k="${k[0]}"><b>${k[0]}</b><small>${k[1]}</small></button>`).join('')}</div>
          <div class="dial-call-row"><button type="button" class="call-btn" id="dialCall" aria-label="Zadzwoń">${handset}</button></div>
        `;
        const refresh = () => {
          document.getElementById('dialNum').textContent = fmt(dialed);
          document.getElementById('dialName').textContent = findName(dialed);
          document.getElementById('dialDel').style.display = dialed ? 'block' : 'none';
        };
        tabBox.querySelectorAll('.dial-key').forEach((b) => {
          b.addEventListener('click', () => {
            if (dialed.length < 15) dialed += b.getAttribute('data-k');
            refresh();
          });
        });
        document.getElementById('dialDel').addEventListener('click', () => { dialed = dialed.slice(0, -1); refresh(); });
        document.getElementById('dialCall').addEventListener('click', () => {
          const c = CONTACTS.find((x) => x.t.replace(/\s/g, '') === dialed);
          startCall(dialed, c ? c.n : '', c ? c.c : '');
        });
      };
      const renderList = (items, recent) => {
        tabBox.innerHTML = items.map((it, i) => {
          const col = (CONTACTS.find((c) => c.n === it.n) || {}).c || '#64748b';
          const sub = recent ? `<div class="list-sub ${it.miss ? 'miss' : ''}">${it.miss ? 'Nieodebrane' : 'Wychodzące'} • ${it.when}</div>` : `<div class="list-sub">${it.t}</div>`;
          return `<button type="button" class="list-row" data-i="${i}"><div class="avatar" style="background:${col}">${it.n.charAt(0)}</div><div><div style="font-size:14px; font-weight:600; color:${it.miss ? '#ef4444' : '#111827'}">${it.n}</div>${sub}</div></button>`;
        }).join('');
        tabBox.querySelectorAll('.list-row').forEach((row) => {
          row.addEventListener('click', () => {
            const it = items[Number(row.getAttribute('data-i'))];
            const col = (CONTACTS.find((c) => c.n === it.n) || {}).c || '#64748b';
            startCall(it.t, it.n, col);
          });
        });
      };
      const showTab = (name) => {
        modalBody.querySelectorAll('.dial-tab').forEach((t) => t.classList.toggle('active', t.getAttribute('data-tab') === name));
        if (name === 'pad') renderPad();
        else if (name === 'recent') renderList(RECENT, true);
        else renderList(CONTACTS, false);
      };
      modalBody.querySelectorAll('.dial-tab').forEach((t) => t.addEventListener('click', () => showTab(t.getAttribute('data-tab'))));
      showTab('pad');
    } else if (app.id === 'calc') {
      modalBody.innerHTML = `
        <div class="calc-wrap">
          <div class="calc-display">
            <div class="calc-prev" id="calcPrev"></div>
            <div class="calc-main" id="calcMain">0</div>
          </div>
          <div class="calc-keys">
            ${[
              ['AC', 'fn'], ['±', 'fn'], ['%', 'fn'], ['÷', 'op'],
              ['7', ''], ['8', ''], ['9', ''], ['×', 'op'],
              ['4', ''], ['5', ''], ['6', ''], ['−', 'op'],
              ['1', ''], ['2', ''], ['3', ''], ['+', 'op'],
              ['0', ''], [',', ''], ['⌫', 'fn'], ['=', 'eq']
            ].map((k) => `<button type="button" class="calc-key ${k[1]}" data-k="${k[0]}">${k[0]}</button>`).join('')}
          </div>
        </div>
      `;
      const mainEl = document.getElementById('calcMain');
      const prevEl = document.getElementById('calcPrev');
      let expr = '';
      let justEval = false;

      const evaluate = (str) => {
        const src = str.replace(/×/g, '*').replace(/÷/g, '/').replace(/−/g, '-').replace(/,/g, '.');
        const tk = src.match(/\d*\.?\d+|\d+\.|[-+*/%]/g) || [];
        let i = 0;
        let pct = false;
        const factor = () => {
          let sign = 1;
          while (tk[i] === '-' || tk[i] === '+') { if (tk[i] === '-') sign = -sign; i += 1; }
          if (i >= tk.length || /[*/%]/.test(tk[i])) throw new Error('syntax');
          let v = parseFloat(tk[i]); i += 1;
          pct = false;
          while (tk[i] === '%') { v /= 100; i += 1; pct = true; }
          return sign * v;
        };
        const term = () => {
          let v = factor();
          while (tk[i] === '*' || tk[i] === '/') {
            const op = tk[i]; i += 1;
            const r = factor();
            pct = false;
            if (op === '/' && r === 0) throw new Error('div0');
            v = op === '*' ? v * r : v / r;
          }
          return v;
        };
        let v = term();
        while (tk[i] === '+' || tk[i] === '-') {
          const op = tk[i]; i += 1;
          let r = term();
          if (pct) r = v * r;
          v = op === '+' ? v + r : v - r;
        }
        if (i < tk.length) throw new Error('syntax');
        return v;
      };
      const fmtNum = (v) => {
        const r = parseFloat(v.toPrecision(12));
        return String(r).replace('.', ',').replace('-', '−');
      };
      const render = () => {
        const shown = expr === '' ? '0' : expr;
        mainEl.textContent = shown;
        mainEl.style.fontSize = (shown.length > 14 ? 20 : shown.length > 9 ? 28 : 40) + 'px';
        if (!justEval) {
          prevEl.textContent = '';
          if (/[×÷−+%]/.test(expr.slice(1))) {
            try { prevEl.textContent = '= ' + fmtNum(evaluate(expr)); } catch (_) { /* incomplete */ }
          }
        }
      };
      const press = (k) => {
        const isOp = ['+', '−', '×', '÷'].includes(k);
        if (k === 'AC') { expr = ''; prevEl.textContent = ''; justEval = false; }
        else if (k === '⌫') { if (justEval) { justEval = false; prevEl.textContent = ''; } expr = expr.slice(0, -1); }
        else if (k === '=') {
          if (!expr) return;
          try {
            const res = fmtNum(evaluate(expr));
            prevEl.textContent = expr + ' =';
            expr = res;
            justEval = true;
          } catch (e) {
            prevEl.textContent = e.message === 'div0' ? 'Nie można dzielić przez 0' : 'Błędne wyrażenie';
            justEval = true;
          }
          render();
          return;
        } else if (k === '±') {
          const m = expr.match(/^(.*?)(−?[\d,]+)$/);
          if (m) {
            const num = m[2].startsWith('−') ? m[2].slice(1) : '−' + m[2];
            expr = m[1] + num;
          }
        } else if (isOp) {
          if (expr === '' && k !== '−') return;
          if (/[×÷−+]$/.test(expr)) expr = expr.slice(0, -1) + k;
          else expr += k;
          justEval = false;
        } else if (k === '%') {
          if (/[\d,]$/.test(expr)) expr += '%';
        } else if (k === ',') {
          const last = expr.split(/[×÷−+%]/).pop();
          if (last.includes(',')) return;
          if (justEval) { expr = ''; justEval = false; prevEl.textContent = ''; }
          expr += last === '' ? '0,' : ',';
        } else {
          if (justEval) { expr = ''; justEval = false; prevEl.textContent = ''; }
          expr += k;
        }
        render();
      };
      modalBody.querySelectorAll('.calc-key').forEach((b) => b.addEventListener('click', () => press(b.getAttribute('data-k'))));
      render();
    } else if (app.id === 'notes') {
      const renderNotes = () => {
        modalBody.innerHTML = `
          <div class="card">
            <div class="row-flex">
              <input id="noteInput" type="text" placeholder="Nowa notatka..." style="flex:1; padding:6px 8px; border-radius:6px; border:1px solid #334155; background:#0b111e; color:#fff;" />
              <button type="button" id="addNoteBtn">Dodaj</button>
            </div>
            <div style="margin-top:10px; display:flex; flex-direction:column; gap:6px;">
              ${state.notes.map((n) => `<div class="card" style="padding:7px; background:#0e1626;">${n}</div>`).join('')}
            </div>
          </div>
        `;
        document.getElementById('addNoteBtn').addEventListener('click', () => {
          const inp = document.getElementById('noteInput');
          if (inp && inp.value.trim()) {
            state.notes.unshift(inp.value.trim());
            renderNotes();
          }
        });
      };
      renderNotes();
    } else {
      modalBody.innerHTML = `
        <div class="card">
          <div><strong>${app.name}</strong></div>
          <div style="color:#94a3b8; margin-top:6px;">
            Aktywna temperatura urządzenia: <strong>${state.temp}°C</strong> (${(state.temp + 273.15).toFixed(2)} K).
          </div>
        </div>
      `;
    }
  }

  function stopMiniGame() {
    clearInterval(state.callTimer);
    if (state.gameLoopId) {
      cancelAnimationFrame(state.gameLoopId);
      state.gameLoopId = null;
    }
  }

  function setupMiniGame() {
    const gc = document.getElementById('gameCanvas');
    if (!gc) return;
    const gctx = gc.getContext('2d');
    const rect = gc.getBoundingClientRect();
    gc.width = Math.max(240, Math.floor(rect.width));
    gc.height = Math.max(180, Math.floor(rect.height));

    let playerX = gc.width * 0.5;
    let score = 0;
    let obstacles = [];
    let dir = 0;

    const spawnObstacle = () => {
      obstacles.push({
        x: 20 + Math.random() * (gc.width - 40),
        y: -14,
        r: 10,
        spd: 2.4 + Math.min(4, score * 0.15)
      });
    };

    const tick = () => {
      gctx.clearRect(0, 0, gc.width, gc.height);

      playerX = Math.max(18, Math.min(gc.width - 18, playerX + dir * 4.5));

      if (Math.random() < 0.045) spawnObstacle();

      gctx.fillStyle = '#38bdf8';
      gctx.fillRect(playerX - 14, gc.height - 26, 28, 12);

      gctx.fillStyle = '#ef4444';
      obstacles.forEach((ob) => {
        ob.y += ob.spd;
        gctx.beginPath();
        gctx.arc(ob.x, ob.y, ob.r, 0, Math.PI * 2);
        gctx.fill();

        if (
          Math.abs(ob.x - playerX) < ob.r + 14 &&
          Math.abs(ob.y - (gc.height - 20)) < ob.r + 8
        ) {
          score = 0;
          obstacles = [];
        }
      });

      obstacles = obstacles.filter((ob) => {
        if (ob.y > gc.height + 16) {
          score += 1;
          return false;
        }
        return true;
      });

      gctx.fillStyle = '#e2e8f0';
      gctx.font = 'bold 12px sans-serif';
      gctx.textAlign = 'left';
      gctx.fillText(`Punkty: ${score}`, 10, 18);

      state.gameLoopId = requestAnimationFrame(tick);
    };

    document.getElementById('startGameBtn').addEventListener('click', () => {
      score = 0;
      obstacles = [];
    });
    const leftBtn = document.getElementById('moveLeftBtn');
    const rightBtn = document.getElementById('moveRightBtn');
    leftBtn.addEventListener('pointerdown', () => { dir = -1; });
    leftBtn.addEventListener('pointerup', () => { dir = 0; });
    leftBtn.addEventListener('pointerleave', () => { dir = 0; });
    rightBtn.addEventListener('pointerdown', () => { dir = 1; });
    rightBtn.addEventListener('pointerup', () => { dir = 0; });
    rightBtn.addEventListener('pointerleave', () => { dir = 0; });

    state.gameLoopId = requestAnimationFrame(tick);
  }

  tempSlider.addEventListener('input', (e) => updateTemperature(e.target.value));
  phoneSlider.addEventListener('input', (e) => updateTemperature(e.target.value));
  ['pointerdown', 'pointerup', 'pointermove', 'touchstart'].forEach((ev) => {
    document.getElementById('phoneSliderBox').addEventListener(ev, (e) => e.stopPropagation());
  });
  document.getElementById('btnMinus').addEventListener('click', () => updateTemperature(state.temp - 5));
  document.getElementById('btnPlus').addEventListener('click', () => updateTemperature(state.temp + 5));
  document.getElementById('btnZeroK').addEventListener('click', () => updateTemperature(-273));
  document.getElementById('btnReset').addEventListener('click', () => {
    restoreDevice();
    state.locked = false;
    state.page = 0;
    appModal.classList.remove('open');
    stopMiniGame();
    updateTemperature(20);
  });
  document.getElementById('btnHot95').addEventListener('click', () => updateTemperature(95));
  document.getElementById('btnBoom125').addEventListener('click', () => updateTemperature(125));

  document.getElementById('closeModalBtn').addEventListener('click', () => {
    stopMiniGame();
    appModal.classList.remove('open');
  });

  document.getElementById('navBack').addEventListener('click', () => {
    if (appModal.classList.contains('open')) {
      stopMiniGame();
      appModal.classList.remove('open');
    } else if (!state.locked && state.page === 1) {
      state.page = 0;
    }
  });

  document.getElementById('navHome').addEventListener('click', () => {
    stopMiniGame();
    appModal.classList.remove('open');
    if (state.locked && !state.shattered) {
      state.locked = false;
    }
    if (!state.locked) {
      state.page = 0;
    }
  });

  document.getElementById('navRecents').addEventListener('click', () => {
    if (!state.locked) {
      state.page = state.page === 0 ? 1 : 0;
    }
  });

  screenWrap.addEventListener('pointerdown', onPointerDown);
  window.addEventListener('pointermove', onPointerMove);
  window.addEventListener('pointerup', onPointerUp);
  window.addEventListener('resize', resizeCanvases);

  resizeCanvases();
  updateTemperature(20);
  requestAnimationFrame(renderFrame);
})();
</script>
</body>
</html>
