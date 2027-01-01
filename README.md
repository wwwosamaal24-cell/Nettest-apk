<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <title>SPEEDTEST — قياس سرعة الإنترنت</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            stBg: '#0b0e18',
            stCard: '#14192a',
            stCard2: '#1b2238',
            stBorder: '#262e49',
            stCyan: '#14c9eb',
            stSky: '#23a6f0',
            stGreen: '#2dd4bf',
            stPurple: '#a855f7',
            stYellow: '#facc15',
            stMuted: '#8892b0'
          }
        }
      }
    };
  </script>
  <style>
    :root {
      --sat: env(safe-area-inset-top, 0px);
      --sab: env(safe-area-inset-bottom, 0px);
    }
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }
    html, body {
      margin: 0;
      padding: 0;
      background: #070911;
      color: #f8fafc;
      font-family: 'Segoe UI', 'Tajawal', 'Cairo', Tahoma, Arial, sans-serif;
      min-height: 100vh;
      overflow-x: hidden;
    }
    .app-shell {
      background: radial-gradient(circle at 50% 25%, #121830 0%, #0b0e18 52%, #070911 100%);
      min-height: 100dvh;
      padding-top: var(--sat);
      padding-bottom: calc(74px + var(--sab));
    }
    .go-ring-outer {
      position: relative;
      width: 236px;
      height: 236px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      user-select: none;
      transition: transform 0.18s ease, box-shadow 0.3s ease;
      background: radial-gradient(circle, rgba(20, 201, 235, 0.08) 0%, rgba(11, 14, 24, 0.92) 72%);
      box-shadow: 0 0 0 2px rgba(20, 165, 235, 0.65), 0 0 42px rgba(20, 180, 240, 0.22);
    }
    .go-ring-outer:active {
      transform: scale(0.95);
    }
    .go-ring-inner {
      position: absolute;
      inset: 10px;
      border-radius: 9999px;
      border: 2.5px solid #1bc3f3;
      box-shadow: inset 0 0 24px rgba(27, 195, 243, 0.25), 0 0 18px rgba(27, 195, 243, 0.28);
      pointer-events: none;
    }
    .go-ring-pulse {
      position: absolute;
      inset: -6px;
      border-radius: 9999px;
      border: 2px solid rgba(35, 166, 240, 0.45);
      animation: pulseRing 2.8s cubic-bezier(0.22, 1, 0.36, 1) infinite;
      pointer-events: none;
    }
    @keyframes pulseRing {
      0% { transform: scale(0.96); opacity: 0.7; }
      70% { transform: scale(1.13); opacity: 0; }
      100% { transform: scale(1.13); opacity: 0; }
    }
    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }
    .safe-bottom {
      padding-bottom: max(10px, var(--sab));
    }
    .slide-up {
      animation: slideUp 0.24s cubic-bezier(0.22, 1, 0.36, 1);
    }
    @keyframes slideUp {
      from { transform: translateY(20px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    .fade-in {
      animation: fadeIn 0.2s ease;
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    .drawer-panel {
      transition: transform 0.26s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    .star-btn {
      transition: transform 0.14s ease, color 0.14s ease;
    }
    .star-btn:active {
      transform: scale(1.22);
    }
    .map-grid {
      background-image:
        linear-gradient(rgba(148, 163, 184, 0.06) 1px, transparent 1px),
        linear-gradient(90deg, rgba(148, 163, 184, 0.06) 1px, transparent 1px);
      background-size: 28px 28px;
    }
  </style>
</head>
<body>
  <div class="app-shell mx-auto max-w-md relative flex flex-col">
    <header class="sticky top-0 z-30 flex items-center justify-between px-4 h-14 bg-[#0b0e18]/90 backdrop-blur-xl border-b border-white/[0.04]">
      <div class="flex items-center gap-1">
        <button id="btn-menu" type="button" aria-label="القائمة" class="w-11 h-11 rounded-full flex items-center justify-center text-white/90 hover:bg-white/10 active:scale-95 transition">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
        </button>
        <button id="btn-share-top" type="button" aria-label="مشاركة النتيجة" class="hidden w-11 h-11 rounded-full flex items-center justify-center text-white/85 hover:bg-white/10 active:scale-95 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2M12 4v11m0-11L8 8m4-4l4 4"/>
          </svg>
        </button>
      </div>

      <div class="flex items-center gap-2 select-none pointer-events-none">
        <svg class="w-6 h-6 text-[#9aa4c2]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" d="M4.93 17a9 9 0 1114.14 0"/>
          <path stroke-linecap="round" d="M12 13l4-3.5"/>
          <circle cx="12" cy="13" r="1.2" fill="currentColor"/>
        </svg>
        <span class="text-[15px] font-bold tracking-[0.14em] text-[#b8c1d9]">SPEEDTEST</span>
      </div>

      <div class="flex items-center justify-end w-[88px]">
        <button id="btn-close-result" type="button" aria-label="العودة للبداية" class="hidden w-11 h-11 rounded-full flex items-center justify-center text-white/85 hover:bg-white/10 active:scale-95 transition">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" d="M6 6l12 12M18 6L6 18"/>
          </svg>
        </button>
        <button id="btn-quick-history" type="button" aria-label="السجل" class="w-11 h-11 rounded-full flex items-center justify-center text-white/75 hover:bg-white/10 active:scale-95 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 2m6-2a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
        </button>
      </div>
    </header>

    <main class="flex-1 flex flex-col px-4 pb-3">
      <section id="tab-speed" class="flex-1 flex flex-col">
        <div id="speed-idle-view" class="flex-1 flex flex-col justify-between min-h-[calc(100dvh-150px)]">
          <div class="flex items-center justify-between pt-3 px-1">
            <span id="net-status-pill" class="inline-flex items-center gap-1.5 text-[11px] font-semibold px-3 py-1 rounded-full bg-white/[0.05] border border-white/[0.08] text-emerald-300">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              <span id="net-status-text">متصل بالشبكة</span>
            </span>
            <button id="btn-idle-unit" type="button" class="text-[11px] font-bold px-3 py-1 rounded-full bg-white/[0.05] border border-white/[0.08] text-[#9aa4c2] hover:text-white transition">
              Mbps
            </button>
          </div>

          <div class="flex-1 flex flex-col items-center justify-center py-10">
            <button id="btn-go" type="button" class="go-ring-outer" aria-label="ابدأ اختبار السرعة">
              <span class="go-ring-pulse"></span>
              <span class="go-ring-inner"></span>
              <span class="relative z-10 flex flex-col items-center">
                <span class="text-[52px] font-bold leading-none text-white tracking-tight">ابدأ</span>
              </span>
            </button>
            <p id="idle-server-hint" class="mt-7 text-xs text-[#8892b0] flex items-center gap-1.5">
              <svg class="w-3.5 h-3.5 text-[#14c9eb]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <circle cx="12" cy="12" r="9"/>
                <path stroke-linecap="round" d="M12 7v5l3 2"/>
              </svg>
              <span id="idle-duration-hint">تنزيل 10ث · تحميل 10ث · اختيار خادم تلقائي</span>
            </p>
          </div>

          <button id="btn-open-server-card" type="button" class="w-full text-right bg-[#14192a]/95 hover:bg-[#192038] border border-white/[0.08] rounded-t-[24px] rounded-b-[16px] px-5 pt-2.5 pb-4 transition active:scale-[0.99] shadow-[0_-8px_30px_rgba(0,0,0,0.45)]">
            <div class="w-10 h-1 rounded-full bg-white/20 mx-auto mb-3"></div>
            <div class="flex items-center justify-between gap-3">
              <div class="min-w-0 flex-1">
                <div id="idle-isp-name" class="text-[16px] font-semibold text-white truncate">High Speed For Internet Services</div>
                <div class="flex items-center gap-2 mt-0.5 text-[13px] text-[#8892b0]">
                  <span id="idle-device-name" class="truncate">Android Device</span>
                  <span class="text-white/20">•</span>
                  <span id="idle-server-label" class="text-[#14c9eb] truncate">خادم تلقائي</span>
                </div>
              </div>
              <div class="w-11 h-11 rounded-full border border-white/20 bg-white/[0.04] flex items-center justify-center shrink-0">
                <svg id="idle-net-icon" class="w-5 h-5 text-[#b8c1d9]" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
                  <path stroke-linecap="round" d="M5 12.55a11 11 0 0114.08 0M1.42 9a16 16 0 0121.16 0M8.53 16.11a6 6 0 016.95 0"/>
                  <circle cx="12" cy="19" r="1" fill="currentColor"/>
                </svg>
              </div>
            </div>
          </button>
        </div>

        <div id="speed-running-view" class="hidden flex-1 flex-col justify-between py-3 gap-3">
          <div class="flex items-center justify-between gap-2">
            <span id="run-phase-badge" class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-bold bg-[#14c9eb]/15 text-[#14c9eb] border border-[#14c9eb]/30">
              <span id="run-phase-dot" class="w-2 h-2 rounded-full bg-[#14c9eb] animate-pulse"></span>
              <span id="run-phase-text">فحص واختيار أسرع خادم...</span>
            </span>
            <span id="run-timer-badge" class="tabular-nums text-xs font-extrabold px-3 py-1.5 rounded-full bg-white/[0.06] border border-white/10 text-white">
              10.0 ث
            </span>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div id="run-dl-card" class="bg-[#14192a] border border-[#2dd4bf]/60 rounded-2xl p-3.5 transition-colors">
              <div class="flex items-center justify-between text-xs text-[#9aa4c2] mb-1">
                <span class="font-bold">تنزيل</span>
                <span class="w-5 h-5 rounded-full border border-[#2dd4bf] text-[#2dd4bf] flex items-center justify-center text-[11px]">↓</span>
              </div>
              <div class="flex items-baseline justify-between gap-1">
                <span id="run-dl-val" class="text-[26px] font-extrabold tabular-nums text-white">0.00</span>
                <span class="unit-lbl text-[11px] text-[#8892b0] font-semibold">Mbps</span>
              </div>
            </div>
            <div id="run-ul-card" class="bg-[#14192a] border border-white/[0.08] rounded-2xl p-3.5 transition-colors">
              <div class="flex items-center justify-between text-xs text-[#9aa4c2] mb-1">
                <span class="font-bold">تحميل</span>
                <span class="w-5 h-5 rounded-full border border-[#a855f7] text-[#a855f7] flex items-center justify-center text-[11px]">↑</span>
              </div>
              <div class="flex items-baseline justify-between gap-1">
                <span id="run-ul-val" class="text-[26px] font-extrabold tabular-nums text-white">0.00</span>
                <span class="unit-lbl text-[11px] text-[#8892b0] font-semibold">Mbps</span>
              </div>
            </div>
          </div>

          <div class="relative mx-auto w-[274px] h-[274px] flex items-center justify-center">
            <svg viewBox="0 0 300 300" class="w-full h-full overflow-visible">
              <defs>
                <linearGradient id="grad-dl" x1="0%" y1="100%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#0ea5e9"/>
                  <stop offset="55%" stop-color="#14c9eb"/>
                  <stop offset="100%" stop-color="#2dd4bf"/>
                </linearGradient>
                <linearGradient id="grad-ul" x1="0%" y1="100%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#6366f1"/>
                  <stop offset="60%" stop-color="#a855f7"/>
                  <stop offset="100%" stop-color="#ec4899"/>
                </linearGradient>
                <linearGradient id="grad-ping" x1="0%" y1="100%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#facc15"/>
                  <stop offset="100%" stop-color="#2dd4bf"/>
                </linearGradient>
              </defs>
              <path id="gauge-track" d="" fill="none" stroke="rgba(255,255,255,0.08)" stroke-width="16" stroke-linecap="round"/>
              <path id="gauge-arc" d="" fill="none" stroke="url(#grad-dl)" stroke-width="16" stroke-linecap="round"/>
              <g id="gauge-ticks"></g>
              <circle id="gauge-tip" cx="150" cy="150" r="7" fill="#ffffff" opacity="0"/>
            </svg>
            <div class="absolute inset-0 flex flex-col items-center justify-center pt-4 pointer-events-none">
              <span id="gauge-main-num" class="text-[52px] font-black leading-none tabular-nums text-white tracking-tight">0.0</span>
              <span id="gauge-main-unit" class="text-sm font-bold text-[#8892b0] mt-1.5">Mbps</span>
              <div class="mt-4 flex items-center gap-2 text-[11px] font-semibold text-[#9aa4c2] bg-white/[0.05] px-3 py-1 rounded-full">
                <span id="run-bytes">0.0 MB</span>
                <span class="text-white/25">|</span>
                <span id="run-pct" class="tabular-nums">0%</span>
              </div>
            </div>
          </div>

          <div class="flex items-center justify-around bg-[#14192a]/90 border border-white/[0.07] rounded-2xl py-2.5 px-3 text-xs tabular-nums">
            <div class="flex items-center gap-1.5">
              <span class="w-4 h-4 rounded-full border border-[#facc15] text-[#facc15] flex items-center justify-center text-[9px]">⇄</span>
              <span class="text-[#8892b0]">بينج</span>
              <span id="run-ping-idle" class="font-bold text-white">--</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-4 h-4 rounded-full border border-[#2dd4bf] text-[#2dd4bf] flex items-center justify-center text-[9px]">↓</span>
              <span id="run-ping-dl" class="font-bold text-white">--</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-4 h-4 rounded-full border border-[#a855f7] text-[#a855f7] flex items-center justify-center text-[9px]">↑</span>
              <span id="run-ping-ul" class="font-bold text-white">--</span>
            </div>
            <div class="flex items-center gap-1.5">
              <span class="text-[#8892b0]">توتر</span>
              <span id="run-jitter" class="font-bold text-white">--</span>
            </div>
          </div>

          <div class="bg-[#14192a] border border-white/[0.07] rounded-2xl p-3">
            <svg id="run-chart-svg" viewBox="0 0 420 96" class="w-full h-24" preserveAspectRatio="none"></svg>
            <div class="mt-2 w-full h-1.5 rounded-full bg-white/[0.07] overflow-hidden">
              <div id="run-overall-bar" class="h-full rounded-full bg-gradient-to-l from-[#a855f7] via-[#14c9eb] to-[#2dd4bf] transition-all duration-150" style="width: 0%"></div>
            </div>
          </div>

          <button id="btn-stop-test" type="button" class="w-full h-12 rounded-2xl bg-rose-500/15 hover:bg-rose-500/25 border border-rose-400/35 text-rose-200 font-bold text-sm transition active:scale-[0.98]">
            إيقاف الاختبار
          </button>
        </div>

        <div id="speed-result-view" class="hidden flex-col gap-3 pt-2 pb-2 slide-up">
          <div class="grid grid-cols-2 gap-3">
            <div class="bg-[#14192a] border border-[#2a3350] rounded-2xl p-3.5 min-h-[112px] flex flex-col justify-between">
              <div class="flex items-center justify-between">
                <span class="text-[15px] font-bold text-white">تنزيل</span>
                <span class="w-6 h-6 rounded-full border-[1.8px] border-[#2dd4bf] text-[#2dd4bf] flex items-center justify-center text-xs font-bold">↓</span>
              </div>
              <div>
                <div id="res-download" class="text-[36px] font-black leading-none text-white tabular-nums">0.00</div>
                <div class="unit-lbl text-xs font-semibold text-[#8892b0] mt-1.5">Mbps</div>
              </div>
            </div>

            <div class="bg-[#14192a] border border-[#2a3350] rounded-2xl p-3.5 min-h-[112px] flex flex-col justify-between">
              <div class="flex items-center justify-between">
                <span class="text-[15px] font-bold text-white">تحميل</span>
                <span class="w-6 h-6 rounded-full border-[1.8px] border-[#a855f7] text-[#a855f7] flex items-center justify-center text-xs font-bold">↑</span>
              </div>
              <div>
                <div id="res-upload" class="text-[36px] font-black leading-none text-white tabular-nums">0.00</div>
                <div class="unit-lbl text-xs font-semibold text-[#8892b0] mt-1.5">Mbps</div>
              </div>
            </div>
          </div>

          <div class="flex items-center justify-between flex-wrap gap-y-2 px-1 py-1 text-[13px] tabular-nums">
            <div class="flex items-center gap-2.5">
              <span class="text-[#8892b0] font-semibold">بينج <span class="text-[11px]">ms</span></span>
              <span class="inline-flex items-center gap-1 text-white font-bold" title="بينج خامل">
                <span class="w-[18px] h-[18px] rounded-full border border-[#facc15] text-[#facc15] flex items-center justify-center text-[10px]">⇄</span>
                <span id="res-ping-idle">0</span>
              </span>
              <span class="inline-flex items-center gap-1 text-white font-bold" title="بينج أثناء التنزيل">
                <span class="w-[18px] h-[18px] rounded-full border border-[#2dd4bf] text-[#2dd4bf] flex items-center justify-center text-[10px]">↓</span>
                <span id="res-ping-dl">0</span>
              </span>
              <span class="inline-flex items-center gap-1 text-white font-bold" title="بينج أثناء التحميل">
                <span class="w-[18px] h-[18px] rounded-full border border-[#a855f7] text-[#a855f7] flex items-center justify-center text-[10px]">↑</span>
                <span id="res-ping-ul">0</span>
              </span>
            </div>
            <div class="flex items-center gap-1.5">
              <svg class="w-4 h-4 text-[#8892b0]" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                <circle cx="12" cy="12" r="9"/>
                <path stroke-linecap="round" d="M7 12c1.2-3 2.5-3 3.7 0s2.5 3 3.7 0 2-2 2.6 0"/>
              </svg>
              <span class="text-[#8892b0] font-semibold">توتر الإرسال <span class="text-[11px]">ms</span></span>
              <span id="res-jitter" class="text-white font-bold">0</span>
            </div>
          </div>

          <div id="res-activities-grid" class="grid grid-cols-4 gap-2 pt-1 pb-1"></div>

          <div id="res-activity-detail" class="hidden bg-[#1b2238] border border-white/[0.08] rounded-2xl p-4 text-xs text-[#cbd5e1] leading-relaxed"></di
