<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Special Question For You 💖</title>
    <!-- Google Fonts: Quicksand & Pacifico for a romantic, cute feel -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Quicksand:wght@500;600;700&display=swap" rel="stylesheet">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Quicksand', 'sans-serif'],
                        script: ['Pacifico', 'cursive'],
                    },
                    colors: {
                        blush: {
                            50: '#fff1f5',
                            100: '#ffe4ec',
                            200: '#fecdd9',
                            300: '#fda4ba',
                            400: '#fb7194',
                            500: '#f43f6e',
                            600: '#e11d52',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background: linear-gradient(135deg, #fff1f5 0%, #ffe4ec 45%, #fce7f3 100%);
            min-height: 100vh;
            overflow-x: hidden;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        /* Floating background hearts animation */
        .bg-heart {
            position: fixed;
            bottom: -10vh;
            pointer-events: none;
            z-index: 0;
            animation: floatUp linear infinite;
            opacity: 0.45;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(0) rotate(0deg) scale(0.8);
                opacity: 0;
            }
            15% {
                opacity: 0.55;
            }
            85% {
                opacity: 0.45;
            }
            100% {
                transform: translateY(-115vh) rotate(360deg) scale(1.2);
                opacity: 0;
            }
        }

        /* Cute bounce & kissing animation */
        @keyframes gentleBounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-8px); }
        }

        @keyframes kissLeanLeft {
            0%, 100% { transform: translateX(0) rotate(0deg); }
            50% { transform: translateX(10px) rotate(6deg); }
        }

        @keyframes kissLeanRight {
            0%, 100% { transform: translateX(0) rotate(0deg); }
            50% { transform: translateX(-10px) rotate(-6deg); }
        }

        @keyframes popHeart {
            0%, 100% { transform: scale(0.85) translateY(0); opacity: 0.75; }
            50% { transform: scale(1.25) translateY(-10px); opacity: 1; }
        }

        .animate-gentle-bounce {
            animation: gentleBounce 2.2s ease-in-out infinite;
        }

        .animate-kiss-left {
            animation: kissLeanLeft 1.6s ease-in-out infinite;
        }

        .animate-kiss-right {
            animation: kissLeanRight 1.6s ease-in-out infinite;
        }

        .animate-pop-heart {
            animation: popHeart 1.6s ease-in-out infinite;
        }

        /* Screen transition */
        .screen {
            display: none;
            animation: fadeScaleIn 0.4s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        .screen.active {
            display: flex;
        }

        @keyframes fadeScaleIn {
            from {
                opacity: 0;
                transform: scale(0.95) translateY(12px);
            }
            to {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }

        /* Glassmorphism romantic card */
        .romantic-card {
            background: rgba(255, 255, 255, 0.88);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 2px solid rgba(255, 255, 255, 0.95);
            box-shadow: 0 20px 50px rgba(244, 63, 110, 0.16), 0 4px 16px rgba(244, 63, 110, 0.08);
        }

        /* Confetti canvas */
        #confettiCanvas {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 60;
        }

        /* Ticket perforated edge effect */
        .ticket-divider {
            border-top: 2px dashed #fda4ba;
            position: relative;
        }
        .ticket-divider::before,
        .ticket-divider::after {
            content: '';
            position: absolute;
            top: -11px;
            width: 20px;
            height: 20px;
            border-radius: 9999px;
            background: #ffe8ef;
        }
        .ticket-divider::before { left: -28px; }
        .ticket-divider::after { right: -28px; }
    </style>
</head>
<body class="flex items-center justify-center p-4 sm:p-6 relative">

    <!-- Floating Hearts Container -->
    <div id="floatingHeartsBg" aria-hidden="true"></div>

    <!-- Celebration Confetti Canvas -->
    <canvas id="confettiCanvas"></canvas>

    <!-- Floating Music Toggle Button (Starts "Shape of You" when she taps Yes) -->
    <button
        id="musicToggleBtn"
        type="button"
        onclick="toggleMusic()"
        title="Play Shape of You Instrumental"
        class="fixed top-4 right-4 z-50 w-11 h-11 rounded-full bg-white/90 border-2 border-blush-200 shadow-md flex items-center justify-center text-lg hover:scale-110 active:scale-95 transition-all cursor-pointer">
        🔇
    </button>

    <!-- Toast Notification (replaces alert) -->
    <div id="toastBox" class="fixed top-5 left-1/2 -translate-x-1/2 z-[100] hidden bg-gray-900/90 text-white text-sm font-semibold px-5 py-2.5 rounded-full shadow-lg transition-all">
        Copied to clipboard! 💖
    </div>

    <!-- Main App Wrapper -->
    <main class="w-full max-w-md relative z-10 my-auto">

        <!-- =========================================================
             SCREEN 1: THE BIG QUESTION (RUNAWAY NO + UNLIMITED YES)
             ========================================================= -->
        <section id="screen1" class="screen active romantic-card rounded-3xl p-6 sm:p-8 flex-col items-center text-center relative">
            <!-- Cute Puppy / Bear Holding a Heart SVG -->
            <div class="w-32 h-32 mb-3 animate-gentle-bounce">
                <svg viewBox="0 0 200 200" class="w-full h-full drop-shadow-md">
                    <!-- Ears -->
                    <circle cx="55" cy="58" r="24" fill="#d99b66"/>
                    <circle cx="55" cy="58" r="13" fill="#f5cbb0"/>
                    <circle cx="145" cy="58" r="24" fill="#d99b66"/>
                    <circle cx="145" cy="58" r="13" fill="#f5cbb0"/>
                    <!-- Head -->
                    <ellipse cx="100" cy="96" rx="58" ry="50" fill="#e6ae7e"/>
                    <!-- Cheeks -->
                    <ellipse cx="64" cy="106" rx="11" ry="7" fill="#ff8fa3" opacity="0.75"/>
                    <ellipse cx="136" cy="106" rx="11" ry="7" fill="#ff8fa3" opacity="0.75"/>
                    <!-- Eyes -->
                    <circle cx="76" cy="88" r="7" fill="#3d2314"/>
                    <circle cx="74" cy="85" r="2.5" fill="#ffffff"/>
                    <circle cx="124" cy="88" r="7" fill="#3d2314"/>
                    <circle cx="122" cy="85" r="2.5" fill="#ffffff"/>
                    <!-- Snout -->
                    <ellipse cx="100" cy="105" rx="18" ry="13" fill="#fff3e6"/>
                    <ellipse cx="100" cy="100" rx="7" ry="5" fill="#4a2c18"/>
                    <path d="M92 110 Q100 117 108 110" stroke="#4a2c18" stroke-width="3" fill="none" stroke-linecap="round"/>
                    <!-- Big Heart Held in Paws -->
                    <path d="M100 176 C100 176 58 148 58 125 C58 112 69 103 81 103 C90 103 97 109 100 115 C103 109 110 103 119 103 C131 103 142 112 142 125 C142 148 100 176 100 176 Z" fill="#f43f6e"/>
                    <path d="M72 118 C72 113 76 110 81 110" stroke="#ffc2d1" stroke-width="3.5" stroke-linecap="round" fill="none"/>
                    <!-- Paws -->
                    <ellipse cx="68" cy="142" rx="14" ry="11" fill="#e6ae7e" stroke="#c98d5b" stroke-width="2"/>
                    <ellipse cx="132" cy="142" rx="14" ry="11" fill="#e6ae7e" stroke="#c98d5b" stroke-width="2"/>
                </svg>
            </div>

            <span class="inline-block bg-blush-100 text-blush-600 text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full mb-2">
                Special Invitation ✨
            </span>

            <h1 id="mainQuestionTitle" class="font-script text-3xl sm:text-4xl text-blush-600 leading-snug mb-2">
                Will you go on a date with me?
            </h1>

            <p id="teaseSubtitle" class="text-gray-600 font-semibold text-sm sm:text-base min-h-[2.75rem] flex items-center justify-center px-2 mb-5 transition-all">
                I promise good food, lots of laughs, and my best company 🥺💕
            </p>

            <!-- Buttons Area -->
            <div id="initialBtnContainer" class="w-full flex flex-wrap items-center justify-center gap-4 min-h-[72px]">
                <button
                    id="yesBtn"
                    type="button"
                    style="font-size: 18px; padding: 14px 32px;"
                    class="bg-gradient-to-r from-blush-500 to-pink-500 hover:from-blush-600 hover:to-pink-600 text-white font-bold rounded-2xl shadow-lg shadow-blush-500/30 transition-all duration-200 active:scale-95 cursor-pointer z-20">
                    Yes! 💖
                </button>

                <button
                    id="noBtn"
                    type="button"
                    class="bg-gray-100 hover:bg-gray-200 text-gray-700 font-bold text-base py-3.5 px-7 rounded-2xl border border-gray-200 shadow-sm transition-all duration-150 cursor-pointer z-40">
                    No 🙈
                </button>
            </div>
        </section>

        <!-- =========================================================
             SCREEN 2: CUTE KISSING ANIMATION & "GLAD YOU ACCEPTED"
             ========================================================= -->
        <section id="screen2" class="screen romantic-card rounded-3xl p-6 sm:p-8 flex-col items-center text-center">
            <!-- Cute Animated Kissing Bear & Bunny SVG -->
            <div class="w-52 h-40 mb-3 relative">
                <svg viewBox="0 0 260 190" class="w-full h-full">
                    <!-- Floating Popping Hearts Above -->
                    <path class="animate-pop-heart" d="M130 46 C130 46 114 35 114 25 C114 19 119 15 124 15 C127 15 129 17 130 20 C131 17 133 15 136 15 C141 15 146 19 146 25 C146 35 130 46 130 46 Z" fill="#f43f6e"/>
                    <path class="animate-pop-heart" style="animation-delay: 0.5s" d="M104 62 C104 62 95 55 95 49 C95 45 98 43 101 43 C103 43 104 44 104 46 C105 44 106 43 108 43 C111 43 114 45 114 49 C114 55 104 62 104 62 Z" fill="#fb7194"/>
                    <path class="animate-pop-heart" style="animation-delay: 0.9s" d="M156 62 C156 62 147 55 147 49 C147 45 150 43 153 43 C155 43 156 44 156 46 C157 44 158 43 160 43 C163 43 166 45 166 49 C166 55 156 62 156 62 Z" fill="#fb7194"/>

                    <!-- Left Character (Cute Brown Bear) -->
                    <g class="animate-kiss-left">
                        <circle cx="64" cy="76" r="16" fill="#d99b66"/>
                        <circle cx="98" cy="76" r="16" fill="#d99b66"/>
                        <ellipse cx="82" cy="112" rx="38" ry="35" fill="#e6ae7e"/>
                        <!-- Body -->
                        <path d="M52 142 Q82 135 112 142 L118 178 L46 178 Z" fill="#60a5fa"/>
                        <!-- Happy Closed Eye -->
                        <path d="M88 104 Q95 98 102 104" stroke="#3d2314" stroke-width="3" fill="none" stroke-linecap="round"/>
                        <!-- Rosy Cheek -->
                        <ellipse cx="98" cy="116" rx="8" ry="5" fill="#ff758f" opacity="0.85"/>
                        <!-- Kissing Lips -->
                        <path d="M114 114 Q121 111 116 117 Q121 121 114 120" stroke="#e11d52" stroke-width="3" fill="none" stroke-linecap="round"/>
                    </g>

                    <!-- Right Character (Cute White Bunny) -->
                    <g class="animate-kiss-right">
                        <!-- Bunny Ears -->
                        <ellipse cx="168" cy="52" rx="10" ry="28" transform="rotate(-10 168 52)" fill="#ffffff" stroke="#f3d1dc" stroke-width="2"/>
                        <ellipse cx="168" cy="52" rx="5" ry="20" transform="rotate(-10 168 52)" fill="#ffc2d1"/>
                        <ellipse cx="192" cy="54" rx="10" ry="28" transform="rotate(12 192 54)" fill="#ffffff" stroke="#f3d1dc" stroke-width="2"/>
                        <ellipse cx="192" cy="54" rx="5" ry="20" transform="rotate(12 192 54)" fill="#ffc2d1"/>
                        <!-- Head -->
                        <ellipse cx="178" cy="112" rx="38" ry="35" fill="#ffffff" stroke="#f3d1dc" stroke-width="2"/>
                        <!-- Dress -->
                        <path d="M148 142 Q178 135 208 142 L214 178 L142 178 Z" fill="#fb7194"/>
                        <!-- Happy Closed Eye -->
                        <path d="M158 104 Q165 98 172 104" stroke="#4a2c18" stroke-width="3" fill="none" stroke-linecap="round"/>
                        <!-- Rosy Cheek -->
                        <ellipse cx="162" cy="116" rx="8" ry="5" fill="#ff758f" opacity="0.85"/>
                        <!-- Kissing Lips -->
                        <path d="M146 114 Q139 111 144 117 Q139 121 146 120" stroke="#e11d52" stroke-width="3" fill="none" stroke-linecap="round"/>
                    </g>
                </svg>
            </div>

            <h2 class="font-script text-3xl sm:text-4xl text-blush-600 mb-2">
                I am glad you accepted! 🥰
            </h2>
            <p class="text-gray-600 font-semibold text-sm sm:text-base mb-6">
                You just made me the happiest person today! Let's plan our perfect date together.
            </p>

            <button
                type="button"
                onclick="goToScreen(3)"
                class="w-full bg-gradient-to-r from-blush-500 to-pink-500 hover:from-blush-600 hover:to-pink-600 text-white font-bold text-lg py-3.5 px-6 rounded-2xl shadow-lg shadow-blush-500/30 transition-all active:scale-95 cursor-pointer">
                Press to Continue ✨
            </button>
        </section>

        <!-- =========================================================
             SCREEN 3: INTERACTIVE CALENDAR + TIME PICKER
             ========================================================= -->
        <section id="screen3" class="screen romantic-card rounded-3xl p-5 sm:p-7 flex-col items-center">
            <div class="w-full flex items-center justify-between mb-2">
                <button type="button" onclick="goToScreen(2)" class="text-blush-500 hover:text-blush-600 font-bold text-sm px-2 py-1 rounded-lg cursor-pointer">
                    ← Back
                </button>
                <span class="text-xs font-bold uppercase tracking-wider text-blush-500 bg-blush-100 px-3 py-1 rounded-full">
                    Step 1 of 3
                </span>
                <div class="w-10"></div>
            </div>

            <h2 class="font-script text-2xl sm:text-3xl text-blush-600 text-center mb-1">
                When are you free? 📅
            </h2>
            <p class="text-gray-500 text-xs sm:text-sm font-semibold text-center mb-4">
                Pick the day &amp; time that works best for you
            </p>

            <!-- Calendar Widget -->
            <div class="w-full bg-white rounded-2xl p-3.5 border border-blush-100 shadow-sm mb-4">
                <!-- Month Navigation -->
                <div class="flex items-center justify-between mb-3">
                    <button id="prevMonthBtn" type="button" class="w-8 h-8 rounded-xl bg-blush-50 hover:bg-blush-100 text-blush-600 font-bold flex items-center justify-center transition cursor-pointer">
                        ‹
                    </button>
                    <h3 id="calendarMonthLabel" class="font-bold text-gray-800 text-base">
                        Month Year
                    </h3>
                    <button id="nextMonthBtn" type="button" class="w-8 h-8 rounded-xl bg-blush-50 hover:bg-blush-100 text-blush-600 font-bold flex items-center justify-center transition cursor-pointer">
                        ›
                    </button>
                </div>

                <!-- Day Names Header -->
                <div class="grid grid-cols-7 gap-1 text-center text-xs font-bold text-blush-400 mb-1.5">
                    <div>Sun</div>
                    <div>Mon</div>
                    <div>Tue</div>
                    <div>Wed</div>
                    <div>Thu</div>
                    <div>Fri</div>
                    <div>Sat</div>
                </div>

                <!-- Calendar Dates Grid -->
                <div id="calendarDaysGrid" class="grid grid-cols-7 gap-1 text-center">
                    <!-- Populated via JS -->
                </div>
            </div>

            <!-- Time Picker Section -->
            <div class="w-full bg-white rounded-2xl p-3.5 border border-blush-100 shadow-sm mb-4">
                <label class="block text-xs font-bold uppercase tracking-wider text-blush-500 mb-2">
                    ⏰ What time should I pick you up / meet?
                </label>
                <!-- Quick Time Presets -->
                <div id="timePresetsGrid" class="grid grid-cols-3 gap-1.5 mb-2.5">
                    <!-- Populated via JS -->
                </div>
                <!-- Custom Exact Time Input -->
                <div class="flex items-center justify-between gap-2 bg-blush-50/70 px-3 py-2 rounded-xl border border-blush-100">
                    <span class="text-xs font-bold text-gray-600">Or exact time:</span>
                    <input
                        id="customTimeInput"
                        type="time"
                        value="19:30"
                        class="text-sm font-bold text-blush-600 bg-white border border-blush-200 rounded-lg px-2.5 py-1 focus:outline-none focus:border-blush-400 cursor-pointer"
                    />
                </div>
            </div>

            <!-- Selected Date & Time Feedback Pill -->
            <div id="selectedDatePreview" class="w-full text-center text-xs sm:text-sm font-bold text-blush-600 bg-blush-50 border border-blush-200 rounded-xl py-2.5 px-3 mb-4">
                Please tap a date on the calendar above 💕
            </div>

            <button
                id="calendarContinueBtn"
                type="button"
                disabled
                onclick="goToScreen(4)"
                class="w-full bg-gradient-to-r from-blush-500 to-pink-500 disabled:from-gray-300 disabled:to-gray-300 disabled:cursor-not-allowed text-white font-bold text-base py-3.5 px-6 rounded-2xl shadow-lg shadow-blush-500/25 transition-all active:scale-95 cursor-pointer">
                Continue 💖
            </button>
        </section>

        <!-- =========================================================
             SCREEN 4: WHAT WOULD YOU LIKE TO DO?
             ========================================================= -->
        <section id="screen4" class="screen romantic-card rounded-3xl p-5 sm:p-7 flex-col items-center">
            <div class="w-full flex items-center justify-between mb-2">
                <button type="button" onclick="goToScreen(3)" class="text-blush-500 hover:text-blush-600 font-bold text-sm px-2 py-1 rounded-lg cursor-pointer">
                    ← Back
                </button>
                <span class="text-xs font-bold uppercase tracking-wider text-blush-500 bg-blush-100 px-3 py-1 rounded-full">
                    Step 2 of 3
                </span>
                <div class="w-10"></div>
            </div>

            <h2 class="font-script text-2xl sm:text-3xl text-blush-600 text-center mb-1">
                What would you like to do?
            </h2>
            <p class="text-gray-500 text-xs sm:text-sm font-semibold text-center mb-4">
                Choose your favorite vibe for our date ✨
            </p>

            <!-- Date Options Grid -->
            <div id="activityGrid" class="w-full grid grid-cols-2 gap-2.5 mb-4">
                <!-- Populated via JS -->
            </div>

            <button
                id="activityContinueBtn"
                type="button"
                disabled
                onclick="goToScreen(5)"
                class="w-full bg-gradient-to-r from-blush-500 to-pink-500 disabled:from-gray-300 disabled:to-gray-300 disabled:cursor-not-allowed text-white font-bold text-base py-3.5 px-6 rounded-2xl shadow-lg shadow-blush-500/30 transition-all active:scale-95 cursor-pointer">
                Next: Pick Vibe &amp; Perks ✨
            </button>
        </section>

        <!-- =========================================================
             SCREEN 5: VIBE & DRESS CODE + BONUS LOVE COUPONS
             ========================================================= -->
        <section id="screen5" class="screen romantic-card rounded-3xl p-5 sm:p-7 flex-col items-center">
            <div class="w-full flex items-center justify-between mb-2">
                <button type="button" onclick="goToScreen(4)" class="text-blush-500 hover:text-blush-600 font-bold text-sm px-2 py-1 rounded-lg cursor-pointer">
                    ← Back
                </button>
                <span class="text-xs font-bold uppercase tracking-wider text-blush-500 bg-blush-100 px-3 py-1 rounded-full">
                    Step 3 of 3
                </span>
                <div class="w-10"></div>
            </div>

            <h2 class="font-script text-2xl sm:text-3xl text-blush-600 text-center mb-1">
                Vibe &amp; Love Coupons 🎟️
            </h2>
            <p class="text-gray-500 text-xs sm:text-sm font-semibold text-center mb-3">
                Pick our dress code &amp; claim up to 2 bonus perks!
            </p>

            <!-- Dress Code / Vibe Picker -->
            <div class="w-full mb-3.5">
                <label class="block text-xs font-bold uppercase tracking-wider text-blush-500 mb-1.5">
                    👗 What's our dress code?
                </label>
                <div id="vibeGrid" class="grid grid-cols-2 gap-2">
                    <!-- Populated via JS -->
                </div>
            </div>

            <!-- Bonus Love Coupons Picker -->
            <div class="w-full mb-3.5">
                <div class="flex items-center justify-between mb-1.5">
                    <label class="text-xs font-bold uppercase tracking-wider text-blush-500">
                        🎁 Claim up to 2 Date Perks:
                    </label>
                    <span id="couponCountBadge" class="text-[11px] font-bold text-blush-600 bg-blush-100 px-2 py-0.5 rounded-full">
                        0 / 2 claimed
                    </span>
                </div>
                <div id="couponGrid" class="flex flex-col gap-1.5">
                    <!-- Populated via JS -->
                </div>
            </div>

            <!-- Optional Special Wish / Craving Input -->
            <div class="w-full mb-4">
                <input
                    id="wishInput"
                    type="text"
                    placeholder="Any specific craving or song request? (Optional)"
                    class="w-full text-sm font-medium bg-white border-2 border-blush-100 focus:border-blush-400 focus:outline-none rounded-xl px-3.5 py-2.5 text-gray-700 placeholder-gray-400"
                />
            </div>

            <button
                id="lockInBtn"
                type="button"
                disabled
                onclick="lockInDate()"
                class="w-full bg-gradient-to-r from-blush-500 to-pink-500 disabled:from-gray-300 disabled:to-gray-300 disabled:cursor-not-allowed text-white font-bold text-lg py-3.5 px-6 rounded-2xl shadow-lg shadow-blush-500/30 transition-all active:scale-95 cursor-pointer">
                Lock It In! 🔒💖
            </button>
        </section>

        <!-- =========================================================
             SCREEN 6: FINAL CONFIRMATION TICKET + LIVE COUNTDOWN + SHARE
             ========================================================= -->
        <section id="screen6" class="screen romantic-card rounded-3xl p-5 sm:p-7 flex-col items-center text-center">
            <!-- Cute Celebrating Heart Pair Icon -->
            <div class="w-20 h-20 mb-1 animate-gentle-bounce">
                <svg viewBox="0 0 120 120" class="w-full h-full">
                    <path d="M60 104 C60 104 16 74 16 46 C16 31 28 20 42 20 C51 20 57 26 60 33 C63 26 69 20 78 20 C92 20 104 31 104 46 C104 74 60 104 60 104 Z" fill="#f43f6e"/>
                    <!-- Cute Eyes & Smile on Heart -->
                    <circle cx="44" cy="52" r="4.5" fill="#ffffff"/>
                    <circle cx="76" cy="52" r="4.5" fill="#ffffff"/>
                    <ellipse cx="36" cy="60" rx="5" ry="3" fill="#ffb3c6"/>
                    <ellipse cx="84" cy="60" rx="5" ry="3" fill="#ffb3c6"/>
                    <path d="M52 60 Q60 68 68 60" stroke="#ffffff" stroke-width="3.5" fill="none" stroke-linecap="round"/>
                </svg>
            </div>

            <h1 class="font-script text-3xl sm:text-4xl text-blush-600 mb-0.5">
                It's a Date! 💖
            </h1>
            <p class="text-gray-500 text-xs sm:text-sm font-semibold mb-3">
                Officially locked in — I can't wait to see you!
            </p>

            <!-- Live Ticking Countdown Banner -->
            <div class="w-full bg-gradient-to-r from-blush-500 to-pink-500 text-white rounded-2xl p-3 mb-3.5 shadow-md">
                <div class="text-[10px] font-bold uppercase tracking-widest opacity-90 mb-1">
                    ⏳ Counting Down Until Our Date
                </div>
                <div id="countdownDisplay" class="grid grid-cols-4 gap-1.5 text-center">
                    <div class="bg-white/20 rounded-xl py-1.5 px-1">
                        <div id="cdDays" class="text-lg font-extrabold leading-tight">0</div>
                        <div class="text-[10px] font-semibold uppercase">Days</div>
                    </div>
                    <div class="bg-white/20 rounded-xl py-1.5 px-1">
                        <div id="cdHours" class="text-lg font-extrabold leading-tight">0</div>
                        <div class="text-[10px] font-semibold uppercase">Hours</div>
                    </div>
                    <div class="bg-white/20 rounded-xl py-1.5 px-1">
                        <div id="cdMins" class="text-lg font-extrabold leading-tight">0</div>
                        <div class="text-[10px] font-semibold uppercase">Mins</div>
                    </div>
                    <div class="bg-white/20 rounded-xl py-1.5 px-1">
                        <div id="cdSecs" class="text-lg font-extrabold leading-tight">0</div>
                        <div class="text-[10px] font-semibold uppercase">Secs</div>
                    </div>
                </div>
            </div>

            <!-- Official Keepsake Date Pass -->
            <div class="w-full bg-gradient-to-b from-blush-50 to-white border-2 border-blush-200 rounded-2xl p-4 text-left shadow-inner mb-4">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-bold uppercase tracking-widest text-blush-500">
                        🎟️ VIP Romantic Date Pass
                    </span>
                    <span class="text-xs font-bold text-emerald-600 bg-emerald-100 px-2.5 py-0.5 rounded-full">
                        CONFIRMED ✓
                    </span>
                </div>

                <div class="space-y-2 text-sm">
                    <div class="flex justify-between items-center">
                        <span class="text-gray-500 font-semibold">📅 Date &amp; Time:</span>
                        <span id="summaryDate" class="font-bold text-gray-800 text-right">--</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-500 font-semibold">✨ Activity:</span>
                        <span id="summaryActivity" class="font-bold text-blush-600 text-right">--</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-500 font-semibold">👗 Dress Code:</span>
                        <span id="summaryVibe" class="font-bold text-gray-800 text-right">--</span>
                    </div>
                    <div id="summaryCouponsRow" class="pt-1">
                        <span class="text-gray-500 font-semibold block text-xs mb-1">🎁 Claimed Love Coupons:</span>
                        <div id="summaryCoupons" class="flex flex-wrap gap-1.5"></div>
                    </div>
                    <div id="summaryWishRow" class="hidden pt-1">
                        <span class="text-gray-500 font-semibold block text-xs">💌 Special Note:</span>
                        <span id="summaryWish" class="font-bold text-gray-700 italic text-xs">--</span>
                    </div>
                </div>

                <div class="ticket-divider my-3"></div>

                <div class="flex items-center justify-between text-xs text-gray-500 font-semibold">
                    <span>Admit: Two Cuties 💕</span>
                    <span>Good for: Unlimited Smiles</span>
                </div>
            </div>

            <!-- Action Buttons to Send Back to You -->
            <div class="w-full space-y-2.5">
                <a
                    id="whatsappShareBtn"
                    href="#"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="w-full flex items-center justify-center gap-2 bg-[#25D366] hover:bg-[#20bd5a] text-white font-bold text-base py-3.5 px-5 rounded-2xl shadow-md transition-all active:scale-95">
                    <span>Send Link &amp; Choices on WhatsApp 💬</span>
                </a>

                <button
                    type="button"
                    onclick="copyDateDetails()"
                    class="w-full bg-blush-100 hover:bg-blush-200 text-blush-600 font-bold text-sm py-3 px-5 rounded-2xl transition-all active:scale-95 cursor-pointer">
                    Copy Shareable Link &amp; Details 🔗
                </button>
            </div>
        </section>

    </main>

    <!-- Hidden textarea for reliable clipboard fallback -->
    <textarea id="clipboardHelper" class="sr-only" aria-hidden="true"></textarea>

    <script>
        /**
         * ============================================================================
         * 1. WEB AUDIO API: "SHAPE OF YOU" MARIMBA & DISTINCT CLICK POP SOUND ENGINE
         * ============================================================================
         */
        let audioCtx = null;
        let isMusicPlaying = false;
        let musicLoopTimer = null;
        let stepIndex = 0;

        function initAudioContext() {
            if (!audioCtx) {
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                if (AudioContextClass) {
                    audioCtx = new AudioContextClass();
                }
            }
            if (audioCtx && audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
        }

        // Warm Tropical-House Marimba Tone Generator
        function playMarimbaNote(freq, duration = 0.28, volume = 0.085, pan = 0) {
            if (!audioCtx || !isMusicPlaying || !freq) return;
            const now = audioCtx.currentTime;

            const oscFund = audioCtx.createOscillator();
            const oscHarm = audioCtx.createOscillator();
            const gainFund = audioCtx.createGain();
            const gainHarm = audioCtx.createGain();

            oscFund.type = 'sine';
            oscFund.frequency.setValueAtTime(freq, now);

            oscHarm.type = 'sine';
            oscHarm.frequency.setValueAtTime(freq * 4, now);

            gainFund.gain.setValueAtTime(0.0001, now);
            gainFund.gain.linearRampToValueAtTime(volume, now + 0.008);
            gainFund.gain.exponentialRampToValueAtTime(0.0001, now + duration);

            gainHarm.gain.setValueAtTime(0.0001, now);
            gainHarm.gain.linearRampToValueAtTime(volume * 0.28, now + 0.004);
            gainHarm.gain.exponentialRampToValueAtTime(0.0001, now + 0.045);

            oscFund.connect(gainFund);
            oscHarm.connect(gainHarm);

            if (audioCtx.createStereoPanner) {
                const panner = audioCtx.createStereoPanner();
                panner.pan.setValueAtTime(pan, now);
                gainFund.connect(panner);
                gainHarm.connect(panner);
                panner.connect(audioCtx.destination);
            } else {
                gainFund.connect(audioCtx.destination);
                gainHarm.connect(audioCtx.destination);
            }

            oscFund.start(now);
            oscHarm.start(now);
            oscFund.stop(now + duration + 0.02);
            oscHarm.stop(now + 0.06);
        }

        // Warm Sub-Bass Pulse for "Shape of You" Groove
        function playGrooveBass(freq, duration = 0.45, volume = 0.055) {
            if (!audioCtx || !isMusicPlaying || !freq) return;
            const now = audioCtx.currentTime;
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();

            osc.type = 'triangle';
            osc.frequency.setValueAtTime(freq, now);

            gain.gain.setValueAtTime(0.0001, now);
            gain.gain.linearRampToValueAtTime(volume, now + 0.02);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

            osc.connect(gain);
            gain.connect(audioCtx.destination);

            osc.start(now);
            osc.stop(now + duration + 0.02);
        }

        function playSoftRimClick() {
            if (!audioCtx || !isMusicPlaying) return;
            const now = audioCtx.currentTime;
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(920, now);
            osc.frequency.exponentialRampToValueAtTime(340, now + 0.035);

            gain.gain.setValueAtTime(0.022, now);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.04);

            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.045);
        }

        // Ed Sheeran - "Shape of You" Instrumental Marimba Arrangement (96 BPM -> 16th note = 156ms)
        const SHAPE_OF_YOU_PATTERN = [
            // Bar 1: C#m
            { m: 277.18, b: 138.59, c: 554.37 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 329.63, b: 0,      c: 659.25 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 277.18, b: 0,      c: 554.37, rim: true },
            { m: 0,      b: 0,      c: 0 },
            { m: 277.18, b: 138.59, c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 329.63, b: 0,      c: 659.25 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 277.18, b: 0,      c: 554.37, rim: true },
            { m: 0,      b: 0,      c: 0 },

            // Bar 2: F#m
            { m: 277.18, b: 185.00, c: 554.37 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 329.63, b: 0,      c: 659.25 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 277.18, b: 0,      c: 554.37, rim: true },
            { m: 0,      b: 0,      c: 0 },
            { m: 311.13, b: 185.00, c: 622.25 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 277.18, b: 0,      c: 554.37 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 246.94, b: 0,      c: 493.88, rim: true },
            { m: 0,      b: 0,      c: 0 },

            // Bar 3: A major
            { m: 277.18, b: 220.00, c: 554.37 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 329.63, b: 0,      c: 659.25 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 277.18, b: 0,      c: 554.37, rim: true },
            { m: 0,      b: 0,      c: 0 },
            { m: 277.18, b: 220.00, c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 329.63, b: 0,      c: 659.25 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 277.18, b: 0,      c: 554.37, rim: true },
            { m: 0,      b: 0,      c: 0 },

            // Bar 4: B major
            { m: 277.18, b: 246.94, c: 622.25 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 329.63, b: 0,      c: 659.25 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 277.18, b: 0,      c: 554.37, rim: true },
            { m: 0,      b: 0,      c: 0 },
            { m: 311.13, b: 246.94, c: 622.25 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 277.18, b: 0,      c: 554.37 },
            { m: 0,      b: 0,      c: 0 },
            { m: 0,      b: 0,      c: 0 },
            { m: 246.94, b: 0,      c: 493.88, rim: true },
            { m: 0,      b: 0,      c: 0 }
        ];

        function startRomanticMusic() {
            initAudioContext();
            if (isMusicPlaying) return;
            isMusicPlaying = true;
            stepIndex = 0;
            updateMusicToggleUI();

            const playStep = () => {
                if (!isMusicPlaying) return;
                const current = SHAPE_OF_YOU_PATTERN[stepIndex % SHAPE_OF_YOU_PATTERN.length];
                const barCycle = Math.floor(stepIndex / SHAPE_OF_YOU_PATTERN.length) % 2;

                if (current.m) {
                    playMarimbaNote(current.m, 0.34, 0.085, -0.15);
                }
                if (barCycle === 1 && current.c) {
                    playMarimbaNote(current.c, 0.3, 0.042, 0.22);
                }
                if (current.b) {
                    playGrooveBass(current.b, 0.55, 0.05);
                }
                if (current.rim) {
                    playSoftRimClick();
                }

                stepIndex++;
            };

            playStep();
            musicLoopTimer = setInterval(playStep, 156);
        }

        function stopRomanticMusic() {
            isMusicPlaying = false;
            if (musicLoopTimer) {
                clearInterval(musicLoopTimer);
                musicLoopTimer = null;
            }
            updateMusicToggleUI();
        }

        function toggleMusic() {
            if (isMusicPlaying) {
                stopRomanticMusic();
            } else {
                startRomanticMusic();
            }
        }

        function updateMusicToggleUI() {
            const btn = document.getElementById('musicToggleBtn');
            if (!btn) return;
            if (isMusicPlaying) {
                btn.textContent = '🎵';
                btn.title = 'Mute Shape of You Instrumental';
                btn.classList.add('ring-2', 'ring-blush-400', 'bg-blush-50');
            } else {
                btn.textContent = '🔇';
                btn.title = 'Play Shape of You Instrumental';
                btn.classList.remove('ring-2', 'ring-blush-400', 'bg-blush-50');
            }
        }

        /**
         * DISTINCT CLICK POP SOUND EFFECTS (Web Audio API)
         */
        function playNoPop(dodgeCount = 1) {
            initAudioContext();
            if (!audioCtx) return;
            const now = audioCtx.currentTime;
            const pitchBoost = Math.min(dodgeCount * 18, 260);

            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(340 + pitchBoost, now);
            osc.frequency.exponentialRampToValueAtTime(520 + pitchBoost, now + 0.05);
            osc.frequency.exponentialRampToValueAtTime(190 + pitchBoost * 0.5, now + 0.16);

            gain.gain.setValueAtTime(0.001, now);
            gain.gain.linearRampToValueAtTime(0.14, now + 0.01);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.17);

            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.18);
        }

        function playYesPop() {
            initAudioContext();
            if (!audioCtx) return;
            const notes = [554.37, 659.25, 830.61, 1108.73];
            notes.forEach((freq, idx) => {
                const start = audioCtx.currentTime + idx * 0.065;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(freq * 0.92, start);
                osc.frequency.exponentialRampToValueAtTime(freq, start + 0.04);

                gain.gain.setValueAtTime(0.001, start);
                gain.gain.linearRampToValueAtTime(0.13, start + 0.015);
                gain.gain.exponentialRampToValueAtTime(0.001, start + 0.34);

                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(start);
                osc.stop(start + 0.35);
            });
        }

        function playSelectPop(type = 'default') {
            initAudioContext();
            if (!audioCtx) return;
            const now = audioCtx.currentTime;
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();

            if (type === 'date') {
                osc.type = 'sine';
                osc.frequency.setValueAtTime(480, now);
                osc.frequency.exponentialRampToValueAtTime(860, now + 0.065);
            } else if (type === 'time') {
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(620, now);
                osc.frequency.exponentialRampToValueAtTime(980, now + 0.055);
            } else if (type === 'activity') {
                osc.type = 'sine';
                osc.frequency.setValueAtTime(420, now);
                osc.frequency.exponentialRampToValueAtTime(780, now + 0.08);
            } else if (type === 'vibe') {
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(540, now);
                osc.frequency.exponentialRampToValueAtTime(1040, now + 0.075);
            } else if (type === 'coupon') {
                osc.type = 'sine';
                osc.frequency.setValueAtTime(587.33, now);
                osc.frequency.exponentialRampToValueAtTime(1174.66, now + 0.09);
            } else if (type === 'back') {
                osc.type = 'sine';
                osc.frequency.setValueAtTime(460, now);
                osc.frequency.exponentialRampToValueAtTime(280, now + 0.07);
            } else {
                osc.type = 'sine';
                osc.frequency.setValueAtTime(500, now);
                osc.frequency.exponentialRampToValueAtTime(820, now + 0.07);
            }

            gain.gain.setValueAtTime(0.001, now);
            gain.gain.linearRampToValueAtTime(0.11, now + 0.01);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.11);

            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.12);
        }

        function playContinuePop() {
            initAudioContext();
            if (!audioCtx) return;
            const pair = [554.37, 830.61];
            pair.forEach((freq, idx) => {
                const start = audioCtx.currentTime + idx * 0.06;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq * 0.88, start);
                osc.frequency.exponentialRampToValueAtTime(freq, start + 0.045);

                gain.gain.setValueAtTime(0.001, start);
                gain.gain.linearRampToValueAtTime(0.12, start + 0.012);
                gain.gain.exponentialRampToValueAtTime(0.001, start + 0.16);

                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(start);
                osc.stop(start + 0.17);
            });
        }

        /**
         * ============================================================================
         * 2. STATE & CONFIGURATION
         * ============================================================================
         */
        const YOUR_WHATSAPP_NUMBER = "201001166288";

        let currentScreen = 1;
        let noClickCount = 0;
        let yesFontSize = 18;
        let yesPadY = 14;
        let yesPadX = 32;
        let noBtnIsFloating = false;

        // 22 playful teasing questions whenever she clicks "No"
        const teaseMessages = [
            "Are you sure? 🥺",
            "Really sure?! Think again! 💭",
            "Are you 100% positive? 🧐",
            "Pookie pleaseee... 🥺👉👈",
            "What if I get your favorite snacks? 🍫🍓",
            "Wait—did your finger slip?! 😅",
            "I'll even let you pick the playlist! 🎶",
            "Free dessert is officially included! 🍰✨",
            "Don't break my little heart like this 💔😭",
            "What if I dress extra nice for you? 👔✨",
            "Are you really going to say no to THIS face? 🥺",
            "I'll take cute photos of you all day! 📸💖",
            "Come on, you know you want to! 😉",
            "My mom already approves of our date! 😂💕",
            "I'm running out of places to hide this No button! 🏃‍♂️",
            "Error 404: 'No' is not accepted today 🚫",
            "Look how big the Yes button is getting! 👀",
            "Just one little tap on Yes... please? 🌹",
            "I promise zero boring moments! 🎉",
            "Okay, now you're just teasing me! 😜",
            "Resistance is futile, cutie! 💖",
            "There's literally only one right answer now! 🥰"
        ];

        // Date activity options
        const dateActivities = [
            { id: 'dinner', emoji: '🍝', title: 'Dinner Date', desc: 'Cozy candles & yummy food' },
            { id: 'movie', emoji: '🍿', title: 'Movie Night', desc: 'Snacks, blankets & a great film' },
            { id: 'coffee', emoji: '☕', title: 'Coffee & Walk', desc: 'Sweet drinks & deep talks' },
            { id: 'zoo', emoji: '🦁', title: 'Zoo Adventure', desc: 'Cute animals & fun photos' },
            { id: 'activity', emoji: '🎳', title: 'Fun Activity', desc: 'Bowling, arcade, or mini-golf' },
            { id: 'sunset', emoji: '🌅', title: 'Sunset & Dessert', desc: 'Golden hour views & ice cream' },
            { id: 'picnic', emoji: '🧺', title: 'Cozy Picnic', desc: 'Pastries, fruit & fresh air' },
            { id: 'surprise', emoji: '🎁', title: 'Surprise Me!', desc: 'Leave all the planning to me' }
        ];

        // Dress Code / Vibe options
        const vibeOptions = [
            { id: 'comfy', emoji: '👟', title: 'Comfy & Cozy', desc: 'Hoodies, sneakers & chill' },
            { id: 'casual', emoji: '✨', title: 'Cute & Casual', desc: 'Effortlessly stylish' },
            { id: 'fancy', emoji: '💃', title: 'Dressed to Impress', desc: 'All dressed up for each other' },
            { id: 'youpick', emoji: '😉', title: 'You Pick My Outfit', desc: 'Surprise styling challenge' }
        ];

        // Bonus Date Perks / Love Coupons
        const couponOptions = [
            { id: 'snacks', emoji: '🍰', title: 'Unlimited Snacks & Dessert' },
            { id: 'dj', emoji: '🎶', title: 'Full DJ Privileges on the Ride' },
            { id: 'nophones', emoji: '📵', title: 'No Phones — 100% Attention' },
            { id: 'photos', emoji: '📸', title: 'Personal Photographer & Extra Hugs' },
            { id: 'vip', emoji: '🚗', title: 'Door-to-Door VIP Pickup & Dropoff' }
        ];

        // Quick time presets
        const timePresets = [
            { label: '1:00 PM', value: '13:00' },
            { label: '4:00 PM', value: '16:00' },
            { label: '6:30 PM', value: '18:30' },
            { label: '7:30 PM', value: '19:30' },
            { label: '9:00 PM', value: '21:00' },
            { label: '10:30 PM', value: '22:30' }
        ];

        // Calendar & selection state
        const today = new Date();
        today.setHours(0, 0, 0, 0);
        let viewYear = today.getFullYear();
        let viewMonth = today.getMonth();
        let selectedDate = null;
        let selectedTime = '7:30 PM';
        let selectedActivity = null;
        let selectedVibe = null;
        let selectedCoupons = [];
        let countdownInterval = null;

        /**
         * ============================================================================
         * 3. FLOATING BACKGROUND HEARTS
         * ============================================================================
         */
        function spawnBackgroundHearts() {
            const container = document.getElementById('floatingHeartsBg');
            const hearts = ['💖', '💕', '💗', '💓', '🌸', '✨'];
            for (let i = 0; i < 18; i++) {
                const el = document.createElement('span');
                el.className = 'bg-heart';
                el.textContent = hearts[i % hearts.length];
                el.style.left = `${Math.random() * 96}%`;
                el.style.fontSize = `${14 + Math.random() * 18}px`;
                el.style.animationDuration = `${9 + Math.random() * 10}s`;
                el.style.animationDelay = `${Math.random() * 8}s`;
                container.appendChild(el);
            }
        }

        /**
         * ============================================================================
         * 4. SCREEN 1: RUNAWAY "NO" BUTTON (FULL SCREEN) & UNLIMITED "YES" GROWTH
         * ============================================================================
         */
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const teaseSubtitle = document.getElementById('teaseSubtitle');

        function handleNoClick(e) {
            if (e) e.preventDefault();
            noClickCount++;
            playNoPop(noClickCount);

            // 1. Cycle through the 22 teasing questions
            const msgIndex = (noClickCount - 1) % teaseMessages.length;
            teaseSubtitle.textContent = teaseMessages[msgIndex];
            teaseSubtitle.classList.add('text-blush-600', 'scale-105');
            setTimeout(() => teaseSubtitle.classList.remove('scale-105'), 220);

            // 2. Unlimited growth for the "Yes" button!
            yesFontSize += 5;
            yesPadY += 3;
            yesPadX += 6;
            yesBtn.style.fontSize = `${yesFontSize}px`;
            yesBtn.style.padding = `${yesPadY}px ${yesPadX}px`;

            // 3. Move "No" button randomly anywhere around the entire viewport
            moveNoButtonFullScreen();
        }

        function moveNoButtonFullScreen() {
            if (!noBtnIsFloating) {
                document.body.appendChild(noBtn);
                noBtn.style.position = 'fixed';
                noBtn.style.margin = '0';
                noBtn.style.zIndex = '9999';
                noBtnIsFloating = true;
            }

            const vw = window.innerWidth;
            const vh = window.innerHeight;
            const btnRect = noBtn.getBoundingClientRect();
            const btnW = btnRect.width || 105;
            const btnH = btnRect.height || 50;
            const edgePadding = 16;

            const maxX = Math.max(edgePadding, vw - btnW - edgePadding);
            const maxY = Math.max(edgePadding, vh - btnH - edgePadding);

            const randomX = Math.floor(edgePadding + Math.random() * (maxX - edgePadding));
            const randomY = Math.floor(edgePadding + Math.random() * (maxY - edgePadding));

            noBtn.style.left = `${randomX}px`;
            noBtn.style.top = `${randomY}px`;
        }

        function handleYesClick() {
            playYesPop();
            startRomanticMusic();

            if (noBtnIsFloating) {
                noBtn.style.display = 'none';
            }

            launchConfetti();
            goToScreen(2, true);
        }

        noBtn.addEventListener('click', handleNoClick);
        yesBtn.addEventListener('click', handleYesClick);

        window.addEventListener('resize', () => {
            if (noBtnIsFloating && currentScreen === 1) {
                moveNoButtonFullScreen();
            }
        });

        /**
         * ============================================================================
         * 5. SCREEN 3: CALENDAR & TIME PICKER LOGIC
         * ============================================================================
         */
        const monthNames = [
            "January", "February", "March", "April", "May", "June",
            "July", "August", "September", "October", "November", "December"
        ];

        function formatTime12Hour(time24) {
            if (!time24) return '7:30 PM';
            const [hStr, mStr] = time24.split(':');
            let hours = parseInt(hStr, 10);
            const ampm = hours >= 12 ? 'PM' : 'AM';
            hours = hours % 12;
            hours = hours ? hours : 12;
            return `${hours}:${mStr} ${ampm}`;
        }

        function renderTimePresets() {
            const container = document.getElementById('timePresetsGrid');
            container.innerHTML = '';

            timePresets.forEach(slot => {
                const isSelected = selectedTime === slot.label;
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.textContent = slot.label;
                btn.className = isSelected
                    ? 'py-1.5 px-2 rounded-xl text-xs font-bold bg-blush-500 text-white shadow-sm cursor-pointer transition'
                    : 'py-1.5 px-2 rounded-xl text-xs font-bold bg-blush-50 hover:bg-blush-100 text-blush-600 cursor-pointer transition';

                btn.addEventListener('click', () => {
                    playSelectPop('time');
                    selectedTime = slot.label;
                    document.getElementById('customTimeInput').value = slot.value;
                    renderTimePresets();
                    updateDateTimePreview();
                });

                container.appendChild(btn);
            });
        }

        document.getElementById('customTimeInput').addEventListener('change', (e) => {
            if (!e.target.value) return;
            playSelectPop('time');
            selectedTime = formatTime12Hour(e.target.value);
            renderTimePresets();
            updateDateTimePreview();
        });

        function renderCalendar() {
            const label = document.getElementById('calendarMonthLabel');
            const grid = document.getElementById('calendarDaysGrid');
            label.textContent = `${monthNames[viewMonth]} ${viewYear}`;
            grid.innerHTML = '';

            const firstDayIndex = new Date(viewYear, viewMonth, 1).getDay();
            const daysInMonth = new Date(viewYear, viewMonth + 1, 0).getDate();

            for (let i = 0; i < firstDayIndex; i++) {
                const empty = document.createElement('div');
                grid.appendChild(empty);
            }

            for (let day = 1; day <= daysInMonth; day++) {
                const cellDate = new Date(viewYear, viewMonth, day);
                cellDate.setHours(0, 0, 0, 0);

                const isPast = cellDate < today;
                const isSelected = selectedDate && cellDate.getTime() === selectedDate.getTime();
                const isToday = cellDate.getTime() === today.getTime();

                const btn = document.createElement('button');
                btn.type = 'button';
                btn.textContent = day;

                if (isPast) {
                    btn.disabled = true;
                    btn.className = 'h-9 rounded-xl text-xs font-semibold text-gray-300 cursor-not-allowed';
                } else if (isSelected) {
                    btn.className = 'h-9 rounded-xl text-xs font-bold bg-gradient-to-br from-blush-500 to-pink-500 text-white shadow-md scale-105 transition cursor-pointer';
                } else {
                    btn.className = `h-9 rounded-xl text-xs font-bold transition cursor-pointer ${
                        isToday
                            ? 'bg-blush-100 text-blush-600 ring-1 ring-blush-400 hover:bg-blush-200'
                            : 'text-gray-700 hover:bg-blush-100 hover:text-blush-600'
                    }`;
                    btn.addEventListener('click', () => selectDate(cellDate));
                }

                grid.appendChild(btn);
            }
        }

        function updateDateTimePreview() {
            const preview = document.getElementById('selectedDatePreview');
            const continueBtn = document.getElementById('calendarContinueBtn');

            if (selectedDate) {
                const formatted = selectedDate.toLocaleDateString('en-US', {
                    weekday: 'short',
                    month: 'short',
                    day: 'numeric',
                    year: 'numeric'
                });
                preview.textContent = `Selected: ${formatted} at ${selectedTime} 🥰`;
                continueBtn.disabled = false;
            } else {
                preview.textContent = `Please tap a date on the calendar above 💕`;
                continueBtn.disabled = true;
            }
        }

        function selectDate(dateObj) {
            playSelectPop('date');
            selectedDate = dateObj;
            renderCalendar();
            updateDateTimePreview();
        }

        document.getElementById('prevMonthBtn').addEventListener('click', () => {
            playSelectPop('date');
            if (viewYear === today.getFullYear() && viewMonth === today.getMonth()) return;
            viewMonth--;
            if (viewMonth < 0) {
                viewMonth = 11;
                viewYear--;
            }
            renderCalendar();
        });

        document.getElementById('nextMonthBtn').addEventListener('click', () => {
            playSelectPop('date');
            viewMonth++;
            if (viewMonth > 11) {
                viewMonth = 0;
                viewYear++;
            }
            renderCalendar();
        });

        /**
         * ============================================================================
         * 6. SCREEN 4: DATE ACTIVITY PICKER
         * ============================================================================
         */
        function renderActivities() {
            const grid = document.getElementById('activityGrid');
            grid.innerHTML = '';

            dateActivities.forEach(act => {
                const isSelected = selectedActivity && selectedActivity.id === act.id;
                const card = document.createElement('button');
                card.type = 'button';
                card.className = `p-3 rounded-2xl border-2 text-left transition-all cursor-pointer flex flex-col justify-between ${
                    isSelected
                        ? 'border-blush-500 bg-blush-50 shadow-md scale-[1.02]'
                        : 'border-blush-100 bg-white hover:border-blush-300 hover:bg-blush-50/40'
                }`;

                card.innerHTML = `
                    <div class="flex items-center justify-between mb-1">
                        <span class="text-2xl">${act.emoji}</span>
                        <span class="w-4 h-4 rounded-full border-2 flex items-center justify-center ${
                            isSelected ? 'border-blush-500 bg-blush-500' : 'border-gray-300'
                        }">
                            ${isSelected ? '<span class="w-1.5 h-1.5 rounded-full bg-white"></span>' : ''}
                        </span>
                    </div>
                    <div>
                        <div class="font-bold text-gray-800 text-sm">${act.title}</div>
                        <div class="text-[11px] font-medium text-gray-500 leading-tight mt-0.5">${act.desc}</div>
                    </div>
                `;

                card.addEventListener('click', () => {
                    playSelectPop('activity');
                    selectedActivity = act;
                    renderActivities();
                    document.getElementById('activityContinueBtn').disabled = false;
                });

                grid.appendChild(card);
            });
        }

        /**
         * ============================================================================
         * 7. SCREEN 5: VIBE & DRESS CODE + LOVE COUPONS
         * ============================================================================
         */
        function renderVibes() {
            const grid = document.getElementById('vibeGrid');
            grid.innerHTML = '';

            vibeOptions.forEach(vibe => {
                const isSelected = selectedVibe && selectedVibe.id === vibe.id;
                const card = document.createElement('button');
                card.type = 'button';
                card.className = `p-2.5 rounded-2xl border-2 text-left transition-all cursor-pointer ${
                    isSelected
                        ? 'border-blush-500 bg-blush-50 shadow-sm'
                        : 'border-blush-100 bg-white hover:border-blush-300'
                }`;

                card.innerHTML = `
                    <div class="flex items-center gap-1.5 mb-0.5">
                        <span class="text-lg">${vibe.emoji}</span>
                        <span class="font-bold text-gray-800 text-xs">${vibe.title}</span>
                    </div>
                    <div class="text-[11px] text-gray-500 font-medium leading-tight">${vibe.desc}</div>
                `;

                card.addEventListener('click', () => {
                    playSelectPop('vibe');
                    selectedVibe = vibe;
                    renderVibes();
                    checkStep5Ready();
                });

                grid.appendChild(card);
            });
        }

        function renderCoupons() {
            const grid = document.getElementById('couponGrid');
            const badge = document.getElementById('couponCountBadge');
            badge.textContent = `${selectedCoupons.length} / 2 claimed`;
            grid.innerHTML = '';

            couponOptions.forEach(coupon => {
                const existingIdx = selectedCoupons.findIndex(c => c.id === coupon.id);
                const isSelected = existingIdx > -1;

                const btn = document.createElement('button');
                btn.type = 'button';
                btn.className = `w-full px-3 py-2 rounded-xl border-2 text-left transition-all cursor-pointer flex items-center justify-between ${
                    isSelected
                        ? 'border-blush-500 bg-blush-50 shadow-sm'
                        : 'border-blush-100 bg-white hover:border-blush-300'
                }`;

                btn.innerHTML = `
                    <span class="flex items-center gap-2 text-xs font-bold text-gray-800">
                        <span class="text-base">${coupon.emoji}</span>
                        <span>${coupon.title}</span>
                    </span>
                    <span class="text-[11px] font-bold px-2 py-0.5 rounded-full ${
                        isSelected ? 'bg-blush-500 text-white' : 'bg-blush-100 text-blush-600'
                    }">
                        ${isSelected ? 'Claimed ✓' : '+ Claim'}
                    </span>
                `;

                btn.addEventListener('click', () => {
                    if (existingIdx > -1) {
                        selectedCoupons.splice(existingIdx, 1);
                        playSelectPop('back');
                    } else {
                        if (selectedCoupons.length >= 2) {
                            selectedCoupons.shift();
                        }
                        selectedCoupons.push(coupon);
                        playSelectPop('coupon');
                    }
                    renderCoupons();
                });

                grid.appendChild(btn);
            });
        }

        function checkStep5Ready() {
            document.getElementById('lockInBtn').disabled = !selectedVibe;
        }

        /**
         * ============================================================================
         * 8. SCREEN NAVIGATION, LIVE COUNTDOWN & FINAL DATE LOCK-IN
         * ============================================================================
         */
        function goToScreen(screenNum, skipPop = false) {
            if (!skipPop) {
                if (screenNum < currentScreen) {
                    playSelectPop('back');
                } else {
                    playContinuePop();
                }
            }
            currentScreen = screenNum;
            document.querySelectorAll('.screen').forEach(sec => {
                sec.classList.remove('active');
            });
            const target = document.getElementById(`screen${screenNum}`);
            if (target) target.classList.add('active');
        }

        let finalShareMessage = "";

        function startLiveCountdown(targetDateObj, time24Str) {
            if (countdownInterval) clearInterval(countdownInterval);

            const [hoursStr, minsStr] = (time24Str || '19:30').split(':');
            const target = new Date(targetDateObj);
            target.setHours(parseInt(hoursStr, 10), parseInt(minsStr, 10), 0, 0);

            const updateTick = () => {
                const now = new Date();
                const diff = target.getTime() - now.getTime();

                if (diff <= 0) {
                    document.getElementById('cdDays').textContent = '0';
                    document.getElementById('cdHours').textContent = '0';
                    document.getElementById('cdMins').textContent = '0';
                    document.getElementById('cdSecs').textContent = '0';
                    return;
                }

                const days = Math.floor(diff / (1000 * 60 * 60 * 24));
                const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
                const mins = Math.floor((diff / (1000 * 60)) % 60);
                const secs = Math.floor((diff / 1000) % 60);

                document.getElementById('cdDays').textContent = days;
                document.getElementById('cdHours').textContent = hours;
                document.getElementById('cdMins').textContent = mins;
                document.getElementById('cdSecs').textContent = secs;
            };

            updateTick();
            countdownInterval = setInterval(updateTick, 1000);
        }

        function lockInDate() {
            if (!selectedDate || !selectedTime || !selectedActivity || !selectedVibe) return;
            playYesPop();

            const wishText = document.getElementById('wishInput').value.trim();
            const customTimeVal = document.getElementById('customTimeInput').value || '19:30';

            const formattedDate = selectedDate.toLocaleDateString('en-US', {
                weekday: 'long',
                month: 'long',
                day: 'numeric',
                year: 'numeric'
            });

            const fullDateTimeStr = `${formattedDate} at ${selectedTime}`;
            const activityStr = `${selectedActivity.emoji} ${selectedActivity.title}`;
            const vibeStr = `${selectedVibe.emoji} ${selectedVibe.title}`;

            document.getElementById('summaryDate').textContent = fullDateTimeStr;
            document.getElementById('summaryActivity').textContent = activityStr;
            document.getElementById('summaryVibe').textContent = vibeStr;

            // Render Claimed Love Coupons on Ticket
            const couponsContainer = document.getElementById('summaryCoupons');
            couponsContainer.innerHTML = '';
            if (selectedCoupons.length > 0) {
                selectedCoupons.forEach(c => {
                    const tag = document.createElement('span');
                    tag.className = 'inline-block bg-blush-100 text-blush-600 text-[11px] font-bold px-2.5 py-0.5 rounded-full';
                    tag.textContent = `${c.emoji} ${c.title}`;
                    couponsContainer.appendChild(tag);
                });
            } else {
                const tag = document.createElement('span');
                tag.className = 'inline-block bg-gray-100 text-gray-600 text-[11px] font-bold px-2.5 py-0.5 rounded-full';
                tag.textContent = '💖 Surprise me with everything!';
                couponsContainer.appendChild(tag);
            }

            const wishRow = document.getElementById('summaryWishRow');
            if (wishText) {
                wishRow.classList.remove('hidden');
                document.getElementById('summaryWish').textContent = `"${wishText}"`;
            } else {
                wishRow.classList.add('hidden');
            }

            // Encode all her choices into a shareable URL
            const shareUrl = buildShareableLink(selectedDate, customTimeVal, selectedTime, selectedActivity.id, selectedVibe.id, selectedCoupons.map(c => c.id), wishText);

            // Build formatted WhatsApp share message including the link
            const couponListText = selectedCoupons.length > 0
                ? selectedCoupons.map(c => `${c.emoji} ${c.title}`).join(', ')
                : 'None selected';

            finalShareMessage =
                `It's a Date! 💖🥰\n` +
                `📅 When: ${fullDateTimeStr}\n` +
                `✨ Plan: ${activityStr}\n` +
                `👗 Vibe: ${vibeStr}\n` +
                `🎁 Perks: ${couponListText}` +
                (wishText ? `\n💌 Note: ${wishText}` : '') +
                `\n\n🎟️ View my Date Pass:\n${shareUrl}`;

            const whatsappUrl = `https://wa.me/${YOUR_WHATSAPP_NUMBER}?text=${encodeURIComponent(finalShareMessage)}`;
            document.getElementById('whatsappShareBtn').href = whatsappUrl;

            startLiveCountdown(selectedDate, customTimeVal);
            goToScreen(6, true);
            launchConfetti();
        }

        function buildShareableLink(dateObj, time24, timeLabel, actId, vibeId, couponIds, wish) {
            const url = new URL(window.location.href.split('?')[0]);
            const yyyy = dateObj.getFullYear();
            const mm = String(dateObj.getMonth() + 1).padStart(2, '0');
            const dd = String(dateObj.getDate()).padStart(2, '0');

            url.searchParams.set('date', `${yyyy}-${mm}-${dd}`);
            url.searchParams.set('t24', time24);
            url.searchParams.set('time', timeLabel);
            url.searchParams.set('act', actId);
            url.searchParams.set('vibe', vibeId);
            if (couponIds.length > 0) {
                url.searchParams.set('coupons', couponIds.join(','));
            }
            if (wish) {
                url.searchParams.set('wish', wish);
            }
            return url.toString();
        }

        function loadSharedChoicesFromUrl() {
            const params = new URLSearchParams(window.location.search);
            const dateParam = params.get('date');
            const actParam = params.get('act');
            const vibeParam = params.get('vibe');

            if (!dateParam || !actParam || !vibeParam) return false;

            const [y, m, d] = dateParam.split('-').map(Number);
            if (!y || !m || !d) return false;

            selectedDate = new Date(y, m - 1, d);
            selectedDate.setHours(0, 0, 0, 0);

            const t24 = params.get('t24') || '19:30';
            selectedTime = params.get('time') || formatTime12Hour(t24);
            document.getElementById('customTimeInput').value = t24;

            selectedActivity = dateActivities.find(a => a.id === actParam) || dateActivities[0];
            selectedVibe = vibeOptions.find(v => v.id === vibeParam) || vibeOptions[0];

            const couponsParam = params.get('coupons');
            if (couponsParam) {
                const ids = couponsParam.split(',');
                selectedCoupons = couponOptions.filter(c => ids.includes(c.id));
            }

            const wishParam = params.get('wish');
            if (wishParam) {
                document.getElementById('wishInput').value = wishParam;
            }

            lockInDate();
            return true;
        }

        function copyDateDetails() {
            playContinuePop();
            const helper = document.getElementById('clipboardHelper');
            helper.value = finalShareMessage;
            helper.select();
            helper.setSelectionRange(0, 99999);
            try {
                document.execCommand('copy');
                showToast("Date details copied! Now paste & send it to me 💖");
            } catch (err) {
                showToast("Tap the WhatsApp button above to send! 💬");
            }
        }

        function showToast(msg) {
            const toast = document.getElementById('toastBox');
            toast.textContent = msg;
            toast.classList.remove('hidden');
            setTimeout(() => {
                toast.classList.add('hidden');
            }, 3000);
        }

        /**
         * ============================================================================
         * 9. HEART & SPARKLE CONFETTI CELEBRATION
         * ============================================================================
         */
        function launchConfetti() {
            const canvas = document.getElementById('confettiCanvas');
            const ctx = canvas.getContext('2d');
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;

            const colors = ['#f43f6e', '#fb7194', '#fda4ba', '#facc15', '#ec4899', '#a855f7'];
            const particles = [];

            for (let i = 0; i < 85; i++) {
                particles.push({
                    x: canvas.width / 2 + (Math.random() - 0.5) * 160,
                    y: canvas.height / 2,
                    vx: (Math.random() - 0.5) * 14,
                    vy: -Math.random() * 14 - 4,
                    size: 6 + Math.random() * 7,
                    color: colors[Math.floor(Math.random() * colors.length)],
                    rotation: Math.random() * 360,
                    rotSpeed: (Math.random() - 0.5) * 10,
                    isHeart: Math.random() > 0.35
                });
            }

            let frame = 0;
            function animateConfetti() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                frame++;

                particles.forEach(p => {
                    p.x += p.vx;
                    p.y += p.vy;
                    p.vy += 0.38;
                    p.rotation += p.rotSpeed;

                    ctx.save();
                    ctx.translate(p.x, p.y);
                    ctx.rotate((p.rotation * Math.PI) / 180);
                    ctx.fillStyle = p.color;

                    if (p.isHeart) {
                        const s = p.size * 0.65;
                        ctx.beginPath();
                        ctx.moveTo(0, s);
                        ctx.bezierCurveTo(-s * 1.5, -s * 0.4, -s * 0.5, -s * 1.5, 0, -s * 0.5);
                        ctx.bezierCurveTo(s * 0.5, -s * 1.5, s * 1.5, -s * 0.4, 0, s);
                        ctx.fill();
                    } else {
                        ctx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size * 0.6);
                    }
                    ctx.restore();
                });

                if (frame < 120) {
                    requestAnimationFrame(animateConfetti);
                } else {
                    ctx.clearRect(0, 0, canvas.width, canvas.height);
                }
            }

            animateConfetti();
        }

        // Initialize app on load
        window.addEventListener('DOMContentLoaded', () => {
            spawnBackgroundHearts();
            renderCalendar();
            renderTimePresets();
            renderActivities();
            renderVibes();
            renderCoupons();
            loadSharedChoicesFromUrl();
        });
    </script>
</body>
</html>
