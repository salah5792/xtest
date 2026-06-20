[learnityx.html](https://github.com/user-attachments/files/29158291/learnityx.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Learnity X — AI Skills for the Modern Workplace</title>
<meta name="description" content="Learnity X trains people and teams to work smarter with AI — Office automation, content creation, design, and the tools that connect them.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#0E1116;
    --ink-soft:#151A21;
    --panel:#1A2029;
    --line:rgba(250,248,244,0.09);
    --paper:#FAF8F4;
    --paper-dim:#B9BCC2;
    --muted:#7A8087;
    --emerald:#2BA374;
    --emerald-deep:#1F8A5F;
    --emerald-soft:rgba(43,163,116,0.13);
    --gold:#C9A24B;
    --gold-soft:rgba(201,162,75,0.14);
    --radius:14px;
    --maxw:1180px;
    font-size:16px;
  }

  *{box-sizing:border-box;margin:0;padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--ink);
    color:var(--paper);
    font-family:'Inter',sans-serif;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }

  body::before{
    content:"";
    position:fixed;
    inset:0;
    background:
      radial-gradient(ellipse 900px 520px at 12% -8%, rgba(43,163,116,0.14), transparent 60%),
      radial-gradient(ellipse 700px 480px at 108% 8%, rgba(201,162,75,0.07), transparent 60%);
    pointer-events:none;
    z-index:0;
  }

  h1,h2,h3,h4{
    font-family:'Space Grotesk',sans-serif;
    font-weight:600;
    letter-spacing:-0.02em;
    color:var(--paper);
  }

  a{color:inherit;text-decoration:none;}
  img,svg{display:block;max-width:100%;}
  ul{list-style:none;}
  button{font:inherit;cursor:pointer;background:none;border:none;}

  .wrap{max-width:var(--maxw);margin:0 auto;padding:0 28px;position:relative;z-index:1;}

  :focus-visible{outline:2px solid var(--gold);outline-offset:3px;border-radius:4px;}

  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.01ms !important;animation-iteration-count:1 !important;transition-duration:0.01ms !important;scroll-behavior:auto !important;}
  }

  /* ---------- SCROLL PROGRESS ---------- */
  .progress-bar{
    position:fixed;top:0;left:0;height:2px;
    background:linear-gradient(90deg, var(--emerald), var(--gold));
    width:0%;
    z-index:100;
    transition:width .1s linear;
  }

  /* ---------- NAV ---------- */
  header{
    position:sticky;top:0;z-index:50;
    background:rgba(14,17,22,0.80);
    backdrop-filter:blur(14px);
    border-bottom:1px solid var(--line);
  }
  nav{
    display:flex;align-items:center;justify-content:space-between;
    padding:18px 28px;
    max-width:var(--maxw);margin:0 auto;
  }
  .logo{
    font-family:'Space Grotesk',sans-serif;
    font-size:1.28rem;font-weight:700;
    display:flex;align-items:center;gap:9px;
    letter-spacing:-0.01em;
  }
  .logo .mark{
    width:26px;height:26px;
    display:flex;align-items:center;justify-content:center;
    background:var(--emerald-deep);
    border-radius:7px;
    font-size:0.85rem;
    color:#fff;
    font-weight:700;
  }
  .nav-links{display:flex;gap:34px;align-items:center;}
  .nav-links a{
    font-size:0.92rem;color:var(--paper-dim);
    transition:color .2s ease;
  }
  .nav-links a:hover{color:var(--paper);}
  .nav-cta{
    background:var(--paper);
    color:var(--ink);
    padding:10px 20px;
    border-radius:999px;
    font-size:0.88rem;
    font-weight:600;
    transition:transform .2s ease, background .2s ease;
    display:inline-block;
  }
  .nav-cta:hover{background:var(--gold);transform:translateY(-1px);}
  .nav-toggle{display:none;color:var(--paper);font-size:1.6rem;}

  /* ---------- HERO ---------- */
  .hero{padding:96px 0 80px;position:relative;}
  .hero-grid{display:grid;grid-template-columns:1.1fr 0.9fr;gap:56px;align-items:center;}
  .eyebrow{
    display:inline-flex;align-items:center;gap:8px;
    font-size:0.8rem;font-weight:600;
    color:var(--gold);
    text-transform:uppercase;letter-spacing:0.08em;
    background:var(--gold-soft);
    border:1px solid rgba(201,162,75,0.28);
    padding:7px 14px;border-radius:999px;
    margin-bottom:22px;
  }
  .hero h1{font-size:clamp(2.4rem, 4.6vw, 3.85rem);line-height:1.06;margin-bottom:22px;}
  .hero h1 em{font-style:normal;color:var(--emerald);}
  .hero p.lead{font-size:1.15rem;color:var(--paper-dim);max-width:520px;margin-bottom:34px;}
  .hero-actions{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:42px;}
  .btn{
    padding:14px 26px;border-radius:999px;font-weight:600;font-size:0.95rem;
    display:inline-flex;align-items:center;gap:8px;
    transition:all .2s ease;border:1px solid transparent;
  }
  .btn-primary{background:var(--emerald-deep);color:#fff;}
  .btn-primary:hover{background:var(--emerald);transform:translateY(-2px);box-shadow:0 10px 30px rgba(43,163,116,0.3);}
  .btn-ghost{background:transparent;border-color:var(--line);color:var(--paper);}
  .btn-ghost:hover{border-color:var(--paper-dim);background:rgba(255,255,255,0.03);}

  .hero-stats{display:flex;gap:38px;border-top:1px solid var(--line);padding-top:24px;}
  .hero-stats div b{font-family:'Space Grotesk',sans-serif;font-size:1.6rem;display:block;color:var(--paper);}
  .hero-stats div span{font-size:0.82rem;color:var(--muted);}

  /* Hero scene: animated SVG illustration */
  .hero-scene{
    position:relative;
    background:var(--panel);
    border:1px solid var(--line);
    border-radius:20px;
    padding:0;
    min-height:420px;
    overflow:hidden;
    display:flex;align-items:center;justify-content:center;
  }
  .hero-scene svg{width:100%;height:100%;}

  /* ---------- SECTION SHARED ---------- */
  section{padding:90px 0;position:relative;}
  .section-head{max-width:640px;margin-bottom:54px;}
  .section-head .eyebrow{margin-bottom:16px;}
  .section-head h2{font-size:clamp(1.8rem, 3vw, 2.5rem);margin-bottom:14px;}
  .section-head p{color:var(--paper-dim);font-size:1.04rem;}

  /* ---------- WHY ---------- */
  .why{background:var(--ink-soft);border-top:1px solid var(--line);border-bottom:1px solid var(--line);}
  .why-grid{
    display:grid;grid-template-columns:repeat(3,1fr);gap:1px;
    background:var(--line);border:1px solid var(--line);border-radius:var(--radius);overflow:hidden;
  }
  .why-card{background:var(--ink-soft);padding:34px 28px;}
  .why-card .num{font-family:'Space Grotesk',sans-serif;color:var(--muted);font-size:0.85rem;margin-bottom:18px;display:block;}
  .why-card h3{font-size:1.15rem;margin-bottom:10px;}
  .why-card p{color:var(--paper-dim);font-size:0.95rem;}

  /* ---------- COURSES (Experience gallery) ---------- */
  .course-block{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:56px;
    align-items:center;
    padding:64px 0;
    border-top:1px solid var(--line);
  }
  .course-block:first-of-type{border-top:none;}
  .course-block.reverse{grid-template-columns:1fr 1fr;}
  .course-block.reverse .course-art{order:2;}
  .course-block.reverse .course-info{order:1;}

  .course-art{
    background:var(--panel);
    border:1px solid var(--line);
    border-radius:18px;
    overflow:hidden;
    aspect-ratio:4/3;
    display:flex;align-items:center;justify-content:center;
    position:relative;
  }
  .course-art svg{width:100%;height:100%;}

  .course-info .tag{
    font-size:0.76rem;font-weight:600;text-transform:uppercase;letter-spacing:0.07em;
    color:var(--gold);margin-bottom:14px;display:block;
  }
  .course-info h3{font-size:1.65rem;margin-bottom:14px;line-height:1.25;}
  .course-info p{color:var(--paper-dim);font-size:1rem;margin-bottom:22px;max-width:440px;}
  .course-info .meta-row{
    display:flex;gap:24px;margin-bottom:24px;flex-wrap:wrap;
  }
  .course-info .meta-row span{
    font-size:0.85rem;color:var(--muted);
    display:flex;align-items:center;gap:7px;
  }
  .course-info .meta-row span::before{
    content:"";width:5px;height:5px;border-radius:50%;background:var(--emerald);
  }
  .course-info .skill-list{display:flex;flex-wrap:wrap;gap:9px;}
  .course-info .skill-list li{
    font-size:0.8rem;color:var(--paper-dim);
    background:rgba(255,255,255,0.04);
    border:1px solid var(--line);
    padding:6px 13px;border-radius:999px;
  }

  /* ---------- PROCESS ---------- */
  .process{background:var(--ink-soft);border-top:1px solid var(--line);border-bottom:1px solid var(--line);}
  .process-row{display:grid;grid-template-columns:repeat(4,1fr);gap:0;position:relative;}
  .process-step{padding:0 22px 0 0;position:relative;}
  .process-step:not(:last-child)::after{
    content:"";position:absolute;top:18px;right:0;width:22px;height:1px;background:var(--line);
  }
  .process-step .step-num{
    font-family:'Space Grotesk',sans-serif;font-size:0.85rem;color:var(--emerald);
    border:1px solid rgba(43,163,116,0.4);
    width:36px;height:36px;border-radius:50%;
    display:flex;align-items:center;justify-content:center;margin-bottom:18px;
  }
  .process-step h4{font-size:1.02rem;margin-bottom:8px;}
  .process-step p{font-size:0.88rem;color:var(--paper-dim);}

  /* ---------- CTA ---------- */
  .cta-band{
    background:linear-gradient(135deg, #14241D 0%, var(--panel) 65%);
    border:1px solid var(--line);
    border-radius:22px;
    padding:64px 50px;
    display:flex;align-items:center;justify-content:space-between;gap:40px;flex-wrap:wrap;
  }
  .cta-band h2{font-size:clamp(1.6rem,2.8vw,2.2rem);margin-bottom:10px;max-width:480px;}
  .cta-band p{color:var(--paper-dim);max-width:420px;}
  .cta-actions{display:flex;gap:14px;flex-wrap:wrap;}

  /* ---------- FOOTER ---------- */
  footer{border-top:1px solid var(--line);padding:54px 0 32px;}
  .footer-grid{display:grid;grid-template-columns:1.4fr 1fr 1fr 1fr;gap:40px;margin-bottom:44px;}
  .footer-grid h4{font-size:0.85rem;color:var(--muted);text-transform:uppercase;letter-spacing:0.06em;margin-bottom:16px;font-weight:600;}
  .footer-grid li{margin-bottom:10px;}
  .footer-grid a{color:var(--paper-dim);font-size:0.92rem;transition:color .2s ease;}
  .footer-grid a:hover{color:var(--paper);}
  .footer-bottom{
    display:flex;justify-content:space-between;align-items:center;
    padding-top:26px;border-top:1px solid var(--line);
    font-size:0.82rem;color:var(--muted);flex-wrap:wrap;gap:12px;
  }

  /* ---------- REVEAL ---------- */
  .reveal{opacity:0;transform:translateY(20px);transition:opacity .7s ease, transform .7s ease;}
  .reveal.in{opacity:1;transform:translateY(0);}

  /* ---------- PLANNER ---------- */
  .planner{background:var(--ink-soft);border-top:1px solid var(--line);border-bottom:1px solid var(--line);}
  .planner-shell{
    display:grid;
    grid-template-columns:380px 1fr;
    gap:28px;
    align-items:start;
  }
  .sync-pill{
    display:inline-flex;align-items:center;gap:7px;
    font-size:0.78rem;color:var(--muted);
    background:rgba(255,255,255,0.03);
    border:1px solid var(--line);
    padding:6px 12px;border-radius:999px;
    margin-bottom:18px;
  }
  .sync-pill .dot{width:7px;height:7px;border-radius:50%;background:var(--muted);}
  .sync-pill.ok .dot{background:var(--emerald);box-shadow:0 0 0 3px rgba(43,163,116,0.18);}
  .sync-pill.off .dot{background:#C9622C;}

  /* Calendar card */
  .cal-card{
    background:var(--panel);
    border:1px solid var(--line);
    border-radius:16px;
    padding:22px;
  }
  .cal-head{
    display:flex;align-items:center;justify-content:space-between;
    margin-bottom:18px;
  }
  .cal-head h3{font-size:1.1rem;}
  .cal-nav{display:flex;gap:6px;}
  .cal-nav button{
    width:32px;height:32px;border-radius:8px;
    background:rgba(255,255,255,0.04);
    border:1px solid var(--line);
    color:var(--paper);
    display:flex;align-items:center;justify-content:center;
    transition:background .2s ease;
    font-size:0.9rem;
  }
  .cal-nav button:hover{background:rgba(255,255,255,0.08);}
  .cal-weekdays{
    display:grid;grid-template-columns:repeat(7,1fr);
    margin-bottom:6px;
  }
  .cal-weekdays span{
    text-align:center;font-size:0.7rem;color:var(--muted);
    text-transform:uppercase;letter-spacing:0.04em;
    padding-bottom:8px;
  }
  .cal-grid{
    display:grid;grid-template-columns:repeat(7,1fr);
    gap:4px;
  }
  .cal-day{
    aspect-ratio:1;
    border-radius:9px;
    display:flex;flex-direction:column;align-items:center;justify-content:center;
    gap:3px;
    font-size:0.84rem;
    color:var(--paper-dim);
    background:rgba(255,255,255,0.02);
    border:1px solid transparent;
    transition:background .15s ease, border-color .15s ease;
    position:relative;
  }
  .cal-day.pad{visibility:hidden;}
  .cal-day:not(.pad):hover{background:rgba(255,255,255,0.06);border-color:var(--line);}
  .cal-day.today{border-color:var(--gold);color:var(--paper);font-weight:600;}
  .cal-day.selected{background:var(--emerald-deep);color:#fff;}
  .cal-day .task-dot{
    width:4px;height:4px;border-radius:50%;background:var(--gold);
  }
  .cal-day.selected .task-dot{background:#fff;}

  /* Board */
  .board-card{
    background:var(--panel);
    border:1px solid var(--line);
    border-radius:16px;
    padding:26px;
    min-height:480px;
  }
  .board-head{
    display:flex;align-items:baseline;justify-content:space-between;
    margin-bottom:22px;flex-wrap:wrap;gap:10px;
  }
  .board-head h3{font-size:1.35rem;}
  .board-head .board-sub{font-size:0.85rem;color:var(--muted);}

  .add-task-row{
    display:flex;gap:10px;margin-bottom:22px;
  }
  .add-task-row input{
    flex:1;
    background:var(--ink-soft);
    border:1px solid var(--line);
    border-radius:9px;
    padding:11px 14px;
    color:var(--paper);
    font-family:'Inter',sans-serif;
    font-size:0.92rem;
  }
  .add-task-row input::placeholder{color:var(--muted);}
  .add-task-row input:focus{outline:none;border-color:var(--emerald);}
  .add-task-row button{
    background:var(--emerald-deep);color:#fff;
    border-radius:9px;padding:0 20px;font-weight:600;font-size:0.88rem;
    transition:background .2s ease;
  }
  .add-task-row button:hover{background:var(--emerald);}

  .board-columns{
    display:grid;grid-template-columns:repeat(3,1fr);gap:16px;
    margin-bottom:24px;
  }
  .board-col{
    background:var(--ink-soft);
    border:1px solid var(--line);
    border-radius:12px;
    padding:14px;
    min-height:160px;
    transition:background .2s ease, border-color .2s ease;
  }
  .board-col.drag-over{background:rgba(43,163,116,0.08);border-color:var(--emerald);}
  .board-col-head{
    display:flex;align-items:center;justify-content:space-between;
    margin-bottom:12px;padding:0 2px;
  }
  .board-col-head span.label{
    font-size:0.78rem;font-weight:600;text-transform:uppercase;letter-spacing:0.05em;
    color:var(--muted);
  }
  .board-col-head span.count{
    font-size:0.74rem;color:var(--muted);
    background:rgba(255,255,255,0.05);
    padding:1px 8px;border-radius:999px;
  }
  .board-col[data-status="todo"] .board-col-head span.label{color:var(--paper-dim);}
  .board-col[data-status="doing"] .board-col-head span.label{color:var(--gold);}
  .board-col[data-status="done"] .board-col-head span.label{color:var(--emerald);}

  .task-card{
    background:var(--panel);
    border:1px solid var(--line);
    border-radius:9px;
    padding:11px 12px;
    margin-bottom:9px;
    font-size:0.86rem;
    color:var(--paper);
    cursor:grab;
    display:flex;align-items:flex-start;gap:8px;
    transition:border-color .15s ease, transform .15s ease;
  }
  .task-card:active{cursor:grabbing;}
  .task-card.dragging{opacity:0.4;}
  .task-card:hover{border-color:rgba(255,255,255,0.2);}
  .task-card .task-text{
    flex:1;
    word-break:break-word;
    line-height:1.4;
    background:none;border:none;color:inherit;
    font-family:inherit;font-size:inherit;
    resize:none;width:100%;
  }
  .task-card .task-text:focus{outline:none;}
  .task-card .task-del{
    color:var(--muted);font-size:1rem;line-height:1;
    flex-shrink:0;padding:2px;
    transition:color .15s ease;
  }
  .task-card .task-del:hover{color:#C9622C;}
  .board-empty{
    font-size:0.8rem;color:var(--muted);
    text-align:center;padding:18px 0;
  }

  .notes-area label{
    display:block;font-size:0.78rem;font-weight:600;text-transform:uppercase;
    letter-spacing:0.05em;color:var(--muted);margin-bottom:10px;
  }
  .notes-area textarea{
    width:100%;min-height:110px;
    background:var(--ink-soft);
    border:1px solid var(--line);
    border-radius:10px;
    padding:14px;
    color:var(--paper);
    font-family:'Inter',sans-serif;
    font-size:0.9rem;
    line-height:1.6;
    resize:vertical;
  }
  .notes-area textarea::placeholder{color:var(--muted);}
  .notes-area textarea:focus{outline:none;border-color:var(--emerald);}
  .save-hint{
    font-size:0.76rem;color:var(--muted);margin-top:8px;
    display:flex;align-items:center;gap:6px;
  }

  @media (max-width:920px){
    .planner-shell{grid-template-columns:1fr;}
    .board-columns{grid-template-columns:1fr;}
  }

  /* ---------- RESPONSIVE ---------- */
  @media (max-width:920px){
    .hero-grid{grid-template-columns:1fr;}
    .hero-scene{order:-1;min-height:320px;}
    .why-grid{grid-template-columns:1fr;}
    .course-block, .course-block.reverse{grid-template-columns:1fr;gap:30px;}
    .course-block.reverse .course-art, .course-block.reverse .course-info{order:initial;}
    .process-row{grid-template-columns:1fr 1fr;row-gap:32px;}
    .process-step:nth-child(2)::after{display:none;}
    .footer-grid{grid-template-columns:1fr 1fr;row-gap:30px;}
  }
  @media (max-width:680px){
    .nav-links{display:none;}
    .nav-toggle{display:block;}
    .hero{padding:56px 0 56px;}
    .hero-stats{flex-direction:column;gap:16px;}
    .process-row{grid-template-columns:1fr;}
    .process-step::after{display:none;}
    .cta-band{padding:42px 26px;flex-direction:column;text-align:left;}
    .footer-grid{grid-template-columns:1fr;}
    section{padding:56px 0;}
    .course-block{padding:46px 0;}
    .add-task-row{flex-direction:column;}
  }
</style>
</head>
<body>

<div class="progress-bar" id="progressBar"></div>

<header>
  <nav>
    <a href="#top" class="logo"><span class="mark">X</span>Learnity X</a>
    <div class="nav-links">
      <a href="#courses">Courses</a>
      <a href="#why">Why Learnity X</a>
      <a href="#planner">Planner</a>
      <a href="#process">How it works</a>
      <a href="#contact" class="nav-cta">Get started</a>
    </div>
    <button class="nav-toggle" id="navToggle" aria-label="Menu">☰</button>
  </nav>
</header>

<main id="top">

  <!-- HERO -->
  <section class="hero">
    <div class="wrap hero-grid">
      <div>
        <span class="eyebrow">● AI skills for the modern office</span>
        <h1>Teach your team to work <em>with</em> AI, not around it.</h1>
        <p class="lead">Learnity X runs hands-on courses that turn everyday office work — documents, content, design, automation — into AI-assisted work. Built for people who want results, not theory.</p>
        <div class="hero-actions">
          <a href="#courses" class="btn btn-primary">Browse courses →</a>
          <a href="#why" class="btn btn-ghost">Why Learnity X</a>
        </div>
        <div class="hero-stats">
          <div><b>5</b><span>Core courses</span></div>
          <div><b>30+</b><span>Practical tools covered</span></div>
          <div><b>1:1</b><span>Live mentoring sessions</span></div>
        </div>
      </div>

      <div class="hero-scene">
        <svg viewBox="0 0 480 420" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <defs>
            <linearGradient id="gradHero" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#2BA374"/>
              <stop offset="100%" stop-color="#C9A24B"/>
            </linearGradient>
          </defs>
          <!-- grid backdrop -->
          <g stroke="rgba(250,248,244,0.06)" stroke-width="1">
            <line x1="0" y1="105" x2="480" y2="105"/>
            <line x1="0" y1="210" x2="480" y2="210"/>
            <line x1="0" y1="315" x2="480" y2="315"/>
            <line x1="120" y1="0" x2="120" y2="420"/>
            <line x1="240" y1="0" x2="240" y2="420"/>
            <line x1="360" y1="0" x2="360" y2="420"/>
          </g>
          <!-- central document card -->
          <g id="docCard">
            <rect x="150" y="120" width="180" height="220" rx="12" fill="#222A35" stroke="rgba(250,248,244,0.12)"/>
            <rect x="172" y="148" width="100" height="10" rx="5" fill="rgba(250,248,244,0.25)"/>
            <rect x="172" y="170" width="136" height="6" rx="3" fill="rgba(250,248,244,0.12)"/>
            <rect x="172" y="184" width="136" height="6" rx="3" fill="rgba(250,248,244,0.12)"/>
            <rect x="172" y="198" width="90" height="6" rx="3" fill="rgba(250,248,244,0.12)"/>
            <rect x="172" y="222" width="136" height="56" rx="8" fill="rgba(43,163,116,0.14)" stroke="rgba(43,163,116,0.4)"/>
            <circle cx="190" cy="250" r="11" fill="#2BA374"/>
            <path d="M185 250 l4 4 l8 -8" stroke="#0E1116" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
            <rect x="210" y="245" width="80" height="6" rx="3" fill="rgba(250,248,244,0.3)"/>
            <rect x="210" y="257" width="60" height="6" rx="3" fill="rgba(250,248,244,0.15)"/>
            <rect x="172" y="296" width="60" height="20" rx="6" fill="#C9A24B"/>
          </g>
          <!-- orbiting nodes representing connected tools -->
          <g id="orbitGroup">
            <circle cx="90" cy="90" r="26" fill="#1A2029" stroke="rgba(250,248,244,0.14)"/>
            <text x="90" y="97" text-anchor="middle" font-size="20">📊</text>
            <circle cx="400" cy="80" r="26" fill="#1A2029" stroke="rgba(250,248,244,0.14)"/>
            <text x="400" y="87" text-anchor="middle" font-size="20">✉️</text>
            <circle cx="80" cy="330" r="26" fill="#1A2029" stroke="rgba(250,248,244,0.14)"/>
            <text x="80" y="337" text-anchor="middle" font-size="20">🎨</text>
            <circle cx="410" cy="340" r="26" fill="#1A2029" stroke="rgba(250,248,244,0.14)"/>
            <text x="410" y="347" text-anchor="middle" font-size="20">⚙️</text>
          </g>
          <!-- connector lines with gradient, animated dash -->
          <g stroke="url(#gradHero)" stroke-width="1.5" fill="none" opacity="0.55">
            <path d="M114 100 L160 140" stroke-dasharray="4 4">
              <animate attributeName="stroke-dashoffset" from="0" to="-16" dur="2s" repeatCount="indefinite"/>
            </path>
            <path d="M376 92 L320 140" stroke-dasharray="4 4">
              <animate attributeName="stroke-dashoffset" from="0" to="-16" dur="2.4s" repeatCount="indefinite"/>
            </path>
            <path d="M104 322 L160 290" stroke-dasharray="4 4">
              <animate attributeName="stroke-dashoffset" from="0" to="-16" dur="2.1s" repeatCount="indefinite"/>
            </path>
            <path d="M386 332 L320 290" stroke-dasharray="4 4">
              <animate attributeName="stroke-dashoffset" from="0" to="-16" dur="1.9s" repeatCount="indefinite"/>
            </path>
          </g>
        </svg>
      </div>
    </div>
  </section>

  <!-- WHY -->
  <section class="why" id="why">
    <div class="wrap">
      <div class="section-head reveal">
        <span class="eyebrow">Why Learnity X</span>
        <h2>Training built around real office work</h2>
        <p>Not generic "AI 101." Every course is built around the tools and tasks people actually deal with every day.</p>
      </div>
      <div class="why-grid">
        <div class="why-card reveal">
          <span class="num">01</span>
          <h3>Practical, not theoretical</h3>
          <p>Every session ends with something usable — a document, a workflow, a template you take back to your job the same day.</p>
        </div>
        <div class="why-card reveal">
          <span class="num">02</span>
          <h3>Built around your tools</h3>
          <p>Microsoft Office, Google Workspace, and the automation platforms that connect them — taught the way people really use them.</p>
        </div>
        <div class="why-card reveal">
          <span class="num">03</span>
          <h3>For individuals and teams</h3>
          <p>Join solo to grow your own skills, or bring your office so everyone connects work the same intelligent way.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- COURSES -->
  <section id="courses">
    <div class="wrap">
      <div class="section-head reveal">
        <span class="eyebrow">Courses</span>
        <h2>Five ways to scale up with AI</h2>
        <p>Each course stands on its own. Take one, or work through all five to cover the full modern office toolkit.</p>
      </div>

      <!-- Course 1: AI-Powered Office -->
      <div class="course-block reveal">
        <div class="course-art">
          <svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <rect width="400" height="300" fill="#1A2029"/>
            <rect x="40" y="50" width="150" height="110" rx="8" fill="#222A35" stroke="rgba(250,248,244,0.1)"/>
            <rect x="56" y="66" width="60" height="8" rx="4" fill="#2BA374"/>
            <rect x="56" y="86" width="118" height="5" rx="2.5" fill="rgba(250,248,244,0.18)"/>
            <rect x="56" y="98" width="118" height="5" rx="2.5" fill="rgba(250,248,244,0.18)"/>
            <rect x="56" y="110" width="80" height="5" rx="2.5" fill="rgba(250,248,244,0.18)"/>
            <rect x="56" y="130" width="118" height="22" rx="5" fill="rgba(43,163,116,0.16)" stroke="rgba(43,163,116,0.4)"/>
            <rect x="210" y="90" width="150" height="130" rx="8" fill="#222A35" stroke="rgba(250,248,244,0.1)"/>
            <g transform="translate(226,106)">
              <rect x="0" y="60" width="14" height="36" fill="#C9A24B"/>
              <rect x="20" y="40" width="14" height="56" fill="#2BA374"/>
              <rect x="40" y="20" width="14" height="76" fill="#C9A24B"/>
              <rect x="60" y="50" width="14" height="46" fill="#2BA374"/>
              <rect x="80" y="10" width="14" height="86" fill="#C9A24B"/>
              <rect x="100" y="34" width="14" height="62" fill="#2BA374"/>
            </g>
            <path d="M190 105 L210 130" stroke="#C9A24B" stroke-width="2" stroke-dasharray="3 4"/>
            <circle cx="190" cy="105" r="5" fill="#C9A24B"/>
            <circle cx="210" cy="130" r="5" fill="#C9A24B"/>
          </svg>
        </div>
        <div class="course-info">
          <span class="tag">Foundations · 6 sessions</span>
          <h3>AI-Powered Office: Microsoft &amp; Google, Connected</h3>
          <p>Use AI inside Word, Excel, Outlook, Docs, and Sheets — then connect them with automation so updates in one tool flow into the rest, without copy-paste.</p>
          <div class="meta-row">
            <span>Beginner friendly</span>
            <span>Live + self-paced</span>
          </div>
          <ul class="skill-list">
            <li>Word &amp; Docs AI drafting</li>
            <li>Excel &amp; Sheets formulas</li>
            <li>Outlook &amp; Gmail triage</li>
            <li>Cross-app templates</li>
          </ul>
        </div>
      </div>

      <!-- Course 2: Connecting the Office -->
      <div class="course-block reverse reveal">
        <div class="course-art">
          <svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <rect width="400" height="300" fill="#1A2029"/>
            <circle cx="200" cy="150" r="34" fill="rgba(43,163,116,0.16)" stroke="#2BA374" stroke-width="1.5"/>
            <text x="200" y="157" text-anchor="middle" font-size="22">⚙️</text>
            <g stroke="#C9A24B" stroke-width="1.5" stroke-dasharray="3 5" opacity="0.7">
              <line x1="200" y1="116" x2="200" y2="60"/>
              <line x1="234" y1="150" x2="320" y2="150"/>
              <line x1="200" y1="184" x2="200" y2="240"/>
              <line x1="166" y1="150" x2="80" y2="150"/>
            </g>
            <circle cx="200" cy="44" r="22" fill="#222A35" stroke="rgba(250,248,244,0.12)"/>
            <text x="200" y="51" text-anchor="middle" font-size="16">📅</text>
            <circle cx="336" cy="150" r="22" fill="#222A35" stroke="rgba(250,248,244,0.12)"/>
            <text x="336" y="157" text-anchor="middle" font-size="16">💬</text>
            <circle cx="200" cy="256" r="22" fill="#222A35" stroke="rgba(250,248,244,0.12)"/>
            <text x="200" y="263" text-anchor="middle" font-size="16">📁</text>
            <circle cx="64" cy="150" r="22" fill="#222A35" stroke="rgba(250,248,244,0.12)"/>
            <text x="64" y="157" text-anchor="middle" font-size="16">📈</text>
          </svg>
        </div>
        <div class="course-info">
          <span class="tag">Automation · 4 sessions</span>
          <h3>Connecting the Office</h3>
          <p>Link your everyday apps so online and offline work sync automatically — fewer manual handoffs between you and your team.</p>
          <div class="meta-row">
            <span>Intermediate</span>
            <span>Hands-on labs</span>
          </div>
          <ul class="skill-list">
            <li>Workflow automation</li>
            <li>Calendar &amp; task sync</li>
            <li>Shared files &amp; approvals</li>
            <li>Team notifications</li>
          </ul>
        </div>
      </div>

      <!-- Course 3: Reels & Short-Form Video -->
      <div class="course-block reveal">
        <div class="course-art">
          <svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <rect width="400" height="300" fill="#1A2029"/>
            <rect x="155" y="40" width="90" height="160" rx="14" fill="#222A35" stroke="rgba(250,248,244,0.14)"/>
            <rect x="167" y="56" width="66" height="100" rx="6" fill="rgba(43,163,116,0.18)"/>
            <polygon points="190,90 190,122 216,106" fill="#2BA374"/>
            <rect x="178" y="166" width="44" height="6" rx="3" fill="rgba(250,248,244,0.25)"/>
            <rect x="60" y="120" width="60" height="60" rx="10" fill="#222A35" stroke="rgba(250,248,244,0.1)" transform="rotate(-8 90 150)"/>
            <rect x="280" y="110" width="60" height="60" rx="10" fill="#222A35" stroke="rgba(250,248,244,0.1)" transform="rotate(8 310 140)"/>
            <text x="90" y="156" text-anchor="middle" font-size="20" transform="rotate(-8 90 150)">✏️</text>
            <text x="310" y="146" text-anchor="middle" font-size="20" transform="rotate(8 310 140)">🎤</text>
            <g fill="#C9A24B">
              <circle cx="200" cy="226" r="3"/>
              <circle cx="212" cy="226" r="3"/>
              <circle cx="224" cy="226" r="3"/>
            </g>
          </svg>
        </div>
        <div class="course-info">
          <span class="tag">Content · 5 sessions</span>
          <h3>Reels &amp; Short-Form Video with AI</h3>
          <p>Plan, script, and produce reels and short video using AI tools — from idea to a finished clip ready to post.</p>
          <div class="meta-row">
            <span>Beginner friendly</span>
            <span>Camera optional</span>
          </div>
          <ul class="skill-list">
            <li>AI script writing</li>
            <li>Auto captions &amp; editing</li>
            <li>AI voiceover</li>
            <li>Posting &amp; scheduling</li>
          </ul>
        </div>
      </div>

      <!-- Course 4: AI Copywriting -->
      <div class="course-block reverse reveal">
        <div class="course-art">
          <svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <rect width="400" height="300" fill="#1A2029"/>
            <rect x="110" y="60" width="180" height="180" rx="10" fill="#222A35" stroke="rgba(250,248,244,0.12)"/>
            <rect x="130" y="84" width="90" height="8" rx="4" fill="#2BA374"/>
            <rect x="130" y="106" width="140" height="5" rx="2.5" fill="rgba(250,248,244,0.16)"/>
            <rect x="130" y="118" width="140" height="5" rx="2.5" fill="rgba(250,248,244,0.16)"/>
            <rect x="130" y="130" width="100" height="5" rx="2.5" fill="rgba(250,248,244,0.16)"/>
            <rect x="130" y="150" width="140" height="5" rx="2.5" fill="rgba(250,248,244,0.1)"/>
            <rect x="130" y="162" width="120" height="5" rx="2.5" fill="rgba(250,248,244,0.1)"/>
            <path d="M210 200 l60 -60 l14 14 l-60 60 l-18 4 z" fill="#C9A24B"/>
            <path d="M270 140 l14 14" stroke="#1A2029" stroke-width="2"/>
          </svg>
        </div>
        <div class="course-info">
          <span class="tag">Writing · 4 sessions</span>
          <h3>AI Copywriting for Work</h3>
          <p>Write emails, proposals, posts, and ad copy faster with AI — while keeping a tone that still sounds like you.</p>
          <div class="meta-row">
            <span>Beginner friendly</span>
            <span>Templates included</span>
          </div>
          <ul class="skill-list">
            <li>Email &amp; proposal writing</li>
            <li>Brand voice prompts</li>
            <li>Social &amp; ad copy</li>
            <li>Editing with AI</li>
          </ul>
        </div>
      </div>

      <!-- Course 5: Graphic Design & CV -->
      <div class="course-block reveal">
        <div class="course-art">
          <svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <rect width="400" height="300" fill="#1A2029"/>
            <rect x="70" y="50" width="130" height="170" rx="10" fill="#222A35" stroke="rgba(250,248,244,0.12)"/>
            <circle cx="135" cy="90" r="18" fill="rgba(43,163,116,0.25)" stroke="#2BA374"/>
            <rect x="92" y="120" width="86" height="6" rx="3" fill="rgba(250,248,244,0.2)"/>
            <rect x="92" y="134" width="60" height="6" rx="3" fill="rgba(250,248,244,0.14)"/>
            <rect x="92" y="156" width="86" height="4" rx="2" fill="rgba(250,248,244,0.1)"/>
            <rect x="92" y="166" width="86" height="4" rx="2" fill="rgba(250,248,244,0.1)"/>
            <rect x="92" y="176" width="60" height="4" rx="2" fill="rgba(250,248,244,0.1)"/>
            <rect x="220" y="70" width="110" height="110" rx="10" fill="#222A35" stroke="rgba(250,248,244,0.12)" transform="rotate(6 275 125)"/>
            <circle cx="252" cy="100" r="14" fill="#C9A24B" transform="rotate(6 275 125)"/>
            <rect x="232" y="130" width="80" height="8" rx="4" fill="rgba(201,162,75,0.3)" transform="rotate(6 275 125)"/>
            <rect x="232" y="146" width="60" height="6" rx="3" fill="rgba(250,248,244,0.16)" transform="rotate(6 275 125)"/>
          </svg>
        </div>
        <div class="course-info">
          <span class="tag">Design · 5 sessions</span>
          <h3>AI Graphic Design &amp; CV Building</h3>
          <p>Create graphics, social posts, and presentations with AI design tools, plus build a standout CV using Canva and AI-assisted templates.</p>
          <div class="meta-row">
            <span>Beginner friendly</span>
            <span>Portfolio-ready output</span>
          </div>
          <ul class="skill-list">
            <li>Canva + AI design</li>
            <li>CV &amp; portfolio templates</li>
            <li>Brand kits</li>
            <li>Presentation design</li>
          </ul>
        </div>
      </div>

    </div>
  </section>

  <!-- PLANNER -->
  <section class="planner" id="planner">
    <div class="wrap">
      <div class="section-head reveal">
        <span class="eyebrow">Your planner</span>
        <h2>Plan your week, one day at a time</h2>
        <p>Pick a date, add tasks, drag them across To do, Doing, and Done, and jot notes. Everything saves automatically and follows you between your phone and laptop.</p>
        <span class="sync-pill" id="syncPill"><span class="dot"></span><span id="syncLabel">Connecting…</span></span>
      </div>

      <div class="planner-shell reveal">
        <!-- Calendar -->
        <div class="cal-card">
          <div class="cal-head">
            <h3 id="calMonthLabel">June 2026</h3>
            <div class="cal-nav">
              <button id="calPrev" aria-label="Previous month">‹</button>
              <button id="calNext" aria-label="Next month">›</button>
            </div>
          </div>
          <div class="cal-weekdays">
            <span>Su</span><span>Mo</span><span>Tu</span><span>We</span><span>Th</span><span>Fr</span><span>Sa</span>
          </div>
          <div class="cal-grid" id="calGrid"></div>
        </div>

        <!-- Board -->
        <div class="board-card">
          <div class="board-head">
            <div>
              <h3 id="boardDateLabel">Today</h3>
              <span class="board-sub" id="boardDateSub">Tap a date on the calendar to plan that day</span>
            </div>
          </div>

          <div class="add-task-row">
            <input type="text" id="newTaskInput" placeholder="Add a task for this day…" maxlength="120">
            <button id="addTaskBtn">Add task</button>
          </div>

          <div class="board-columns">
            <div class="board-col" data-status="todo">
              <div class="board-col-head"><span class="label">To do</span><span class="count" id="countTodo">0</span></div>
              <div class="col-body" id="colTodo"></div>
            </div>
            <div class="board-col" data-status="doing">
              <div class="board-col-head"><span class="label">Doing</span><span class="count" id="countDoing">0</span></div>
              <div class="col-body" id="colDoing"></div>
            </div>
            <div class="board-col" data-status="done">
              <div class="board-col-head"><span class="label">Done</span><span class="count" id="countDone">0</span></div>
              <div class="col-body" id="colDone"></div>
            </div>
          </div>

          <div class="notes-area">
            <label for="dayNotes">Notes for this day</label>
            <textarea id="dayNotes" placeholder="Write anything you want to remember about this day…"></textarea>
            <div class="save-hint" id="saveHint"><span>●</span><span>Saved</span></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- PROCESS -->
  <section class="process" id="process">
    <div class="wrap">
      <div class="section-head reveal">
        <span class="eyebrow">How it works</span>
        <h2>From sign-up to a smarter workflow</h2>
        <p>A simple path, whether you're joining alone or bringing your whole office.</p>
      </div>
      <div class="process-row">
        <div class="process-step reveal">
          <span class="step-num">1</span>
          <h4>Pick a course</h4>
          <p>Choose the skill your work needs most right now.</p>
        </div>
        <div class="process-step reveal">
          <span class="step-num">2</span>
          <h4>Join live sessions</h4>
          <p>Small groups, hands-on, with real office examples.</p>
        </div>
        <div class="process-step reveal">
          <span class="step-num">3</span>
          <h4>Build as you learn</h4>
          <p>Leave each session with a working template or workflow.</p>
        </div>
        <div class="process-step reveal">
          <span class="step-num">4</span>
          <h4>Apply it at work</h4>
          <p>Bring it back to your team and put it to use immediately.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA -->
  <section id="contact">
    <div class="wrap">
      <div class="cta-band reveal">
        <div>
          <h2>Ready to make your office a little more intelligent?</h2>
          <p>Spots are limited per session to keep training hands-on. Reach out and we'll match you to the right course.</p>
        </div>
        <div class="cta-actions">
          <a href="mailto:hello@learnityx.com" class="btn btn-primary">Talk to us →</a>
          <a href="#courses" class="btn btn-ghost">See all courses</a>
        </div>
      </div>
    </div>
  </section>

</main>

<footer>
  <div class="wrap">
    <div class="footer-grid">
      <div>
        <a href="#top" class="logo"><span class="mark">X</span>Learnity X</a>
        <p style="margin-top:14px;color:var(--muted);font-size:0.9rem;max-width:280px;">Practical AI training for people and teams who want to work smarter, not harder.</p>
      </div>
      <div>
        <h4>Courses</h4>
        <ul>
          <li><a href="#courses">AI-Powered Office</a></li>
          <li><a href="#courses">Connecting the Office</a></li>
          <li><a href="#courses">Reels &amp; Short-Form Video</a></li>
          <li><a href="#courses">AI Copywriting</a></li>
          <li><a href="#courses">Graphic Design &amp; CV</a></li>
        </ul>
      </div>
      <div>
        <h4>Company</h4>
        <ul>
          <li><a href="#why">Why Learnity X</a></li>
          <li><a href="#process">How it works</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </div>
      <div>
        <h4>Get in touch</h4>
        <ul>
          <li><a href="mailto:hello@learnityx.com">hello@learnityx.com</a></li>
          <li><a href="#contact">Book a session</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 Learnity X. All rights reserved.</span>
      <span>Made for people who'd rather build than browse.</span>
    </div>
  </div>
</footer>

<script>
  // Scroll progress bar
  const progressBar = document.getElementById('progressBar');
  window.addEventListener('scroll', () => {
    const h = document.documentElement;
    const scrolled = (h.scrollTop) / (h.scrollHeight - h.clientHeight) * 100;
    progressBar.style.width = scrolled + '%';
  });

  // Mobile nav toggle
  const navToggle = document.getElementById('navToggle');
  const navLinks = document.querySelector('.nav-links');
  navToggle.addEventListener('click', () => {
    const isOpen = navLinks.style.display === 'flex';
    navLinks.style.display = isOpen ? 'none' : 'flex';
    if (!isOpen) {
      navLinks.style.cssText = 'display:flex;position:absolute;top:64px;left:0;right:0;flex-direction:column;background:#151A21;padding:20px 28px;gap:18px;border-bottom:1px solid rgba(250,248,244,0.09);';
    }
  });
  navLinks.querySelectorAll('a').forEach(link => {
    link.addEventListener('click', () => {
      if (window.innerWidth <= 680) navLinks.style.display = 'none';
    });
  });

  // Reveal-on-scroll
  const revealTargets = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('in');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });
  revealTargets.forEach(el => observer.observe(el));

  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    revealTargets.forEach(el => el.classList.add('in'));
  }
</script>

<!-- ============================================================
     PLANNER — Firebase setup required
     ============================================================
     1. Go to https://console.firebase.google.com → Add project (free).
     2. Inside the project: Build > Firestore Database > Create database
        → start in TEST MODE (or add the security rules shown in the
        chat reply alongside this file).
     3. Project settings (gear icon) > General > scroll to "Your apps"
        > click the </> (Web) icon > register an app (no hosting needed).
     4. Copy the firebaseConfig object it gives you and paste its
        values into FIREBASE_CONFIG below, replacing the placeholders.
     5. Save, upload to GitHub, open the page — the planner will sync
        across every device automatically.
     Until you fill this in, the planner still works, but it saves
     to this browser only (shown by the orange "Offline" pill).
============================================================ -->
<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
  import {
    getFirestore, doc, getDoc, setDoc, onSnapshot
  } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";

  // ---- 1. PASTE YOUR FIREBASE CONFIG HERE ----
  const FIREBASE_CONFIG = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID"
  };

  const isConfigured = FIREBASE_CONFIG.apiKey && !FIREBASE_CONFIG.apiKey.startsWith("YOUR_");

  let db = null;
  if (isConfigured) {
    try {
      const app = initializeApp(FIREBASE_CONFIG);
      db = getFirestore(app);
    } catch (e) {
      console.error("Firebase init failed:", e);
    }
  }

  // ---- State ----
  const todayDate = new Date();
  let viewYear = todayDate.getFullYear();
  let viewMonth = todayDate.getMonth(); // 0-indexed
  let selectedKey = dateKey(todayDate);
  let currentDayData = { tasks: [], notes: "" };
  let unsubscribe = null;
  let saveTimer = null;
  let dragTaskId = null;

  // Local cache of which day-keys have tasks, for calendar dots.
  // (Populated lazily as days are viewed; for unconfigured/offline mode
  // we scan localStorage directly.)
  const dotCache = new Set();

  function dateKey(d) {
    const y = d.getFullYear();
    const m = String(d.getMonth() + 1).padStart(2, '0');
    const day = String(d.getDate()).padStart(2, '0');
    return `${y}-${m}-${day}`;
  }

  function localStorageKey(key) {
    return `learnityx-planner-${key}`;
  }

  function uid() {
    return Math.random().toString(36).slice(2, 10);
  }

  // ---- Sync status pill ----
  const syncPill = document.getElementById('syncPill');
  const syncLabel = document.getElementById('syncLabel');
  function setSyncStatus(status) {
    syncPill.classList.remove('ok', 'off');
    if (status === 'ok') {
      syncPill.classList.add('ok');
      syncLabel.textContent = 'Synced across your devices';
    } else if (status === 'off') {
      syncPill.classList.add('off');
      syncLabel.textContent = 'Offline mode — saving to this device only';
    } else {
      syncLabel.textContent = 'Connecting…';
    }
  }
  setSyncStatus(isConfigured ? 'connecting' : 'off');

  // ---- Calendar rendering ----
  const calMonthLabel = document.getElementById('calMonthLabel');
  const calGrid = document.getElementById('calGrid');
  const monthNames = ["January","February","March","April","May","June","July","August","September","October","November","December"];

  function renderCalendar() {
    calMonthLabel.textContent = `${monthNames[viewMonth]} ${viewYear}`;
    calGrid.innerHTML = '';

    const firstOfMonth = new Date(viewYear, viewMonth, 1);
    const startPad = firstOfMonth.getDay(); // 0 = Sunday
    const daysInMonth = new Date(viewYear, viewMonth + 1, 0).getDate();

    for (let i = 0; i < startPad; i++) {
      const pad = document.createElement('div');
      pad.className = 'cal-day pad';
      calGrid.appendChild(pad);
    }

    for (let d = 1; d <= daysInMonth; d++) {
      const cellDate = new Date(viewYear, viewMonth, d);
      const key = dateKey(cellDate);
      const cell = document.createElement('button');
      cell.type = 'button';
      cell.className = 'cal-day';
      if (key === dateKey(todayDate)) cell.classList.add('today');
      if (key === selectedKey) cell.classList.add('selected');

      const num = document.createElement('span');
      num.textContent = d;
      cell.appendChild(num);

      if (dotCache.has(key)) {
        const dot = document.createElement('span');
        dot.className = 'task-dot';
        cell.appendChild(dot);
      }

      cell.addEventListener('click', () => selectDay(key, cellDate));
      calGrid.appendChild(cell);
    }
  }

  document.getElementById('calPrev').addEventListener('click', () => {
    viewMonth--;
    if (viewMonth < 0) { viewMonth = 11; viewYear--; }
    renderCalendar();
  });
  document.getElementById('calNext').addEventListener('click', () => {
    viewMonth++;
    if (viewMonth > 11) { viewMonth = 0; viewYear++; }
    renderCalendar();
  });

  // ---- Board rendering ----
  const boardDateLabel = document.getElementById('boardDateLabel');
  const boardDateSub = document.getElementById('boardDateSub');
  const colTodo = document.getElementById('colTodo');
  const colDoing = document.getElementById('colDoing');
  const colDone = document.getElementById('colDone');
  const countTodo = document.getElementById('countTodo');
  const countDoing = document.getElementById('countDoing');
  const countDone = document.getElementById('countDone');
  const dayNotes = document.getElementById('dayNotes');
  const saveHint = document.getElementById('saveHint');
  const newTaskInput = document.getElementById('newTaskInput');

  const fullDateFormatter = (key) => {
    const [y,m,d] = key.split('-').map(Number);
    const dt = new Date(y, m-1, d);
    return dt.toLocaleDateString(undefined, { weekday:'long', month:'long', day:'numeric', year:'numeric' });
  };

  function renderBoard() {
    boardDateLabel.textContent = fullDateFormatter(selectedKey);
    boardDateSub.textContent = selectedKey === dateKey(todayDate) ? "Today" : "Selected day";

    [colTodo, colDoing, colDone].forEach(c => c.innerHTML = '');
    const groups = { todo: [], doing: [], done: [] };
    (currentDayData.tasks || []).forEach(t => {
      if (!groups[t.status]) groups[t.status] = [];
      groups[t.status].push(t);
    });

    countTodo.textContent = groups.todo.length;
    countDoing.textContent = groups.doing.length;
    countDone.textContent = groups.done.length;

    renderColumn(colTodo, groups.todo);
    renderColumn(colDoing, groups.doing);
    renderColumn(colDone, groups.done);

    dayNotes.value = currentDayData.notes || '';
  }

  function renderColumn(container, tasks) {
    if (tasks.length === 0) {
      const empty = document.createElement('div');
      empty.className = 'board-empty';
      empty.textContent = 'No tasks';
      container.appendChild(empty);
      return;
    }
    tasks.forEach(task => container.appendChild(buildTaskCard(task)));
  }

  function buildTaskCard(task) {
    const card = document.createElement('div');
    card.className = 'task-card';
    card.draggable = true;
    card.dataset.id = task.id;

    const textEl = document.createElement('textarea');
    textEl.className = 'task-text';
    textEl.value = task.text;
    textEl.rows = 1;
    textEl.addEventListener('input', () => {
      task.text = textEl.value;
      autoGrow(textEl);
      scheduleSave();
    });
    autoGrow(textEl);

    const delBtn = document.createElement('button');
    delBtn.className = 'task-del';
    delBtn.setAttribute('aria-label', 'Delete task');
    delBtn.textContent = '×';
    delBtn.addEventListener('click', () => {
      currentDayData.tasks = currentDayData.tasks.filter(t => t.id !== task.id);
      renderBoard();
      scheduleSave();
    });

    card.appendChild(textEl);
    card.appendChild(delBtn);

    card.addEventListener('dragstart', () => {
      dragTaskId = task.id;
      card.classList.add('dragging');
    });
    card.addEventListener('dragend', () => {
      card.classList.remove('dragging');
      dragTaskId = null;
    });

    return card;
  }

  function autoGrow(el) {
    el.style.height = 'auto';
    el.style.height = (el.scrollHeight) + 'px';
  }

  // Drag and drop targets
  document.querySelectorAll('.board-col').forEach(col => {
    col.addEventListener('dragover', (e) => {
      e.preventDefault();
      col.classList.add('drag-over');
    });
    col.addEventListener('dragleave', () => col.classList.remove('drag-over'));
    col.addEventListener('drop', (e) => {
      e.preventDefault();
      col.classList.remove('drag-over');
      if (!dragTaskId) return;
      const newStatus = col.dataset.status;
      const task = (currentDayData.tasks || []).find(t => t.id === dragTaskId);
      if (task) {
        task.status = newStatus;
        renderBoard();
        scheduleSave();
      }
    });
  });

  // Add task
  function addTask() {
    const val = newTaskInput.value.trim();
    if (!val) return;
    if (!currentDayData.tasks) currentDayData.tasks = [];
    currentDayData.tasks.push({ id: uid(), text: val, status: 'todo' });
    newTaskInput.value = '';
    dotCache.add(selectedKey);
    renderCalendar();
    renderBoard();
    scheduleSave();
  }
  document.getElementById('addTaskBtn').addEventListener('click', addTask);
  newTaskInput.addEventListener('keydown', (e) => {
    if (e.key === 'Enter') addTask();
  });

  // Notes
  dayNotes.addEventListener('input', () => {
    currentDayData.notes = dayNotes.value;
    scheduleSave();
  });

  // ---- Save / load ----
  function scheduleSave() {
    saveHint.style.opacity = '0.6';
    saveHint.querySelector('span:last-child').textContent = 'Saving…';
    clearTimeout(saveTimer);
    saveTimer = setTimeout(saveCurrentDay, 500);
  }

  async function saveCurrentDay() {
    const payload = {
      tasks: currentDayData.tasks || [],
      notes: currentDayData.notes || ''
    };
    // Always keep a local copy as a fallback cache.
    localStorage.setItem(localStorageKey(selectedKey), JSON.stringify(payload));

    if (db) {
      try {
        await setDoc(doc(db, 'planner-days', selectedKey), payload);
      } catch (e) {
        console.error('Cloud save failed, kept locally:', e);
      }
    }
    saveHint.style.opacity = '1';
    saveHint.querySelector('span:last-child').textContent = 'Saved';
  }

  function loadFromLocal(key) {
    const raw = localStorage.getItem(localStorageKey(key));
    return raw ? JSON.parse(raw) : { tasks: [], notes: '' };
  }

  function selectDay(key, cellDate) {
    selectedKey = key;
    renderCalendar();
    watchDay(key);
  }

  function watchDay(key) {
    if (unsubscribe) { unsubscribe(); unsubscribe = null; }

    if (db) {
      setSyncStatus('connecting');
      const ref = doc(db, 'planner-days', key);
      unsubscribe = onSnapshot(ref, (snap) => {
        setSyncStatus('ok');
        if (snap.exists()) {
          currentDayData = snap.data();
        } else {
          currentDayData = { tasks: [], notes: '' };
        }
        if ((currentDayData.tasks || []).length > 0) dotCache.add(key); else dotCache.delete(key);
        renderCalendar();
        renderBoard();
      }, (err) => {
        console.error('Realtime sync error, falling back to local:', err);
        setSyncStatus('off');
        currentDayData = loadFromLocal(key);
        renderBoard();
      });
    } else {
      currentDayData = loadFromLocal(key);
      if ((currentDayData.tasks || []).length > 0) dotCache.add(key); else dotCache.delete(key);
      renderCalendar();
      renderBoard();
    }
  }

  // Pre-scan localStorage for dots when offline (best-effort, current month only)
  function prescanLocalDots() {
    for (let i = 0; i < localStorage.length; i++) {
      const k = localStorage.key(i);
      if (k && k.startsWith('learnityx-planner-')) {
        const dayKey = k.replace('learnityx-planner-', '');
        try {
          const data = JSON.parse(localStorage.getItem(k));
          if (data && data.tasks && data.tasks.length > 0) dotCache.add(dayKey);
        } catch (e) {}
      }
    }
  }

  // ---- Init ----
  prescanLocalDots();
  renderCalendar();
  watchDay(selectedKey);
</script>

</body>
</html>
