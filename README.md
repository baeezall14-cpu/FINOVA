# FINOVA
Institutional Financial Intelligence Platform

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080d18">
<title>FINOVA Terminal</title>
<style>
:root {
  --bg:#080d18;
  --panel:#101827;
  --panel2:#141f30;
  --gold:#d6b56d;
  --text:#edf1f7;
  --muted:#8995a8;
  --line:#263246;
  --green:#35c995;
  --red:#ef727b;
}
*{box-sizing:border-box}
body{
  margin:0;background:var(--bg);color:var(--text);
  font-family:Arial,Helvetica,sans-serif;
}
header{
  padding:18px 20px;border-bottom:1px solid var(--line);
  display:flex;justify-content:space-between;align-items:center;
  position:sticky;top:0;background:#080d18;z-index:5;
}
.logo{font-size:22px;font-weight:800;letter-spacing:3px;color:var(--gold)}
.logo small{display:block;font-size:9px;letter-spacing:2px;color:var(--muted);margin-top:4px}
.status{font-size:10px;color:var(--green)}
main{max-width:1150px;margin:auto;padding:22px 16px 90px}
.welcome{margin-bottom:24px}
h1{font-size:25px;margin:0 0 8px}
h2{font-size:16px;margin:0 0 15px}
p{color:var(--muted);line-height:1.6;font-size:13px}
.eyebrow{color:var(--gold);font-size:10px;letter-spacing:2px;font-weight:bold}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}
.card{
  background:var(--panel);border:1px solid var(--line);
  border-radius:12px;padding:16px;margin-bottom:14px;
}
.metric-label{font-size:11px;color:var(--muted)}
.metric-value{font-size:21px;font-weight:bold;margin:10px 0 5px}
.metric-note{font-size:10px;color:var(--muted)}
.section{margin-top:25px}
.toolbar{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:15px}
button,select,input{
  background:var(--panel2);color:var(--text);
  border:1px solid var(--line);border-radius:8px;
  padding:11px;font-size:12px;
}
button{cursor:pointer}
button.active,.primary{background:var(--gold);color:#10131a;border-color:var(--gold);font-weight:bold}
button:hover{border-color:var(--gold)}
.market-row{
  display:flex;justify-content:space-between;align-items:center;
  padding:13px 0;border-bottom:1px solid var(--line);gap:10px;
}
.market-row:last-child{border:0}
.market-name{font-size:13px;font-weight:bold}
.market-sub{font-size:10px;color:var(--muted);margin-top:5px}
.market-price{text-align:right;font-size:13px;font-weight:bold}
.green{color:var(--green)}
.red{color:var(--red)}
.gold{color:var(--gold)}
.panel-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
label{display:block;color:var(--muted);font-size:11px;margin:12px 0 6px}
input,select{width:100%;margin-bottom:5px}
.result{
  margin-top:14px;padding:14px;background:#0b1422;
  border:1px solid var(--line);border-radius:9px;
}
.nav{
  display:flex;gap:7px;overflow-x:auto;padding:12px 16px;
  border-bottom:1px solid var(--line);
  scrollbar-width:none;
}
.nav button{white-space:nowrap}
.page{display:none}
.page.active{display:block}
.chart{
  width:100%;height:150px;display:block;
  background:#0b1422;border-radius:9px;
}
.notice{
  border-left:3px solid var(--gold);padding:12px;
  background:#171b25;border-radius:5px;font-size:12px;
  color:#c8cfda;line-height:1.6;
}
footer{
  text-align:center;color:var(--muted);font-size:10px;
  border-top:1px solid var(--line);padding:25px;
}
@media(max-width:650px){
  .grid{grid-template-columns:repeat(2,1fr)}
  .panel-grid{grid-template-columns:1fr}
  main{padding:18px 12px 70px}
  h1{font-size:22px}
  .metric-value{font-size:19px}
}
</style>
</head>
<body>

<header>
  <div class="logo">FINOVA
    <small>INSTITUTIONAL FINANCIAL INTELLIGENCE</small>
  </div>
  <div class="status">● SYSTEM ONLINE</div>
</header>

<nav class="nav">
  <button class="active" onclick="showPage('overview',this)">Overview</button>
  <button onclick="showPage('market',this)">Market Intelligence</button>
  <button onclick="showPage('fundamental',this)">Fundamental</button>
  <button onclick="showPage('technical',this)">Technical</button>
  <button onclick="showPage('risk',this)">Risk Management</button>
  <button onclick="showPage('research',this)">Research Desk</button>
</nav>

<main>
<section id="overview" class="page active">
  <div class="welcome">
    <div class="eyebrow">FINOVA TERMINAL / OVERVIEW</div>
    <h1>Financial Intelligence Dashboard</h1>
    <p>Independent research. Objective analysis. Capital protection.</p>
  </div>

  <div class="grid">
    <div class="card">
      <div class="metric-label">PLATFORM</div>
      <div class="metric-value gold">FINOVA</div>
      <div class="metric-note">Version 1.0</div>
    </div>
    <div class="card">
      <div class="metric-label">AI ENGINE</div>
      <div class="metric-value">OFFLINE</div>
      <div class="metric-note">Integration pending</div>
    </div>
    <div class="card">
      <div class="metric-label">MARKET DATA</div>
      <div class="metric-value">DEMO</div>
      <div class="metric-note">Not live prices</div>
    </div>
    <div class="card">
      <div class="metric-label">RISK PRIORITY</div>
      <div class="metric-value green">CAPITAL</div>
      <div class="metric-note">Preservation first</div>
    </div>
  </div>

  <div class="section card">
    <h2>Institutional Overview</h2>
    <div class="notice">
      Welcome to FINOVA. This platform is designed to support
      financial research, market education, technical analysis,
      fundamental analysis and risk management.
    </div>
  </div>

  <div class="section card">
    <h2>Core Intelligence Modules</h2>
    <div class="market-row"><span class="market-name">01 / Market Intelligence</span><span class="gold">→</span></div>
    <div class="market-row"><span class="market-name">02 / Fundamental Research</span><span class="gold">→</span></div>
    <div class="market-row"><span class="market-name">03 / Technical Analysis</span><span class="gold">→</span></div>
    <div class="market-row"><span class="market-name">04 / Risk Management</span><span class="gold">→</span></div>
    <div class="market-row"><span class="market-name">05 / AI Research Desk</span><span class="gold">→</span></div>
  </div>
</section>

<section id="market" class="page">
  <div class="eyebrow">MARKET INTELLIGENCE</div>
  <h1>Global Markets</h1>
  <p>Contoh instrumen untuk pengembangan sistem. Seluruh harga di bawah adalah data demo, bukan harga pasar.</p>
  <div class="card">
    <div class="market-row">
      <div><div class="market-name">XAUUSD</div><div class="market-sub">Gold / US Dollar</div></div>
      <div class="market-price">DEMO DATA<br><span class="gold">Not live</span></div>
    </div>
    <div class="market-row">
      <div><div class="market-name">EURUSD</div><div class="market-sub">Euro / US Dollar</div></div>
      <div class="market-price">DEMO DATA<br><span class="gold">Not live</span></div>
    </div>
    <div class="market-row">
      <div><div class="market-name">BTCUSD</div><div class="market-sub">Bitcoin / US Dollar</div></div>
      <div class="market-price">DEMO DATA<br><span class="gold">Not live</span></div>
    </div>
  </div>
  <div class="notice">Live market data integration: planned for a future development phase.</div>
</section>

<section id="fundamental" class="page">
  <div class="eyebrow">MACROECONOMIC RESEARCH</div>
  <h1>Fundamental Analysis</h1>
  <p>Kerangka untuk mempelajari faktor ekonomi yang memengaruhi pasar.</p>
  <div class="card">
    <h2>Federal Reserve</h2>
    <p>Analisis kebijakan suku bunga, komunikasi bank sentral dan ekspektasi pasar.</p>
    <div class="market-row"><span>Interest Rates</span><span class="gold">Research</span></div>
    <div class="market-row"><span>FOMC Statements</span><span class="gold">Research</span></div>
    <div class="market-row"><span>Inflation / CPI</span><span class="gold">Research</span></div>
    <div class="market-row"><span>Employment / NFP</span><span class="gold">Research</span></div>
  </div>
  <div class="card">
    <h2>Gold Macro Framework</h2>
    <p>Faktor yang perlu dipantau:</p>
    <ul>
      <li>Perubahan ekspektasi suku bunga AS.</li>
      <li>Pergerakan indeks dolar AS.</li>
      <li>Imbal hasil obligasi pemerintah AS.</li>
      <li>Permintaan aset safe haven.</li>
    </ul>
    <div class="notice">Hubungan antarvariabel tidak selalu berjalan satu arah. Perhatikan konteks dan data aktual.</div>
  </div>
</section>

<section id="technical" class="page">
  <div class="eyebrow">PRICE ACTION RESEARCH</div>
  <h1>Technical Analysis</h1>
  <p>Ruang kerja untuk menganalisis struktur harga dan indikator.</p>
  <div class="card">
    <h2>Analysis Framework</h2>
    <div class="market-row"><span>Moving Average 50</span><span class="gold">MA50</span></div>
    <div class="market-row"><span>Relative Strength Index</span><span class="gold">RSI</span></div>
    <div class="market-row"><span>Moving Average Convergence Divergence</span><span class="gold">MACD</span></div>
    <div class="market-row"><span>Support & Resistance</span><span class="gold">S/R</span></div>
    <div class="market-row"><span>Market Structure</span><span class="gold">Structure</span></div>
  </div>
  <div class="card">
    <h2>Multi-Timeframe Research</h2>
    <div class="market-row"><span>Weekly</span><span>W1</span></div>
    <div class="market-row"><span>Daily</span><span>D1</span></div>
    <div class="market-row"><span>4 Hours</span><span>H4</span></div>
    <div class="market-row"><span>1 Hour</span><span>H1</span></div>
    <div class="market-row"><span>15 Minutes</span><span>M15</span></div>
  </div>
</section>

<section id="risk" class="page">
  <div class="eyebrow">CAPITAL PROTECTION</div>
  <h1>Risk Management</h1>
  <p>Hitung risiko secara sederhana sebelum membuat keputusan trading.</p>
  <div class="card">
    <h2>Position Risk Calculator</h2>
    <label>Modal akun (USD)</label>
    <input id="capital" type="number" placeholder="Contoh: 100">
    <label>Risiko per transaksi (%)</label>
    <input id="riskPercent" type="number" value="1" step="0.1">
    <label>Stop Loss (pips / points)</label>
    <input id="stopDistance" type="number" placeholder="Contoh: 200">
    <button class="primary" onclick="calculateRisk()">Calculate Risk</button>
    <div id="riskResult" class="result">Hasil perhitungan akan muncul di sini.</div>
  </div>
  <div class="notice">Kalkulator ini menghitung nominal risiko berdasarkan modal dan persentase. Ini belum menghitung lot karena nilai pip, kontrak, dan spesifikasi instrumen berbeda-beda.</div>
</section>

<section id="research" class="page">
  <div class="eyebrow">FINOVA BRAIN / RESEARCH DESK</div>
  <h1>Research Desk</h1>
  <p>Workspace untuk menyiapkan pertanyaan riset dan analisis.</p>
  <div class="card">
    <h2>Research Workspace</h2>
    <label>Topik penelitian</label>
    <select id="researchTopic">
      <option>XAUUSD Fundamental</option>
      <option>XAUUSD Technical</option>
      <option>Federal Reserve</option>
      <option>Risk Management</option>
      <option>Financial Education</option>
    </select>
    <label>Pertanyaan atau catatan riset</label>
    <input id="researchQuestion" placeholder="Tulis pertanyaan penelitian...">
    <button class="primary" onclick="prepareResearch()">Prepare Research</button>
    <div id="researchResult" class="result">Research workspace siap digunakan.</div>
  </div>
  <div class="notice">
    FINOVA Brain belum terhubung ke model AI. Workspace ini belum menghasilkan jawaban AI otomatis. Integrasi AI akan dibuat melalui backend yang aman.
  </div>
</section>
</main>

<footer>
  FINOVA TERMINAL · VERSION 1.0<br><br>
  INDEPENDENT FINANCIAL INTELLIGENCE PLATFORM<br><br>
  Educational and research purposes only.
</footer>

<script>
function showPage(id,button){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  button.classList.add('active');
  window.scrollTo({top:0,behavior:'smooth'});
}

function calculateRisk(){
  const capital=Number(document.getElementById('capital').value);
  const percent=Number(document.getElementById('riskPercent').value);
  const distance=Number(document.getElementById('stopDistance').value);
  const output=document.getElementById('riskResult');

  if(capital<=0 || percent<=0 || percent>100 || distance<=0){
    output.textContent='Masukkan modal, persentase risiko, dan jarak stop loss yang valid.';
    return;
  }

  const amount=capital*percent/100;
  output.innerHTML=
    '<b>Maximum planned risk</b><br>'+
    '<span class="gold" style="font-size:24px">$'+amount.toFixed(2)+'</span><br>'+
    'Account equity: $'+capital.toFixed(2)+'<br>'+
    'Risk percentage: '+percent+'%<br>'+
    'Stop distance: '+distance+' points<br><br>'+
    '<span class="metric-note">Perkiraan nominal risiko, bukan rekomendasi ukuran lot.</span>';
}

function prepareResearch(){
  const topic=document.getElementById('researchTopic').value;
  const question=document.getElementById('researchQuestion').value.trim();
  const output=document.getElementById('researchResult');

  if(!question){
    output.textContent='Tulis pertanyaan penelitian terlebih dahulu.';
    return;
  }

  output.innerHTML='<b class="gold">RESEARCH BRIEF</b><br><br>'+
    '<b>Topic:</b> '+escapeHTML(topic)+'<br>'+
    '<b>Research question:</b> '+escapeHTML(question)+
    '<br><br>Brief berhasil disiapkan. AI integration belum aktif.';
}

function escapeHTML(value){
  return value.replace(/[&<>"']/g,function(c){
    return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];
  });
}
</script>
</body>
</html>
