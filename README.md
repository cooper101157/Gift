<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>🎂 佩佩子生日卷｜5×5 生日限定撕拉樂</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@500;700;900&family=Nunito:wght@700;800;900&display=swap');

    :root {
      --bg-cream: #FFF6F9;
      --card-white: #FFFFFF;
      --pink-main: #FF6B9D;
      --pink-light: #FFD4E5;
      --pink-dark: #D6336C;
      --gold-main: #FFC845;
      --gold-light: #FFF3CC;
      --gold-dark: #B57B00;
      --mint-main: #4FD1B5;
      --lavender-main: #A47EE8;
      --lavender-light: #EFE6FF;
      --text-brown: #573642;
      --text-muted: #9E7B88;
      --shadow-soft: 0 12px 28px rgba(255, 107, 157, 0.2);
      --shadow-card: 0 5px 0 rgba(87, 54, 66, 0.14);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    body {
      font-family: 'Nunito', 'Noto Sans TC', sans-serif;
      background-color: var(--bg-cream);
      background-image:
        radial-gradient(#FFD1E3 2.5px, transparent 2.5px),
        radial-gradient(#FFE599 2.5px, #FFF6F9 2.5px);
      background-size: 38px 38px;
      background-position: 0 0, 19px 19px;
      color: var(--text-brown);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 14px 12px 28px;
      overflow-x: hidden;
      position: relative;
    }

    /* 生日背景漂浮氣球與派對裝飾 */
    .party-decor {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .float-item {
      position: absolute;
      font-size: 1.8rem;
      opacity: 0.45;
      animation: floatUpDown 5.5s ease-in-out infinite;
    }

    .f1 { top: 6%; left: 5%; animation-delay: 0s; }
    .f2 { top: 10%; right: 6%; animation-delay: 1.2s; }
    .f3 { bottom: 12%; left: 6%; animation-delay: 2.1s; }
    .f4 { bottom: 8%; right: 7%; animation-delay: 0.7s; }
    .f5 { top: 46%; left: 2%; font-size: 1.4rem; animation-delay: 1.7s; }
    .f6 { top: 52%; right: 2%; font-size: 1.4rem; animation-delay: 2.8s; }

    /* 頂部控制列 */
    .top-bar {
      width: 100%;
      max-width: 600px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
      position: relative;
      z-index: 2;
      flex-wrap: wrap;
    }

    .badge-prob {
      background: linear-gradient(135deg, #FFFFFF 0%, #FFF9E6 100%);
      border: 2.5px solid #FFD166;
      color: var(--pink-dark);
      font-weight: 900;
      font-size: 0.82rem;
      padding: 5px 12px;
      border-radius: 999px;
      box-shadow: 0 4px 10px rgba(255, 200, 69, 0.22);
      display: flex;
      align-items: center;
      gap: 5px;
    }

    .top-right-group {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .save-badge {
      background: #F2FBF8;
      border: 2px solid #9BE5D3;
      color: #167962;
      font-weight: 800;
      font-size: 0.76rem;
      padding: 5px 10px;
      border-radius: 999px;
      box-shadow: 0 3px 8px rgba(79, 209, 181, 0.14);
    }

    .sound-btn {
      background: #FFFFFF;
      border: 2.5px solid var(--pink-light);
      color: var(--text-brown);
      font-weight: 800;
      font-size: 0.82rem;
      padding: 5px 12px;
      border-radius: 999px;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(255, 107, 157, 0.16);
      transition: transform 0.15s ease;
    }

    .sound-btn:active {
      transform: scale(0.94);
    }

    /* 主容器：生日蛋糕奶油邊框質感 */
    .machine-container {
      width: 100%;
      max-width: 600px;
      background: var(--card-white);
      border-radius: 32px;
      border: 4px solid #FFD6E6;
      box-shadow: var(--shadow-soft), 0 12px 0 #FFC2DA;
      padding: 18px 14px 22px;
      position: relative;
      z-index: 2;
    }

    /* 頂部生日派對三角旗裝飾條 */
    .bunting-strip {
      text-align: center;
      font-size: 0.92rem;
      letter-spacing: 5px;
      margin-bottom: 6px;
      opacity: 0.9;
    }

    /* 標題區 */
    .header {
      text-align: center;
      margin-bottom: 12px;
    }

    .title-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: linear-gradient(135deg, #FF75A0 0%, #FF5288 55%, #FFB74D 100%);
      color: #FFFFFF;
      font-size: 1.4rem;
      font-weight: 900;
      padding: 8px 24px;
      border-radius: 999px;
      letter-spacing: 1px;
      box-shadow: 0 5px 0 #C93264, 0 9px 18px rgba(255, 82, 136, 0.32);
      margin-bottom: 8px;
      text-shadow: 0 2px 2px rgba(168, 25, 74, 0.35);
    }

    .subtitle {
      font-size: 0.86rem;
      color: var(--text-muted);
      font-weight: 700;
    }

    .subtitle strong {
      color: var(--pink-dark);
    }

    /* 狀態儀表板 */
    .status-panel {
      background: linear-gradient(180deg, #FFF8FB 0%, #FFFDF5 100%);
      border: 2px dashed #FFB8D2;
      border-radius: 20px;
      padding: 10px 10px;
      margin-bottom: 12px;
      display: grid;
      grid-template-columns: 1fr 1.15fr 1fr;
      align-items: center;
      gap: 6px;
    }

    .status-box {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
    }

    .status-box.center-box {
      border-left: 2px dashed #FFD1E2;
      border-right: 2px dashed #FFD1E2;
      padding: 0 4px;
    }

    .status-label {
      font-size: 0.72rem;
      color: var(--text-muted);
      font-weight: 800;
      margin-bottom: 2px;
    }

    .status-value {
      font-size: 1.02rem;
      font-weight: 900;
      color: var(--text-brown);
    }

    .stars-wrap {
      display: flex;
      gap: 4px;
      font-size: 1.12rem;
      margin-top: 2px;
    }

    .star {
      transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), filter 0.3s;
      filter: grayscale(1) opacity(0.3);
    }

    .star.active {
      filter: grayscale(0) opacity(1);
      transform: scale(1.2) rotate(8deg);
    }

    /* 連三沒中進度點點 */
    .pity-dots {
      display: flex;
      gap: 5px;
      margin-top: 3px;
    }

    .pity-dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: #F2E4E9;
      border: 2px solid #E3C8D2;
      transition: all 0.25s ease;
    }

    .pity-dot.filled {
      background: var(--lavender-main);
      border-color: #774EC7;
      transform: scale(1.15);
      box-shadow: 0 0 6px rgba(164, 126, 232, 0.6);
    }

    /* 提示橫幅 */
    .banner-msg {
      text-align: center;
      font-size: 0.86rem;
      font-weight: 800;
      padding: 8px 12px;
      border-radius: 14px;
      margin-bottom: 10px;
      transition: all 0.25s ease;
      background: var(--gold-light);
      color: var(--gold-dark);
      border: 2px solid #FFE082;
      line-height: 1.35;
    }

    .banner-msg.celebrate {
      background: #FFE0EC;
      color: #C21E56;
      border-color: #FF94BC;
      animation: bounceSoft 0.6s ease;
    }

    .banner-msg.reveal-mode {
      background: var(--lavender-light);
      color: #5A389E;
      border-color: #C9B2F7;
    }

    .banner-msg.hint-active {
      background: #E6FBF6;
      color: #14755E;
      border-color: #7BE3CA;
    }

    /* 技能按鈕區（連續3次沒中時顯示） */
    .skill-area {
      display: none;
      margin-bottom: 12px;
      animation: popIn 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .skill-area.visible {
      display: block;
    }

    .btn-hint-skill {
      width: 100%;
      padding: 10px 14px;
      border-radius: 16px;
      border: 2.5px solid #936BD9;
      background: linear-gradient(135deg, #B592F2 0%, #8B5EE0 100%);
      color: #FFFFFF;
      font-family: inherit;
      font-size: 0.92rem;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 0 4px 0 #643DB3, 0 8px 16px rgba(139, 94, 224, 0.3);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
      animation: pulseGlow 1.8s infinite;
    }

    .btn-hint-skill:hover {
      transform: translateY(-2px);
    }

    .btn-hint-skill:active {
      transform: translateY(3px);
      box-shadow: 0 1px 0 #643DB3;
    }

    /* 5x5 抽獎網格 */
    .grid-board {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 7px;
      margin-bottom: 16px;
      padding: 4px;
      border-radius: 20px;
      touch-action: none;
    }

    /* 單格抽獎券 */
    .ticket {
      position: relative;
      aspect-ratio: 1 / 1.05;
      border-radius: 15px;
      perspective: 700px;
      cursor: grab;
      transition: transform 0.18s ease, box-shadow 0.2s ease;
      touch-action: none;
    }

    .ticket:active:not(.torn):not(.locked) {
      cursor: grabbing;
    }

    .ticket:hover:not(.torn):not(.locked):not(.dragging) {
      transform: translateY(-2px) scale(1.02);
    }

    .ticket.locked:not(.torn) {
      cursor: not-allowed;
    }

    .ticket.locked:not(.torn) .ticket-cover {
      filter: grayscale(0.25) opacity(0.86);
    }

    /* 2x2 必中範圍高亮標記 */
    .ticket.in-hint-zone::after {
      content: '2×2範圍';
      position: absolute;
      top: -5px;
      right: -3px;
      background: #8B5EE0;
      color: #FFFFFF;
      font-size: 0.56rem;
      font-weight: 900;
      padding: 1px 5px;
      border-radius: 7px;
      z-index: 6;
      box-shadow: 0 2px 5px rgba(100, 61, 179, 0.45);
      pointer-events: none;
    }

    .ticket.in-hint-zone {
      box-shadow: 0 0 0 3px #A47EE8, 0 0 14px rgba(164, 126, 232, 0.8);
      animation: hintBorderPulse 1.3s infinite alternate;
      z-index: 2;
    }

    /* 底層獎項結果面 */
    .ticket-under {
      position: absolute;
      inset: 0;
      border-radius: 15px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 4px 2px;
      text-align: center;
      box-shadow: inset 0 2px 6px rgba(87, 54, 66, 0.08);
      border: 2.5px solid #EEE;
      transition: all 0.3s ease;
    }

    /* 中獎樣式：宏宏子買!!! */
    .ticket-under.prize {
      background: linear-gradient(145deg, #FFF6D1 0%, #FFDCEB 100%);
      border-color: #FF75A0;
    }

    /* 未中獎樣式：自己買! */
    .ticket-under.miss {
      background: #F7F3F5;
      border-color: #E3D7DC;
    }

    /* 玩家親手撕開的視覺強化 */
    .ticket.torn.player-opened .ticket-under.prize {
      background: linear-gradient(145deg, #FFE47A 0%, #FF96BC 100%);
      border: 2.5px solid #E83874;
      box-shadow: 0 5px 12px rgba(232, 56, 116, 0.28);
    }

    .ticket.torn.player-opened .ticket-under.miss {
      background: #F0EBEF;
      border: 2.5px solid #D1C3C9;
    }

    /* 未撕開但開牌檢視的半透明區分樣式 */
    .ticket.torn.auto-revealed .ticket-under {
      opacity: 0.65;
      border-style: dashed;
    }

    .prize-icon {
      font-size: 1.55rem;
      line-height: 1.08;
      margin-bottom: 2px;
    }

    .ticket.torn.player-opened.just-opened .prize-icon {
      animation: popIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .prize-title {
      font-size: 0.72rem;
      font-weight: 900;
      line-height: 1.15;
      word-break: keep-all;
    }

    .ticket-under.prize .prize-title {
      color: #C91854;
      text-shadow: 0 1px 0 rgba(255, 255, 255, 0.85);
    }

    .ticket-under.miss .prize-title {
      color: #7D6870;
    }

    .status-tag {
      position: absolute;
      top: 3px;
      right: 3px;
      font-size: 0.54rem;
      font-weight: 900;
      padding: 1px 4px;
      border-radius: 5px;
      background: rgba(255, 255, 255, 0.9);
      color: var(--text-brown);
      border: 1px solid rgba(87, 54, 66, 0.14);
      pointer-events: none;
    }

    .ticket.auto-revealed .status-tag {
      background: #EFE6FF;
      color: #6741B8;
      border-color: #C9B2F7;
    }

    /* 表層可撕拉生日禮物紙蓋 */
    .ticket-cover {
      position: absolute;
      inset: 0;
      border-radius: 15px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: var(--shadow-card);
      border: 2.5px solid rgba(255, 255, 255, 0.85);
      transform-origin: right bottom;
      transition: transform 0.35s cubic-bezier(0.25, 1, 0.5, 1), opacity 0.35s ease;
      overflow: hidden;
      z-index: 3;
      will-change: transform, opacity;
    }

    .ticket.dragging .ticket-cover {
      transition: none !important;
    }

    /* 撕紙齒孔線裝飾（左側撕拉起點） */
    .ticket-cover::before {
      content: '';
      position: absolute;
      top: 5px;
      bottom: 5px;
      left: 6px;
      border-left: 2px dashed rgba(255, 255, 255, 0.88);
      pointer-events: none;
    }

    /* 生日禮物緞帶微光斜紋 */
    .ticket-cover::after {
      content: '';
      position: absolute;
      inset: 0;
      background: repeating-linear-gradient(
        -45deg,
        rgba(255, 255, 255, 0.12),
        rgba(255, 255, 255, 0.12) 6px,
        transparent 6px,
        transparent 12px
      );
      pointer-events: none;
    }

    /* 撕紙時動態出現的紙張折邊白光陰影 */
    .peel-fold {
      position: absolute;
      top: 0;
      bottom: 0;
      left: 0;
      width: 14px;
      background: linear-gradient(90deg, rgba(255,255,255,0.94) 0%, rgba(255,255,255,0.35) 60%, rgba(0,0,0,0.08) 100%);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.12s ease;
    }

    .ticket.dragging .peel-fold {
      opacity: 1;
    }

    /* 生日派對馬卡龍多色循環 */
    .cover-0 { background: linear-gradient(135deg, #FF94B8 0%, #FF6395 100%); }
    .cover-1 { background: linear-gradient(135deg, #FFDF78 0%, #FFC13B 100%); }
    .cover-2 { background: linear-gradient(135deg, #7CE6CE 0%, #45C4A8 100%); }
    .cover-3 { background: linear-gradient(135deg, #BCA2F2 0%, #9673DB 100%); }
    .cover-4 { background: linear-gradient(135deg, #FFAC8E 0%, #FF825C 100%); }

    .cover-num {
      font-size: 0.9rem;
      font-weight: 900;
      color: #FFFFFF;
      text-shadow: 0 2px 0 rgba(87, 54, 66, 0.22);
      line-height: 1.1;
      padding-left: 5px;
      position: relative;
      z-index: 1;
    }

    .cover-hint {
      font-size: 0.61rem;
      font-weight: 800;
      color: rgba(255, 255, 255, 0.98);
      background: rgba(87, 54, 66, 0.2);
      padding: 1px 6px;
      border-radius: 999px;
      margin-top: 3px;
      margin-left: 5px;
      display: flex;
      align-items: center;
      gap: 2px;
      position: relative;
      z-index: 1;
    }

    /* 完整撕開飛離動畫 */
    .ticket.torn .ticket-cover {
      pointer-events: none;
      transform: translate(115%, 35%) rotate(28deg) scale(0.75) !important;
      opacity: 0 !important;
    }

    /* 底部操作按鈕區 */
    .action-area {
      display: flex;
      flex-direction: column;
      gap: 9px;
    }

    .btn-main {
      width: 100%;
      padding: 13px 18px;
      border-radius: 18px;
      border: none;
      font-family: inherit;
      font-size: 1.02rem;
      font-weight: 900;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }

    .btn-main:active {
      transform: translateY(3px);
    }

    .btn-reveal {
      background: linear-gradient(135deg, #FFD466 0%, #FFB703 100%);
      color: #573642;
      box-shadow: 0 5px 0 #D99200, 0 8px 18px rgba(255, 183, 3, 0.35);
      animation: pulseGlow 1.6s infinite;
    }

    .btn-reset {
      background: linear-gradient(135deg, #FF85B3 0%, #FF5C97 100%);
      color: #FFFFFF;
      box-shadow: 0 5px 0 #C93264, 0 8px 18px rgba(255, 92, 151, 0.35);
    }

    .btn-secondary {
      background: #FFF2F7;
      color: var(--pink-dark);
      border: 2px solid #FFCCE0;
      padding: 9px 14px;
      font-size: 0.85rem;
      box-shadow: none;
    }

    .btn-secondary:hover {
      background: #FFE5EF;
    }

    .hidden {
      display: none !important;
    }

    /* 慶祝彩帶 Canvas */
    #confetti-canvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 999;
    }

    /* 動畫關鍵影格 */
    @keyframes popIn {
      0% { transform: scale(0.3); opacity: 0; }
      75% { transform: scale(1.18); opacity: 1; }
      100% { transform: scale(1); }
    }

    @keyframes bounceSoft {
      0%, 100% { transform: translateY(0); }
      40% { transform: translateY(-5px); }
      70% { transform: translateY(-2px); }
    }

    @keyframes pulseGlow {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.02); }
    }

    @keyframes floatUpDown {
      0%, 100% { transform: translateY(0) rotate(-4deg); }
      50% { transform: translateY(-14px) rotate(5deg); }
    }

    @keyframes hintBorderPulse {
      0% { box-shadow: 0 0 0 3px #A47EE8, 0 0 8px rgba(164, 126, 232, 0.5); }
      100% { box-shadow: 0 0 0 3.5px #7C4DFF, 0 0 18px rgba(124, 77, 255, 0.9); }
    }

    @media (max-width: 440px) {
      .machine-container {
        padding: 15px 9px 18px;
        border-radius: 26px;
      }
      .title-pill {
        font-size: 1.2rem;
        padding: 7px 18px;
      }
      .grid-board {
        gap: 5px;
      }
      .prize-icon {
        font-size: 1.3rem;
      }
      .prize-title {
        font-size: 0.64rem;
      }
      .cover-num {
        font-size: 0.82rem;
      }
      .cover-hint {
        font-size: 0.54rem;
        padding: 1px 4px;
      }
    }
  </style>
</head>
<body>

  <!-- 生日派對漂浮裝飾 -->
  <div class="party-decor" aria-hidden="true">
    <span class="float-item f1">🎈</span>
    <span class="float-item f2">🎂</span>
    <span class="float-item f3">🎁</span>
    <span class="float-item f4">🎉</span>
    <span class="float-item f5">✨</span>
    <span class="float-item f6">🧁</span>
  </div>

  <canvas id="confetti-canvas"></canvas>

  <div class="top-bar">
    <div class="badge-prob">🥳 生日限定 5×5｜4 個大獎</div>
    <div class="top-right-group">
      <span id="saveStatusBadge" class="save-badge">💾 自動存檔</span>
      <button id="soundToggle" class="sound-btn" type="button">🔊 音效：開</button>
    </div>
  </div>

  <main class="machine-container">
    <div class="bunting-strip" aria-hidden="true">🎊🎈🎂🎁🎈🎊</div>

    <header class="header">
      <div class="title-pill">🎂 佩佩子生日卷 🎂</div>
      <p class="subtitle">Happy Birthday！按住禮物格<strong>往右或往下撕拉</strong>，集滿 <strong>4 個大獎</strong> 才重置</p>
    </header>

    <!-- 進度狀態欄 -->
    <section class="status-panel" aria-label="抽獎進度">
      <div class="status-box">
        <span class="status-label">宏宏子買進度</span>
        <span class="status-value" id="winCounterText">0 / 4</span>
        <div class="stars-wrap" id="starsWrap">
          <span class="star" id="star1">🎂</span>
          <span class="star" id="star2">🎂</span>
          <span class="star" id="star3">🎂</span>
          <span class="star" id="star4">🎂</span>
        </div>
      </div>

      <div class="status-box center-box">
        <span class="status-label">連三沒中保底</span>
        <span class="status-value" id="pityCounterText">0 / 3 次</span>
        <div class="pity-dots" id="pityDots">
          <span class="pity-dot" id="dot1"></span>
          <span class="pity-dot" id="dot2"></span>
          <span class="pity-dot" id="dot3"></span>
        </div>
      </div>

      <div class="status-box">
        <span class="status-label">剩餘生日禮物格</span>
        <span class="status-value" id="remainText">25 / 25</span>
      </div>
    </section>

    <!-- 動態提示訊息 -->
    <div class="banner-msg" id="bannerMsg">
      🎁 祝佩佩子生日快樂！按住任一張卡片「往右或往下滑動」撕拉開獎！
    </div>

    <!-- 連三沒中觸發的 2x2 提示按鈕 -->
    <div class="skill-area" id="skillArea">
      <button id="useHintBtn" class="btn-hint-skill" type="button">
        🔮 壽星連三槓保底就緒！點我框出 2×2 必有大獎範圍
      </button>
    </div>

    <!-- 5x5 抽獎網格 -->
    <section class="grid-board" id="gridBoard" aria-label="佩佩子生日卷5乘5抽獎表格"></section>

    <!-- 按鈕操作區 -->
    <div class="action-area">
      <button id="revealAllBtn" class="btn-main btn-reveal hidden" type="button">
        👀 4個生日大獎都抽走啦！查看全部結果（開牌）
      </button>
      <button id="resetRoundBtn" class="btn-main btn-reset hidden" type="button">
        🎂 確認完畢！開啟下一張佩佩子生日卷
      </button>
      <button id="forceResetBtn" class="btn-main btn-secondary" type="button">
        🔄 重新洗牌本張生日卷
      </button>
    </div>
  </main>

  <script>
    // === 遊戲設定常數 ===
    const STORAGE_KEY = 'peipeizi_birthday_lottery_v1';
    const ROWS = 5;
    const COLS = 5;
    const TOTAL_CELLS = ROWS * COLS; // 25 格
    const WIN_COUNT = 4;             // 4 個大獎
    const PITY_THRESHOLD = 3;        // 連續 3 次沒中解鎖 2x2 提示

    const PRIZE_ITEMS = [
      { icon: '🎂', title: '宏宏子買!!!' },
      { icon: '👑', title: '宏宏子買!!!' },
      { icon: '🎁', title: '宏宏子買!!!' },
      { icon: '💎', title: '宏宏子買!!!' }
    ];

    const MISS_ITEMS = [
      { icon: '😭', title: '自己買!' },
      { icon: '💸', title: '自己買!' },
      { icon: '🥺', title: '自己買!' },
      { icon: '🫠', title: '自己買!' },
      { icon: '🎈', title: '自己買!' },
      { icon: '🙈', title: '自己買!' },
      { icon: '🤷', title: '自己買!' }
    ];

    // === 遊戲狀態 ===
    let cells = [];
    let winsFound = 0;
    let consecutiveMisses = 0;
    let hintSkillAvailable = false;
    let activeHintIndices = [];
    let phase = 'playing'; // 'playing' | 'await_reveal' | 'revealed'
    let soundEnabled = true;
    let audioCtx = null;
    let lastScratchSoundTime = 0;
    let lastOpenedIndex = -1;

    // === DOM 元素 ===
    const gridBoard = document.getElementById('gridBoard');
    const winCounterText = document.getElementById('winCounterText');
    const pityCounterText = document.getElementById('pityCounterText');
    const remainText = document.getElementById('remainText');
    const stars = [
      document.getElementById('star1'),
      document.getElementById('star2'),
      document.getElementById('star3'),
      document.getElementById('star4')
    ];
    const dots = [
      document.getElementById('dot1'),
      document.getElementById('dot2'),
      document.getElementById('dot3')
    ];
    const bannerMsg = document.getElementById('bannerMsg');
    const skillArea = document.getElementById('skillArea');
    const useHintBtn = document.getElementById('useHintBtn');
    const revealAllBtn = document.getElementById('revealAllBtn');
    const resetRoundBtn = document.getElementById('resetRoundBtn');
    const forceResetBtn = document.getElementById('forceResetBtn');
    const soundToggle = document.getElementById('soundToggle');
    const saveStatusBadge = document.getElementById('saveStatusBadge');

    // === 本地存檔與讀檔 (localStorage) ===
    function formatSaveTime(ts) {
      if (!ts) return '';
      const d = new Date(ts);
      const mm = String(d.getMonth() + 1).padStart(2, '0');
      const dd = String(d.getDate()).padStart(2, '0');
      const hh = String(d.getHours()).padStart(2, '0');
      const min = String(d.getMinutes()).padStart(2, '0');
      return `${mm}/${dd} ${hh}:${min}`;
    }

    function saveGameState() {
      try {
        const now = Date.now();
        const payload = {
          version: 1,
          updatedAt: now,
          cells,
          winsFound,
          consecutiveMisses,
          hintSkillAvailable,
          activeHintIndices,
          phase,
          soundEnabled
        };
        localStorage.setItem(STORAGE_KEY, JSON.stringify(payload));
        if (saveStatusBadge) {
          saveStatusBadge.textContent = `💾 已存檔 ${formatSaveTime(now)}`;
        }
      } catch (err) {
        console.warn('無法寫入本地存檔：', err);
      }
    }

    function loadGameState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return false;
        const data = JSON.parse(raw);

        if (
          !data ||
          !Array.isArray(data.cells) ||
          data.cells.length !== TOTAL_CELLS ||
          !['playing', 'await_reveal', 'revealed'].includes(data.phase)
        ) {
          return false;
        }

        cells = data.cells;
        winsFound = Number(data.winsFound) || 0;
        consecutiveMisses = Number(data.consecutiveMisses) || 0;
        hintSkillAvailable = Boolean(data.hintSkillAvailable);
        activeHintIndices = Array.isArray(data.activeHintIndices) ? data.activeHintIndices : [];
        phase = data.phase;
        soundEnabled = data.soundEnabled !== undefined ? Boolean(data.soundEnabled) : true;
        lastOpenedIndex = -1;

        soundToggle.textContent = soundEnabled ? '🔊 音效：開' : '🔇 音效：關';

        const openedCount = cells.filter(c => c.openedByPlayer).length;
        const timeStr = data.updatedAt ? `（${formatSaveTime(data.updatedAt)}）` : '';
        if (saveStatusBadge) {
          saveStatusBadge.textContent = data.updatedAt
            ? `💾 上次進度 ${formatSaveTime(data.updatedAt)}`
            : '💾 已載入紀錄';
        }

        // 依目前階段還原對應按鈕與提示訊息
        if (phase === 'await_reveal') {
          revealAllBtn.classList.remove('hidden');
          resetRoundBtn.classList.add('hidden');
          forceResetBtn.classList.add('hidden');
          setBanner(`🎂 已還原上次紀錄${timeStr}！4 個大獎已全抽走，點擊下方開牌看全部結果！`, 'celebrate');
        } else if (phase === 'revealed') {
          revealAllBtn.classList.add('hidden');
          resetRoundBtn.classList.remove('hidden');
          forceResetBtn.classList.add('hidden');
          setBanner(`🔍 已還原上次開牌結果${timeStr}！確認後即可開啟下一張生日卷！`, 'reveal-mode');
        } else {
          revealAllBtn.classList.add('hidden');
          resetRoundBtn.classList.add('hidden');
          forceResetBtn.classList.remove('hidden');
          if (activeHintIndices.length > 0) {
            setBanner(`🔮 已還原上次紀錄${timeStr}！2×2 必有大獎範圍持續有效中！`, 'hint-active');
          } else if (openedCount > 0) {
            setBanner(`💾 歡迎回來！已接續上次抽獎進度（已抽 ${openedCount} 格，找到 ${winsFound} / ${WIN_COUNT} 個大獎）`, '');
          } else {
            setBanner('🎁 祝佩佩子生日快樂！按住任一張卡片「往右或往下滑動」撕拉開獎！', '');
          }
        }

        updateStatusUI();
        renderBoard();
        return true;
      } catch (err) {
        console.warn('讀取本地存檔失敗，將開啟全新一輪：', err);
        return false;
      }
    }

    // === Web Audio API 生日派對與撕紙音效合成 ===
    function ensureAudioCtx() {
      if (!audioCtx) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      }
      if (audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
    }

    function playScratchTick() {
      if (!soundEnabled) return;
      const nowMs = performance.now();
      if (nowMs - lastScratchSoundTime < 75) return;
      lastScratchSoundTime = nowMs;

      ensureAudioCtx();
      const duration = 0.045;
      const bufferSize = audioCtx.sampleRate * duration;
      const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
      const data = buffer.getChannelData(0);
      for (let i = 0; i < bufferSize; i++) {
        data[i] = (Math.random() * 2 - 1) * (1 - i / bufferSize);
      }

      const noise = audioCtx.createBufferSource();
      noise.buffer = buffer;

      const filter = audioCtx.createBiquadFilter();
      filter.type = 'bandpass';
      filter.frequency.value = 1800 + Math.random() * 600;
      filter.Q.value = 1.8;

      const gain = audioCtx.createGain();
      gain.gain.setValueAtTime(0.08, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.005, audioCtx.currentTime + duration);

      noise.connect(filter);
      filter.connect(gain);
      gain.connect(audioCtx.destination);
      noise.start();
    }

    function playTearSound() {
      if (!soundEnabled) return;
      ensureAudioCtx();
      const duration = 0.18;
      const bufferSize = audioCtx.sampleRate * duration;
      const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
      const data = buffer.getChannelData(0);
      for (let i = 0; i < bufferSize; i++) {
        data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (bufferSize * 0.45));
      }

      const noise = audioCtx.createBufferSource();
      noise.buffer = buffer;

      const filter = audioCtx.createBiquadFilter();
      filter.type = 'bandpass';
      filter.frequency.setValueAtTime(1100, audioCtx.currentTime);
      filter.frequency.exponentialRampToValueAtTime(2400, audioCtx.currentTime + duration);
      filter.Q.value = 1.1;

      const gain = audioCtx.createGain();
      gain.gain.setValueAtTime(0.28, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + duration);

      noise.connect(filter);
      filter.connect(gain);
      gain.connect(audioCtx.destination);
      noise.start();
    }

    // 中獎音效：集滿 4 獎時播放歡樂《生日快樂歌》旋律！
    function playWinSound(isFinalWin) {
      if (!soundEnabled) return;
      ensureAudioCtx();

      if (isFinalWin) {
        const song = [
          { f: 523.25, t: 0.00, d: 0.18 },
          { f: 523.25, t: 0.20, d: 0.18 },
          { f: 587.33, t: 0.40, d: 0.36 },
          { f: 523.25, t: 0.80, d: 0.36 },
          { f: 698.46, t: 1.20, d: 0.36 },
          { f: 659.25, t: 1.60, d: 0.65 },
          { f: 523.25, t: 2.35, d: 0.18 },
          { f: 523.25, t: 2.55, d: 0.18 },
          { f: 587.33, t: 2.75, d: 0.36 },
          { f: 523.25, t: 3.15, d: 0.36 },
          { f: 783.99, t: 3.55, d: 0.36 },
          { f: 698.46, t: 3.95, d: 0.75 }
        ];
        song.forEach((n) => {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(n.f, audioCtx.currentTime + n.t);

          gain.gain.setValueAtTime(0.001, audioCtx.currentTime + n.t);
          gain.gain.exponentialRampToValueAtTime(0.24, audioCtx.currentTime + n.t + 0.03);
          gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + n.t + n.d);

          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(audioCtx.currentTime + n.t);
          osc.stop(audioCtx.currentTime + n.t + n.d + 0.02);
        });
      } else {
        const notes = [587.33, 739.99, 880, 1174.66];
        notes.forEach((freq, idx) => {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(freq, audioCtx.currentTime + idx * 0.075);

          gain.gain.setValueAtTime(0.001, audioCtx.currentTime + idx * 0.075);
          gain.gain.exponentialRampToValueAtTime(0.22, audioCtx.currentTime + idx * 0.075 + 0.02);
          gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + idx * 0.075 + 0.36);

          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(audioCtx.currentTime + idx * 0.075);
          osc.stop(audioCtx.currentTime + idx * 0.075 + 0.38);
        });
      }
    }

    function playSkillReadySound() {
      if (!soundEnabled) return;
      ensureAudioCtx();
      const notes = [440, 554.37, 659.25, 880];
      notes.forEach((freq, idx) => {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime + idx * 0.06);
        gain.gain.setValueAtTime(0.15, audioCtx.currentTime + idx * 0.06);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + idx * 0.06 + 0.25);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(audioCtx.currentTime + idx * 0.06);
        osc.stop(audioCtx.currentTime + idx * 0.06 + 0.26);
      });
    }

    function playMissSound() {
      if (!soundEnabled) return;
      ensureAudioCtx();
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(340, audioCtx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(210, audioCtx.currentTime + 0.22);

      gain.gain.setValueAtTime(0.14, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.24);

      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + 0.25);
    }

    // === Fisher-Yates 洗牌演算法 ===
    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    // === 初始化新一輪抽獎 ===
    function initRound() {
      winsFound = 0;
      consecutiveMisses = 0;
      hintSkillAvailable = false;
      activeHintIndices = [];
      lastOpenedIndex = -1;
      phase = 'playing';

      const pool = [];
      for (let i = 0; i < WIN_COUNT; i++) {
        const prize = PRIZE_ITEMS[i % PRIZE_ITEMS.length];
        pool.push({ isWin: true, icon: prize.icon, title: prize.title });
      }
      for (let i = 0; i < TOTAL_CELLS - WIN_COUNT; i++) {
        const miss = MISS_ITEMS[i % MISS_ITEMS.length];
        pool.push({ isWin: false, icon: miss.icon, title: miss.title });
      }

      const shuffled = shuffleArray(pool);
      cells = shuffled.map((item, idx) => ({
        index: idx,
        row: Math.floor(idx / COLS),
        col: idx % COLS,
        isWin: item.isWin,
        icon: item.icon,
        title: item.title,
        torn: false,
        openedByPlayer: false,
        colorVariant: (Math.floor(idx / COLS) + (idx % COLS)) % 5
      }));

      revealAllBtn.classList.add('hidden');
      resetRoundBtn.classList.add('hidden');
      forceResetBtn.classList.remove('hidden');
      skillArea.classList.remove('visible');

      setBanner('🎁 祝佩佩子生日快樂！按住任一張卡片「往右或往下滑動」撕拉開獎！', '');
      updateStatusUI();
      renderBoard();
      saveGameState();
    }

    function setBanner(text, typeClass) {
      bannerMsg.textContent = text;
      bannerMsg.className = 'banner-msg';
      if (typeClass) bannerMsg.classList.add(typeClass);
    }

    function updateStatusUI() {
      winCounterText.textContent = `${winsFound} / ${WIN_COUNT}`;
      const openedCount = cells.filter(c => c.openedByPlayer).length;
      remainText.textContent = `${TOTAL_CELLS - openedCount} / ${TOTAL_CELLS}`;

      stars.forEach((starEl, i) => {
        if (i < winsFound) {
          starEl.classList.add('active');
        } else {
          starEl.classList.remove('active');
        }
      });

      const displayMiss = hintSkillAvailable ? PITY_THRESHOLD : consecutiveMisses;
      pityCounterText.textContent = hintSkillAvailable ? '壽星保底就緒!' : `${displayMiss} / ${PITY_THRESHOLD} 次`;
      dots.forEach((dotEl, i) => {
        if (i < displayMiss) {
          dotEl.classList.add('filled');
        } else {
          dotEl.classList.remove('filled');
        }
      });

      if (hintSkillAvailable && phase === 'playing') {
        skillArea.classList.add('visible');
      } else {
        skillArea.classList.remove('visible');
      }
    }

    // === 找出包含至少 1 個未撕開大獎的 2x2 範圍 ===
    function activate2x2Hint() {
      if (!hintSkillAvailable || phase !== 'playing') return;

      const validBlocks = [];
      for (let r = 0; r <= ROWS - 2; r++) {
        for (let c = 0; c <= COLS - 2; c++) {
          const indices = [
            r * COLS + c,
            r * COLS + (c + 1),
            (r + 1) * COLS + c,
            (r + 1) * COLS + (c + 1)
          ];
          const hasUnopenedWin = indices.some(idx => cells[idx].isWin && !cells[idx].torn);
          if (hasUnopenedWin) {
            validBlocks.push(indices);
          }
        }
      }

      if (validBlocks.length === 0) return;

      activeHintIndices = validBlocks[Math.floor(Math.random() * validBlocks.length)];
      hintSkillAvailable = false;
      consecutiveMisses = 0;

      playSkillReadySound();
      setBanner('🔮 壽星專屬 2×2 範圍已框出！裡面至少有 1 個「宏宏子買!!!」（撕開下一張後消失）', 'hint-active');
      updateStatusUI();
      renderBoard();
      saveGameState();
    }

    // === 渲染 5x5 抽獎網格與綁定跟手撕拉手勢 ===
    function renderBoard() {
      gridBoard.innerHTML = '';

      cells.forEach((cell) => {
        const ticket = document.createElement('div');
        ticket.className = 'ticket';
        if (cell.torn) {
          ticket.classList.add('torn');
          ticket.classList.add(cell.openedByPlayer ? 'player-opened' : 'auto-revealed');
          if (cell.index === lastOpenedIndex) {
            ticket.classList.add('just-opened');
          }
        } else if (phase !== 'playing') {
          ticket.classList.add('locked');
        }

        if (activeHintIndices.includes(cell.index) && phase === 'playing') {
          ticket.classList.add('in-hint-zone');
        }

        // 底層結果面
        const under = document.createElement('div');
        under.className = `ticket-under ${cell.isWin ? 'prize' : 'miss'}`;

        let tagHtml = '';
        if (cell.torn) {
          tagHtml = `<span class="status-tag">${cell.openedByPlayer ? '已撕' : '未撕'}</span>`;
        }

        under.innerHTML = `
          ${tagHtml}
          <div class="prize-icon">${cell.icon}</div>
          <div class="prize-title">${cell.title}</div>
        `;

        // 表層撕拉禮物紙蓋
        const cover = document.createElement('div');
        cover.className = `ticket-cover cover-${cell.colorVariant}`;
        cover.innerHTML = `
          <div class="peel-fold"></div>
          <div class="cover-num">🎁#${String(cell.index + 1).padStart(2, '0')}</div>
          <div class="cover-hint">撕拉 ➔</div>
        `;

        if (!cell.torn && phase === 'playing') {
          attachPeelGesture(ticket, cover, cell.index);
        }

        ticket.appendChild(under);
        ticket.appendChild(cover);
        gridBoard.appendChild(ticket);
      });
    }

    // === 跟手撕拉互動邏輯 ===
    function attachPeelGesture(ticketEl, coverEl, cellIndex) {
      let isDragging = false;
      let startX = 0;
      let startY = 0;
      let currentProgress = 0;

      const onPointerDown = (e) => {
        if (phase !== 'playing' || cells[cellIndex].torn) return;
        isDragging = true;
        startX = e.clientX;
        startY = e.clientY;
        currentProgress = 0;
        ticketEl.classList.add('dragging');
        if (ticketEl.setPointerCapture) {
          ticketEl.setPointerCapture(e.pointerId);
        }
      };

      const onPointerMove = (e) => {
        if (!isDragging) return;
        const dx = e.clientX - startX;
        const dy = e.clientY - startY;

        const rect = ticketEl.getBoundingClientRect();
        const pullDistance = Math.max(0, dx * 0.88 + dy * 0.65, Math.hypot(Math.max(0, dx), Math.max(0, dy)) * 0.82);
        const progress = Math.min(1.25, pullDistance / (rect.width * 0.72));
        currentProgress = progress;

        if (progress > 0.05) {
          playScratchTick();
          const translateX = Math.min(rect.width * 0.95, Math.max(0, dx * 0.95));
          const translateY = Math.min(rect.height * 0.75, Math.max(-18, dy * 0.75));
          const rotateDeg = Math.min(26, progress * 22);
          const scaleVal = Math.max(0.84, 1 - progress * 0.14);
          const opacityVal = Math.max(0.25, 1 - progress * 0.65);

          coverEl.style.transform = `translate(${translateX}px, ${translateY}px) rotate(${rotateDeg}deg) scale(${scaleVal})`;
          coverEl.style.opacity = opacityVal;
        }
      };

      const onPointerUp = (e) => {
        if (!isDragging) return;
        isDragging = false;
        ticketEl.classList.remove('dragging');
        if (ticketEl.releasePointerCapture && ticketEl.hasPointerCapture(e.pointerId)) {
          ticketEl.releasePointerCapture(e.pointerId);
        }

        if (currentProgress >= 0.45) {
          coverEl.style.transform = '';
          coverEl.style.opacity = '';
          completeTearCell(cellIndex);
        } else {
          coverEl.style.transform = '';
          coverEl.style.opacity = '';
          if (currentProgress < 0.12 && phase === 'playing') {
            setBanner('🤏 壽星請按住禮物卡片「往右或往下滑動」撕拉開獎喔！', '');
          }
        }
      };

      ticketEl.addEventListener('pointerdown', onPointerDown);
      ticketEl.addEventListener('pointermove', onPointerMove);
      ticketEl.addEventListener('pointerup', onPointerUp);
      ticketEl.addEventListener('pointercancel', onPointerUp);
    }

    // === 正式完成單格撕拉開獎 ===
    function completeTearCell(index) {
      if (phase !== 'playing') return;
      const cell = cells[index];
      if (!cell || cell.torn) return;

      // 無論有沒有中，只要撕開一個之後，原本顯示的 2x2 範圍提示立刻消失
      if (activeHintIndices.length > 0) {
        activeHintIndices = [];
      }

      cell.torn = true;
      cell.openedByPlayer = true;
      lastOpenedIndex = index;
      playTearSound();

      if (cell.isWin) {
        winsFound += 1;
        consecutiveMisses = 0;
        const isAllFourFound = winsFound >= WIN_COUNT;
        playWinSound(isAllFourFound);
        launchConfetti(isAllFourFound ? 160 : 75);

        if (isAllFourFound) {
          phase = 'await_reveal';
          hintSkillAvailable = false;
          setBanner('🎂 佩佩子生日快樂！4 個「宏宏子買!!!」全數抽走！點擊下方開牌看全部結果！', 'celebrate');
          revealAllBtn.classList.remove('hidden');
          forceResetBtn.classList.add('hidden');
        } else {
          setBanner(`🎉 壽星運氣爆棚！撕出「宏宏子買!!!」（已集滿 ${winsFound} / ${WIN_COUNT} 個大獎）`, 'celebrate');
        }
      } else {
        playMissSound();
        consecutiveMisses += 1;

        if (consecutiveMisses >= PITY_THRESHOLD && !hintSkillAvailable) {
          hintSkillAvailable = true;
          playSkillReadySound();
          setBanner('😭 連續 3 次「自己買!」囉！已解鎖【壽星連三槓保底 2×2 範圍】按鈕，想用隨時點！', 'reveal-mode');
        } else if (hintSkillAvailable) {
          setBanner('😅 又是「自己買!」沒關係，上方【2×2 必有大獎範圍】技能隨時待命中！', '');
        } else {
          setBanner(`😅 哎呀「自己買!」生日繼續加油（目前連沒中 ${consecutiveMisses} / ${PITY_THRESHOLD} 次）`, '');
        }
      }

      updateStatusUI();
      renderBoard();
      saveGameState();
    }

    // === 開牌檢視所有剩餘格子 ===
    function revealAllRemaining() {
      if (phase !== 'await_reveal') return;
      phase = 'revealed';
      activeHintIndices = [];
      lastOpenedIndex = -1;
      playTearSound();

      cells.forEach((cell) => {
        if (!cell.torn) {
          cell.torn = true;
          cell.openedByPlayer = false;
        }
      });

      setBanner('🔍 佩佩子生日卷全部開牌！4 個「宏宏子買!!!」位置全公開，確認後即可重置！', 'reveal-mode');
      revealAllBtn.classList.add('hidden');
      resetRoundBtn.classList.remove('hidden');
      renderBoard();
      saveGameState();
    }

    // === 事件綁定 ===
    useHintBtn.addEventListener('click', activate2x2Hint);
    revealAllBtn.addEventListener('click', revealAllRemaining);
    resetRoundBtn.addEventListener('click', initRound);
    forceResetBtn.addEventListener('click', () => {
      initRound();
      setBanner('🔄 已為佩佩子重新洗牌！新的 4 個「宏宏子買!!!」藏在生日卷中囉！', '');
    });

    soundToggle.addEventListener('click', () => {
      soundEnabled = !soundEnabled;
      soundToggle.textContent = soundEnabled ? '🔊 音效：開' : '🔇 音效：關';
      saveGameState();
    });

    // === 慶祝彩帶粒子特效 ===
    const canvas = document.getElementById('confetti-canvas');
    const ctx = canvas.getContext('2d');
    let particles = [];
    let animId = null;

    function resizeCanvas() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resizeCanvas);
    resizeCanvas();

    function launchConfetti(count) {
      const colors = ['#FF6B9D', '#FFC845', '#4FD1B5', '#A47EE8', '#FF8E6E', '#FFE066'];
      for (let i = 0; i < count; i++) {
        particles.push({
          x: canvas.width * (0.2 + Math.random() * 0.6),
          y: canvas.height * 0.42,
          vx: (Math.random() - 0.5) * 14,
          vy: (Math.random() - 1.15) * 14,
          size: Math.random() * 8 + 5,
          color: colors[Math.floor(Math.random() * colors.length)],
          rotation: Math.random() * 360,
          vRot: (Math.random() - 0.5) * 14,
          alpha: 1
        });
      }
      if (!animId) animateConfetti();
    }

    function animateConfetti() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      particles.forEach((p) => {
        p.x += p.vx;
        p.y += p.vy;
        p.vy += 0.36;
        p.vx *= 0.985;
        p.rotation += p.vRot;
        p.alpha -= 0.013;

        ctx.save();
        ctx.globalAlpha = Math.max(0, p.alpha);
        ctx.translate(p.x, p.y);
        ctx.rotate((p.rotation * Math.PI) / 180);
        ctx.fillStyle = p.color;
        ctx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size * 0.65);
        ctx.restore();
      });

      particles = particles.filter((p) => p.alpha > 0);
      if (particles.length > 0) {
        animId = requestAnimationFrame(animateConfetti);
      } else {
        animId = null;
      }
    }

    // 啟動遊戲：優先載入上次的本地進度，若無存檔才開新局
    if (!loadGameState()) {
      initRound();
    }
  </script>
</body>
</html>
