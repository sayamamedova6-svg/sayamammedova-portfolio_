# sayamammedova-portfolio_Sayaxanim mammedova portfolio · HTML
<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Məmmədova Sayaxanım — Mühasib</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,500;0,9..144,600;0,9..144,700;1,9..144,500&family=Inter:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
 
  :root{
    --navy: #16223F;
    --navy-deep: #0E1830;
    --paper: #F6F2E7;
    --paper-line: #DED2AF;
    --ink: #22242C;
    --gold: #B4893D;
    --gold-soft: #E4CE9C;
    --wine: #8C4A55;
    --max-w: 1080px;
  }
 
  *{ box-sizing:border-box; margin:0; padding:0; }
 
  html{ scroll-behavior:smooth; }
 
  body{
    background: var(--paper);
    color: var(--ink);
    font-family: 'Inter', sans-serif;
    -webkit-font-smoothing: antialiased;
    overflow-x: hidden;
  }
 
  ::selection{ background: var(--gold-soft); color: var(--navy-deep); }
 
  h1,h2,h3{
    font-family: 'Fraunces', serif;
    font-weight: 600;
    letter-spacing: -0.01em;
  }
 
  .mono{ font-family: 'IBM Plex Mono', monospace; }
 
  .eyebrow{
    font-family: 'IBM Plex Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--gold);
    display: flex;
    align-items: center;
    gap: 0.6rem;
    margin-bottom: 1.1rem;
  }
  .eyebrow::before{
    content:"";
    width: 28px;
    height: 1px;
    background: var(--gold);
    display:inline-block;
  }
 
  .wrap{
    max-width: var(--max-w);
    margin: 0 auto;
    padding: 0 32px;
  }
 
  section{ padding: 110px 0; position: relative; }
 
  /* ---------- Ledger paper texture ---------- */
  .ledger-bg{
    background-image: repeating-linear-gradient(
      to bottom,
      transparent 0px,
      transparent 37px,
      var(--paper-line) 38px
    );
    background-position: 0 12px;
  }
 
  /* ---------- HERO ---------- */
  .hero{
    background: var(--navy);
    color: var(--paper);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    position: relative;
    overflow: hidden;
    padding: 60px 0;
  }
  .hero::before{
    /* faint ledger ruling on navy */
    content:"";
    position:absolute; inset:0;
    background-image: repeating-linear-gradient(
      to bottom,
      transparent 0px,
      transparent 41px,
      rgba(228, 206, 156, 0.06) 42px
    );
    pointer-events:none;
  }
  .hero::after{
    content:"";
    position:absolute;
    left: -1px; top:0; bottom:0;
    width: 1px;
    background: rgba(228,206,156,0.14);
    left: 96px;
  }
 
  .hero-wrap{ position: relative; z-index: 2; }
 
  .hero-tag{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: var(--gold-soft);
    border: 1px solid rgba(228,206,156,0.35);
    padding: 6px 14px;
    border-radius: 999px;
    display:inline-flex;
    align-items:center;
    gap: 8px;
    opacity: 0;
    animation: rise 0.8s 0.15s ease forwards;
  }
  .hero-tag .dot{
    width:6px; height:6px; border-radius:50%;
    background: var(--gold);
    box-shadow: 0 0 0 3px rgba(180,137,61,0.25);
  }
 
  .hero h1{
    font-size: clamp(3rem, 8vw, 6rem);
    line-height: 0.98;
    margin-top: 28px;
    color: #FAF6EC;
    opacity: 0;
    animation: rise 0.9s 0.3s ease forwards;
  }
  .hero h1 span{
    display:block;
    color: transparent;
    -webkit-text-stroke: 1px rgba(250,246,236,0.55);
  }
 
  .hero-sub{
    margin-top: 26px;
    max-width: 520px;
    font-size: 1.05rem;
    line-height: 1.65;
    color: rgba(246,242,231,0.72);
    opacity: 0;
    animation: rise 0.9s 0.5s ease forwards;
  }
 
  .hero-line{
    margin-top: 46px;
    display:flex;
    align-items:center;
    gap: 22px;
    opacity: 0;
    animation: rise 0.9s 0.65s ease forwards;
  }
  .hero-line svg{ width: 220px; height: 14px; }
  .hero-line path{
    stroke: var(--gold);
    stroke-width: 1.5;
    fill:none;
    stroke-dasharray: 400;
    stroke-dashoffset: 400;
    animation: draw 1.4s 1.1s ease forwards;
  }
  .hero-line-label{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.12em;
    color: rgba(246,242,231,0.5);
    text-transform: uppercase;
  }
 
  @keyframes rise{
    from{ opacity:0; transform: translateY(18px); }
    to{ opacity:1; transform: translateY(0); }
  }
  @keyframes draw{ to{ stroke-dashoffset: 0; } }
 
  .hero-contacts{
    margin-top: 60px;
    display: flex;
    flex-wrap: wrap;
    gap: 34px;
    opacity: 0;
    animation: rise 0.9s 0.8s ease forwards;
  }
  .hero-contacts a, .hero-contacts span{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.82rem;
    color: rgba(246,242,231,0.68);
    text-decoration:none;
    border-bottom: 1px solid transparent;
    transition: color 0.2s, border-color 0.2s;
  }
  .hero-contacts a:hover{
    color: var(--gold-soft);
    border-color: var(--gold-soft);
  }
 
  /* ---------- Reveal on scroll ---------- */
  .reveal{
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .reveal.in{ opacity:1; transform: translateY(0); }
 
  /* ---------- ABOUT ---------- */
  .about-grid{
    display:grid;
    grid-template-columns: 0.9fr 1.4fr;
    gap: 60px;
    align-items: start;
  }
  .about-quote{
    font-family:'Fraunces', serif;
    font-style: italic;
    font-size: 1.5rem;
    line-height: 1.4;
    color: var(--navy);
    border-left: 2px solid var(--gold);
    padding-left: 22px;
  }
  .about-body p{
    font-size: 1.02rem;
    line-height: 1.85;
    color: #40403c;
  }
  .about-body p + p{ margin-top: 18px; }
  .about-body strong{ color: var(--navy); font-weight: 600; }
 
  /* ---------- EXPERIENCE ---------- */
  .exp-head{
    display:flex;
    justify-content: space-between;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 14px;
    border-bottom: 1px solid var(--paper-line);
    padding-bottom: 18px;
    margin-bottom: 8px;
  }
  .exp-role{ font-size: 1.7rem; }
  .exp-dates{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.85rem;
    color: var(--gold);
    background: rgba(180,137,61,0.1);
    padding: 5px 12px;
    border-radius: 4px;
  }
 
  .ledger-row{
    display:grid;
    grid-template-columns: 34px 1fr;
    gap: 18px;
    padding: 22px 6px;
    border-bottom: 1px solid var(--paper-line);
    transition: background 0.25s;
  }
  .ledger-row:hover{ background: rgba(180,137,61,0.06); }
  .ledger-row:hover .ledger-num{ color: var(--gold); border-color: var(--gold); }
  .ledger-num{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.75rem;
    color: #A79E86;
    border: 1px solid #D9CBA6;
    border-radius: 50%;
    width: 28px; height: 28px;
    display:flex; align-items:center; justify-content:center;
    transition: color 0.25s, border-color 0.25s;
    flex-shrink: 0;
  }
  .ledger-row p{ font-size: 0.98rem; line-height: 1.6; color: #35352f; padding-top: 2px; }
 
  /* ---------- SKILLS — T-ACCOUNT ---------- */
  .t-account{
    background: #FCFAF3;
    border: 1px solid var(--paper-line);
    border-radius: 6px;
    overflow: hidden;
    box-shadow: 0 30px 60px -35px rgba(22,34,63,0.35);
  }
  .t-head{
    text-align:center;
    font-family:'Fraunces', serif;
    font-size: 1.15rem;
    padding: 20px;
    background: var(--navy);
    color: var(--paper);
    letter-spacing: 0.02em;
  }
  .t-cols{
    display:grid;
    grid-template-columns: 1fr 1fr;
    position: relative;
  }
  .t-cols::before{
    content:"";
    position:absolute;
    left:50%; top:0; bottom:0;
    width:1px;
    background: var(--paper-line);
  }
  .t-col{ padding: 30px 34px 34px; }
  .t-col-title{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--gold);
    border-bottom: 1px solid var(--paper-line);
    padding-bottom: 12px;
    margin-bottom: 16px;
  }
  .t-col ul{ list-style:none; }
  .t-col li{
    font-size: 0.94rem;
    padding: 9px 0;
    border-bottom: 1px dashed #E4D8B4;
    color: #33332e;
    display:flex;
    align-items:baseline;
    gap: 10px;
  }
  .t-col li::before{
    content:"—";
    color: var(--gold);
    font-family:'IBM Plex Mono', monospace;
  }
  .t-col li:last-child{ border-bottom:none; }
 
  .t-footer{
    padding: 16px 34px;
    background: var(--navy-deep);
    color: var(--gold-soft);
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.78rem;
    letter-spacing: 0.05em;
    text-align:center;
  }
 
  /* ---------- EDUCATION ---------- */
  .edu-card{
    display:grid;
    grid-template-columns: 130px 1fr;
    gap: 34px;
    align-items:center;
    background: #FCFAF3;
    border: 1px solid var(--paper-line);
    border-radius: 6px;
    padding: 34px;
  }
  .edu-years{
    font-family:'IBM Plex Mono', monospace;
    font-size: 1.05rem;
    color: var(--navy);
    text-align:center;
    border-right: 1px solid var(--paper-line);
    padding-right: 30px;
  }
  .edu-years small{
    display:block;
    font-size: 0.65rem;
    letter-spacing: 0.14em;
    color: var(--gold);
    margin-top: 6px;
    text-transform:uppercase;
  }
  .edu-name{ font-size: 1.2rem; margin-bottom: 6px; }
  .edu-major{ color: #55554e; font-size: 0.95rem; }
 
  /* ---------- LANGUAGES ---------- */
  .lang-row{ margin-bottom: 24px; }
  .lang-row:last-child{ margin-bottom:0; }
  .lang-top{
    display:flex; justify-content:space-between;
    font-size: 0.92rem;
    margin-bottom: 8px;
  }
  .lang-top .name{ font-weight: 600; color: var(--navy); }
  .lang-top .level{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.75rem;
    color: var(--gold);
  }
  .lang-bar{
    height: 6px;
    background: #E9DEBE;
    border-radius: 3px;
    overflow:hidden;
  }
  .lang-fill{
    height:100%;
    background: linear-gradient(90deg, var(--gold), var(--wine));
    border-radius: 3px;
    width: 0%;
    transition: width 1.2s cubic-bezier(.2,.7,.2,1);
  }
 
  /* ---------- QUALITIES ---------- */
  .chips{ display:flex; flex-wrap:wrap; gap: 12px; }
  .chip{
    font-size: 0.85rem;
    padding: 10px 18px;
    border: 1px solid var(--navy);
    border-radius: 999px;
    color: var(--navy);
    font-family:'IBM Plex Mono', monospace;
    transition: background 0.25s, color 0.25s;
  }
  .chip:hover{ background: var(--navy); color: var(--paper); }
 
  /* ---------- two-col section headers ---------- */
  .sec-head{
    display:flex;
    justify-content: space-between;
    align-items: flex-end;
    margin-bottom: 46px;
    flex-wrap: wrap;
    gap: 16px;
  }
  .sec-head h2{ font-size: clamp(1.8rem, 3.4vw, 2.6rem); color: var(--navy); }
  .sec-head .idx{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.8rem;
    color: #A79E86;
  }
 
  .two-col{ display:grid; grid-template-columns: 1fr 1fr; gap: 60px; }
 
  /* ---------- CONTACT / FOOTER ---------- */
  .contact{
    background: var(--navy);
    color: var(--paper);
    position: relative;
    overflow: hidden;
  }
  .contact::before{
    content:"";
    position:absolute; inset:0;
    background-image: repeating-linear-gradient(
      to bottom, transparent 0px, transparent 41px, rgba(228,206,156,0.05) 42px
    );
  }
  .contact-wrap{ position:relative; z-index:2; }
  .contact-grid{
    display:grid;
    grid-template-columns: 1.3fr 1fr;
    gap: 60px;
    align-items:center;
  }
  .contact h2{
    font-size: clamp(2.1rem, 4vw, 3.1rem);
    color: #FAF6EC;
    margin-bottom: 18px;
  }
  .contact p.lead{ color: rgba(246,242,231,0.65); font-size: 1rem; max-width: 420px; line-height:1.7; }
 
  .contact-list{ margin-top: 10px; }
  .contact-item{
    display:flex; gap: 16px; align-items:center;
    padding: 16px 0;
    border-bottom: 1px solid rgba(228,206,156,0.16);
  }
  .contact-item:last-child{ border-bottom:none; }
  .contact-item .k{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.68rem;
    letter-spacing: 0.14em;
    text-transform:uppercase;
    color: var(--gold-soft);
    width: 90px;
    flex-shrink:0;
  }
  .contact-item .v{ color: #FAF6EC; font-size: 0.95rem; }
  .contact-item a{ color: #FAF6EC; text-decoration:none; }
  .contact-item a:hover{ color: var(--gold-soft); }
 
  /* stamp */
  .stamp{
    width: 168px; height: 168px;
    border-radius: 50%;
    border: 2px solid var(--gold);
    display:flex; align-items:center; justify-content:center;
    margin-left: auto;
    position: relative;
    transform: rotate(-11deg);
    opacity: 0.9;
  }
  .stamp::before{
    content:"";
    position:absolute; inset: 8px;
    border: 1px solid var(--gold);
    border-radius: 50%;
  }
  .stamp-text{
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.14em;
    color: var(--gold-soft);
    text-align:center;
    line-height: 1.6;
  }
  .stamp-text b{ display:block; font-size: 0.85rem; color: var(--gold-soft); }
 
  footer{
    text-align:center;
    padding: 26px 0 34px;
    font-family:'IBM Plex Mono', monospace;
    font-size: 0.7rem;
    color: rgba(246,242,231,0.35);
    position: relative; z-index: 2;
  }
 
  /* ---------- RESPONSIVE ---------- */
  @media (max-width: 800px){
    .about-grid, .two-col, .contact-grid{ grid-template-columns: 1fr; }
    .t-cols{ grid-template-columns: 1fr; }
    .t-cols::before{ display:none; }
    .t-col:first-child{ border-bottom: 1px solid var(--paper-line); }
    .edu-card{ grid-template-columns: 1fr; text-align:center; }
    .edu-years{ border-right:none; border-bottom: 1px solid var(--paper-line); padding: 0 0 18px; }
    .hero::after{ left: 24px; }
    .stamp{ margin: 0 auto; }
    section{ padding: 80px 0; }
  }
 
  @media (prefers-reduced-motion: reduce){
    *{ animation: none !important; transition: none !important; }
    .reveal{ opacity:1; transform:none; }
    .hero-tag, .hero h1, .hero-sub, .hero-line, .hero-contacts{ opacity:1; }
  }
 
</style>
</head>
<body>
 
  <!-- ============ HERO ============ -->
  <section class="hero">
    <div class="wrap hero-wrap">
      <div class="hero-tag"><span class="dot"></span>MÜHASİB · BAKI</div>
      <h1>MƏMMƏDOVA<br><span>SAYAXANIM</span></h1>
      <p class="hero-sub">Rəssamlıq təhsili almış, mühasibatlıq sahəsində analitik dəqiqliklə çalışan mütəxəssis — rəqəmlərin arxasındakı nizamı görən göz.</p>
 
      <div class="hero-line">
        <svg viewBox="0 0 220 14"><path d="M0,7 L220,7"/></svg>
        <span class="hero-line-label">29.09.2023 — hal-hazıradək</span>
      </div>
 
      <div class="hero-contacts">
        <a href="tel:0774337455">077-433-74-55</a>
        <a href="mailto:sayamamedova6@gmail.com">sayamamedova6@gmail.com</a>
        <span>Bakı, Xəzər r., Mərdəkan</span>
      </div>
    </div>
  </section>
 
  <!-- ============ ABOUT ============ -->
  <section class="ledger-bg">
    <div class="wrap">
      <div class="sec-head reveal">
        <div>
          <div class="eyebrow">Haqqımda</div>
          <h2>İki dilin danışdığı bir zehin</h2>
        </div>
        <span class="idx mono">01 / 06</span>
      </div>
 
      <div class="about-grid">
        <div class="about-quote reveal">“Rəqəmlər də, xətlər də — düzgün yerinə qoyulanda gözəldir.”</div>
        <div class="about-body reveal">
          <p>Sayaxanım Məmmədova Azərbaycan Dövlət Mədəniyyət və İncəsənət Universitetini <strong>Təsviri incəsənət müəllimi</strong> ixtisası üzrə bitirib. Bu təhsil ona vizual detala qarşı həssaslıq və nizamlı, tərtibli iş üslubu qazandırıb.</p>
          <p>2023-cü ilin sentyabrından bəri <strong>mühasibatlıq sahəsində</strong> çalışır: qaimə və müqavilələrin hazırlanmasından tutmuş, debitor-kreditor uçotuna və maliyyə hesabatlarının sistemləşdirilməsinə qədər geniş məsuliyyət dairəsi daşıyır.</p>
          <p>İşinə <strong>analitik düşüncə, stressə davamlılıq və operativ qərarvermə</strong> bacarığını gətirir — komanda daxilində etibarlı və nizam-intizamlı tərəfdaş kimi tanınır.</p>
        </div>
      </div>
    </div>
  </section>
 
  <!-- ============ EXPERIENCE ============ -->
  <section>
    <div class="wrap">
      <div class="sec-head reveal">
        <div>
          <div class="eyebrow">Təcrübə</div>
          <h2>Mühasibatlıq üzrə</h2>
        </div>
        <span class="idx mono">02 / 06</span>
      </div>
 
      <div class="reveal">
        <div class="exp-head">
          <div class="exp-role">Mühasib</div>
          <div class="exp-dates mono">29.09.2023 — hal-hazıradək</div>
        </div>
 
        <div class="ledger-row"><div class="ledger-num mono">01</div><p>Qaimə, akt və müqavilələrin hazırlanması və qeydiyyatı</p></div>
        <div class="ledger-row"><div class="ledger-num mono">02</div><p>Debitor və kreditor borclarının uçotu və nəzarəti</p></div>
        <div class="ledger-row"><div class="ledger-num mono">03</div><p>Bank ödəniş tapşırıqlarının hazırlanması</p></div>
        <div class="ledger-row"><div class="ledger-num mono">04</div><p>Müqavilə və ödəniş sənədlərinin yoxlanılması</p></div>
        <div class="ledger-row"><div class="ledger-num mono">05</div><p>Maliyyə sənədlərinin sistemləşdirilməsi və arxivləşdirilməsi</p></div>
        <div class="ledger-row"><div class="ledger-num mono">06</div><p>Gündəlik maliyyə əməliyyatlarının izlənməsi</p></div>
        <div class="ledger-row"><div class="ledger-num mono">07</div><p>Hesabatların hazırlanmasında iştirak</p></div>
      </div>
    </div>
  </section>
 
  <!-- ============ SKILLS — T ACCOUNT ============ -->
  <section class="ledger-bg">
    <div class="wrap">
      <div class="sec-head reveal">
        <div>
          <div class="eyebrow">Bacarıqlar</div>
          <h2>Balans: dəqiqlik və yaradıcılıq</h2>
        </div>
        <span class="idx mono">03 / 06</span>
      </div>
 
      <div class="t-account reveal">
        <div class="t-head">Bacarıq Hesabı</div>
        <div class="t-cols">
          <div class="t-col">
            <div class="t-col-title">Mühasibatlıq</div>
            <ul>
              <li>Mühasibat uçotu prinsipləri</li>
              <li>Maliyyə sənədlərinin işlənməsi</li>
              <li>ƏDV və ilkin vergi bilikləri</li>
              <li>Debitor/kreditor hesablaşmaları</li>
              <li>Müqavilə və qaimə sənədləşməsi</li>
              <li>Excel (formulalar, hesablama cədvəlləri)</li>
            </ul>
          </div>
          <div class="t-col">
            <div class="t-col-title">Yaradıcılıq &amp; Alətlər</div>
            <ul>
              <li>AutoCAD</li>
              <li>3D Max</li>
              <li>Adobe Illustrator</li>
              <li>Canva</li>
              <li>Microsoft PowerPoint</li>
              <li>Microsoft Word</li>
            </ul>
          </div>
        </div>
        <div class="t-footer">BALANS — analitik düşünmə · detallara diqqətlilik · vaxtın idarə olunması</div>
      </div>
    </div>
  </section>
 
  <!-- ============ EDUCATION + LANGUAGES ============ -->
  <section>
    <div class="wrap">
      <div class="sec-head reveal">
        <div>
          <div class="eyebrow">Təhsil &amp; Dillər</div>
          <h2>Əsaslar</h2>
        </div>
        <span class="idx mono">04 / 06</span>
      </div>
 
      <div class="two-col">
        <div class="reveal">
          <div class="edu-card">
            <div class="edu-years">2019<br>—<br>2023<small>Bakalavr</small></div>
            <div>
              <div class="edu-name">Azərbaycan Dövlət Mədəniyyət və İncəsənət Universiteti</div>
              <div class="edu-major">İxtisas: Təsviri incəsənət müəllimi</div>
            </div>
          </div>
        </div>
 
        <div class="reveal" id="languages">
          <div class="lang-row">
            <div class="lang-top"><span class="name">Azərbaycan dili</span><span class="level mono">Ana dili</span></div>
            <div class="lang-bar"><div class="lang-fill" data-w="100"></div></div>
          </div>
          <div class="lang-row">
            <div class="lang-top"><span class="name">Rus dili</span><span class="level mono">Orta</span></div>
            <div class="lang-bar"><div class="lang-fill" data-w="55"></div></div>
          </div>
          <div class="lang-row">
            <div class="lang-top"><span class="name">İngilis dili</span><span class="level mono">Upper-Intermediate</span></div>
            <div class="lang-bar"><div class="lang-fill" data-w="75"></div></div>
          </div>
        </div>
      </div>
    </div>
  </section>
 
  <!-- ============ QUALITIES ============ -->
  <section class="ledger-bg">
    <div class="wrap">
      <div class="sec-head reveal">
        <div>
          <div class="eyebrow">Şəxsi keyfiyyətlər</div>
          <h2>Necə işləyir</h2>
        </div>
        <span class="idx mono">05 / 06</span>
      </div>
      <div class="chips reveal">
        <span class="chip">Məsuliyyətli və dürüst</span>
        <span class="chip">Stressə davamlı</span>
        <span class="chip">Komanda ilə işləmə bacarığı</span>
        <span class="chip">Operativ qərarvermə qabiliyyəti</span>
        <span class="chip">Ünsiyyətcil və nizam-intizamlı</span>
      </div>
    </div>
  </section>
 
  <!-- ============ CONTACT ============ -->
  <section class="contact">
    <div class="wrap contact-wrap">
      <div class="sec-head" style="margin-bottom:0;">
        <div></div>
        <span class="idx mono" style="color:rgba(246,242,231,0.4)">06 / 06</span>
      </div>
 
      <div class="contact-grid" style="margin-top:36px;">
        <div class="reveal">
          <div class="eyebrow" style="color:var(--gold-soft)">Əlaqə</div>
          <h2>Birgə işləməyə hazıram</h2>
          <p class="lead">Suallarınız və ya əməkdaşlıq təklifləriniz üçün mənimlə birbaşa əlaqə saxlaya bilərsiniz.</p>
 
          <div class="contact-list">
            <div class="contact-item"><div class="k">Telefon</div><div class="v"><a href="tel:0774337455">077-433-74-55</a></div></div>
            <div class="contact-item"><div class="k">E-poçt</div><div class="v"><a href="mailto:sayamamedova6@gmail.com">sayamamedova6@gmail.com</a></div></div>
            <div class="contact-item"><div class="k">Ünvan</div><div class="v">Bakı şəhəri, Xəzər rayonu, Mərdəkan qəsəbəsi, Arablinski küçəsi 19</div></div>
          </div>
        </div>
 
        <div class="reveal">
          <div class="stamp">
            <div class="stamp-text">MÜHASİB<br><b>TƏSDİQLƏNDİ</b>BAKI · 2023</div>
          </div>
        </div>
      </div>
    </div>
    <footer>©️ Məmmədova Sayaxanım</footer>
  </section>
 
<script>
  // scroll reveal
  const revealEls = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{
      if(e.isIntersecting){
        e.target.classList.add('in');
        io.unobserve(e.target);
      }
    });
  }, { threshold: 0.15 });
  revealEls.forEach(el=>io.observe(el));
 
  // language bars fill when in view
  const langSection = document.getElementById('languages');
  const langIo = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{
      if(e.isIntersecting){
        document.querySelectorAll('.lang-fill').forEach(f=>{
          f.style.width = f.getAttribute('data-w') + '%';
        });
        langIo.unobserve(e.target);
      }
    });
  }, { threshold: 0.3 });
  if(langSection) langIo.observe(langSection);
</script>
 
</body>
</html>