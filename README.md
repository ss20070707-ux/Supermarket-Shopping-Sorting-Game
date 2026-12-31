# Supermarket-Shopping-Sorting-Game
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>九宮格認知生活反應遊戲產生器</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@500;700;900&display=swap" rel="stylesheet">

    <style>
        /* =========================================================
           4 種溫和護眼、高對比主題配色變數
        ========================================================= */
        :root, [data-theme="sage"] {
            --bg-gradient: linear-gradient(135deg, #f8f7f2 0%, #eff5f0 55%, #e6efe9 100%);
            --card-bg: rgba(255, 255, 255, 0.94);
            --card-border: #cde0d2;
            --board-bg: rgba(233, 241, 235, 0.85);
            --board-border: #b6d1be;
            --cell-bg: #ffffff;
            --cell-border: #d7e5db;
            --cell-back: #dfeee3;
            --text-main: #1f3327;
            --text-sub: #4b6956;
            --accent: #4d8b66;
            --accent-hover: #3d7252;
            --accent-soft: #e6f3eb;
            --prompt-bg: #2e5940;
            --prompt-text: #ffffff;
        }

        [data-theme="macaron"] {
            --bg-gradient: linear-gradient(135deg, #fdf2f8 0%, #f5f0ff 55%, #eef7ff 100%);
            --card-bg: rgba(255, 255, 255, 0.94);
            --card-border: #f3d0e6;
            --board-bg: rgba(252, 238, 247, 0.88);
            --board-border: #f4b8da;
            --cell-bg: #ffffff;
            --cell-border: #f5d8ea;
            --cell-back: #fce7f3;
            --text-main: #4a233d;
            --text-sub: #7a4869;
            --accent: #db5697;
            --accent-hover: #be3f7e;
            --accent-soft: #fdf2f8;
            --prompt-bg: #8c2f61;
            --prompt-text: #ffffff;
        }

        [data-theme="wood"] {
            --bg-gradient: linear-gradient(135deg, #fdf8f0 0%, #f7ebda 55%, #efe0cb 100%);
            --card-bg: rgba(255, 252, 247, 0.95);
            --card-border: #e2ccb0;
            --board-bg: rgba(239, 224, 203, 0.85);
            --board-border: #d2b38c;
            --cell-bg: #fffdf9;
            --cell-border: #e6d3ba;
            --cell-back: #ebd7bc;
            --text-main: #4a2e16;
            --text-sub: #7a5230;
            --accent: #b86f2c;
            --accent-hover: #96571f;
            --accent-soft: #faefe1;
            --prompt-bg: #6b411c;
            --prompt-text: #ffffff;
        }

        [data-theme="ocean"] {
            --bg-gradient: linear-gradient(135deg, #f0f7fc 0%, #e4f1fa 55%, #d6eaf7 100%);
            --card-bg: rgba(255, 255, 255, 0.94);
            --card-border: #b8d8f0;
            --board-bg: rgba(214, 234, 247, 0.85);
            --board-border: #9bc5e6;
            --cell-bg: #ffffff;
            --cell-border: #c9e1f2;
            --cell-back: #dcecf7;
            --text-main: #12344d;
            --text-sub: #3b6380;
            --accent: #2b7bb3;
            --accent-hover: #1f608e;
            --accent-soft: #e6f2fa;
            --prompt-bg: #16496e;
            --prompt-text: #ffffff;
        }

        body {
            font-family: 'Noto Sans TC', sans-serif;
            background: var(--bg-gradient);
            color: var(--text-main);
            min-height: 100vh;
            transition: background 0.35s ease, color 0.25s ease;
            touch-action: manipulation;
        }

        .theme-card {
            background: var(--card-bg);
            border-color: var(--card-border);
            color: var(--text-main);
        }

        .theme-board {
            background: var(--board-bg);
            border-color: var(--board-border);
            box-shadow: 0 14px 32px -10px rgba(15, 23, 42, 0.14);
        }

        .theme-prompt {
            background: var(--prompt-bg);
            color: var(--prompt-text);
        }

        .btn-accent {
            background: var(--accent);
            color: #ffffff;
        }
        .btn-accent:hover {
            background: var(--accent-hover);
        }

        /* 九宮格大按鈕 */
        .grid-cell {
            position: relative;
            background: var(--cell-bg);
            border: 3px solid var(--cell-border);
            box-shadow: 0 6px 0 rgba(15, 23, 42, 0.08);
            transition: transform 0.14s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.16s ease, border-color 0.16s ease, background-color 0.16s ease;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
            cursor: pointer;
            overflow: hidden;
        }

        .grid-cell:active,
        .grid-cell.pressed {
            transform: translateY(3px) scale(0.96);
            box-shadow: 0 2px 0 rgba(15, 23, 42, 0.08);
        }

        /* 平滑彈出 */
        .pop-in {
            animation: popIn 0.24s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
        }
        @keyframes popIn {
            0% { transform: scale(0.65); opacity: 0.2; }
            100% { transform: scale(1); opacity: 1; }
        }

        /* 記憶模式背面 */
        .grid-cell.is-hidden {
            background: var(--cell-back);
            border-style: dashed;
        }

        /* 正確綠色高亮 */
        .grid-cell.is-correct {
            background: #dcfce7 !important;
            border-color: #16a34a !important;
            box-shadow: 0 0 0 4px rgba(22, 163, 74, 0.25) !important;
            transform: scale(0.97);
        }

        /* 錯誤紅色提醒 */
        .grid-cell.is-wrong {
            background: #fee2e2 !important;
            border-color: #dc2626 !important;
            box-shadow: 0 0 0 4px rgba(220, 38, 38, 0.22) !important;
        }

        /* 順序已完成 */
        .grid-cell.is-done {
            background: var(--accent-soft) !important;
            border-color: var(--accent) !important;
            opacity: 0.58;
            transform: scale(0.96);
            cursor: default;
        }

        /* 錯誤答案提示正確位置（記憶模式） */
        .grid-cell.is-hint {
            background: #fef9c3 !important;
            border-color: #eab308 !important;
            box-shadow: 0 0 0 4px rgba(234, 179, 8, 0.35) !important;
            animation: pulseHint 0.5s infinite alternate;
        }
        @keyframes pulseHint {
            from { transform: scale(1); }
            to { transform: scale(1.04); }
        }

        /* 倒數進度條 */
        .cell-bar-wrap {
            position: absolute;
            left: 10%;
            right: 10%;
            bottom: 6px;
            height: 6px;
            border-radius: 9999px;
            background: rgba(15, 23, 42, 0.12);
            overflow: hidden;
            pointer-events: none;
        }
        .cell-bar {
            height: 100%;
            width: 100%;
            border-radius: 9999px;
            background: linear-gradient(90deg, #22c55e, #f59e0b, #ef4444);
            transform-origin: left center;
        }

        /* 錯誤微震動 */
        .screen-shake {
            animation: shake 0.32s cubic-bezier(.36,.07,.19,.97) both;
        }
        @keyframes shake {
            10%, 90% { transform: translate3d(-4px, 0, 0); }
            20%, 80% { transform: translate3d(5px, 0, 0); }
            30%, 50%, 70% { transform: translate3d(-6px, 0, 0); }
            40%, 60% { transform: translate3d(6px, 0, 0); }
        }

        /* 漂浮得分文字 */
        .floating-text {
            position: absolute;
            pointer-events: none;
            font-weight: 900;
            font-size: 1.5rem;
            z-index: 40;
            text-shadow: 0 2px 6px rgba(255, 255, 255, 0.95);
            animation: floatUp 0.72s ease-out forwards;
            transform: translate(-50%, -50%);
            white-space: nowrap;
        }
        @keyframes floatUp {
            0% { opacity: 1; transform: translate(-50%, -20%) scale(0.85); }
            35% { opacity: 1; transform: translate(-50%, -90%) scale(1.15); }
            100% { opacity: 0; transform: translate(-50%, -155%) scale(0.95); }
        }

        /* 粒子爆開特效 */
        .particle {
            position: absolute;
            pointer-events: none;
            border-radius: 9999px;
            z-index: 35;
            animation: particleBurst 0.55s ease-out forwards;
        }
        @keyframes particleBurst {
            0% { opacity: 1; transform: translate(0, 0) scale(1); }
            100% { opacity: 0; transform: translate(var(--tx), var(--ty)) scale(0.15); }
        }
    </style>
</head>
<body class="antialiased pb-14">

    <!-- ============================================ -->
    <!-- 頂部導覽列：標題、音效、雙分頁 -->
    <!-- ============================================ -->
    <header class="sticky top-0 z-40 theme-card border-b backdrop-blur-md px-4 py-3 shadow-sm">
        <div class="max-w-4xl mx-auto flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3 min-w-0">
                <div id="nav-badge" class="w-11 h-11 rounded-2xl btn-accent flex items-center justify-center text-2xl shadow-sm shrink-0">
                    🌿
                </div>
                <div class="min-w-0">
                    <h1 id="nav-title" class="text-lg sm:text-xl font-black truncate">超商採買分類</h1>
                    <p id="nav-mode-label" class="text-xs font-bold opacity-75">模式：分類配對反應</p>
                </div>
            </div>

            <div class="flex items-center gap-2">
                <button id="btn-mute" onclick="toggleMute()" title="切換音效"
                    class="w-10 h-10 rounded-xl border-2 border-current/15 flex items-center justify-center text-lg hover:scale-105 active:scale-95 transition">
                    🔊
                </button>
                <div class="flex items-center p-1 rounded-2xl bg-black/5 border border-black/10">
                    <button id="tab-play" onclick="switchTab('play')"
                        class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-black transition bg-white text-slate-900 shadow-sm">
                        🎮 開始遊玩
                    </button>
                    <button id="tab-edit" onclick="switchTab('edit')"
                        class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition opacity-75 hover:opacity-100">
                        ⚙️ 自訂產生器
                    </button>
                </div>
            </div>
        </div>
    </header>

    <main class="max-w-3xl mx-auto px-4 pt-5 sm:pt-6">

        <!-- ============================================ -->
        <!-- 分頁 1：開始遊玩 -->
        <!-- ============================================ -->
        <section id="view-play" class="space-y-4">

            <!-- 即時狀態列 -->
            <div class="grid grid-cols-4 gap-2 sm:gap-3">
                <div class="theme-card border-2 rounded-2xl p-2.5 sm:p-3 text-center shadow-sm">
                    <div class="text-xs font-bold opacity-75">分數</div>
                    <div id="stat-score" class="text-2xl sm:text-3xl font-black tabular-nums mt-0.5">0</div>
                </div>
                <div class="theme-card border-2 rounded-2xl p-2.5 sm:p-3 text-center shadow-sm">
                    <div class="text-xs font-bold opacity-75">剩餘時間</div>
                    <div id="stat-time" class="text-2xl sm:text-3xl font-black tabular-nums mt-0.5 text-rose-600">60s</div>
                </div>
                <div class="theme-card border-2 rounded-2xl p-2.5 sm:p-3 text-center shadow-sm">
                    <div class="text-xs font-bold opacity-75">連擊</div>
                    <div id="stat-combo" class="text-2xl sm:text-3xl font-black tabular-nums mt-0.5 text-amber-600">x0</div>
                </div>
                <div class="theme-card border-2 rounded-2xl p-2.5 sm:p-3 text-center shadow-sm">
                    <div class="text-xs font-bold opacity-75">最高分</div>
                    <div id="stat-best" class="text-2xl sm:text-3xl font-black tabular-nums mt-0.5 text-emerald-700">0</div>
                </div>
            </div>

            <!-- 鍵盤提示開關 -->
            <div class="flex flex-wrap items-center justify-between gap-2 px-1 text-xs sm:text-sm font-bold opacity-85">
                <span id="sub-status">點擊下方「開始挑戰」即可遊玩</span>
                <div class="flex items-center gap-3">
                    <label class="flex items-center gap-1.5 cursor-pointer select-none">
                        <input type="checkbox" id="toggle-tts" checked onchange="toggleTTS(this.checked)" class="w-4 h-4 rounded accent-emerald-600">
                        <span>🗣️ 語音朗讀</span>
                    </label>
                    <label class="flex items-center gap-1.5 cursor-pointer select-none">
                        <input type="checkbox" id="toggle-key-hints" onchange="toggleKeyHints(this.checked)" class="w-4 h-4 rounded accent-emerald-600">
                        <span>鍵盤提示</span>
                    </label>
                </div>
            </div>

            <!-- 大字任務提示列 -->
            <div id="prompt-bar" class="theme-prompt rounded-3xl px-5 py-4 text-center shadow-md transition-all">
                <div id="prompt-text" class="text-xl sm:text-2xl md:text-3xl font-black tracking-wide leading-snug">
                    準備好開始生活健腦反應挑戰！
                </div>
                <div id="prompt-sub" class="text-xs sm:text-sm font-bold opacity-85 mt-1">
                    可先在上方切換「自訂產生器」調整模式與主題
                </div>
            </div>

            <!-- 3x3 九宮格遊戲區 -->
            <div id="game-board-wrapper" class="relative rounded-3xl theme-board border-2 p-3.5 sm:p-5 select-none">
                <div id="game-grid" class="grid grid-cols-3 gap-3 sm:gap-4 aspect-square max-w-[500px] mx-auto">
                    <!-- JS 動態產生 9 個大按鈕 -->
                </div>

                <!-- 開始前覆蓋層 -->
                <div id="overlay-start" class="absolute inset-0 rounded-[22px] bg-slate-900/45 backdrop-blur-[3px] flex flex-col items-center justify-center p-6 text-center z-20">
                    <div id="overlay-icon" class="text-6xl mb-3 drop-shadow">🌿</div>
                    <h2 id="overlay-title" class="text-2xl sm:text-3xl font-black text-white drop-shadow mb-2">超商採買分類</h2>
                    <p id="overlay-desc" class="text-sm sm:text-base font-bold text-white/95 mb-6 max-w-sm leading-relaxed">
                        依照上方提示快速點擊正確分類的生活物品，訓練專注與反應力！
                    </p>
                    <button onclick="startGame()"
                        class="px-9 py-4 rounded-2xl btn-accent active:scale-95 text-white font-black text-xl shadow-xl transition">
                        ▶ 開始挑戰
                    </button>
                </div>

                <!-- 結束結算覆蓋層 -->
                <div id="overlay-end" class="hidden absolute inset-0 rounded-[22px] bg-slate-900/60 backdrop-blur-sm flex-col items-center justify-center p-5 text-center z-20">
                    <div class="bg-white text-slate-900 rounded-3xl p-6 max-w-sm w-full shadow-2xl space-y-4">
                        <div class="text-5xl">🎉</div>
                        <div>
                            <h2 class="text-2xl font-black">挑戰完成！</h2>
                            <div id="result-badge" class="inline-block mt-2 px-4 py-1.5 rounded-full bg-emerald-100 text-emerald-800 font-black text-sm">
                                稱號計算中...
                            </div>
                        </div>

                        <div class="grid grid-cols-2 gap-2.5 text-center">
                            <div class="bg-slate-50 rounded-2xl p-3 border border-slate-100">
                                <div class="text-xs font-bold text-slate-500">最終得分</div>
                                <div id="res-score" class="text-2xl font-black text-slate-900 mt-0.5">0</div>
                            </div>
                            <div class="bg-slate-50 rounded-2xl p-3 border border-slate-100">
                                <div class="text-xs font-bold text-slate-500">答對數</div>
                                <div id="res-hits" class="text-2xl font-black text-emerald-700 mt-0.5">0</div>
                            </div>
                            <div class="bg-slate-50 rounded-2xl p-3 border border-slate-100">
                                <div class="text-xs font-bold text-slate-500">命中率</div>
                                <div id="res-accuracy" class="text-2xl font-black text-sky-700 mt-0.5">0%</div>
                            </div>
                            <div class="bg-slate-50 rounded-2xl p-3 border border-slate-100">
                                <div class="text-xs font-bold text-slate-500">最高連擊</div>
                                <div id="res-combo" class="text-2xl font-black text-amber-600 mt-0.5">x0</div>
                            </div>
                        </div>

                        <div class="pt-1 flex gap-2.5">
                            <button onclick="startGame()"
                                class="flex-1 py-3 rounded-2xl btn-accent font-black text-base shadow transition active:scale-95">
                                🔄 再玩一次
                            </button>
                            <button onclick="switchTab('edit')"
                                class="px-4 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold text-base transition">
                                返回設定
                            </button>
                        </div>
                    </div>
                </div>
            </div>

        </section>

        <!-- ============================================ -->
        <!-- 分頁 2：自訂產生器 -->
        <!-- ============================================ -->
        <section id="view-edit" class="hidden space-y-5">

            <!-- 4 組一鍵套用生活主題範本 -->
            <div class="theme-card border-2 rounded-3xl p-5 shadow-sm space-y-3">
                <h2 class="text-lg font-black">✨ 一鍵套用生活主題範本</h2>
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                    <button onclick="applyPreset('store_category')" class="p-3.5 rounded-2xl bg-emerald-50 hover:bg-emerald-100 border-2 border-emerald-200 text-slate-900 text-center transition active:scale-95">
                        <div class="text-2xl mb-1">🍎🧴🥤</div>
                        <div class="text-sm font-black">超商採買分類</div>
                        <div class="text-[11px] font-bold text-emerald-700 mt-0.5">分類配對</div>
                    </button>
                    <button onclick="applyPreset('home_memory')" class="p-3.5 rounded-2xl bg-amber-50 hover:bg-amber-100 border-2 border-amber-200 text-slate-900 text-center transition active:scale-95">
                        <div class="text-2xl mb-1">🔑👓⏰</div>
                        <div class="text-sm font-black">居家日常用品</div>
                        <div class="text-[11px] font-bold text-amber-700 mt-0.5">生活記憶</div>
                    </button>
                    <button onclick="applyPreset('health_category')" class="p-3.5 rounded-2xl bg-sky-50 hover:bg-sky-100 border-2 border-sky-200 text-slate-900 text-center transition active:scale-95">
                        <div class="text-2xl mb-1">🥦🏃💧</div>
                        <div class="text-sm font-black">健康飲食與運動</div>
                        <div class="text-[11px] font-bold text-sky-700 mt-0.5">分類配對</div>
                    </button>
                    <button onclick="applyPreset('morning_seq')" class="p-3.5 rounded-2xl bg-pink-50 hover:bg-pink-100 border-2 border-pink-200 text-slate-900 text-center transition active:scale-95">
                        <div class="text-2xl mb-1">⏰🪥👟</div>
                        <div class="text-sm font-black">晨間出門步驟</div>
                        <div class="text-[11px] font-bold text-pink-700 mt-0.5">日常順序</div>
                    </button>
                </div>
            </div>

            <!-- 基本參數設定 -->
            <div class="theme-card border-2 rounded-3xl p-5 shadow-sm space-y-5">
                <h2 class="text-lg font-black">🛠️ 基本遊戲設定</h2>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-sm font-bold mb-1.5">遊戲標題</label>
                        <input type="text" id="input-title" oninput="updateConfig('title', this.value)"
                            class="w-full px-4 py-3 rounded-2xl bg-white text-slate-900 border-2 border-slate-200 text-base font-bold outline-none focus:border-emerald-500">
                    </div>
                    <div>
                        <label class="block text-sm font-bold mb-1.5">認知遊戲模式</label>
                        <select id="input-mode" onchange="changeMode(this.value)"
                            class="w-full px-4 py-3 rounded-2xl bg-white text-slate-900 border-2 border-slate-200 text-base font-bold outline-none focus:border-emerald-500">
                            <option value="category">分類配對反應（Category Match）</option>
                            <option value="memory">生活記憶快打（Memory Match）</option>
                            <option value="sequence">日常順序／連點（Sequence）</option>
                        </select>
                    </div>
                </div>

                <!-- 遊玩時間 & 難度速度 -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-sm font-bold mb-1.5">遊玩時間</label>
                        <div class="grid grid-cols-3 gap-2">
                            <button onclick="updateConfig('duration', 30)" id="dur-30" class="py-2.5 rounded-xl text-sm font-black border-2 transition">30 秒</button>
                            <button onclick="updateConfig('duration', 60)" id="dur-60" class="py-2.5 rounded-xl text-sm font-black border-2 transition">60 秒</button>
                            <button onclick="updateConfig('duration', 90)" id="dur-90" class="py-2.5 rounded-xl text-sm font-black border-2 transition">90 秒</button>
                        </div>
                    </div>
                    <div>
                        <label class="block text-sm font-bold mb-1.5">難度速度</label>
                        <div class="grid grid-cols-3 gap-2">
                            <button onclick="updateConfig('speed', 'easy')" id="spd-easy" class="py-2.5 rounded-xl text-sm font-black border-2 transition">輕鬆</button>
                            <button onclick="updateConfig('speed', 'normal')" id="spd-normal" class="py-2.5 rounded-xl text-sm font-black border-2 transition">普通</button>
                            <button onclick="updateConfig('speed', 'hard')" id="spd-hard" class="py-2.5 rounded-xl text-sm font-black border-2 transition">挑戰</button>
                        </div>
                    </div>
                </div>

                <!-- 顯示格子文字標籤開關 -->
                <label class="flex items-center justify-between gap-3 p-3.5 rounded-2xl bg-black/5 cursor-pointer select-none">
                    <div>
                        <div class="text-sm font-black">顯示格子文字標籤</div>
                        <div class="text-xs font-bold opacity-75">關閉後僅顯示大 Emoji 圖示，增加視覺辨識挑戰</div>
                    </div>
                    <input type="checkbox" id="input-show-labels" onchange="updateConfig('showLabels', this.checked)" class="w-5 h-5 rounded accent-emerald-600">
                </label>

                <!-- 混合全部主題題庫開關 -->
                <label class="flex items-center justify-between gap-3 p-3.5 rounded-2xl bg-emerald-50 border border-emerald-200 cursor-pointer select-none">
                    <div>
                        <div class="text-sm font-black text-emerald-900">🔀 混合全部主題題庫（推薦）</div>
                        <div class="text-xs font-bold text-emerald-700">開啟後會自動融合超商、居家、健康、晨間等所有生活物品，不會一直重複同一組！</div>
                    </div>
                    <input type="checkbox" id="input-mix-all" onchange="updateConfig('mixAllThemes', this.checked)" class="w-5 h-5 rounded accent-emerald-600">
                </label>

                <!-- 長輩溫柔無壓力模式開關 -->
                <label class="flex items-center justify-between gap-3 p-3.5 rounded-2xl bg-amber-50 border border-amber-200 cursor-pointer select-none">
                    <div>
                        <div class="text-sm font-black text-amber-900">🧓 長輩溫柔模式（不扣分、不震動）</div>
                        <div class="text-xs font-bold text-amber-800">答錯不會扣分也不會中斷連擊，畫面不閃晃，改以溫柔提醒陪伴遊玩</div>
                    </div>
                    <input type="checkbox" id="input-gentle-mode" onchange="updateConfig('gentleMode', this.checked)" class="w-5 h-5 rounded accent-amber-600">
                </label>

                <!-- 4 種主題配色 -->
                <div>
                    <label class="block text-sm font-bold mb-1.5">主題配色</label>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                        <button onclick="updateConfig('theme', 'sage')" class="py-3 px-3 rounded-xl text-sm font-black border-2 bg-[#eff5f0] text-[#1f3327] border-[#9bc0a7] transition">🌿 日系清新</button>
                        <button onclick="updateConfig('theme', 'macaron')" class="py-3 px-3 rounded-xl text-sm font-black border-2 bg-[#fdf2f8] text-[#4a233d] border-[#f4b8da] transition">🧁 馬卡龍粉彩</button>
                        <button onclick="updateConfig('theme', 'wood')" class="py-3 px-3 rounded-xl text-sm font-black border-2 bg-[#f7ebda] text-[#4a2e16] border-[#d2b38c] transition">🪵 暖陽木質</button>
                        <button onclick="updateConfig('theme', 'ocean')" class="py-3 px-3 rounded-xl text-sm font-black border-2 bg-[#e4f1fa] text-[#12344d] border-[#9bc5e6] transition">🌊 海洋護眼藍</button>
                    </div>
                </div>
            </div>

            <!-- 編輯當前題庫 -->
            <div class="theme-card border-2 rounded-3xl p-5 shadow-sm space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <h2 class="text-lg font-black">📝 編輯當前題庫</h2>
                    <span id="editor-hint" class="text-xs font-bold opacity-75">可直接修改分類名稱、物品 Emoji 與中文</span>
                </div>
                <div id="bank-editor" class="space-y-3">
                    <!-- JS 動態產生題庫編輯表單 -->
                </div>

                <div class="pt-2">
                    <button onclick="applyAndPlay()"
                        class="w-full py-4 rounded-2xl btn-accent active:scale-[0.99] text-white font-black text-lg shadow-lg transition">
                        🚀 套用並開始玩
                    </button>
                </div>
            </div>

        </section>

    </main>

    <script>
        // =========================================================
        // 4 組一鍵套用生活主題範本
        // =========================================================
        const PRESETS = {
            store_category: {
                title: '超商採買分類',
                mode: 'category',
                theme: 'sage',
                icon: '🛒',
                categories: [
                    { name: '水果', items: [{ e: '🍎', t: '蘋果' }, { e: '🍌', t: '香蕉' }, { e: '🍇', t: '葡萄' }] },
                    { name: '飲料', items: [{ e: '🥤', t: '汽水' }, { e: '🥛', t: '鮮奶' }, { e: '☕', t: '咖啡' }] },
                    { name: '清潔用品', items: [{ e: '🧴', t: '沐浴乳' }, { e: '🧼', t: '香皂' }, { e: '🧻', t: '衛生紙' }] }
                ],
                memoryItems: [
                    { e: '🔑', t: '鑰匙' }, { e: '👓', t: '眼鏡' }, { e: '⏰', t: '鬧鐘' },
                    { e: '📱', t: '手機' }, { e: '👛', t: '錢包' }, { e: '☂️', t: '雨傘' },
                    { e: '🪥', t: '牙刷' }, { e: '🥣', t: '飯碗' }, { e: '🎧', t: '耳機' }
                ],
                sequenceItems: [
                    { e: '⏰', t: '起床' }, { e: '🪥', t: '刷牙' }, { e: '👕', t: '換衣' },
                    { e: '🥪', t: '吃早餐' }, { e: '🔑', t: '拿鑰匙' }, { e: '👟', t: '穿鞋' },
                    { e: '💡', t: '關燈' }, { e: '🔒', t: '鎖門' }, { e: '🚶', t: '出門' }
                ]
            },
            home_memory: {
                title: '居家日常用品',
                mode: 'memory',
                theme: 'wood',
                icon: '🏠',
                categories: [
                    { name: '廚房用品', items: [{ e: '🍳', t: '平底鍋' }, { e: '🥣', t: '飯碗' }, { e: '🥄', t: '湯匙' }] },
                    { name: '衛浴用品', items: [{ e: '🪥', t: '牙刷' }, { e: '🧼', t: '香皂' }, { e: '🧻', t: '衛生紙' }] },
                    { name: '隨身物品', items: [{ e: '🔑', t: '鑰匙' }, { e: '👛', t: '錢包' }, { e: '👓', t: '眼鏡' }] }
                ],
                memoryItems: [
                    { e: '🔑', t: '鑰匙' }, { e: '👓', t: '眼鏡' }, { e: '⏰', t: '鬧鐘' },
                    { e: '📱', t: '手機' }, { e: '👛', t: '錢包' }, { e: '☂️', t: '雨傘' },
                    { e: '🪥', t: '牙刷' }, { e: '☕', t: '馬克杯' }, { e: '✂️', t: '剪刀' }
                ],
                sequenceItems: [
                    { e: '1️⃣', t: '1' }, { e: '2️⃣', t: '2' }, { e: '3️⃣', t: '3' },
                    { e: '4️⃣', t: '4' }, { e: '5️⃣', t: '5' }, { e: '6️⃣', t: '6' },
                    { e: '7️⃣', t: '7' }, { e: '8️⃣', t: '8' }, { e: '9️⃣', t: '9' }
                ]
            },
            health_category: {
                title: '健康飲食與運動',
                mode: 'category',
                theme: 'ocean',
                icon: '🥦',
                categories: [
                    { name: '健康蔬果', items: [{ e: '🥦', t: '花椰菜' }, { e: '🥕', t: '胡蘿蔔' }, { e: '🍅', t: '番茄' }] },
                    { name: '運動項目', items: [{ e: '🏃', t: '慢跑' }, { e: '🚴', t: '騎車' }, { e: '🏊', t: '游泳' }] },
                    { name: '補充水分', items: [{ e: '💧', t: '白開水' }, { e: '🍵', t: '綠茶' }, { e: '🥛', t: '豆漿' }] }
                ],
                memoryItems: [
                    { e: '🥦', t: '花椰菜' }, { e: '🍎', t: '蘋果' }, { e: '💧', t: '白開水' },
                    { e: '🏃', t: '慢跑' }, { e: '🧘', t: '伸展' }, { e: '🚴', t: '單車' },
                    { e: '🥚', t: '水煮蛋' }, { e: '🐟', t: '鮮魚' }, { e: '😴', t: '睡眠' }
                ],
                sequenceItems: [
                    { e: '💧', t: '喝水' }, { e: '🧘', t: '暖身' }, { e: '🏃', t: '快走' },
                    { e: '🚴', t: '踩車' }, { e: '💦', t: '擦汗' }, { e: '🥤', t: '補水' },
                    { e: '🙆', t: '拉筋' }, { e: '🚿', t: '沖澡' }, { e: '😌', t: '休息' }
                ]
            },
            morning_seq: {
                title: '晨間出門步驟',
                mode: 'sequence',
                theme: 'macaron',
                icon: '☀️',
                categories: [
                    { name: '晨間用品', items: [{ e: '⏰', t: '鬧鐘' }, { e: '🪥', t: '牙刷' }, { e: '👕', t: '衣服' }] },
                    { name: '早餐點心', items: [{ e: '🥪', t: '三明治' }, { e: '🥛', t: '鮮奶' }, { e: '🍎', t: '蘋果' }] },
                    { name: '出門必備', items: [{ e: '🔑', t: '鑰匙' }, { e: '👟', t: '布鞋' }, { e: '👛', t: '錢包' }] }
                ],
                memoryItems: [
                    { e: '⏰', t: '鬧鐘' }, { e: '🪥', t: '牙刷' }, { e: '👕', t: '衣服' },
                    { e: '🥪', t: '三明治' }, { e: '🔑', t: '鑰匙' }, { e: '👟', t: '布鞋' },
                    { e: '💡', t: '電燈' }, { e: '🔒', t: '門鎖' }, { e: '🎒', t: '包包' }
                ],
                sequenceItems: [
                    { e: '⏰', t: '起床' }, { e: '🪥', t: '刷牙' }, { e: '👕', t: '換衣' },
                    { e: '🥪', t: '吃早餐' }, { e: '🔑', t: '拿鑰匙' }, { e: '👟', t: '穿鞋' },
                    { e: '💡', t: '關燈' }, { e: '🔒', t: '鎖門' }, { e: '🚶', t: '出門' }
                ]
            }
        };

        const MODE_META = {
            category: { label: '模式：分類配對反應', desc: '上方會指定生活分類，在物品消失前快速點擊正確類別的格子！' },
            memory: { label: '模式：生活記憶快打', desc: '先記住 9 格物品位置，翻面後憑記憶找出指定的生活物品！' },
            sequence: { label: '模式：日常順序／連點', desc: '依照正確的順序快速依序點擊 9 格，完成整組進入下一輪！' }
        };

        const SPEED_CFG = {
            easy: { catLife: 4500, catInterval: 2000, memPreview: 5500 },
            normal: { catLife: 2800, catInterval: 1300, memPreview: 3600 },
            hard: { catLife: 1800, catInterval: 900, memPreview: 2400 }
        };

        const KEY_MAP = ['7', '8', '9', '4', '5', '6', '1', '2', '3'];
        const STORAGE_CONFIG = 'cog_life_grid_cfg_v1';
        const STORAGE_BEST = 'cog_life_grid_best_v1';

        let config = {
            title: '超商採買分類',
            mode: 'category',
            theme: 'sage',
            icon: '🛒',
            duration: 60,
            speed: 'easy',
            showLabels: true,
            mixAllThemes: true,
            gentleMode: true,
            ttsEnabled: true,
            showKeys: false,
            categories: JSON.parse(JSON.stringify(PRESETS.store_category.categories)),
            memoryItems: JSON.parse(JSON.stringify(PRESETS.store_category.memoryItems)),
            sequenceItems: JSON.parse(JSON.stringify(PRESETS.store_category.sequenceItems))
        };

        let state = {
            playing: false,
            score: 0,
            timeLeft: 60,
            combo: 0,
            maxCombo: 0,
            hits: 0,
            clicks: 0,
            bestScore: 0,
            muted: false,
            countdownTimer: null,
            spawnTimer: null,
            rafId: null,
            // 分類模式狀態
            targetCatIdx: 0,
            catSwitchCount: 0,
            // 記憶模式狀態
            memPhase: 'idle', // preview | ask | feedback
            memBoard: [],
            memTargetIdx: -1,
            memTimeout: null,
            memRoundStart: 0,
            // 順序模式狀態
            seqBoard: [],
            seqNextOrder: 0,
            // 九宮格狀態
            cells: Array.from({ length: 9 }, () => ({ active: false, catIdx: -1, item: null, start: 0, life: 2000 }))
        };

        // =========================================================
        // Web Audio API 輕柔合成音效
        // =========================================================
        let audioCtx = null;
        function ensureAudio() {
            if (!audioCtx) {
                const AC = window.AudioContext || window.webkitAudioContext;
                if (AC) audioCtx = new AC();
            }
            if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
        }

        function playTone(freq, endFreq, dur, type = 'sine', vol = 0.12) {
            if (state.muted) return;
            ensureAudio();
            if (!audioCtx) return;
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = type;
            osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
            if (endFreq) osc.frequency.exponentialRampToValueAtTime(endFreq, audioCtx.currentTime + dur);
            gain.gain.setValueAtTime(vol, audioCtx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start();
            osc.stop(audioCtx.currentTime + dur);
        }

        function sfxCorrect() {
            const boost = Math.min(state.combo * 24, 240);
            playTone(523 + boost, 659 + boost, 0.12, 'triangle', 0.13);
            setTimeout(() => playTone(659 + boost, 784 + boost, 0.14, 'sine', 0.11), 65);
        }
        function sfxWrong() { playTone(210, 120, 0.22, 'sawtooth', 0.11); }
        function sfxClear() {
            playTone(523, 523, 0.1, 'triangle', 0.13);
            setTimeout(() => playTone(659, 659, 0.1, 'triangle', 0.13), 85);
            setTimeout(() => playTone(784, 1046, 0.22, 'sine', 0.14), 170);
        }

        function toggleMute() {
            state.muted = !state.muted;
            document.getElementById('btn-mute').textContent = state.muted ? '🔇' : '🔊';
        }

        function speakText(text) {
            if (!config.ttsEnabled || state.muted || !('speechSynthesis' in window)) return;
            try {
                window.speechSynthesis.cancel();
                const clean = String(text).replace(/[【】\[\]🎉👀🍎🍌🍇🥤🥛☕🧴🧼🧻🔑👓⏰📱👛☂️🪥🥣🎧🥦🥕🍅🏃🚴🏊💧🍵🥚🐟😴🧘☀️🥪💡🔒🚶]/g, '');
                const utter = new SpeechSynthesisUtterance(clean);
                utter.lang = 'zh-TW';
                utter.rate = 0.92;
                utter.pitch = 1.05;
                window.speechSynthesis.speak(utter);
            } catch (e) {}
        }

        function toggleTTS(enabled) {
            config.ttsEnabled = enabled;
            saveConfig();
            if (!enabled && 'speechSynthesis' in window) window.speechSynthesis.cancel();
        }

        // =========================================================
        // 初始化與狀態儲存
        // =========================================================
        window.onload = function () {
            try {
                const saved = localStorage.getItem(STORAGE_CONFIG);
                if (saved) config = { ...config, ...JSON.parse(saved) };
                const best = localStorage.getItem(STORAGE_BEST);
                if (best) state.bestScore = Number(best) || 0;
            } catch (e) {}

            buildGridDOM();
            applyConfigToUI();
            renderBankEditor();
            window.addEventListener('keydown', handleKeyDown);
        };

        function saveConfig() {
            try { localStorage.setItem(STORAGE_CONFIG, JSON.stringify(config)); } catch (e) {}
        }

        function buildGridDOM() {
            const grid = document.getElementById('game-grid');
            grid.innerHTML = '';
            for (let i = 0; i < 9; i++) {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.id = `cell-${i}`;
                btn.className = 'grid-cell rounded-3xl flex flex-col items-center justify-center p-2 gap-1';
                btn.addEventListener('pointerdown', (e) => {
                    e.preventDefault();
                    btn.classList.add('pressed');
                    setTimeout(() => btn.classList.remove('pressed'), 120);
                    handleCellTap(i, e.clientX, e.clientY);
                });
                btn.innerHTML = `
                    <span id="key-hint-${i}" class="absolute top-2 left-2.5 text-xs font-black opacity-40 pointer-events-none ${config.showKeys ? '' : 'hidden'}">${KEY_MAP[i]}</span>
                    <span id="badge-${i}" class="hidden absolute top-2 right-2.5 text-xs font-black px-1.5 py-0.5 rounded-full bg-emerald-600 text-white pointer-events-none">✓</span>
                    <span id="emoji-${i}" class="text-4xl sm:text-5xl leading-none pointer-events-none"></span>
                    <span id="label-${i}" class="text-sm sm:text-base font-black leading-tight text-center pointer-events-none ${config.showLabels ? '' : 'hidden'}"></span>
                    <div id="bar-wrap-${i}" class="cell-bar-wrap hidden"><div id="bar-${i}" class="cell-bar"></div></div>
                `;
                grid.appendChild(btn);
            }
        }

        function applyConfigToUI() {
            document.documentElement.setAttribute('data-theme', config.theme || 'sage');
            const meta = MODE_META[config.mode] || MODE_META.category;

            document.getElementById('nav-badge').textContent = config.icon || '🌿';
            document.getElementById('nav-title').textContent = config.title;
            document.getElementById('nav-mode-label').textContent = meta.label;
            document.getElementById('overlay-icon').textContent = config.icon || '🌿';
            document.getElementById('overlay-title').textContent = config.title;
            document.getElementById('overlay-desc').textContent = meta.desc;
            document.getElementById('stat-best').textContent = state.bestScore;
            if (!state.playing) document.getElementById('stat-time').textContent = `${config.duration}s`;

            // 同步設定頁表單
            document.getElementById('input-title').value = config.title;
            document.getElementById('input-mode').value = config.mode;
            document.getElementById('input-show-labels').checked = config.showLabels;
            const mixEl = document.getElementById('input-mix-all');
            if (mixEl) mixEl.checked = config.mixAllThemes !== false;
            const gentleEl = document.getElementById('input-gentle-mode');
            if (gentleEl) gentleEl.checked = config.gentleMode !== false;
            const ttsEl = document.getElementById('toggle-tts');
            if (ttsEl) ttsEl.checked = config.ttsEnabled !== false;
            document.getElementById('toggle-key-hints').checked = config.showKeys;

            [30, 60, 90].forEach(d => {
                const el = document.getElementById(`dur-${d}`);
                el.className = d === config.duration
                    ? 'py-2.5 rounded-xl text-sm font-black border-2 btn-accent border-transparent shadow-sm'
                    : 'py-2.5 rounded-xl text-sm font-black border-2 bg-white/80 text-slate-800 border-slate-200 hover:bg-white';
            });
            ['easy', 'normal', 'hard'].forEach(s => {
                const el = document.getElementById(`spd-${s}`);
                el.className = s === config.speed
                    ? 'py-2.5 rounded-xl text-sm font-black border-2 btn-accent border-transparent shadow-sm'
                    : 'py-2.5 rounded-xl text-sm font-black border-2 bg-white/80 text-slate-800 border-slate-200 hover:bg-white';
            });

            toggleKeyHints(config.showKeys);
            for (let i = 0; i < 9; i++) {
                const lbl = document.getElementById(`label-${i}`);
                if (lbl) lbl.classList.toggle('hidden', !config.showLabels);
            }
        }

        function toggleKeyHints(show) {
            config.showKeys = show;
            saveConfig();
            for (let i = 0; i < 9; i++) {
                const el = document.getElementById(`key-hint-${i}`);
                if (el) el.classList.toggle('hidden', !show);
            }
        }

        function switchTab(tab) {
            const playSec = document.getElementById('view-play');
            const editSec = document.getElementById('view-edit');
            const tabPlay = document.getElementById('tab-play');
            const tabEdit = document.getElementById('tab-edit');

            if (tab === 'play') {
                playSec.classList.remove('hidden');
                editSec.classList.add('hidden');
                tabPlay.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-black transition bg-white text-slate-900 shadow-sm';
                tabEdit.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition opacity-75 hover:opacity-100';
            } else {
                stopAllLoops();
                playSec.classList.add('hidden');
                editSec.classList.remove('hidden');
                tabEdit.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-black transition bg-white text-slate-900 shadow-sm';
                tabPlay.className = 'px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition opacity-75 hover:opacity-100';
                renderBankEditor();
            }
        }

        function updateConfig(key, value) {
            config[key] = value;
            saveConfig();
            applyConfigToUI();
        }

        function changeMode(mode) {
            config.mode = mode;
            saveConfig();
            applyConfigToUI();
            renderBankEditor();
        }

        function applyPreset(key) {
            const p = PRESETS[key];
            if (!p) return;
            config.title = p.title;
            config.mode = p.mode;
            config.theme = p.theme;
            config.icon = p.icon;
            config.categories = JSON.parse(JSON.stringify(p.categories));
            config.memoryItems = JSON.parse(JSON.stringify(p.memoryItems));
            config.sequenceItems = JSON.parse(JSON.stringify(p.sequenceItems));
            saveConfig();
            applyConfigToUI();
            renderBankEditor();
        }

        function applyAndPlay() {
            saveConfig();
            applyConfigToUI();
            switchTab('play');
            startGame();
        }

        // =========================================================
        // 動態題庫來源（支援「混合全部主題題庫」）
        // =========================================================
        function getActiveCategories() {
            if (!config.mixAllThemes) return config.categories;
            const merged = [...config.categories];
            Object.values(PRESETS).forEach(p => {
                p.categories.forEach(c => {
                    if (!merged.some(m => m.name === c.name)) merged.push(c);
                });
            });
            return merged;
        }

        function getActiveMemoryPool() {
            if (!config.mixAllThemes) return [...config.memoryItems];
            const pool = [...config.memoryItems];
            Object.values(PRESETS).forEach(p => {
                p.memoryItems.forEach(it => {
                    if (!pool.some(m => m.t === it.t)) pool.push(it);
                });
            });
            return shuffle(pool).slice(0, 9);
        }

        // =========================================================
        // 模式 1：分類配對反應 (Category Match)
        // =========================================================
        function startCategoryMode() {
            const cats = getActiveCategories();
            state.activeCats = cats;
            state.targetCatIdx = Math.floor(Math.random() * cats.length);
            updateCategoryPrompt();
            document.getElementById('sub-status').textContent = '物品消失前快速點擊正確分類';

            const spd = SPEED_CFG[config.speed] || SPEED_CFG.normal;
            spawnCategoryItem();
            spawnCategoryItem();
            state.spawnTimer = setInterval(spawnCategoryItem, spd.catInterval);
            state.rafId = requestAnimationFrame(categoryLoop);
        }

        function updateCategoryPrompt() {
            const cats = state.activeCats || config.categories;
            const cat = cats[state.targetCatIdx] || cats[0];
            const sub = config.gentleMode ? '慢慢找，答錯沒關係喔' : '點錯其他類別會扣分並中斷連擊';
            setPrompt(`請點選【${cat.name}】`, sub);
            speakText(`請點選${cat.name}`);
        }

        function spawnCategoryItem() {
            if (!state.playing || config.mode !== 'category') return;
            const empty = [];
            state.cells.forEach((c, i) => { if (!c.active) empty.push(i); });
            if (empty.length === 0) return;

            const cats = state.activeCats || config.categories;
            const idx = empty[Math.floor(Math.random() * empty.length)];
            // 確保畫面上常有正確類別
            const hasTarget = state.cells.some(c => c.active && c.catIdx === state.targetCatIdx);
            const catIdx = (!hasTarget || Math.random() < 0.45)
                ? state.targetCatIdx
                : Math.floor(Math.random() * cats.length);

            const cat = cats[catIdx];
            const item = cat.items[Math.floor(Math.random() * cat.items.length)];
            const spd = SPEED_CFG[config.speed] || SPEED_CFG.normal;

            state.cells[idx] = {
                active: true,
                catIdx,
                item,
                start: performance.now(),
                life: spd.catLife
            };

            const cell = document.getElementById(`cell-${idx}`);
            document.getElementById(`emoji-${idx}`).textContent = item.e;
            document.getElementById(`label-${idx}`).textContent = item.t;
            document.getElementById(`bar-wrap-${idx}`).classList.remove('hidden');
            document.getElementById(`bar-${idx}`).style.transform = 'scaleX(1)';
            cell.classList.add('pop-in');
        }

        function categoryLoop(now) {
            if (!state.playing || config.mode !== 'category') return;
            state.cells.forEach((c, i) => {
                if (!c.active) return;
                const ratio = Math.max(0, 1 - (now - c.start) / c.life);
                const bar = document.getElementById(`bar-${i}`);
                if (bar) bar.style.transform = `scaleX(${ratio})`;
                if (ratio <= 0) {
                    state.cells[i].active = false;
                    resetCellVisual(i);
                }
            });
            state.rafId = requestAnimationFrame(categoryLoop);
        }

        // =========================================================
        // 模式 2：生活記憶快打 (Memory Match)
        // =========================================================
        function startMemoryRound() {
            if (!state.playing) return;
            clearTimeout(state.memTimeout);
            state.memPhase = 'preview';
            state.memBoard = getActiveMemoryPool();
            state.memTargetIdx = Math.floor(Math.random() * 9);

            const spd = SPEED_CFG[config.speed] || SPEED_CFG.normal;
            const sec = (spd.memPreview / 1000).toFixed(1);
            setPrompt('👀 請記住位置！', `將在 ${sec} 秒後翻面遮蓋`);
            document.getElementById('sub-status').textContent = '記憶階段：觀察每個格子的物品位置';

            for (let i = 0; i < 9; i++) {
                resetCellVisual(i);
                const it = state.memBoard[i];
                document.getElementById(`emoji-${i}`).textContent = it.e;
                document.getElementById(`label-${i}`).textContent = it.t;
                document.getElementById(`cell-${i}`).classList.add('pop-in');
            }

            state.memTimeout = setTimeout(() => {
                if (!state.playing) return;
                state.memPhase = 'ask';
                const target = state.memBoard[state.memTargetIdx];
                setPrompt(`請找出【${target.t} ${target.e}】`, '憑記憶點擊剛才的位置');
                speakText(`請找出${target.t}`);
                document.getElementById('sub-status').textContent = '回答階段：請點選正確格子';

                for (let i = 0; i < 9; i++) {
                    const cell = document.getElementById(`cell-${i}`);
                    cell.classList.add('is-hidden');
                    document.getElementById(`emoji-${i}`).textContent = `${i + 1}`;
                    document.getElementById(`label-${i}`).textContent = '';
                }
            }, spd.memPreview);
        }

        // =========================================================
        // 模式 3：日常順序／連點 (Sequence)
        // =========================================================
        function startSequenceRound() {
            if (!state.playing) return;
            state.seqNextOrder = 0;
            state.seqBoard = config.sequenceItems.map((it, order) => ({ ...it, order }));
            state.seqBoard = shuffle(state.seqBoard);

            updateSequencePrompt();
            document.getElementById('sub-status').textContent = '順序階段：由第 1 步依序點完 9 步';

            for (let i = 0; i < 9; i++) {
                resetCellVisual(i);
                const it = state.seqBoard[i];
                document.getElementById(`emoji-${i}`).textContent = it.e;
                document.getElementById(`label-${i}`).textContent = it.t;
                document.getElementById(`cell-${i}`).classList.add('pop-in');
            }
        }

        function updateSequencePrompt() {
            const next = config.sequenceItems[state.seqNextOrder];
            if (!next) return;
            setPrompt(`第 ${state.seqNextOrder + 1} 步：請點【${next.t} ${next.e}】`, `已完成 ${state.seqNextOrder} / 9 步`);
            speakText(`第${state.seqNextOrder + 1}步，請點${next.t}`);
        }

        // =========================================================
        // 點擊與鍵盤處理
        // =========================================================
        function handleKeyDown(e) {
            if (!state.playing) return;
            const idx = KEY_MAP.indexOf(e.key);
            if (idx !== -1) {
                e.preventDefault();
                const cell = document.getElementById(`cell-${idx}`);
                cell.classList.add('pressed');
                setTimeout(() => cell.classList.remove('pressed'), 120);
                const r = cell.getBoundingClientRect();
                handleCellTap(idx, r.left + r.width / 2, r.top + r.height / 2);
            }
        }

        function handleCellTap(idx, clientX, clientY) {
            if (!state.playing) return;
            const wrapper = document.getElementById('game-board-wrapper');
            const wr = wrapper.getBoundingClientRect();
            const rx = clientX - wr.left;
            const ry = clientY - wr.top;
            const cell = document.getElementById(`cell-${idx}`);

            // --- 分類配對判定 ---
            if (config.mode === 'category') {
                const c = state.cells[idx];
                if (!c.active) return;
                state.clicks++;
                const isRight = c.catIdx === state.targetCatIdx;
                c.active = false;

                if (isRight) {
                    state.hits++;
                    state.combo++;
                    state.maxCombo = Math.max(state.maxCombo, state.combo);
                    const pts = 15 + Math.min(state.combo, 5) * 3;
                    state.score += pts;
                    sfxCorrect();
                    cell.classList.add('is-correct');
                    spawnFloatingText(wrapper, rx, ry, `+${pts}`, '#15803d');
                    spawnParticles(wrapper, rx, ry, '#22c55e', 9);
                    setTimeout(() => resetCellVisual(idx), 160);

                    state.catSwitchCount++;
                    // 答對 2 題就隨機切換到另一個分類，不再固定重複
                    if (state.catSwitchCount % 2 === 0) {
                        const cats = state.activeCats || config.categories;
                        if (cats.length > 1) {
                            let nextIdx = state.targetCatIdx;
                            while (nextIdx === state.targetCatIdx) {
                                nextIdx = Math.floor(Math.random() * cats.length);
                            }
                            state.targetCatIdx = nextIdx;
                        }
                        updateCategoryPrompt();
                    }
                } else {
                    if (!config.gentleMode) {
                        state.combo = 0;
                        state.score = Math.max(0, state.score - 10);
                        triggerShake(wrapper);
                    }
                    sfxWrong();
                    cell.classList.add('is-wrong');
                    spawnFloatingText(wrapper, rx, ry, config.gentleMode ? '再找找看喔' : '-10 錯囉', config.gentleMode ? '#b45309' : '#dc2626');
                    setTimeout(() => resetCellVisual(idx), 220);
                }
                updateStatsUI();
                return;
            }

            // --- 生活記憶判定 ---
            if (config.mode === 'memory') {
                if (state.memPhase !== 'ask') return;
                state.memPhase = 'feedback';
                state.clicks++;

                const picked = state.memBoard[idx];
                cell.classList.remove('is-hidden');
                document.getElementById(`emoji-${idx}`).textContent = picked.e;
                document.getElementById(`label-${idx}`).textContent = picked.t;

                if (idx === state.memTargetIdx) {
                    state.hits++;
                    state.combo++;
                    state.maxCombo = Math.max(state.maxCombo, state.combo);
                    const pts = 30 + Math.min(state.combo, 5) * 5;
                    state.score += pts;
                    sfxCorrect();
                    cell.classList.add('is-correct');
                    spawnFloatingText(wrapper, rx, ry, `答對 +${pts}`, '#15803d');
                    spawnParticles(wrapper, rx, ry, '#22c55e', 12);
                    state.memTimeout = setTimeout(startMemoryRound, 950);
                } else {
                    if (!config.gentleMode) {
                        state.combo = 0;
                        triggerShake(wrapper);
                    }
                    sfxWrong();
                    cell.classList.add('is-wrong');
                    spawnFloatingText(wrapper, rx, ry, '在這裡喔!', '#b45309');

                    // 提示正確位置
                    const rightCell = document.getElementById(`cell-${state.memTargetIdx}`);
                    const rightItem = state.memBoard[state.memTargetIdx];
                    rightCell.classList.remove('is-hidden');
                    rightCell.classList.add('is-hint');
                    document.getElementById(`emoji-${state.memTargetIdx}`).textContent = rightItem.e;
                    document.getElementById(`label-${state.memTargetIdx}`).textContent = rightItem.t;

                    state.memTimeout = setTimeout(startMemoryRound, 1500);
                }
                updateStatsUI();
                return;
            }

            // --- 日常順序判定 ---
            if (config.mode === 'sequence') {
                const picked = state.seqBoard[idx];
                if (!picked || picked.order < state.seqNextOrder) return;
                state.clicks++;

                if (picked.order === state.seqNextOrder) {
                    state.hits++;
                    state.combo++;
                    state.maxCombo = Math.max(state.maxCombo, state.combo);
                    state.seqNextOrder++;
                    state.score += 12;
                    sfxCorrect();
                    cell.classList.add('is-done');
                    document.getElementById(`badge-${idx}`).classList.remove('hidden');
                    spawnFloatingText(wrapper, rx, ry, '+12', '#15803d');
                    spawnParticles(wrapper, rx, ry, '#22c55e', 7);

                    if (state.seqNextOrder >= 9) {
                        state.score += 40;
                        sfxClear();
                        spawnFloatingText(wrapper, wr.width / 2, wr.height / 2, '完成整組 +40 🎉', '#15803d');
                        setTimeout(startSequenceRound, 800);
                    } else {
                        updateSequencePrompt();
                    }
                } else {
                    if (!config.gentleMode) {
                        state.combo = 0;
                        triggerShake(wrapper);
                    }
                    sfxWrong();
                    cell.classList.add('is-wrong');
                    spawnFloatingText(wrapper, rx, ry, config.gentleMode ? '再試試看喔' : '順序不對喔', config.gentleMode ? '#b45309' : '#dc2626');
                    setTimeout(() => cell.classList.remove('is-wrong'), 240);
                }
                updateStatsUI();
            }
        }

        // =========================================================
        // 工具與特效
        // =========================================================
        function stopAllLoops() {
            state.playing = false;
            clearInterval(state.countdownTimer);
            clearInterval(state.spawnTimer);
            clearTimeout(state.memTimeout);
            if ('speechSynthesis' in window) window.speechSynthesis.cancel();
            if (state.rafId) {
                cancelAnimationFrame(state.rafId);
                state.rafId = null;
            }
        }

        function setPrompt(mainText, subText = '') {
            document.getElementById('prompt-text').textContent = mainText;
            document.getElementById('prompt-sub').textContent = subText;
        }

        function updateStatsUI() {
            document.getElementById('stat-score').textContent = state.score;
            document.getElementById('stat-time').textContent = `${state.timeLeft}s`;
            document.getElementById('stat-combo').textContent = `x${state.combo}`;
            document.getElementById('stat-best').textContent = state.bestScore;
        }

        function resetCellVisual(idx) {
            const cell = document.getElementById(`cell-${idx}`);
            if (!cell) return;
            cell.className = 'grid-cell rounded-3xl flex flex-col items-center justify-center p-2 gap-1';
            document.getElementById(`emoji-${idx}`).textContent = '';
            document.getElementById(`label-${idx}`).textContent = '';
            document.getElementById(`badge-${idx}`).classList.add('hidden');
            document.getElementById(`bar-wrap-${idx}`).classList.add('hidden');
        }

        function startGame() {
            ensureAudio();
            stopAllLoops();

            state.playing = true;
            state.score = 0;
            state.timeLeft = config.duration;
            state.combo = 0;
            state.maxCombo = 0;
            state.hits = 0;
            state.clicks = 0;
            state.catSwitchCount = 0;
            state.cells = Array.from({ length: 9 }, () => ({ active: false, catIdx: -1, item: null, start: 0, life: 2000 }));

            for (let i = 0; i < 9; i++) resetCellVisual(i);
            updateStatsUI();

            document.getElementById('overlay-start').classList.add('hidden');
            const endOverlay = document.getElementById('overlay-end');
            endOverlay.classList.add('hidden');
            endOverlay.classList.remove('flex');

            if (config.mode === 'category') {
                startCategoryMode();
            } else if (config.mode === 'memory') {
                startMemoryRound();
            } else if (config.mode === 'sequence') {
                startSequenceRound();
            }

            state.countdownTimer = setInterval(() => {
                if (!state.playing) return;
                state.timeLeft--;
                updateStatsUI();
                if (state.timeLeft <= 0) {
                    endGame();
                }
            }, 1000);
        }

        function endGame() {
            stopAllLoops();
            sfxClear();

            if (state.score > state.bestScore) {
                state.bestScore = state.score;
                try { localStorage.setItem(STORAGE_BEST, String(state.bestScore)); } catch (e) {}
            }
            updateStatsUI();

            const accuracy = state.clicks > 0 ? Math.round((state.hits / state.clicks) * 100) : 0;
            let badge = '🌱 健腦新手村';
            if (state.score >= 300) badge = '🏆 生活反應大師';
            else if (state.score >= 180) badge = '🌟 超級專注達人';
            else if (state.score >= 90) badge = '👍 靈活小幫手';

            document.getElementById('result-badge').textContent = badge;
            document.getElementById('res-score').textContent = state.score;
            document.getElementById('res-hits').textContent = state.hits;
            document.getElementById('res-accuracy').textContent = `${accuracy}%`;
            document.getElementById('res-combo').textContent = `x${state.maxCombo}`;

            const endOverlay = document.getElementById('overlay-end');
            endOverlay.classList.remove('hidden');
            endOverlay.classList.add('flex');
            setPrompt('時間到！挑戰結束', `最終得分 ${state.score} 分，命中率 ${accuracy}%`);
        }

        function renderBankEditor() {
            const container = document.getElementById('bank-editor');
            if (!container) return;
            container.innerHTML = '';

            if (config.mode === 'category') {
                document.getElementById('editor-hint').textContent = '修改分類名稱與各類別的物品 Emoji / 中文';
                config.categories.forEach((cat, cIdx) => {
                    const card = document.createElement('div');
                    card.className = 'p-4 rounded-2xl bg-black/5 border border-black/10 space-y-2.5';
                    card.innerHTML = `
                        <div class="flex items-center gap-2">
                            <span class="text-xs font-black px-2 py-1 rounded-lg bg-white border border-slate-200">分類 ${cIdx + 1}</span>
                            <input type="text" value="${cat.name}" oninput="config.categories[${cIdx}].name = this.value; saveConfig();"
                                class="flex-1 px-3 py-1.5 rounded-xl bg-white border border-slate-200 text-sm font-black">
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                            ${cat.items.map((it, iIdx) => `
                                <div class="flex items-center gap-1.5 bg-white p-1.5 rounded-xl border border-slate-200">
                                    <input type="text" value="${it.e}" oninput="config.categories[${cIdx}].items[${iIdx}].e = this.value; saveConfig();"
                                        class="w-10 text-center text-lg bg-slate-50 rounded-lg py-1">
                                    <input type="text" value="${it.t}" oninput="config.categories[${cIdx}].items[${iIdx}].t = this.value; saveConfig();"
                                        class="flex-1 min-w-0 text-sm font-bold px-1.5 py-1 bg-transparent outline-none">
                                </div>
                            `).join('')}
                        </div>
                    `;
                    container.appendChild(card);
                });
            } else if (config.mode === 'memory') {
                document.getElementById('editor-hint').textContent = '修改記憶模式使用的 9 個生活物品';
                const grid = document.createElement('div');
                grid.className = 'grid grid-cols-1 sm:grid-cols-3 gap-2.5';
                grid.innerHTML = config.memoryItems.map((it, i) => `
                    <div class="flex items-center gap-1.5 bg-white p-2 rounded-xl border border-slate-200">
                        <span class="text-xs font-black opacity-50 w-4">${i + 1}</span>
                        <input type="text" value="${it.e}" oninput="config.memoryItems[${i}].e = this.value; saveConfig();"
                            class="w-10 text-center text-lg bg-slate-50 rounded-lg py-1">
                        <input type="text" value="${it.t}" oninput="config.memoryItems[${i}].t = this.value; saveConfig();"
                            class="flex-1 min-w-0 text-sm font-bold px-1.5 py-1 bg-transparent outline-none">
                    </div>
                `).join('');
                container.appendChild(grid);
            } else {
                document.getElementById('editor-hint').textContent = '修改日常順序模式的 9 個步驟（由 1 到 9 依序點擊）';
                const grid = document.createElement('div');
                grid.className = 'grid grid-cols-1 sm:grid-cols-3 gap-2.5';
                grid.innerHTML = config.sequenceItems.map((it, i) => `
                    <div class="flex items-center gap-1.5 bg-white p-2 rounded-xl border border-slate-200">
                        <span class="text-xs font-black px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-800">${i + 1}</span>
                        <input type="text" value="${it.e}" oninput="config.sequenceItems[${i}].e = this.value; saveConfig();"
                            class="w-10 text-center text-lg bg-slate-50 rounded-lg py-1">
                        <input type="text" value="${it.t}" oninput="config.sequenceItems[${i}].t = this.value; saveConfig();"
                            class="flex-1 min-w-0 text-sm font-bold px-1.5 py-1 bg-transparent outline-none">
                    </div>
                `).join('');
                container.appendChild(grid);
            }
        }

        function shuffle(arr) {
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
            return arr;
        }

        function triggerShake(el) {
            el.classList.remove('screen-shake');
            void el.offsetWidth;
            el.classList.add('screen-shake');
        }

        function spawnFloatingText(container, x, y, text, color) {
            const el = document.createElement('div');
            el.className = 'floating-text';
            el.textContent = text;
            el.style.left = `${x}px`;
            el.style.top = `${y}px`;
            el.style.color = color;
            container.appendChild(el);
            setTimeout(() => el.remove(), 720);
        }

        function spawnParticles(container, x, y, color, count) {
            for (let i = 0; i < count; i++) {
                const p = document.createElement('div');
                p.className = 'particle';
                const size = 7 + Math.random() * 6;
                const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.4;
                const dist = 36 + Math.random() * 34;
                p.style.width = `${size}px`;
                p.style.height = `${size}px`;
                p.style.backgroundColor = color;
                p.style.left = `${x}px`;
                p.style.top = `${y}px`;
                p.style.setProperty('--tx', `${Math.cos(angle) * dist}px`);
                p.style.setProperty('--ty', `${Math.sin(angle) * dist}px`);
                container.appendChild(p);
                setTimeout(() => p.remove(), 550);
            }
        }
    </script>
</body>
</html>
