<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>可愛馬卡龍 5×5 撕拉樂抽獎機</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@500;700;900&family=Nunito:wght@700;800;900&display=swap');

    :root {
      --bg-cream: #FFF8F3;
      --card-white: #FFFFFF;
      --pink-main: #FF7597;
      --pink-light: #FFD6E0;
      --pink-dark: #E04870;
      --yellow-main: #FFD166;
      --yellow-light: #FFF1C9;
      --mint-main: #52D6B8;
      --mint-light: #D8F8F0;
      --lavender-main: #A685E2;
      --lavender-light: #EDE4FF;
      --sky-main: #64B5F6;
      --sky-light: #E1F2FE;
      --peach-main: #FF9E7D;
      --peach-light: #FFE6DD;
      --text-brown: #5A3E36;
      --text-muted: #9C827A;
      --shadow-soft: 0 10px 25px rgba(255, 117, 151, 0.16);
      --shadow-card: 0 5px 0 rgba(90, 62, 54, 0.12);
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
        radial-gradient(#FFD6E0 2.2px, transparent 2.2px),
        radial-gradient(#FFE8A3 2.2px, #FFF8F3 2.2px);
      background-size: 36px 36px;
      background-position: 0 0, 18px 18px;
      color: var(--text-brown);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 14px 12px 26px;
      overflow-x: hidden;
    }

    /* 頂部控制列 */
    .top-bar {
      width: 100%;
      max-width: 600px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
    }

    .badge-prob {
      background: #FFFFFF;
      border: 2.5px solid var(--pink-light);
      color: var(--pink-dark);
      font-weight: 800;
      font-size: 0.85rem;
      padding: 6px 14px;
      border-radius: 999px;
      box-shadow: 0 4px 10px rgba(255, 117, 151, 0.1);
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .sound-btn {
      background: #FFFFFF;
      border: 2.5px solid var(--yellow-main);
      color: var(--text-brown);
      font-weight: 800;
      font-size: 0.85rem;
      padding: 6px 13px;
      border-radius: 999px;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(255, 209, 102, 0.25);
      transition: transform 0.15s ease;
    }

    .sound-btn:active {
      transform: scale(0.94);
    }

    /* 主容器 */
    .machine-container {
      width: 100%;
      max-width: 600px;
      background: var(--card-white);
      border-radius: 32px;
      border: 4px solid #FFE2EA;
      box-shadow: var(--shadow-soft), 0 12px 0 #FFD0DD;
      padding: 18px 14px 22px;
      position: relative;
    }

    /* 標題區 */
    .header {
      text-align: center;
      margin-bottom: 12px;
    }

    .title-pill {
      display: inline-block;
      background: linear-gradient(135deg, #FF85A2 0%, #FF6388 100%);
      color: #FFFFFF;
      font-size: 1.32rem;
      font-weight: 900;
      padding: 7px 22px;
      border-radius: 999px;
      letter-spacing: 0.8px;
      box-shadow: 0 5px 0 #D94368, 0 8px 16px rgba(255, 99, 136, 0.28);
      margin-bottom: 8px;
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
      background: #FFF9FB;
      border: 2px dashed #FFC2D1;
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
      border-left: 2px dashed #FFD6E0;
      border-right: 2px dashed #FFD6E0;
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
      transform: scale(1.18) rotate(8deg);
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
      background: #EFE4E7;
      border: 2px solid #DFCCD1;
      transition: all 0.25s ease;
    }

    .pity-dot.filled {
      background: var(--lavender-main);
      border-color: #7D5AC4;
      transform: scale(1.15);
      box-shadow: 0 0 6px rgba(166, 133, 226, 0.55);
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
      background: var(--yellow-light);
      color: #8F6400;
      border: 2px solid #FFE08A;
      line-height: 1.35;
    }

    .banner-msg.celebrate {
      background: #FFE0EA;
      color: #C92A56;
      border-color: #FF9EB7;
      animation: bounceSoft 0.6s ease;
    }

    .banner-msg.reveal-mode {
      background: var(--lavender-light);
      color: #5C3D99;
      border-color: #C7B2F5;
    }

    .banner-msg.hint-active {
      background: #E8FBF6;
      color: #167962;
      border-color: #7EE3CB;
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
      border: 2.5px solid #966FD6;
      background: linear-gradient(135deg, #B392F0 0%, #8E64DE 100%);
      color: #FFFFFF;
      font-family: inherit;
      font-size: 0.92rem;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 0 4px 0 #6842B5, 0 8px 16px rgba(142, 100, 222, 0.28);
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
      box-shadow: 0 1px 0 #6842B5;
    }

    .btn-hint-skill:disabled {
      opacity: 0.72;
      cursor: default;
      animation: none;
      transform: none;
    }

    /* 5x5 抽獎網格 */
    .grid-board {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 7px;
      margin-bottom: 16px;
      padding: 4px;
      border-radius: 20px;
      touch-action: none; /* 防止手機滑動撕拉時頁面跟著捲動 */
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
      background: #8E64DE;
      color: #FFFFFF;
      font-size: 0.56rem;
      font-weight: 900;
      padding: 1px 5px;
      border-radius: 7px;
      z-index: 6;
      box-shadow: 0 2px 5px rgba(104, 66, 181, 0.4);
      pointer-events: none;
    }

    .ticket.in-hint-zone {
      box-shadow: 0 0 0 3px #A685E2, 0 0 14px rgba(166, 133, 226, 0.75);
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
      box-shadow: inset 0 2px 6px rgba(90, 62, 54, 0.08);
      border: 2.5px solid #EEE;
      transition: all 0.3s ease;
    }

    /* 中獎樣式：宏宏子買!!! */
    .ticket-under.prize {
      background: linear-gradient(145deg, #FFF7D6 0%, #FFE0EC 100%);
      border-color: #FF85A2;
    }

    /* 未中獎樣式：自己買! */
    .ticket-under.miss {
      background: #F6F4F3;
      border-color: #E0D8D5;
    }

    /* 玩家親手撕開的視覺強化 */
    .ticket.torn.player-opened .ticket-under.prize {
      background: linear-gradient(145deg, #FFE680 0%, #FF9EBB 100%);
      border: 2.5px solid #FF477E;
      box-shadow: 0 5px 12px rgba(255, 71, 126, 0.25);
    }

    .ticket.torn.player-opened .ticket-under.miss {
      background: #EFECEB;
      border: 2.5px solid #CFC5C1;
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

    .ticket.torn.player-opened .prize-icon {
      animation: popIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .prize-title {
      font-size: 0.72rem;
      font-weight: 900;
      line-height: 1.15;
      word-break: keep-all;
    }

    .ticket-under.prize .prize-title {
      color: #D81B5A;
      text-shadow: 0 1px 0 rgba(255, 255, 255, 0.85);
    }

    .ticket-under.miss .prize-title {
      color: #7D6B66;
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
      border: 1px solid rgba(90, 62, 54, 0.14);
      pointer-events: none;
    }

    .ticket.auto-revealed .status-tag {
      background: #EDE4FF;
      color: #6B46C1;
      border-color: #C7B2F5;
    }

    /* 表層可撕拉紙蓋 */
    .ticket-cover {
      position: absolute;
      inset: 0;
      border-radius: 15px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: var(--shadow-card);
      border: 2.5px solid rgba(255, 255, 255, 0.78);
      transform-origin: right bottom;
      transition: transform 0.35s cubic-bezier(0.25, 1, 0.5, 1), opacity 0.35s ease;
      overflow: hidden;
      z-index: 3;
      will-change: transform, opacity;
    }

    /* 拖曳撕拉中關閉過渡動畫以達到 100% 跟手感 */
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
      border-left: 2px dashed rgba(255, 255, 255, 0.85);
      pointer-events: none;
    }

    /* 撕紙時動態出現的紙張折邊白光陰影 */
    .peel-fold {
      position: absolute;
      top: 0;
      bottom: 0;
      left: 0;
      width: 14px;
      background: linear-gradient(90deg, rgba(255,255,255,0.92) 0%, rgba(255,255,255,0.35) 60%, rgba(0,0,0,0.08) 100%);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.12s ease;
    }

    .ticket.dragging .peel-fold {
      opacity: 1;
    }

    /* 馬卡龍多色循環 */
    .cover-0 { background: linear-gradient(135deg, #FF9EBB 0%, #FF7597 100%); }
    .cover-1 { background: linear-gradient(135deg, #FFE082 0%, #FFCA28 100%); }
    .cover-2 { background: linear-gradient(135deg, #80E8D1 0%, #48C9B0 100%); }
    .cover-3 { background: linear-gradient(135deg, #B8A1F0 0%, #9575CD 100%); }
    .cover-4 { background: linear-gradient(135deg, #90CAF9 0%, #42A5F5 100%); }

    .cover-num {
      font-size: 0.92rem;
      font-weight: 900;
      color: #FFFFFF;
      text-shadow: 0 2px 0 rgba(90, 62, 54, 0.18);
      line-height: 1.1;
      padding-left: 5px;
    }

    .cover-hint {
      font-size: 0.62rem;
      font-weight: 800;
      color: rgba(255, 255, 255, 0.96);
      background: rgba(90, 62, 54, 0.18);
      padding: 1px 6px;
      border-radius: 999px;
      margin-top: 3px;
      margin-left: 5px;
      display: flex;
      align-items: center;
      gap: 2px;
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
      background: linear-gradient(135deg, #FFD166 0%, #FFB703 100%);
      color: #5A3E36;
      box-shadow: 0 5px 0 #D99200, 0 8px 18px rgba(255, 183, 3, 0.35);
      animation: pulseGlow 1.6s infinite;
    }

    .btn-reset {
      background: linear-gradient(135deg, #6EE7B7 0%, #34D399 100%);
      color: #064E3B;
      box-shadow: 0 5px 0 #059669, 0 8px 18px rgba(52, 211, 153, 0.35);
    }

    .btn-secondary {
      background: #FFF3F6;
      color: var(--pink-dark);
      border: 2px solid #FFD1DC;
      padding: 9px 14px;
      font-size: 0.85rem;
      box-shadow: none;
    }

    .btn-secondary:hover {
      background: #FFE6ED;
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

    @keyframes hintBorderPulse {
      0% { box-shadow: 0 0 0 3px #A685E2, 0 0 8px rgba(166, 133, 226, 0.5); }
      100% { box-shadow: 0 0 0 3.5px #7C4DFF, 0 0 18px rgba(124, 77, 255, 0.9); }
    }

    @media (max-width: 440px) {
      .machine-container {
        padding: 15px 9px 18px;
        border-radius: 26px;
      }
      .title-pill {
        font-size: 1.15rem;
        padding: 6px 18px;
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

  <canvas id="confetti-canvas"></canvas>

  <div class="top-bar">
    <div class="badge-prob">🍀 5×5 共 25 格｜4 個大獎</div>
    <button id="soundToggle" class="sound-btn" type="button">🔊 音效：開</button>
  </div>

  <main class="machine-container">
    <header class="header">
      <div class="title-pill">🎀 馬卡龍 5×5 撕拉樂 🎀</div>
      <p class="subtitle">按住格子<strong>往右或往下撕拉</strong>！抽滿 <strong>4 個大獎</strong> 才重置</p>
    </header>

    <!-- 進度狀態欄 -->
    <section class="status-panel" aria-label="抽獎進度">
      <div class="status-box">
        <span class="status-label">宏宏子買進度</span>
        <span class="status-value" id="winCounterText">0 / 4</span>
        <div class="stars-wrap" id="starsWrap">
          <span class="star" id="star1">⭐</span>
          <span class="star" id="star2">⭐</span>
          <span class="star" id="star3">⭐</span>
          <span class="star" id="star4">⭐</span>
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
        <span class="status-label">剩餘未撕格數</span>
        <span class="status-value" id="remainText">25 / 25</span>
      </div>
    </section>

    <!-- 動態提示訊息 -->
    <div class="banner-msg" id="bannerMsg">
      👆 按住任一張彩色卡片「往右或往下滑動」即可撕拉開獎！
    </div>

    <!-- 連三沒中觸發的 2x2 提示按鈕 -->
    <div class="skill-area" id="skillArea">
      <button id="useHintBtn" class="btn-hint-skill" type="button">
        🔮 連三槓龜保底就緒！點我框出 2×2 必有大獎範圍
      </button>
    </div>

    <!-- 5x5 抽獎網格 -->
    <section class="grid-board" id="gridBoard" aria-label="5乘5抽獎表格"></section>

    <!-- 按鈕操作區 -->
    <div class="action-area">
      <button id="revealAllBtn" class="btn-main btn-reveal hidden" type="button">
        👀 4個大獎都抽走啦！查看全部結果（開牌）
      </button>
      <button id="resetRoundBtn" class="btn-main btn-reset hidden" type="button">
        ✨ 確認完畢！開始新一輪 5×5 抽獎
      </button>
      <button id="forceResetBtn" class="btn-main btn-secondary" type="button">
        🔄 提早重新洗牌本輪
      </button>
    </div>
  </main>

  <script>
    // === 遊戲設定常數 ===
    const ROWS = 5;
    const COLS = 5;
    const TOTAL_CELLS = ROWS * COLS; // 25 格
    const WIN_COUNT = 4;             // 4 個大獎
    const PITY_THRESHOLD = 3;        // 連續 3 次沒中解鎖 2x2 提示

    const PRIZE_ITEMS = [
      { icon: '👑', title: '宏宏子買!!!' },
      { icon: '💎', title: '宏宏子買!!!' },
      { icon: '🎁', title: '宏宏子買!!!' },
      { icon: '💖', title: '宏宏子買!!!' }
    ];

    const MISS_ITEMS = [
      { icon: '😭', title: '自己買!' },
      { icon: '💸', title: '自己買!' },
      { icon: '🥺', title: '自己買!' },
      { icon: '🫠', title: '自己買!' },
      { icon: '🍃', title: '自己買!' },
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

    // === Web Audio API 擬真音效合成 ===
    function ensureAudioCtx() {
      if (!audioCtx) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      }
      if (audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
    }

    // 撕拉過程中的細微摩擦沙沙聲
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

    // 完整撕開紙張的清脆音效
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

    function playWinSound(isFinalWin) {
      if (!soundEnabled) return;
      ensureAudioCtx();
      const notes = isFinalWin ? [523.25, 659.25, 783.99, 1046.5, 1318.5] : [587.33, 739.99, 880, 1174.66];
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
      phase = 'playing';

      // 準備 4 個大獎與 21 個未中獎（合計 25 格）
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

      // 重置 UI 控制項
      revealAllBtn.classList.add('hidden');
      resetRoundBtn.classList.add('hidden');
      forceResetBtn.classList.remove('hidden');
      skillArea.classList.remove('visible');
      useHintBtn.disabled = false;
      useHintBtn.textContent = '🔮 連三槓龜保底就緒！點我框出 2×2 必有大獎範圍';

      setBanner('👆 按住任一張彩色卡片「往右或往下滑動」即可撕拉開獎！', '');
      updateStatusUI();
      renderBoard();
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
      pityCounterText.textContent = hintSkillAvailable ? '就緒可用!' : `${displayMiss} / ${PITY_THRESHOLD} 次`;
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
      setBanner('🔮 已框出 2×2 範圍！裡面至少有 1 個「宏宏子買!!!」（撕開下一張後框線會消失）', 'hint-active');
      updateStatusUI();
      renderBoard();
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

        // 表層撕拉紙蓋
        const cover = document.createElement('div');
        cover.className = `ticket-cover cover-${cell.colorVariant}`;
        cover.innerHTML = `
          <div class="peel-fold"></div>
          <div class="cover-num">#${String(cell.index + 1).padStart(2, '0')}</div>
          <div class="cover-hint">撕拉 ➔</div>
        `;

        // 綁定擬真滑鼠與觸控撕拉手勢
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

        // 計算往右或往下的綜合撕拉距離
        const rect = ticketEl.getBoundingClientRect();
        const pullDistance = Math.max(0, dx * 0.88 + dy * 0.65, Math.hypot(Math.max(0, dx), Math.max(0, dy)) * 0.82);
        const progress = Math.min(1.25, pullDistance / (rect.width * 0.72));
        currentProgress = progress;

        if (progress > 0.05) {
          playScratchTick();
          // 即時讓紙蓋跟著手指位移、掀角旋轉與微幅捲曲透明度變化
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

        // 若撕拉幅度超過門檻（約 45%），即正式撕開該格！
        if (currentProgress >= 0.45) {
          coverEl.style.transform = '';
          coverEl.style.opacity = '';
          completeTearCell(cellIndex);
        } else {
          // 未拉開則彈性回彈還原，並給予貼心操作提示
          coverEl.style.transform = '';
          coverEl.style.opacity = '';
          if (currentProgress < 0.12 && phase === 'playing') {
            setBanner('🤏 請按住卡片「往右或往下滑動」把紙撕開喔！', '');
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
      playTearSound();

      if (cell.isWin) {
        winsFound += 1;
        consecutiveMisses = 0;
        const isAllFourFound = winsFound >= WIN_COUNT;
        playWinSound(isAllFourFound);
        launchConfetti(isAllFourFound ? 140 : 65);

        if (isAllFourFound) {
          phase = 'await_reveal';
          hintSkillAvailable = false;
          setBanner('🎉 4 個「宏宏子買!!!」全數抽走！點擊下方按鈕開牌看全部結果！', 'celebrate');
          revealAllBtn.classList.remove('hidden');
          forceResetBtn.classList.add('hidden');
        } else {
          setBanner(`🎊 太神啦！撕出「宏宏子買!!!」（已集滿 ${winsFound} / ${WIN_COUNT} 個大獎）`, 'celebrate');
        }
      } else {
        playMissSound();
        consecutiveMisses += 1;

        if (consecutiveMisses >= PITY_THRESHOLD && !hintSkillAvailable) {
          hintSkillAvailable = true;
          playSkillReadySound();
          setBanner('😭 連續 3 次「自己買!」囉！已解鎖【2×2 必有大獎範圍】按鈕，想用隨時點！', 'reveal-mode');
        } else if (hintSkillAvailable) {
          setBanner('😅 又是「自己買!」沒關係，上方【2×2 必有大獎範圍】技能隨時待命中！', '');
        } else {
          setBanner(`😅 哎呀「自己買!」再接再厲（目前連沒中 ${consecutiveMisses} / ${PITY_THRESHOLD} 次）`, '');
        }
      }

      updateStatusUI();
      renderBoard();
    }

    // === 開牌檢視所有剩餘格子 ===
    function revealAllRemaining() {
      if (phase !== 'await_reveal') return;
      phase = 'revealed';
      activeHintIndices = [];
      playTearSound();

      cells.forEach((cell) => {
        if (!cell.torn) {
          cell.torn = true;
          cell.openedByPlayer = false;
        }
      });

      setBanner('🔍 已全部開牌！4 個「宏宏子買!!!」位置全公開，確認後即可重置下一輪。', 'reveal-mode');
      revealAllBtn.classList.add('hidden');
      resetRoundBtn.classList.remove('hidden');
      renderBoard();
    }

    // === 事件綁定 ===
    useHintBtn.addEventListener('click', activate2x2Hint);
    revealAllBtn.addEventListener('click', revealAllRemaining);
    resetRoundBtn.addEventListener('click', initRound);
    forceResetBtn.addEventListener('click', () => {
      initRound();
      setBanner('🔄 已為您重新洗牌！新的 4 個「宏宏子買!!!」藏在 25 格中囉！', '');
    });

    soundToggle.addEventListener('click', () => {
      soundEnabled = !soundEnabled;
      soundToggle.textContent = soundEnabled ? '🔊 音效：開' : '🔇 音效：關';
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
      const colors = ['#FF7597', '#FFD166', '#52D6B8', '#A685E2', '#64B5F6', '#FF9E7D'];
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
        p.alpha -= 0.014;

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

    // 啟動遊戲
    initRound();
  </script>
</body>
</html>
