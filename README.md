<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Adding Integers Adventure</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            overflow: hidden;
        }
        .slide {
            transition: transform 0.5s ease-in-out;
        }
        .number-line-dot {
            transition: all 0.3s ease-in-out;
        }
        .btn-glow {
            box-shadow: 0 0 5px #a78bfa, 0 0 10px #a78bfa, 0 0 15px #a78bfa;
        }
        .feedback-popup {
            animation: fadeIn 0.3s ease-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.8); }
            to { opacity: 1; transform: scale(1); }
        }
    </style>
</head>
<body class="bg-gray-900 text-white flex items-center justify-center h-screen">

    <div class="w-full max-w-4xl h-[90vh] max-h-[700px] bg-gray-800 rounded-2xl shadow-2xl overflow-hidden relative border-4 border-violet-500/50">
        <!-- Slides Container -->
        <div id="slides-container" class="flex w-full h-full">

            <!-- Slide 1: Title -->
            <div id="slide-1" class="slide w-full h-full flex-shrink-0 flex flex-col items-center justify-center text-center p-8 bg-gradient-to-br from-gray-900 to-slate-800">
                <h1 class="text-5xl md:text-7xl font-black tracking-tighter bg-clip-text text-transparent bg-gradient-to-r from-violet-400 to-pink-500">Integer Addition Unlocked ✨</h1>
                <p class="mt-4 text-xl text-gray-300">No cap, you're about to level up your math game. fr.</p>
                <button onclick="goToSlide(2)" class="mt-8 px-8 py-4 bg-violet-600 text-white font-bold text-lg rounded-xl hover:bg-violet-700 transition-transform transform hover:scale-105 btn-glow">Let's Go!</button>
            </div>

            <!-- Slide 2: Number Line Basics -->
            <div id="slide-2" class="slide w-full h-full flex-shrink-0 flex flex-col items-center justify-center p-8 bg-gradient-to-br from-gray-900 to-slate-800 absolute top-0 left-0 transform translate-x-full">
                <h2 class="text-3xl md:text-4xl font-bold">The Vibe: Number Line 101</h2>
                <p class="mt-2 text-gray-400">Think of it like a map for numbers.</p>
                <div class="w-full mt-8 p-4 bg-gray-700/50 rounded-lg">
                    <p class="text-lg"><span class="font-bold text-cyan-400">0</span> is the main character, right in the middle.</p>
                    <p class="text-lg mt-2">Positive numbers? They glow up to the <span class="font-bold text-emerald-400">right</span>.</p>
                    <p class="text-lg mt-2">Negative numbers? They slide to the <span class="font-bold text-amber-400">left</span>.</p>
                </div>
                 <!-- Number Line SVG for Slide 2 -->
                <div class="mt-8 w-full px-4">
                    <svg id="interactive-line" viewBox="-11 0 22 4" class="w-full">
                        <line x1="-10.5" y1="2" x2="10.5" y2="2" stroke="white" stroke-width="0.1"/>
                        <!-- Ticks and Numbers -->
                        <g id="ticks-and-numbers-slide2"></g>
                        <!-- Interactive Dot -->
                        <circle id="interactive-dot" cx="0" cy="2" r="0.4" class="fill-violet-400 number-line-dot" />
                    </svg>
                </div>
                <p class="mt-4 text-gray-400">Click a number below to see the dot move!</p>
                <div class="mt-4 flex flex-wrap gap-2 justify-center">
                    <button onclick="moveDot(4)" class="px-4 py-2 bg-gray-700 rounded-lg hover:bg-violet-600 transition">4</button>
                    <button onclick="moveDot(-3)" class="px-4 py-2 bg-gray-700 rounded-lg hover:bg-violet-600 transition">-3</button>
                    <button onclick="moveDot(-8)" class="px-4 py-2 bg-gray-700 rounded-lg hover:bg-violet-600 transition">-8</button>
                    <button onclick="moveDot(6)" class="px-4 py-2 bg-gray-700 rounded-lg hover:bg-violet-600 transition">6</button>
                </div>
            </div>

            <!-- Slide 3: How To Add -->
            <div id="slide-3" class="slide w-full h-full flex-shrink-0 flex flex-col items-center justify-around p-8 bg-gradient-to-br from-gray-900 to-slate-800 absolute top-0 left-0 transform translate-x-full">
                <h2 class="text-3xl md:text-4xl font-bold">The Game Plan 🎮</h2>
                <div class="w-full space-y-4">
                    <div class="bg-gray-700/50 p-4 rounded-xl">
                        <h3 class="text-xl font-bold text-violet-300">Step 1: Find your starting spot.</h3>
                        <p class="text-gray-400">This is your first number. Easy.</p>
                    </div>
                    <div class="bg-gray-700/50 p-4 rounded-xl">
                        <h3 class="text-xl font-bold text-violet-300">Step 2: Check the second number's vibe.</h3>
                        <p class="text-emerald-400 mt-2"><span class="font-bold">Positive number?</span> You're moving forward (to the right).</p>
                        <p class="text-amber-400 mt-1"><span class="font-bold">Negative number?</span> You're taking a step back (to the left).</p>
                    </div>
                </div>
                <div class="text-center bg-black/30 p-4 rounded-lg">
                    <p class="text-lg">Example: <code class="text-2xl font-bold text-cyan-400">3 + (-5)</code></p>
                    <p class="mt-2">You start at 3, then move 5 steps to the left.</p>
                </div>
            </div>

            <!-- Slide 4: Guided Practice -->
            <div id="slide-4" class="slide w-full h-full flex-shrink-0 flex flex-col items-center justify-center p-8 bg-gradient-to-br from-gray-900 to-slate-800 absolute top-0 left-0 transform translate-x-full">
                <h2 class="text-3xl md:text-4xl font-bold">Let's Walk Through It</h2>
                <p class="text-2xl font-bold my-4 text-cyan-400" id="guided-problem">-2 + 6 = ?</p>
                <div class="w-full px-4">
                    <svg id="guided-line" viewBox="-11 0 22 5" class="w-full">
                        <line x1="-10.5" y1="2" x2="10.5" y2="2" stroke="white" stroke-width="0.1"/>
                        <g id="ticks-and-numbers-slide4"></g>
                         <!-- Movement Arc -->
                        <path id="guided-arc" d="M -2 1.5 A 4 4 0 0 1 4 1.5" stroke="white" stroke-width="0.15" stroke-dasharray="0.3 0.3" fill="none" opacity="0"/>
                        <!-- Character/Dot -->
                        <text id="guided-char" x="-2" y="2.8" font-size="1.5" text-anchor="middle">🚀</text>
                    </svg>
                </div>
                 <div class="mt-4 flex gap-4">
                    <button id="guided-step-1" onclick="runGuidedStep(1)" class="px-6 py-3 bg-gray-700 rounded-lg hover:bg-violet-600 transition">Step 1</button>
                    <button id="guided-step-2" onclick="runGuidedStep(2)" class="px-6 py-3 bg-gray-700 rounded-lg hover:bg-violet-600 transition opacity-50" disabled>Step 2</button>
                </div>
                <div id="guided-feedback" class="mt-4 text-xl font-bold text-emerald-400 h-8"></div>
            </div>

            <!-- Slide 5: Interactive Quiz -->
            <div id="slide-5" class="slide w-full h-full flex-shrink-0 flex flex-col items-center justify-center p-8 bg-gradient-to-br from-gray-900 to-slate-800 absolute top-0 left-0 transform translate-x-full">
                 <h2 class="text-3xl md:text-4xl font-bold">Your Turn! 🧠</h2>
                 <p class="text-2xl font-bold my-4 text-cyan-400" id="quiz-problem">5 + (-7) = ?</p>
                 <div class="w-full px-4">
                    <svg id="quiz-line" viewBox="-11 0 22 4" class="w-full">
                        <line x1="-10.5" y1="2" x2="10.5" y2="2" stroke="white" stroke-width="0.1"/>
                        <g id="ticks-and-numbers-slide5"></g>
                        <!-- Clickable areas -->
                        <g id="quiz-clickable-areas"></g>
                    </svg>
                 </div>
                 <p class="mt-4 text-gray-400">Click the right answer on the number line!</p>
                 <button onclick="generateNewProblem()" class="mt-8 px-8 py-3 bg-violet-600 text-white font-bold rounded-xl hover:bg-violet-700 transition-transform transform hover:scale-105">New Problem</button>
            </div>

        </div>

        <!-- Navigation -->
        <button onclick="prevSlide()" class="absolute left-4 top-1/2 -translate-y-1/2 text-4xl text-white/50 hover:text-white transition">‹</button>
        <button onclick="nextSlide()" class="absolute right-4 top-1/2 -translate-y-1/2 text-4xl text-white/50 hover:text-white transition">›</button>

        <!-- Feedback Popup -->
        <div id="feedback-popup" class="hidden absolute inset-0 bg-black/70 items-center justify-center text-center p-8 feedback-popup">
            <div>
                <p id="feedback-text" class="text-6xl font-black"></p>
                <p id="feedback-emoji" class="text-8xl mt-4"></p>
            </div>
        </div>
    </div>

<script>
    let currentSlide = 1;
    const totalSlides = 5;
    const slidesContainer = document.getElementById('slides-container');

    // --- Slide Navigation ---
    function goToSlide(slideNumber) {
        if (slideNumber < 1 || slideNumber > totalSlides) return;
        currentSlide = slideNumber;
        const offset = -(currentSlide - 1) * 100;
        slidesContainer.style.transform = `translateX(${offset}%)`;
        
        // Reset animations/states when navigating
        if (currentSlide === 4) resetGuidedPractice();
        if (currentSlide === 5) generateNewProblem();
    }

    function nextSlide() {
        if (currentSlide < totalSlides) {
            goToSlide(currentSlide + 1);
        }
    }

    function prevSlide() {
        if (currentSlide > 1) {
            goToSlide(currentSlide - 1);
        }
    }
    
    // --- Number Line Generation ---
    function generateNumberLine(svgId, from = -10, to = 10) {
        const svg = document.getElementById(svgId);
        if (!svg) return;
        
        for (let i = from; i <= to; i++) {
            // Tick mark
            const tick = document.createElementNS("http://www.w3.org/2000/svg", "line");
            tick.setAttribute("x1", i);
            tick.setAttribute("y1", 1.7);
            tick.setAttribute("x2", i);
            tick.setAttribute("y2", 2.3);
            tick.setAttribute("stroke", "white");
            tick.setAttribute("stroke-width", "0.1");
            svg.appendChild(tick);

            // Number label
            const text = document.createElementNS("http://www.w3.org/2000/svg", "text");
            text.setAttribute("x", i);
            text.setAttribute("y", 1.2);
            text.setAttribute("font-size", "0.8");
            text.setAttribute("fill", "white");
            text.setAttribute("text-anchor", "middle");
            text.textContent = i;
            svg.appendChild(text);
        }
    }

    // --- Slide 2 Logic ---
    const interactiveDot = document.getElementById('interactive-dot');
    function moveDot(position) {
        interactiveDot.setAttribute('cx', position);
    }
    
    // --- Slide 4 Logic (Guided Practice) ---
    const guidedChar = document.getElementById('guided-char');
    const guidedArc = document.getElementById('guided-arc');
    const guidedFeedback = document.getElementById('guided-feedback');
    const guidedStep1Btn = document.getElementById('guided-step-1');
    const guidedStep2Btn = document.getElementById('guided-step-2');

    function resetGuidedPractice() {
        guidedChar.setAttribute('x', '-2');
        guidedChar.style.transition = 'none';
        
        guidedArc.setAttribute('d', `M -2 1.5 A 4 4 0 0 1 4 1.5`);
        guidedArc.style.opacity = '0';

        guidedStep1Btn.disabled = false;
        guidedStep1Btn.classList.remove('opacity-50');
        guidedStep2Btn.disabled = true;
        guidedStep2Btn.classList.add('opacity-50');
        
        guidedFeedback.textContent = '';
    }

    function runGuidedStep(step) {
        if (step === 1) {
            guidedChar.style.transition = 'all 0.5s ease-in-out';
            guidedChar.setAttribute('x', '-2');
            guidedFeedback.textContent = 'Started at -2. Bet.';
            guidedStep1Btn.disabled = true;
            guidedStep1Btn.classList.add('opacity-50');
            guidedStep2Btn.disabled = false;
            guidedStep2Btn.classList.remove('opacity-50');
        }
        if (step === 2) {
            guidedArc.style.transition = 'opacity 0.5s linear';
            guidedArc.style.opacity = '1';
            setTimeout(() => {
                guidedChar.style.transition = 'all 1s ease-in-out';
                guidedChar.setAttribute('x', '4');
            }, 200);
            
            setTimeout(() => {
                 guidedFeedback.textContent = '-2 + 6 = 4. You ate! 💅';
            }, 1200);

            guidedStep2Btn.disabled = true;
            guidedStep2Btn.classList.add('opacity-50');
        }
    }

    // --- Slide 5 Logic (Quiz) ---
    const quizProblemEl = document.getElementById('quiz-problem');
    const quizClickableAreas = document.getElementById('quiz-clickable-areas');
    let quizAnswer;

    function generateNewProblem() {
        const num1 = Math.floor(Math.random() * 11) - 5; // -5 to 5
        let num2 = Math.floor(Math.random() * 11) - 5; // -5 to 5
        
        // Ensure the answer is within the number line bounds
        while(num1 + num2 > 10 || num1 + num2 < -10) {
            num2 = Math.floor(Math.random() * 11) - 5;
        }

        quizAnswer = num1 + num2;

        const sign = num2 >= 0 ? '+' : '';
        quizProblemEl.textContent = `${num1} + (${num2}) = ?`;

        setupClickableAreas();
    }
    
    function setupClickableAreas() {
        quizClickableAreas.innerHTML = '';
        for (let i = -10; i <= 10; i++) {
            const rect = document.createElementNS("http://www.w3.org/2000/svg", "rect");
            rect.setAttribute("x", i - 0.5);
            rect.setAttribute("y", 0);
            rect.setAttribute("width", 1);
            rect.setAttribute("height", 4);
            rect.setAttribute("fill", "transparent");
            rect.style.cursor = "pointer";
            rect.onclick = () => checkAnswer(i);
            quizClickableAreas.appendChild(rect);
        }
    }

    function checkAnswer(userAnswer) {
        if (userAnswer === quizAnswer) {
            showFeedback("Slay!", "👑", true);
        } else {
            showFeedback("Big Yikes", "💀", false);
        }
    }

    // --- Feedback Popup ---
    const feedbackPopup = document.getElementById('feedback-popup');
    const feedbackText = document.getElementById('feedback-text');
    const feedbackEmoji = document.getElementById('feedback-emoji');

    function showFeedback(text, emoji, isCorrect) {
        feedbackText.textContent = text;
        feedbackEmoji.textContent = emoji;
        feedbackPopup.classList.remove('hidden');
        feedbackPopup.classList.add('flex');

        setTimeout(() => {
            feedbackPopup.classList.remove('flex');
            feedbackPopup.classList.add('hidden');
            if(isCorrect) {
                generateNewProblem();
            }
        }, 1500);
    }


    // --- Initialization ---
    document.addEventListener('DOMContentLoaded', () => {
        // Generate number lines for all relevant slides
        generateNumberLine('ticks-and-numbers-slide2');
        
        const g4 = document.getElementById('ticks-and-numbers-slide4');
        g4.innerHTML = '';
        generateNumberLine('ticks-and-numbers-slide4');
        
        const g5 = document.getElementById('ticks-and-numbers-slide5');
        g5.innerHTML = '';
        generateNumberLine('ticks-and-numbers-slide5');

        // Setup first quiz problem
        generateNewProblem();

        // Initial slide setup
        goToSlide(1);
    });

</script>
</body>
</html>
