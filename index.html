```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>AETHERFALL: Хроно-Цитадель — Стратегия Выживания</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-void: #060911;
      --panel-bg: rgba(13, 19, 33, 0.78);
      --panel-border: rgba(56, 189, 248, 0.22);
      --accent-cyan: #22d3ee;
      --accent-amber: #f59e0b;
      --accent-emerald: #10b981;
      --accent-rose: #f43f5e;
      --accent-violet: #a855f7;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    body {
      margin: 0;
      padding: 0;
      background-color: var(--bg-void);
      background-image:
        radial-gradient(circle at 15% 10%, rgba(14, 165, 233, 0.12) 0%, transparent 45%),
        radial-gradient(circle at 85% 90%, rgba(245, 158, 11, 0.09) 0%, transparent 45%),
        linear-gradient(180deg, #060911 0%, #090e1a 100%);
      color: #e2e8f0;
      font-family: 'Inter', sans-serif;
      min-height: 100vh;
      overflow-x: hidden;
    }

    .font-mono-tech {
      font-family: 'JetBrains Mono', monospace;
    }

    /* Glassmorphism panels */
    .glass-panel {
      background: var(--panel-bg);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid var(--panel-border);
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.06);
    }

    .glass-card {
      background: rgba(18, 27, 46, 0.65);
      border: 1px solid rgba(148, 163, 184, 0.14);
      transition: all 0.2s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .glass-card:hover {
      border-color: rgba(34, 211, 238, 0.38);
      background: rgba(22, 34, 58, 0.82);
    }

    /* Tactile Buttons */
    .btn-tactile {
      position: relative;
      overflow: hidden;
      transition: transform 0.12s ease, box-shadow 0.2s ease, filter 0.2s ease;
    }
    .btn-tactile:active:not(:disabled) {
      transform: scale(0.96);
    }
    .btn-tactile:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      filter: grayscale(0.6);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 5px;
      height: 5px;
    }
    ::-webkit-scrollbar-track {
      background: rgba(15, 23, 42, 0.5);
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(56, 189, 248, 0.3);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(56, 189, 248, 0.55);
    }

    /* Pulse and Glow Animations */
    @keyframes pulse-border {
      0%, 100% { border-color: rgba(244, 63, 94, 0.45); box-shadow: 0 0 18px rgba(244, 63, 94, 0.2); }
      50% { border-color: rgba(244, 63, 94, 0.95); box-shadow: 0 0 28px rgba(244, 63, 94, 0.45); }
    }
    .raid-alert-glow {
      animation: pulse-border 1.4s infinite;
    }

    @keyframes float-up {
      0% { opacity: 1; transform: translateY(0) scale(1); }
      100% { opacity: 0; transform: translateY(-48px) scale(1.15); }
    }
    .floating-text {
      position: fixed;
      pointer-events: none;
      font-family: 'JetBrains Mono', monospace;
      font-weight: 700;
      font-size: 0.9rem;
      z-index: 9999;
      text-shadow: 0 2px 8px rgba(0, 0, 0, 0.85);
      animation: float-up 0.85s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Scanline overlay on canvas */
    .scanlines {
      background: linear-gradient(
        rgba(18, 16, 16, 0) 50%, 
        rgba(0, 0, 0, 0.18) 50%
      );
      background-size: 100% 4px;
      pointer-events: none;
    }

    /* Glitch & Logo Animations for Splash Screen */
    @keyframes glitch-skew {
      0%, 92%, 100% { transform: skew(0deg); text-shadow: 0 0 18px rgba(34, 211, 238, 0.45); }
      94% { transform: skew(-4deg); text-shadow: -2px 0 #f43f5e, 2px 0 #22d3ee; }
      96% { transform: skew(3deg); text-shadow: 2px 0 #f59e0b, -2px 0 #22d3ee; }
      98% { transform: skew(-1deg); text-shadow: -1px 0 #f43f5e, 1px 0 #22d3ee; }
    }
    .glitch-title {
      animation: glitch-skew 4.5s infinite;
    }

    @keyframes spin-slow {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
    .animate-gear {
      transform-origin: 100px 62px;
      animation: spin-slow 16s linear infinite;
    }

    @keyframes pulse-visor {
      0%, 100% { opacity: 0.78; filter: drop-shadow(0 0 6px rgba(244, 63, 94, 0.8)); }
      50% { opacity: 1; filter: drop-shadow(0 0 14px rgba(34, 211, 238, 0.95)); }
    }
    .visor-glow {
      animation: pulse-visor 2.4s ease-in-out infinite;
    }

    @keyframes telegram-pulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(42, 171, 238, 0.45); }
      50% { box-shadow: 0 0 0 6px rgba(42, 171, 238, 0); }
    }
    .tg-btn-glow {
      animation: telegram-pulse 2.6s infinite;
    }
  </style>
</head>
<body class="flex flex-col min-h-screen text-slate-200 pb-20 sm:pb-24">

  <!-- ===================================================================== -->
  <!-- SPLASH / LOADING SCREEN (TELEGRAM MINI APP STYLE)                     -->
  <!-- ===================================================================== -->
  <div id="splash-screen" class="fixed inset-0 z-50 bg-[#050810] flex flex-col items-center justify-between px-5 py-8 transition-opacity duration-500">
    <!-- Top Mini-App Header Strip -->
    <div class="w-full max-w-md flex items-center justify-between text-xs text-slate-400 font-mono-tech">
      <span class="flex items-center gap-1.5">
        <span class="w-2 h-2 rounded-full bg-cyan-400 animate-ping"></span>
        <span>ARK-09 // TERMINAL</span>
      </span>
      <a href="https://t.me/Dooms0238" target="_blank" rel="noopener noreferrer"
         class="flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-[#2AABEE]/15 border border-[#2AABEE]/40 text-[#54c3ff] hover:bg-[#2AABEE]/25 transition">
        <svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24">
          <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/>
        </svg>
        <span>@Dooms0238</span>
      </a>
    </div>

    <!-- Title + Alpha Season Ribbon -->
    <div class="text-center space-y-2.5 mt-2">
      <h1 class="glitch-title text-2xl sm:text-4xl font-extrabold tracking-wider text-white uppercase">
        AETHERFALL: CHRONO
      </h1>
      <div class="inline-flex items-center gap-2">
        <span class="h-[2px] w-4 bg-cyan-400"></span>
        <span class="px-5 py-1 bg-gradient-to-r from-rose-600 via-amber-600 to-rose-600 text-white font-mono-tech text-xs sm:text-sm font-extrabold tracking-widest uppercase rounded shadow-lg shadow-rose-600/30">
          ALPHA SEASON
        </span>
        <span class="h-[2px] w-4 bg-cyan-400"></span>
      </div>
    </div>

    <!-- Custom Vector SVG Logo: Cybernetic Chrono-Guardian Emblem -->
    <div class="relative flex items-center justify-center my-2">
      <div class="absolute w-52 h-52 rounded-full bg-cyan-500/10 blur-2xl"></div>
      <div class="absolute w-36 h-36 rounded-full bg-rose-500/15 blur-xl"></div>

      <svg class="w-48 h-52 sm:w-56 sm:h-60 relative z-10 drop-shadow-[0_10px_25px_rgba(0,0,0,0.85)]" viewBox="0 0 200 220" fill="none" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <linearGradient id="gearGrad" x1="100" y1="15" x2="100" y2="95" gradientUnits="userSpaceOnUse">
            <stop offset="0%" stop-color="#f43f5e"/>
            <stop offset="55%" stop-color="#f59e0b"/>
            <stop offset="100%" stop-color="#22d3ee"/>
          </linearGradient>
          <linearGradient id="armorGrad" x1="40" y1="65" x2="160" y2="195" gradientUnits="userSpaceOnUse">
            <stop offset="0%" stop-color="#cbd5e1"/>
            <stop offset="50%" stop-color="#64748b"/>
            <stop offset="100%" stop-color="#1e293b"/>
          </linearGradient>
          <linearGradient id="darkPlate" x1="100" y1="70" x2="100" y2="190" gradientUnits="userSpaceOnUse">
            <stop offset="0%" stop-color="#0f172a"/>
            <stop offset="100%" stop-color="#020617"/>
          </linearGradient>
        </defs>

        <!-- Rotating Chrono-Gear Crown -->
        <g class="animate-gear">
          <circle cx="100" cy="62" r="34" stroke="url(#gearGrad)" stroke-width="8" stroke-dasharray="11 7"/>
          <circle cx="100" cy="62" r="22" fill="#090d16" stroke="#22d3ee" stroke-width="2.5"/>
          <circle cx="100" cy="62" r="9" fill="url(#gearGrad)"/>
        </g>

        <!-- Outer Cybernetic Guardian Helmet Shell -->
        <path d="M44 76 L64 62 L136 62 L156 76 L151 136 L130 184 L100 198 L70 184 L49 136 Z"
              fill="url(#armorGrad)" stroke="#38bdf8" stroke-width="2"/>

        <!-- Inner Faceplate & Tactical Visor Recess -->
        <path d="M56 84 L144 84 L140 130 L122 172 L100 183 L78 172 L60 130 Z"
              fill="url(#darkPlate)" stroke="#475569" stroke-width="1.5"/>

        <!-- Glowing Cyber-Optics / Visor Slits -->
        <g class="visor-glow">
          <polygon points="64,102 94,110 90,118 66,112" fill="#22d3ee"/>
          <polygon points="136,102 106,110 110,118 134,112" fill="#22d3ee"/>
          <circle cx="80" cy="110" r="3" fill="#ffffff"/>
          <circle cx="120" cy="110" r="3" fill="#ffffff"/>
        </g>

        <!-- Central Nasal Bridge & Respirator Grille -->
        <polygon points="100,114 108,136 100,141 92,136" fill="#334155" stroke="#22d3ee" stroke-width="1"/>
        <path d="M76 150 H124 M80 158 H120 M85 166 H115" stroke="#64748b" stroke-width="2.5" stroke-linecap="round"/>

        <!-- Cheek Hydraulic Pistons -->
        <line x1="57" y1="136" x2="72" y2="168" stroke="#f59e0b" stroke-width="3" stroke-linecap="round"/>
        <line x1="143" y1="136" x2="128" y2="168" stroke="#f59e0b" stroke-width="3" stroke-linecap="round"/>
      </svg>
    </div>

    <!-- Tip for Organics -->
    <div class="max-w-sm text-center space-y-1.5 px-3">
      <div class="text-sm font-bold text-amber-400 tracking-wide">
        Совет для органиков
      </div>
      <p id="splash-tip-text" class="text-xs sm:text-sm text-slate-300 leading-relaxed min-h-[2.5rem]">
        Нейросеть Ковчега — ваш главный союзник. Улучшайте ядро и вовремя делайте ребут сервера.
      </p>
    </div>

    <!-- Loading Progress Bar & Enter Action -->
    <div class="w-full max-w-md space-y-3">
      <div class="relative w-full h-8 bg-slate-900/95 border border-cyan-500/35 rounded-lg overflow-hidden p-0.5 shadow-inner">
        <div id="splash-progress-bar" class="h-full bg-gradient-to-r from-cyan-600 via-sky-500 to-amber-500 rounded-md transition-all duration-150" style="width: 12%"></div>
        <div class="absolute inset-0 flex items-center justify-center">
          <span id="splash-status-text" class="font-mono-tech text-[11px] sm:text-xs font-bold tracking-widest text-white drop-shadow">
            REQUESTING_CHRONO_DATA...
          </span>
        </div>
      </div>

      <div class="flex items-center justify-between gap-2">
        <button id="btn-enter-game" onclick="Splash.finish()"
          class="btn-tactile flex-1 py-2.5 px-4 rounded-xl bg-gradient-to-r from-cyan-600 to-sky-600 hover:from-cyan-500 hover:to-sky-500 text-white text-xs sm:text-sm font-extrabold tracking-wider uppercase shadow-lg shadow-cyan-900/40">
          Войти в Цитадель
        </button>
        <a href="https://t.me/Dooms0238" target="_blank" rel="noopener noreferrer"
          class="btn-tactile py-2.5 px-3.5 rounded-xl bg-[#2AABEE]/20 border border-[#2AABEE]/50 hover:bg-[#2AABEE]/30 text-[#54c3ff] text-xs font-bold flex items-center gap-1.5">
          <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
            <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/>
          </svg>
          <span>Канал</span>
        </a>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- TOP TELEMETRY & MINI-APP STATUS HEADER                                -->
  <!-- ===================================================================== -->
  <header class="sticky top-0 z-40 glass-panel border-b border-cyan-500/20 px-3 py-2 sm:px-6">
    <div class="max-w-7xl mx-auto flex flex-col gap-2">

      <!-- Row 1: Mini-App Telemetry Strip (Version, Memory, Crystals +, Telegram Channel, Audio) -->
      <div class="flex items-center justify-between gap-1.5 border-b border-slate-800/80 pb-2">
        <!-- Brand + Version -->
        <div class="flex items-center gap-2">
          <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-cyan-500/20 to-rose-500/20 border border-cyan-400/40 flex items-center justify-center shrink-0">
            <svg class="w-5 h-5 text-cyan-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="9" stroke-dasharray="4 2"></circle>
              <circle cx="12" cy="12" r="3.5" class="text-amber-400" stroke="currentColor"></circle>
            </svg>
          </div>
          <div>
            <div class="flex items-center gap-1.5">
              <span class="text-xs sm:text-sm font-extrabold tracking-wide text-white">AETHERFALL</span>
              <span class="text-[9px] font-mono-tech px-1.5 py-0.2 rounded bg-rose-500/20 text-rose-300 border border-rose-500/40 font-bold">ALPHA</span>
            </div>
            <div class="text-[10px] font-mono-tech text-slate-400 leading-none">v1.0.4-alpha • <span id="citadel-tier-badge" class="text-cyan-400">РАНГ I</span></div>
          </div>
        </div>

        <!-- Telemetry Counters & Telegram Channel Button -->
        <div class="flex items-center gap-1.5 sm:gap-2">
          <!-- Server Memory / Ping Indicator -->
          <div class="hidden md:flex items-center gap-1.5 bg-slate-900/90 border border-slate-700/80 rounded-lg px-2.5 py-1 font-mono-tech text-[11px] text-slate-300">
            <span class="text-cyan-400">🗄️</span>
            <span id="telemetry-mem">2.04MB</span>
          </div>

          <!-- Chrono-Crystals Counter with + Button -->
          <div class="flex items-center gap-1.5 bg-slate-900/90 border border-purple-500/35 rounded-lg pl-2 pr-1 py-1 font-mono-tech">
            <span class="text-xs">💠</span>
            <span id="res-crystals" class="text-xs font-bold text-purple-300">15</span>
            <button onclick="Game.synthesizeBonusCrystal()" title="Синтезировать +1 Хроно-кристалл за 80 Энергии"
              class="btn-tactile w-5 h-5 rounded bg-rose-600 hover:bg-rose-500 text-white text-xs font-extrabold flex items-center justify-center leading-none">
              +
            </button>
          </div>

          <!-- CLICKABLE TELEGRAM CHANNEL ICON -->
          <a href="https://t.me/Dooms0238" target="_blank" rel="noopener noreferrer"
             title="Наш Telegram-канал: @Dooms0238"
             class="tg-btn-glow btn-tactile flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-gradient-to-r from-[#229ED9] to-[#2AABEE] text-white text-xs font-bold shadow-md shadow-sky-500/25">
            <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24">
              <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/>
            </svg>
            <span class="hidden sm:inline">Telegram</span>
          </a>

          <!-- Audio Controls -->
          <button id="btn-toggle-music" onclick="AudioEngine.toggleMusic()" title="Фоновая музыка (Синтезатор)"
            class="btn-tactile px-2 py-1.5 rounded-xl bg-slate-800/90 border border-slate-700 hover:border-cyan-400/50 text-xs font-medium flex items-center gap-1 text-slate-300">
            <span id="icon-music">🔇</span>
          </button>
          <button id="btn-toggle-sfx" onclick="AudioEngine.toggleSfx()" title="Звуковые эффекты"
            class="btn-tactile px-2 py-1.5 rounded-xl bg-slate-800/90 border border-cyan-500/40 text-xs font-medium flex items-center gap-1 text-cyan-300">
            <span id="icon-sfx">🔊</span>
          </button>
          <button onclick="UI.openModal('modal-settings')" title="Настройки и статистика"
            class="btn-tactile p-1.5 rounded-xl bg-slate-800/90 border border-slate-700 hover:border-slate-500 text-xs text-slate-300">
            ⚙️
          </button>
        </div>
      </div>

      <!-- Row 2: Server Reboot Boost Banner (Inspired by Screenshot #2) -->
      <div class="bg-gradient-to-r from-emerald-950/70 via-slate-900/90 to-cyan-950/70 border border-emerald-500/30 rounded-xl px-3 py-1.5 flex items-center justify-between gap-2">
        <div class="flex items-center gap-2.5 min-w-0">
          <div class="w-8 h-8 rounded-full bg-emerald-500/15 border border-emerald-400/40 flex items-center justify-center text-emerald-400 shrink-0">
            🔄
          </div>
          <div class="min-w-0">
            <div class="text-xs font-bold text-white truncate flex items-center gap-2">
              <span>Сервер производства</span>
              <span id="reboot-boost-badge" class="hidden text-[10px] font-mono-tech px-1.5 py-0.2 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-400/40">
                x2.0 АКТИВНО
              </span>
            </div>
            <div class="text-[10px] sm:text-[11px] font-mono-tech text-emerald-300/90 flex items-center gap-3">
              <span id="reboot-timer-text">Готов к ребуту</span>
              <span class="text-slate-400">Статус: <span class="text-emerald-400">200 OK</span></span>
            </div>
          </div>
        </div>
        <button id="btn-server-reboot" onclick="Game.triggerServerReboot()"
          class="btn-tactile shrink-0 px-3.5 py-1.5 rounded-lg bg-slate-100 hover:bg-white text-slate-950 text-xs font-extrabold tracking-wide shadow">
          Ребут
        </button>
      </div>

      <!-- Row 3: Resource Storage Cards (+Rate/h, -Drain/h, Max Storage) -->
  
