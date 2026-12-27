
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080d18">
<title>FINOVA — Think Beyond Limits</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@400;500;600;700&display=swap');

:root {
  --bg:#080d18;
  --panel:#101827;
  --panel2:#131e30;
  --gold:#d9ad59;
  --gold2:#f4d38b;
  --text:#f4f2ed;
  --muted:#8995a8;
  --line:rgba(218,177,103,.16);
  --green:#51c99b;
  --red:#e87979;
}

*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  background:
    radial-gradient(ellipse at 72% 8%,rgba(31,55,86,.28),transparent 38%),
    var(--bg);
  color:var(--text);
  font-family:'DM Sans',sans-serif;
}
button,input{font:inherit}
button{cursor:pointer}
.app{min-height:100vh}

/* SIDEBAR */
.sidebar{
  width:250px;
  position:fixed;
  inset:0 auto 0 0;
  z-index:20;
  background:rgba(9,15,27,.97);
  border-right:1px solid var(--line);
  padding:25px 17px;
  display:flex;
  flex-direction:column;
}
.brand{
  display:flex;
  align-items:center;
  gap:12px;
  padding:0 8px 30px;
}
.brand-mark{
  width:43px;height:43px;
  border:1px solid rgba(225,184,103,.6);
  border-radius:13px;
  display:grid;place-items:center;
  color:var(--gold2);
  font:700 29px 'Space Grotesk';
  text-shadow:0 0 18px rgba(226,180,93,.5);
  box-shadow:0 0 22px rgba(218,173,89,.09),inset 0 0 15px rgba(218,173,89,.08);
}
.brand-name{
  font:700 21px 'Space Grotesk';
  letter-spacing:3px;
}
.brand-sub{
  color:var(--muted);
  font-size:9px;
  letter-spacing:2.4px;
  margin-top:3px;
}
.nav-label{
  color:#657187;
  font-size:10px;
  font-weight:700;
  letter-spacing:1.8px;
  padding:13px 12px 9px;
}
.nav{
  display:flex;align-items:center;gap:12px;
  padding:12px 13px;
  border-radius:10px;
  margin:2px 0;
  color:#aab4c3;
  text-decoration:none;
  font-size:13px;
  transition:.2s;
}
.nav:hover,.nav.active{
  background:linear-gradient(90deg,rgba(217,173,89,.16),rgba(217,173,89,.035));
  color:var(--gold2);
}
.nav-icon{width:19px;text-align:center;font-size:16px}
.sidebar-bottom{margin-top:auto}
.plan{
  border:1px solid var(--line);
  background:linear-gradient(145deg,#172337,#101827);
  padding:15px;border-radius:13px;
}
.plan small{color:var(--gold);letter-spacing:1.5px;font-size:9px}
.plan strong{display:block;font:600 14px 'Space Grotesk';margin:7px 0}
.plan p{font-size:11px;color:var(--muted);line-height:1.6;margin:0}

/* MAIN */
.main{margin-left:250px;padding:0 38px 45px}
.topbar{
  height:76px;display:flex;align-items:center;
  justify-content:space-between;
  border-bottom:1px solid var(--line);
}
.top-left{display:flex;align-items:center;gap:12px}
.status-dot{
  width:7px;height:7px;border-radius:50%;
  background:var(--green);display:inline-block;
  box-shadow:0 0 10px var(--green);
}
.top-status{font-size:11px;color:#aab4c3}
.top-right{display:flex;align-items:center;gap:20px}
.top-date{font-size:11px;color:var(--muted)}
.icon-button{
  border:1px solid var(--line);background:#111b2b;
  color:#c5cbd4;width:36px;height:36px;
  border-radius:10px;
}
.profile{
  width:34px;height:34px;border-radius:50%;
  display:grid;place-items:center;
  background:linear-gradient(145deg,#e9c47b,#88612b);
  color:#15110a;font-weight:800;
}
.mobile-menu{display:none}

/* HERO */
.hero{
  min-height:365px;
  display:grid;
  grid-template-columns:1.05fr .95fr;
  align-items:center;
  position:relative;
  overflow:hidden;
  border-bottom:1px solid var(--line);
}
.hero-copy{position:relative;z-index:2;padding:38px 0}
.eyebrow{
  color:var(--gold);
  font-size:10px;font-weight:700;
  letter-spacing:3px;text-transform:uppercase;
}
.hero h1{
  font:600 clamp(37px,5vw,61px)/1.08 'Space Grotesk';
  letter-spacing:-2.5px;
  margin:17px 0 13px;
}
.hero h1 span{
  color:var(--gold2);
  text-shadow:0 0 28px rgba(217,173,89,.2);
}
.hero-copy>p{
  color:#9ba7b8;font-size:13px;line-height:1.8;
  max-width:440px;margin-bottom:23px;
}
.hero-actions{display:flex;gap:11px;flex-wrap:wrap}
.btn-gold{
  border:0;border-radius:9px;
  padding:12px 18px;
  color:#15110a;font-size:12px;font-weight:800;
  background:linear-gradient(110deg,#bd8b3f,#f0d18e);
  box-shadow:0 7px 24px rgba(202,158,77,.15);
}
.btn-outline{
  background:transparent;border:1px solid var(--line);
  border-radius:9px;padding:11px 17px;
  color:#d5dbe5;font-size:12px;
}
.hero-visual{
  height:350px;position:relative;
  display:grid;place-items:center;
}
.space-glow{
  position:absolute;width:300px;height:300px;border-radius:50%;
  background:radial-gradient(circle,rgba(203,157,78,.15),transparent 68%);
  filter:blur(12px);
}
.planet{
  width:225px;height:225px;border-radius:50%;
  position:relative;overflow:hidden;
  background:
    radial-gradient(ellipse at 28% 28%,rgba(218,203,165,.75),transparent 10%),
    radial-gradient(ellipse at 63% 36%,#526d76 0%,transparent 19%),
    radial-gradient(ellipse at 34% 67%,#8a805f 0%,transparent 24%),
    radial-gradient(ellipse at 67% 70%,#294a54 0%,transparent 26%),
    radial-gradient(circle at 35% 30%,#8d9e9a 0%,#405a64 32%,#172b42 67%,#080f1c 100%);
  box-shadow:
    inset -28px -14px 38px #030812,
    inset 10px 8px 25px rgba(255,255,255,.18),
    0 0 45px rgba(75,127,157,.22);
  z-index:2;
}
.planet:before{
  content:"";position:absolute;inset:0;border-radius:50%;
  background:
    repeating-linear-gradient(12deg,transparent 0 13px,rgba(220,213,184,.07) 14px,transparent 17px),
    radial-gradient(ellipse at 24% 46%,rgba(193,181,139,.5),transparent 22%),
    radial-gradient(ellipse at 65% 60%,rgba(181,160,111,.34),transparent 20%);
  mix-blend-mode:screen;
}
.planet:after{
  content:"";position:absolute;inset:0;border-radius:50%;
  background:linear-gradient(105deg,transparent 38%,rgba(2,7,17,.78) 100%);
}
.orbit{
  position:absolute;width:335px;height:120px;
  border:1px solid rgba(225,184,103,.55);
  border-radius:50%;transform:rotate(-25deg);
  z-index:3;box-shadow:0 0 12px rgba(219,176,94,.08);
}
.orbit.two{
  width:345px;height:150px;transform:rotate(36deg);
  border-color:rgba(115,158,186,.35);
}
.orbit.three{
  width:275px;height:285px;transform:rotate(64deg);
  border-color:rgba(225,184,103,.17);
}
.hero-f{
  position:absolute;z-index:4;
  font:700 90px 'Space Grotesk';
  color:#f0cb7e;
  text-shadow:0 0 18px rgba(236,188,99,.65),0 0 50px rgba(236,188,99,.25);
}
.orbit-point{
  position:absolute;width:7px;height:7px;
  background:#f4d28c;border-radius:50%;
  box-shadow:0 0 13px #f4d28c;z-index:5;
  top:105px;right:60px;
}
.visual-caption{
  position:absolute;bottom:5px;right:6px;
  color:#69788d;font-size:9px;letter-spacing:2px;
}

/* ASK FINOVA */
.ask-section{padding:26px 0 30px}
.section-heading{
  display:flex;align-items:center;justify-content:space-between;
  margin-bottom:14px;gap:12px;
}
.section-heading h2{
  font:600 17px 'Space Grotesk';margin:0;
}
.section-heading p{color:var(--muted);font-size:11px;margin:5px 0 0}
.ask-box{
  padding:17px;border:1px solid rgba(218,177,103,.3);
  border-radius:15px;
  background:linear-gradient(110deg,rgba(21,32,49,.96),rgba(13,22,36,.96));
  box-shadow:0 12px 35px rgba(0,0,0,.15);
}
.ask-input-row{display:flex;gap:12px;align-items:center}
.ask-input{
  flex:1;min-width:0;background:transparent;border:0;outline:0;
  color:white;font-size:14px;padding:10px 3px;
}
.ask-input::placeholder{color:#778499}
.send-btn{
  border:0;border-radius:9px;width:43px;height:40px;
  color:#171109;background:linear-gradient(120deg,#c99b51,#f0d18e);
  font-size:19px;font-weight:800;
}
.ask-tools{
  border-top:1px solid rgba(255,255,255,.07);
  margin-top:12px;padding-top:12px;
  display:flex;gap:9px;align-items:center;flex-wrap:wrap;
}
.chip{
  background:#182438;border:1px solid rgba(255,255,255,.06);
  color:#aab6c8;border-radius:20px;padding:7px 11px;
  font-size:10px;
}
.chip:hover{border-color:var(--gold);color:var(--gold2)}
.ask-hint{margin-left:auto;color:#6e7c90;font-size:10px}

/* MODULES */
.modules{padding:6px 0 28px}
.module-grid{
  display:grid;grid-template-columns:repeat(3,1fr);gap:13px;
}
.module-card{
  min-height:125px;padding:17px;
  border:1px solid var(--line);
  background:linear-gradient(145deg,rgba(20,31,48,.96),rgba(13,21,34,.96));
  border-radius:13px;transition:.22s;
  cursor:pointer;position:relative;overflow:hidden;
}
.module-card:hover{
  transform:translateY(-3px);
  border-color:rgba(223,183,107,.55);
  box-shadow:0 12px 28px rgba(0,0,0,.2);
}
.module-card:after{
  content:"";position:absolute;width:100px;height:100px;
  border-radius:50%;background:rgba(213,170,91,.05);
  right:-40px;bottom:-55px;
}
.module-icon{
  width:34px;height:34px;display:grid;place-items:center;
  border-radius:10px;background:rgba(217,173,89,.1);
  border:1px solid rgba(217,173,89,.15);
  color:var(--gold2);font-size:16px;margin-bottom:12px;
}
.module-card h3{
  font:600 13px 'Space Grotesk';margin:0 0 5px;
}
.module-card p{font-size:10px;color:var(--muted);margin:0;line-height:1.6}
.module-arrow{position:absolute;right:15px;top:18px;color:#66758a}

/* DASHBOARD */
.dashboard{
  display:grid;grid-template-columns:1.12fr .88fr;
  gap:15px;padding:0 0 24px;
}
.panel{
  border:1px solid var(--line);
  background:linear-gradient(145deg,#111c2c,#0d1624);
  border-radius:14px;padding:18px;min-width:0;
}
.panel-title{
  display:flex;justify-content:space-between;align-items:center;
  margin-bottom:18px;
}
.panel-title h3{font:600 14px 'Space Grotesk';margin:0}
.panel-title span{color:var(--muted);font-size:10px}
.market-list{display:flex;flex-direction:column;gap:0}
.market-row{
  display:grid;grid-template-columns:1fr auto auto;
  align-items:center;gap:15px;padding:12px 0;
  border-bottom:1px solid rgba(255,255,255,.055);
}
.market-row:last-child{border:0}
.market-name strong{font-size:12px;display:block}
.market-name small{color:var(--muted);font-size:10px}
.market-price{font-size:12px;font-weight:600;text-align:right}
.market-change{font-size:10px;text-align:right;min-width:55px}
.up{color:var(--green)}.down{color:var(--red)}
.news-list{display:flex;flex-direction:column;gap:14px}
.news-item{display:flex;gap:12px;align-items:flex-start}
.news-date{
  min-width:43px;padding:8px 5px;text-align:center;
  border-radius:8px;background:#1a2638;color:var(--gold2);
  font-size:9px;line-height:1.5;
}
.news-item strong{font-size:11px;line-height:1.5;display:block}
.news-item p{font-size:10px;color:var(--muted);line-height:1.5;margin:4px 0 0}
.news-note{font-size:9px;color:#718096;margin-top:15px}

/* BOTTOM */
.bottom-banner{
  border:1px solid rgba(217,173,89,.22);
  background:linear-gradient(100deg,rgba(167,119,49,.13),rgba(18,29,45,.7));
  border-radius:13px;padding:20px;
  display:flex;justify-content:space-between;align-items:center;gap:15px;
}
.bottom-banner h3{font:600 16px 'Space Grotesk';margin:0 0 5px}
.bottom-banner p{font-size:11px;color:var(--muted);margin:0}
.footer{
  display:flex;justify-content:space-between;gap:12px;
  color:#657187;font-size:9px;padding:24px 0 0;
  letter-spacing:.5px;
}

/* CHAT RESPONSE */
.response{
  display:none;margin-top:14px;padding:15px;
  border-radius:11px;background:#0b1422;
  border:1px solid var(--line);
  font-size:12px;line-height:1.8;color:#d9e0e9;
  white-space:pre-wrap;
}
.response.show{display:block}
.response-label{color:var(--gold);font-size:9px;letter-spacing:2px;margin-bottom:7px}

/* MOBILE */
@media(max-width:950px){
  .sidebar{width:220px}
  .main{margin-left:220px;padding:0 24px 35px}
  .module-grid{grid-template-columns:repeat(2,1fr)}
  .hero{grid-template-columns:1fr .8fr}
  .planet{width:185px;height:185px}
  .orbit{width:280px}
  .hero-f{font-size:75px}
}
@media(max-width:700px){
  .sidebar{
    transform:translateX(-100%);transition:.25s;
    width:265px;box-shadow:15px 0 40px rgba(0,0,0,.4);
  }
  .sidebar.open{transform:translateX(0)}
  .main{margin-left:0;padding:0 17px 30px}
  .topbar{height:65px}
  .mobile-menu{display:block}
  .top-date{display:none}
  .hero{
    grid-template-columns:1fr;
    padding-top:14px;
  }
  .hero-copy{padding:30px 0 0}
  .hero h1{font-size:43px}
  .hero-visual{height:275px}
  .planet{width:175px;height:175px}
  .orbit{width:270px;height:105px}
  .orbit.two{width:275px;height:130px}
  .orbit.three{width:230px;height:250px}
  .hero-f{font-size:70px}
  .module-grid{grid-template-columns:repeat(2,1fr);gap:9px}
  .module-card{padding:13px;min-height:128px}
  .dashboard{grid-template-columns:1fr}
  .bottom-banner{align-items:flex-start;flex-direction:column}
  .footer{flex-direction:column}
  .ask-hint{display:none}
}
@media(max-width:390px){
  .module-grid{grid-template-columns:1fr 1fr}
  .module-card h3{font-size:12px}
  .hero h1{font-size:37px}
}
</style>
</head>

<body>
<div class="app">

<aside class="sidebar" id="sidebar">
  <div class="brand">
    <div class="brand-mark">F</div>
    <div>
      <div class="brand-name">FINOVA</div>
      <div class="brand-sub">INTELLIGENCE PLATFORM</div>
    </div>
  </div>

  <div class="nav-label">WORKSPACE</div>
  <a class="nav active" href="#home"><span class="nav-icon">⌂</span> Overview</a>
  <a class="nav" href="#brain"><span class="nav-icon">✧</span> AI Brain</a>
  <a class="nav" href="#research"><span class="nav-icon">⌕</span> Research Desk</a>
  <a class="nav" href="#financial"><span class="nav-icon">◈</span> Financial AI</a>

  <div class="nav-label">DISCOVER</div>
  <a class="nav" href="#live"><span class="nav-icon">◉</span> Live Center</a>
  <a class="nav" href="#creative"><span class="nav-icon">✳</span> Creative Studio</a>
  <a class="nav" href="#developer"><span class="nav-icon">⌘</span> Developer AI</a>

  <div class="nav-label">SYSTEM</div>
  <a class="nav" href="#status"><span class="nav-icon">⚙</span> Settings</a>

  <div class="sidebar-bottom">
    <div class="plan">
      <small>FINOVA INTELLIGENCE</small>
      <strong>Think beyond limits.</strong>
      <p>Your unified space for research, intelligence and creation.</p>
    </div>
  </div>
</aside>

<main class="main" id="home">
  <header class="topbar">
    <div class="top-left">
      <button class="icon-button mobile-menu" onclick="toggleMenu()">☰</button>
      <span class="status-dot"></span>
      <span class="top-status">FINOVA SYSTEM <b style="color:#51c99b">ONLINE</b></span>
    </div>
    <div class="top-right">
      <span class="top-date" id="date"></span>
      <button class="icon-button" title="Notifications">♧</button>
      <div class="profile">F</div>
    </div>
  </header>

  <!-- HERO -->
  <section class="hero">
    <div class="hero-copy">
      <div class="eyebrow">THE NEXT GENERATION OF INTELLIGENCE</div>
      <h1>Think beyond<br><span>limits.</span></h1>
      <p>
        One intelligent platform. Endless possibilities.
        Explore knowledge, understand the world, build ideas
        and turn complex questions into clarity.
      </p>
      <div class="hero-actions">
        <button class="btn-gold" onclick="focusAsk()">✧ &nbsp; Explore FINOVA</button>
        <button class="btn-outline" onclick="document.getElementById('modules').scrollIntoView({behavior:'smooth'})">Discover modules &nbsp; ↗</button>
      </div>
    </div>

    <div class="hero-visual">
      <div class="space-glow"></div>
      <div class="orbit"></div>
      <div class="orbit two"></div>
      <div class="orbit three"></div>
      <div class="planet"></div>
      <div class="hero-f">F</div>
      <div class="orbit-point"></div>
      <div class="visual-caption">INTELLIGENCE WITHOUT BOUNDARIES</div>
    </div>
  </section>

  <!-- ASK FINOVA -->
  <section class="ask-section">
    <div class="section-heading">
      <div>
        <h2>Ask FINOVA</h2>
        <p>Your ideas start here. What would you like to explore?</p>
      </div>
      <span class="eyebrow">AI INTERFACE</span>
    </div>

    <div class="ask-box">
      <div class="ask-input-row">
        <input class="ask-input" id="question"
          placeholder="Ask anything. Research, learn, create or explore..."
          onkeydown="if(event.key==='Enter')askFinova()">
        <button class="send-btn" onclick="askFinova()" aria-label="Send">➤</button>
      </div>
      <div class="ask-tools">
        <button class="chip" onclick="quickAsk('Explain a complex topic simply')">✧ Explain</button>
        <button class="chip" onclick="quickAsk('Research the latest developments in artificial intelligence')">⌕ Research</button>
        <button class="chip" onclick="quickAsk('Help me analyze a financial market')">◈ Finance</button>
        <button class="chip" onclick="quickAsk('Help me write and create something')">✳ Create</button>
        <span class="ask-hint">FINOVA AI · Your intelligence companion</span>
      </div>
      <div class="response" id="response">
        <div class="response-label">FINOVA RESPONSE</div>
        <div id="responseText"></div>
      </div>
    </div>
  </section>

  <!-- MODULES -->
  <section class="modules" id="modules">
    <div class="section-heading">
      <div>
        <h2>Explore the ecosystem</h2>
        <p>Six capabilities. One intelligent platform.</p>
      </div>
      <span class="eyebrow">CORE MODULES</span>
    </div>

    <div class="module-grid">
      <article class="module-card" id="brain" onclick="moduleInfo('AI Brain')">
        <span class="module-arrow">↗</span>
        <div class="module-icon">✧</div>
        <h3>AI Brain</h3>
        <p>Reasoning, conversations and intelligent assistance.</p>
      </article>

      <article class="module-card" id="research" onclick="moduleInfo('Research')">
        <span class="module-arrow">↗</span>
        <div class="module-icon">⌕</div>
        <h3>Research</h3>
        <p>Explore information, discover insights and learn.</p>
      </article>

      <article class="module-card" id="financial" onclick="moduleInfo('Financial AI')">
        <span class="module-arrow">↗</span>
        <div class="module-icon">◈</div>
        <h3>Financial AI</h3>
        <p>Market intelligence, analysis and risk awareness.</p>
      </article>

      <article class="module-card" id="live" onclick="moduleInfo('Live Center')">
        <span class="module-arrow">↗</span>
        <div class="module-icon">◉</div>
        <h3>Live Center</h3>
        <p>A future home for live information and media.</p>
      </article>

      <article class="module-card" id="creative" onclick="moduleInfo('Creative Studio')">
        <span class="module-arrow">↗</span>
        <div class="module-icon">✳</div>
        <h3>Creative Studio</h3>
        <p>Ideas, writing, visuals and creative workflows.</p>
      </article>

      <article class="module-card" id="developer" onclick="moduleInfo('Developer AI')">
        <span class="module-arrow">↗</span>
        <div class="module-icon">⌘</div>
        <h3>Developer AI</h3>
        <p>Build, understand and improve your code.</p>
      </article>
    </div>
  </section>

  <!-- MARKET AND NEWS -->
  <section class="dashboard">
    <div class="panel">
      <div class="panel-title">
        <h3>Market Overview</h3>
        <span>DEMO DATA</span>
      </div>
      <div class="market-list">
        <div class="market-row">
          <div class="market-name"><strong>Gold / USD</strong><small>XAUUSD</small></div>
          <div class="market-price">—</div>
          <div class="market-change">Awaiting data</div>
        </div>
        <div class="market-row">
          <div class="market-name"><strong>EUR / USD</strong><small>EURUSD</small></div>
          <div class="market-price">—</div>
          <div class="market-change">Awaiting data</div>
        </div>
        <div class="market-row">
          <div class="market-name"><strong>Bitcoin</strong><small>BTCUSD</small></div>
          <div class="market-price">—</div>
          <div class="market-change">Awaiting data</div>
        </div>
        <div class="market-row">
          <div class="market-name"><strong>S&P 500</strong><small>SPX</small></div>
          <div class="market-price">—</div>
          <div class="market-change">Awaiting data</div>
        </div>
      </div>
    </div>

    <div class="panel">
      <div class="panel-title">
        <h3>Latest News</h3>
        <span>NEWS DESK</span>
      </div>
      <div class="news-list">
        <div class="news-item">
          <div class="news-date">FINOVA<br>01</div>
          <div>
            <strong>Global Intelligence</strong>
            <p>Research and news integration will appear here when connected.</p>
          </div>
        </div>
        <div class="news-item">
          <div class="news-date">FINOVA<br>02</div>
          <div>
            <strong>Technology & Innovation</strong>
            <p>Discover important developments from across the world.</p>
          </div>
        </div>
        <div class="news-item">
          <div class="news-date">FINOVA<br>03</div>
          <div>
            <strong>Financial Insights</strong>
            <p>Market news and economic intelligence will be integrated here.</p>
          </div>
        </div>
      </div>
      <div class="news-note">News feed is a visual placeholder until a news source is connected.</div>
    </div>
  </section>

  <!-- BRAND BANNER -->
  <section class="bottom-banner" id="status">
    <div>
      <div class="eyebrow">THE FINOVA VISION</div>
      <h3>Intelligence without boundaries.</h3>
      <p>Think deeper. Discover more. Create what comes next.</p>
    </div>
    <div class="brand-mark">F</div>
  </section>

  <footer class="footer">
    <span>© 2026 FINOVA INTELLIGENCE PLATFORM</span>
    <span>BUILT TO THINK BEYOND LIMITS</span>
  </footer>
</main>
</div>

<script>
const WORKER_URL = "https://finova-brain-v2.appsfinova.workers.dev/chat";

document.getElementById("date").textContent =
  new Date().toLocaleDateString("en-US", {
    weekday:"short", day:"numeric", month:"short", year:"numeric"
  });

function toggleMenu(){
  document.getElementById("sidebar").classList.toggle("open");
}
function focusAsk(){
  document.getElementById("question").focus();
  document.getElementById("question").scrollIntoView({behavior:"smooth",block:"center"});
}
function quickAsk(text){
  document.getElementById("question").value=text;
  askFinova();
}
function moduleInfo(name){
  document.getElementById("question").value =
    "Tell me what the FINOVA " + name + " module can do.";
  focusAsk();
}
async function askFinova(){
  const input=document.getElementById("question");
  const response=document.getElementById("response");
  const responseText=document.getElementById("responseText");
  const message=input.value.trim();
  if(!message)return;

  response.classList.add("show");
  responseText.textContent="FINOVA is thinking...";
  input.disabled=true;

  try{
    const result=await fetch(WORKER_URL,{
      method:"POST",
      headers:{"Content-Type":"application/json"},
      body:JSON.stringify({message:message,mode:"general"})
    });

    const data=await result.json();

    if(!result.ok){
      throw new Error(data.error || "AI service returned an error.");
    }

    responseText.textContent=
      data.reply || data.response || data.text ||
      "The AI service responded, but no reply field was found.";
  }catch(error){
    responseText.textContent=
      "FINOVA Brain could not respond.\n\n"+
      "Details: "+error.message+
      "\n\nPlease check the FINOVA Brain connection.";
  }finally{
    input.disabled=false;
    input.value="";
  }
}
</script>
</body>
</html>
