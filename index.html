<!DOCTYPE html>  
<html lang="kmr" dir="rtl">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>ڕۆژا ژدایکبونێ پیرۆز بیت پەریناز</title>  
    <link href="https://fonts.googleapis.com/css2?family=Noto+Naskh+Arabic:wght@400;600;700&display=swap" rel="stylesheet">  
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>  
    <style>  
        :root {  
            --bg-color: #fdfbf7;  
            --primary: #d97706;  
            --primary-hover: #b45309;  
            --text-dark: #292524;  
            --text-muted: #78716c;  
            --card-bg: #ffffff;  
            --border-color: #f3f4f6;  
            --accent: #ec4899;  
        }  
  
        * {  
            box-sizing: border-box;  
            margin: 0;  
            padding: 0;  
            font-family: 'Noto Naskh Arabic', serif, Tahoma, sans-serif;  
        }  
  
        body {  
            background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);  
            min-height: 100vh;  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            padding: 20px;  
            color: var(--text-dark);  
            overflow-x: hidden;  
        }  
  
        .container {  
            width: 100%;  
            max-width: 500px;  
            text-align: center;  
        }  
  
        /* Envelope Styles */  
        .envelope-wrapper {  
            cursor: pointer;  
            perspective: 1000px;  
            margin-bottom: 20px;  
            display: inline-block;  
            width: 100%;  
        }  
  
        .envelope {  
            width: 280px;  
            height: 180px;  
            background: #f59e0b;  
            margin: 0 auto;  
            position: relative;  
            border-radius: 8px;  
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);  
            transition: transform 0.4s ease;  
        }  
  
        .envelope:hover {  
            transform: translateY(-5px);  
        }  
  
        .envelope::before {  
            content: '';  
            position: absolute;  
            top: 0;  
            right: 0;  
            border-left: 140px solid transparent;  
            border-right: 140px solid transparent;  
            border-top: 100px solid #d97706;  
            transform-origin: top;  
            transition: transform 0.4s ease;  
            z-index: 2;  
        }  
  
        .envelope-text {  
            position: absolute;  
            bottom: 20px;  
            width: 100%;  
            color: white;  
            font-weight: bold;  
            font-size: 1.2rem;  
            z-index: 1;  
        }  
  
        /* Card Container */  
        .card {  
            background: var(--card-bg);  
            border-radius: 20px;  
            padding: 30px 20px;  
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);  
            display: none;  
            animation: fadeIn 0.8s ease forwards;  
            position: relative;  
        }  
  
        @keyframes fadeIn {  
            from { opacity: 0; transform: translateY(20px); }  
            to { opacity: 1; transform: translateY(0); }  
        }  
  
        .svg-icon {  
            width: 120px;  
            height: 120px;  
            margin: 0 auto 15px auto;  
        }  
  
        h1 {  
            color: var(--primary);  
            font-size: 1.8rem;  
            margin-bottom: 15px;  
        }  
  
        p {  
            color: var(--text-dark);  
            font-size: 1.1rem;  
            line-height: 1.8;  
            margin-bottom: 25px;  
            min-height: 80px;  
        }  
  
        .controls {  
            display: flex;  
            justify-content: space-between;  
            align-items: center;  
            gap: 10px;  
        }  
  
        button {  
            background-color: var(--primary);  
            color: white;  
            border: none;  
            padding: 10px 20px;  
            border-radius: 12px;  
            font-size: 1rem;  
            cursor: pointer;  
            transition: background 0.2s ease;  
            font-weight: 600;  
        }  
  
        button:hover {  
            background-color: var(--primary-hover);  
        }  
  
        button:disabled {  
            background-color: #d6d3d1;  
            cursor: not-allowed;  
        }  
  
        .step-indicator {  
            font-size: 0.9rem;  
            color: var(--text-muted);  
            font-weight: 600;  
        }  
  
        .music-btn {  
            position: fixed;  
            top: 15px;  
            left: 15px;  
            background: white;  
            color: var(--text-dark);  
            border: 1px solid #e7e5e4;  
            padding: 8px 15px;  
            border-radius: 20px;  
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);  
            font-size: 0.85rem;  
            display: flex;  
            align-items: center;  
            gap: 5px;  
            z-index: 10;  
        }  
    </style>  
</head>  
<body>  
  
    <button class="music-btn" id="musicToggle">🔊 مۆسیقا: چالاکە</button>  
  
    <div class="container">  
        <!-- Envelope Screen -->  
        <div class="envelope-wrapper" id="envelopeWrapper">  
            <div class="envelope">  
                <div class="envelope-text">بۆ: پەریناز 💌<br><small style="font-size: 0.8rem; font-weight: normal;">(داگرە بۆ ڤەکرنێ)</small></div>  
            </div>  
        </div>  
  
        <!-- Birthday Card Content -->  
        <div class="card" id="birthdayCard">  
            <div class="svg-icon" id="cardIcon"></div>  
            <h1 id="cardTitle">پیرۆزباهی</h1>  
            <p id="cardMessage">پەیام دێ ل ڤێرە دیار بیت...</p>  
              
            <div class="controls">  
                <button id="prevBtn" onclick="changeSlide(-1)">پاشڤە</button>  
                <span class="step-indicator" id="stepIndicator">1 / 4</span>  
                <button id="nextBtn" onclick="changeSlide(1)">پێشڤە</button>  
            </div>  
        </div>  
    </div>  
  
    <script>  
        // Content Data  
        const slides = [  
            {  
                title: "ڕۆژا ژدایکبونێ پیرۆز بیت! 🎉",  
                message: "ژ دل و گیان ڕۆژا ژدایکبونا تە پیرۆز دکەم پەریناز گیان. هیڤیدارم ئەڤ ساڵە ببیتە دەستپێکا هەمی خۆشی و سەرکەفتنێن ژیانا تە.",  
                icon: `<svg viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">  
                    <path d="M50 15L60 35H82L64 48L71 70L50 56L29 70L36 48L18 35H40L50 15Z" fill="#f59e0b" stroke="#d97706" stroke-width="3"/>  
                </svg>`  
            },  
            {  
                title: "هەر ساڵ ب خۆشی 🌸",  
                message: "بۆ پەرینازێ تەندروستیا باش، تەمەندرێژی و شادیا بەردەوام دخوازم. هیڤیدارم هەمیشە کەنی ل سەر لێڤێن تە بیت.",  
                icon: `<svg viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">  
                    <circle cx="50" cy="50" r="25" fill="#ec4899"/>  
                    <circle cx="50" cy="20" r="12" fill="#f472b6"/>  
                    <circle cx="50" cy="80" r="12" fill="#f472b6"/>  
                    <circle cx="20" cy="50" r="12" fill="#f472b6"/>  
                    <circle cx="80" cy="50" r="12" fill="#f472b6"/>  
                    <circle cx="50" cy="50" r="10" fill="#fef08a"/>  
                </svg>`  
            },  
            {  
                title: "خۆشترین هیڤی 🎂",  
                message: "هیڤیدارم هەمی ئارەزوو و ئارمانجێن تە د ڤێ ساڵا نووی دا بجهـ بهێن و هەمیشە دەورۆبەێن تە تژی کەسێن دلخۆشکەر بن.",  
                icon: `<svg viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">  
                    <rect x="25" y="45" width="50" height="40" rx="5" fill="#fb7185"/>  
                    <rect x="20" y="40" width="60" height="10" rx="3" fill="#f43f5e"/>  
                    <path d="M45 25C45 25 50 15 50 25C50 35 45 40 45 40" stroke="#f59e0b" stroke-width="4"/>  
                    <path d="M55 25C55 25 50 15 50 25C50 35 55 40 55 40" stroke="#f59e0b" stroke-width="4"/>  
                </svg>`  
            },  
            {  
                title: "ژ تە بێژم پەریناز 💖",  
                message: "تۆ شایستەی باشترین و جوانترین تشتێن ڤێ جیهانێ یی. تەمەنێ تە تژی ژ بەختەوەریێ بیت!",  
                icon: `<svg viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">  
                    <path d="M50 85C50 85 15 55 15 33C15 20 25 10 38 10C45 10 50 15 50 15C50 15 55 10 62 10C75 10 85 20 85 33C85 55 50 85 50 85Z" fill="#e11d48"/>  
                </svg>`  
            }  
        ];  
  
        let currentSlide = 0;  
        let audioCtx = null;  
        let isPlaying = false;  
        let timer = null;  
  
        // Open Envelope & Start App  
        document.getElementById('envelopeWrapper').addEventListener('click', function() {  
            this.style.display = 'none';  
            document.getElementById('birthdayCard').style.display = 'block';  
            startConfetti();  
            initAudio();  
            renderSlide();  
        });  
  
        function renderSlide() {  
            const slide = slides[currentSlide];  
            document.getElementById('cardTitle').innerText = slide.title;  
            document.getElementById('cardMessage').innerText = slide.message;  
            document.getElementById('cardIcon').innerHTML = slide.icon;  
            document.getElementById('stepIndicator').innerText = `${currentSlide + 1} / ${slides.length}`;  
  
            document.getElementById('prevBtn').disabled = currentSlide === 0;  
            if (currentSlide === slides.length - 1) {  
                document.getElementById('nextBtn').innerText = 'دووبارەکرن 🔄';  
            } else {  
                document.getElementById('nextBtn').innerText = 'پێشڤە';  
            }  
        }  
  
        function changeSlide(direction) {  
            if (direction === 1 && currentSlide === slides.length - 1) {  
                currentSlide = 0;  
                startConfetti();  
            } else {  
                currentSlide += direction;  
            }  
            renderSlide();  
        }  
  
        function startConfetti() {  
            if (typeof confetti === 'function') {  
                confetti({  
                    particleCount: 100,  
                    spread: 70,  
                    origin: { y: 0.6 }  
                });  
            }  
        }  
  
        // Web Audio Music Generator (Happy Birthday Melody)  
        function initAudio() {  
            if (isPlaying) return;  
            try {  
                audioCtx = new (window.AudioContext || window.webkitAudioContext)();  
                isPlaying = true;  
                playTune();  
            } catch(e) {  
                console.log("Audio not supported");  
            }  
        }  
  
        function playNote(freq, duration, delay) {  
            setTimeout(() => {  
                if (!isPlaying || !audioCtx) return;  
                const osc = audioCtx.createOscillator();  
                const gain = audioCtx.createGain();  
                osc.type = 'sine';  
                osc.frequency.setValueAtTime(freq, audioCtx.currentTime);  
                gain.gain.setValueAtTime(0.1, audioCtx.currentTime);  
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);  
                osc.connect(gain);  
                gain.connect(audioCtx.destination);  
                osc.start();  
                osc.stop(audioCtx.currentTime + duration);  
            }, delay);  
        }  
  
        function playTune() {  
            if (!isPlaying) return;  
            const notes = [  
                {f: 264, d: 0.3}, {f: 264, d: 0.3}, {f: 297, d: 0.5}, {f: 264, d: 0.5}, {f: 352, d: 0.5}, {f: 330, d: 0.8},  
                {f: 264, d: 0.3}, {f: 264, d: 0.3}, {f: 297, d: 0.5}, {f: 264, d: 0.5}, {f: 396, d: 0.5}, {f: 352, d: 0.8}  
            ];  
            let totalDelay = 0;  
            notes.forEach(note => {  
                playNote(note.f, note.d, totalDelay);  
                totalDelay += note.d * 1000 + 100;  
            });  
            timer = setTimeout(playTune, totalDelay + 1000);  
        }  
  
        document.getElementById('musicToggle').addEventListener('click', function() {  
            if (isPlaying) {  
                isPlaying = false;  
                if (timer) clearTimeout(timer);  
                this.innerText = '🔇 مۆسیقا: بێدەنگ';  
            } else {  
                isPlaying = false;  
                initAudio();  
                this.innerText = '🔊 مۆسیقا: چالاکە';  
            }  
        });  
    </script>  
</body>  
</html>  
