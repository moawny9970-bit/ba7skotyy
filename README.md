<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>❤️ لينا</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;700;900&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{font-family:'Cairo',sans-serif;background:#000;color:#fff;overflow:hidden;height:100vh;height:100dvh}
.bg-gradient{position:fixed;width:100%;height:100%;background:radial-gradient(circle at 20% 50%,#2a0a1a 0%,#000 60%),radial-gradient(circle at 80% 20%,#1a0a2a 0%,#000 60%);z-index:-1}
#loading{position:fixed;width:100%;height:100%;background:#000;display:flex;justify-content:center;align-items:center;flex-direction:column;z-index:9999}
.loading-dot{width:12px;height:12px;background:#ff4d6d;border-radius:50%;box-shadow:0 0 40px #ff4d6d,0 0 80px #ff4d6d;animation:growDot 2.5s ease-out forwards}
@keyframes growDot{to{transform:scale(60);opacity:0}}
#loadingText{position:absolute;font-size:24px;font-weight:900;opacity:0;animation:fadeInText 1s 0.5s forwards;text-shadow:0 0 20px rgba(255,77,109,0.8)}
@keyframes fadeInText{to{opacity:1}}
.section{position:fixed;width:100%;height:100%;top:0;left:0;display:none;justify-content:center;align-items:center;flex-direction:column;z-index:1}
.section.active{display:flex;animation:sectionIn 0.6s ease-out}
@keyframes sectionIn{from{opacity:0;transform:scale(1.05);filter:blur(10px)}to{opacity:1;transform:scale(1);filter:blur(0)}}
.iphone-lock{text-align:center}
.lock-title{font-size:22px;font-weight:300;margin-bottom:50px;opacity:0.9}
.dots{display:flex;gap:18px;justify-content:center;margin-bottom:60px}
.dot{width:14px;height:14px;border:2px solid rgba(255,255,255,0.3);border-radius:50%;transition:all 0.3s}
.dot.filled{background:#fff;border-color:#fff;box-shadow:0 0 15px rgba(255,255,255,0.8)}
.keypad{display:grid;grid-template-columns:repeat(3,80px);gap:20px;justify-content:center}
.key{width:80px;height:80px;background:rgba(255,255,255,0.08);backdrop-filter:blur(10px);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:32px;font-weight:300;cursor:pointer;transition:all 0.15s;border:1px solid rgba(255,255,255,0.1)}
.key:active{transform:scale(0.9);background:rgba(255,77,109,0.4)}
.key.empty{background:transparent;border:none;pointer-events:none}
#error{color:#ff4d6d;margin-top:25px;height:20px;font-weight:700}
#message{padding:40px;max-width:600px;text-align:center}
#message p{font-size:22px;line-height:2;margin-bottom:20px;opacity:0;transform:translateY(20px);animation:msgFade 0.8s forwards}
@keyframes msgFade{to{opacity:1;transform:translateY(0)}}
#kissText{font-size:28px;font-weight:900;margin-bottom:40px;text-shadow:0 0 20px rgba(255,77,109,0.5)}
.btn-container{display:flex;gap:20px;position:relative;width:100%;height:70px;justify-content:center;align-items:center}
.glass-btn{padding:16px 35px;background:linear-gradient(135deg,rgba(255,77,109,0.3),rgba(255,143,163,0.2));backdrop-filter:blur(20px);border:1px solid rgba(255,255,255,0.2);border-radius:30px;color:white;font-size:18px;font-weight:700;cursor:pointer;transition:all 0.3s;box-shadow:0 8px 32px rgba(255,77,109,0.3)}
.glass-btn:hover{transform:translateY(-3px);box-shadow:0 12px 40px rgba(255,77,109,0.5)}
.glass-btn:active{transform:translateY(0)}
#runawayBtn{background:linear-gradient(135deg,rgba(108,117,125,0.3),rgba(73,80,87,0.2));position:relative}
.heart{position:fixed;color:#ff4d6d;font-size:20px;animation:floatUp 3s linear forwards;pointer-events:none;z-index:1000}
@keyframes floatUp{to{transform:translateY(-100vh) rotate(360deg);opacity:0}}
.audio-wrapper{position:relative;display:inline-block}
.wave{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);border:2px solid #ff4d6d;border-radius:50%;animation:waveExpand 2s infinite;pointer-events:none}
@keyframes waveExpand{from{width:60px;height:60px;opacity:1}to{width:200px;height:200px;opacity:0}}
#gallery img{max-width:85%;max-height:70vh;border-radius:25px;box-shadow:0 20px 60px rgba(255,77,109,0.4);transition:opacity 0.8s,transform 0.8s}
.book-container{perspective:1200px}
.book-3d{width:320px;height:450px;position:relative;transform-style:preserve-3d;transition:transform 0.8s}
.book-page{position:absolute;width:100%;height:100%;background:linear-gradient(145deg,#3d2b2f,#2a1a1f);border-radius:5px 20px 20px 5px;box-shadow:0 10px 40px rgba(0,0,0,0.8);display:flex;align-items:center;justify-content:center;padding:40px;font-size:36px;font-weight:900;color:#ffd4dc;text-shadow:0 0 15px rgba(255,77,109,0.6);backface-visibility:hidden;border-right:10px solid #1a0f11;transition:transform 0.8s}
.book-page.flip{transform:rotateY(-180deg)}
.counter-title{font-size:26px;font-weight:300;margin-bottom:30px;opacity:0.9}
.counter-grid{display:grid;grid-template-columns:repeat(2,140px);gap:20px;margin-bottom:40px}
.time-box{background:rgba(255,255,255,0.05);backdrop-filter:blur(20px);border:1px solid rgba(255,255,255,0.1);border-radius:20px;padding:25px;transition:transform 0.3s}
.time-box:hover{transform:translateY(-5px);background:rgba(255,77,109,0.1)}
.time-num{font-size:48px;font-weight:900;color:#ff4d6d;line-height:1}
.time-label{font-size:14px;color:rgba(255,255,255,0.6);margin-top:8px}
#loveCount{font-size:24px;font-weight:700;margin-top:20px;min-height:30px}
</style>
</head>

<body>
<div class="bg-gradient"></div>

<div id="loading">
    <div class="loading-dot"></div>
    <p id="loadingText">في حكاية بدأت من غير ما ناخد بالنا…</p>
</div>

<div id="lock" class="section">
    <div class="iphone-lock">
        <p class="lock-title">المكان ده لينا بس 🤍</p>
        <div class="dots" id="dots">
            <div class="dot"></div><div class="dot"></div><div class="dot"></div>
            <div class="dot"></div><div class="dot"></div><div class="dot"></div>
            <div class="dot"></div>
        </div>
        <div class="keypad">
            <div class="key" data-n="1">1</div><div class="key" data-n="2">2</div><div class="key" data-n="3">3</div>
            <div class="key" data-n="4">4</div><div class="key" data-n="5">5</div><div class="key" data-n="6">6</div>
            <div class="key" data-n="7">7</div><div class="key" data-n="8">8</div><div class="key" data-n="9">9</div>
            <div class="key empty"></div><div class="key" data-n="0">0</div><div class="key empty"></div>
        </div>
        <p id="error"></p>
    </div>
</div>

<div id="message" class="section"></div>

<div id="kiss" class="section">
    <p id="kissText">مش هتعدي غير لما تديني بوسة 😏</p>
    <div class="btn-container">
        <button class="glass-btn" onclick="kissClick()"><i class="fa-solid fa-lips"></i> امواااه</button>
        <button class="glass-btn" id="runawayBtn"><i class="fa-solid fa-face-frown"></i> لا مش هديك</button>
    </div>
</div>

<div id="audioSection" class="section">
    <p style="font-size: 22px; margin-bottom: 30px;">دوسي هنا قبل ما تنزلي تحت 🎧👇</p>
    <div class="audio-wrapper">
        <button class="glass-btn" onclick="playSong()"><i class="fa-solid fa-play"></i> تشغيل</button>
    </div>
    <audio id="song" src="song.mp3"></audio>
</div>

<div id="gallery" class="section">
    <img id="galleryImg" src="img1.jpg">
</div>

<div id="book" class="section">
    <div class="book-container">
        <div class="book-3d">
            <div class="book-page" id="bookPage">بداية</div>
        </div>
    </div>
    <button class="glass-btn" onclick="nextBookPage()" style="margin-top: 30px;">
        <i class="fa-solid fa-book-open"></i> اقلب الصفحة
    </button>
</div>

<div id="counter" class="section">
    <h2 class="counter-title">الوقت اللي قضيناه مع بعض ⏳</h2>
    <div class="counter-grid">
        <div class="time-box"><div class="time-num" id="days">0</div><div class="time-label">يوم</div></div>
        <div class="time-box"><div class="time-num" id="hours">0</div><div class="time-label">ساعة</div></div>
        <div class="time-box"><div class="time-num" id="minutes">0</div><div class="time-label">دقيقة</div></div>
        <div class="time-box"><div class="time-num" id="seconds">0</div><div class="time-label">ثانية</div></div>
    </div>
    <button class="glass-btn" onclick="loveClick()"><i class="fa-solid fa-heart"></i> بتحبني قد اي</button>
    <p id="loveCount"></p>
</div>

<script>
let activeIntervals = [];
function showSection(id) {
    activeIntervals.forEach(i => clearInterval(i));
    activeIntervals = [];
    document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
    const el = document.getElementById(id);
    el.style.display = 'flex';
    setTimeout(() => el.classList.add('active'), 10);
}

setTimeout(() => {
    document.getElementById('loading').style.opacity = '0';
    setTimeout(() => {
        document.getElementById('loading').style.display = 'none';
        showSection('lock');
    }, 800);
}, 2800);

const PASS = "2024326";
let inputPass = "";
const dots = document.querySelectorAll('.dot');

document.querySelectorAll('.key[data-n]').forEach(key => {
    key.onclick = () => {
        if (inputPass.length >= 7) return;
        navigator.vibrate && navigator.vibrate(10);
        inputPass += key.dataset.n;
        updateDots();
        if (inputPass.length === 7) setTimeout(checkPass, 300);
    }
});

function updateDots() {
    dots.forEach((dot, i) => {
        dot.classList.toggle('filled', i < inputPass.length);
    });
}

function checkPass() {
    if (inputPass === PASS) {
        showSection('message');
        startMessage();
    } else {
        document.getElementById('error').innerText = 'لا لا 😏 ركزي كده… مش ده اليوم اللي غير كل حاجة';
        inputPass = '';
        setTimeout(() => {
            updateDots();
            document.getElementById('error').innerText = '';
        }, 1500);
    }
}

const messages = [
    "فاكرة أول مرة اتكلمنا فيها؟",
    "أنا مش بعرف أقول كلام كبير بصراحة… بس معاكي كل حاجة بتيجي لوحدها",
    "حتى الكلام اللي مكنتش بعرف أقولو… بقيت بقولو عادي علشانك",
    "انتي مش مجرد حد في يومي… انتي اليوم نفسه",
    "كل حاجة حلوة فيه ليها علاقة بيكي بشكل أو بآخر",
    "أنا عملت الموقع ده مش عشان أبهرِك وخلاص… أنا عملتو عشان أفضل موجود حتى لو مش جمبك",
    "أنا بحبك… بطريقة يمكن مش بعرف أشرحها بس بعرف أحسها كويس أوي",
    "في كل ضحكة… في كل كلمة… في كل مرة بقلق عليكي فيها",
    "بس متتعوديش بقى 😏 أنا مش كل يوم هعمل موقع مخصوص… ولا هو… ممكن أعمل 😌",
    "كملي… لسه في حاجات كتير مستنياكي ❤️"
];

function startMessage() {
    const msgEl = document.getElementById('message');
    msgEl.innerHTML = '';
    let i = 0;
    const msgInterval = setInterval(() => {
        if (i < messages.length) {
            const p = document.createElement('p');
            p.innerText = messages[i];
            p.style.animationDelay = `${i * 0.1}s`;
            msgEl.appendChild(p);
            i++;
        } else {
            clearInterval(msgInterval);
            setTimeout(() => showSection('kiss'), 2500);
        }
    }, 2000);
    activeIntervals.push(msgInterval);
}

let kissCount = 0;
const kissTexts = [
    "مش هتعدي غير لما تديني بوسة 😏",
    "طب واحدة كمان عشان خاطري 😏",
    "آخر واحدة بقى… وعد 😌",
    "خلاص والله دي آخر مرة 😂 بحبك يا بت… دوسي بقى ❤️"
];

function kissClick() {
    kissCount++;
    createHearts(20);
    navigator.vibrate && navigator.vibrate(50);
    if (kissCount < 4) {
        document.getElementById('kissText').innerText = kissTexts[kissCount];
    } else {
        showSection('audioSection');
    }
}

function createHearts(count) {
    for (let i = 0; i < count; i++) {
        const heart = document.createElement('div');
        heart.className = 'heart';
        heart.innerHTML = '❤️';
        heart.style.left = Math.random() * 100 + '%';
        heart.style.fontSize = (Math.random() * 15 + 10) + 'px';
        document.body.appendChild(heart);
        setTimeout(() => heart.remove(), 3000);
    }
}

const runawayBtn = document.getElementById('runawayBtn');
runawayBtn.addEventListener('mouseenter', () => {
    const maxX = window.innerWidth - 150;
    const maxY = window.innerHeight - 100;
    runawayBtn.style.position = 'fixed';
    runawayBtn.style.left = Math.random() * maxX + 'px';
    runawayBtn.style.top = Math.random() * maxY + 'px';
});

function noKiss() {
    alert('مش باستأذنك 😂 هتديني غصب');
}

function playSong() {
    const song = document.getElementById('song');
    song.play().catch(()=>{});
    for (let i = 0; i < 3; i++) {
        setTimeout(() => {
            const wave = document.createElement('div');
            wave.className = 'wave';
            document.querySelector('.audio-wrapper').appendChild(wave);
            setTimeout(() => wave.remove(), 2000);
        }, i * 700);
    }
    setTimeout(() => {
        showSection('gallery');
        startGallery();
    }, 2000);
}

const images = Array.from({length: 20}, (_, i) => `img${i+1}.jpg`);

function startGallery() {
    const img = document.getElementById('galleryImg');
    let currentImg = 0;
    function changeImg
