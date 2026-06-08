<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EkoMarket — Belajar Struktur Pasar</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #12121a;
    --card: #1a1a26;
    --border: #2a2a3d;
    --accent1: #f5c842;
    --accent2: #4af0b0;
    --accent3: #f06060;
    --accent4: #7b6cf6;
    --text: #e8e8f0;
    --muted: #7070a0;
    --font-display: 'Syne', sans-serif;
    --font-body: 'DM Sans', sans-serif;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--font-body);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ── NOISE TEXTURE ── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 0;
  }

  /* ── HERO ── */
  .hero {
    position: relative;
    padding: 60px 40px 50px;
    text-align: center;
    overflow: hidden;
  }
  .hero-bg {
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 70% 60% at 50% -10%, rgba(245,200,66,0.18) 0%, transparent 70%),
                radial-gradient(ellipse 40% 40% at 80% 80%, rgba(74,240,176,0.08) 0%, transparent 60%);
    pointer-events: none;
  }
  .badge {
    display: inline-block;
    background: rgba(245,200,66,0.12);
    border: 1px solid rgba(245,200,66,0.35);
    color: var(--accent1);
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 2.5px;
    text-transform: uppercase;
    padding: 5px 14px;
    border-radius: 20px;
    margin-bottom: 20px;
    font-family: var(--font-display);
  }
  .hero h1 {
    font-family: var(--font-display);
    font-size: clamp(2.4rem, 6vw, 4.2rem);
    font-weight: 800;
    line-height: 1.05;
    letter-spacing: -1px;
    margin-bottom: 16px;
  }
  .hero h1 span { color: var(--accent1); }
  .hero p {
    color: var(--muted);
    font-size: 1rem;
    max-width: 500px;
    margin: 0 auto 32px;
    line-height: 1.7;
    font-weight: 300;
  }
  .score-bar {
    display: inline-flex;
    gap: 24px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 50px;
    padding: 10px 28px;
    font-size: 13px;
    font-family: var(--font-display);
    font-weight: 600;
  }
  .score-bar span { color: var(--muted); font-weight: 400; margin-right: 4px; }
  .score-xp { color: var(--accent2); }
  .score-level { color: var(--accent1); }
  .score-done { color: var(--accent4); }

  /* ── NAV ── */
  .nav {
    display: flex;
    gap: 8px;
    justify-content: center;
    padding: 0 20px 40px;
    flex-wrap: wrap;
  }
  .nav-btn {
    background: var(--card);
    border: 1px solid var(--border);
    color: var(--muted);
    font-family: var(--font-display);
    font-size: 13px;
    font-weight: 600;
    padding: 9px 20px;
    border-radius: 30px;
    cursor: pointer;
    transition: all .25s;
    letter-spacing: .3px;
  }
  .nav-btn:hover, .nav-btn.active {
    background: var(--accent1);
    border-color: var(--accent1);
    color: #0a0a0f;
  }

  /* ── SECTIONS ── */
  .section { display: none; padding: 0 20px 60px; max-width: 960px; margin: 0 auto; }
  .section.active { display: block; }

  /* ── MATERI CARDS ── */
  .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; }
  .market-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 28px;
    cursor: pointer;
    transition: all .3s cubic-bezier(.25,.8,.25,1);
    position: relative;
    overflow: hidden;
  }
  .market-card::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 3px;
    border-radius: 0 0 20px 20px;
    transition: opacity .3s;
    opacity: 0;
  }
  .market-card:hover { transform: translateY(-4px); border-color: rgba(245,200,66,.3); box-shadow: 0 16px 48px rgba(0,0,0,.4); }
  .market-card:hover::after { opacity: 1; }
  .card-icon { font-size: 2.2rem; margin-bottom: 14px; display: block; }
  .market-card h3 { font-family: var(--font-display); font-size: 1.1rem; font-weight: 700; margin-bottom: 8px; }
  .market-card p { color: var(--muted); font-size: .87rem; line-height: 1.6; }
  .card-tag {
    display: inline-block;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    padding: 3px 10px;
    border-radius: 20px;
    margin-top: 14px;
    font-family: var(--font-display);
  }

  .c-persaingan .card-tag { background: rgba(74,240,176,.12); color: var(--accent2); }
  .c-persaingan::after { background: var(--accent2); }
  .c-monopoli .card-tag { background: rgba(240,96,96,.12); color: var(--accent3); }
  .c-monopoli::after { background: var(--accent3); }
  .c-oligopoli .card-tag { background: rgba(123,108,246,.12); color: var(--accent4); }
  .c-oligopoli::after { background: var(--accent4); }
  .c-monopolistik .card-tag { background: rgba(245,200,66,.12); color: var(--accent1); }
  .c-monopolistik::after { background: var(--accent1); }

  /* ── DETAIL PANEL ── */
  .detail-panel {
    display: none;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 24px;
    padding: 32px;
    margin-top: 24px;
    animation: slideUp .35s cubic-bezier(.25,.8,.25,1);
  }
  .detail-panel.open { display: block; }
  @keyframes slideUp { from { opacity:0; transform:translateY(20px); } to { opacity:1; transform:translateY(0); } }
  .detail-panel h2 { font-family: var(--font-display); font-size: 1.5rem; font-weight: 800; margin-bottom: 20px; }
  .chars-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 14px; margin-bottom: 24px; }
  .char-item {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 16px;
    font-size: .875rem;
  }
  .char-item strong { display: block; font-family: var(--font-display); font-size: .75rem; letter-spacing: 1px; text-transform: uppercase; color: var(--muted); margin-bottom: 6px; }
  .example-box {
    background: rgba(245,200,66,.06);
    border: 1px dashed rgba(245,200,66,.3);
    border-radius: 14px;
    padding: 16px 20px;
    font-size: .9rem;
    color: var(--accent1);
    line-height: 1.7;
  }
  .example-box strong { display: block; font-family: var(--font-display); font-size: .7rem; letter-spacing: 1.5px; text-transform: uppercase; margin-bottom: 8px; color: rgba(245,200,66,.6); }
  .close-btn {
    margin-top: 20px;
    background: none;
    border: 1px solid var(--border);
    color: var(--muted);
    font-family: var(--font-display);
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 1px;
    text-transform: uppercase;
    padding: 8px 20px;
    border-radius: 20px;
    cursor: pointer;
    transition: all .2s;
  }
  .close-btn:hover { border-color: var(--accent3); color: var(--accent3); }

  /* ── COMPARISON TABLE ── */
  .table-wrap { overflow-x: auto; border-radius: 16px; border: 1px solid var(--border); }
  table { width: 100%; border-collapse: collapse; font-size: .875rem; }
  th {
    background: var(--surface);
    font-family: var(--font-display);
    font-size: .7rem;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--muted);
    padding: 14px 18px;
    text-align: left;
    border-bottom: 1px solid var(--border);
  }
  td { padding: 14px 18px; border-bottom: 1px solid rgba(255,255,255,.05); vertical-align: top; line-height: 1.6; }
  tr:last-child td { border-bottom: none; }
  tr:hover td { background: rgba(255,255,255,.02); }
  .dot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; margin-right: 6px; vertical-align: middle; }

  /* ── KUIS ── */
  .quiz-box {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 24px;
    padding: 36px;
    max-width: 680px;
    margin: 0 auto;
  }
  .quiz-progress {
    display: flex;
    gap: 6px;
    margin-bottom: 28px;
  }
  .prog-dot {
    height: 4px;
    flex: 1;
    border-radius: 2px;
    background: var(--border);
    transition: background .4s;
  }
  .prog-dot.done { background: var(--accent2); }
  .prog-dot.current { background: var(--accent1); }
  .quiz-q {
    font-family: var(--font-display);
    font-size: 1.15rem;
    font-weight: 700;
    line-height: 1.5;
    margin-bottom: 24px;
  }
  .quiz-options { display: grid; gap: 10px; }
  .quiz-opt {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 14px 20px;
    font-size: .925rem;
    cursor: pointer;
    transition: all .2s;
    text-align: left;
    color: var(--text);
    font-family: var(--font-body);
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .quiz-opt .opt-letter {
    font-family: var(--font-display);
    font-size: .75rem;
    font-weight: 700;
    width: 26px; height: 26px;
    border-radius: 8px;
    background: var(--border);
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
    transition: all .2s;
  }
  .quiz-opt:hover { border-color: rgba(245,200,66,.4); }
  .quiz-opt:hover .opt-letter { background: var(--accent1); color: #000; }
  .quiz-opt.correct { border-color: var(--accent2); background: rgba(74,240,176,.08); }
  .quiz-opt.correct .opt-letter { background: var(--accent2); color: #000; }
  .quiz-opt.wrong { border-color: var(--accent3); background: rgba(240,96,96,.08); }
  .quiz-opt.wrong .opt-letter { background: var(--accent3); color: #fff; }
  .quiz-opt.disabled { pointer-events: none; opacity: .6; }
  .feedback-box {
    margin-top: 16px;
    padding: 14px 18px;
    border-radius: 12px;
    font-size: .875rem;
    line-height: 1.6;
    display: none;
  }
  .feedback-box.show { display: block; }
  .feedback-box.correct { background: rgba(74,240,176,.1); border: 1px solid rgba(74,240,176,.3); color: var(--accent2); }
  .feedback-box.wrong { background: rgba(240,96,96,.1); border: 1px solid rgba(240,96,96,.3); color: var(--accent3); }
  .quiz-nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 24px;
  }
  .quiz-counter { font-size: .8rem; color: var(--muted); font-family: var(--font-display); }
  .btn-next {
    background: var(--accent1);
    color: #0a0a0f;
    border: none;
    font-family: var(--font-display);
    font-weight: 700;
    font-size: .85rem;
    padding: 10px 24px;
    border-radius: 30px;
    cursor: pointer;
    display: none;
    transition: all .2s;
    letter-spacing: .5px;
  }
  .btn-next:hover { transform: translateY(-1px); box-shadow: 0 8px 24px rgba(245,200,66,.3); }
  .result-box {
    text-align: center;
    padding: 20px;
  }
  .result-emoji { font-size: 4rem; margin-bottom: 16px; }
  .result-score {
    font-family: var(--font-display);
    font-size: 3rem;
    font-weight: 800;
    color: var(--accent1);
    margin-bottom: 8px;
  }
  .result-msg { color: var(--muted); font-size: .95rem; margin-bottom: 24px; }
  .btn-retry {
    background: var(--surface);
    border: 1px solid var(--border);
    color: var(--text);
    font-family: var(--font-display);
    font-weight: 700;
    font-size: .85rem;
    padding: 10px 28px;
    border-radius: 30px;
    cursor: pointer;
    transition: all .2s;
  }
  .btn-retry:hover { border-color: var(--accent1); color: var(--accent1); }

  /* ── SIMULASI ── */
  .sim-area {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
  }
  @media(max-width: 600px) { .sim-area { grid-template-columns: 1fr; } .sim-area { grid-template-columns: 1fr; } }
  .sim-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 24px;
  }
  .sim-card h3 { font-family: var(--font-display); font-weight: 700; margin-bottom: 16px; font-size: 1rem; }
  .slider-group { margin-bottom: 18px; }
  .slider-group label { font-size: .8rem; color: var(--muted); display: flex; justify-content: space-between; margin-bottom: 6px; }
  .slider-group label span { color: var(--accent1); font-weight: 600; }
  input[type=range] {
    width: 100%;
    appearance: none;
    height: 4px;
    border-radius: 2px;
    background: var(--border);
    outline: none;
  }
  input[type=range]::-webkit-slider-thumb {
    appearance: none;
    width: 16px; height: 16px;
    border-radius: 50%;
    background: var(--accent1);
    cursor: pointer;
    box-shadow: 0 0 0 3px rgba(245,200,66,.2);
  }
  .market-meter {
    margin-top: 20px;
    padding: 16px;
    background: var(--surface);
    border-radius: 14px;
  }
  .meter-label { font-size: .75rem; color: var(--muted); font-family: var(--font-display); letter-spacing: 1px; text-transform: uppercase; margin-bottom: 8px; }
  .meter-bar-wrap { background: var(--border); border-radius: 4px; height: 8px; overflow: hidden; margin-bottom: 6px; }
  .meter-bar { height: 100%; border-radius: 4px; transition: width .5s cubic-bezier(.25,.8,.25,1); }
  .meter-value { font-family: var(--font-display); font-size: 1.4rem; font-weight: 700; }
  .market-type-indicator {
    margin-top: 20px;
    padding: 14px 18px;
    border-radius: 14px;
    font-size: .875rem;
    font-family: var(--font-display);
    font-weight: 700;
    text-align: center;
    transition: all .4s;
    border: 1px solid;
  }

  /* ── SECTION HEADER ── */
  .sec-header { margin-bottom: 28px; }
  .sec-header h2 { font-family: var(--font-display); font-size: 1.6rem; font-weight: 800; margin-bottom: 6px; }
  .sec-header p { color: var(--muted); font-size: .875rem; }

  /* ── FOOTER ── */
  footer {
    text-align: center;
    padding: 32px;
    color: var(--muted);
    font-size: .8rem;
    border-top: 1px solid var(--border);
    margin-top: 40px;
  }
  footer strong { color: var(--accent1); }
</style>
</head>
<body>

<!-- HERO -->
<div class="hero">
  <div class="hero-bg"></div>
  <div class="badge">📚 Ekonomi SMA Kelas X</div>
  <h1>Belajar <span>Struktur Pasar</span><br>dengan Seru</h1>
  <p>Kenali jenis-jenis pasar, karakteristiknya, dan dampaknya pada kehidupan sehari-hari lewat materi interaktif, simulasi, dan kuis.</p>
  <div class="score-bar">
    <div><span>XP</span><span class="score-xp" id="xp-display">0</span></div>
    <div><span>Level</span><span class="score-level" id="level-display">1</span></div>
    <div><span>Kuis Selesai</span><span class="score-done" id="done-display">0</span></div>
  </div>
</div>

<!-- NAV -->
<div class="nav">
  <button class="nav-btn active" onclick="showSection('materi')">📖 Materi</button>
  <button class="nav-btn" onclick="showSection('perbandingan')">📊 Perbandingan</button>
  <button class="nav-btn" onclick="showSection('simulasi')">⚙️ Simulasi</button>
  <button class="nav-btn" onclick="showSection('kuis')">🎯 Kuis</button>
</div>

<!-- ══════════ SECTION: MATERI ══════════ -->
<div class="section active" id="sec-materi">
  <div class="sec-header">
    <h2>Empat Struktur Pasar Utama</h2>
    <p>Klik kartu untuk membaca detail, ciri-ciri, dan contoh nyata.</p>
  </div>

  <div class="grid-2">
    <div class="market-card c-persaingan" onclick="toggleDetail('persaingan')">
      <span class="card-icon">🏪</span>
      <h3>Pasar Persaingan Sempurna</h3>
      <p>Banyak penjual dan pembeli, produk homogen, harga ditentukan pasar.</p>
      <div class="card-tag">Kompetitif</div>
    </div>
    <div class="market-card c-monopoli" onclick="toggleDetail('monopoli')">
      <span class="card-icon">👑</span>
      <h3>Pasar Monopoli</h3>
      <p>Satu penjual menguasai seluruh pasar, tidak ada substitusi dekat.</p>
      <div class="card-tag">Dominan</div>
    </div>
    <div class="market-card c-oligopoli" onclick="toggleDetail('oligopoli')">
      <span class="card-icon">🤝</span>
      <h3>Pasar Oligopoli</h3>
      <p>Beberapa penjual besar saling mempengaruhi keputusan satu sama lain.</p>
      <div class="card-tag">Interdependen</div>
    </div>
    <div class="market-card c-monopolistik" onclick="toggleDetail('monopolistik')">
      <span class="card-icon">🛍️</span>
      <h3>Persaingan Monopolistik</h3>
      <p>Banyak penjual dengan produk yang dibedakan melalui diferensiasi.</p>
      <div class="card-tag">Diferensiasi</div>
    </div>
  </div>

  <!-- Detail Panels -->
  <div class="detail-panel" id="detail-persaingan">
    <h2 style="color:var(--accent2)">🏪 Pasar Persaingan Sempurna</h2>
    <div class="chars-grid">
      <div class="char-item"><strong>Jumlah Penjual</strong>Sangat banyak (tak terhingga)</div>
      <div class="char-item"><strong>Produk</strong>Homogen (identik/tidak dibedakan)</div>
      <div class="char-item"><strong>Harga</strong>Price taker — ditentukan pasar</div>
      <div class="char-item"><strong>Masuk/Keluar</strong>Bebas, tanpa hambatan</div>
      <div class="char-item"><strong>Informasi</strong>Sempurna & simetris</div>
      <div class="char-item"><strong>Keuntungan JK Panjang</strong>Nol (normal profit)</div>
    </div>
    <div class="example-box">
      <strong>Contoh Nyata di Indonesia</strong>
      Pasar beras di pasar tradisional, pasar sayur-mayur, pasar ikan, komoditas pertanian seperti jagung dan kedelai. Petani individu tidak bisa mempengaruhi harga — mereka hanya mengikuti harga yang terbentuk di pasar.
    </div>
    <div style="margin-top:14px;padding:14px 18px;background:rgba(74,240,176,.06);border-radius:12px;font-size:.875rem;color:var(--muted);line-height:1.7;">
      💡 <strong style="color:var(--accent2)">Mengapa penting?</strong> Pasar persaingan sempurna adalah model ideal efisiensi ekonomi. Harga = biaya marginal, tidak ada deadweight loss, dan sumber daya dialokasikan optimal.
    </div>
    <button class="close-btn" onclick="toggleDetail('persaingan')">✕ Tutup</button>
  </div>

  <div class="detail-panel" id="detail-monopoli">
    <h2 style="color:var(--accent3)">👑 Pasar Monopoli</h2>
    <div class="chars-grid">
      <div class="char-item"><strong>Jumlah Penjual</strong>Satu (tunggal)</div>
      <div class="char-item"><strong>Produk</strong>Unik, tidak ada substitusi dekat</div>
      <div class="char-item"><strong>Harga</strong>Price maker — menentukan harga</div>
      <div class="char-item"><strong>Masuk/Keluar</strong>Tertutup / sangat sulit (barriers to entry)</div>
      <div class="char-item"><strong>Kurva Permintaan</strong>Sama dengan kurva pasar (menurun)</div>
      <div class="char-item"><strong>Keuntungan JK Panjang</strong>Supernormal profit</div>
    </div>
    <div class="example-box">
      <strong>Contoh Nyata di Indonesia</strong>
      PT PLN (listrik rumah tangga), PT KAI (kereta api jarak jauh), PDAM (air minum kota). Pemerintah sering menciptakan monopoli alami untuk layanan publik demi efisiensi skala.
    </div>
    <div style="margin-top:14px;padding:14px 18px;background:rgba(240,96,96,.06);border-radius:12px;font-size:.875rem;color:var(--muted);line-height:1.7;">
      💡 <strong style="color:var(--accent3)">Dampak negatif:</strong> Harga lebih tinggi dari kompetitif, output lebih rendah, dan terjadi deadweight loss. Pemerintah biasanya mengatur monopoli alami atau memberikan subsidi.
    </div>
    <button class="close-btn" onclick="toggleDetail('monopoli')">✕ Tutup</button>
  </div>

  <div class="detail-panel" id="detail-oligopoli">
    <h2 style="color:var(--accent4)">🤝 Pasar Oligopoli</h2>
    <div class="chars-grid">
      <div class="char-item"><strong>Jumlah Penjual</strong>Beberapa (3-10 perusahaan besar)</div>
      <div class="char-item"><strong>Produk</strong>Homo
