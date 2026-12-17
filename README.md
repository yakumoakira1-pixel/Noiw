<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Нойрны эрүүл мэндийн мэдээлэл, нойрны шинжилгээ ба зөвлөгөө.">
<title>Сарны нойр | Нойрны эрүүл мэнд</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
/* ===== 1. Өнгө ба үндсэн хувьсагчид ===== */
:root{
  --bg:#0B1120; --bg2:#131C3A; --primary:#818CF8; --gold:#FBBF24; --text:#F8FAFC;
  --muted:#CBD5E1; --glass:rgba(255,255,255,.06); --border:rgba(255,255,255,.14);
  --field:rgba(5,10,25,.65); --field-border:#8290AA; --on-accent:#0B1120;
  --error:#FCA5A5; --radius:22px;
}
/* ===== 2. Өндөр контрастын горим ===== */
html.hc{
  --bg:#000; --bg2:#000; --primary:#FFFF00; --gold:#FFFF00; --text:#FFF; --muted:#FFF;
  --glass:#000; --border:#FFFF00; --field:#000; --field-border:#FFF; --on-accent:#000; --error:#FFFF00;
}
html.hc .sky, html.hc .moon-art{display:none}
html.hc .grad{background:none;color:var(--gold)}

/* ===== 3. Суурь загвар (rem нэгж тул үсгийн хэмжээ бүхэлдээ өөрчлөгдөнө) ===== */
*,*::before,*::after{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth;scroll-padding-top:9rem}
body{font-family:'Nunito',system-ui,sans-serif;background:linear-gradient(180deg,var(--bg),var(--bg2) 55%,var(--bg));
  color:var(--text);line-height:1.7;overflow-wrap:anywhere;min-height:100vh;overflow-x:hidden}
[hidden]{display:none!important}
a{color:inherit}
h1,h2,h3{line-height:1.25}
h2{font-size:clamp(1.6rem,4vw,2.4rem);text-align:center;margin-bottom:.6rem}
.lead{text-align:center;color:var(--muted);max-width:40rem;margin:0 auto 2.2rem}
.wrap{width:min(1120px,100% - 2rem);margin-inline:auto}
section{padding:4rem 0}
/* Гарын фокусын тод хүрээ */
:focus-visible{outline:3px solid var(--gold)!important;outline-offset:3px}
.skip{position:absolute;left:1rem;top:-10rem;background:var(--gold);color:var(--on-accent);padding:.6rem 1rem;border-radius:10px;z-index:100;font-weight:700}
.skip:focus{top:.5rem}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}

/* ===== 4. Оддын дэвсгэр ===== */
.sky{position:fixed;inset:0;pointer-events:none;z-index:-1;overflow:hidden}
.star{position:absolute;border-radius:50%;background:#fff;animation:twinkle var(--d) ease-in-out infinite}
@keyframes twinkle{0%,100%{opacity:.2;transform:scale(.8)}50%{opacity:1;transform:scale(1.25)}}
.shoot{position:absolute;top:12%;left:-15%;width:140px;height:2px;border-radius:2px;
  background:linear-gradient(90deg,transparent,#fff);opacity:0;animation:shoot 11s ease-in infinite}
@keyframes shoot{0%,82%{opacity:0;transform:translate(0,0) rotate(18deg)}86%{opacity:.9}100%{opacity:0;transform:translate(110vw,36vw) rotate(18deg)}}

/* ===== 5. Толгой: хүртээмжийн цэс + навигаци ===== */
header{position:sticky;top:0;z-index:50;background:var(--bg);border-bottom:1px solid var(--border)}
.a11y{display:flex;flex-wrap:wrap;gap:.4rem;align-items:center;justify-content:center;padding:.45rem .6rem;border-bottom:1px solid var(--border)}
.a11y-title{font-weight:800;font-size:.82rem;color:var(--gold)}
.a11y button{font:inherit;font-size:.8rem;font-weight:700;color:var(--text);background:var(--glass);border:1px solid var(--field-border);
  border-radius:999px;padding:.35rem .75rem;min-height:2.25rem;cursor:pointer;transition:.25s}
.a11y button:hover,.a11y button[aria-pressed=true]{background:var(--primary);color:var(--on-accent)}
nav{display:flex;flex-wrap:wrap;justify-content:center;gap:.2rem;padding:.35rem}
nav a{text-decoration:none;font-weight:600;font-size:.88rem;padding:.4rem .7rem;border-radius:999px;transition:.25s}
nav a:hover{background:var(--primary);color:var(--on-accent)}
#ttsMsg{text-align:center;font-size:.8rem;color:var(--gold);padding:0 .8rem}

/* ===== 6. Нүүр хэсэг ===== */
.hero{display:grid;grid-template-columns:1.1fr .9fr;gap:2rem;align-items:center;padding:4rem 0 3rem}
.hero h1{font-size:clamp(2.1rem,5.5vw,3.8rem);font-weight:800;margin-bottom:1.2rem}
.grad{background:linear-gradient(90deg,var(--gold),#C4B5FD);-webkit-background-clip:text;background-clip:text;color:transparent}
.hero p{color:var(--muted);font-size:1.1rem;margin-bottom:1.8rem}
.btns{display:flex;flex-wrap:wrap;gap:.8rem}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:.5rem;font:inherit;font-weight:800;text-decoration:none;
  padding:.8rem 1.5rem;min-height:3rem;border-radius:999px;border:2px solid var(--primary);cursor:pointer;
  max-width:100%;min-width:0;color:var(--text);background:transparent;transition:transform .3s,box-shadow .3s}
.btn:hover{transform:translateY(-3px);box-shadow:0 10px 30px rgba(129,140,248,.35)}
.btn.main{background:var(--gold);border-color:var(--gold);color:var(--on-accent)}
.btn:disabled{opacity:.55;cursor:wait}
.moon-art{width:min(400px,100%);margin-inline:auto;animation:float 7s ease-in-out infinite}
@keyframes float{50%{transform:translateY(-16px)}}

/* ===== 7. Шилэн картууд ===== */
.card{background:var(--glass);border:1px solid var(--border);border-radius:var(--radius);padding:1.6rem;
  backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);box-shadow:0 12px 40px rgba(0,0,0,.28)}
.grid{display:grid;gap:1.1rem;grid-template-columns:repeat(auto-fit,minmax(min(15rem,100%),1fr))}
.grid .card{transition:transform .35s,border-color .35s}
.grid .card:hover{transform:translateY(-6px);border-color:var(--primary)}
.icon{font-size:2rem}
.card h3{margin:.4rem 0;color:var(--gold);font-size:1.12rem}
.card p{color:var(--muted)}

/* ===== 8. Форм, оролтын талбарууд ===== */
.narrow{max-width:46rem;margin-inline:auto}
fieldset{border:0;padding:0;min-width:0;margin-bottom:1.3rem}
legend,label{font-weight:700;display:block;margin-bottom:.45rem}
.choices{display:flex;flex-wrap:wrap;gap:.5rem}
.choice{font:inherit;color:var(--text);background:var(--field);border:1px solid var(--field-border);border-radius:14px;
  padding:.6rem .9rem;cursor:pointer;flex:1 1 min(9rem,100%);min-width:0;transition:.25s}
.choice small{display:block;font-size:.75rem}
.choice:hover{border-color:var(--primary)}
.choice[aria-pressed=true]{background:var(--primary);border-color:var(--primary);color:var(--on-accent);font-weight:700}
input,textarea{font:inherit;width:100%;min-width:0;color:var(--text);background:var(--field);border:1px solid var(--field-border);
  border-radius:14px;padding:.75rem .9rem;min-height:3rem;color-scheme:dark}
input::placeholder,textarea::placeholder{color:var(--muted);opacity:.8}
textarea{resize:vertical;min-height:7rem}
.row{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:.9rem}
.field{margin-bottom:1.1rem}
.error{color:var(--error);font-weight:700;margin-top:.7rem}
.status{margin-top:.9rem;font-weight:700;color:var(--gold)}
.note{font-size:.84rem;color:var(--muted);margin-top:.9rem}

/* ===== 9. Дүгнэлтийн карт ===== */
.result{margin-top:1.3rem;animation:rise .6s ease both}
@keyframes rise{from{opacity:0;transform:translateY(18px)}}
.result .hours{font-size:2.6rem;font-weight:800;color:var(--gold);line-height:1.2}
.result ul{padding-left:1.3rem;margin:.6rem 0}
.cycles{list-style:none;padding:0!important;display:grid;gap:.6rem}
.cycles li{border:1px solid var(--border);border-radius:14px;padding:.65rem .9rem}
.cycles b{font-size:1.25rem;color:var(--gold)}

/* ===== Видео зөвлөгөө ===== */
.video{position:relative;aspect-ratio:16/9;border-radius:14px;overflow:hidden;background:#000}
.video iframe,.video a{position:absolute;inset:0;width:100%;height:100%;border:0}
.video a{display:grid;place-items:center;color:#fff;text-decoration:none;font-weight:800;
  background:#000 url(https://i.ytimg.com/vi/vuafjTUxzeI/hqdefault.jpg) center/cover}
.video a span{background:rgba(11,17,32,.88);border:2px solid var(--gold);border-radius:999px;padding:.6rem 1.2rem}
.video a:focus-visible{outline-offset:-5px!important}

/* ===== 10. Хөл хэсэг ===== */
footer{border-top:1px solid var(--border);padding:2.5rem 1rem;text-align:center}
.contacts{display:flex;flex-wrap:wrap;gap:.8rem;justify-content:center;margin:1.2rem 0}

/* ===== 11. Responsive ===== */
@media (max-width:820px){
  header{position:static}
  html{scroll-padding-top:1rem}
  .hero{grid-template-columns:minmax(0,1fr);text-align:center;padding-top:2.5rem}
  .btns{justify-content:center}
  .moon-art{width:min(280px,80%)}
  section{padding:3rem 0}
}
@media (max-width:480px){ .row{grid-template-columns:minmax(0,1fr)} .card{padding:1.2rem} }
/* Хөдөлгөөн багасгах */
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}html{scroll-behavior:auto}}
html.calm{scroll-behavior:auto}
html.calm *,html.calm *::before,html.calm *::after{animation:none!important;transition:none!important}
</style>
</head>
<body>
<a class="skip" href="#main">Үндсэн агуулга руу шилжих</a>
<div class="sky" id="sky" aria-hidden="true"><span class="shoot"></span></div>

<!-- ===== Толгой хэсэг: Хүртээмжийн тохиргоо + цэс ===== -->
<header>
  <div class="a11y" role="group" aria-labelledby="a11yTitle">
    <span class="a11y-title" id="a11yTitle"><span aria-hidden="true">♿</span> Хүртээмжийн тохиргоо</span>
    <button type="button" data-font="-1" aria-label="Үсэг жижигрүүлэх">А−</button>
    <button type="button" data-font="0" aria-label="Үсгийн хэмжээ хэвийн болгох">А</button>
    <button type="button" data-font="1" aria-label="Үсэг томруулах">А+</button>
    <button type="button" id="hcBtn" aria-pressed="false"><span aria-hidden="true">◐</span> Өндөр контраст</button>
    <button type="button" id="calmBtn" aria-pressed="false"><span aria-hidden="true">⏸</span> Хөдөлгөөн зогсоох</button>
    <button type="button" id="readPage"><span aria-hidden="true">🔊</span> Хуудас унших</button>
    <button type="button" id="readResult"><span aria-hidden="true">🌙</span> Дүгнэлт унших</button>
    <button type="button" id="stopRead"><span aria-hidden="true">⏹</span> Унших зогсоох</button>
  </div>
  <p id="ttsMsg" role="status" aria-live="polite"></p>
  <nav aria-label="Үндсэн цэс">
    <a href="#home">Нүүр</a><a href="#analyzer">Шинжилгээ</a><a href="#stages">Үе шатууд</a>
    <a href="#rules">Алтан дүрэм</a><a href="#video">Видео зөвлөгөө</a><a href="#subscribe">Захиалах</a><a href="#contact">Холбоо барих</a>
  </nav>
</header>

<main id="main" tabindex="-1">
  <!-- ===== Hero ===== -->
  <section class="wrap hero" id="home" aria-labelledby="heroTitle" data-read>
    <div>
      <h1 id="heroTitle">Сайн нойр бол <span class="grad">сайхан амьдралын эхлэл</span></h1>
      <p>Унтах хугацаанд тархи дурсамжаа эмхэлж, бие махбод эд эсээ нөхөн сэргээж, дархлаа бэхждэг. Өөрийн нойроо нэг минутын дотор шалгаж, танд тохирсон зөвлөгөө аваарай.</p>
      <div class="btns">
        <a class="btn main" href="#analyzer"><span aria-hidden="true">🌙</span> Нойроо шалгах</a>
        <a class="btn" href="#rules"><span aria-hidden="true">📖</span> Зөвлөгөө унших</a>
      </div>
    </div>
    <svg class="moon-art" viewBox="0 0 400 400" aria-hidden="true" focusable="false">
      <defs>
        <radialGradient id="glow"><stop offset="0" stop-color="#FBBF24" stop-opacity=".38"/><stop offset=".55" stop-color="#818CF8" stop-opacity=".15"/><stop offset="1" stop-color="#818CF8" stop-opacity="0"/></radialGradient>
        <linearGradient id="moon" x2="1" y2="1"><stop stop-color="#FEF3C7"/><stop offset="1" stop-color="#FBBF24"/></linearGradient>
        <mask id="crescent"><rect width="400" height="400" fill="#fff"/><circle cx="258" cy="150" r="100" fill="#000"/></mask>
      </defs>
      <circle cx="200" cy="200" r="198" fill="url(#glow)"/>
      <circle cx="200" cy="200" r="164" fill="none" stroke="#818CF8" stroke-opacity=".3" stroke-dasharray="2 9"/>
      <circle cx="190" cy="195" r="118" fill="url(#moon)" mask="url(#crescent)"/>
      <g fill="#F8FAFC">
        <path d="M300 105l7 21 21 7-21 7-7 21-7-21-21-7 21-7z"/>
        <path d="M256 205l5 14 14 5-14 5-5 14-5-14-14-5 14-5z"/>
        <path d="M327 260l4 11 11 4-11 4-4 11-4-11-11-4 11-4z"/>
      </g>
      <g fill="#818CF8" opacity=".55">
        <ellipse cx="135" cy="325" rx="95" ry="28"/><ellipse cx="205" cy="307" rx="78" ry="42"/><ellipse cx="278" cy="330" rx="84" ry="25"/>
      </g>
    </svg>
  </section>

  <!-- ===== Интерактив шинжилгээ ===== -->
  <section class="wrap" id="analyzer" aria-labelledby="anTitle">
    <h2 id="anTitle">Миний нойрны шинжилгээ</h2>
    <p class="lead">Насны ангиллаа сонгоод, унтсан ба сэрсэн цагаа эсвэл нийт унтсан хугацаагаа оруулна уу.</p>
    <div class="narrow">
      <form class="card" id="sleepForm" novalidate>
        <fieldset>
          <legend>Насны ангилал</legend>
          <div class="choices" data-group="age">
            <button type="button" class="choice" data-value="child" aria-pressed="false">Хүүхэд<small>6–12 нас</small></button>
            <button type="button" class="choice" data-value="teen" aria-pressed="false">Өсвөр нас<small>13–17 нас</small></button>
            <button type="button" class="choice" data-value="adult" aria-pressed="true">Насанд хүрэгч<small>18–64 нас</small></button>
            <button type="button" class="choice" data-value="senior" aria-pressed="false">Ахмад настан<small>65+ нас</small></button>
          </div>
        </fieldset>
        <fieldset>
          <legend>Оруулах арга</legend>
          <div class="choices" data-group="mode">
            <button type="button" class="choice" data-value="times" aria-pressed="true">Унтсан ба сэрсэн цагаар</button>
            <button type="button" class="choice" data-value="total" aria-pressed="false">Нийт цагаар</button>
          </div>
        </fieldset>
        <div class="row">
          <div class="field" id="bedField"><label for="bed">Унтсан цаг</label><input type="time" id="bed" value="23:30"></div>
          <div class="field" id="totalField" hidden><label for="total">Нийт унтсан цаг</label><input type="number" id="total" min="0.5" max="24" step="any" value="6.5" inputmode="decimal"></div>
          <div class="field"><label for="wake" id="wakeLabel">Сэрсэн цаг</label><input type="time" id="wake" value="07:00"></div>
        </div>
        <button class="btn main" type="submit"><span aria-hidden="true">✨</span> Дүгнэлт харах</button>
        <p class="error" id="sleepError" role="alert"></p>
      </form>
      <!-- Дэлгэц уншигч энэ хэсгийн өөрчлөлтийг автоматаар уншина -->
      <div id="resultLive" aria-live="polite" aria-atomic="true"></div>
    </div>
  </section>

  <!-- ===== Нойрны үе шатууд ===== -->
  <section class="wrap" id="stages" aria-labelledby="stTitle" data-read>
    <h2 id="stTitle">Нойрны 4 үе шат</h2>
    <p class="lead">Нэг мөчлөг ойролцоогоор 90 минут үргэлжилж, шөнөдөө 4–6 удаа давтагдана.</p>
    <div class="grid">
      <article class="card"><span class="icon" aria-hidden="true">😌</span><h3>1. Хөнгөн нойр (N1)</h3><p>1–7 минут. Сэрүүн байдлаас нойрт шилжих үе. Булчин суларч, амархан сэрнэ.</p></article>
      <article class="card"><span class="icon" aria-hidden="true">😴</span><h3>2. Хөнгөн нойр (N2)</h3><p>Нийт нойрны тал орчим хувь. Зүрхний цохилт удааширч, биеийн хэм буурч, тархи мэдээлэл боловсруулна.</p></article>
      <article class="card"><span class="icon" aria-hidden="true">🌌</span><h3>3. Гүн нойр (N3)</h3><p>Ойролцоогоор 15–25%. Эд эс нөхөн сэргэж, өсөлтийн даавар ялгарч, дархлаа дэмжигдэнэ. Сэрээхэд хэцүү.</p></article>
      <article class="card"><span class="icon" aria-hidden="true">💭</span><h3>4. REM нойр</h3><p>Ойролцоогоор 20–25%. Нүд хурдан хөдөлж, тод зүүд зүүдэлнэ. Ой тогтоолт, сэтгэл хөдлөлөө зохицуулахад чухал.</p></article>
    </div>
  </section>

  <!-- ===== Алтан дүрмүүд ===== -->
  <section class="wrap" id="rules" aria-labelledby="ruTitle" data-read>
    <h2 id="ruTitle">Бат бөх унтах 6 алтан дүрэм</h2>
    <p class="lead">Жижиг дадлууд хамтдаа том өөрчлөлт авчирна.</p>
    <div class="grid">
      <article class="card"><span class="icon" aria-hidden="true">⏰</span><h3>1. Тогтмол цагтай бай</h3><p>Амралтын өдрүүдэд ч ойролцоогоор нэг цагт унтаж, нэг цагт босоорой.</p></article>
      <article class="card"><span class="icon" aria-hidden="true">📵</span><h3>2. Дэлгэцээс хол бай</h3><p>Унтахаас 30–60 минутын өмнө утас, компьютер, зурагтаа унтраагаарай.</p></article>
      <article class="card"><span class="icon" aria-hidden="true">☕</span><h3>3. Кофеинээ хязгаарла</h3><p>Үдээс хойш кофе, хүчтэй цай, энергийн ундаа уухаас зайлсхийгээрэй.</p></article>
      <article class="card"><span class="icon" aria-hidden="true">🌡️</span><h3>4. Өрөөгөө тохижуул</h3><p>Харанхуй, чимээгүй, сэрүүвтэр (ойролцоогоор 16–19°C) өрөө нойронд тустай.</p></article>
      <article class="card"><span class="icon" aria-hidden="true">🍲</span><h3>5. Орой хөнгөн хоолло</h3><p>Унтахаас 2–3 цагийн өмнө хүнд, өөх тостой хоол болон согтууруулах ундаанаас татгалзаарай.</p></article>
      <article class="card"><span class="icon" aria-hidden="true">🧘</span><h3>6. Тайвшрах зуршилтай бай</h3><p>Бүлээн шүршүүр, ном унших, удаан амьсгалах дасгал биеийг нойронд бэлддэг.</p></article>
    </div>
  </section>

  <!-- ===== Видео зөвлөгөө ===== -->
  <section class="wrap" id="video" aria-labelledby="viTitle">
    <h2 id="viTitle">Видео зөвлөгөө</h2>
    <p class="lead">Нойроо сайжруулах зөвлөгөөг бичлэгээс үзээрэй.</p>
    <div class="narrow card">
      <div class="video" id="videoBox">
        <a href="https://youtu.be/vuafjTUxzeI" target="_blank" rel="noopener"><span><span aria-hidden="true">▶</span> Бичлэг үзэх</span></a>
      </div>
      <p class="note">Бичлэг гарахгүй бол <a href="https://youtu.be/vuafjTUxzeI" target="_blank" rel="noopener">YouTube дээр үзэх (шинэ цонхонд нээгдэнэ)</a>.</p>
    </div>
  </section>

  <!-- ===== Захиалга ===== -->
  <section class="wrap" id="subscribe" aria-labelledby="subTitle">
    <h2 id="subTitle">Нойрны зөвлөгөө хүлээн авах</h2>
    <p class="lead">Имэйл эсвэл утасны дугаараа үлдээгээрэй.</p>
    <div class="narrow">
      <form class="card js-form" data-subject="Нойрны зөвлөгөөний захиалга">
        <div class="field">
          <label for="subContact">Имэйл эсвэл утасны дугаар</label>
          <input id="subContact" name="Имэйл эсвэл утас" data-contact required placeholder="name@example.com эсвэл 99112233" aria-describedby="subStatus">
        </div>
        <button class="btn main" type="submit"><span aria-hidden="true">🔔</span> Захиалах</button>
        <p class="status" id="subStatus" role="status" aria-live="polite"></p>
      </form>
    </div>
  </section>

  <!-- ===== Админ руу зурвас ===== -->
  <section class="wrap" id="contact" aria-labelledby="coTitle">
    <h2 id="coTitle">Асуулт илгээх</h2>
    <p class="lead">Нойртой холбоотой асуулт байвал бидэнд бичээрэй.</p>
    <div class="narrow">
      <form class="card js-form" data-subject="Нойрны вэбээс ирсэн асуулт">
        <div class="field"><label for="cName">Нэр</label><input id="cName" name="Нэр" required autocomplete="name"></div>
        <div class="field"><label for="cContact">Имэйл эсвэл утас</label><input id="cContact" name="Имэйл эсвэл утас" data-contact required></div>
        <div class="field"><label for="cHours">Унтсан цаг (заавал биш)</label><input id="cHours" name="Унтсан цаг" placeholder="Жишээ: 6.5 цаг"></div>
        <div class="field"><label for="cMsg">Асуулт / Зурвас</label><textarea id="cMsg" name="Асуулт" required></textarea></div>
        <button class="btn main" type="submit"><span aria-hidden="true">✉️</span> Илгээх</button>
        <p class="status" role="status" aria-live="polite"></p>
      </form>
    </div>
  </section>
</main>

<!-- ===== Хөл хэсэг ===== -->
<footer>
  <h2>Холбоо барих</h2>
  <address class="contacts" style="font-style:normal">
    <a class="btn" href="tel:+97695621558"><span aria-hidden="true">📞</span> Утас: 95621558</a>
    <a class="btn" href="mailto:uinine18@gmail.com"><span aria-hidden="true">📧</span> uinine18@gmail.com</a>
  </address>
  <p class="note">Энэ сайтын мэдээлэл ерөнхий зориулалттай бөгөөд эмчийн онош, зөвлөгөөг орлохгүй.</p>
  <p class="note">© <span id="year"></span> Сарны нойр · Esui Dechin</p>
</footer>

<script>
/* ===== A. Тохиргоо =====
   Formspree ашиглах бол өөрийн endpoint-оо энд хийнэ. Жишээ: "https://formspree.io/f/abcdwxyz"
   Хоосон үед форм нь хэрэглэгчийн имэйл програмыг mailto-оор нээнэ. */
const FORMSPREE_URL = "";
const ADMIN_EMAIL = "uinine18@gmail.com";

const $ = s => document.querySelector(s);
const $$ = s => [...document.querySelectorAll(s)];
const root = document.documentElement;
const store = {
  get(k){ try { return localStorage.getItem(k) } catch { return null } },
  set(k,v){ try { localStorage.setItem(k,v) } catch {} }
};

/* ===== B. Оддыг үүсгэх ===== */
for (let i = 0; i < 110; i++) {
  const s = document.createElement('span'), size = Math.random()*2.4 + 1;
  s.className = 'star';
  s.style.cssText = `left:${Math.random()*100}%;top:${Math.random()*100}%;width:${size}px;height:${size}px;--d:${2+Math.random()*4}s;animation-delay:${Math.random()*4}s`;
  $('#sky').appendChild(s);
}
$('#year').textContent = new Date().getFullYear();

/* ===== C. Үсгийн хэмжээ (87.5%–200%) ===== */
const sizes = [87.5, 100, 112.5, 125, 150, 175, 200];
let si = sizes.indexOf(Number(store.get('fontSize') || 100));
if (si < 0) si = 1;
function applyFont(){ root.style.fontSize = sizes[si] + '%'; store.set('fontSize', sizes[si]); }
applyFont();
$$('[data-font]').forEach(b => b.addEventListener('click', () => {
  const d = +b.dataset.font;
  si = d ? Math.min(sizes.length-1, Math.max(0, si+d)) : 1;
  applyFont();
  $('#ttsMsg').textContent = 'Үсгийн хэмжээ: ' + sizes[si] + '%';
}));

/* ===== D. Өндөр контраст ба хөдөлгөөн зогсоох ===== */
function setupToggle(btn, cls){
  const set = on => { root.classList.toggle(cls, on); btn.setAttribute('aria-pressed', on); store.set(cls, on ? '1' : '') };
  set(store.get(cls) === '1');
  btn.addEventListener('click', () => set(!root.classList.contains(cls)));
}
setupToggle($('#hcBtn'), 'hc');
setupToggle($('#calmBtn'), 'calm');

/* ===== E. Text-to-Speech ===== */
const synth = window.speechSynthesis;
if (synth) synth.getVoices();
function speak(text){
  const msg = $('#ttsMsg');
  if (!synth) { msg.textContent = 'Таны браузер дуугаар унших боломжгүй байна.'; return }
  synth.cancel();
  const voice = synth.getVoices().find(v => /^mn/i.test(v.lang));
  msg.textContent = voice ? 'Уншиж байна…'
    : 'Монгол хоолой олдсонгүй, дуудлага буруу эсвэл дуугүй байж болно. Microsoft Edge браузераар нээж үзнэ үү.';
  // Урт текстийг өгүүлбэрээр хуваана (зарим браузер урт текстийг дундаас нь таслдаг)
  (text.match(/[^.!?\n]+[.!?]*/g) || []).map(t => t.trim()).filter(Boolean).forEach(t => {
    const u = new SpeechSynthesisUtterance(t);
    u.lang = 'mn-MN'; u.rate = .95;
    if (voice) u.voice = voice;
    synth.speak(u);
  });
}
function readable(el){
  const c = el.cloneNode(true);
  c.querySelectorAll('[aria-hidden=true],svg,.btns').forEach(x => x.remove());
  c.querySelectorAll('h1,h2,h3,p,li').forEach(x => x.append('.\n'));
  return c.textContent;
}
$('#readPage').addEventListener('click', () => speak($$('[data-read]').map(readable).join('\n')));
$('#readResult').addEventListener('click', () => {
  const r = $('#resultLive');
  speak(r.textContent.trim() ? readable(r) : 'Дүгнэлт хараахан гараагүй байна. Эхлээд дүгнэлт харах товчийг дарна уу.');
});
$('#stopRead').addEventListener('click', () => { synth?.cancel(); $('#ttsMsg').textContent = 'Уншилт зогслоо.' });
window.addEventListener('pagehide', () => synth?.cancel());

/* ===== F. Нойрны шинжилгээ ===== */
const AGES = {
  child:  {name:'хүүхэд',        min:9, max:12},
  teen:   {name:'өсвөр насны хүн', min:8, max:10},
  adult:  {name:'насанд хүрэгч', min:7, max:9},
  senior: {name:'ахмад настан',  min:7, max:8}
};
const state = {age:'adult', mode:'times'};
$$('[data-group]').forEach(g => g.addEventListener('click', e => {
  const b = e.target.closest('.choice'); if (!b) return;
  g.querySelectorAll('.choice').forEach(x => x.setAttribute('aria-pressed', x === b));
  state[g.dataset.group] = b.dataset.value;
  const total = state.mode === 'total';
  $('#bedField').hidden = total;
  $('#totalField').hidden = !total;
  $('#wakeLabel').textContent = total ? 'Маргааш сэрэх цаг' : 'Сэрсэн цаг';
  $('#resultLive').textContent = '';
}));

const toMin = t => { const [h,m] = t.split(':').map(Number); return h*60 + m };
const toTime = n => { n = ((n % 1440) + 1440) % 1440; return String(Math.floor(n/60)).padStart(2,'0') + ':' + String(n%60).padStart(2,'0') };
const fmt = n => Math.floor(n/60) + ' цаг' + (n%60 ? ' ' + n%60 + ' минут' : '');

function advice(mins, a){
  const h = mins/60;
  if (h < a.min - 1) return {icon:'⚠️', title:'Та хэт бага унтсан байна', intro:'Дутуу нойр анхаарал, ой тогтоолт, дархлаа, сэтгэл санаанд сөргөөр нөлөөлдөг. Удаан үргэлжилбэл зүрх судасны өвчин, чихрийн шижингийн эрсдэл нэмэгдэнэ.',
    tips:['Өнөө орой 30–60 минутаар эрт унтаарай.','Өдөр нөхөх бол 15 цагаас өмнө 20–30 минут л дуг хийгээрэй.','Нойрмог үедээ машин бүү жолоодоорой.']};
  if (h < a.min) return {icon:'🌗', title:'Нойр тань бага зэрэг дутуу байна', intro:'Та санал болгох хэмжээнд ойрхон байна. Бага зэргийн өөрчлөлт хангалттай.',
    tips:['Унтах цагаа 15 минутаар аажим урагшлуул.','Үдээс хойш кофеин бүү хэрэглэ.','Унтахаас өмнөх дэлгэцийн хугацааг багасга.']};
  if (h <= a.max) return {icon:'🎉', title:'Баяр хүргэе! Та сайн унтжээ', intro:'Таны нойрны хугацаа насанд тань тохирсон хэмжээнд байна. Ингээд үргэлжлүүлээрэй!',
    tips:['Унтах, босох цагаа тогтмол хадгал.','Өдөрт 30 минут орчим хөдөлгөөн хий.','Ус хангалттай ууж, өглөөний цайгаа алгасах хэрэггүй.']};
  return {icon:'☀️', title:'Та хэт их унтсан байна', intro:'Нөхөж унтах, стресс, нойрны чанар муу байх, нойрны апноэ, цус багадалт, бамбай булчирхайн өөрчлөлт зэрэг нь их унтах, нойрмоглох шалтгаан байж болно.',
    tips:['Босоод эхний 30 минутад нарны гэрэлд гараарай. Энэ нь биеийн цагийг тохируулна.','Өглөө 10–15 минут сунгалт эсвэл алхалт хийгээрэй.','Их унтсан ч байнга ядардаг бол эмчид үзүүлээрэй.']};
}

$('#sleepForm').addEventListener('submit', e => {
  e.preventDefault();
  const err = $('#sleepError'), out = $('#resultLive');
  err.textContent = ''; out.textContent = '';
  const fail = (m, el) => { err.textContent = m; el.focus() };
  const wake = $('#wake'); let mins;
  if (!wake.value) return fail('Сэрэх / сэрсэн цагаа бүтэн оруулна уу.', wake);
  if (state.mode === 'times') {
    const bed = $('#bed');
    if (!bed.value) return fail('Унтсан цагаа бүтэн оруулна уу.', bed);
    mins = (toMin(wake.value) - toMin(bed.value) + 1440) % 1440; // шөнө дундыг давсан тооцоо
    if (!mins) return fail('Унтсан ба сэрсэн цаг ижил байна. Шалгаад дахин оруулна уу.', bed);
  } else {
    const t = $('#total'), v = parseFloat(t.value);
    if (!(v >= .5 && v <= 24)) return fail('Нийт цагаа 0.5-аас 24-ийн хооронд оруулна уу.', t);
    mins = Math.round(v*60);
  }
  const a = AGES[state.age], r = advice(mins, a);
  // 90 минутын мөчлөг + унтаж амжих 15 минут
  let ns = [3,4,5,6,7,8].filter(n => n*1.5 >= a.min && n*1.5 <= a.max);
  const cycles = ns.reverse().map(n =>
    `<li><b>${toTime(toMin(wake.value) - n*90 - 15)}</b> цагт орондоо орох: ${n} мөчлөг (${fmt(n*90)} нойр)</li>`).join('');
  // Уншигч өөрчлөлтийг найдвартай мэдрэхийн тулд бага зэрэг хүлээгээд оруулна
  setTimeout(() => {
    out.innerHTML = `<div class="card result">
      <p><span aria-hidden="true">${r.icon}</span> Таны нийт нойр:</p>
      <p class="hours">${fmt(mins)}</p>
      <h3>${r.title}</h3>
      <p>Санал болгох хэмжээ (${a.name}): ${a.min}–${a.max} цаг. ${r.intro}</p>
      <h3>Зөвлөгөө</h3>
      <ul>${r.tips.map(t => `<li>${t}</li>`).join('')}</ul>
      <h3>${wake.value} цагт сэргэг босохын тулд</h3>
      <ul class="cycles">${cycles}</ul>
      <p class="note">Унтаж амжих 15 минутыг оруулж тооцсон. Мөчлөгийн урт хүн бүрд өөр (ойролцоогоор 70–120 минут).</p>
    </div>`;
    out.firstElementChild.scrollIntoView({block:'nearest'});
  }, 120);
});

/* ===== Видео: сайт интернэтэд байвал дотроо тоглуулна.
   Файлаар (file://) нээсэн үед YouTube дотор тоглохыг зөвшөөрдөггүй тул холбоосоор нээнэ. ===== */
if (location.protocol.startsWith('http')) {
  $('#videoBox').innerHTML = '<iframe src="https://www.youtube-nocookie.com/embed/vuafjTUxzeI" title="Нойрны зөвлөгөөний видео бичлэг" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="encrypted-media; picture-in-picture; fullscreen" allowfullscreen></iframe>';
}

/* ===== G. Захиалга ба холбоо барих форм ===== */
$$('.js-form').forEach(form => form.addEventListener('submit', async e => {
  e.preventDefault();
  const status = form.querySelector('.status');
  const c = form.querySelector('[data-contact]'), v = c.value.trim();
  const ok = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v) || /^(\+?976)?\d{8}$/.test(v.replace(/[\s-]/g,''));
  c.setAttribute('aria-invalid', !ok);
  if (!ok) { status.textContent = 'Зөв имэйл хаяг эсвэл 8 оронтой утасны дугаар оруулна уу.'; c.focus(); return }
  const data = new FormData(form);
  if (FORMSPREE_URL) {
    const btn = form.querySelector('[type=submit]');
    btn.disabled = true; status.textContent = 'Илгээж байна…';
    try {
      data.append('_subject', form.dataset.subject);
      const res = await fetch(FORMSPREE_URL, {method:'POST', body:data, headers:{Accept:'application/json'}});
      if (!res.ok) throw new Error(res.status);
      form.reset(); status.textContent = '✅ Баярлалаа! Таны мэдээлэл амжилттай илгээгдлээ.';
    } catch {
      status.textContent = 'Илгээж чадсангүй. Дахин оролдох эсвэл ' + ADMIN_EMAIL + ' хаягаар бичнэ үү.';
    } finally { btn.disabled = false }
  } else {
    const body = [...data].filter(([,x]) => x.trim()).map(([k,x]) => k + ': ' + x).join('\n');
    location.href = `mailto:${ADMIN_EMAIL}?subject=${encodeURIComponent(form.dataset.subject)}&body=${encodeURIComponent(body)}`;
    status.textContent = '✅ Имэйл програм руу шилжүүлж байна. Нээгдсэн цонхонд "Send / Илгээх" товчийг дарж дуусгана уу. Нээгдэхгүй бол ' + ADMIN_EMAIL + ' хаяг руу бичнэ үү.';
  }
}));
</script>
</body>
</html>
