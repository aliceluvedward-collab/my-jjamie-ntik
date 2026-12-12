# my-jjamie-ntik
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#060913">
<title>MY JOURNEY — LEARNING RESOURCES</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700;800;900&family=Space+Mono:wght@400;700&family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  background: #060913;
  color: #fff;
  font-family: 'Inter', sans-serif;
  overflow-x: hidden;
}

.learning-section {
  position: relative;
  min-height: 100vh;
  padding: 110px 20px 120px;
  overflow: hidden;
  isolation: isolate;
}

.background-grid {
  position: absolute;
  inset: 0;
  z-index: -2;
  opacity: .2;
  pointer-events: none;
  background-image:
    radial-gradient(#1e293b 1px, transparent 1px),
    linear-gradient(to right, rgba(255,255,255,.03) 1px, transparent 1px);
  background-size: 24px 24px, 80px 80px;
}

.racing-glow {
  position: absolute;
  top: 60px;
  left: 50%;
  transform: translateX(-50%);
  width: 650px;
  height: 260px;
  background: rgba(225,6,0,.15);
  filter: blur(130px);
  border-radius: 50%;
  z-index: -1;
  pointer-events: none;
}

.container {
  max-width: 1150px;
  margin: auto;
  position: relative;
  z-index: 2;
}

/* HEADER */

.title-container {
  text-align: center;
  margin-bottom: 105px;
}

.telemetry-label {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 10px 18px;
  border-radius: 50px;
  background: #0b132b;
  border: 1px solid rgba(225,6,0,.4);
  color: #fcd700;
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  letter-spacing: 2.5px;
  margin-bottom: 28px;
}

.flag {
  color: #e10600;
  font-size: 16px;
}

.main-title {
  font-family: 'Barlow Condensed', sans-serif;
  font-size: clamp(48px, 7vw, 86px);
  font-weight: 900;
  font-style: italic;
  text-transform: uppercase;
  letter-spacing: -2px;
  line-height: 1.1;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0 18px;
}

.main-title span {
  display: inline-block;
  opacity: 0;
  transform: translateY(45px);
  animation: revealTitle .8s ease forwards;
}

.main-title span:nth-child(2) {
  animation-delay: .15s;
}

.main-title span:nth-child(3) {
  animation-delay: .3s;
  background: linear-gradient(90deg,#e10600,#ff3b30,#fcd700);
  color: transparent;
  background-clip: text;
}

@keyframes revealTitle {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.subtitle {
  max-width: 680px;
  margin: 22px auto 0;
  color: #94a3b8;
  font-size: 13px;
  line-height: 1.9;
}

/* TRACK */

.track-arena {
  position: relative;
  padding: 10px 0;
}

.track-road {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 90px;
  background: #0b0f19;
  border-left: 2px dashed #334155;
  border-right: 2px dashed #334155;
  z-index: -1;
}

.kerb {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 6px;
  opacity: .7;
  background: repeating-linear-gradient(
    to bottom,
    #e10600 0px,
    #e10600 20px,
    #ffffff 20px,
    #ffffff 40px
  );
}

.kerb.left {
  left: -8px;
}

.kerb.right {
  right: -8px;
}

.track-progress {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%) scaleY(0);
  transform-origin: top;
  width: 3px;
  height: 100%;
  background: linear-gradient(
    to bottom,
    #e10600,
    #ff3b30,
    #fcd700
  );
  box-shadow: 0 0 15px #e10600;
  z-index: 1;
  opacity: .8;
  pointer-events: none;
}

/* F1 CAR */

.car-container {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  display: flex;
  justify-content: center;
  z-index: 5;
  pointer-events: none;
}

.f1-car {
  width: 75px;
  height: auto;
  filter: drop-shadow(0 12px 22px rgba(225,6,0,.5));
}

/* BRANCH CARDS */

.branch-item {
  position: relative;
  display: flex;
  align-items: center;
  min-height: 285px;
  margin-bottom: 65px;
  z-index: 2;
}

.branch-item:last-of-type {
  margin-bottom: 0;
}

.branch-item.left {
  justify-content: flex-start;
  padding-right: 54%;
}

.branch-item.right {
  justify-content: flex-end;
  padding-left: 54%;
}

.branch-card {
  width: 100%;
  position: relative;
  padding: 30px;
  border-radius: 14px;
  background: linear-gradient(
    135deg,
    rgba(11,19,43,.97),
    rgba(7,11,25,.97)
  );
  border: 1px solid #1e293b;
  overflow: hidden;
  opacity: 0;
  transform: translateY(45px);
  transition:
    opacity .8s ease,
    transform .8s ease,
    border-color .4s ease,
    box-shadow .4s ease;
}

.branch-card.visible {
  opacity: 1;
  transform: translateY(0);
}

.branch-card:hover {
  transform: translateY(-8px);
  border-color: #e10600;
  box-shadow: 0 20px 60px rgba(225,6,0,.15);
}

/* CARD DECORATION */

.racing-strip {
  position: absolute;
  top: 0;
  left: 0;
  width: 75px;
  height: 4px;
  background: linear-gradient(90deg,#e10600,#fcd700);
}

.card-number {
  position: absolute;
  right: 12px;
  top: 30px;
  font-family: 'Barlow Condensed', sans-serif;
  font-size: 100px;
  font-weight: 900;
  color: rgba(255,255,255,.035);
  line-height: 1;
  pointer-events: none;
}

.card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 28px;
}

.sector {
  color: #94a3b8;
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 1px;
}

.telemetry-stat {
  color: #fcd700;
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  text-align: right;
}

.card-icon {
  width: 52px;
  height: 52px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 12px;
  background: rgba(225,6,0,.09);
  border: 1px solid rgba(225,6,0,.25);
  color: #fcd700;
  font-size: 25px;
  margin-bottom: 20px;
}

.branch-card h3 {
  position: relative;
  font-family: 'Barlow Condensed', sans-serif;
  font-size: 29px;
  font-weight: 800;
  text-transform: uppercase;
  line-height: 1.15;
  margin-bottom: 20px;
}

/* TAGS */

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 22px;
}

.tag {
  display: inline-flex;
  align-items: center;
  padding: 7px 11px;
  border-radius: 5px;
  background: rgba(225,6,0,.08);
  border: 1px solid rgba(225,6,0,.23);
  color: #fcd700;
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: .3px;
  transition: .3s ease;
}

.tag:hover {
  background: #e10600;
  color: white;
  border-color: #e10600;
}

.branch-card p {
  color: #94a3b8;
  font-size: 12px;
  line-height: 1.95;
  margin-bottom: 25px;
}

/* CARD FOOTER */

.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  border-top: 1px solid rgba(148,163,184,.13);
  padding-top: 17px;
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: .8px;
}

.active-status {
  color: #fcd700;
}

.pit-status {
  color: #e10600;
}

/* SUMMARY */

.summary-box {
  position: relative;
  z-index: 10;
  max-width: 800px;
  margin: 100px auto 0;
  padding: 38px 35px;
  text-align: center;
  background: linear-gradient(
    135deg,
    rgba(11,19,43,.96),
    rgba(7,11,25,.98)
  );
  border: 1px solid rgba(252,215,0,.4);
  border-radius: 16px;
  box-shadow: 0 0 45px rgba(225,6,0,.12);
  opacity: 0;
  transform: translateY(35px);
  transition: .8s ease;
}

.summary-box.visible {
  opacity: 1;
  transform: translateY(0);
}

.summary-label {
  color: #e10600;
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  letter-spacing: 2px;
  margin-bottom: 20px;
}

.summary-icon {
  color: #fcd700;
  font-size: 25px;
  margin-bottom: 15px;
}

.summary-box blockquote {
  color: #e2e8f0;
  font-size: 15px;
  font-weight: 500;
  line-height: 2;
}

.summary-box blockquote strong {
  color: #fcd700;
}

.summary-footer {
  display: inline-flex;
  margin-top: 25px;
  padding: 9px 15px;
  border-radius: 30px;
  border: 1px solid rgba(225,6,0,.35);
  background: rgba(225,6,0,.08);
  color: #fcd700;
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 1px;
}

/* BOTTOM DECORATION */

.bottom-line {
  width: 100%;
  height: 2px;
  margin-top: 75px;
  background: linear-gradient(
    90deg,
    transparent,
    #e10600,
    #fcd700,
    transparent
  );
  opacity: .6;
}

/* RESPONSIVE */

@media(max-width:768px) {

  .learning-section {
    padding: 80px 15px 90px;
  }

  .title-container {
    margin-bottom: 75px;
  }

  .main-title {
    font-size: clamp(38px, 10vw, 58px);
    gap: 0 10px;
    letter-spacing: -1px;
  }

  .telemetry-label {
    font-size: 8px;
    letter-spacing: 1.5px;
    padding: 9px 13px;
  }

  .subtitle {
    font-size: 11px;
    padding: 0 10px;
  }

  .track-road {
    left: 30px;
    transform: none;
    width: 48px;
  }

  .track-progress {
    left: 54px;
  }

  .car-container {
    left: 54px;
    width: 48px;
  }

  .f1-car {
    width: 43px;
  }

  .branch-item,
  .branch-item.left,
  .branch-item.right {
    justify-content: flex-end;
    padding-left: 83px;
    padding-right: 0;
    min-height: auto;
    margin-bottom: 45px;
  }

  .branch-card {
    padding: 22px 19px;
  }

  .branch-card h3 {
    font-size: 25px;
  }

  .branch-card p {
    font-size: 11px;
  }

  .card-number {
    font-size: 75px;
  }

  .sector,
  .telemetry-stat {
    font-size: 7px;
  }

  .tag {
    font-size: 8px;
    padding: 7px 9px;
  }

  .card-footer {
    font-size: 8px;
  }

  .summary-box {
    margin-top: 70px;
    padding: 28px 20px;
  }

  .summary-box blockquote {
    font-size: 12px;
  }
}

@media(max-width:380px) {

  .branch-item,
  .branch-item.left,
  .branch-item.right {
    padding-left: 72px;
  }

  .branch-card {
    padding: 18px 14px;
  }

  .card-top {
    align-items: flex-start;
  }

  .sector,
  .telemetry-stat {
    font-size: 6px;
  }

  .branch-card h3 {
    font-size: 22px;
  }
}

/* REDUCED MOTION */

@media(prefers-reduced-motion:reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    transition-duration: .01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
</head>

<body>

<section class="learning-section">

<div class="background-grid"></div>
<div class="racing-glow"></div>

<div class="container">

<!-- HEADER -->

<header class="title-container">

<div class="telemetry-label">
<span class="flag">⚑</span>
MY JOURNEY // SUMBER BELAJAR SAYA
</div>

<h1 class="main-title">
<span>MY</span>
<span>LEARNING</span>
<span>RESOURCES</span>
</h1>

<p class="subtitle">
Eksplorasi pengetahuan lintas medium—mulai dari cerita fiksi,
diskusi mendalam bersama AI, hingga referensi ilmiah
yang diverifikasi secara mandiri.
</p>

</header>

<!-- TRACK ARENA -->

<div class="track-arena">

<div class="track-road">
<div class="kerb left"></div>
<div class="kerb right"></div>
</div>

<div class="track-progress" id="trackProgress"></div>

<!-- F1 CAR -->

<div class="car-container" id="f1Car">

<svg class="f1-car"
viewBox="0 0 120 260"
fill="none"
xmlns="http://www.w3.org/2000/svg">

<!-- FRONT TIRES -->
<rect x="10" y="45" width="22" height="42" rx="6" fill="#141418" stroke="#333" stroke-width="2"/>
<rect x="88" y="45" width="22" height="42" rx="6" fill="#141418" stroke="#333" stroke-width="2"/>
<rect x="12" y="52" width="3" height="28" fill="#E10600"/>
<rect x="105" y="52" width="3" height="28" fill="#E10600"/>

<!-- REAR TIRES -->
<rect x="6" y="175" width="26" height="48" rx="6" fill="#141418" stroke="#333" stroke-width="2"/>
<rect x="88" y="175" width="26" height="48" rx="6" fill="#141418" stroke="#333" stroke-width="2"/>
<rect x="9" y="184" width="3" height="30" fill="#E10600"/>
<rect x="108" y="184" width="3" height="30" fill="#E10600"/>

<!-- FRONT WING -->
<path d="M15 25 L60 12 L105 25 L100 38 L60 30 L20 38 Z"
fill="#0B132B" stroke="#E10600" stroke-width="2"/>
<path d="M22 28 L60 18 L98 28"
stroke="#FCD700" stroke-width="2.5"/>

<!-- SUSPENSION -->
<line x1="32" y1="65" x2="50" y2="60" stroke="#222" stroke-width="4"/>
<line x1="88" y1="65" x2="70" y2="60" stroke="#222" stroke-width="4"/>
<line x1="32" y1="195" x2="48" y2="190" stroke="#222" stroke-width="4"/>
<line x1="88" y1="195" x2="72" y2="190" stroke="#222" stroke-width="4"/>

<!-- MAIN BODY -->
<path d="M52 22 L68 22 L74 85 L84 120 L78 210 L42 210 L36 120 L46 85 Z"
fill="#0B132B" stroke="#1E2D5A" stroke-width="2"/>

<!-- LIVERY -->
<path d="M55 24 L65 24 L63 55 L57 55 Z" fill="#FCD700"/>
<path d="M40 122 L47 115 L46 185 L41 180 Z" fill="#E10600"/>
<path d="M80 122 L73 115 L74 185 L79 180 Z" fill="#E10600"/>

<!-- COCKPIT -->
<ellipse cx="60" cy="118" rx="9" ry="18" fill="#050814"/>
<path d="M51 115 C51 102,69 102,69 115"
stroke="#E10600" stroke-width="3.5"/>
<circle cx="60" cy="120" r="6" fill="#FCD700"/>

<!-- REAR WING -->
<rect x="28" y="222" width="64" height="18" rx="3"
fill="#0B132B" stroke="#E10600" stroke-width="2"/>
<line x1="32" y1="231" x2="88" y2="231"
stroke="#FCD700" stroke-width="3"/>

<!-- RAIN LIGHT -->
<rect x="57" y="241" width="6" height="4" fill="#FF1E1E"/>

</svg>
</div>

<!-- SECTOR 01 -->

<div class="branch-item left">

<article class="branch-card">

<div class="racing-strip"></div>
<div class="card-number">01</div>

<div class="card-top">
<span class="sector">SECTOR 01 // NARRATIVE & STORIES</span>
<span class="telemetry-stat">PERSPECTIVE +100%</span>
</div>

<div class="card-icon">▤</div>

<h3>Buku, Novel, Manhwa & Drama</h3>

<div class="tags">
<span class="tag">BUKU</span>
<span class="tag">NOVEL</span>
<span class="tag">MANHWA</span>
<span class="tag">DRAMA</span>
</div>

<p>
Sumber belajar saya sangat beragam. Dari lembaran buku
hingga alur cerita novel, manhwa, dan drama, setiap karya
memberikan sudut pandang baru serta pengalaman emosional
dan pemikiran yang berbeda.
</p>

<div class="card-footer">
<span class="active-status">✦ LEARNING NODE ACTIVE</span>
<span class="pit-status">PIT TELEMETRY →</span>
</div>

</article>
</div>

<!-- SECTOR 02 -->

<div class="branch-item right">

<article class="branch-card">

<div class="racing-strip"></div>
<div class="card-number">02</div>

<div class="card-top">
<span class="sector">SECTOR 02 // AI CO-PILOT & DISCUSSION</span>
<span class="telemetry-stat">CRITICAL THINKING</span>
</div>

<div class="card-icon">✧</div>

<h3>Eksplorasi Platform AI</h3>

<div class="tags">
<span class="tag">CHATGPT</span>
<span class="tag">CLAUDE</span>
<span class="tag">GEMINI</span>
<span class="tag">DEEPSEEK</span>
</div>

<p>
Bagi saya, ChatGPT dan AI lainnya bukan sekadar tempat
mencari jawaban instan, melainkan partner berdiskusi
untuk memahami materi secara mendalam dan melatih
kemampuan berpikir kritis.
</p>

<div class="card-footer">
<span class="active-status">✦ LEARNING NODE ACTIVE</span>
<span class="pit-status">PIT TELEMETRY →</span>
</div>

</article>
</div>

<!-- SECTOR 03 -->

<div class="branch-item left">

<article class="branch-card">

<div class="racing-strip"></div>
<div class="card-number">03</div>

<div class="card-top">
<span class="sector">SECTOR 03 // ACADEMIC & SOCIAL INSIGHTS</span>
<span class="telemetry-stat">VERIFIED DATA</span>
</div>

<div class="card-icon">⌑</div>

<h3>Jurnal Ilmiah & Catatan Pribadi</h3>

<div class="tags">
<span class="tag">GOOGLE SCHOLAR</span>
<span class="tag">FYP TIKTOK</span>
<span class="tag">BUKU CATATAN</span>
</div>

<p>
Menggunakan Google Scholar untuk referensi ilmiah
yang kredibel, sekaligus menangkap kutipan dan pemikiran
menarik dari FYP TikTok untuk dirangkum kembali
ke dalam buku catatan pribadi.
</p>

<div class="card-footer">
<span class="active-status">✦ LEARNING NODE ACTIVE</span>
<span class="pit-status">PIT TELEMETRY →</span>
</div>

</article>
</div>

<!-- SECTOR 04 -->

<div class="branch-item right">

<article class="branch-card">

<div class="racing-strip"></div>
<div class="card-number">04</div>

<div class="card-top">
<span class="sector">SECTOR 04 // SELF-PACED PIT STOP</span>
<span class="telemetry-stat">FACT-CHECKED</span>
</div>

<div class="card-icon">◎</div>

<h3>Belajar Mandiri & Validasi</h3>

<div class="tags">
<span class="tag">SELF-LEARNING</span>
<span class="tag">CROSS-CHECK</span>
<span class="tag">ANALISIS</span>
</div>

<p>
Senang belajar mandiri lintas sumber karena tiap medium
memberi wawasan unik. Saya tidak langsung menelan mentah
informasi, melainkan membandingkan, memahami, dan
memeriksa kembali kebenarannya.
</p>

<div class="card-footer">
<span class="active-status">✦ LEARNING NODE ACTIVE</span>
<span class="pit-status">PIT TELEMETRY →</span>
</div>

</article>
</div>

<!-- SUMMARY -->

<div class="summary-box">

<div class="summary-label">
RACING PRINCIPLE // CRITICAL FILTER
</div>

<div class="summary-icon">✦</div>

<blockquote>
“Setiap sumber belajar memberi lintasan pandang
yang berbeda—namun kecepatan informasi tetap harus
diimbangi dengan <strong>membandingkan</strong>,
<strong>memahami</strong>, dan
<strong>memverifikasi</strong>
sebelum dijadikan pegangan.”
</blockquote>

<div class="summary-footer">
✓ VERIFICATION PROTOCOL ENABLED
</div>

</div>

<div class="bottom-line"></div>

</div>
</div>

</section>

<script>

/* =================================
   SCROLL REVEAL ANIMATION
================================= */

const revealElements = document.querySelectorAll(
  '.branch-card, .summary-box'
);

const revealObserver = new IntersectionObserver(
  (entries, observer) => {

    entries.forEach(entry => {

      if (entry.isIntersecting) {

        entry.target.classList.add('visible');

        observer.unobserve(entry.target);

      }

    });

  },
  {
    threshold: 0.12
  }
);

revealElements.forEach(element => {
  revealObserver.observe(element);
});


/* =================================
   F1 CAR SCROLL ANIMATION
================================= */

const car = document.getElementById('f1Car');
const arena = document.querySelector('.track-arena');
const progress = document.getElementById('trackProgress');

let ticking = false;

function updateRacing() {

  const arenaHeight = arena.offsetHeight;
  const carHeight = car.offsetHeight;

  const rect = arena.getBoundingClientRect();
  const viewportHeight = window.innerHeight;

  const start = viewportHeight * 0.6;
  const end = viewportHeight * 0.75;

  let value =
    (start - rect.top) /
    (arenaHeight - start + end);

  value = Math.max(0, Math.min(1, value));

  const maxTravel = Math.max(
    0,
    arenaHeight - carHeight
  );

  const position = value * maxTravel;

  car.style.top = position + 'px';

  progress.style.transform =
    `translateX(-50%) scaleY(${value})`;
}


function handleScroll() {

  if (!ticking) {

    requestAnimationFrame(() => {

      updateRacing();

      ticking = false;

    });

    ticking = true;
  }

}

window.addEventListener(
  'scroll',
  handleScroll,
  { passive: true }
);

window.addEventListener(
  'resize',
  updateRacing
);

window.addEventListener(
  'load',
  updateRacing
);

updateRacing();

</script>

</body>
</html>
