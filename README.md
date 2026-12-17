<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Hexforge Games - Turtle Winter Sandbox</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Three.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <!-- Google Fonts: Fredoka (Toon/Game) & Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            margin: 0;
            overflow: hidden;
            font-family: 'Fredoka', 'Inter', sans-serif;
            background-color: #0f172a;
            user-select: none;
            -webkit-user-select: none;
            touch-action: none;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        /* Hexforge Intro Animations */
        @keyframes hexPulse {
            0%, 100% { transform: scale(1) rotate(0deg); filter: drop-shadow(0 0 18px rgba(56, 189, 248, 0.8)); }
            50% { transform: scale(1.08) rotate(30deg); filter: drop-shadow(0 0 36px rgba(14, 165, 233, 1)); }
        }

        @keyframes textGlow {
            0%, 100% { text-shadow: 0 0 12px rgba(56, 189, 248, 0.7), 0 4px 0 #0c4a6e; }
            50% { text-shadow: 0 0 28px rgba(125, 211, 252, 1), 0 4px 0 #0284c7; }
        }

        .hex-logo {
            animation: hexPulse 3s ease-in-out infinite;
        }

        .hex-title {
            animation: textGlow 2.5s ease-in-out infinite;
        }

        /* Toon Button Styling */
        .toon-btn {
            border: 3px solid #1e293b;
            box-shadow: 0 5px 0 #1e293b;
            transition: transform 0.1s ease, box-shadow 0.1s ease, filter 0.15s ease;
        }
        .toon-btn:hover {
            filter: brightness(1.08);
            transform: translateY(-2px);
            box-shadow: 0 7px 0 #1e293b;
        }
        .toon-btn:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #1e293b;
        }

        .toon-panel {
            border: 3px solid #1e293b;
            box-shadow: 0 8px 0 rgba(15, 23, 42, 0.85);
        }

        /* Voice Speaking Wave */
        @keyframes speakPulse {
            0%, 100% { transform: scale(1); opacity: 0.9; }
            50% { transform: scale(1.25); opacity: 1; }
        }
        .speaking-active {
            animation: speakPulse 0.4s ease-in-out infinite;
            color: #4ade80 !important;
            border-color: #22c55e !important;
        }

        /* Floating Name Tags */
        .nametag {
            position: absolute;
            pointer-events: none;
            transform: translate(-50%, -100%);
            white-space: nowrap;
            text-shadow: 1px 1px 0 #0f172a, -1px -1px 0 #0f172a, 1px -1px 0 #0f172a, -1px 1px 0 #0f172a;
            font-weight: 700;
            font-size: 13px;
            z-index: 10;
            transition: opacity 0.2s;
        }

        /* Custom Scrollbar for Cosmetics */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.2);
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb {
            background: #38bdf8;
            border-radius: 10px;
        }

        /* Touch controls */
        .touch-pad {
            background: rgba(255, 255, 255, 0.25);
            border: 2px solid rgba(255, 255, 255, 0.5);
            backdrop-filter: blur(4px);
        }
    </style>
</head>
<body class="bg-slate-900 text-white">

    <!-- WebGL Canvas Container -->
    <div id="game-container" class="fixed inset-0 w-full h-full"></div>

    <!-- Floating Name Tags & Speaking Indicators Container -->
    <div id="nametags-container" class="fixed inset-0 pointer-events-none overflow-hidden"></div>

    <!-- 1. ANIMATED INTRO SCREEN: HEXFORGE GAMES -->
    <div id="intro-screen" class="fixed inset-0 z-50 flex flex-col items-center justify-center bg-gradient-to-b from-slate-950 via-sky-950 to-slate-900 transition-opacity duration-1000">
        <canvas id="intro-particles" class="absolute inset-0 pointer-events-none"></canvas>
        
        <div class="relative z-10 flex flex-col items-center text-center px-4">
            <!-- Hexagon Forge SVG Logo -->
            <div class="hex-logo mb-6">
                <svg width="110" height="110" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <polygon points="50,4 93,27 93,73 50,96 7,73 7,27" fill="#0284c7" stroke="#e0f2fe" stroke-width="5" stroke-linejoin="round"/>
                    <polygon points="50,18 80,35 80,65 50,82 20,65 20,35" fill="#0ea5e9" stroke="#bae6fd" stroke-width="2" stroke-linejoin="round"/>
                    <path d="M50 30L64 40V60L50 70L36 60V40L50 30Z" fill="#f0f9ff"/>
                    <circle cx="50" cy="50" r="8" fill="#0284c7"/>
                </svg>
            </div>
            
            <h1 class="hex-title text-5xl sm:text-7xl font-bold tracking-wider text-sky-300 uppercase">
                Hexforge
            </h1>
            <p class="mt-1 text-2xl sm:text-3xl font-semibold tracking-[0.35em] text-white uppercase opacity-90">
                Games
            </p>
            <div class="mt-8 w-48 h-2 bg-slate-800 rounded-full overflow-hidden border border-sky-400/50">
                <div id="intro-progress" class="h-full bg-gradient-to-r from-sky-400 to-cyan-200 w-0 transition-all duration-300"></div>
            </div>
            <p class="mt-3 text-sky-200/80 text-sm tracking-widest uppercase animate-pulse">Forging Winter Sandbox...</p>
        </div>

        <button id="skip-intro-btn" class="absolute bottom-8 right-8 text-xs uppercase tracking-widest text-sky-300/70 hover:text-white transition px-3 py-1 rounded-full border border-sky-400/30">
            Skip Intro
        </button>
    </div>

    <!-- 2. MAIN MENU OVERLAY (Live 3D Scene Behind) -->
    <div id="main-menu" class="fixed inset-0 z-30 pointer-events-none hidden flex-col justify-between p-4 sm:p-8">
        <!-- Top Header -->
        <div class="flex flex-wrap items-start justify-between gap-4">
            <div class="pointer-events-auto">
                <div class="inline-flex items-center gap-2 bg-slate-900/75 backdrop-blur-md px-4 py-1.5 rounded-full border-2 border-sky-400 mb-2">
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
                    <span class="text-xs font-bold tracking-wider text-sky-200 uppercase">Hexforge Games • Multiplayer Live</span>
                </div>
                <h1 class="text-4xl sm:text-6xl font-bold text-white drop-shadow-[0_5px_0_#0f172a] leading-tight">
                    TURTLE <span class="text-red-400">WINTER</span><br/>
                    <span class="text-sky-300">SANDBOX</span>
                </h1>
            </div>

            <!-- Live Player Count Badge -->
            <div class="pointer-events-auto toon-panel bg-slate-900/85 backdrop-blur-md rounded-2xl px-4 py-2.5 flex items-center gap-3">
                <div class="w-3 h-3 rounded-full bg-emerald-400 shadow-[0_0_8px_#4ade80]"></div>
                <div>
                    <div class="text-xs text-slate-300 font-semibold uppercase tracking-wide">Online Turtles</div>
                    <div id="online-count" class="text-lg font-bold text-white leading-none">6 / 16</div>
                </div>
            </div>
        </div>

        <!-- Bottom Action Buttons -->
        <div class="flex flex-col sm:flex-row items-center sm:items-end justify-between gap-4">
            <div class="pointer-events-auto flex flex-col gap-3 w-full sm:w-auto">
                <!-- Room Code Multiplayer Panel -->
                <div class="toon-panel bg-slate-900/90 backdrop-blur-md rounded-2xl p-3 flex flex-col sm:flex-row items-stretch sm:items-center gap-2">
                    <button id="host-room-btn" class="toon-btn bg-gradient-to-b from-emerald-400 to-emerald-600 text-slate-950 font-bold text-base px-5 py-2.5 rounded-xl cursor-pointer whitespace-nowrap">
                        🎮 HOST GAME
                    </button>
                    <div class="flex items-center gap-2">
                        <input id="join-code-input" type="text" maxlength="5" placeholder="CODE" class="bg-slate-950 text-amber-300 font-bold text-center tracking-widest uppercase px-3 py-2 rounded-xl border-2 border-slate-600 w-24 focus:outline-none focus:border-sky-400">
                        <button id="join-room-btn" class="toon-btn bg-gradient-to-b from-amber-400 to-amber-600 text-slate-950 font-bold text-base px-5 py-2.5 rounded-xl cursor-pointer whitespace-nowrap">
                            JOIN
                        </button>
                    </div>
                </div>

                <!-- Secondary Menu Actions -->
                <div class="flex flex-row gap-3">
                    <button id="play-btn" class="toon-btn bg-gradient-to-b from-sky-400 to-sky-600 text-slate-950 font-bold text-base px-6 py-3 rounded-2xl flex items-center justify-center gap-2 cursor-pointer flex-1 sm:flex-none">
                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
                        SOLO
                    </button>
                    <button id="open-cosmetics-btn" class="toon-btn bg-gradient-to-b from-red-400 to-red-600 text-white font-bold text-base px-6 py-3 rounded-2xl flex items-center justify-center gap-2 cursor-pointer flex-1 sm:flex-none">
                        <span>🎅</span> COSMETICS
                    </button>
                    <button id="open-settings-btn" class="toon-btn bg-slate-800 text-sky-200 font-bold text-base px-5 py-3 rounded-2xl flex items-center justify-center gap-2 cursor-pointer">
                        <span>⚙️</span>
                    </button>
                </div>
            </div>

            <!-- Menu Hint -->
            <div class="hidden md:block bg-slate-900/70 backdrop-blur-sm border-2 border-slate-700 rounded-xl px-4 py-2 text-xs text-sky-200">
                Host or Join with a 5-letter Room Code • Drag to orbit your standing turtle!
            </div>
        </div>
    </div>

    <!-- 3. COSMETICS WARDROBE DRAWER -->
    <div id="cosmetics-panel" class="fixed top-4 right-4 bottom-4 w-80 max-w-[92vw] z-40 toon-panel bg-slate-900/95 backdrop-blur-md rounded-3xl p-5 hidden flex-col">
        <div class="flex items-center justify-between border-b-2 border-slate-700 pb-3 mb-4">
            <h2 class="text-2xl font-bold text-amber-300 flex items-center gap-2">
                <span>🎄</span> Wardrobe
            </h2>
            <button id="close-cosmetics-btn" class="w-9 h-9 rounded-xl bg-slate-800 hover:bg-red-500 text-white font-bold flex items-center justify-center border-2 border-slate-600 transition cursor-pointer">✕</button>
        </div>

        <div class="flex-1 overflow-y-auto space-y-5 pr-1">
            <!-- Hats -->
            <div>
                <h3 class="text-xs uppercase tracking-wider text-sky-300 font-bold mb-2">Headgear</h3>
                <div class="grid grid-cols-2 gap-2">
                    <button data-hat="santa" class="cosmetic-hat-btn toon-btn bg-red-600/90 text-white text-sm py-2.5 px-2 rounded-xl cursor-pointer">🎅 Santa Hat</button>
                    <button data-hat="antlers" class="cosmetic-hat-btn toon-btn bg-amber-700/90 text-white text-sm py-2.5 px-2 rounded-xl cursor-pointer">🦌 Antlers</button>
                    <button data-hat="elf" class="cosmetic-hat-btn toon-btn bg-emerald-600/90 text-white text-sm py-2.5 px-2 rounded-xl cursor-pointer">🧝 Elf Hat</button>
                    <button data-hat="none" class="cosmetic-hat-btn toon-btn bg-slate-700 text-slate-200 text-sm py-2.5 px-2 rounded-xl cursor-pointer">None</button>
                </div>
            </div>

            <!-- Neck / Scarf -->
            <div>
                <h3 class="text-xs uppercase tracking-wider text-sky-300 font-bold mb-2">Neckwear</h3>
                <div class="grid grid-cols-2 gap-2">
                    <button data-neck="scarf-red" class="cosmetic-neck-btn toon-btn bg-red-500 text-white text-sm py-2.5 px-2 rounded-xl cursor-pointer">🧣 Festive Scarf</button>
                    <button data-neck="bell" class="cosmetic-neck-btn toon-btn bg-amber-400 text-slate-900 text-sm py-2.5 px-2 rounded-xl cursor-pointer">🔔 Jingle Collar</button>
                    <button data-neck="scarf-green" class="cosmetic-neck-btn toon-btn bg-emerald-500 text-slate-900 text-sm py-2.5 px-2 rounded-xl cursor-pointer">🧣 Mint Scarf</button>
                    <button data-neck="none" class="cosmetic-neck-btn toon-btn bg-slate-700 text-slate-200 text-sm py-2.5 px-2 rounded-xl cursor-pointer">None</button>
                </div>
            </div>

            <!-- Handheld / Back Accessory -->
            <div>
                <h3 class="text-xs uppercase tracking-wider text-sky-300 font-bold mb-2">Back Accessory</h3>
                <div class="grid grid-cols-2 gap-2">
                    <button data-back="candycane" class="cosmetic-back-btn toon-btn bg-pink-500 text-white text-sm py-2.5 px-2 rounded-xl cursor-pointer">🍬 Candy Cane</button>
                    <button data-back="gift" class="cosmetic-back-btn toon-btn bg-sky-500 text-white text-sm py-2.5 px-2 rounded-xl cursor-pointer">🎁 Mini Gift</button>
                    <button data-back="none" class="cosmetic-back-btn toon-btn bg-slate-700 text-slate-200 text-sm py-2.5 px-2 rounded-xl col-span-2 cursor-pointer">None</button>
                </div>
            </div>

            <!-- Shell Color -->
            <div>
                <h3 class="text-xs uppercase tracking-wider text-sky-300 font-bold mb-2">Shell Paint & Toggle</h3>
                <div class="flex items-center justify-between bg-slate-800/90 p-2.5 rounded-xl border-2 border-slate-700 mb-2.5">
                    <span class="text-xs font-bold text-white">Wearable Shell</span>
                    <button id="wardrobe-shell-toggle" class="toon-btn bg-emerald-500 text-slate-950 text-xs font-bold px-3 py-1 rounded-lg cursor-pointer">Shell: ON</button>
                </div>
                <div class="flex flex-wrap gap-2.5">
                    <button data-color="#16a34a" class="shell-color-btn w-10 h-10 rounded-full border-3 border-white shadow-md cursor-pointer" style="background:#16a34a" title="Classic Green"></button>
                    <button data-color="#dc2626" class="shell-color-btn w-10 h-10 rounded-full border-3 border-slate-700 shadow-md cursor-pointer" style="background:#dc2626" title="Santa Red"></button>
                    <button data-color="#0284c7" class="shell-color-btn w-10 h-10 rounded-full border-3 border-slate-700 shadow-md cursor-pointer" style="background:#0284c7" title="Frost Blue"></button>
                    <button data-color="#eab308" class="shell-color-btn w-10 h-10 rounded-full border-3 border-slate-700 shadow-md cursor-pointer" style="background:#eab308" title="Gold Star"></button>
                    <button data-color="#9333ea" class="shell-color-btn w-10 h-10 rounded-full border-3 border-slate-700 shadow-md cursor-pointer" style="background:#9333ea" title="Plum"></button>
                    <button data-color="#ec4899" class="shell-color-btn w-10 h-10 rounded-full border-3 border-slate-700 shadow-md cursor-pointer" style="background:#ec4899" title="Candy Pink"></button>
                </div>
            </div>

            <!-- Character Species Selector: Turtle, Penguin, Dog, Cat -->
            <div>
                <h3 class="text-xs uppercase tracking-wider text-sky-300 font-bold mb-2">Character Species</h3>
                <div class="grid grid-cols-2 gap-2">
                    <button data-species="turtle" class="species-btn toon-btn bg-emerald-600 text-white text-sm py-2 px-2 rounded-xl cursor-pointer">🐢 Turtle</button>
                    <button data-species="penguin" class="species-btn toon-btn bg-sky-600 text-white text-sm py-2 px-2 rounded-xl cursor-pointer">🐧 Penguin</button>
                    <button data-species="dog" class="species-btn toon-btn bg-amber-600 text-white text-sm py-2 px-2 rounded-xl cursor-pointer">🐶 Dog</button>
                    <button data-species="cat" class="species-btn toon-btn bg-pink-600 text-white text-sm py-2 px-2 rounded-xl cursor-pointer">🐱 Cat</button>
                </div>
            </div>

            <!-- Quick Voice Test in Wardrobe -->
            <div class="bg-slate-800/80 rounded-2xl p-3 border-2 border-slate-700">
                <div class="text-xs font-bold text-emerald-300 uppercase mb-1.5">Test Turtle Mouth Sync</div>
                <button id="wardrobe-test-voice-btn" class="toon-btn w-full bg-indigo-500 hover:bg-indigo-400 text-white text-sm font-bold py-2 rounded-xl cursor-pointer">
                    🗣️ Hold / Click to Test Voice
                </button>
            </div>
        </div>
    </div>

    <!-- 4. SETTINGS MODAL -->
    <div id="settings-panel" class="fixed inset-0 z-40 hidden items-center justify-center bg-slate-950/60 backdrop-blur-sm p-4">
        <div class="toon-panel bg-slate-900 rounded-3xl p-6 w-full max-w-md">
            <div class="flex items-center justify-between border-b-2 border-slate-700 pb-3 mb-4">
                <h2 class="text-2xl font-bold text-sky-300">⚙️ Settings</h2>
                <button id="close-settings-btn" class="w-9 h-9 rounded-xl bg-slate-800 hover:bg-red-500 text-white font-bold flex items-center justify-center border-2 border-slate-600 transition cursor-pointer">✕</button>
            </div>

            <div class="space-y-4">
                <div class="flex items-center justify-between bg-slate-800 p-3.5 rounded-2xl border-2 border-slate-700">
                    <div>
                        <div class="font-bold text-white">Player Name</div>
                        <div class="text-xs text-slate-400">Shown above your turtle</div>
                    </div>
                    <input id="player-name-input" type="text" value="ShellFrost" maxlength="14" class="bg-slate-950 text-sky-300 font-bold text-sm px-3 py-1.5 rounded-xl border-2 border-slate-600 w-32 focus:outline-none focus:border-sky-400">
                </div>

                <div class="flex items-center justify-between bg-slate-800 p-3.5 rounded-2xl border-2 border-slate-700">
                    <div>
                        <div class="font-bold text-white">Voice Chat Microphone</div>
                        <div class="text-xs text-slate-400">Moves turtle mouth as you speak</div>
                    </div>
                    <button id="settings-mic-toggle" class="toon-btn bg-slate-600 text-white text-xs font-bold px-4 py-2 rounded-xl cursor-pointer">Enable Mic</button>
                </div>

                <div class="flex items-center justify-between bg-slate-800 p-3.5 rounded-2xl border-2 border-slate-700">
                    <div>
                        <div class="font-bold text-white">Default Camera</div>
                        <div class="text-xs text-slate-400">Press V anytime in-game</div>
                    </div>
                    <button id="settings-cam-toggle" class="toon-btn bg-sky-500 text-slate-950 text-xs font-bold px-4 py-2 rounded-xl cursor-pointer">3rd Person</button>
                </div>

                <div class="flex items-center justify-between bg-slate-800 p-3.5 rounded-2xl border-2 border-slate-700">
                    <div>
                        <div class="font-bold text-white">Snowfall Density</div>
                        <div class="text-xs text-slate-400">Winter particles</div>
                    </div>
                    <input id="snow-toggle" type="checkbox" checked class="w-5 h-5 accent-sky-400 cursor-pointer">
                </div>
            </div>
        </div>
    </div>

    <!-- 5. IN-GAME HUD -->
    <div id="game-hud" class="fixed inset-0 z-20 pointer-events-none hidden">
        <!-- Crosshair (Visible in FPV) -->
        <div id="fpv-crosshair" class="hidden fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-3 h-3 rounded-full border-2 border-white bg-sky-400/50 shadow"></div>

        <!-- Top Left Controls & Status -->
        <div class="absolute top-4 left-4 flex flex-wrap items-center gap-2 pointer-events-auto">
            <button id="back-to-menu-btn" class="toon-btn bg-slate-900/85 text-white text-sm font-bold px-3.5 py-2 rounded-xl cursor-pointer">
                🏠 Menu
            </button>
            <div id="hud-room-badge" class="hidden items-center gap-2 bg-slate-900/90 border-2 border-amber-400 rounded-xl px-3 py-1.5 shadow-lg">
                <span class="text-xs text-slate-300 font-bold uppercase">Room</span>
                <span id="hud-room-code" class="text-sm font-bold text-amber-300 tracking-widest">-----</span>
                <button id="copy-room-btn" class="bg-amber-400 hover:bg-amber-300 text-slate-950 text-xs font-bold px-2 py-0.5 rounded-lg cursor-pointer transition">Copy</button>
            </div>
            <button id="hud-cosmetics-btn" class="toon-btn bg-red-500 text-white text-sm font-bold px-3.5 py-2 rounded-xl cursor-pointer">
                🎅 Wardrobe
            </button>
            <button id="hud-shell-btn" class="toon-btn bg-emerald-400 text-slate-950 text-sm font-bold px-3.5 py-2 rounded-xl cursor-pointer">
                🐚 Shell: ON
            </button>
            <button id="hud-cam-btn" class="toon-btn bg-sky-400 text-slate-950 text-sm font-bold px-3.5 py-2 rounded-xl cursor-pointer">
                🎥 3rd Person (V)
            </button>
        </div>

        <!-- Top Right Voice Status -->
        <div class="absolute top-4 right-4 flex items-center gap-2 pointer-events-auto">
            <button id="hud-test-voice-btn" class="toon-btn bg-indigo-500 text-white text-xs sm:text-sm font-bold px-3 py-2 rounded-xl cursor-pointer">
                🗣️ Talk (T)
            </button>
            <button id="hud-mic-btn" class="toon-btn bg-slate-800 text-slate-200 text-xs sm:text-sm font-bold px-3.5 py-2 rounded-xl flex items-center gap-2 cursor-pointer">
                <span id="mic-icon">🎙️</span>
                <span id="mic-label">Mic Off</span>
            </button>
        </div>

        <!-- Voice Volume Meter Bar -->
        <div id="voice-meter-wrap" class="absolute top-16 right-4 w-36 bg-slate-900/80 border-2 border-slate-700 rounded-full h-3 overflow-hidden hidden">
            <div id="voice-meter-bar" class="h-full bg-gradient-to-r from-emerald-400 to-lime-300 w-0 transition-all duration-75"></div>
        </div>

        <!-- Bottom Desktop Hint -->
        <div class="hidden md:flex absolute bottom-4 left-1/2 -translate-x-1/2 bg-slate-900/75 backdrop-blur-sm border-2 border-slate-700 rounded-2xl px-4 py-2 text-xs text-sky-100 gap-4">
            <span><kbd class="bg-slate-700 px-1.5 py-0.5 rounded font-bold">WASD</kbd> Move</span>
            <span><kbd class="bg-slate-700 px-1.5 py-0.5 rounded font-bold">SPACE</kbd> Jump</span>
            <span><kbd class="bg-slate-700 px-1.5 py-0.5 rounded font-bold">V</kbd> FPV / 3rd Person</span>
            <span><kbd class="bg-slate-700 px-1.5 py-0.5 rounded font-bold">T</kbd> Test Mouth Sync</span>
            <span><kbd class="bg-slate-700 px-1.5 py-0.5 rounded font-bold">Click & Drag</kbd> Look</span>
        </div>

        <!-- Mobile Touch Controls -->
        <div class="md:hidden absolute bottom-5 left-5 right-5 flex justify-between items-end pointer-events-none">
            <!-- D-Pad -->
            <div class="pointer-events-auto grid grid-cols-3 gap-1.5">
                <div></div>
                <button id="touch-up" class="touch-pad w-12 h-12 rounded-xl flex items-center justify-center text-xl font-bold active:bg-white/50">▲</button>
                <div></div>
                <button id="touch-left" class="touch-pad w-12 h-12 rounded-xl flex items-center justify-center text-xl font-bold active:bg-white/50">◀</button>
                <button id="touch-down" class="touch-pad w-12 h-12 rounded-xl flex items-center justify-center text-xl font-bold active:bg-white/50">▼</button>
                <button id="touch-right" class="touch-pad w-12 h-12 rounded-xl flex items-center justify-center text-xl font-bold active:bg-white/50">▶</button>
            </div>

            <!-- Jump Button -->
            <button id="touch-jump" class="pointer-events-auto toon-btn bg-emerald-400 text-slate-950 font-bold w-16 h-16 rounded-full text-sm flex items-center justify-center">
                JUMP
            </button>
        </div>

        <!-- Toast Message Box -->
        <div id="toast-msg" class="fixed bottom-20 left-1/2 -translate-x-1/2 bg-slate-900/90 border-2 border-sky-400 text-sky-200 px-4 py-2 rounded-xl text-sm font-bold opacity-0 transition-opacity duration-300 pointer-events-none">
            Camera switched!
        </div>
    </div>

    <script>
        // ============================================================
        // 1. INTRO PARTICLE CANVAS & TRANSITION LOGIC
        // ============================================================
        (function initIntroParticles() {
            const pCanvas = document.getElementById('intro-particles');
            const ctx = pCanvas.getContext('2d');
            let particles = [];

            function resizeIntro() {
                pCanvas.width = window.innerWidth;
                pCanvas.height = window.innerHeight;
            }
            window.addEventListener('resize', resizeIntro);
            resizeIntro();

            for (let i = 0; i < 90; i++) {
                particles.push({
                    x: Math.random() * pCanvas.width,
                    y: Math.random() * pCanvas.height,
                    r: Math.random() * 3.5 + 1,
                    vy: Math.random() * 1.4 + 0.4,
                    vx: (Math.random() - 0.5) * 0.8,
                    color: Math.random() > 0.3 ? 'rgba(224,242,254,0.85)' : 'rgba(56,189,248,0.9)'
                });
            }

            let running = true;
            function draw() {
                if (!running) return;
                ctx.clearRect(0, 0, pCanvas.width, pCanvas.height);
                for (let p of particles) {
                    p.x += p.vx;
                    p.y += p.vy;
                    if (p.y > pCanvas.height) { p.y = -5; p.x = Math.random() * pCanvas.width; }
                    if (p.x > pCanvas.width) p.x = 0;
                    if (p.x < 0) p.x = pCanvas.width;
                    ctx.beginPath();
                    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
                    ctx.fillStyle = p.color;
                    ctx.fill();
                }
                requestAnimationFrame(draw);
            }
            draw();

            const bar = document.getElementById('intro-progress');
            let pct = 0;
            const progInterval = setInterval(() => {
                pct += 8 + Math.random() * 12;
                if (pct >= 100) {
                    pct = 100;
                    bar.style.width = '100%';
                    clearInterval(progInterval);
                    setTimeout(finishIntro, 450);
                } else {
                    bar.style.width = pct + '%';
                }
            }, 180);

            function finishIntro() {
                const intro = document.getElementById('intro-screen');
                if (intro.classList.contains('hidden')) return;
                intro.style.opacity = '0';
                setTimeout(() => {
                    intro.classList.add('hidden');
                    running = false;
                    document.getElementById('main-menu').classList.remove('hidden');
                    document.getElementById('main-menu').classList.add('flex');
                }, 800);
            }

            document.getElementById('skip-intro-btn').addEventListener('click', () => {
                clearInterval(progInterval);
                finishIntro();
            });
        })();

        // ============================================================
        // 2. THREE.JS SCENE, TOON MATERIALS & WINTER SANDBOX WORLD
        // ============================================================
        let scene, camera, renderer;
        let playerTurtle, playerState;
        let remotePlayers = {}; // keyed by uid
        let activeRoomCode = null;
        let multiplayerAPI = null;
        let currentUserId = 'local_' + Math.random().toString(36).slice(2, 9);
        let syncInterval = null;
        let unsubscribeRoom = null;
        let snowSystem, snowEnabled = true;
        let platforms = [];
        let gameMode = 'menu'; // 'menu' | 'playing'
        let cameraMode = 'third'; // 'third' | 'fpv'

        // Input state
        const keys = {};
        let yaw = 0;
        let pitch = 0.25;
        let isDragging = false;
        let prevMouse = { x: 0, y: 0 };

        // Menu Orbit angle
        let menuOrbitAngle = 0.6;

        // Voice / Lip Sync State
        let micEnabled = false;
        let audioCtx = null;
        let analyser = null;
        let micStream = null;
        let dataArray = null;
        let currentVoiceVolume = 0;
        let simulatedTalkTimer = 0;
        let isHoldingTestTalk = false;

        // Toon Gradient Texture Helper (Cel-shading)
        function createToonGradient() {
            const canvas = document.createElement('canvas');
            canvas.width = 4;
            canvas.height = 1;
            const ctx = canvas.getContext('2d');
            const colors = ['#64748b', '#94a3b8', '#cbd5e1', '#f8fafc'];
            colors.forEach((c, i) => {
                ctx.fillStyle = c;
                ctx.fillRect(i, 0, 1, 1);
            });
            const tex = new THREE.CanvasTexture(canvas);
            tex.minFilter = THREE.NearestFilter;
            tex.magFilter = THREE.NearestFilter;
            return tex;
        }
        const sharedToonGradient = createToonGradient();

        function toonMat(hexColor, extra = {}) {
            return new THREE.MeshToonMaterial({
                color: new THREE.Color(hexColor),
                gradientMap: sharedToonGradient,
                ...extra
            });
        }

        function addOutline(mesh, scale = 1.06, color = 0x1e293b) {
            const outMat = new THREE.MeshBasicMaterial({ color, side: THREE.BackSide });
            const outline = new THREE.Mesh(mesh.geometry, outMat);
            outline.scale.setScalar(scale);
            mesh.add(outline);
            return outline;
        }

        // Helper: Build a charming STANDING Bipedal Toon Character (Turtle, Penguin, Dog, or Cat)
        function createToonTurtle(options = {}) {
            const group = new THREE.Group();
            const species = options.species || 'turtle';
            const speciesPalette = {
                turtle: { skin: '#4ade80', shell: '#16a34a', belly: '#fde047' },
                penguin: { skin: '#1e293b', shell: '#38bdf8', belly: '#f8fafc' },
                dog: { skin: '#d97706', shell: '#b45309', belly: '#fef3c7' },
                cat: { skin: '#fb923c', shell: '#ea580c', belly: '#fff7ed' }
            };
            const pal = speciesPalette[species] || speciesPalette.turtle;
            const shellColor = options.shellColor || pal.shell;
            const skinColor = options.skinColor || pal.skin;
            const skinMat = toonMat(skinColor);
            const shellMat = toonMat(shellColor);

            // Body / Torso (Upright)
            const bodyPivot = new THREE.Group();
            bodyPivot.position.y = 0.85;
            group.add(bodyPivot);

            const torsoGeo = new THREE.CylinderGeometry(0.68, 0.78, 1.35, 14);
            const torso = new THREE.Mesh(torsoGeo, skinMat);
            torso.position.y = 0.65;
            torso.castShadow = true;
            addOutline(torso, 1.07);
            bodyPivot.add(torso);

            // Front Belly Plate
            const bellyGeo = new THREE.BoxGeometry(0.95, 1.15, 0.35);
            const belly = new THREE.Mesh(bellyGeo, toonMat(pal.belly));
            belly.position.set(0, 0.64, 0.56);
            addOutline(belly, 1.06);
            bodyPivot.add(belly);

            // Removable Shell worn on the BACK
            const shellGroup = new THREE.Group();
            shellGroup.position.set(0, 0.68, -0.35);
            bodyPivot.add(shellGroup);

            const shellGeo = new THREE.SphereGeometry(0.95, 16, 12, 0, Math.PI * 2, 0, Math.PI * 0.58);
            const shell = new THREE.Mesh(shellGeo, shellMat);
            shell.rotation.x = -Math.PI / 2;
            shell.scale.set(0.95, 0.75, 1.1);
            shell.castShadow = true;
            addOutline(shell, 1.06);
            shellGroup.add(shell);

            // Shell Rim around the back shell
            const rimGeo = new THREE.TorusGeometry(0.88, 0.14, 8, 20);
            const rim = new THREE.Mesh(rimGeo, toonMat('#fef08a'));
            rim.scale.set(0.95, 1.1, 1.0);
            rim.position.z = 0.03;
            addOutline(rim, 1.08);
            shellGroup.add(rim);

            // Head Group (Upright on top of torso)
            const headGroup = new THREE.Group();
            headGroup.position.set(0, 1.78, 0.08);
            bodyPivot.add(headGroup);

            // Upper Head
            const headGeo = new THREE.SphereGeometry(0.56, 16, 14);
            const head = new THREE.Mesh(headGeo, skinMat);
            head.scale.set(1, 0.94, 1.08);
            head.castShadow = true;
            addOutline(head, 1.08);
            headGroup.add(head);

            // Species-specific ears / beak / snout details
            if (species === 'dog' || species === 'cat') {
                [-1, 1].forEach(side => {
                    const ear = new THREE.Mesh(
                        species === 'cat' ? new THREE.ConeGeometry(0.22, 0.46, 8) : new THREE.BoxGeometry(0.24, 0.46, 0.16),
                        toonMat(species === 'cat' ? '#ea580c' : '#92400e')
                    );
                    ear.position.set(side * 0.36, 0.56, 0.04);
                    ear.rotation.z = side * (species === 'cat' ? -0.25 : 0.35);
                    addOutline(ear, 1.09);
                    headGroup.add(ear);
                });
                const nose = new THREE.Mesh(new THREE.SphereGeometry(0.11, 10, 10), toonMat('#1e293b'));
                nose.position.set(0, 0.05, 0.62);
                headGroup.add(nose);
            } else if (species === 'penguin') {
                const beakTop = new THREE.Mesh(new THREE.ConeGeometry(0.18, 0.42, 8), toonMat('#f59e0b'));
                beakTop.rotation.x = Math.PI / 2;
                beakTop.position.set(0, 0.04, 0.66);
                addOutline(beakTop, 1.1);
                headGroup.add(beakTop);
            }

            // Clearly Visible Dark Mouth Cavity & Articulated Lower Jaw (Opens for Voice Chat!)
            const mouthCavity = new THREE.Mesh(
                new THREE.BoxGeometry(0.52, 0.28, 0.36),
                new THREE.MeshBasicMaterial({ color: 0x2a0408 })
            );
            mouthCavity.position.set(0, -0.14, 0.42);
            headGroup.add(mouthCavity);

            const jawPivot = new THREE.Group();
            jawPivot.position.set(0, -0.16, 0.12);
            headGroup.add(jawPivot);

            const jawGeo = new THREE.SphereGeometry(0.46, 14, 10, 0, Math.PI * 2, Math.PI * 0.45, Math.PI * 0.55);
            const jaw = new THREE.Mesh(jawGeo, skinMat);
            jaw.scale.set(0.98, 0.78, 1.12);
            addOutline(jaw, 1.09);
            jawPivot.add(jaw);

            // Bright Pink Tongue inside mouth so lip-sync is super clear
            const tongueGeo = new THREE.SphereGeometry(0.25, 10, 8);
            const tongue = new THREE.Mesh(tongueGeo, toonMat('#fb7185'));
            tongue.position.set(0, -0.04, 0.32);
            tongue.scale.set(1.0, 0.45, 1.15);
            jawPivot.add(tongue);

            // Expressive Eyes (Blinkable)
            const eyeWhiteGeo = new THREE.SphereGeometry(0.16, 10, 10);
            const eyeWhiteMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
            const pupilGeo = new THREE.SphereGeometry(0.09, 8, 8);
            const pupilMat = new THREE.MeshBasicMaterial({ color: 0x0f172a });

            const leftEye = new THREE.Group();
            leftEye.position.set(0.26, 0.16, 0.46);
            const lp = new THREE.Mesh(pupilGeo, pupilMat); lp.position.set(0.02, 0.01, 0.11);
            leftEye.add(new THREE.Mesh(eyeWhiteGeo, eyeWhiteMat), lp);

            const rightEye = new THREE.Group();
            rightEye.position.set(-0.26, 0.16, 0.46);
            const rp = new THREE.Mesh(pupilGeo, pupilMat); rp.position.set(-0.02, 0.01, 0.11);
            rightEye.add(new THREE.Mesh(eyeWhiteGeo, eyeWhiteMat), rp);
            headGroup.add(leftEye, rightEye);

            // Blush cheeks
            const blushGeo = new THREE.CircleGeometry(0.11, 10);
            const blushMat = new THREE.MeshBasicMaterial({ color: 0xfb7185, transparent: true, opacity: 0.65 });
            const lb = new THREE.Mesh(blushGeo, blushMat); lb.position.set(0.38, -0.04, 0.4); lb.rotation.y = 0.7;
            const rb = new THREE.Mesh(blushGeo, blushMat); rb.position.set(-0.38, -0.04, 0.4); rb.rotation.y = -0.7;
            headGroup.add(lb, rb);

            // 2 Standing Legs (indices 0, 1)
            const legs = [];
            [-0.36, 0.36].forEach(lx => {
                const legPivot = new THREE.Group();
                legPivot.position.set(lx, 0.85, 0);
                const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.22, 0.24, 0.65, 10), skinMat);
                leg.position.y = -0.32;
                leg.castShadow = true;
                addOutline(leg, 1.09);
                const foot = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.22, 0.56), skinMat);
                foot.position.set(0, -0.72, 0.12);
                foot.castShadow = true;
                addOutline(foot, 1.08);
                legPivot.add(leg, foot);
                group.add(legPivot);
                legs.push(legPivot);
            });

            // 2 Side Arms / Flippers (indices 2, 3)
            [-0.86, 0.86].forEach(ax => {
                const armPivot = new THREE.Group();
                armPivot.position.set(ax, 1.12, 0.05);
                const arm = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.15, 0.78, 10), skinMat);
                arm.position.y = -0.32;
                arm.rotation.z = ax < 0 ? 0.28 : -0.28;
                arm.castShadow = true;
                addOutline(arm, 1.09);
                armPivot.add(arm);
                bodyPivot.add(armPivot);
                legs.push(armPivot);
            });

            // Cute Tail
            const tail = new THREE.Mesh(new THREE.ConeGeometry(0.16, 0.4, 8), skinMat);
            tail.rotation.x = -Math.PI / 2.2;
            tail.position.set(0, 0.85, -0.82);
            addOutline(tail, 1.1);
            group.add(tail);

            // Cosmetics Containers positioned for standing turtle
            const hatSlot = new THREE.Group();
            hatSlot.position.set(0, 0.46, -0.02);
            headGroup.add(hatSlot);

            const neckSlot = new THREE.Group();
            neckSlot.position.set(0, 1.32, 0.08);
            bodyPivot.add(neckSlot);

            const backSlot = new THREE.Group();
            backSlot.position.set(0, 0.78, -0.85);
            bodyPivot.add(backSlot);

            const turtleObj = {
                group,
                species,
                bodyPivot,
                headGroup,
                jawPivot,
                mouthCavity,
                shellGroup,
                shellMat,
                legs, // [leftLeg, rightLeg, leftArm, rightArm]
                eyes: [leftEye, rightEye],
                hatSlot,
                neckSlot,
                backSlot,
                blinkTimer: Math.random() * 4 + 2,
                walkPhase: 0,
                mouthOpen: 0,
                hasShell: options.hasShell !== undefined ? options.hasShell : true,
                cosmetics: { hat: 'santa', neck: 'scarf-red', back: 'candycane', color: shellColor, hasShell: options.hasShell !== undefined ? options.hasShell : true, species }
            };

            applyCosmetics(turtleObj, {
                hat: options.hat ?? 'santa',
                neck: options.neck ?? 'scarf-red',
                back: options.back ?? 'candycane',
                color: shellColor,
                hasShell: turtleObj.hasShell
            });

            return turtleObj;
        }

        function setPlayerSpecies(species) {
            if (!playerTurtle || !playerState) return;
            const prevPos = playerTurtle.group.position.clone();
            const prevRotY = playerTurtle.group.rotation.y;
            const prevCosmetics = { ...playerTurtle.cosmetics, species };
            scene.remove(playerTurtle.group);
            playerTurtle = createToonTurtle({
                species,
                shellColor: prevCosmetics.color,
                hat: prevCosmetics.hat,
                neck: prevCosmetics.neck,
                back: prevCosmetics.back,
                hasShell: prevCosmetics.hasShell
            });
            playerTurtle.group.position.copy(prevPos);
            playerTurtle.group.rotation.y = prevRotY;
            scene.add(playerTurtle.group);
            syncShellButtonsUI(prevCosmetics.hasShell);
            showToast(`Switched character to ${species.toUpperCase()}!`);
        }

        function togglePlayerShell() {
            if (!playerTurtle) return;
            const nextState = !playerTurtle.cosmetics.hasShell;
            applyCosmetics(playerTurtle, { hasShell: nextState });
            syncShellButtonsUI(nextState);
            showToast(nextState ? '🐚 Shell equipped!' : '✨ Shell removed!');
        }

        function syncShellButtonsUI(isOn) {
            const hudBtn = document.getElementById('hud-shell-btn');
            const wardBtn = document.getElementById('wardrobe-shell-toggle');
            if (hudBtn) hudBtn.textContent = isOn ? '🐚 Shell: ON' : '🐚 Shell: OFF';
            if (wardBtn) wardBtn.textContent = isOn ? 'Shell: ON' : 'Shell: OFF';
        }
        // Remove old bots spawner — replaced by Room Code Multiplayer
        function updateOnlineCountUI() {
            const count = 1 + Object.keys(remotePlayers).length;
            const el = document.getElementById('online-count');
            if (el) el.textContent = `${count} / 16`;
        }

        function generateRoomCode() {
            const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
            let code = '';
            for (let i = 0; i < 5; i++) code += chars[Math.floor(Math.random() * chars.length)];
            return code;
        }

        async function enterRoom(code, isHost = false) {
            activeRoomCode = code.toUpperCase().trim().slice(0, 5);
            gameMode = 'playing';
            document.getElementById('main-menu').classList.add('hidden');
            document.getElementById('main-menu').classList.remove('flex');
            document.getElementById('cosmetics-panel').classList.add('hidden');
            document.getElementById('game-hud').classList.remove('hidden');

            const badge = document.getElementById('hud-room-badge');
            badge.classList.remove('hidden');
            badge.classList.add('flex');
            document.getElementById('hud-room-code').textContent = activeRoomCode;
            showToast(isHost ? `Hosting Room ${activeRoomCode}! Share it with friends.` : `Joined Room ${activeRoomCode}!`);

            if (multiplayerAPI && multiplayerAPI.ready) {
                await multiplayerAPI.joinRoom(activeRoomCode);
            } else {
                showToast(`Room ${activeRoomCode} active (same-browser tab sync)`);
            }
            updateOnlineCountUI();
        }

        function leaveRoomToMenu() {
            if (multiplayerAPI && multiplayerAPI.ready) multiplayerAPI.leaveRoom();
            Object.values(remotePlayers).forEach(rp => {
                scene.remove(rp.turtle.group);
                rp.tagEl.remove();
            });
            remotePlayers = {};
            activeRoomCode = null;
            document.getElementById('hud-room-badge').classList.add('hidden');
            document.getElementById('hud-room-badge').classList.remove('flex');
            updateOnlineCountUI();
        }

        // Helper: Apply Christmas Cosmetics & Shell Paint to a Standing Turtle
        function applyCosmetics(t, cfg = {}) {
            if (!t) return;

            if (cfg.hasShell !== undefined) {
                t.cosmetics.hasShell = !!cfg.hasShell;
                if (t.shellGroup) t.shellGroup.visible = !!cfg.hasShell;
            }

            if (cfg.color !== undefined) {
                t.cosmetics.color = cfg.color;
                t.shellMat.color.set(cfg.color);
            }

            if (cfg.hat !== undefined) {
                t.cosmetics.hat = cfg.hat;
                while (t.hatSlot.children.length) t.hatSlot.remove(t.hatSlot.children[0]);

                if (cfg.hat === 'santa') {
                    const brim = new THREE.Mesh(new THREE.TorusGeometry(0.45, 0.14, 8, 16), toonMat('#ffffff'));
                    brim.rotation.x = Math.PI / 2;
                    addOutline(brim, 1.08);
                    const cone = new THREE.Mesh(new THREE.ConeGeometry(0.44, 0.95, 14), toonMat('#dc2626'));
                    cone.position.set(0, 0.44, -0.12);
                    cone.rotation.x = -0.35;
                    addOutline(cone, 1.07);
                    const pom = new THREE.Mesh(new THREE.SphereGeometry(0.16, 10, 10), toonMat('#ffffff'));
                    pom.position.set(0, 0.84, -0.45);
                    addOutline(pom, 1.1);
                    t.hatSlot.add(brim, cone, pom);
                } else if (cfg.hat === 'antlers') {
                    const antlerMat = toonMat('#92400e');
                    [-1, 1].forEach(side => {
                        const main = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.08, 0.72, 8), antlerMat);
                        main.position.set(side * 0.32, 0.32, 0);
                        main.rotation.z = side * -0.45;
                        addOutline(main, 1.15);
                        const branch = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.06, 0.38, 8), antlerMat);
                        branch.position.set(side * 0.46, 0.48, 0.06);
                        branch.rotation.z = side * 0.45;
                        addOutline(branch, 1.15);
                        t.hatSlot.add(main, branch);
                    });
                } else if (cfg.hat === 'elf') {
                    const brim = new THREE.Mesh(new THREE.TorusGeometry(0.44, 0.11, 8, 16), toonMat('#dc2626'));
                    brim.rotation.x = Math.PI / 2;
                    const cone = new THREE.Mesh(new THREE.ConeGeometry(0.4, 0.9, 12), toonMat('#16a34a'));
                    cone.position.set(0, 0.42, -0.05);
                    cone.rotation.x = -0.2;
                    addOutline(cone, 1.08);
                    const bell = new THREE.Mesh(new THREE.SphereGeometry(0.12, 8, 8), toonMat('#facc15'));
                    bell.position.set(0, 0.86, -0.24);
                    addOutline(bell, 1.12);
                    t.hatSlot.add(brim, cone, bell);
                }
            }

            if (cfg.neck !== undefined) {
                t.cosmetics.neck = cfg.neck;
                while (t.neckSlot.children.length) t.neckSlot.remove(t.neckSlot.children[0]);

                if (cfg.neck === 'scarf-red' || cfg.neck === 'scarf-green') {
                    const c = cfg.neck === 'scarf-red' ? '#dc2626' : '#10b981';
                    const ring = new THREE.Mesh(new THREE.TorusGeometry(0.48, 0.14, 8, 16), toonMat(c));
                    ring.rotation.x = Math.PI / 2.2;
                    addOutline(ring, 1.08);
                    const tail = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.55, 0.08), toonMat('#fef08a'));
                    tail.position.set(0.35, -0.28, 0.28);
                    tail.rotation.z = 0.25;
                    addOutline(tail, 1.1);
                    t.neckSlot.add(ring, tail);
                } else if (cfg.neck === 'bell') {
                    const collar = new THREE.Mesh(new THREE.TorusGeometry(0.46, 0.09, 8, 16), toonMat('#dc2626'));
                    collar.rotation.x = Math.PI / 2.2;
                    const bell = new THREE.Mesh(new THREE.SphereGeometry(0.15, 10, 10), toonMat('#facc15'));
                    bell.position.set(0, -0.18, 0.45);
                    addOutline(bell, 1.12);
                    t.neckSlot.add(collar, bell);
                }
            }

            if (cfg.back !== undefined) {
                t.cosmetics.back = cfg.back;
                while (t.backSlot.children.length) t.backSlot.remove(t.backSlot.children[0]);

                if (cfg.back === 'candycane') {
                    const stick = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.1, 1.4, 10), toonMat('#ffffff'));
                    stick.rotation.z = 0.6;
                    addOutline(stick, 1.12);
                    const hook = new THREE.Mesh(new THREE.TorusGeometry(0.22, 0.1, 8, 12, Math.PI), toonMat('#ef4444'));
                    hook.position.set(-0.56, 0.6, 0);
                    hook.rotation.z = 0.6;
                    addOutline(hook, 1.12);
                    t.backSlot.add(stick, hook);
                } else if (cfg.back === 'gift') {
                    const box = new THREE.Mesh(new THREE.BoxGeometry(0.75, 0.65, 0.75), toonMat('#0ea5e9'));
                    addOutline(box, 1.08);
                    const rib1 = new THREE.Mesh(new THREE.BoxGeometry(0.78, 0.68, 0.18), toonMat('#facc15'));
                    const rib2 = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.68, 0.78), toonMat('#facc15'));
                    t.backSlot.add(box, rib1, rib2);
                }
            }
        }

        // Build Snowy Winter Island Sandbox
        function buildWinterWorld() {
            // Sky & Fog
            scene.background = new THREE.Color('#7dd3fc');
            scene.fog = new THREE.Fog('#bae6fd', 42, 115);

            // Lighting
            const hemi = new THREE.HemisphereLight(0xf0f9ff, 0x38bdf8, 0.9);
            scene.add(hemi);

            const sun = new THREE.DirectionalLight(0xffffff, 1.05);
            sun.position.set(28, 45, 22);
            sun.castShadow = true;
            sun.shadow.mapSize.set(2048, 2048);
            sun.shadow.camera.left = -45;
            sun.shadow.camera.right = 45;
            sun.shadow.camera.top = 45;
            sun.shadow.camera.bottom = -45;
            scene.add(sun);

            // Main Snowy Island
            const islandGeo = new THREE.CylinderGeometry(42, 46, 4, 36);
            const snowMat = toonMat('#f8fafc');
            const island = new THREE.Mesh(islandGeo, snowMat);
            island.position.y = -2;
            island.receiveShadow = true;
            scene.add(island);

            // Frozen Pond in the center-side
            const pondGeo = new THREE.CylinderGeometry(9.5, 9.5, 0.15, 28);
            const iceMat = toonMat('#7dd3fc', { transparent: true, opacity: 0.85 });
            const pond = new THREE.Mesh(pondGeo, iceMat);
            pond.position.set(12, 0.02, -8);
            pond.receiveShadow = true;
            scene.add(pond);

            // Interactive Sandbox Platforms / Gift Boxes to jump on
            const boxConfigs = [
                { x: -7, z: -7, w: 4, h: 1.8, d: 4, color: '#ef4444' },
                { x: -12, z: -11, w: 3.5, h: 3.4, d: 3.5, color: '#10b981' },
                { x: -6, z: -14, w: 4, h: 4.8, d: 4, color: '#f59e0b' },
                { x: 6, z: 12, w: 4.5, h: 1.6, d: 4.5, color: '#0ea5e9' },
                { x: 11, z: 15, w: 4, h: 3.0, d: 4, color: '#ec4899' }
            ];
            boxConfigs.forEach(b => {
                const mesh = new THREE.Mesh(new THREE.BoxGeometry(b.w, b.h, b.d), toonMat(b.color));
                mesh.position.set(b.x, b.h / 2, b.z);
                mesh.castShadow = true;
                mesh.receiveShadow = true;
                addOutline(mesh, 1.03);
                scene.add(mesh);

                // Snow cap on top
                const cap = new THREE.Mesh(new THREE.BoxGeometry(b.w + 0.15, 0.25, b.d + 0.15), snowMat);
                cap.position.set(b.x, b.h + 0.1, b.z);
                scene.add(cap);

                platforms.push({ minX: b.x - b.w/2, maxX: b.x + b.w/2, minZ: b.z - b.d/2, maxZ: b.z + b.d/2, topY: b.h + 0.22 });
            });

            // Pine Trees around the island
            function addPineTree(x, z, scale = 1) {
                const tree = new THREE.Group();
                const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.4, 0.55, 2.2, 8), toonMat('#78350f'));
                trunk.position.y = 1.1;
                trunk.castShadow = true;
                addOutline(trunk, 1.06);
                tree.add(trunk);

                [2.8, 4.4, 5.8].forEach((y, i) => {
                    const cone = new THREE.Mesh(new THREE.ConeGeometry(2.6 - i * 0.65, 2.8, 9), toonMat('#15803d'));
                    cone.position.y = y;
                    cone.castShadow = true;
                    addOutline(cone, 1.05);
                    tree.add(cone);

                    const snowTip = new THREE.Mesh(new THREE.ConeGeometry(1.1 - i * 0.2, 1.1, 9), snowMat);
                    snowTip.position.y = y + 0.9;
                    tree.add(snowTip);
                });

                tree.position.set(x, 0, z);
                tree.scale.setScalar(scale);
                scene.add(tree);
            }

            const treeSpots = [
                [-20, -6, 1.2], [-24, 8, 1.0], [-14, 18, 1.3], [0, -24, 1.15],
                [18, -22, 1.0], [26, -6, 1.35], [22, 12, 1.1], [-18, -20, 0.95], [10, -26, 1.2]
            ];
            treeSpots.forEach(s => addPineTree(s[0], s[1], s[2]));

            // Cute Snowmen
            function addSnowman(x, z, rotY = 0) {
                const sm = new THREE.Group();
                const b1 = new THREE.Mesh(new THREE.SphereGeometry(1.1, 14, 12), snowMat);
                b1.position.y = 0.95; addOutline(b1, 1.05);
                const b2 = new THREE.Mesh(new THREE.SphereGeometry(0.8, 14, 12), snowMat);
                b2.position.y = 2.35; addOutline(b2, 1.05);
                const b3 = new THREE.Mesh(new THREE.SphereGeometry(0.55, 14, 12), snowMat);
                b3.position.y = 3.45; addOutline(b3, 1.06);
                const nose = new THREE.Mesh(new THREE.ConeGeometry(0.12, 0.7, 8), toonMat('#f97316'));
                nose.rotation.x = Math.PI / 2;
                nose.position.set(0, 3.45, 0.7);
                const hat = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.42, 0.75, 10), toonMat('#1e293b'));
                hat.position.y = 4.2;
                sm.add(b1, b2, b3, nose, hat);
                sm.position.set(x, 0, z);
                sm.rotation.y = rotY;
                scene.add(sm);
            }
            addSnowman(-10, 6, 0.8);
            addSnowman(15, 3, -0.9);

            // Giant Candy Canes
            function addCandyCane(x, z, rotY = 0) {
                const cc = new THREE.Group();
                const stick = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.28, 4.5, 10), toonMat('#ffffff'));
                stick.position.y = 2.25;
                addOutline(stick, 1.08);
                const hook = new THREE.Mesh(new THREE.TorusGeometry(0.65, 0.28, 8, 14, Math.PI), toonMat('#dc2626'));
                hook.position.set(0.65, 4.5, 0);
                addOutline(hook, 1.08);
                cc.add(stick, hook);
                cc.position.set(x, 0, z);
                cc.rotation.y = rotY;
                scene.add(cc);
            }
            addCandyCane(-4, -3, 0.3);
            addCandyCane(4, -18, 2.2);

            // Falling Snow Particles
            const snowCount = 700;
            const snowGeo = new THREE.BufferGeometry();
            const snowPos = new Float32Array(snowCount * 3);
            for (let i = 0; i < snowCount; i++) {
                snowPos[i * 3] = (Math.random() - 0.5) * 90;
                snowPos[i * 3 + 1] = Math.random() * 40;
                snowPos[i * 3 + 2] = (Math.random() - 0.5) * 90;
            }
            snowGeo.setAttribute('position', new THREE.BufferAttribute(snowPos, 3));
            const snowPointsMat = new THREE.PointsMaterial({ color: 0xffffff, size: 0.4, transparent: true, opacity: 0.9 });
            snowSystem = new THREE.Points(snowGeo, snowPointsMat);
            scene.add(snowSystem);
        }

        // Create Simulated Multiplayer Bots
        function spawnBots() {
            const names = ['JingleShell', 'FrostySnap', 'HollyHop', 'CocoaTurtle', 'SnowDrift'];
            const hats = ['santa', 'antlers', 'elf', 'santa', 'antlers'];
            const necks = ['scarf-red', 'bell', 'scarf-green', 'scarf-red', 'bell'];
            const backs = ['candycane', 'gift', 'none', 'gift', 'candycane'];
            const colors = ['#dc2626', '#0284c7', '#eab308', '#9333ea', '#ec4899'];

            const container = document.getElementById('nametags-container');

            for (let i = 0; i < 5; i++) {
                const t = createToonTurtle({
                    shellColor: colors[i],
                    hat: hats[i],
                    neck: necks[i],
                    back: backs[i]
                });
                const angle = (i / 5) * Math.PI * 2;
                const dist = 10 + Math.random() * 12;
                t.group.position.set(Math.cos(angle) * dist, 0, Math.sin(angle) * dist);
                scene.add(t.group);

                const tag = document.createElement('div');
                tag.className = 'nametag text-white flex items-center gap-1';
                tag.innerHTML = `<span class="bot-mic hidden">🔊</span><span>${names[i]}</span>`;
                container.appendChild(tag);

                bots.push({
                    turtle: t,
                    name: names[i],
                    tagEl: tag,
                    micIcon: tag.querySelector('.bot-mic'),
                    target: new THREE.Vector3(Math.cos(angle) * dist, 0, Math.sin(angle) * dist),
                    waitTimer: Math.random() * 3,
                    speakTimer: Math.random() * 6 + 2,
                    isSpeaking: false
                });
            }
        }

        // ============================================================
        // 3. VOICE CHAT & MICROPHONE LIP-SYNC (WEB AUDIO API)
        // ============================================================
        async function toggleMicrophone() {
            const hudBtn = document.getElementById('hud-mic-btn');
            const hudLabel = document.getElementById('mic-label');
            const settingsBtn = document.getElementById('settings-mic-toggle');
            const meterWrap = document.getElementById('voice-meter-wrap');

            if (micEnabled) {
                micEnabled = false;
                if (micStream) micStream.getTracks().forEach(t => t.stop());
                hudBtn.classList.remove('speaking-active');
                hudLabel.textContent = 'Mic Off';
                settingsBtn.textContent = 'Enable Mic';
                meterWrap.classList.add('hidden');
                showToast('Microphone muted');
                return;
            }

            try {
                micStream = await navigator.mediaDevices.getUserMedia({ audio: true });
                audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                const source = audioCtx.createMediaStreamSource(micStream);
                analyser = audioCtx.createAnalyser();
                analyser.fftSize = 256;
                source.connect(analyser);
                dataArray = new Uint8Array(analyser.frequencyBinCount);

                micEnabled = true;
                hudLabel.textContent = 'Mic Live';
                settingsBtn.textContent = 'Mute Mic';
                meterWrap.classList.remove('hidden');
                showToast('🎙️ Voice Chat active! Speak to move your turtle mouth!');
            } catch (err) {
                showToast('No mic detected. Use "Talk (T)" button to test lip-sync!');
            }
        }

        function showToast(msg) {
            const el = document.getElementById('toast-msg');
            el.textContent = msg;
            el.style.opacity = '1';
            clearTimeout(el._timer);
            el._timer = setTimeout(() => { el.style.opacity = '0'; }, 2400);
        }

        // ============================================================
        // 4. INITIALIZE ENGINE & CONTROLS
        // ============================================================
        function init() {
            scene = new THREE.Scene();
            camera = new THREE.PerspectiveCamera(65, window.innerWidth / window.innerHeight, 0.1, 220);

            renderer = new THREE.WebGLRenderer({ antialias: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.shadowMap.enabled = true;
            renderer.shadowMap.type = THREE.PCFSoftShadowMap;
            document.getElementById('game-container').appendChild(renderer.domElement);

            buildWinterWorld();

            // Create Player Turtle
            playerTurtle = createToonTurtle({ shellColor: '#16a34a', hat: 'santa', neck: 'scarf-red', back: 'candycane' });
            scene.add(playerTurtle.group);
            playerState = {
                vel: new THREE.Vector3(),
                onGround: true,
                name: 'ShellFrost'
            };

            // Player Name Tag
            const pTag = document.createElement('div');
            pTag.id = 'player-nametag';
            pTag.className = 'nametag text-emerald-300 flex items-center gap-1';
            pTag.innerHTML = `<span id="player-mic-dot" class="hidden">🔊</span><span id="player-tag-text">ShellFrost</span>`;
            document.getElementById('nametags-container').appendChild(pTag);

            updateOnlineCountUI();
            bindEvents();
            animate();
        }

        function toggleCameraMode() {
            cameraMode = cameraMode === 'third' ? 'fpv' : 'third';
            const label = cameraMode === 'fpv' ? '👁️ FPV (V)' : '🎥 3rd Person (V)';
            document.getElementById('hud-cam-btn').textContent = label;
            document.getElementById('settings-cam-toggle').textContent = cameraMode === 'fpv' ? 'FPV' : '3rd Person';
            document.getElementById('fpv-crosshair').classList.toggle('hidden', cameraMode !== 'fpv');
            showToast(cameraMode === 'fpv' ? 'First-Person View enabled' : 'Third-Person View enabled');
        }

        function bindEvents() {
            window.addEventListener('resize', () => {
                camera.aspect = window.innerWidth / window.innerHeight;
                camera.updateProjectionMatrix();
                renderer.setSize(window.innerWidth, window.innerHeight);
            });

            window.addEventListener('keydown', e => {
                keys[e.code] = true;
                if (gameMode === 'playing' && e.code === 'KeyV') toggleCameraMode();
                if (e.code === 'KeyT') isHoldingTestTalk = true;
            });
            window.addEventListener('keyup', e => {
                keys[e.code] = false;
                if (e.code === 'KeyT') isHoldingTestTalk = false;
            });

            // Mouse / Touch Look
            const dom = renderer.domElement;
            dom.addEventListener('mousedown', e => { isDragging = true; prevMouse = { x: e.clientX, y: e.clientY }; });
            window.addEventListener('mouseup', () => isDragging = false);
            window.addEventListener('mousemove', e => {
                if (!isDragging) return;
                const dx = e.clientX - prevMouse.x;
                const dy = e.clientY - prevMouse.y;
                prevMouse = { x: e.clientX, y: e.clientY };
                if (gameMode === 'menu') {
                    menuOrbitAngle -= dx * 0.008;
                } else {
                    yaw -= dx * 0.006;
                    pitch = Math.max(-0.45, Math.min(1.05, pitch + dy * 0.005));
                }
            });

            // Touch Look on canvas
            dom.addEventListener('touchstart', e => {
                if (e.touches.length === 1) {
                    isDragging = true;
                    prevMouse = { x: e.touches[0].clientX, y: e.touches[0].clientY };
                }
            }, { passive: true });
            dom.addEventListener('touchend', () => isDragging = false);
            dom.addEventListener('touchmove', e => {
                if (!isDragging || e.touches.length !== 1) return;
                const dx = e.touches[0].clientX - prevMouse.x;
                const dy = e.touches[0].clientY - prevMouse.y;
                prevMouse = { x: e.touches[0].clientX, y: e.touches[0].clientY };
                if (gameMode === 'menu') menuOrbitAngle -= dx * 0.008;
                else {
                    yaw -= dx * 0.006;
                    pitch = Math.max(-0.45, Math.min(1.05, pitch + dy * 0.005));
                }
            }, { passive: true });

            // Mobile D-Pad
            const mapTouch = (id, code) => {
                const el = document.getElementById(id);
                el.addEventListener('touchstart', e => { e.preventDefault(); keys[code] = true; });
                el.addEventListener('touchend', e => { e.preventDefault(); keys[code] = false; });
                el.addEventListener('mousedown', () => keys[code] = true);
                el.addEventListener('mouseup', () => keys[code] = false);
            };
            mapTouch('touch-up', 'KeyW');
            mapTouch('touch-down', 'KeyS');
            mapTouch('touch-left', 'KeyA');
            mapTouch('touch-right', 'KeyD');
            mapTouch('touch-jump', 'Space');

            // UI Buttons
            document.getElementById('host-room-btn').addEventListener('click', () => {
                enterRoom(generateRoomCode(), true);
            });

            document.getElementById('join-room-btn').addEventListener('click', () => {
                const raw = document.getElementById('join-code-input').value.trim().toUpperCase();
                if (raw.length < 3) {
                    showToast('Enter a valid 5-character Room Code!');
                    return;
                }
                enterRoom(raw, false);
            });

            document.getElementById('copy-room-btn').addEventListener('click', () => {
                if (!activeRoomCode) return;
                const tmp = document.createElement('input');
                tmp.value = activeRoomCode;
                document.body.appendChild(tmp);
                tmp.select();
                document.execCommand('copy');
                tmp.remove();
                showToast(`Copied Room Code: ${activeRoomCode}`);
            });

            document.getElementById('play-btn').addEventListener('click', () => {
                gameMode = 'playing';
                document.getElementById('main-menu').classList.add('hidden');
                document.getElementById('main-menu').classList.remove('flex');
                document.getElementById('cosmetics-panel').classList.add('hidden');
                document.getElementById('game-hud').classList.remove('hidden');
                showToast('Solo Winter Sandbox!');
            });

            document.getElementById('back-to-menu-btn').addEventListener('click', () => {
                leaveRoomToMenu();
                gameMode = 'menu';
                document.getElementById('game-hud').classList.add('hidden');
                document.getElementById('main-menu').classList.remove('hidden');
                document.getElementById('main-menu').classList.add('flex');
            });

            const toggleCosmetics = (show) => {
                const p = document.getElementById('cosmetics-panel');
                p.classList.toggle('hidden', !show);
                p.classList.toggle('flex', show);
            };
            document.getElementById('open-cosmetics-btn').addEventListener('click', () => toggleCosmetics(true));
            document.getElementById('hud-cosmetics-btn').addEventListener('click', () => toggleCosmetics(true));
            document.getElementById('close-cosmetics-btn').addEventListener('click', () => toggleCosmetics(false));

            const toggleSettings = (show) => {
                const p = document.getElementById('settings-panel');
                p.classList.toggle('hidden', !show);
                p.classList.toggle('flex', show);
            };
            document.getElementById('open-settings-btn').addEventListener('click', () => toggleSettings(true));
            document.getElementById('close-settings-btn').addEventListener('click', () => toggleSettings(false));

            document.getElementById('hud-cam-btn').addEventListener('click', toggleCameraMode);
            document.getElementById('settings-cam-toggle').addEventListener('click', toggleCameraMode);

            document.getElementById('hud-shell-btn').addEventListener('click', togglePlayerShell);
            document.getElementById('wardrobe-shell-toggle').addEventListener('click', togglePlayerShell);

            document.querySelectorAll('.species-btn').forEach(btn => {
                btn.addEventListener('click', () => setPlayerSpecies(btn.dataset.species));
            });

            document.getElementById('hud-mic-btn').addEventListener('click', toggleMicrophone);
            document.getElementById('settings-mic-toggle').addEventListener('click', toggleMicrophone);

            document.getElementById('hud-test-voice-btn').addEventListener('click', () => {
                simulatedTalkTimer = 2.2;
                showToast('🗣️ Turtle speaking test!');
            });
            document.getElementById('wardrobe-test-voice-btn').addEventListener('click', () => {
                simulatedTalkTimer = 2.5;
            });

            document.getElementById('player-name-input').addEventListener('input', e => {
                playerState.name = e.target.value || 'Turtle';
                document.getElementById('player-tag-text').textContent = playerState.name;
            });

            document.getElementById('snow-toggle').addEventListener('change', e => {
                snowEnabled = e.target.checked;
                snowSystem.visible = snowEnabled;
            });

            // Cosmetic Selectors
            document.querySelectorAll('.cosmetic-hat-btn').forEach(btn => {
                btn.addEventListener('click', () => applyCosmetics(playerTurtle, { hat: btn.dataset.hat }));
            });
            document.querySelectorAll('.cosmetic-neck-btn').forEach(btn => {
                btn.addEventListener('click', () => applyCosmetics(playerTurtle, { neck: btn.dataset.neck }));
            });
            document.querySelectorAll('.cosmetic-back-btn').forEach(btn => {
                btn.addEventListener('click', () => applyCosmetics(playerTurtle, { back: btn.dataset.back }));
            });
            document.querySelectorAll('.shell-color-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    applyCosmetics(playerTurtle, { color: btn.dataset.color });
                    document.querySelectorAll('.shell-color-btn').forEach(b => b.style.borderColor = '#334155');
                    btn.style.borderColor = '#ffffff';
                });
            });
        }

        // Update Floating Name Tags Projection
        function updateNameTag(el, worldPos) {
            const pos = worldPos.clone();
            pos.y += 3.5;
            pos.project(camera);
            if (pos.z > 1) {
                el.style.opacity = '0';
                return;
            }
            const x = (pos.x * 0.5 + 0.5) * window.innerWidth;
            const y = (pos.y * -0.5 + 0.5) * window.innerHeight;
            el.style.left = x + 'px';
            el.style.top = y + 'px';
            el.style.opacity = '1';
        }

        // Animate Standing Bipedal Turtle: Eyes, Legs, Arms, Idle Breathing & Mouth Lip-Sync
        function animateTurtleModel(t, dt, isMoving, mouthTarget) {
            // Blinking
            t.blinkTimer -= dt;
            if (t.blinkTimer <= 0) {
                t.eyes.forEach(e => e.scale.y = 0.12);
                if (t.blinkTimer <= -0.14) {
                    t.eyes.forEach(e => e.scale.y = 1);
                    t.blinkTimer = Math.random() * 3.5 + 2;
                }
            }

            // Bipedal Walking vs Idle Breathing
            if (isMoving) {
                t.walkPhase += dt * 11;
                t.legs[0].rotation.x = Math.sin(t.walkPhase) * 0.72;   // Left leg
                t.legs[1].rotation.x = -Math.sin(t.walkPhase) * 0.72;  // Right leg
                t.legs[2].rotation.x = -Math.sin(t.walkPhase) * 0.65;  // Left arm
                t.legs[3].rotation.x = Math.sin(t.walkPhase) * 0.65;   // Right arm
                t.bodyPivot.position.y = 0.85 + Math.abs(Math.sin(t.walkPhase)) * 0.08;
                t.bodyPivot.rotation.z = Math.sin(t.walkPhase) * 0.05;
            } else {
                t.walkPhase += dt * 2.4;
                t.legs.forEach(l => l.rotation.x *= 0.82);
                t.bodyPivot.position.y = 0.85 + Math.sin(t.walkPhase) * 0.04;
                t.bodyPivot.rotation.z *= 0.85;
            }

            // Smooth Articulated Jaw / Mouth Sync (Clearly visible mouth opening + tongue)
            t.mouthOpen += (mouthTarget - t.mouthOpen) * 0.35;
            t.jawPivot.rotation.x = t.mouthOpen * 0.92;
            t.jawPivot.position.y = -0.16 - t.mouthOpen * 0.08;
            if (t.mouthCavity) {
                t.mouthCavity.scale.y = 0.25 + t.mouthOpen * 1.45;
            }
        }

        // Main Game Loop
        const clock = new THREE.Clock();
        function animate() {
            requestAnimationFrame(animate);
            const dt = Math.min(clock.getDelta(), 0.05);

            // 1. Snowfall update
            if (snowEnabled && snowSystem) {
                const pos = snowSystem.geometry.attributes.position.array;
                for (let i = 0; i < pos.length; i += 3) {
                    pos[i + 1] -= dt * 3.5;
                    pos[i] += Math.sin(clock.elapsedTime + i) * dt * 0.6;
                    if (pos[i + 1] < 0) pos[i + 1] = 38;
                }
                snowSystem.geometry.attributes.position.needsUpdate = true;
            }

            // 2. Voice Chat Volume Analysis
            let mouthTarget = 0;
            if (micEnabled && analyser && dataArray) {
                analyser.getByteFrequencyData(dataArray);
                let sum = 0;
                for (let i = 0; i < dataArray.length; i++) sum += dataArray[i];
                const avg = sum / dataArray.length;
                currentVoiceVolume = Math.min(1, avg / 55);
                mouthTarget = currentVoiceVolume;
                document.getElementById('voice-meter-bar').style.width = (currentVoiceVolume * 100) + '%';
                document.getElementById('hud-mic-btn').classList.toggle('speaking-active', currentVoiceVolume > 0.15);
            }

            if (simulatedTalkTimer > 0 || isHoldingTestTalk) {
                if (simulatedTalkTimer > 0) simulatedTalkTimer -= dt;
                mouthTarget = Math.max(mouthTarget, 0.35 + Math.abs(Math.sin(clock.elapsedTime * 16)) * 0.65);
            }

            const isPlayerSpeaking = mouthTarget > 0.15;
            document.getElementById('player-mic-dot').classList.toggle('hidden', !isPlayerSpeaking);

            // 3. Player Movement & Physics
            let isMoving = false;
            if (gameMode === 'playing') {
                const speed = 11.5;
                const moveDir = new THREE.Vector3();
                const forward = new THREE.Vector3(Math.sin(yaw), 0, Math.cos(yaw));
                const right = new THREE.Vector3(Math.cos(yaw), 0, -Math.sin(yaw));

                if (keys['KeyW'] || keys['ArrowUp']) moveDir.add(forward);
                if (keys['KeyS'] || keys['ArrowDown']) moveDir.sub(forward);
                if (keys['KeyA'] || keys['ArrowLeft']) moveDir.add(right);
                if (keys['KeyD'] || keys['ArrowRight']) moveDir.sub(right);

                if (moveDir.lengthSq() > 0) {
                    isMoving = true;
                    moveDir.normalize();
                    playerTurtle.group.position.x += moveDir.x * speed * dt;
                    playerTurtle.group.position.z += moveDir.z * speed * dt;
                    if (cameraMode === 'third') {
                        const targetRot = Math.atan2(moveDir.x, moveDir.z);
                        let diff = targetRot - playerTurtle.group.rotation.y;
                        while (diff > Math.PI) diff -= Math.PI * 2;
                        while (diff < -Math.PI) diff += Math.PI * 2;
                        playerTurtle.group.rotation.y += diff * 0.18;
                    } else {
                        playerTurtle.group.rotation.y = yaw;
                    }
                } else if (cameraMode === 'fpv') {
                    playerTurtle.group.rotation.y = yaw;
                }

                // Island Boundary clamp (expanded for huge 102-radius winter map)
                const distFromCenter = Math.hypot(playerTurtle.group.position.x, playerTurtle.group.position.z);
                if (distFromCenter > 102) {
                    const scale = 102 / distFromCenter;
                    playerTurtle.group.position.x *= scale;
                    playerTurtle.group.position.z *= scale;
                }

                // Jump & Gravity
                if (keys['Space'] && playerState.onGround) {
                    playerState.vel.y = 11.5;
                    playerState.onGround = false;
                }
                playerState.vel.y -= 28 * dt;
                playerTurtle.group.position.y += playerState.vel.y * dt;

                // Platform collision
                let groundY = 0;
                const px = playerTurtle.group.position.x;
                const pz = playerTurtle.group.position.z;
                for (let pl of platforms) {
                    if (px >= pl.minX - 0.6 && px <= pl.maxX + 0.6 && pz >= pl.minZ - 0.6 && pz <= pl.maxZ + 0.6) {
                        if (playerTurtle.group.position.y >= pl.topY - 0.8 && playerState.vel.y <= 0) {
                            groundY = Math.max(groundY, pl.topY);
                        }
                    }
                }

                if (playerTurtle.group.position.y <= groundY) {
                    playerTurtle.group.position.y = groundY;
                    playerState.vel.y = 0;
                    playerState.onGround = true;
                }
            } else {
                // Menu idle rotation
                menuOrbitAngle += dt * 0.25;
            }

            animateTurtleModel(playerTurtle, dt, isMoving, mouthTarget);

            // 4. Update Camera (Menu Orbit vs FPV vs 3rd Person)
            if (gameMode === 'menu') {
                const rad = 6.8;
                camera.position.set(
                    playerTurtle.group.position.x + Math.sin(menuOrbitAngle) * rad,
                    playerTurtle.group.position.y + 3.0,
                    playerTurtle.group.position.z + Math.cos(menuOrbitAngle) * rad
                );
                camera.lookAt(playerTurtle.group.position.x, playerTurtle.group.position.y + 1.85, playerTurtle.group.position.z);
                playerTurtle.headGroup.visible = true;
                document.getElementById('player-nametag').style.opacity = '0';
            } else if (cameraMode === 'fpv') {
                playerTurtle.headGroup.visible = false;
                const headWorld = new THREE.Vector3(0, 2.65, 0.35);
                headWorld.applyAxisAngle(new THREE.Vector3(0, 1, 0), yaw);
                camera.position.copy(playerTurtle.group.position).add(headWorld);
                const lookTarget = new THREE.Vector3(
                    camera.position.x + Math.sin(yaw) * 10,
                    camera.position.y - Math.sin(pitch) * 10,
                    camera.position.z + Math.cos(yaw) * 10
                );
                camera.lookAt(lookTarget);
                document.getElementById('player-nametag').style.opacity = '0';
            } else {
                playerTurtle.headGroup.visible = true;
                const dist = 8.4;
                const cx = playerTurtle.group.position.x - Math.sin(yaw) * Math.cos(pitch) * dist;
                const cy = playerTurtle.group.position.y + 2.8 + Math.sin(pitch) * dist;
                const cz = playerTurtle.group.position.z - Math.cos(yaw) * Math.cos(pitch) * dist;
                camera.position.lerp(new THREE.Vector3(cx, Math.max(0.8, cy), cz), 0.16);
                camera.lookAt(playerTurtle.group.position.x, playerTurtle.group.position.y + 1.9, playerTurtle.group.position.z);
                updateNameTag(document.getElementById('player-nametag'), playerTurtle.group.position);
            }

            // 5. Update Remote Multiplayer Players (Smooth interpolation & Lip Sync)
            Object.values(remotePlayers).forEach(rp => {
                rp.turtle.group.position.lerp(rp.targetPos, 0.2);
                rp.turtle.group.rotation.y += (rp.targetRotY - rp.turtle.group.rotation.y) * 0.2;
                animateTurtleModel(rp.turtle, dt, rp.isMoving, rp.mouthOpen);
                rp.micIcon.classList.toggle('hidden', rp.mouthOpen <= 0.15);
                updateNameTag(rp.tagEl, rp.turtle.group.position);
            });

            renderer.render(scene, camera);
        }

        window.onload = init;
    </script>

    <!-- Real-Time Room-Code Multiplayer Module (Cloud + Same-Browser Broadcast Sync) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, deleteDoc, collection, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        function upsertRemotePlayer(uid, data) {
            if (!scene || !data) return;
            if (!remotePlayers[uid]) {
                const t = createToonTurtle({
                    species: data.cosmetics?.species || 'turtle',
                    shellColor: data.cosmetics?.color || '#0284c7',
                    hat: data.cosmetics?.hat || 'santa',
                    neck: data.cosmetics?.neck || 'scarf-red',
                    back: data.cosmetics?.back || 'none',
                    hasShell: data.cosmetics?.hasShell !== undefined ? data.cosmetics.hasShell : true
                });
                t.group.position.set(data.x || 0, data.y || 0, data.z || 0);
                scene.add(t.group);

                const tag = document.createElement('div');
                tag.className = 'nametag text-white flex items-center gap-1';
                tag.innerHTML = `<span class="bot-mic hidden">🔊</span><span class="rp-name">${data.name || 'Turtle'}</span>`;
                document.getElementById('nametags-container').appendChild(tag);

                remotePlayers[uid] = {
                    turtle: t,
                    tagEl: tag,
                    micIcon: tag.querySelector('.bot-mic'),
                    nameEl: tag.querySelector('.rp-name'),
                    targetPos: new THREE.Vector3(data.x || 0, data.y || 0, data.z || 0),
                    targetRotY: data.rotY || 0,
                    isMoving: !!data.isMoving,
                    mouthOpen: data.mouthOpen || 0,
                    lastSeen: Date.now()
                };
            } else {
                const rp = remotePlayers[uid];
                rp.targetPos.set(data.x || 0, data.y || 0, data.z || 0);
                rp.targetRotY = data.rotY || 0;
                rp.isMoving = !!data.isMoving;
                rp.mouthOpen = data.mouthOpen || 0;
                rp.nameEl.textContent = data.name || 'Turtle';
                rp.lastSeen = Date.now();
                if (data.cosmetics) applyCosmetics(rp.turtle, data.cosmetics);
            }
        }

        function removeRemotePlayer(uid) {
            if (!remotePlayers[uid]) return;
            scene.remove(remotePlayers[uid].turtle.group);
            remotePlayers[uid].tagEl.remove();
            delete remotePlayers[uid];
        }

        let db = null;
        let appId = 'hexforge-turtle-sandbox';
        let broadcastChannel = null;
        let pruneTimer = null;

        try {
            appId = typeof __app_id !== 'undefined' && __app_id ? __app_id : 'hexforge-turtle-sandbox';
            const firebaseConfig = typeof __firebase_config !== 'undefined' && __firebase_config ? JSON.parse(__firebase_config) : null;

            if (firebaseConfig) {
                const app = initializeApp(firebaseConfig);
                const auth = getAuth(app);
                db = getFirestore(app);

                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }
                if (auth.currentUser?.uid) {
                    currentUserId = auth.currentUser.uid;
                }
            }
        } catch (e) {
            console.warn('Cloud auth fallback active:', e);
        }

        function buildPayload() {
            const isMoving = !!(keys['KeyW'] || keys['KeyS'] || keys['KeyA'] || keys['KeyD'] || keys['ArrowUp'] || keys['ArrowDown'] || keys['ArrowLeft'] || keys['ArrowRight']);
            return {
                uid: currentUserId,
                name: playerState?.name || 'ShellFrost',
                x: Number((playerTurtle?.group.position.x || 0).toFixed(2)),
                y: Number((playerTurtle?.group.position.y || 0).toFixed(2)),
                z: Number((playerTurtle?.group.position.z || 0).toFixed(2)),
                rotY: Number((playerTurtle?.group.rotation.y || 0).toFixed(2)),
                isMoving,
                mouthOpen: Number((playerTurtle?.mouthOpen || 0).toFixed(2)),
                cosmetics: playerTurtle?.cosmetics || {},
                updatedAt: Date.now()
            };
        }

        multiplayerAPI = {
            ready: true,
            async joinRoom(code) {
                if (!code || !currentUserId) return;
                if (unsubscribeRoom) { unsubscribeRoom(); unsubscribeRoom = null; }
                if (syncInterval) { clearInterval(syncInterval); syncInterval = null; }
                if (broadcastChannel) { broadcastChannel.close(); broadcastChannel = null; }
                if (pruneTimer) { clearInterval(pruneTimer); pruneTimer = null; }

                // 1. Same-browser multi-tab BroadcastChannel for instant local testing across tabs
                if (typeof BroadcastChannel !== 'undefined') {
                    broadcastChannel = new BroadcastChannel(`hexforge_room_${code}`);
                    broadcastChannel.onmessage = (ev) => {
                        const msg = ev.data;
                        if (!msg || msg.uid === currentUserId) return;
                        if (msg.type === 'leave') {
                            removeRemotePlayer(msg.uid);
                            updateOnlineCountUI();
                        } else if (msg.type === 'state' && msg.payload) {
                            upsertRemotePlayer(msg.uid, msg.payload);
                            updateOnlineCountUI();
                        }
                    };
                }

                // 2. Cloud Firestore real-time room collection under /artifacts/{appId}/public/data/rooms_{code}
                let myDoc = null;
                if (db) {
                    const roomCol = collection(db, 'artifacts', appId, 'public', 'data', `rooms_${code}`);
                    myDoc = doc(roomCol, currentUserId);

                    unsubscribeRoom = onSnapshot(roomCol, (snap) => {
                        const seen = new Set();
                        const now = Date.now();
                        snap.forEach((docSnap) => {
                            const uid = docSnap.id;
                            if (uid === currentUserId) return;
                            const data = docSnap.data();
                            if (data.updatedAt && now - data.updatedAt > 15000) return;
                            seen.add(uid);
                            upsertRemotePlayer(uid, data);
                        });

                        Object.keys(remotePlayers).forEach((uid) => {
                            if (!seen.has(uid)) {
                                removeRemotePlayer(uid);
                            }
                        });
                        updateOnlineCountUI();
                    }, (err) => {
                        console.warn('Firestore room listener error:', err);
                    });
                }

                // Prune inactive peers who stopped sending updates
                pruneTimer = setInterval(() => {
                    const now = Date.now();
                    let changed = false;
                    Object.keys(remotePlayers).forEach((uid) => {
                        if (remotePlayers[uid].lastSeen && now - remotePlayers[uid].lastSeen > 8000) {
                            removeRemotePlayer(uid);
                            changed = true;
                        }
                    });
                    if (changed) updateOnlineCountUI();
                }, 2000);

                const pushState = () => {
                    if (!playerTurtle || gameMode !== 'playing' || !activeRoomCode) return;
                    const payload = buildPayload();
                    if (broadcastChannel) {
                        broadcastChannel.postMessage({ type: 'state', uid: currentUserId, payload });
                    }
                    if (myDoc && currentUserId) {
                        setDoc(myDoc, payload, { merge: true }).catch(() => {});
                    }
                };

                pushState();
                syncInterval = setInterval(pushState, 120);
            },
            leaveRoom() {
                const leavingCode = activeRoomCode;
                if (syncInterval) { clearInterval(syncInterval); syncInterval = null; }
                if (pruneTimer) { clearInterval(pruneTimer); pruneTimer = null; }
                if (unsubscribeRoom) { unsubscribeRoom(); unsubscribeRoom = null; }
                if (broadcastChannel) {
                    broadcastChannel.postMessage({ type: 'leave', uid: currentUserId });
                    broadcastChannel.close();
                    broadcastChannel = null;
                }
                if (db && leavingCode && currentUserId) {
                    const myDoc = doc(db, 'artifacts', appId, 'public', 'data', `rooms_${leavingCode}`, currentUserId);
                    deleteDoc(myDoc).catch(() => {});
                }
            }
        };
    </script>
</body>
</html>
