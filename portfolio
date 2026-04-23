<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nishant Nain — SEO & Performance Marketer</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">

<style>
  /* ─── DESIGN TOKENS ──────────────────────────────────────── */
  :root {
    --bg:       #080c0f;
    --surface:  #0e1419;
    --card:     #121a22;
    --border:   #1e2d3d;
    --accent:   #00e5a0;       /* neon mint */
    --accent2:  #f0b429;       /* amber     */
    --accent3:  #4fa8ff;       /* blue      */
    --text:     #e8edf2;
    --muted:    #6b7f8f;
    --font-head: 'Syne', sans-serif;
    --font-body: 'DM Sans', sans-serif;
    --font-mono: 'Space Mono', monospace;
  }

  /* ─── RESET ──────────────────────────────────────────────── */
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--font-body);
    font-size: 16px;
    line-height: 1.7;
    overflow-x: hidden;
  }
  a { color: inherit; text-decoration: none; }
  img { display: block; max-width: 100%; }

  /* ─── NOISE OVERLAY ──────────────────────────────────────── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='1'/%3E%3C/svg%3E");
    opacity: 0.025;
    pointer-events: none;
    z-index: 1000;
  }

  /* ─── GRID LINES ─────────────────────────────────────────── */
  .grid-bg {
    position: fixed; inset: 0; pointer-events: none; z-index: 0;
    background-image:
      linear-gradient(rgba(0,229,160,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,229,160,0.03) 1px, transparent 1px);
    background-size: 60px 60px;
  }

  /* ─── CURSOR ─────────────────────────────────────────────── */
  .cursor {
    position: fixed;
    width: 8px; height: 8px;
    background: var(--accent);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9999;
    transform: translate(-50%,-50%);
    transition: transform 0.05s, width 0.2s, height 0.2s, opacity 0.2s;
    mix-blend-mode: screen;
  }
  .cursor-ring {
    position: fixed;
    width: 36px; height: 36px;
    border: 1px solid rgba(0,229,160,0.5);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9998;
    transform: translate(-50%,-50%);
    transition: transform 0.12s ease, width 0.25s, height 0.25s, opacity 0.25s;
  }

  /* ─── NAV ────────────────────────────────────────────────── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 500;
    padding: 18px 5%;
    display: flex; align-items: center; justify-content: space-between;
    background: rgba(8,12,15,0.75);
    backdrop-filter: blur(16px);
    border-bottom: 1px solid var(--border);
  }
  .nav-logo {
    font-family: var(--font-head);
    font-weight: 800; font-size: 1.05rem;
    letter-spacing: 0.02em;
  }
  .nav-logo span { color: var(--accent); }
  .nav-links { display: flex; gap: 32px; }
  .nav-links a {
    font-size: 0.82rem; font-family: var(--font-mono);
    color: var(--muted); letter-spacing: 0.05em;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--accent); }
  .nav-cta {
    font-family: var(--font-mono);
    font-size: 0.78rem; letter-spacing: 0.08em;
    padding: 9px 20px;
    background: transparent;
    border: 1px solid var(--accent);
    color: var(--accent);
    border-radius: 2px;
    cursor: pointer;
    transition: background 0.2s, color 0.2s;
  }
  .nav-cta:hover { background: var(--accent); color: var(--bg); }

  /* ─── SECTIONS ───────────────────────────────────────────── */
  section { position: relative; z-index: 1; }
  .container { max-width: 1160px; margin: 0 auto; padding: 0 5%; }

  /* ─── HERO ───────────────────────────────────────────────── */
  #hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    padding-top: 90px;
    gap: 60px;
  }
  .hero-left { padding: 80px 5% 80px 8%; }
  .hero-tag {
    display: inline-flex; align-items: center; gap: 8px;
    font-family: var(--font-mono); font-size: 0.72rem;
    color: var(--accent); letter-spacing: 0.1em;
    border: 1px solid rgba(0,229,160,0.2);
    padding: 5px 14px; border-radius: 100px;
    margin-bottom: 28px;
    animation: fadeSlideUp 0.6s both;
  }
  .hero-tag::before {
    content: ''; width: 6px; height: 6px;
    border-radius: 50%; background: var(--accent);
    animation: pulse 1.8s infinite;
  }
  @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.4;transform:scale(0.7)} }

  h1 {
    font-family: var(--font-head);
    font-weight: 800;
    font-size: clamp(2.8rem, 5vw, 4.2rem);
    line-height: 1.0;
    letter-spacing: -0.02em;
    margin-bottom: 20px;
    animation: fadeSlideUp 0.7s 0.1s both;
  }
  h1 .line2 { display: block; color: var(--accent); }
  h1 .amp { color: var(--accent2); font-style: italic; }

  .hero-desc {
    font-size: 1.05rem; color: var(--muted); max-width: 480px;
    margin-bottom: 40px;
    animation: fadeSlideUp 0.7s 0.2s both;
    font-weight: 300; line-height: 1.8;
  }
  .hero-actions {
    display: flex; gap: 16px; flex-wrap: wrap;
    animation: fadeSlideUp 0.7s 0.3s both;
  }
  .btn-primary {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 14px 28px;
    background: var(--accent); color: var(--bg);
    font-family: var(--font-mono); font-size: 0.8rem;
    font-weight: 700; letter-spacing: 0.06em;
    border-radius: 2px; border: none; cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 12px 32px rgba(0,229,160,0.3);
  }
  .btn-outline {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 14px 28px;
    border: 1px solid var(--border); color: var(--text);
    font-family: var(--font-mono); font-size: 0.8rem;
    letter-spacing: 0.06em;
    border-radius: 2px; cursor: pointer;
    background: transparent;
    transition: border-color 0.2s, color 0.2s;
  }
  .btn-outline:hover { border-color: var(--accent); color: var(--accent); }

  /* Hero right – data panel */
  .hero-right {
    padding: 80px 8% 80px 0;
    display: flex; align-items: center; justify-content: center;
  }
  .data-panel {
    width: 100%;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    overflow: hidden;
    animation: fadeSlideUp 0.7s 0.25s both;
  }
  .panel-bar {
    background: var(--card);
    padding: 12px 18px;
    display: flex; align-items: center; gap: 8px;
    border-bottom: 1px solid var(--border);
    font-family: var(--font-mono); font-size: 0.7rem; color: var(--muted);
  }
  .dot { width: 10px; height: 10px; border-radius: 50%; }
  .dot.r { background: #ff5f56; }
  .dot.y { background: #ffbd2e; }
  .dot.g { background: #27c93f; }
  .panel-body { padding: 24px 20px; }

  .metric-row {
    display: flex; align-items: center; justify-content: space-between;
    padding: 14px 0;
    border-bottom: 1px solid var(--border);
  }
  .metric-row:last-child { border-bottom: none; }
  .metric-label {
    font-size: 0.78rem; color: var(--muted);
    font-family: var(--font-mono);
  }
  .metric-val {
    font-family: var(--font-head);
    font-size: 1.4rem; font-weight: 800;
    color: var(--accent);
  }
  .metric-val.amber { color: var(--accent2); }
  .metric-val.blue { color: var(--accent3); }
  .metric-bar {
    width: 100%; height: 3px;
    background: var(--border);
    border-radius: 2px; margin-top: 6px;
    overflow: hidden;
  }
  .metric-fill {
    height: 100%; border-radius: 2px;
    background: var(--accent);
    width: 0;
    transition: width 1.6s cubic-bezier(0.4,0,0.2,1);
  }
  .metric-fill.amber { background: var(--accent2); }
  .metric-fill.blue { background: var(--accent3); }

  .sparkline-wrap {
    margin-top: 18px;
    background: var(--card);
    border-radius: 4px;
    padding: 14px;
    border: 1px solid var(--border);
  }
  .sparkline-label {
    font-family: var(--font-mono); font-size: 0.68rem;
    color: var(--muted); margin-bottom: 10px;
  }

  /* ─── STATS STRIP ────────────────────────────────────────── */
  .stats-strip {
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    background: var(--surface);
    padding: 0;
  }
  .stats-inner {
    display: grid; grid-template-columns: repeat(4,1fr);
  }
  .stat-cell {
    padding: 40px 32px;
    border-right: 1px solid var(--border);
    opacity: 0; transform: translateY(16px);
    transition: opacity 0.6s, transform 0.6s;
  }
  .stat-cell:last-child { border-right: none; }
  .stat-cell.visible { opacity: 1; transform: translateY(0); }
  .stat-num {
    font-family: var(--font-head);
    font-size: 2.6rem; font-weight: 800;
    color: var(--text); line-height: 1;
    margin-bottom: 6px;
  }
  .stat-num span { color: var(--accent); }
  .stat-desc { font-size: 0.82rem; color: var(--muted); }

  /* ─── SECTION HEADER ─────────────────────────────────────── */
  .sec-header {
    padding: 100px 0 52px;
    display: flex; align-items: flex-end; justify-content: space-between;
    gap: 24px;
  }
  .sec-kicker {
    font-family: var(--font-mono); font-size: 0.7rem;
    letter-spacing: 0.14em; color: var(--accent);
    margin-bottom: 10px;
  }
  h2 {
    font-family: var(--font-head);
    font-size: clamp(1.8rem, 3vw, 2.6rem);
    font-weight: 800; letter-spacing: -0.02em; line-height: 1.15;
  }
  .sec-line { font-size: 0.88rem; color: var(--muted); max-width: 340px; }

  /* ─── SKILLS GRID ────────────────────────────────────────── */
  .skills-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1px;
    background: var(--border);
    border: 1px solid var(--border);
    border-radius: 6px;
    overflow: hidden;
    margin-bottom: 80px;
  }
  .skill-card {
    background: var(--card);
    padding: 32px 28px;
    transition: background 0.25s;
    opacity: 0; transform: translateY(20px);
    transition: background 0.25s, opacity 0.5s, transform 0.5s;
  }
  .skill-card.visible { opacity: 1; transform: translateY(0); }
  .skill-card:hover { background: var(--surface); }
  .skill-icon {
    width: 40px; height: 40px;
    background: rgba(0,229,160,0.08);
    border: 1px solid rgba(0,229,160,0.18);
    border-radius: 6px;
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 18px;
    font-size: 1.2rem;
  }
  .skill-icon.amber {
    background: rgba(240,180,41,0.08);
    border-color: rgba(240,180,41,0.2);
  }
  .skill-icon.blue {
    background: rgba(79,168,255,0.08);
    border-color: rgba(79,168,255,0.2);
  }
  .skill-title {
    font-family: var(--font-head);
    font-size: 1.05rem; font-weight: 700;
    margin-bottom: 8px;
  }
  .skill-desc { font-size: 0.84rem; color: var(--muted); line-height: 1.65; }
  .skill-tags {
    display: flex; flex-wrap: wrap; gap: 6px; margin-top: 16px;
  }
  .tag {
    font-family: var(--font-mono); font-size: 0.64rem;
    padding: 3px 10px;
    background: rgba(255,255,255,0.04);
    border: 1px solid var(--border);
    border-radius: 100px;
    color: var(--muted);
    letter-spacing: 0.05em;
  }
  .tag.accent { border-color: rgba(0,229,160,0.25); color: var(--accent); background: rgba(0,229,160,0.05); }
  .tag.amber  { border-color: rgba(240,180,41,0.25); color: var(--accent2); background: rgba(240,180,41,0.05); }
  .tag.blue   { border-color: rgba(79,168,255,0.25); color: var(--accent3); background: rgba(79,168,255,0.05); }

  /* ─── EXPERIENCE TIMELINE ────────────────────────────────── */
  .timeline { position: relative; padding-bottom: 80px; }
  .timeline::before {
    content: '';
    position: absolute; left: 0; top: 8px; bottom: 0;
    width: 1px; background: var(--border);
  }
  .tl-item {
    padding-left: 36px; margin-bottom: 52px;
    position: relative;
    opacity: 0; transform: translateX(-16px);
    transition: opacity 0.6s, transform 0.6s;
  }
  .tl-item.visible { opacity: 1; transform: translateX(0); }
  .tl-dot {
    position: absolute; left: -5px; top: 8px;
    width: 11px; height: 11px;
    border-radius: 50%;
    background: var(--accent);
    border: 2px solid var(--bg);
    box-shadow: 0 0 0 3px rgba(0,229,160,0.15);
  }
  .tl-dot.past { background: var(--muted); box-shadow: none; }
  .tl-period {
    font-family: var(--font-mono); font-size: 0.7rem;
    color: var(--accent); letter-spacing: 0.08em; margin-bottom: 6px;
  }
  .tl-role {
    font-family: var(--font-head); font-size: 1.15rem;
    font-weight: 700; margin-bottom: 2px;
  }
  .tl-org { font-size: 0.85rem; color: var(--muted); margin-bottom: 16px; }
  .tl-body { font-size: 0.88rem; color: var(--muted); line-height: 1.75; }
  .tl-points { list-style: none; margin-top: 12px; }
  .tl-points li {
    padding: 7px 0 7px 18px;
    position: relative;
    font-size: 0.86rem; color: var(--muted);
    border-bottom: 1px solid rgba(30,45,61,0.5);
  }
  .tl-points li:last-child { border-bottom: none; }
  .tl-points li::before {
    content: '→'; position: absolute; left: 0;
    color: var(--accent); font-size: 0.75rem;
  }

  /* ─── CERTIFICATIONS ─────────────────────────────────────── */
  .certs-grid {
    display: grid; grid-template-columns: repeat(2,1fr);
    gap: 16px; margin-bottom: 80px;
  }
  .cert-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 28px 24px;
    display: flex; align-items: flex-start; gap: 18px;
    transition: border-color 0.25s, transform 0.25s;
    opacity: 0; transform: translateY(16px);
    transition: border-color 0.25s, transform 0.5s, opacity 0.5s;
  }
  .cert-card.visible { opacity: 1; transform: translateY(0); }
  .cert-card:hover { border-color: rgba(0,229,160,0.3); transform: translateY(-3px); }
  .cert-icon {
    font-size: 1.6rem; flex-shrink: 0;
    width: 48px; height: 48px;
    background: var(--surface);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
  }
  .cert-name {
    font-family: var(--font-head);
    font-size: 0.95rem; font-weight: 700;
    margin-bottom: 4px;
  }
  .cert-issuer { font-size: 0.78rem; color: var(--muted); }
  .cert-badge {
    font-family: var(--font-mono); font-size: 0.62rem;
    color: var(--accent); letter-spacing: 0.08em;
    border: 1px solid rgba(0,229,160,0.2);
    padding: 2px 8px; border-radius: 100px;
    margin-top: 8px; display: inline-block;
  }

  /* ─── CONTACT ────────────────────────────────────────────── */
  #contact {
    border-top: 1px solid var(--border);
    background: var(--surface);
  }
  .contact-inner {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 80px; padding: 100px 0;
  }
  .contact-left h2 { margin-bottom: 16px; }
  .contact-left p { color: var(--muted); margin-bottom: 36px; font-size: 0.9rem; }
  .contact-links { display: flex; flex-direction: column; gap: 14px; }
  .contact-link {
    display: flex; align-items: center; gap: 14px;
    padding: 16px 20px;
    background: var(--card); border: 1px solid var(--border);
    border-radius: 4px;
    font-size: 0.86rem;
    transition: border-color 0.2s, transform 0.2s;
  }
  .contact-link:hover { border-color: var(--accent); transform: translateX(4px); }
  .contact-link-icon { font-size: 1.1rem; }
  .contact-link-label { color: var(--muted); font-size: 0.72rem; font-family: var(--font-mono); }
  .contact-link-val { color: var(--text); }

  /* contact form */
  .contact-form { display: flex; flex-direction: column; gap: 14px; }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
  .form-field { display: flex; flex-direction: column; gap: 6px; }
  .form-field label {
    font-family: var(--font-mono); font-size: 0.68rem;
    color: var(--muted); letter-spacing: 0.08em;
  }
  .form-field input, .form-field textarea {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 4px; padding: 12px 14px;
    color: var(--text); font-family: var(--font-body); font-size: 0.9rem;
    outline: none; transition: border-color 0.2s;
    width: 100%;
  }
  .form-field input:focus, .form-field textarea:focus {
    border-color: var(--accent);
  }
  .form-field textarea { resize: vertical; min-height: 120px; }
  .form-send {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 14px 28px; background: var(--accent);
    color: var(--bg); border: none; border-radius: 2px;
    font-family: var(--font-mono); font-size: 0.8rem;
    font-weight: 700; letter-spacing: 0.08em;
    cursor: pointer; transition: box-shadow 0.2s, transform 0.2s;
    align-self: flex-start;
  }
  .form-send:hover {
    box-shadow: 0 8px 28px rgba(0,229,160,0.35);
    transform: translateY(-2px);
  }

  /* ─── FOOTER ─────────────────────────────────────────────── */
  footer {
    border-top: 1px solid var(--border);
    padding: 28px 5%;
    display: flex; align-items: center; justify-content: space-between;
    font-family: var(--font-mono); font-size: 0.7rem; color: var(--muted);
  }

  /* ─── ANIMATIONS ─────────────────────────────────────────── */
  @keyframes fadeSlideUp {
    from { opacity: 0; transform: translateY(24px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* ─── RESPONSIVE ─────────────────────────────────────────── */
  @media (max-width: 900px) {
    #hero { grid-template-columns: 1fr; }
    .hero-right { display: none; }
    .hero-left { padding: 100px 5% 60px; }
    .stats-inner { grid-template-columns: repeat(2,1fr); }
    .skills-grid { grid-template-columns: 1fr 1fr; }
    .certs-grid { grid-template-columns: 1fr; }
    .contact-inner { grid-template-columns: 1fr; gap: 40px; }
    nav .nav-links { display: none; }
  }
  @media (max-width: 600px) {
    .stats-inner { grid-template-columns: 1fr 1fr; }
    .skills-grid { grid-template-columns: 1fr; }
    .form-row { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<div class="grid-bg"></div>
<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- NAV -->
<nav>
  <div class="nav-logo">Nishant Nain<span>.</span></div>
  <div class="nav-links">
    <a href="#skills">Skills</a>
    <a href="#experience">Experience</a>
    <a href="#certifications">Certifications</a>
    <a href="#contact">Contact</a>
  </div>
  <a href="mailto:your@email.com" class="nav-cta">HIRE ME →</a>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-left">
    <div class="hero-tag">IIT Delhi Certified · Open to Opportunities</div>
    <h1>
      SEO <span class="amp">&</span>
      <span class="line2">Performance</span>
      Marketer.
    </h1>
    <p class="hero-desc">
      Driving measurable growth through modern search, AI-driven optimization, and precision performance campaigns. 3+ years scaling organic visibility and conversion at scale.
    </p>
    <div class="hero-actions">
      <a href="#contact" class="btn-primary">Let's Connect →</a>
      <a href="https://www.linkedin.com/in/nishant-nain" target="_blank" class="btn-outline">LinkedIn ↗</a>
    </div>
  </div>

  <div class="hero-right">
    <div class="data-panel">
      <div class="panel-bar">
        <div class="dot r"></div><div class="dot y"></div><div class="dot g"></div>
        <span style="margin-left:8px">performance_dashboard.live</span>
      </div>
      <div class="panel-body">
        <div class="metric-row">
          <div>
            <div class="metric-label">Organic Traffic Growth</div>
            <div class="metric-bar"><div class="metric-fill" data-width="87"></div></div>
          </div>
          <div class="metric-val" data-count="87">0%</div>
        </div>
        <div class="metric-row">
          <div>
            <div class="metric-label">Keyword Rankings Improved</div>
            <div class="metric-bar"><div class="metric-fill amber" data-width="79"></div></div>
          </div>
          <div class="metric-val amber" data-count="79">0%</div>
        </div>
        <div class="metric-row">
          <div>
            <div class="metric-label">Core Web Vitals Score</div>
            <div class="metric-bar"><div class="metric-fill blue" data-width="93"></div></div>
          </div>
          <div class="metric-val blue" data-count="93">0%</div>
        </div>
        <div class="metric-row">
          <div>
            <div class="metric-label">CPA Reduction</div>
            <div class="metric-bar"><div class="metric-fill" data-width="65"></div></div>
          </div>
          <div class="metric-val" data-count="65">0%</div>
        </div>
        <div class="sparkline-wrap">
          <div class="sparkline-label">// ORGANIC GROWTH TREND — 2022 → 2025</div>
          <svg viewBox="0 0 320 60" fill="none" xmlns="http://www.w3.org/2000/svg" style="width:100%">
            <defs>
              <linearGradient id="gr" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#00e5a0" stop-opacity="0.25"/>
                <stop offset="100%" stop-color="#00e5a0" stop-opacity="0"/>
              </linearGradient>
            </defs>
            <path d="M0 55 C40 52 60 45 90 38 C120 30 140 24 170 18 C200 12 240 8 280 4 L320 2" stroke="#00e5a0" stroke-width="2" fill="none" id="sparkPath"/>
            <path d="M0 55 C40 52 60 45 90 38 C120 30 140 24 170 18 C200 12 240 8 280 4 L320 2 L320 60 L0 60 Z" fill="url(#gr)"/>
          </svg>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- STATS STRIP -->
<div class="stats-strip">
  <div class="stats-inner">
    <div class="stat-cell">
      <div class="stat-num"><span class="count" data-target="3">0</span>+ <span>Yrs</span></div>
      <div class="stat-desc">Industry Experience</div>
    </div>
    <div class="stat-cell">
      <div class="stat-num"><span class="count" data-target="50">0</span>+ <span>Audits</span></div>
      <div class="stat-desc">Technical SEO Audits Completed</div>
    </div>
    <div class="stat-cell">
      <div class="stat-num"><span class="count" data-target="100">0</span>+ <span>KWs</span></div>
      <div class="stat-desc">High-Intent Keywords Ranked</div>
    </div>
    <div class="stat-cell">
      <div class="stat-num"><span class="count" data-target="5">0</span>+ <span>Certs</span></div>
      <div class="stat-desc">Professional Certifications</div>
    </div>
  </div>
</div>

<!-- SKILLS -->
<section id="skills">
  <div class="container">
    <div class="sec-header">
      <div>
        <div class="sec-kicker">// CORE EXPERTISE</div>
        <h2>What I Do Best</h2>
      </div>
      <p class="sec-line">From topical authority to paid funnels — a full-stack growth operator for the AI-search era.</p>
    </div>
    <div class="skills-grid">
      <div class="skill-card">
        <div class="skill-icon">🔍</div>
        <div class="skill-title">Modern SEO</div>
        <div class="skill-desc">Topical authority, semantic SEO, and AEO — built for Google SERP features and AI-powered search experiences like SGE and Perplexity.</div>
        <div class="skill-tags">
          <span class="tag accent">Topical Authority</span>
          <span class="tag accent">AEO</span>
          <span class="tag accent">Semantic SEO</span>
          <span class="tag">Featured Snippets</span>
        </div>
      </div>
      <div class="skill-card">
        <div class="skill-icon amber">⚙️</div>
        <div class="skill-title">Technical SEO</div>
        <div class="skill-desc">Deep audits covering Core Web Vitals, crawlability, indexing, site architecture, and mobile performance to ensure search-ready foundations.</div>
        <div class="skill-tags">
          <span class="tag amber">Core Web Vitals</span>
          <span class="tag amber">Schema Markup</span>
          <span class="tag">Site Speed</span>
          <span class="tag">Crawl Audits</span>
        </div>
      </div>
      <div class="skill-card">
        <div class="skill-icon blue">📈</div>
        <div class="skill-title">Performance Marketing</div>
        <div class="skill-desc">PPC strategy and optimization focused on ROI, conversion rate improvement, CPA reduction, and scaling campaigns profitably across Google & Meta.</div>
        <div class="skill-tags">
          <span class="tag blue">Google Ads</span>
          <span class="tag blue">Meta Ads</span>
          <span class="tag">CPA Optimization</span>
          <span class="tag">A/B Testing</span>
        </div>
      </div>
      <div class="skill-card">
        <div class="skill-icon">✍️</div>
        <div class="skill-title">SEO Content Strategy</div>
        <div class="skill-desc">Search-intent mapping, topic cluster architecture, and high-converting content that ranks and drives pipeline — not just traffic.</div>
        <div class="skill-tags">
          <span class="tag accent">Intent Mapping</span>
          <span class="tag accent">Topic Clusters</span>
          <span class="tag">Content Calendar</span>
        </div>
      </div>
      <div class="skill-card">
        <div class="skill-icon amber">🔑</div>
        <div class="skill-title">Keyword Research</div>
        <div class="skill-desc">Uncovering high-value opportunities through gap analysis, SERP feature identification, and aligning keywords with buying-stage intent.</div>
        <div class="skill-tags">
          <span class="tag amber">Gap Analysis</span>
          <span class="tag amber">SERP Analysis</span>
          <span class="tag">Long-tail KWs</span>
        </div>
      </div>
      <div class="skill-card">
        <div class="skill-icon blue">📊</div>
        <div class="skill-title">Analytics & Reporting</div>
        <div class="skill-desc">Data storytelling using GA4, Search Console, and custom dashboards to surface actionable insights and prove marketing ROI to stakeholders.</div>
        <div class="skill-tags">
          <span class="tag blue">GA4</span>
          <span class="tag blue">Search Console</span>
          <span class="tag">Looker Studio</span>
          <span class="tag">Reporting</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience" style="background: var(--surface); border-top: 1px solid var(--border);">
  <div class="container">
    <div class="sec-header">
      <div>
        <div class="sec-kicker">// WORK HISTORY</div>
        <h2>Experience</h2>
      </div>
      <p class="sec-line">4+ years turning search into a predictable growth engine.</p>
    </div>
    <div class="timeline">
      <div class="tl-item">
        <div class="tl-dot"></div>
        <div class="tl-period">SEP 2022 — PRESENT · 3 YRS 8 MONTHS</div>
        <div class="tl-role">Digital Marketing Executive</div>
        <div class="tl-org">SGT University · Gurgaon, Haryana, India</div>
        <ul class="tl-points">
          <li>Executed end-to-end SEO strategies (on-page, off-page, and technical) to drive measurable improvements in organic visibility and search rankings.</li>
          <li>Conducted in-depth keyword research and search intent mapping to identify high-impact, high-intent growth opportunities.</li>
          <li>Performed technical SEO audits covering Core Web Vitals, site speed, mobile responsiveness, and indexing improvements.</li>
          <li>Monitored performance via Google Analytics 4 and Search Console; surfaced actionable data insights for continuous optimization.</li>
          <li>Developed SEO-focused content strategies aligned with user intent, business goals, and topic cluster architecture.</li>
          <li>Supported website redesign projects by enforcing SEO best practices, preventing traffic loss during transitions.</li>
          <li>Led PPC campaign strategy — keyword research, audience targeting — aligning paid and organic for improved conversion rates and marketing ROI.</li>
        </ul>
      </div>
      <div class="tl-item">
        <div class="tl-dot past"></div>
        <div class="tl-period">APR 2022 — AUG 2022 · 5 MONTHS</div>
        <div class="tl-role">Digital Marketing Intern</div>
        <div class="tl-org">SGT University · Gurugram, Haryana, India</div>
        <ul class="tl-points">
          <li>Supported the digital marketing team with on-page SEO, content uploads, and reporting tasks.</li>
          <li>Gained hands-on exposure to campaign setup, analytics, and search optimization workflows.</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- CERTIFICATIONS -->
<section id="certifications">
  <div class="container">
    <div class="sec-header">
      <div>
        <div class="sec-kicker">// EDUCATION & CREDENTIALS</div>
        <h2>Certifications</h2>
      </div>
      <p class="sec-line">Formal training from India's top institutions, verified and current.</p>
    </div>
    <div class="certs-grid">
      <div class="cert-card">
        <div class="cert-icon">🏛️</div>
        <div>
          <div class="cert-name">Digital Marketing Certificate</div>
          <div class="cert-issuer">Indian Institute of Technology (IIT), Delhi</div>
          <div class="cert-badge">APR 2023 – NOV 2023</div>
        </div>
      </div>
      <div class="cert-card">
        <div class="cert-icon">🎓</div>
        <div>
          <div class="cert-name">MBA — HR & Marketing</div>
          <div class="cert-issuer">SGT University</div>
          <div class="cert-badge">2020 – 2022</div>
        </div>
      </div>
      <div class="cert-card">
        <div class="cert-icon">📱</div>
        <div>
          <div class="cert-name">Fundamentals of Digital Marketing</div>
          <div class="cert-issuer">Google Digital Garage</div>
          <div class="cert-badge">CERTIFIED</div>
        </div>
      </div>
      <div class="cert-card">
        <div class="cert-icon">📣</div>
        <div>
          <div class="cert-name">Digital Marketing Certificate</div>
          <div class="cert-issuer">Additional Certification</div>
          <div class="cert-badge">VERIFIED</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="container">
    <div class="contact-inner">
      <div class="contact-left">
        <div class="sec-kicker">// GET IN TOUCH</div>
        <h2>Let's Build<br>Something Great.</h2>
        <p>Open to full-time roles, consulting projects, and high-growth startups where SEO and performance marketing can move the needle.</p>
        <div class="contact-links">
          <a href="https://www.linkedin.com/in/nishant-nain" target="_blank" class="contact-link">
            <span class="contact-link-icon">💼</span>
            <div>
              <div class="contact-link-label">LINKEDIN</div>
              <div class="contact-link-val">linkedin.com/in/nishant-nain</div>
            </div>
          </a>
          <div class="contact-link">
            <span class="contact-link-icon">📍</span>
            <div>
              <div class="contact-link-label">LOCATION</div>
              <div class="contact-link-val">Gurgaon, Haryana, India</div>
            </div>
          </div>
          <div class="contact-link">
            <span class="contact-link-icon">✅</span>
            <div>
              <div class="contact-link-label">STATUS</div>
              <div class="contact-link-val" style="color:var(--accent)">Open to Opportunities</div>
            </div>
          </div>
        </div>
      </div>

      <div>
        <div class="contact-form" id="contactForm">
          <div class="form-row">
            <div class="form-field">
              <label>YOUR NAME</label>
              <input type="text" placeholder="Your Name" id="fname">
            </div>
            <div class="form-field">
              <label>EMAIL</label>
              <input type="email" placeholder="E-Mail Address" id="femail">
            </div>
          </div>
          <div class="form-field">
            <label>SUBJECT</label>
            <input type="text" placeholder="Collaboration opportunity" id="fsubject">
          </div>
          <div class="form-field">
            <label>MESSAGE</label>
            <textarea placeholder="Tell me about the project..." id="fmsg"></textarea>
          </div>
          <button class="form-send" onclick="sendMail()">Send Message →</button>
          <div id="formStatus" style="font-family:var(--font-mono);font-size:0.75rem;color:var(--accent);display:none;margin-top:6px;">
            ✓ Opening mail client...
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<footer>
  <span>© 2025 Nishant Nain · SEO & Performance Marketer</span>
  <span style="color:var(--accent)">Open to opportunities →</span>
</footer>

<script>
  /* ─── CURSOR ──────────────────── */
  const cur = document.getElementById('cursor');
  const ring = document.getElementById('cursorRing');
  let mx = 0, my = 0, rx = 0, ry = 0;
  document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });
  function animCursor() {
    cur.style.left = mx + 'px'; cur.style.top = my + 'px';
    rx += (mx - rx) * 0.12; ry += (my - ry) * 0.12;
    ring.style.left = rx + 'px'; ring.style.top = ry + 'px';
    requestAnimationFrame(animCursor);
  }
  animCursor();
  document.querySelectorAll('a,button,.skill-card,.cert-card,.contact-link').forEach(el => {
    el.addEventListener('mouseenter', () => { ring.style.width = '56px'; ring.style.height = '56px'; ring.style.opacity = '0.6'; });
    el.addEventListener('mouseleave', () => { ring.style.width = '36px'; ring.style.height = '36px'; ring.style.opacity = '1'; });
  });

  /* ─── INTERSECTION OBSERVER ───── */
  const io = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); io.unobserve(e.target); } });
  }, { threshold: 0.12 });

  document.querySelectorAll('.stat-cell,.skill-card,.tl-item,.cert-card').forEach(el => io.observe(el));

  /* ─── COUNTER ANIMATION ────────── */
  function animCount(el, target, suffix = '') {
    let start = 0;
    const step = () => {
      start += Math.ceil((target - start) / 12) || 1;
      el.textContent = start + suffix;
      if (start < target) requestAnimationFrame(step);
      else el.textContent = target + suffix;
    };
    step();
  }
  const statsIO = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        document.querySelectorAll('.count').forEach(el => {
          animCount(el, parseInt(el.dataset.target));
        });
        statsIO.disconnect();
      }
    });
  }, { threshold: 0.4 });
  statsIO.observe(document.querySelector('.stats-strip'));

  /* ─── METRIC BAR ANIMATION ───── */
  const barIO = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        document.querySelectorAll('.metric-fill').forEach(el => {
          el.style.width = el.dataset.width + '%';
        });
        document.querySelectorAll('[data-count]').forEach(el => {
          animCount(el, parseInt(el.dataset.count), '%');
        });
        barIO.disconnect();
      }
    });
  }, { threshold: 0.3 });
  const panel = document.querySelector('.data-panel');
  if (panel) barIO.observe(panel);

  /* stagger skill cards */
  document.querySelectorAll('.skill-card').forEach((el, i) => {
    el.style.transitionDelay = (i * 0.07) + 's';
  });
  document.querySelectorAll('.cert-card').forEach((el, i) => {
    el.style.transitionDelay = (i * 0.09) + 's';
  });

  /* ─── CONTACT FORM ────────────── */
  function sendMail() {
    const name    = document.getElementById('fname').value.trim();
    const email   = document.getElementById('femail').value.trim();
    const subject = document.getElementById('fsubject').value.trim() || 'Portfolio Inquiry';
    const msg     = document.getElementById('fmsg').value.trim();
    const body    = `Hi Nishant,\n\nMy name is ${name} (${email}).\n\n${msg}`;
    const mailto  = `mailto:your@email.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
    window.location.href = mailto;
    const st = document.getElementById('formStatus');
    st.style.display = 'block';
    setTimeout(() => st.style.display = 'none', 4000);
  }

  /* ─── SMOOTH NAV ──────────────── */
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      e.preventDefault();
      const t = document.querySelector(a.getAttribute('href'));
      if (t) t.scrollIntoView({ behavior: 'smooth' });
    });
  });
</script>
</body>
</html>
