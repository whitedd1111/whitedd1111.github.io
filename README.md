# whitedd1111.github.io
<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>Технологии 2036</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap">
<style>
/* Layout: floating glass navigation over a drifting colour field; hero scene, then tool-like glass panels */
:root{
  --bg:#e9eefb; --fg:#101426; --muted:#4b536d; --accent:#2f5bf0; --accent2:#8a3ffc;
  --glass:rgba(255,255,255,.46); --glass-strong:rgba(255,255,255,.78); --edge:rgba(255,255,255,.85);
  --line:rgba(24,34,76,.12); --shadow:0 18px 50px -18px rgba(37,52,120,.35);
  --b1:#8fb4ff; --b2:#d3a6ff; --b3:#8ee8e0; --b4:#ffc2a8; --good:#12875a; --bad:#c43d4b;
  --font:-apple-system,BlinkMacSystemFont,"SF Pro Display","Manrope","Segoe UI",sans-serif;
  --spring:cubic-bezier(.34,1.56,.64,1);
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --bg:#090c1a; --fg:#f2f4ff; --muted:#adb5d3; --accent:#7ea0ff; --accent2:#bd8cff;
  --glass:rgba(30,37,68,.46); --glass-strong:rgba(28,34,62,.86); --edge:rgba(255,255,255,.16);
  --line:rgba(255,255,255,.12); --shadow:0 18px 50px -18px rgba(0,0,0,.7);
  --b1:#2b4bc4; --b2:#6a2fb0; --b3:#0f6f78; --b4:#8a3a55; --good:#4ad79b; --bad:#ff8590; color-scheme:dark}}
:root[data-theme="dark"]{
  --bg:#090c1a; --fg:#f2f4ff; --muted:#adb5d3; --accent:#7ea0ff; --accent2:#bd8cff;
  --glass:rgba(30,37,68,.46); --glass-strong:rgba(28,34,62,.86); --edge:rgba(255,255,255,.16);
  --line:rgba(255,255,255,.12); --shadow:0 18px 50px -18px rgba(0,0,0,.7);
  --b1:#2b4bc4; --b2:#6a2fb0; --b3:#0f6f78; --b4:#8a3a55; --good:#4ad79b; --bad:#ff8590; color-scheme:dark}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--fg);font:16px/1.6 var(--font);-webkit-font-smoothing:antialiased;overflow-x:hidden;
  padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
.field{position:fixed;inset:0;z-index:-1;overflow:hidden;pointer-events:none}
.field i{position:absolute;width:55vmax;height:55vmax;border-radius:50%;filter:blur(60px);opacity:.75;animation:drift 22s ease-in-out infinite alternate}
.field i:nth-child(1){background:var(--b1);left:-18vmax;top:-14vmax}
.field i:nth-child(2){background:var(--b2);right:-20vmax;top:8vh;animation-delay:-7s}
.field i:nth-child(3){background:var(--b3);left:8vw;bottom:-28vmax;animation-delay:-13s}
.field i:nth-child(4){background:var(--b4);right:4vw;bottom:-34vmax;animation-delay:-3s;opacity:.55}
@keyframes drift{to{transform:translate(9vw,7vh) scale(1.15)}}
.wrap{max-width:1120px;margin:0 auto}
section{padding-top:96px;scroll-margin-top:12px}
h1,h2,h3{line-height:1.12;text-wrap:balance;letter-spacing:-.025em}
h1{font-size:clamp(2.4rem,6.4vw,4.6rem);font-weight:800}
h2{font-size:clamp(1.8rem,3.8vw,2.8rem);font-weight:800}
h3{font-size:1.18rem;font-weight:700}
.sub{color:var(--muted);max-width:62ch;margin:12px 0 28px}
a{color:var(--accent)}
button,input{font:inherit;color:inherit}
:focus-visible{outline:3px solid var(--accent);outline-offset:3px}

.glass{position:relative;background:var(--glass);border:1px solid var(--edge);border-radius:28px;
  -webkit-backdrop-filter:blur(26px) saturate(180%);backdrop-filter:blur(26px) saturate(180%);
  box-shadow:var(--shadow),inset 0 1px 0 var(--edge),inset 0 -12px 28px -20px var(--edge)}
.glass::after{content:"";position:absolute;inset:0;border-radius:inherit;pointer-events:none;opacity:0;transition:opacity .35s;
  background:radial-gradient(260px circle at var(--mx,50%) var(--my,0%),rgba(255,255,255,.32),transparent 62%)}
.glass:hover::after{opacity:1}
.press{cursor:pointer;overflow:hidden;transition:transform .45s var(--spring),box-shadow .3s,background .3s}
.press:hover{transform:translateY(-3px)}
.press:active{transform:scale(.95);transition-duration:.1s}
.ripple{position:absolute;border-radius:50%;pointer-events:none;background:currentColor;opacity:.18;transform:scale(0);animation:rip .65s ease-out forwards}
@keyframes rip{to{transform:scale(1);opacity:0}}

.nav{position:sticky;top:calc(env(safe-area-inset-top,0px) + 10px);z-index:20;display:flex;align-items:center;gap:4px;margin:10px auto 0;width:fit-content;max-width:100%;padding:6px;border-radius:99px}
.links{display:flex;gap:2px;overflow-x:auto;scrollbar-width:none;position:relative;min-width:0}
.links a{position:relative;z-index:1;text-decoration:none;color:var(--fg);font-size:.9rem;font-weight:600;padding:8px 14px;border-radius:99px;white-space:nowrap;transition:transform .3s var(--spring)}
.links a:active{transform:scale(.92)}
.pill{position:absolute;top:0;bottom:0;left:0;width:0;border-radius:99px;background:var(--glass-strong);box-shadow:0 4px 14px -6px rgba(20,30,90,.4);transition:left .45s var(--spring),width .45s var(--spring)}
.theme{flex:none;width:38px;height:38px;border-radius:50%;border:0;background:var(--glass-strong);display:grid;place-items:center;position:relative}
.theme svg{width:20px;height:20px;transition:transform .6s var(--spring)}
.theme:hover svg{transform:rotate(45deg)}

.hero{display:grid;grid-template-columns:1.05fr .95fr;gap:24px;align-items:center;padding-top:56px}
.hero p{font-size:1.1rem;color:var(--muted);max-width:50ch;margin:20px 0 28px}
.grad{background:linear-gradient(100deg,var(--accent),var(--accent2));-webkit-background-clip:text;background-clip:text;color:transparent}
.row{display:flex;flex-wrap:wrap;gap:12px}
.btn{position:relative;display:inline-block;text-decoration:none;border:1px solid var(--edge);border-radius:99px;padding:13px 24px;font-weight:700;background:var(--glass);color:var(--fg);-webkit-backdrop-filter:blur(20px);backdrop-filter:blur(20px)}
.btn.main{background:linear-gradient(120deg,#2f5bf0,#7c37e8);color:#fff;border-color:rgba(255,255,255,.35);box-shadow:0 14px 30px -12px rgba(75,60,230,.8)}
.scene{position:relative;aspect-ratio:1;width:100%;max-width:500px;margin:0 auto;perspective:900px}
.stage{position:absolute;inset:0;transform-style:preserve-3d;transition:transform .25s ease-out}
.stage>svg{position:absolute;inset:8%;width:84%;height:84%}
.orbit{position:absolute;width:20%;animation:float 5s ease-in-out infinite alternate;cursor:pointer;background:none;border:0;padding:0}
.orbit svg{display:block;width:100%;transition:transform .45s var(--spring)}
.orbit:hover svg{transform:scale(1.18) rotate(-8deg)}
.orbit:active svg{transform:scale(.9)}
@keyframes float{from{translate:0 -8px}to{translate:0 10px}}

.cards{display:grid;grid-template-columns:repeat(6,1fr);gap:18px}
.tech{grid-column:span 2;text-align:left;padding:24px;display:flex;flex-direction:column;gap:10px;font:inherit;color:inherit}
.tech:nth-child(n+4){grid-column:span 3}
.tech .ic{width:88px;display:block;transition:transform .5s var(--spring)}
.tech:hover .ic{transform:translateY(-6px) rotate(-7deg) scale(1.1)}
.tech span.d{color:var(--muted)}
.more{font-weight:700;color:var(--accent);margin-top:auto}

.seg{display:flex;flex-wrap:wrap;gap:6px;padding:6px;border-radius:22px;width:fit-content;max-width:100%;margin-bottom:18px}
.seg button{position:relative;border:0;background:transparent;padding:10px 18px;border-radius:99px;font-weight:700;font-size:.94rem}
.seg button[aria-selected="true"]{background:var(--glass-strong);box-shadow:0 6px 16px -8px rgba(20,30,90,.45)}
.sphere{display:grid;grid-template-columns:1fr 1fr;gap:28px;padding:28px;align-items:center}
.sphere>*{min-width:0}
.sphere svg{width:100%;height:auto;display:block;border-radius:20px}
.sphere ul{list-style:none;margin-top:16px;display:grid;gap:10px}
.sphere li{padding:10px 14px;border-radius:14px;background:var(--glass);border:1px solid var(--line)}
.pop{animation:popin .55s var(--spring)}
@keyframes popin{from{opacity:.2;transform:translateY(14px) scale(.97)}}

.two{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.two>*{min-width:0}
.panel{padding:28px}
.list{list-style:none;display:grid;gap:12px;margin-top:16px}
.list li{display:flex;gap:12px;align-items:flex-start}
.list b.m{flex:none;width:26px;height:26px;border-radius:9px;display:grid;place-items:center;color:#fff;background:var(--good);line-height:1}
.list.minus b.m{background:var(--bad)}
.list.minus b.m,.list b.m{box-shadow:inset 0 -3px 0 rgba(0,0,0,.22),inset 0 1px 0 rgba(255,255,255,.4)}

.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-bottom:18px}
.stat{padding:20px 24px}
.stat strong{display:block;font-size:2.6rem;line-height:1.1;font-variant-numeric:tabular-nums}
.stat span{color:var(--muted);font-size:.94rem}
.poll{padding:28px}
.q{margin-bottom:18px}
.bars{display:grid;gap:10px}
.bar{position:relative;width:100%;text-align:left;border:1px solid var(--line);background:var(--glass);border-radius:18px;padding:14px 16px;display:flex;justify-content:space-between;gap:12px;align-items:center}
.bar i{position:absolute;left:0;top:0;bottom:0;width:var(--w);background:linear-gradient(90deg,rgba(47,91,240,.34),rgba(138,63,252,.42));border-radius:inherit;transform-origin:left;animation:grow .9s var(--spring) backwards}
@keyframes grow{from{transform:scaleX(0)}}
.bar span{position:relative}
.bar .n{white-space:nowrap;font-weight:800;font-variant-numeric:tabular-nums}
.bar[aria-pressed="true"]{border-color:var(--accent);box-shadow:0 0 0 2px var(--accent)}
.note{margin-top:16px;padding:14px 18px;border-radius:16px;background:var(--glass);border:1px solid var(--line)}
.hint{color:var(--muted);font-size:.9rem;margin-top:10px}

.safe{display:grid;grid-template-columns:1.4fr 1fr;gap:18px;align-items:start}
.safe>*{min-width:0}
.checks{padding:14px;display:grid;gap:6px}
.checks label{display:flex;gap:14px;padding:13px 14px;border-radius:18px;cursor:pointer;transition:background .25s,transform .35s var(--spring)}
.checks label:hover{background:var(--glass-strong);transform:translateX(4px)}
.checks label:active{transform:scale(.98)}
.checks input{appearance:none;-webkit-appearance:none;flex:none;width:28px;height:28px;border-radius:10px;border:2px solid var(--line);background:var(--glass-strong);display:grid;place-items:center;cursor:pointer;transition:transform .4s var(--spring),background .25s}
.checks input:checked{background:var(--good);border-color:transparent;transform:scale(1.12)}
.checks input:checked::after{content:"";width:6px;height:12px;border:solid #fff;border-width:0 3px 3px 0;transform:rotate(45deg) translate(-1px,-1px)}
.checks small{display:block;color:var(--muted);font-size:.9rem;line-height:1.45}
.side{display:grid;gap:18px}
.ring{display:block;width:160px;margin:6px auto 12px;transform:rotate(-90deg)}
.ring circle{fill:none;stroke-width:12}
#ringv{transition:stroke-dashoffset .8s var(--spring);stroke-linecap:round}
.center{text-align:center}
.pw{width:100%;margin:14px 0 12px;padding:13px 16px;border-radius:16px;border:1px solid var(--line);background:var(--glass-strong)}
.meter{height:12px;border-radius:99px;background:var(--line);overflow:hidden}
.meter i{display:block;height:100%;width:0;border-radius:inherit;transition:width .5s var(--spring),background .3s}

.flips{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.flip{perspective:900px;border:0;background:none;padding:0;cursor:pointer;min-width:0;text-align:left}
.flip .in{display:grid;transform-style:preserve-3d;transition:transform .7s var(--spring)}
.flip[aria-pressed="true"] .in{transform:rotateY(180deg)}
.flip:hover .in{transform:rotateY(10deg) translateY(-4px)}
.flip[aria-pressed="true"]:hover .in{transform:rotateY(170deg) translateY(-4px)}
.face{grid-area:1/1;backface-visibility:hidden;-webkit-backface-visibility:hidden;min-height:190px;padding:22px;display:flex;flex-direction:column;justify-content:space-between;gap:12px}
.face.back{transform:rotateY(180deg);background:var(--glass-strong)}
.face svg{width:68px}

.final{padding:36px}
.final ol{margin:18px 0 0 22px;display:grid;gap:10px;max-width:70ch}
footer{padding:48px 0 40px;color:var(--muted);font-size:.9rem;display:grid;gap:8px}
footer ul{margin-left:18px}

dialog{margin:auto;border:0;padding:0;background:transparent;color:var(--fg);width:min(560px,calc(100% - 32px));max-height:min(86vh,760px)}
dialog[open]{animation:sheet .5s var(--spring)}
dialog.closing{animation:out .22s ease-in forwards}
@keyframes sheet{from{opacity:0;transform:translateY(60px) scale(.88)}}
@keyframes out{to{opacity:0;transform:translateY(40px) scale(.94)}}
dialog::backdrop{background:rgba(8,12,32,.42);-webkit-backdrop-filter:blur(8px);backdrop-filter:blur(8px)}
.sheet{padding:28px;background:var(--glass-strong)}
.sheet .ic{width:96px;display:block;animation:spin 1s var(--spring)}
@keyframes spin{from{transform:rotate(-40deg) scale(.5)}}
.sheet h4{margin:18px 0 4px;font-size:1rem}
.close{position:absolute;right:16px;top:16px;z-index:2;width:40px;height:40px;border-radius:50%;border:1px solid var(--line);background:var(--glass);font-size:1.3rem;line-height:1}

@media (max-width:860px){
  .hero,.sphere,.two,.safe{grid-template-columns:1fr}
  .hero{padding-top:36px}
  .tech,.tech:nth-child(n+4){grid-column:span 3}
  .tech:last-child{grid-column:span 6}
  .flips{grid-template-columns:1fr 1fr}
  .nav{width:100%}
  section{padding-top:68px}
}
@media (max-width:560px){
  .tech,.tech:nth-child(n+4),.tech:last-child{grid-column:span 6}
  .stats,.flips{grid-template-columns:1fr}
  .panel,.poll,.final,.sphere{padding:20px}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important;transition:none!important}
  html{scroll-behavior:auto}
}
</style>

<div class="field" aria-hidden="true"><i></i><i></i><i></i><i></i></div>
<div class="wrap">

<nav class="nav glass" aria-label="Разделы">
  <div class="links" id="links">
    <span class="pill" id="pill"></span>
    <a href="#tech">Технологии</a><a href="#life">Жизнь</a><a href="#poll">Опрос</a><a href="#safety">Безопасность</a><a href="#words">Словарь</a><a href="#final">Выводы</a>
  </div>
  <button class="theme press" id="theme" aria-label="Сменить тему"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="4.5"/><path d="M12 2v2M12 20v2M2 12h2M20 12h2M5 5l1.5 1.5M17.500 17.5L19 19M5 19l1.5-1.500M17.5 6.500L19 5"/></svg></button>
</nav>

<header class="hero">
  <div>
    <h1>Какой будет жизнь <span class="grad">в&nbsp;2036&nbsp;году?</span></h1>
    <p>Искусственный интеллект, роботы, беспилотные машины и новая медицина. Здесь можно узнать, что это такое, что думают о них люди и как защитить себя в цифровом мире.</p>
    <div class="row">
      <a class="btn main press" href="#tech">Смотреть технологии</a>
      <a class="btn press" href="#poll">Ответить на опрос</a>
    </div>
  </div>
  <div class="scene" id="scene">
    <div class="stage" id="stage">
      <svg viewBox="0 0 400 400" role="img" aria-label="Робот на стеклянной платформе">
        <defs>
          <radialGradient id="hb" cx=".35" cy=".28" r=".85"><stop offset="0" stop-color="#fff"/><stop offset=".55" stop-color="#cdd8ff"/><stop offset="1" stop-color="#7d8fe0"/></radialGradient>
          <linearGradient id="hs" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#232b5c"/><stop offset="1" stop-color="#0b0f2a"/></linearGradient>
          <linearGradient id="hp" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#fff" stop-opacity=".75"/><stop offset="1" stop-color="#8fa4ff" stop-opacity=".25"/></linearGradient>
        </defs>
        <ellipse cx="200" cy="200" rx="188" ry="78" fill="none" stroke="#8b7cf6" stroke-opacity=".45" stroke-width="1.5" transform="rotate(-18 200 200)"/>
        <ellipse cx="200" cy="344" rx="132" ry="34" fill="#4a5ac0" opacity=".28"/>
        <ellipse cx="200" cy="332" rx="132" ry="34" fill="url(#hp)" stroke="#fff" stroke-opacity=".8"/>
        <path d="M130 322c0-62 26-92 70-92s70 30 70 92c-36 18-104 18-140 0z" fill="url(#hb)"/>
        <circle cx="200" cy="278" r="17" fill="url(#hs)"/><circle cx="200" cy="278" r="7" fill="#5ff0e0"><animate attributeName="r" values="5;9;5" dur="2.400s" repeatCount="indefinite"/></circle>
        <rect x="186" y="214" width="28" height="22" rx="8" fill="#8f9fe6"/>
        <line x1="200" y1="92" x2="200" y2="66" stroke="#8f9fe6" stroke-width="7" stroke-linecap="round"/><circle cx="200" cy="60" r="12" fill="#c58cff"/><circle cx="196" cy="56" r="4" fill="#fff"/>
        <circle cx="110" cy="158" r="20" fill="url(#hb)"/><circle cx="290" cy="158" r="20" fill="url(#hb)"/>
        <rect x="112" y="88" width="176" height="136" rx="62" fill="url(#hb)"/>
        <rect x="134" y="118" width="132" height="80" rx="38" fill="url(#hs)"/>
        <g fill="#5ff0e0"><ellipse cx="172" cy="153" rx="10" ry="13"><animate attributeName="ry" values="13;13;1;13" keyTimes="0;.92;.96;1" dur="4s" repeatCount="indefinite"/></ellipse><ellipse cx="228" cy="153" rx="10" ry="13"><animate attributeName="ry" values="13;13;1;13" keyTimes="0;.92;.96;1" dur="4s" repeatCount="indefinite"/></ellipse></g>
        <path d="M184 178q16 11 32 0" fill="none" stroke="#5ff0e0" stroke-width="5" stroke-linecap="round"/>
        <path d="M138 112q22-20 58-17" fill="none" stroke="#fff" stroke-width="8" stroke-linecap="round" opacity=".9"/>
      </svg>
    </div>
  </div>
</header>

<section id="tech">
  <h2>Пять технологий будущего</h2>
  <p class="sub">Нажмите на карточку: внутри объяснение, где это пригодится и о чём стоит помнить.</p>
  <div class="cards" id="cards"></div>
</section>

<section id="life">
  <h2>Что изменится вокруг нас</h2>
  <p class="sub">Выберите сферу.</p>
  <div class="seg glass" id="seg" role="tablist"></div>
  <div class="sphere glass" id="sphere"></div>
</section>

<section aria-labelledby="pm">
  <h2 id="pm">Две стороны прогресса</h2>
  <p class="sub">Технологии помогают, но не бывают без рисков.</p>
  <div class="two">
    <div class="panel glass"><h3>Что станет лучше</h3><ul class="list">
      <li><b class="m">+</b><span>Быстрее общаться и получать информацию</span></li>
      <li><b class="m">+</b><span>Точнее определять болезни и подбирать лечение</span></li>
      <li><b class="m">+</b><span>Учиться онлайн с электронными учебниками и помощниками</span></li>
      <li><b class="m">+</b><span>Передать роботам тяжёлую и однообразную работу</span></li>
    </ul></div>
    <div class="panel glass"><h3>Что может стать проблемой</h3><ul class="list minus">
      <li><b class="m">−</b><span>Сильная зависимость от устройств</span></li>
      <li><b class="m">−</b><span>Утечка личных данных</span></li>
      <li><b class="m">−</b><span>Сокращение некоторых рабочих мест</span></li>
      <li><b class="m">−</b><span>Распространение недостоверной информации</span></li>
    </ul></div>
  </div>
</section>

<section id="poll">
  <h2>Что думают люди</h2>
  <p class="sub">Анкетирование для проекта: 20 участников от 16 до 45 лет. Нажмите на свой вариант и сравните себя с участниками.</p>
  <div class="stats">
    <div class="stat glass"><strong class="grad">55%</strong><span>считают, что сильнее всего жизнь изменит ИИ</span></div>
    <div class="stat glass"><strong class="grad">40%</strong><span>больше всего боятся потерять работу из-за автоматизации</span></div>
    <div class="stat glass"><strong class="grad">65%</strong><span>доверят ИИ-врачу и автопилоту только под контролем человека</span></div>
  </div>
  <div class="seg glass" id="qseg" role="tablist"></div>
  <div class="poll glass" id="pollbox"></div>
</section>

<section id="safety">
  <h2>Цифровая безопасность</h2>
  <p class="sub">Отмечайте то, что уже делаете. Отметки сохраняются только в вашем браузере.</p>
  <div class="safe">
    <div class="checks glass" id="checks"></div>
    <div class="side">
      <div class="panel glass center">
        <h3>Ваша защита</h3>
        <svg class="ring" viewBox="0 0 120 120" aria-hidden="true">
          <defs><linearGradient id="rg"><stop stop-color="#2fd18c"/><stop offset="1" stop-color="#4f7cff"/></linearGradient></defs>
          <circle cx="60" cy="60" r="50" stroke="var(--line)"/><circle id="ringv" cx="60" cy="60" r="50" stroke="url(#rg)" stroke-dasharray="314.16" stroke-dashoffset="314.16"/>
        </svg>
        <p aria-live="polite"><strong id="score">0 из 7</strong><br><span id="verdict"></span></p>
      </div>
      <div class="panel glass">
        <h3>Насколько сильный пароль?</h3>
        <p class="hint">Придумайте похожий пример. Настоящий пароль вводить не нужно.</p>
        <input class="pw" id="pw" type="text" autocomplete="off" spellcheck="false" placeholder="Например: кот-любит-42-звезды" aria-label="Пример пароля">
        <div class="meter"><i id="meter"></i></div>
        <p class="hint" id="pwtext" aria-live="polite">Проверка идёт прямо на этой странице.</p>
      </div>
    </div>
  </div>
</section>

<section id="words">
  <h2>Словарь будущего</h2>
  <p class="sub">Нажмите на карточку, чтобы перевернуть.</p>
  <div class="flips" id="flips"></div>
</section>

<section id="final">
  <div class="final glass">
    <h2>Выводы проекта</h2>
    <ol>
      <li><strong>ИИ — главный двигатель будущего.</strong> Так считают 55% участников опроса.</li>
      <li><strong>Интерес соседствует с тревогой.</strong> 40% опасаются потери работы, 35% — утечки данных и киберугроз.</li>
      <li><strong>Человек должен сохранять контроль.</strong> 65% готовы доверять алгоритмам только вместе со специалистом.</li>
    </ol>
    <p class="note">Гипотеза проекта: за 10 лет технологии сделают жизнь удобнее, быстрее и более автоматизированной. По итогам работы она подтвердилась, а многое будет зависеть от того, как решат вопросы цифровой безопасности.</p>
  </div>
</section>

<footer>
  <strong>Источники</strong>
  <ul>
    <li>Каку М. Физика будущего. — М.: Альпина нон-фикшн, 2023.</li>
    <li>Шваб К. Четвёртая промышленная революция. — М.: Эксмо, 2022.</li>
    <li><a href="https://www.hse.ru/" target="_blank" rel="noopener">НИУ «Высшая школа экономики»</a></li>
    <li><a href="https://wciom.ru/analytical-reviews/analiticheskii-obzor/goroda-s-pristavkoi-tekhno" target="_blank" rel="noopener">ВЦИОМ: города с приставкой «техно»</a></li>
    <li><a href="https://www.csr.ru/" target="_blank" rel="noopener">Центр стратегических разработок</a></li>
  </ul>
  <p>Индивидуальный проект · МАОУ «СОШ № 41 г. Челябинска», 9 «Г» класс · Наставник: Трошина Виктория Дмитриевна · 2026</p>
</footer>
</div>

<dialog id="dlg" aria-labelledby="dt"><div class="sheet glass" id="sheet"></div></dialog>

<script>
(()=>{
const $=s=>document.querySelector(s);
let uid=0;
/* 3D icons: extruded rounded tile, gloss, raised glyph */
const G={
 ai:'<rect x="34" y="32" width="32" height="32" rx="8"/><path d="M42 32v-9M58 32v-9M42 73v-9M58 73v-9M34 40h-9M34 56h-9M75 40h-9M75 56h-9"/><circle cx="50" cy="48" r="5"/>',
 robot:'<rect x="29" y="36" width="42" height="34" rx="13"/><path d="M50 36V25M22 49v9M78 49v9M43 61h14"/><circle cx="50" cy="22" r="3"/><circle cx="41" cy="50" r="3"/><circle cx="59" cy="50" r="3"/>',
 vr:'<path d="M22 38q28-8 56 0v22q-4 9-15 8l-7-8q-6-5-12 0l-7 8q-11 1-15-8z"/><circle cx="37" cy="49" r="4"/><circle cx="63" cy="49" r="4"/>',
 car:'<path d="M24 62V52l7-3 7-13h24l7 13 7 3v10z"/><circle cx="36" cy="64" r="6"/><circle cx="64" cy="64" r="6"/><path d="M40 25q10-7 20 0"/>',
 dna:'<path d="M37 22c0 24 26 28 26 52M63 22c0 24-26 28-26 52M41 31h18M41 65h18M45 48h10"/>',
 shield:'<path d="M50 22l24 9v17q-3 20-24 28-21-8-24-28V31z"/><path d="M39 49l8 8 15-16"/>',
 lock:'<rect x="29" y="45" width="42" height="29" rx="8"/><path d="M37 45V36a13 13 0 0 1 26 0v9M50 56v7"/>',
 mask:'<circle cx="50" cy="42" r="17"/><path d="M26 76q3-17 24-17t24 17M43 40h2M56 40h2M43 50q7 4 14 0"/>',
 hook:'<path d="M54 22v35a13 13 0 0 1-26 0v-6l9 7"/><circle cx="54" cy="22" r="4"/><path d="M68 34v14M68 58v2"/>',
 net:'<circle cx="28" cy="34" r="6"/><circle cx="28" cy="66" r="6"/><circle cx="52" cy="50" r="7"/><circle cx="75" cy="34" r="6"/><circle cx="75" cy="66" r="6"/><path d="M33 38l13 8M33 62l13-8M58 46l12-8M58 54l12 8"/>',
 human:'<circle cx="50" cy="34" r="11"/><path d="M30 74q0-24 20-24t20 24"/><path d="M68 30l5 5 10-11"/>',
 keys:'<circle cx="39" cy="42" r="14"/><path d="M49 52l24 24M63 66l8-8M70 73l6-6"/><circle cx="36" cy="39" r="3"/>'
};
const C={ai:['#7aa2ff','#4a3fe0'],robot:['#ffb36b','#e2527a'],vr:['#e58bff','#7a35d8'],car:['#5fe3d2','#1478b8'],dna:['#7fe58a','#128a7a'],shield:['#69a8ff','#2448c8'],lock:['#ffd166','#e8772e'],mask:['#ff8fab','#b8327c'],hook:['#ff9a76','#c8374a'],net:['#8ec5ff','#6a45e0'],human:['#6fe0b0','#157f9c'],keys:['#b39bff','#4c46c9']};
function icon(k){
 const n='g'+(uid++),[a,b]=C[k];
 return `<svg viewBox="0 0 100 108" aria-hidden="true"><defs><linearGradient id="${n}" x1="0" y1="0" x2=".8" y2="1"><stop stop-color="${a}"/><stop offset="1" stop-color="${b}"/></linearGradient></defs><ellipse cx="50" cy="101" rx="32" ry="6" fill="${b}" opacity=".28"/><rect x="9" y="14" width="82" height="82" rx="25" fill="${b}"/><rect x="9" y="14" width="82" height="82" rx="25" fill="#000" opacity=".22"/><rect x="9" y="5" width="82" height="82" rx="25" fill="url(#${n})"/><path d="M18 36q0-23 24-23h16q24 0 24 23-32-11-64 0z" fill="#fff" opacity=".3"/><g fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-width="5"><g stroke="#000" opacity=".22" transform="translate(1.500 1)">${G[k]}</g><g stroke="#fff" transform="translate(0 -3)">${G[k]}</g></g></svg>`;
}

const T=[
 ['ai','Искусственный интеллект','Компьютеры выполняют задачи, где обычно нужно человеческое мышление.','Анализирует информацию, распознаёт изображения, создаёт тексты и помогает принимать решения.','Учёба, работа, медицина, личные помощники.','Ответ нейросети может быть ошибочным. Важное проверяйте по другим источникам.'],
 ['robot','Робототехника','Создание и использование роботов.','В будущем роботы смогут брать на себя ещё больше задач.','Производство, медицина, сельское хозяйство, быт.','Часть профессий изменится или сократится. Пригодится умение учиться новому.'],
 ['vr','Виртуальная и дополненная реальность','Искусственные пространства или цифровые объекты поверх настоящего мира.','VR полностью переносит в нарисованный мир. AR добавляет объекты к тому, что вы видите.','Обучение, тренировки, проектирование, игры.','Делайте перерывы и следите за тем, что вокруг вас.'],
 ['car','Беспилотный транспорт','Машины, которые едут без постоянного управления человеком.','Автомобиль следит за дорогой с помощью датчиков и программ.','Пассажирские поездки и перевозка грузов.','Людям важно, чтобы человек мог контролировать систему.'],
 ['dna','Биотехнологии','Использование живых организмов и биологических процессов.','Помогают создавать новые продукты и методы лечения.','Медицина, борьба с болезнями, производство.','Данные о здоровье и генах очень личные. Их нужно защищать.']
];
$('#cards').innerHTML=T.map((t,i)=>`<button class="tech glass press" data-i="${i}"><span class="ic">${icon(t[0])}</span><h3>${t[1]}</h3><span class="d">${t[2]}</span><span class="more">Подробнее →</span></button>`).join('');

const dlg=$('#dlg');
function openT(i){
 const t=T[i];
 $('#sheet').innerHTML=`<button class="close press" aria-label="Закрыть">×</button><span class="ic">${icon(t[0])}</span><h3 id="dt" style="margin-top:12px;font-size:1.5rem">${t[1]}</h3><p>${t[3]}</p><h4>Где пригодится</h4><p>${t[4]}</p><h4>О чём помнить</h4><p>${t[5]}</p>`;
 dlg.showModal?dlg.showModal():dlg.setAttribute('open','');
}
function shut(){dlg.classList.add('closing');setTimeout(()=>{dlg.classList.remove('closing');dlg.close()},220)}
$('#cards').addEventListener('click',e=>{const b=e.target.closest('.tech');if(b)openT(+b.dataset.i)});
dlg.addEventListener('click',e=>{if(e.target===dlg||e.target.closest('.close'))shut()});
dlg.addEventListener('cancel',e=>{e.preventDefault();shut()});

/* orbiting icons */
[[0,'2%','14%'],[1,'78%','4%'],[2,'81%','62%'],[3,'0%','66%'],[4,'39%','83%']].forEach(([i,x,y],n)=>{
 const b=document.createElement('button');b.className='orbit';b.style.cssText=`left:${x};top:${y};animation-delay:${-n*1.1}s`;
 b.innerHTML=icon(T[i][0]);b.setAttribute('aria-label',T[i][1]);b.onclick=()=>openT(i);$('#stage').append(b);
});

/* illustrations */
const sky=(a,b,body)=>{const n='s'+(uid++);return `<svg viewBox="0 0 400 280" aria-hidden="true"><defs><linearGradient id="${n}" x1="0" y1="0" x2="1" y2="1"><stop stop-color="${a}"/><stop offset="1" stop-color="${b}"/></linearGradient></defs><rect width="400" height="280" fill="url(#${n})"/><circle cx="330" cy="55" r="70" fill="#fff" opacity=".16"/><circle cx="40" cy="250" r="90" fill="#fff" opacity=".12"/>${body}</svg>`};
const pulse=(v,d)=>`<animate attributeName="opacity" values="${v}" dur="${d}s" repeatCount="indefinite"/>`;
const S=[
 ['Медицина',sky('#35c6b4','#2a55c9','<rect x="62" y="52" width="276" height="168" rx="22" fill="#fff" opacity=".93"/><path d="M82 142h58l16-42 26 78 22-56 14 20h100" fill="none" stroke="#e2527a" stroke-width="7" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="520"><animate attributeName="stroke-dashoffset" values="520;0;0" dur="3.500s" repeatCount="indefinite"/></path><rect x="84" y="70" width="86" height="12" rx="6" fill="#b9c6ee"/><rect x="84" y="192" width="140" height="10" rx="5" fill="#d6def6"/><circle cx="302" cy="84" r="20" fill="#2fb59a"/><path d="M302 74v20M292 84h20" stroke="#fff" stroke-width="6" stroke-linecap="round"/><rect x="170" y="220" width="60" height="26" fill="#dfe6fb"/><rect x="132" y="244" width="136" height="12" rx="6" fill="#fff"/>'),'Новые технологии помогают врачам.',['Точнее определять болезни','Выбирать подходящее лечение','Решения остаются под контролем врача']],
 ['Образование',sky('#8a6bff','#d0529b','<rect x="52" y="46" width="190" height="130" rx="18" fill="#fff" opacity=".93"/><circle cx="147" cy="104" r="34" fill="#7aa2ff"/><ellipse cx="147" cy="104" rx="58" ry="15" fill="none" stroke="#ffb36b" stroke-width="6" transform="rotate(-18 147 104)"/><rect x="82" y="148" width="130" height="9" rx="4" fill="#c9d3f4"/><circle cx="302" cy="120" r="34" fill="#ffd5b5"/><rect x="272" y="104" width="64" height="26" rx="13" fill="#232b5c"/><circle cx="290" cy="117" r="5" fill="#5ff0e0"/><circle cx="318" cy="117" r="5" fill="#5ff0e0"/><path d="M252 232q4-70 50-70t50 70z" fill="#fff" opacity=".9"/><rect x="40" y="232" width="320" height="16" rx="8" fill="#fff"/>'),'Учиться можно по-разному и откуда угодно.',['Электронные учебники','Онлайн-уроки','Интеллектуальные помощники']],
 ['Транспорт',sky('#4fb7ff','#6a3fd0','<g fill="#fff" opacity=".4"><rect x="30" y="70" width="48" height="130" rx="8"/><rect x="88" y="104" width="40" height="96" rx="8"/><rect x="290" y="56" width="54" height="144" rx="8"/><rect x="352" y="110" width="34" height="90" rx="8"/></g><rect y="200" width="400" height="80" fill="#232b5c"/><path d="M0 244h400" stroke="#fff" stroke-width="5" stroke-dasharray="28 22"><animate attributeName="stroke-dashoffset" values="0;100" dur="1.400s" repeatCount="indefinite"/></path><path d="M112 206v-34l28-9 28-35h66l30 35 30 9v34z" fill="#fff"/><path d="M174 138h24v26h-46zM208 138h22l22 26h-44z" fill="#8fd8ff"/><circle cx="150" cy="208" r="22" fill="#111634" stroke="#fff" stroke-width="6"/><circle cx="252" cy="208" r="22" fill="#111634" stroke="#fff" stroke-width="6"/><g fill="none" stroke="#fff" stroke-width="5" stroke-linecap="round"><path d="M184 108q18-15 36 0">'+pulse('1;.2;1',1.6)+'</path><path d="M168 90q34-29 68 0">'+pulse('.2;1;.2',1.6)+'</path></g>'),'Транспорт становится самостоятельнее.',['Беспилотные автомобили','Автоматизированные перевозки','Умные города']],
 ['Дом',sky('#ffb36b','#d0527c','<path d="M80 130l120-84 120 84v118H80z" fill="#fff" opacity=".94"/><path d="M62 140l138-98 138 98" fill="none" stroke="#7a35d8" stroke-width="14" stroke-linecap="round" stroke-linejoin="round"/><rect x="112" y="150" width="56" height="48" rx="10" fill="#ffd166">'+pulse('1;.45;1',3)+'</rect><rect x="232" y="150" width="56" height="48" rx="10" fill="#8fd8ff"/><rect x="176" y="196" width="48" height="52" rx="10" fill="#6a45e0"/><g fill="none" stroke="#2fb59a" stroke-width="6" stroke-linecap="round"><path d="M182 126q18-15 36 0">'+pulse('1;.2;1',1.8)+'</path><path d="M168 108q32-27 64 0">'+pulse('.2;1;.2',1.8)+'</path></g><circle cx="200" cy="142" r="6" fill="#2fb59a"/>'),'Умные устройства делают быт удобнее.',['Свет и техника управляются с телефона','Помощники отвечают голосом','Каждое устройство тоже нужно защищать']],
 ['Работа',sky('#5667e8','#17897f','<rect x="34" y="212" width="332" height="28" rx="14" fill="#fff"/><g fill="#232b5c"><circle cx="66" cy="226" r="8"/><circle cx="130" cy="226" r="8"/><circle cx="194" cy="226" r="8"/><circle cx="258" cy="226" r="8"/><circle cx="330" cy="226" r="8"/></g><g fill="#ffb36b"><rect x="58" y="172" width="44" height="40" rx="7"/><rect x="146" y="172" width="44" height="40" rx="7"/></g><rect x="274" y="188" width="70" height="24" rx="8" fill="#232b5c"/><g><animateTransform attributeName="transform" type="rotate" values="0 309 190;-9 309 190;0 309 190" dur="3s" repeatCount="indefinite"/><path d="M309 190L284 90l-70 20v34" fill="none" stroke="#fff" stroke-width="18" stroke-linecap="round" stroke-linejoin="round"/><circle cx="284" cy="90" r="14" fill="#c58cff"/><circle cx="214" cy="110" r="11" fill="#c58cff"/><path d="M198 164v-14h32v14" fill="none" stroke="#ffd166" stroke-width="8" stroke-linecap="round"/></g>'),'Роботы берут сложные и повторяющиеся задачи.',['Меньше однообразного труда','Часть рабочих мест может сократиться','Появится нужда в новых навыках']]
];
function tabs(el,names,render){
 el.innerHTML=names.map((n,i)=>`<button class="press" role="tab" aria-selected="${!i}">${n}</button>`).join('');
 el.addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;[...el.children].forEach(c=>c.setAttribute('aria-selected',c===b));render([...el.children].indexOf(b))});
 render(0);
}
function again(el){el.classList.remove('pop');void el.offsetWidth;el.classList.add('pop')}
tabs($('#seg'),S.map(s=>s[0]),i=>{
 const s=S[i],box=$('#sphere');
 box.innerHTML=`<div>${s[1]}</div><div><h3>${s[0]}</h3><p style="color:var(--muted)">${s[2]}</p><ul>${s[3].map(x=>`<li>${x}</li>`).join('')}</ul></div>`;
 [...box.children].forEach(again);
});

const Q=[
 ['Какая технология сильнее всего повлияет на жизнь через 10 лет?',[['Искусственный интеллект и нейросети',11],['Беспилотный транспорт и умные города',5],['Биотехнологии и генная инженерия',3],['Виртуальная и дополненная реальность',1]],'Большинство называет главным двигателем прогресса искусственный интеллект. Нейросети уже используют в учёбе и работе.'],
 ['Что вас больше всего беспокоит в технологиях будущего?',[['Потеря рабочих мест из-за автоматизации',8],['Киберугрозы и утечка личных данных',7],['Меньше живого общения',4],['Ничего не беспокоит',1]],'75% волнуют работа и защита данных.'],
 ['Готовы доверить здоровье ИИ-врачу или поездку автопилоту?',[['Частично, под контролем специалиста',13],['Нет, доверяю только людям',4],['Да, полностью',3]],'Полностью полагаться на автоматику готовы только 15%.']
];
const mine=[null,null,null];
function poll(i){
 const [q,o,a]=Q[i],box=$('#pollbox');
 box.innerHTML=`<h3 class="q">${q}</h3><div class="bars">${o.map(([n,c],k)=>`<button class="bar press" data-k="${k}" aria-pressed="${mine[i]===k}"><i style="--w:${c*5}%;animation-delay:${k*.08}s"></i><span>${n}</span><span class="n">${c*5}% · ${c} чел.</span></button>`).join('')}</div><p class="hint" id="you" aria-live="polite"></p><p class="note">${a}</p>`;
 const you=()=>{if(mine[i]===null)return;const c=o[mine[i]][1];$('#you').textContent=`Ваш ответ совпал с ответом ${c} из 20 участников. Он не сохраняется и не меняет результаты опроса.`};
 box.querySelector('.bars').onclick=e=>{const b=e.target.closest('.bar');if(!b)return;mine[i]=+b.dataset.k;box.querySelectorAll('.bar').forEach(x=>x.setAttribute('aria-pressed',x===b));you()};
 you();again(box);
}
tabs($('#qseg'),['Влияние','Опасения','Доверие'],poll);

const K=[
 ['Разные пароли для разных сайтов','Если один сайт взломают, остальные аккаунты останутся в безопасности.'],
 ['Двухфакторная защита включена','Кроме пароля нужен код или подтверждение на телефоне.'],
 ['Никому не называю коды из СМС','Даже если звонят «из банка» или «из поддержки».'],
 ['Проверяю адрес сайта перед входом','Поддельные страницы отличаются иногда одной буквой.'],
 ['Обновляю телефон и приложения','Обновления закрывают найденные уязвимости.'],
 ['Смотрю, какие разрешения просят приложения','Фонарику не нужны ваши контакты.'],
 ['Перепроверяю новости, голосовые и видео','Нейросети умеют подделывать лицо и голос.']
];
let done=[];try{done=JSON.parse(localStorage.getItem('safe2036'))||[]}catch(e){}
$('#checks').innerHTML=K.map((k,i)=>`<label><input type="checkbox" id="c${i}" ${done[i]?'checked':''}><span><strong>${k[0]}</strong><small>${k[1]}</small></span></label>`).join('');
function score(){
 const v=K.map((_,i)=>$('#c'+i).checked),n=v.filter(Boolean).length;
 $('#ringv').style.strokeDashoffset=314.16*(1-n/K.length);$('#ringv').style.opacity=n?1:0;
 $('#score').textContent=`${n} из ${K.length}`;
 $('#verdict').textContent=n===K.length?'Отличная защита':n>=4?'Хорошо, осталось немного':n?'Начало положено':'Отметьте первый пункт';
 try{localStorage.setItem('safe2036',JSON.stringify(v))}catch(e){}
}
$('#checks').addEventListener('change',score);score();

$('#pw').addEventListener('input',e=>{
 const p=e.target.value,m=$('#meter'),t=$('#pwtext');
 if(!p){m.style.width='0';t.textContent='Проверка идёт прямо на этой странице.';return}
 const kinds=[/[a-zа-яё]/,/[A-ZА-ЯЁ]/,/\d/,/[^A-Za-zА-Яа-яЁё\d]/].filter(r=>r.test(p)).length;
 const common=/(password|qwerty|йцукен|пароль|12345|11111)/i.test(p)||/^(.)\1+$/.test(p);
 let s=common||p.length<8?1:p.length>=16&&kinds>=2?4:p.length>=12&&kinds>=3?4:p.length>=12||kinds>=3?3:2;
 m.style.width=s*25+'%';m.style.background=['#e0525f','#ee9b34','#d5b81f','#27b878'][s-1];
 t.textContent=common?'Слишком популярное сочетание. Его подберут первым.':['Слабый: нужно хотя бы 12 знаков.','Средний: сделайте длиннее.','Неплохой: добавьте ещё одно слово.','Длинный и разнообразный. Хороший пример.'][s-1];
});

const W=[
 ['net','Нейросеть','Программа, которая учится на примерах и потом распознаёт или создаёт новое.'],
 ['human','Human-in-the-loop','«Человек в контуре»: алгоритм помогает, а человек проверяет и принимает решение.'],
 ['mask','Дипфейк','Поддельное видео, фото или голос, сделанные нейросетью.'],
 ['hook','Фишинг','Обман с поддельными письмами и сайтами, чтобы выманить пароль или данные карты.'],
 ['keys','Двухфакторная защита','Вход в два шага: пароль и второе подтверждение.'],
 ['shield','Кибербезопасность','Защита устройств, сетей и данных от взлома и кражи.']
];
$('#flips').innerHTML=W.map(w=>`<button class="flip" aria-pressed="false"><span class="in"><span class="face glass">${icon(w[0])}<h3>${w[1]}</h3></span><span class="face back glass" aria-hidden="true"><span>${w[2]}</span><small style="color:var(--muted)">Нажмите, чтобы вернуть</small></span></span></button>`).join('');
$('#flips').addEventListener('click',e=>{const b=e.target.closest('.flip');if(!b)return;const on=b.getAttribute('aria-pressed')!=='true';b.setAttribute('aria-pressed',on);b.querySelector('.back').setAttribute('aria-hidden',!on)});

/* glass highlight, ripple, parallax */
addEventListener('pointermove',e=>{
 const g=e.target.closest&&e.target.closest('.glass');
 if(g){const r=g.getBoundingClientRect();g.style.setProperty('--mx',e.clientX-r.left+'px');g.style.setProperty('--my',e.clientY-r.top+'px')}
},{passive:true});
if(!matchMedia('(prefers-reduced-motion: reduce)').matches){
 const sc=$('#scene'),st=$('#stage');
 sc.addEventListener('pointermove',e=>{const r=sc.getBoundingClientRect();st.style.transform=`rotateY(${((e.clientX-r.left)/r.width-.5)*16}deg) rotateX(${-((e.clientY-r.top)/r.height-.5)*16}deg)`});
 sc.addEventListener('pointerleave',()=>st.style.transform='');
}
addEventListener('pointerdown',e=>{
 const b=e.target.closest('.press');if(!b)return;
 const r=b.getBoundingClientRect(),d=Math.max(r.width,r.height)*2,s=document.createElement('span');
 s.className='ripple';s.style.cssText=`width:${d}px;height:${d}px;left:${e.clientX-r.left-d/2}px;top:${e.clientY-r.top-d/2}px`;
 b.append(s);setTimeout(()=>s.remove(),700);
});

$('#theme').onclick=()=>{
 const r=document.documentElement,dark=r.dataset.theme?r.dataset.theme==='dark':matchMedia('(prefers-color-scheme: dark)').matches;
 r.dataset.theme=dark?'light':'dark';
};

/* nav pill */
const links=[...document.querySelectorAll('#links a')],pill=$('#pill');
let cur=null;
function mark(a){
 if(a===cur)return;cur=a;
 if(!a){pill.style.width='0';return}
 pill.style.left=a.offsetLeft+'px';pill.style.width=a.offsetWidth+'px';
 $('#links').scrollTo({left:a.offsetLeft-40,behavior:'smooth'});
}
function spy(){let f=null;links.forEach(a=>{if(document.querySelector(a.getAttribute('href')).getBoundingClientRect().top<innerHeight*.4)f=a});mark(f)}
addEventListener('scroll',spy,{passive:true});addEventListener('resize',()=>{cur=undefined;spy()});spy();
})();
</script>

</body></html>
