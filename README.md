<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bioma Hutan Hujan Tropis</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400;1,700&family=Plus+Jakarta+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --jungle:#081C0E;--deep:#040E07;--canopy:#0F3018;--mid:#1E5C2A;--leaf:#2E7A3C;
  --lime:#52B040;--bright:#78CC4A;--mist:#AAD4A0;--fog:#CEE8C8;--cream:#EFF8EB;
  --gold:#D4A520;--amber:#C07808;--rust:#9E3818;--water:#1E5870;--river:#389AAE;
  --sky:#7AC8DC;--white:#FAFFFE;
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:'Plus Jakarta Sans',sans-serif;background:var(--cream);color:var(--jungle);overflow-x:hidden}

/* ===== HERO ===== */
.hero{position:relative;height:100vh;min-height:680px;background:linear-gradient(175deg,#050E08 0%,#0A1C10 15%,#0F3018 32%,#1E5C2A 50%,#163824 65%,#0A1C10 85%,#050E08 100%);overflow:hidden;display:flex;align-items:center;justify-content:center}
.rain-container{position:absolute;inset:0;pointer-events:none;z-index:2}
.raindrop{position:absolute;top:-20px;width:1px;background:linear-gradient(to bottom,transparent,rgba(160,220,255,0.45));border-radius:1px;animation:fall linear infinite}
@keyframes fall{0%{transform:translateY(0) translateX(0);opacity:0}8%{opacity:1}92%{opacity:.5}100%{transform:translateY(110vh) translateX(-25px);opacity:0}}
.mist-layer{position:absolute;left:-10%;width:120%;border-radius:50%;background:rgba(180,220,190,.1);filter:blur(28px);animation:drift ease-in-out infinite}
@keyframes drift{0%,100%{transform:translateX(0);opacity:.5}50%{transform:translateX(2.5%);opacity:.8}}
.firefly{position:absolute;width:3px;height:3px;border-radius:50%;animation:ff-float ease-in-out infinite,ff-blink ease-in-out infinite;z-index:3}
@keyframes ff-float{0%{transform:translate(0,0)}25%{transform:translate(12px,-18px)}50%{transform:translate(-8px,-30px)}75%{transform:translate(18px,-12px)}100%{transform:translate(0,0)}}
@keyframes ff-blink{0%,100%{opacity:1}40%,60%{opacity:.05}}

/* hero trees SVG layer */
.hero-forest{position:absolute;bottom:0;left:0;width:100%;height:75%;z-index:1}

.hero-content{position:relative;z-index:10;text-align:center;color:white;padding:0 24px;max-width:700px}
.hero-eyebrow{font-size:.68rem;letter-spacing:7px;text-transform:uppercase;color:var(--bright);margin-bottom:18px;font-weight:500;opacity:0;animation:fade-up 1s .3s ease forwards}
.hero-title{font-family:'Playfair Display',serif;font-size:clamp(3.8rem,10vw,7.5rem);font-weight:900;line-height:.88;color:white;opacity:0;animation:fade-up 1s .6s ease forwards;letter-spacing:-1px}
.hero-title em{display:block;font-style:italic;color:var(--bright);font-size:.52em;line-height:1.5;font-weight:400;letter-spacing:2px}
.hero-desc{margin-top:22px;font-size:.9rem;color:rgba(255,255,255,.65);max-width:440px;margin-left:auto;margin-right:auto;line-height:1.85;font-weight:300;opacity:0;animation:fade-up 1s .9s ease forwards}
.hero-badges{display:flex;justify-content:center;gap:10px;margin-top:20px;flex-wrap:wrap;opacity:0;animation:fade-up 1s 1.1s ease forwards}
.hero-badge{padding:5px 14px;border:1px solid rgba(100,220,80,.3);border-radius:20px;font-size:.66rem;letter-spacing:2px;text-transform:uppercase;color:rgba(255,255,255,.55);font-weight:500}
@keyframes fade-up{from{opacity:0;transform:translateY(22px)}to{opacity:1;transform:translateY(0)}}
.scroll-cue{position:absolute;bottom:30px;left:50%;transform:translateX(-50%);z-index:10;display:flex;flex-direction:column;align-items:center;gap:8px;opacity:0;animation:fade-up 1s 1.6s ease forwards}
.scroll-line{width:1px;height:46px;background:linear-gradient(to bottom,rgba(80,220,80,.9),transparent);animation:grow-ln 1.5s ease-in-out infinite}
@keyframes grow-ln{0%{transform:scaleY(0);transform-origin:top}50%{transform:scaleY(1);transform-origin:top}51%{transform-origin:bottom}100%{transform:scaleY(0);transform-origin:bottom}}
.scroll-cue span{font-size:.6rem;letter-spacing:4px;text-transform:uppercase;color:rgba(255,255,255,.4)}

/* ===== STATS BAR ===== */
.stats-bar{background:var(--deep);display:flex;flex-wrap:wrap;justify-content:center;border-bottom:1px solid rgba(255,255,255,.05)}
.stat-block{flex:1;min-width:130px;max-width:190px;padding:30px 14px;text-align:center;border-right:1px solid rgba(255,255,255,.06);position:relative;overflow:hidden;cursor:default;transition:background .3s}
.stat-block:hover{background:rgba(80,180,50,.06)}
.stat-block::after{content:'';position:absolute;bottom:0;left:20%;right:20%;height:1px;background:var(--lime);transform:scaleX(0);transition:transform .3s;transform-origin:left}
.stat-block:hover::after{transform:scaleX(1)}
.stat-num{font-family:'Playfair Display',serif;font-size:2.4rem;font-weight:700;color:var(--lime);line-height:1}
.stat-unit{font-size:.65rem;color:rgba(255,255,255,.35);text-transform:uppercase;letter-spacing:2px;margin-top:6px;font-weight:500}

/* ===== SECTIONS COMMON ===== */
.section-tag{font-size:.65rem;letter-spacing:5px;text-transform:uppercase;color:var(--lime);margin-bottom:10px;font-weight:600}
.section-heading{font-family:'Playfair Display',serif;font-size:clamp(2.1rem,5vw,3.6rem);font-weight:700;color:white;margin-bottom:6px;line-height:1.05}
.section-heading em{font-style:italic;color:var(--bright)}
.heading-dark{color:var(--jungle)}
.heading-dark em{color:var(--mid)}
.green-rule{width:36px;height:2px;background:var(--lime);margin:18px 0 44px}
.rust-rule{width:36px;height:2px;background:var(--rust);margin:18px 0 44px}
.mid-rule{width:36px;height:2px;background:var(--mid);margin:18px 0 44px}

/* ===== LAYERS ===== */
.layers-section{background:var(--deep);padding:96px 5%}
.layers-diagram{display:flex;flex-direction:column;max-width:960px}
.layer-row{display:grid;grid-template-columns:190px 1fr;gap:28px;align-items:stretch;cursor:default;transition:background .2s;border-bottom:1px solid rgba(255,255,255,.04)}
.layer-row:hover{background:rgba(255,255,255,.025)}
.layer-visual{position:relative;min-height:110px;display:flex;align-items:center;justify-content:center;overflow:hidden}
.layer-bar{position:absolute;left:0;top:0;bottom:0;width:3px}
.layer-info{padding:26px 0}
.layer-name{font-family:'Playfair Display',serif;font-size:1.45rem;font-weight:700;color:white;margin-bottom:4px}
.layer-height{font-size:.66rem;letter-spacing:2.5px;text-transform:uppercase;margin-bottom:10px;font-weight:600}
.layer-desc{font-size:.82rem;color:rgba(255,255,255,.5);line-height:1.8;max-width:580px}
.layer-badge{display:inline-block;margin-top:10px;padding:3px 11px;border-radius:20px;font-size:.65rem;letter-spacing:1px;text-transform:uppercase;font-weight:600}

/* ===== FLORA ===== */
.flora-section{background:var(--cream);padding:96px 5%}
.flora-masonry{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:14px;margin-top:8px}
.flora-card{background:white;overflow:hidden;position:relative;transition:transform .25s,box-shadow .25s;border-bottom:3px solid transparent}
.flora-card:hover{transform:translateY(-5px);box-shadow:0 18px 44px rgba(0,0,0,.1);border-bottom-color:var(--leaf)}
.flora-top{height:115px;display:flex;align-items:center;justify-content:center;font-size:3.2rem;position:relative;overflow:hidden}
.flora-body{padding:18px}
.flora-layer-tag{font-size:.6rem;text-transform:uppercase;letter-spacing:2px;color:var(--mid);font-weight:600;margin-bottom:5px}
.flora-card-name{font-family:'Playfair Display',serif;font-size:1.2rem;font-weight:700;color:var(--jungle);margin-bottom:2px}
.flora-card-latin{font-style:italic;font-size:.74rem;color:var(--amber);margin-bottom:8px}
.flora-card-desc{font-size:.78rem;color:#555;line-height:1.68}

/* ===== FAUNA ===== */
.fauna-section{background:#0A1C10;padding:96px 5%}
.fauna-tabs{display:flex;gap:0;margin-bottom:36px;border-bottom:1px solid rgba(255,255,255,.08);flex-wrap:wrap}
.f-tab{padding:11px 20px;background:none;border:none;font-family:'Plus Jakarta Sans',sans-serif;font-size:.76rem;letter-spacing:1px;cursor:pointer;color:rgba(255,255,255,.35);border-bottom:2px solid transparent;margin-bottom:-1px;transition:all .2s;text-transform:uppercase;font-weight:500}
.f-tab.active{color:var(--lime);border-bottom-color:var(--lime)}
.f-tab:hover:not(.active){color:rgba(255,255,255,.65)}
.f-panel{display:none}
.f-panel.active{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px}
.f-card{background:rgba(255,255,255,.035);border:1px solid rgba(255,255,255,.06);padding:20px 16px;display:flex;gap:12px;align-items:flex-start;transition:background .2s,border-color .2s}
.f-card:hover{background:rgba(80,200,60,.07);border-color:rgba(80,200,60,.2)}
.f-emoji{font-size:1.9rem;flex-shrink:0;line-height:1}
.f-name{font-family:'Playfair Display',serif;font-size:1rem;font-weight:700;color:white;margin-bottom:3px}
.f-status{display:inline-block;font-size:.58rem;padding:2px 7px;border-radius:20px;margin-bottom:6px;font-weight:700;letter-spacing:.5px;text-transform:uppercase}
.slc{background:rgba(60,190,60,.18);color:#60DC60}
.svu{background:rgba(210,150,30,.18);color:#D4A030}
.sen{background:rgba(210,90,30,.18);color:#D46030}
.scr{background:rgba(210,50,50,.18);color:#D45050}
.f-fact{font-size:.76rem;color:rgba(255,255,255,.45);line-height:1.65}

/* ===== DATA ===== */
.data-section{background:white;padding:96px 5%}
.biome-compare{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:18px;margin-top:8px}
.compare-card{border:1px solid #ddebd4;padding:26px;position:relative;overflow:hidden}
.compare-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px}
.cc-title{font-family:'Playfair Display',serif;font-size:1.25rem;font-weight:700;color:var(--jungle);margin-bottom:18px}
.metric-row{display:flex;align-items:center;gap:10px;margin-bottom:14px}
.metric-label{font-size:.7rem;color:#888;width:125px;flex-shrink:0;text-transform:uppercase;letter-spacing:1px;font-weight:500}
.metric-track{flex:1;height:5px;background:#eee;border-radius:3px;overflow:hidden}
.metric-fill{height:100%;border-radius:3px;width:0;transition:width 1.3s cubic-bezier(.4,0,.2,1)}
.metric-val{font-size:.75rem;font-weight:600;color:var(--jungle);width:60px;text-align:right;flex-shrink:0}

/* ===== INDONESIA LOCATIONS ===== */
.indonesia-section{background:linear-gradient(160deg,#040E07 0%,#081A0C 40%,#0A2010 70%,#061408 100%);padding:96px 5%;position:relative;overflow:hidden}
.indonesia-section::before{content:'';position:absolute;inset:0;background:url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%2318401E' fill-opacity='0.15'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");pointer-events:none;z-index:0}
.indonesia-section > div{position:relative;z-index:1}
.indo-intro{max-width:650px;margin-bottom:52px}
.indo-intro p{font-size:.9rem;color:rgba(255,255,255,.55);line-height:1.9;margin-top:16px}
.indo-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:18px}
.indo-card{background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.08);overflow:hidden;position:relative;transition:border-color .25s,background .25s}
.indo-card:hover{border-color:rgba(80,200,60,.35);background:rgba(80,200,60,.04)}
.indo-card-top{padding:24px 24px 0}
.indo-island-num{font-family:'Playfair Display',serif;font-size:4rem;font-weight:900;color:rgba(255,255,255,.04);position:absolute;top:12px;right:18px;line-height:1}
.indo-flag-row{display:flex;align-items:center;gap:10px;margin-bottom:12px}
.indo-icon{font-size:1.8rem}
.indo-name{font-family:'Playfair Display',serif;font-size:1.5rem;font-weight:700;color:white}
.indo-region{font-size:.62rem;text-transform:uppercase;letter-spacing:2.5px;color:var(--lime);font-weight:600;margin-bottom:10px}
.indo-desc{font-size:.8rem;color:rgba(255,255,255,.5);line-height:1.75;margin-bottom:16px}
.indo-tags{display:flex;flex-wrap:wrap;gap:6px;padding:0 24px 20px}
.indo-tag{padding:3px 10px;border-radius:12px;font-size:.62rem;letter-spacing:1px;text-transform:uppercase;font-weight:600;background:rgba(80,180,50,.15);color:var(--bright);border:1px solid rgba(80,180,50,.2)}
.indo-stats-row{display:flex;gap:0;border-top:1px solid rgba(255,255,255,.07);margin-top:0}
.indo-stat{flex:1;padding:14px 12px;text-align:center;border-right:1px solid rgba(255,255,255,.06)}
.indo-stat:last-child{border-right:none}
.indo-stat-num{font-family:'Playfair Display',serif;font-size:1.1rem;font-weight:700;color:var(--lime)}
.indo-stat-label{font-size:.58rem;color:rgba(255,255,255,.3);text-transform:uppercase;letter-spacing:1px;margin-top:2px}
.indo-highlight{border-left:2px solid var(--lime);padding-left:12px;margin:12px 0;font-size:.78rem;color:rgba(255,255,255,.6);line-height:1.6;font-style:italic}

/* ===== SUMBER DAYA ALAM ===== */
.sda-section{background:var(--cream);padding:96px 5%}
.sda-intro{max-width:620px;margin-bottom:52px}
.sda-intro p{font-size:.9rem;color:#555;line-height:1.9;margin-top:14px}
.sda-categories{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:0;border:1px solid #ddebd4;overflow:hidden}
.sda-cat-tab{padding:18px 20px;background:white;border-right:1px solid #ddebd4;border-bottom:1px solid #ddebd4;cursor:pointer;transition:background .2s;position:relative}
.sda-cat-tab.active,.sda-cat-tab:hover{background:var(--cream)}
.sda-cat-tab.active::after{content:'';position:absolute;bottom:-1px;left:0;right:0;height:2px;background:var(--mid)}
.sda-cat-emoji{font-size:1.6rem;margin-bottom:6px;display:block}
.sda-cat-name{font-family:'Playfair Display',serif;font-size:.95rem;font-weight:700;color:var(--jungle)}
.sda-cat-sub{font-size:.65rem;color:#888;text-transform:uppercase;letter-spacing:1.5px;margin-top:2px;font-weight:500}
.sda-panels{margin-top:0}
.sda-panel{display:none}
.sda-panel.active{display:block}
.sda-panel-inner{border:1px solid #ddebd4;border-top:none;background:white;padding:36px}
.sda-panel-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:20px}
.sda-item{padding:20px;border:1px solid #ecf5e8;background:var(--cream);position:relative;overflow:hidden;transition:box-shadow .2s,border-color .2s}
.sda-item:hover{box-shadow:0 6px 24px rgba(0,0,0,.07);border-color:#b8d8b0}
.sda-item-icon{font-size:2rem;margin-bottom:10px;display:block}
.sda-item-name{font-family:'Playfair Display',serif;font-size:1.1rem;font-weight:700;color:var(--jungle);margin-bottom:6px}
.sda-item-desc{font-size:.78rem;color:#555;line-height:1.7;margin-bottom:10px}
.sda-item-value{font-size:.7rem;font-weight:600;color:var(--mid);text-transform:uppercase;letter-spacing:1px;padding-top:10px;border-top:1px solid #ddebd4}
.sda-item-loc{font-size:.68rem;color:#999;margin-top:3px}
.sda-panel-header{margin-bottom:24px;padding-bottom:20px;border-bottom:1px solid #ecf5e8}
.sda-panel-header h3{font-family:'Playfair Display',serif;font-size:1.6rem;font-weight:700;color:var(--jungle);margin-bottom:6px}
.sda-panel-header p{font-size:.82rem;color:#666;line-height:1.75;max-width:700px}

/* ===== THREATS ===== */
.threats-section{background:#F3EDE2;padding:96px 5%}
.threats-section .section-heading{color:var(--jungle)}
.threat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(270px,1fr));gap:18px;margin-top:8px}
.t-card{background:white;padding:26px;border-left:3px solid var(--rust);transition:box-shadow .2s,transform .2s}
.t-card:hover{box-shadow:0 10px 34px rgba(0,0,0,.09);transform:translateX(4px)}
.t-icon{font-size:1.7rem;margin-bottom:10px;display:block}
.t-title{font-family:'Playfair Display',serif;font-size:1.15rem;font-weight:700;margin-bottom:8px;color:var(--jungle)}
.t-text{font-size:.8rem;color:#555;line-height:1.75}

/* ===== HOTSPOTS ===== */
.hotspot-section{background:var(--jungle);padding:96px 5%}
.hotspot-section .section-tag{color:var(--bright)}
.hotspot-section .section-heading{color:white}
.hotspot-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:14px;margin-top:8px}
.hotspot-card{border:1px solid rgba(255,255,255,.08);padding:22px;position:relative;overflow:hidden;transition:border-color .2s,background .2s}
.hotspot-card:hover{border-color:var(--lime);background:rgba(80,180,50,.06)}
.hotspot-num{font-family:'Playfair Display',serif;font-size:3rem;font-weight:900;color:rgba(255,255,255,.05);position:absolute;top:8px;right:14px;line-height:1}
.hotspot-flag{font-size:1.4rem;margin-bottom:8px}
.hotspot-name{font-family:'Playfair Display',serif;font-size:1.15rem;font-weight:700;color:white;margin-bottom:3px}
.hotspot-region{font-size:.65rem;text-transform:uppercase;letter-spacing:2.5px;color:var(--lime);margin-bottom:8px;font-weight:600}
.hotspot-desc{font-size:.76rem;color:rgba(255,255,255,.45);line-height:1.65}

/* ===== FOOTER ===== */
footer{background:var(--deep);color:rgba(255,255,255,.3);text-align:center;padding:36px;font-size:.76rem;letter-spacing:.5px;line-height:1.9}
footer strong{color:var(--lime)}

/* ===== RESPONSIVE ===== */
@media(max-width:640px){
  .layer-row{grid-template-columns:1fr}
  .layer-visual{min-height:80px}
  .indo-stats-row{flex-wrap:wrap}
  .sda-categories{grid-template-columns:repeat(2,1fr)}
}
</style>
</head>
<body>

<!-- HERO -->
<section class="hero">
  <div class="rain-container" id="rain"></div>
  <div id="fireflies"></div>

  <svg class="hero-forest" viewBox="0 0 1440 500" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg">
    <!-- background trees -->
    <ellipse cx="100" cy="75" rx="82" ry="135" fill="#05120A"/>
    <rect x="94" y="200" width="12" height="300" fill="#030A06"/>
    <ellipse cx="320" cy="45" rx="105" ry="165" fill="#08180D"/>
    <rect x="314" y="200" width="14" height="300" fill="#051009"/>
    <ellipse cx="550" cy="65" rx="92" ry="145" fill="#05120A"/>
    <rect x="544" y="200" width="12" height="300" fill="#030A06"/>
    <ellipse cx="800" cy="35" rx="125" ry="178" fill="#08180D"/>
    <rect x="793" y="200" width="16" height="300" fill="#051009"/>
    <ellipse cx="1050" cy="55" rx="98" ry="155" fill="#05120A"/>
    <rect x="1043" y="200" width="14" height="300" fill="#030A06"/>
    <ellipse cx="1280" cy="45" rx="115" ry="165" fill="#08180D"/>
    <rect x="1273" y="200" width="16" height="300" fill="#051009"/>
    <!-- midground trees -->
    <ellipse cx="200" cy="95" rx="72" ry="115" fill="#0B1E10"/>
    <rect x="195" y="200" width="10" height="300" fill="#081510"/>
    <ellipse cx="450" cy="75" rx="88" ry="140" fill="#0E2415"/>
    <rect x="444" y="200" width="12" height="300" fill="#091812"/>
    <ellipse cx="680" cy="65" rx="92" ry="150" fill="#0B1E10"/>
    <rect x="674" y="200" width="12" height="300" fill="#081510"/>
    <ellipse cx="950" cy="48" rx="102" ry="165" fill="#0E2415"/>
    <rect x="943" y="200" width="14" height="300" fill="#091812"/>
    <ellipse cx="1170" cy="75" rx="88" ry="135" fill="#0B1E10"/>
    <rect x="1163" y="200" width="14" height="300" fill="#081510"/>
    <!-- foreground canopy -->
    <ellipse cx="0" cy="295" rx="125" ry="205" fill="#163822"/>
    <ellipse cx="250" cy="315" rx="105" ry="185" fill="#122E1C"/>
    <ellipse cx="500" cy="305" rx="135" ry="198" fill="#163822"/>
    <ellipse cx="750" cy="295" rx="145" ry="208" fill="#122E1C"/>
    <ellipse cx="1000" cy="305" rx="135" ry="200" fill="#163822"/>
    <ellipse cx="1200" cy="295" rx="125" ry="195" fill="#122E1C"/>
    <ellipse cx="1440" cy="315" rx="115" ry="185" fill="#163822"/>
    <rect x="0" y="420" width="1440" height="80" fill="#0A1C10"/>
  </svg>

  <div class="mist-layer" style="top:34%;height:95px;animation-duration:9s;"></div>
  <div class="mist-layer" style="top:47%;height:85px;animation-duration:12s;animation-delay:-4s;opacity:.45;"></div>
  <div class="mist-layer" style="top:59%;height:105px;animation-duration:15s;animation-delay:-7s;opacity:.55;"></div>

  <div class="hero-content">
    <p class="hero-eyebrow">Bioma Bumi · Ekosistem Tropis · Indonesia</p>
    <h1 class="hero-title">
      Hutan Hujan<br>Tropis
      <em>Tropical Rainforest</em>
    </h1>
    <p class="hero-desc">Paru-paru dunia yang menyimpan lebih dari separuh keanekaragaman hayati bumi — dan Indonesia adalah salah satu penjaganya terbesar.</p>
    <div class="hero-badges">
      <span class="hero-badge">🌿 Biodiversitas Tertinggi</span>
      <span class="hero-badge">🇮🇩 Mega Biodiversity Country</span>
      <span class="hero-badge">💧 Regulasi Iklim Global</span>
    </div>
  </div>
  <div class="scroll-cue">
    <span>Jelajahi</span>
    <div class="scroll-line"></div>
  </div>
</section>

<!-- STATS -->
<div class="stats-bar">
  <div class="stat-block"><div class="stat-num">6%</div><div class="stat-unit">Luas Daratan Bumi</div></div>
  <div class="stat-block"><div class="stat-num">&gt;50%</div><div class="stat-unit">Spesies di Bumi</div></div>
  <div class="stat-block"><div class="stat-num">2000+</div><div class="stat-unit">mm Hujan / Tahun</div></div>
  <div class="stat-block"><div class="stat-num">25–30°C</div><div class="stat-unit">Suhu Sepanjang Tahun</div></div>
  <div class="stat-block"><div class="stat-num">4</div><div class="stat-unit">Lapisan Vegetasi</div></div>
  <div class="stat-block"><div class="stat-num">17.504</div><div class="stat-unit">Pulau di Indonesia</div></div>
</div>

<!-- LAYERS -->
<section class="layers-section">
  <div style="max-width:1060px;margin:0 auto;">
    <p class="section-tag">Struktur Vertikal</p>
    <h2 class="section-heading">Lapisan <em>Hutan</em></h2>
    <div class="green-rule"></div>
    <div class="layers-diagram">
      <div class="layer-row">
        <div class="layer-visual" style="background:linear-gradient(135deg,#082A1C,#145A38);">
          <div class="layer-bar" style="background:#88DC48;"></div>
          <span style="font-size:2.8rem;">🌳</span>
        </div>
        <div class="layer-info">
          <div class="layer-name">Lapisan Emergent (Mahkota)</div>
          <div class="layer-height" style="color:#88DC48;">40 – 70 meter</div>
          <div class="layer-desc">Pohon-pohon raksasa seperti Meranti dan Ulin menjulang menembus kanopi. Terpapar sinar penuh, angin kencang, dan fluktuasi suhu ekstrem. Di Indonesia, pohon Ulin Kalimantan dapat meraih 60 meter.</div>
          <span class="layer-badge" style="background:rgba(136,220,72,.12);color:#88DC48;">☀ Cahaya penuh · Angin kencang</span>
        </div>
      </div>
      <div class="layer-row">
        <div class="layer-visual" style="background:linear-gradient(135deg,#0B3222,#18502E);">
          <div class="layer-bar" style="background:#5AC038;"></div>
          <span style="font-size:2.8rem;">🌲</span>
        </div>
        <div class="layer-info">
          <div class="layer-name">Lapisan Kanopi</div>
          <div class="layer-height" style="color:#5AC038;">20 – 40 meter</div>
          <div class="layer-desc">Atap utama hutan yang membentuk "samudra hijau" tak terputus. Menyerap 80% cahaya matahari. Terkaya biodiversitas — rumah bagi orangutan, burung rangkong, anggrek epifit, dan ratusan spesies liana.</div>
          <span class="layer-badge" style="background:rgba(90,192,56,.12);color:#5AC038;">🌿 Terkaya Biodiversitas</span>
        </div>
      </div>
      <div class="layer-row">
        <div class="layer-visual" style="background:linear-gradient(135deg,#082415,#122E1C);">
          <div class="layer-bar" style="background:#309048;"></div>
          <span style="font-size:2.8rem;">🌿</span>
        </div>
        <div class="layer-info">
          <div class="layer-name">Lapisan Understory</div>
          <div class="layer-height" style="color:#309048;">5 – 20 meter</div>
          <div class="layer-desc">Zona teduh yang hanya menerima 2–5% cahaya matahari. Dihuni tanaman seperti palem rotan, pakis, dan Heliconia. Harimau Sumatera, ular sanca, dan berbagai amfibi mendominasi lapisan remang ini.</div>
          <span class="layer-badge" style="background:rgba(48,144,72,.12);color:#309048;">🌑 Cahaya redup · Lembap</span>
        </div>
      </div>
      <div class="layer-row" style="border-bottom:none;">
        <div class="layer-visual" style="background:linear-gradient(135deg,#050F09,#0B1C10);">
          <div class="layer-bar" style="background:#18602C;"></div>
          <span style="font-size:2.8rem;">🍄</span>
        </div>
        <div class="layer-info">
          <div class="layer-name">Lapisan Lantai Hutan</div>
          <div class="layer-height" style="color:#18602C;">0 – 5 meter</div>
          <div class="layer-desc">Hampir tanpa cahaya. Serasah daun terurai oleh jamur dan bakteri dalam hitungan minggu. Rafflesia arnoldii, bunga terbesar dunia, mekar di sini. Tapir, babi hutan, dan ribuan spesies invertebrata berperan sebagai pengurai.</div>
          <span class="layer-badge" style="background:rgba(24,96,44,.12);color:#18602C;">⬛ Gelap · Pengurai aktif</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FLORA -->
<section class="flora-section">
  <div style="max-width:1100px;margin:0 auto;">
    <p class="section-tag" style="color:var(--mid);">Keanekaragaman Tumbuhan</p>
    <h2 class="section-heading heading-dark">Flora <em>Hutan Tropis</em></h2>
    <div class="mid-rule"></div>
    <div class="flora-masonry">
      <div class="flora-card"><div class="flora-top" style="background:linear-gradient(135deg,#183C1E,#246030);">🌺</div><div class="flora-body"><div class="flora-layer-tag">Kanopi · Epifit</div><div class="flora-card-name">Anggrek Hutan</div><div class="flora-card-latin">Dendrobium & Vanda spp.</div><div class="flora-card-desc">Tumbuh menempel di dahan pohon tanpa parasit. Akar udara menyerap embun dan hujan langsung. Indonesia memiliki 5.000+ spesies anggrek liar — terbanyak di dunia.</div></div></div>
      <div class="flora-card"><div class="flora-top" style="background:linear-gradient(135deg,#281408,#483020);">🌸</div><div class="flora-body"><div class="flora-layer-tag">Lantai Hutan</div><div class="flora-card-name">Rafflesia arnoldii</div><div class="flora-card-latin">Rafflesia arnoldii</div><div class="flora-card-desc">Bunga tunggal terbesar di dunia (diameter 1 m). Parasit akar liana, tanpa daun atau batang sendiri. Mekar hanya 5–7 hari dengan bau busuk untuk menarik lalat penyerbuk. Endemik Sumatra–Kalimantan.</div></div></div>
      <div class="flora-card"><div class="flora-top" style="background:linear-gradient(135deg,#183008,#286018);">🌴</div><div class="flora-body"><div class="flora-layer-tag">Emergent</div><div class="flora-card-name">Pohon Meranti</div><div class="flora-card-latin">Shorea spp.</div><div class="flora-card-desc">Pohon raksasa khas Asia Tenggara, tinggi hingga 70 m. Kayu keras bernilai tinggi. Buah bersayap berputar seperti baling-baling saat jatuh. Dominan di hutan Kalimantan dan Sumatera.</div></div></div>
      <div class="flora-card"><div class="flora-top" style="background:linear-gradient(135deg,#0C2810,#184020);">🌱</div><div class="flora-body"><div class="flora-layer-tag">Understory</div><div class="flora-card-name">Rotan</div><div class="flora-card-latin">Calamus spp.</div><div class="flora-card-desc">Palem memanjat terpanjang di dunia (hingga 200 m). Duri pengait memungkinkannya merambat ke kanopi. Indonesia penghasil 80% rotan dunia. Bahan baku furnitur dan kerajinan utama.</div></div></div>
      <div class="flora-card"><div class="flora-top" style="background:linear-gradient(135deg,#082215,#10382A);">🌿</div><div class="flora-body"><div class="flora-layer-tag">Lantai Hutan</div><div class="flora-card-name">Pakis Raksasa</div><div class="flora-card-latin">Cyathea contaminans</div><div class="flora-card-desc">Tumbuhan purba yang belum banyak berubah sejak zaman dinosaurus. Tinggi hingga 15 m. Spora berkembang di kondisi lembap ekstrem. Melimpah di lereng pegunungan Papua dan Sulawesi.</div></div></div>
      <div class="flora-card"><div class="flora-top" style="background:linear-gradient(135deg,#182208,#284010);">🍃</div><div class="flora-body"><div class="flora-layer-tag">Kanopi · Liana</div><div class="flora-card-name">Liana Kayu</div><div class="flora-card-latin">Bauhinia & Entada spp.</div><div class="flora-card-desc">Tanaman merambat berkayu yang menghubungkan pohon-pohon hutan sebagai jembatan bagi primata. Beberapa spesies mengandung air bersih yang bisa diminum langsung dari potongan batangnya.</div></div></div>
      <div class="flora-card"><div class="flora-top" style="background:linear-gradient(135deg,#1E1408,#342410);">🌰</div><div class="flora-body"><div class="flora-layer-tag">Emergent</div><div class="flora-card-name">Pohon Ulin</div><div class="flora-card-latin">Eusideroxylon zwageri</div><div class="flora-card-desc">Kayu besi Kalimantan, kayu terkeras dan terberat tropis Indonesia. Bertahan ratusan tahun sebagai bahan bangunan tanpa dicat. Kini dilindungi karena eksploitasi masif.</div></div></div>
      <div class="flora-card"><div class="flora-top" style="background:linear-gradient(135deg,#081810,#104028);">🎍</div><div class="flora-body"><div class="flora-layer-tag">Understory</div><div class="flora-card-name">Bambu Petung</div><div class="flora-card-latin">Dendrocalamus asper</div><div class="flora-card-desc">Bambu terbesar Asia Tenggara, diameter batang mencapai 20 cm. Tumbuh 30 cm per hari. Bahan konstruksi, pangan (rebung), dan bahan bakar vital bagi komunitas di Jawa, Bali, dan Nusa Tenggara.</div></div></div>
    </div>
  </div>
</section>

<!-- FAUNA -->
<section class="fauna-section">
  <div style="max-width:1100px;margin:0 auto;">
    <p class="section-tag">Satwa Liar</p>
    <h2 class="section-heading">Fauna <em>Hutan Tropis</em></h2>
    <div class="green-rule"></div>
    <div class="fauna-tabs">
      <button class="f-tab active" onclick="switchTab('mamalia',this)">🦁 Mamalia</button>
      <button class="f-tab" onclick="switchTab('burung',this)">🦜 Burung</button>
      <button class="f-tab" onclick="switchTab('reptil',this)">🐍 Reptil & Amfibi</button>
      <button class="f-tab" onclick="switchTab('serangga',this)">🦋 Serangga</button>
    </div>
    <div class="f-panel active" id="fp-mamalia">
      <div class="f-card"><div class="f-emoji">🦧</div><div><div class="f-name">Orangutan</div><span class="f-status scr">Kritis</span><div class="f-fact">Primata Asia tercerdas, 97% DNA identik manusia. Membangun sarang baru setiap malam. Hanya ditemukan di Kalimantan dan Sumatera.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐯</div><div><div class="f-name">Harimau Sumatera</div><span class="f-status scr">Kritis</span><div class="f-fact">Harimau terkecil dunia, predator puncak hutan Sumatera. Diperkirakan &lt;400 ekor liar tersisa. Satu-satunya harimau asli Indonesia.</div></div></div>
      <div class="f-card"><div class="f-emoji">🦏</div><div><div class="f-name">Badak Sumatera</div><span class="f-status scr">Kritis</span><div class="f-fact">Badak berbulu satu-satunya yang masih hidup. &lt;80 ekor tersisa. Herbivora penjelajah hutan lebat Sumatera dan dahulu Kalimantan.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐘</div><div><div class="f-name">Gajah Kalimantan</div><span class="f-status sen">Terancam</span><div class="f-fact">Subspesies gajah Asia terkecil dan paling jinak. Populasi sekitar 1.500 ekor di hutan Sabah dan Kalimantan Utara.</div></div></div>
      <div class="f-card"><div class="f-emoji">🦦</div><div><div class="f-name">Tapir Malaya</div><span class="f-status sen">Terancam</span><div class="f-fact">Pola hitam-putih sebagai kamuflase di bawah cahaya bulan. Penyebar benih pohon-pohon besar hutan Sumatera.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐒</div><div><div class="f-name">Owa Jawa</div><span class="f-status sen">Terancam</span><div class="f-fact">Primata monogami sejati endemik Jawa. Nyanyian duet jantan-betina bergema setiap subuh menandai teritorinya.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐆</div><div><div class="f-name">Macan Dahan</div><span class="f-status svu">Rentan</span><div class="f-fact">Macan dengan taring terpanjang relatif terhadap ukuran tubuh. Pemanjat ahli di hutan Kalimantan, Sumatera, dan Jawa.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐻</div><div><div class="f-name">Beruang Madu</div><span class="f-status svu">Rentan</span><div class="f-fact">Beruang terkecil di dunia. Endemik Asia Tenggara. Lidah panjang untuk menjilat madu dan rayap dari celah pohon hutan Kalimantan.</div></div></div>
    </div>
    <div class="f-panel" id="fp-burung">
      <div class="f-card"><div class="f-emoji">🐦</div><div><div class="f-name">Rangkong Badak</div><span class="f-status svu">Rentan</span><div class="f-fact">Simbol budaya Kalimantan dan Dayak. Casque keratin di kepala. Peran vital menyebarkan biji pohon-pohon besar hutan.</div></div></div>
      <div class="f-card"><div class="f-emoji">🦤</div><div><div class="f-name">Cendrawasih</div><span class="f-status slc">Aman</span><div class="f-fact">Papua memiliki 42 dari 45 spesies di dunia. Bulu jantan berevolusi ekstrem untuk menarik betina yang sangat selektif. Simbol Papua.</div></div></div>
      <div class="f-card"><div class="f-emoji">🦅</div><div><div class="f-name">Elang Jawa</div><span class="f-status sen">Terancam</span><div class="f-fact">Elang endemik Jawa, inspirasi Garuda Pancasila. Predator puncak hutan pegunungan Jawa. Populasi &lt;600 pasang tersisa.</div></div></div>
      <div class="f-card"><div class="f-emoji">🦚</div><div><div class="f-name">Merak Hijau</div><span class="f-status sen">Terancam</span><div class="f-fact">Asli Indonesia, berbeda dari merak India. Jantan membentangkan ekor hingga 2,5 m. Dilindungi di hutan Jawa dan Bali.</div></div></div>
      <div class="f-card"><div class="f-emoji">🦜</div><div><div class="f-name">Kakatua Jambul Kuning</div><span class="f-status scr">Kritis</span><div class="f-fact">Endemik Maluku dan Sulawesi. Target perdagangan ilegal utama. Populasi alam merosot 90% dalam 20 tahun terakhir.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐦‍⬛</div><div><div class="f-name">Jalak Bali</div><span class="f-status scr">Kritis</span><div class="f-fact">Endemik Bali Barat, salah satu burung paling terancam di dunia. Program penangkaran telah memulihkan populasi dari 6 ekor menjadi ratusan ekor.</div></div></div>
    </div>
    <div class="f-panel" id="fp-reptil">
      <div class="f-card"><div class="f-emoji">🦎</div><div><div class="f-name">Komodo</div><span class="f-status sen">Terancam</span><div class="f-fact">Kadal terbesar dunia, endemik NTT. Warisan reptil purba. Dapat mendeteksi mangsa dari 9 km. Racun mencegah pembekuan darah.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐊</div><div><div class="f-name">Buaya Muara</div><span class="f-status svu">Rentan</span><div class="f-fact">Reptil terbesar dunia, penjaga muara hutan tropis Indonesia. Gigitan terkuat di dunia hewan — mendekati 16.460 N.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐍</div><div><div class="f-name">Sanca Kembang</div><span class="f-status slc">Aman</span><div class="f-fact">Ular terpanjang dunia (rekor 7,67 m). Endemik Asia Tenggara dan Indonesia. Pemburu nokturnal di sungai hutan Kalimantan.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐸</div><div><div class="f-name">Katak Pohon Wallace</div><span class="f-status slc">Aman</span><div class="f-fact">Dinamai Alfred Russel Wallace. Selaput jari lebar untuk melayang dari pohon ke pohon. Endemik hutan Kalimantan.</div></div></div>
      <div class="f-card"><div class="f-emoji">🦎</div><div><div class="f-name">Biawak Air</div><span class="f-status slc">Aman</span><div class="f-fact">Monitor terbesar kedua di Indonesia setelah Komodo. Perenang handal di sungai hutan. Pemakan bangkai penting dalam ekosistem.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐢</div><div><div class="f-name">Penyu Belimbing</div><span class="f-status scr">Kritis</span><div class="f-fact">Reptil laut terbesar, bersarang di pantai Papua dan Maluku. Bermigrasi ribuan km. Populasi global turun 97% dalam 60 tahun.</div></div></div>
    </div>
    <div class="f-panel" id="fp-serangga">
      <div class="f-card"><div class="f-emoji">🦋</div><div><div class="f-name">Kupu Sayap Burung</div><span class="f-status svu">Rentan</span><div class="f-fact">Ornithoptera (kupu sayap burung) Papua adalah kupu terbesar di dunia, rentang hingga 28 cm. Dilindungi penuh di Indonesia.</div></div></div>
      <div class="f-card"><div class="f-emoji">🪲</div><div><div class="f-name">Kumbang Tanduk Atlas</div><span class="f-status slc">Aman</span><div class="f-fact">Dynastes atlas, kumbang bertanduk paling mencolok Asia Tenggara. Larva berkembang dalam kayu busuk hutan Jawa dan Sumatera.</div></div></div>
      <div class="f-card"><div class="f-emoji">🐜</div><div><div class="f-name">Semut Rangrang</div><span class="f-status slc">Aman</span><div class="f-fact">Oecophylla smaragdina — membangun sarang dari daun yang dijahit dengan sutra larva. Digunakan petani tradisional sebagai pestisida alami.</div></div></div>
      <div class="f-card"><div class="f-emoji">✨</div><div><div class="f-name">Kunang-kunang Sinkron</div><span class="f-status slc">Aman</span><div class="f-fact">Ribuan kunang-kunang berkedip sinkron di pohon bakau Kalimantan dan Sulawesi — fenomena yang hanya ada di beberapa tempat di dunia.</div></div></div>
      <div class="f-card"><div class="f-emoji">🕷️</div><div><div class="f-name">Laba-laba Nephila</div><span class="f-status slc">Aman</span><div class="f-fact">Membangun jaring terbesar di dunia (hingga 2 m). Sutra Nephila 5× lebih kuat dari baja. Jantan sebesar kuku jempol; betina sebesar telapak tangan.</div></div></div>
      <div class="f-card"><div class="f-emoji">🦟</div><div><div class="f-name">Capung Raja Hutan</div><span class="f-status slc">Aman</span><div class="f-fact">Indikator kualitas air bersih sungai hutan. Keberadaan mereka menandai ekosistem riparian yang sehat. Predator jentik nyamuk alami.</div></div></div>
    </div>
  </div>
</section>

<!-- DATA -->
<section class="data-section">
  <div style="max-width:1100px;margin:0 auto;">
    <p class="section-tag" style="color:var(--mid);">Parameter Ekosistem</p>
    <h2 class="section-heading heading-dark">Data <em>Iklim & Kondisi</em></h2>
    <div class="mid-rule"></div>
    <div class="biome-compare" id="compareSection">
      <div class="compare-card" style="border-top:3px solid var(--leaf);">
        <div class="cc-title">Kondisi Atmosfer</div>
        <div class="metric-row"><div class="metric-label">Curah Hujan</div><div class="metric-track"><div class="metric-fill" data-w="92%" style="background:var(--river);"></div></div><div class="metric-val">2500 mm</div></div>
        <div class="metric-row"><div class="metric-label">Kelembapan</div><div class="metric-track"><div class="metric-fill" data-w="85%" style="background:var(--sky);"></div></div><div class="metric-val">77–88%</div></div>
        <div class="metric-row"><div class="metric-label">Suhu Rata-rata</div><div class="metric-track"><div class="metric-fill" data-w="62%" style="background:var(--amber);"></div></div><div class="metric-val">27°C</div></div>
        <div class="metric-row"><div class="metric-label">Variasi Suhu</div><div class="metric-track"><div class="metric-fill" data-w="15%" style="background:var(--rust);"></div></div><div class="metric-val">±3°C</div></div>
      </div>
      <div class="compare-card" style="border-top:3px solid var(--mid);">
        <div class="cc-title">Tutupan Vegetasi</div>
        <div class="metric-row"><div class="metric-label">Kanopi Tertutup</div><div class="metric-track"><div class="metric-fill" data-w="95%" style="background:var(--leaf);"></div></div><div class="metric-val">~95%</div></div>
        <div class="metric-row"><div class="metric-label">Kepadatan Pohon</div><div class="metric-track"><div class="metric-fill" data-w="88%" style="background:var(--mid);"></div></div><div class="metric-val">Sangat Tinggi</div></div>
        <div class="metric-row"><div class="metric-label">Epifit</div><div class="metric-track"><div class="metric-fill" data-w="75%" style="background:var(--lime);"></div></div><div class="metric-val">Melimpah</div></div>
        <div class="metric-row"><div class="metric-label">Liana & Panjat</div><div class="metric-track"><div class="metric-fill" data-w="70%" style="background:var(--bright);"></div></div><div class="metric-val">Tinggi</div></div>
      </div>
      <div class="compare-card" style="border-top:3px solid var(--amber);">
        <div class="cc-title">Keanekaragaman Hayati</div>
        <div class="metric-row"><div class="metric-label">Spesies Pohon</div><div class="metric-track"><div class="metric-fill" data-w="97%" style="background:var(--mid);"></div></div><div class="metric-val">400+/ha</div></div>
        <div class="metric-row"><div class="metric-label">Spesies Serangga</div><div class="metric-track"><div class="metric-fill" data-w="99%" style="background:var(--lime);"></div></div><div class="metric-val">Jutaan</div></div>
        <div class="metric-row"><div class="metric-label">Spesies Burung</div><div class="metric-track"><div class="metric-fill" data-w="80%" style="background:var(--sky);"></div></div><div class="metric-val">1300+</div></div>
        <div class="metric-row"><div class="metric-label">Endemisitas</div><div class="metric-track"><div class="metric-fill" data-w="90%" style="background:var(--gold);"></div></div><div class="metric-val">Sangat Tinggi</div></div>
      </div>
    </div>
  </div>
</section>

<!-- INDONESIA LOCATIONS -->
<section class="indonesia-section">
  <div style="max-width:1100px;margin:0 auto;">
    <div class="indo-intro">
      <p class="section-tag">Hutan Hujan Indonesia</p>
      <h2 class="section-heading">Lokasi di <em>Indonesia</em></h2>
      <div class="green-rule"></div>
      <p>Indonesia adalah negara megadiversitas ketiga di dunia, memiliki 10% hutan hujan tropis global. Tersebar dari Sumatera hingga Papua, hutan-hutan Indonesia menyimpan spesies endemik yang tidak ditemukan di mana pun di Bumi.</p>
    </div>
    <div class="indo-grid">

      <!-- Kalimantan -->
      <div class="indo-card">
        <div class="indo-island-num">01</div>
        <div class="indo-card-top">
          <div class="indo-flag-row">
            <span class="indo-icon">🌳</span>
            <div>
              <div class="indo-name">Kalimantan</div>
              <div class="indo-region">Pulau Terbesar Ketiga Dunia</div>
            </div>
          </div>
          <div class="indo-desc">Rumah hutan hujan tropis tertua di dunia (140 juta tahun). Lebih dari 15.000 spesies tumbuhan vaskular, separuhnya endemik. Sungai Mahakam dan Kapuas menjadi arteri kehidupan ekosistem hutan dataran rendah dan gambut.</div>
          <div class="indo-highlight">Kawasan Heart of Borneo seluas 22 juta hektar — salah satu kawasan konservasi terbesar Asia.</div>
        </div>
        <div class="indo-tags">
          <span class="indo-tag">Orangutan</span>
          <span class="indo-tag">Hutan Gambut</span>
          <span class="indo-tag">Ulin & Meranti</span>
          <span class="indo-tag">Bekantan</span>
        </div>
        <div class="indo-stats-row">
          <div class="indo-stat"><div class="indo-stat-num">540K</div><div class="indo-stat-label">km² hutan</div></div>
          <div class="indo-stat"><div class="indo-stat-num">15K+</div><div class="indo-stat-label">spesies flora</div></div>
          <div class="indo-stat"><div class="indo-stat-num">221</div><div class="indo-stat-label">spesies mamalia</div></div>
        </div>
      </div>

      <!-- Sumatera -->
      <div class="indo-card">
        <div class="indo-island-num">02</div>
        <div class="indo-card-top">
          <div class="indo-flag-row">
            <span class="indo-icon">🐯</span>
            <div>
              <div class="indo-name">Sumatera</div>
              <div class="indo-region">Sunda Besar · Zona Wallacea</div>
            </div>
          </div>
          <div class="indo-desc">Salah satu 25 hotspot biodiversitas kritis dunia. Satu-satunya tempat orangutan, harimau, gajah, dan badak hidup berdampingan dalam satu ekosistem. Hutan Leuser seluas 2,6 juta hektar adalah kawasan ekosistem terlengkap Asia Tenggara.</div>
          <div class="indo-highlight">TN Gunung Leuser adalah satu dari hanya tiga tempat di dunia tempat orangutan hidup liar di alam bebas.</div>
        </div>
        <div class="indo-tags">
          <span class="indo-tag">Harimau Sumatera</span>
          <span class="indo-tag">Rafflesia</span>
          <span class="indo-tag">Danau Toba</span>
          <span class="indo-tag">Hutan Leuser</span>
        </div>
        <div class="indo-stats-row">
          <div class="indo-stat"><div class="indo-stat-num">475K</div><div class="indo-stat-label">km² hutan</div></div>
          <div class="indo-stat"><div class="indo-stat-num">10K+</div><div class="indo-stat-label">spesies flora</div></div>
          <div class="indo-stat"><div class="indo-stat-num">201</div><div class="indo-stat-label">spesies mamalia</div></div>
        </div>
      </div>

      <!-- Papua -->
      <div class="indo-card">
        <div class="indo-island-num">03</div>
        <div class="indo-card-top">
          <div class="indo-flag-row">
            <span class="indo-icon">🦤</span>
            <div>
              <div class="indo-name">Papua</div>
              <div class="indo-region">Australasia · Paling Terjaga</div>
            </div>
          </div>
          <div class="indo-desc">Hutan Papua adalah salah satu yang paling tidak terjamah di dunia. Lebih dari 20.000 spesies tumbuhan, ribuan masih belum terdokumentasi. Pegunungan Jayawijaya menyimpan padang salju tropis satu-satunya di Indonesia.</div>
          <div class="indo-highlight">Papua menyimpan 42 dari 45 spesies cendrawasih di dunia — "surga burung" yang sesungguhnya.</div>
        </div>
        <div class="indo-tags">
          <span class="indo-tag">Cendrawasih</span>
          <span class="indo-tag">Hutan Mangrove</span>
          <span class="indo-tag">Pegunungan Foja</span>
          <span class="indo-tag">Kangguru Pohon</span>
        </div>
        <div class="indo-stats-row">
          <div class="indo-stat"><div class="indo-stat-num">330K</div><div class="indo-stat-label">km² hutan</div></div>
          <div class="indo-stat"><div class="indo-stat-num">20K+</div><div class="indo-stat-label">spesies flora</div></div>
          <div class="indo-stat"><div class="indo-stat-num">164</div><div class="indo-stat-label">spesies mamalia</div></div>
        </div>
      </div>

      <!-- Sulawesi -->
      <div class="indo-card">
        <div class="indo-island-num">04</div>
        <div class="indo-card-top">
          <div class="indo-flag-row">
            <span class="indo-icon">🦌</span>
            <div>
              <div class="indo-name">Sulawesi</div>
              <div class="indo-region">Kawasan Wallacea · Endemisme Tinggi</div>
            </div>
          </div>
          <div class="indo-desc">Terletak tepat di Garis Wallace, Sulawesi memiliki fauna unik yang berbeda dari Asia maupun Australia. Hampir 98% mamalia darat Sulawesi bersifat endemik. Hutan pegunungan Lore Lindu dan Bogani Nani menjadi benteng keanekaragaman hayati.</div>
          <div class="indo-highlight">Anoa, kerbau kerdil terkecil di dunia, hanya hidup di hutan Sulawesi — tidak ditemukan di tempat lain.</div>
        </div>
        <div class="indo-tags">
          <span class="indo-tag">Anoa</span>
          <span class="indo-tag">Babirusa</span>
          <span class="indo-tag">Maleo</span>
          <span class="indo-tag">Garis Wallace</span>
        </div>
        <div class="indo-stats-row">
          <div class="indo-stat"><div class="indo-stat-num">98K</div><div class="indo-stat-label">km² hutan</div></div>
          <div class="indo-stat"><div class="indo-stat-num">5.2K+</div><div class="indo-stat-label">spesies flora</div></div>
          <div class="indo-stat"><div class="indo-stat-num">127</div><div class="indo-stat-label">spesies mamalia</div></div>
        </div>
      </div>

      <!-- Jawa -->
      <div class="indo-card">
        <div class="indo-island-num">05</div>
        <div class="indo-card-top">
          <div class="indo-flag-row">
            <span class="indo-icon">🌋</span>
            <div>
              <div class="indo-name">Jawa</div>
              <div class="indo-region">Hutan Tersisa yang Kritis</div>
            </div>
          </div>
          <div class="indo-desc">Hanya &lt;7% tutupan hutan asli yang tersisa di Jawa akibat kepadatan penduduk tertinggi di dunia. Namun sisa-sisa hutan pegunungan di kawasan TN Halimun-Salak, Ujung Kulon, dan Baluran menyimpan spesies endemik paling terancam.</div>
          <div class="indo-highlight">Badak Jawa (Rhinoceros sondaicus) — populasi liar terakhir hanya &lt;80 ekor di TN Ujung Kulon, Banten.</div>
        </div>
        <div class="indo-tags">
          <span class="indo-tag">Badak Jawa</span>
          <span class="indo-tag">Elang Jawa</span>
          <span class="indo-tag">Owa Jawa</span>
          <span class="indo-tag">Ujung Kulon</span>
        </div>
        <div class="indo-stats-row">
          <div class="indo-stat"><div class="indo-stat-num">9.4K</div><div class="indo-stat-label">km² hutan</div></div>
          <div class="indo-stat"><div class="indo-stat-num">4K+</div><div class="indo-stat-label">spesies flora</div></div>
          <div class="indo-stat"><div class="indo-stat-num">124</div><div class="indo-stat-label">spesies mamalia</div></div>
        </div>
      </div>

      <!-- Maluku & NTT -->
      <div class="indo-card">
        <div class="indo-island-num">06</div>
        <div class="indo-card-top">
          <div class="indo-flag-row">
            <span class="indo-icon">🏝️</span>
            <div>
              <div class="indo-name">Maluku & NTT</div>
              <div class="indo-region">Kepulauan Rempah & Komodo</div>
            </div>
          </div>
          <div class="indo-desc">Maluku adalah "Kepulauan Rempah" bersejarah — pala, cengkeh, dan kayu manis asli dari sini. NTT adalah rumah Komodo, kadal terbesar dunia. Hutan musim dan savana tropis membentuk ekosistem unik yang berbeda dari hutan hujan tropis basah.</div>
          <div class="indo-highlight">Pulau Banda, Maluku — satu-satunya sumber pala (Myristica fragrans) asli di dunia, penyebab perang rempah abad ke-17.</div>
        </div>
        <div class="indo-tags">
          <span class="indo-tag">Komodo</span>
          <span class="indo-tag">Pala & Cengkeh</span>
          <span class="indo-tag">Kakatua Maluku</span>
          <span class="indo-tag">Hutan Musim</span>
        </div>
        <div class="indo-stats-row">
          <div class="indo-stat"><div class="indo-stat-num">5.7K</div><div class="indo-stat-label">km² hutan</div></div>
          <div class="indo-stat"><div class="indo-stat-num">3K+</div><div class="indo-stat-label">spesies flora</div></div>
          <div class="indo-stat"><div class="indo-stat-num">98</div><div class="indo-stat-label">spesies burung endemik</div></div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- SUMBER DAYA ALAM -->
<section class="sda-section">
  <div style="max-width:1100px;margin:0 auto;">
    <div class="sda-intro">
      <p class="section-tag" style="color:var(--mid);">Manfaat Sumber Daya Alam</p>
      <h2 class="section-heading heading-dark">Kekayaan <em>dari Hutan</em></h2>
      <div class="mid-rule"></div>
      <p>Hutan hujan tropis Indonesia bukan sekadar ekosistem — ia adalah gudang farmasi, dapur pangan, pabrik material, dan pelindung iklim paling canggih yang pernah ada. Dari akar tanaman obat hingga gas oksigen yang kita hirup, hutan memberi tanpa henti.</p>
    </div>

    <div class="sda-categories">
      <div class="sda-cat-tab active" onclick="switchSDA('pangan',this)">
        <span class="sda-cat-emoji">🍃</span>
        <div class="sda-cat-name">Pangan & Rempah</div>
        <div class="sda-cat-sub">Biodiversitas kuliner</div>
      </div>
      <div class="sda-cat-tab" onclick="switchSDA('kayu',this)">
        <span class="sda-cat-emoji">🌲</span>
        <div class="sda-cat-name">Kayu & Material</div>
        <div class="sda-cat-sub">Konstruksi & kerajinan</div>
      </div>
      <div class="sda-cat-tab" onclick="switchSDA('obat',this)">
        <span class="sda-cat-emoji">🌿</span>
        <div class="sda-cat-name">Tanaman Obat</div>
        <div class="sda-cat-sub">Farmasi & jamu</div>
      </div>
      <div class="sda-cat-tab" onclick="switchSDA('iklim',this)">
        <span class="sda-cat-emoji">🌍</span>
        <div class="sda-cat-name">Jasa Ekosistem</div>
        <div class="sda-cat-sub">Iklim & air bersih</div>
      </div>
    </div>

    <div class="sda-panels">
      <!-- PANGAN -->
      <div class="sda-panel active" id="sdap-pangan">
        <div class="sda-panel-inner">
          <div class="sda-panel-header">
            <h3>🍃 Pangan & Rempah Hutan Tropis</h3>
            <p>Indonesia adalah pusat keragaman genetik pangan dunia. Lebih dari 400 jenis buah dimakan secara lokal, banyak di antaranya belum pernah dikenal dunia luar. Rempah Indonesia pernah menggerakkan perang dan perdagangan global.</p>
          </div>
          <div class="sda-panel-grid">
            <div class="sda-item">
              <span class="sda-item-icon">🌰</span>
              <div class="sda-item-name">Durian Hutan</div>
              <div class="sda-item-desc">Lebih dari 30 spesies durian liar di Kalimantan. Sumber pangan penting orangutan dan babi hutan. Beberapa spesies liar lebih aromatik dari durian budidaya.</div>
              <div class="sda-item-value">Nilai: Pangan · Plasma Nutfah</div>
              <div class="sda-item-loc">📍 Kalimantan, Sumatera</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🌶️</span>
              <div class="sda-item-name">Cengkeh & Pala</div>
              <div class="sda-item-desc">Maluku adalah satu-satunya tempat asal cengkeh dan pala di dunia. Komoditas yang memicu era penjelajahan Eropa dan perang rempah abad ke-17. Kini bernilai triliunan rupiah per tahun.</div>
              <div class="sda-item-value">Ekspor: >Rp 30 triliun/tahun</div>
              <div class="sda-item-loc">📍 Maluku, Sulawesi</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🌴</span>
              <div class="sda-item-name">Sagu</div>
              <div class="sda-item-desc">Pohon sagu (Metroxylon sagu) menghasilkan 300 kg tepung dari satu batang. Sumber karbohidrat utama masyarakat Papua dan Maluku selama ribuan tahun. Lebih efisien air dibanding padi.</div>
              <div class="sda-item-value">Nilai: Ketahanan Pangan Lokal</div>
              <div class="sda-item-loc">📍 Papua, Maluku, Kalimantan</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🍄</span>
              <div class="sda-item-name">Jamur Hutan & Ulat Sagu</div>
              <div class="sda-item-desc">Ribuan spesies jamur edibel dan ulat sagu (larva Rhynchophorus ferrugineus) menjadi sumber protein penting masyarakat adat. Potensi ekonomi besar yang belum tergarap.</div>
              <div class="sda-item-value">Nilai: Pangan Lokal · Protein</div>
              <div class="sda-item-loc">📍 Papua, Kalimantan, Sulawesi</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🎋</span>
              <div class="sda-item-name">Rebung Bambu</div>
              <div class="sda-item-desc">Tunas bambu muda sebagai sayuran sumber serat dan antioksidan. Bambu Petung dan Betung dominan di pasar. Budaya masak rebung kuat di Jawa, Sulawesi, dan Kalimantan.</div>
              <div class="sda-item-value">Nilai: Pangan Lokal · Rendah Kalori</div>
              <div class="sda-item-loc">📍 Jawa, Sulawesi, Kalimantan</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">☕</span>
              <div class="sda-item-name">Kopi Liar & Cokelat Hutan</div>
              <div class="sda-item-desc">Kopi Liberica tumbuh liar di hutan Kalimantan. Kakao (Theobroma cacao) tumbuh di understory hutan. Varietas liar menjadi plasma nutfah penting untuk pemuliaan kopi premium dunia.</div>
              <div class="sda-item-value">Nilai: Plasma Nutfah · Komoditas</div>
              <div class="sda-item-loc">📍 Kalimantan, Sulawesi, Papua</div>
            </div>
          </div>
        </div>
      </div>

      <!-- KAYU -->
      <div class="sda-panel" id="sdap-kayu">
        <div class="sda-panel-inner">
          <div class="sda-panel-header">
            <h3>🌲 Kayu & Material dari Hutan</h3>
            <p>Indonesia memiliki spesies kayu komersial dan material hayati terlengkap di dunia. Dari kayu terkeras hingga serat terkuat, hutan tropis menyediakan material alami yang tak tertandingi industri.</p>
          </div>
          <div class="sda-panel-grid">
            <div class="sda-item">
              <span class="sda-item-icon">🪵</span>
              <div class="sda-item-name">Ulin (Kayu Besi)</div>
              <div class="sda-item-desc">Eusideroxylon zwageri — kayu terkeras tropis Indonesia, tahan air laut dan rayap. Bertahan ratusan tahun. Dulunya andalan konstruksi jembatan dan rumah adat Kalimantan. Kini dilindungi ketat.</div>
              <div class="sda-item-value">Nilai: Material Premium Langka</div>
              <div class="sda-item-loc">📍 Kalimantan Timur, Kalimantan Selatan</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🎍</span>
              <div class="sda-item-name">Rotan</div>
              <div class="sda-item-desc">Indonesia penghasil 80% pasokan rotan dunia senilai $5 miliar/tahun. Fleksibel, kuat, dan ramah lingkungan. Digunakan sebagai furnitur, kerajinan, konstruksi ringan, dan bahan olahraga tradisional (sepak takraw).</div>
              <div class="sda-item-value">Ekspor: $600 juta/tahun</div>
              <div class="sda-item-loc">📍 Kalimantan, Sumatera, Sulawesi</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🏗️</span>
              <div class="sda-item-name">Bambu Konstruksi</div>
              <div class="sda-item-desc">Bambu Petung 3× lebih kuat dari kayu biasa dan tumbuh 30× lebih cepat dari pohon kayu keras. Digunakan dalam konstruksi, scaffolding, bahan bangunan berkelanjutan, dan karbon negatif. Industri senilai $68 miliar global.</div>
              <div class="sda-item-value">Potensi: Material Masa Depan</div>
              <div class="sda-item-loc">📍 Jawa, Bali, Sulawesi, Kalimantan</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🛶</span>
              <div class="sda-item-name">Meranti & Kayu Komersial</div>
              <div class="sda-item-desc">Genus Shorea menghasilkan kayu ringan hingga berat berkualitas ekspor. Digunakan untuk kapal, furnitur, dan konstruksi bangunan. Nilai ekspor kayu olahan Indonesia mencapai $12 miliar per tahun.</div>
              <div class="sda-item-value">Ekspor: $12 miliar/tahun</div>
              <div class="sda-item-loc">📍 Kalimantan, Sumatera</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🧵</span>
              <div class="sda-item-name">Kulit Kayu & Serat Alam</div>
              <div class="sda-item-desc">Serat pohon aren, pandan hutan, dan kulit kayu digunakan sebagai bahan kain tradisional (tapa cloth) dan kerajinan. Masyarakat Dayak, Papua, dan Toraja memanfaatkannya sebagai material tekstil dan ritual selama ribuan tahun.</div>
              <div class="sda-item-value">Nilai: Budaya · Kerajinan Ekspor</div>
              <div class="sda-item-loc">📍 Kalimantan, Papua, Sulawesi</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🪨</span>
              <div class="sda-item-name">Damar & Getah Alam</div>
              <div class="sda-item-desc">Shorea jenis damar menghasilkan resin alami bernilai tinggi untuk industri cat, pernis, dan parfum. Indonesia adalah penghasil damar terbesar dunia. Penyadapan damar berkelanjutan dilakukan oleh masyarakat Krui, Lampung.</div>
              <div class="sda-item-value">Ekspor: >Rp 500 miliar/tahun</div>
              <div class="sda-item-loc">📍 Lampung, Sumatera Selatan</div>
            </div>
          </div>
        </div>
      </div>

      <!-- OBAT -->
      <div class="sda-panel" id="sdap-obat">
        <div class="sda-panel-inner">
          <div class="sda-panel-header">
            <h3>🌿 Tanaman Obat & Farmasi</h3>
            <p>Lebih dari 30.000 spesies tumbuhan obat tercatat dari hutan tropis Indonesia. Sekitar 25% obat modern berasal dari senyawa tanaman hutan. Jamu dan pengobatan tradisional Indonesia adalah sistem medis tertua yang masih aktif di dunia.</p>
          </div>
          <div class="sda-panel-grid">
            <div class="sda-item">
              <span class="sda-item-icon">🌱</span>
              <div class="sda-item-name">Pasak Bumi</div>
              <div class="sda-item-desc">Eurycoma longifolia — akar pohon hutan Kalimantan dan Sumatera yang mengandung eurycomanone. Digunakan sebagai tonik stamina pria dan antimalaria. Potensi pasar suplemen global senilai $200 juta.</div>
              <div class="sda-item-value">Nilai Farmasi: Sangat Tinggi</div>
              <div class="sda-item-loc">📍 Kalimantan, Sumatera</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🧪</span>
              <div class="sda-item-name">Kulit Manggis</div>
              <div class="sda-item-desc">Xanthone dari kulit manggis hutan adalah antioksidan 6× lebih kuat dari vitamin C. Penelitian menunjukkan potensi anti-kanker, anti-inflamasi, dan antibakteri. Indonesia penghasil manggis terbesar kedua dunia.</div>
              <div class="sda-item-value">Nilai: Suplemen · Riset Kanker</div>
              <div class="sda-item-loc">📍 Sumatera Barat, Kalimantan, Jawa</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🪴</span>
              <div class="sda-item-name">Temulawak & Rimpang Hutan</div>
              <div class="sda-item-desc">Curcuma xanthorrhiza endemik Jawa. Hepatoprotektor alami yang terbukti klinis melindungi liver. Bahan utama jamu tradisional dan kini diteliti sebagai antitumor. Nilai ekspor rimpang Indonesia Rp 2 triliun/tahun.</div>
              <div class="sda-item-value">Ekspor: Rp 2 triliun/tahun</div>
              <div class="sda-item-loc">📍 Jawa, Kalimantan, Sumatera</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🌺</span>
              <div class="sda-item-name">Bidara & Tanaman Antiseptik</div>
              <div class="sda-item-desc">Ratusan spesies tanaman hutan mengandung senyawa antibakteri dan antijamur alami. Masyarakat adat Dayak, Asmat, dan Toraja telah memanfaatkan "apotek hidup hutan" ini selama ribuan tahun tanpa kehilangan keseimbangan ekosistem.</div>
              <div class="sda-item-value">Nilai: Pengetahuan Tradisional</div>
              <div class="sda-item-loc">📍 Seluruh Indonesia</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">💊</span>
              <div class="sda-item-name">Biji Nyamplung</div>
              <div class="sda-item-desc">Calophyllum inophyllum — mengandung calophyllolide sebagai anti-HIV dan anti-tumor yang sedang diteliti. Minyaknya juga menjadi bahan bakar nabati (biofuel) yang menjanjikan. Tumbuh di pesisir hutan pantai tropis Indonesia.</div>
              <div class="sda-item-value">Nilai: Riset Farmasi Aktif</div>
              <div class="sda-item-loc">📍 Pesisir seluruh Indonesia</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🍃</span>
              <div class="sda-item-name">Sangkareho & Obat Endemik</div>
              <div class="sda-item-desc">Catharanthus roseus dan ribuan spesies hutan lain menghasilkan alkaloid untuk kemoterapi (vincristine, vinblastine). Lebih dari 70% obat antikanker berasal dari senyawa alami hutan tropis yang kini terancam punah.</div>
              <div class="sda-item-value">Nilai: Kemoterapi · Onkologi</div>
              <div class="sda-item-loc">📍 Kalimantan, Sulawesi, Papua</div>
            </div>
          </div>
        </div>
      </div>

      <!-- IKLIM -->
      <div class="sda-panel" id="sdap-iklim">
        <div class="sda-panel-inner">
          <div class="sda-panel-header">
            <h3>🌍 Jasa Ekosistem & Regulasi Iklim</h3>
            <p>Hutan Indonesia menyerap 2,4 miliar ton CO₂ per tahun — setara dengan menghapus emisi 500 juta mobil. Layanan ekosistem yang diberikan hutan bernilai lebih dari $2,5 triliun per tahun, namun tidak pernah masuk dalam PDB.</p>
          </div>
          <div class="sda-panel-grid">
            <div class="sda-item">
              <span class="sda-item-icon">💨</span>
              <div class="sda-item-name">Penyerapan Karbon</div>
              <div class="sda-item-desc">Satu hektar hutan tropis menyimpan 150–200 ton karbon dalam biomassa pohon. Hutan gambut Indonesia menyimpan karbon 3× lebih banyak dari hutan biasa. Program REDD+ menghasilkan kredit karbon bernilai miliaran dolar.</div>
              <div class="sda-item-value">Nilai: $50/ton CO₂ · Vital Global</div>
              <div class="sda-item-loc">📍 Kalimantan, Sumatera, Papua</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">💧</span>
              <div class="sda-item-name">Regulasi Siklus Air</div>
              <div class="sda-item-desc">Hutan hujan "menciptakan" curah hujannya sendiri — 50–80% hujan berasal dari transpirasi pohon hutan itu sendiri. Kanopi menyerap air hujan dan melepaskannya perlahan, mencegah banjir dan menjaga debit sungai sepanjang tahun.</div>
              <div class="sda-item-value">Nilai: Air Bersih 260 juta orang</div>
              <div class="sda-item-loc">📍 DAS Mahakam, Kapuas, Memberamo</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🌡️</span>
              <div class="sda-item-name">Pengatur Suhu Lokal</div>
              <div class="sda-item-desc">Kawasan berhutan 2–8°C lebih sejuk dari kawasan terbuka. Transpirasi hutan berfungsi seperti AC alami skala raksasa. Kota Bandung dan Bogor yang dikelilingi hutan pegunungan menikmati udara segar secara langsung.</div>
              <div class="sda-item-value">Nilai: Kenyamanan Hidup Perkotaan</div>
              <div class="sda-item-loc">📍 Jabar, Sumut, Sulteng</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🏔️</span>
              <div class="sda-item-name">Pencegah Longsor & Erosi</div>
              <div class="sda-item-desc">Akar pohon hutan mengikat tanah lereng dan mencegah longsor. Satu hektar hutan mencegah erosi 10–20 ton tanah per tahun. Deforestasi di Jawa dan Sumatera berkorelasi langsung dengan peningkatan bencana longsor dan banjir.</div>
              <div class="sda-item-value">Nilai: Mitigasi Bencana</div>
              <div class="sda-item-loc">📍 Jawa, Sumatera, Sulawesi</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🐝</span>
              <div class="sda-item-name">Polinasi & Ketahanan Pangan</div>
              <div class="sda-item-desc">75% tanaman pangan bergantung pada penyerbukan oleh serangga hutan. Lebah, kumbang, dan kupu-kupu hutan memastikan produksi buah dan biji. Nilai jasa polinasi untuk pertanian Indonesia diperkirakan Rp 50 triliun/tahun.</div>
              <div class="sda-item-value">Nilai: Rp 50 triliun/tahun (tani)</div>
              <div class="sda-item-loc">📍 Seluruh Indonesia</div>
            </div>
            <div class="sda-item">
              <span class="sda-item-icon">🌊</span>
              <div class="sda-item-name">Hutan Mangrove & Pesisir</div>
              <div class="sda-item-desc">Indonesia memiliki 37% mangrove dunia — penghasil "karbon biru" 5× lebih efisien dari hutan darat. Menjadi benteng penahan badai, nursery ikan, dan pelindung pantai dari abrasi. Nilai jasa mangrove $1,6 miliar/tahun.</div>
              <div class="sda-item-value">Nilai: $1,6 miliar/tahun</div>
              <div class="sda-item-loc">📍 Papua, Kalimantan, Sumatera, Riau</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- THREATS -->
<section class="threats-section">
  <div style="max-width:1100px;margin:0 auto;">
    <p class="section-tag" style="color:var(--rust);">Ancaman & Konservasi</p>
    <h2 class="section-heading">Bahaya yang <em style="color:var(--rust);">Mengancam</em></h2>
    <div class="rust-rule"></div>
    <div class="threat-grid">
      <div class="t-card"><span class="t-icon">🪚</span><div class="t-title">Deforestasi & Pembalakan</div><div class="t-text">Indonesia kehilangan 684.000 hektar hutan per tahun — setara hilangnya satu lapangan bola setiap 25 detik. Pembalakan ilegal mengancam integritas ekosistem yang terbentuk jutaan tahun.</div></div>
      <div class="t-card"><span class="t-icon">🔥</span><div class="t-title">Kebakaran Hutan & Gambut</div><div class="t-text">Kebakaran gambut Kalimantan dan Sumatera melepaskan karbon tersimpan ribuan tahun sekaligus. Kabut asap 2015 menyebabkan kerugian Rp 221 triliun dan mengancam kesehatan 40 juta orang.</div></div>
      <div class="t-card"><span class="t-icon">🌡️</span><div class="t-title">Perubahan Iklim</div><div class="t-text">Peningkatan suhu menggeser zona iklim hutan pegunungan. El Niño yang makin intens memanjangkan musim kering di hutan seharusnya tidak pernah kering, memicu kematian massal pohon.</div></div>
      <div class="t-card"><span class="t-icon">🌾</span><div class="t-title">Konversi Perkebunan</div><div class="t-text">Ekspansi sawit dan akasia menggantikan hutan heterogen. 12 juta hektar hutan primer Indonesia telah dikonversi menjadi perkebunan monokultur — menghancurkan habitat ribuan spesies endemik.</div></div>
      <div class="t-card"><span class="t-icon">🔫</span><div class="t-title">Perburuan & Perdagangan Liar</div><div class="t-text">Indonesia adalah pasar satwa liar terbesar di Asia. Orangutan, harimau, dan elang diperdagangkan secara daring. Perdagangan ilegal satwa liar senilai $23 miliar per tahun secara global.</div></div>
      <div class="t-card"><span class="t-icon">⛏️</span><div class="t-title">Pertambangan Ilegal</div><div class="t-text">Tambang emas ilegal mencemari Sungai Kapuas dan Mahakam dengan merkuri. Nikel di Sulawesi membuka hutan endemik Wallacea. Ribuan titik tambang tanpa izin tersebar di Kalimantan dan Papua.</div></div>
    </div>
  </div>
</section>

<!-- HOTSPOTS GLOBAL -->
<section class="hotspot-section">
  <div style="max-width:1100px;margin:0 auto;">
    <p class="section-tag">Persebaran Global</p>
    <h2 class="section-heading">Hotspot <em>Hutan Tropis</em></h2>
    <div class="green-rule"></div>
    <div class="hotspot-grid">
      <div class="hotspot-card"><div class="hotspot-num">01</div><div class="hotspot-flag">🇧🇷</div><div class="hotspot-name">Amazon</div><div class="hotspot-region">Amerika Selatan</div><div class="hotspot-desc">Hutan hujan terbesar Bumi. 5,5 juta km², rumah bagi 10% spesies di planet ini. Sungai Amazon mengalirkan 20% air tawar dunia ke laut.</div></div>
      <div class="hotspot-card"><div class="hotspot-num">02</div><div class="hotspot-flag">🇮🇩</div><div class="hotspot-name">Kalimantan</div><div class="hotspot-region">Asia Tenggara · Indonesia</div><div class="hotspot-desc">Pulau ketiga terbesar di dunia dengan hutan hujan tertua (140 juta tahun). Pusat biodiversitas Asia, habitat orangutan, proboscis, dan bekantan.</div></div>
      <div class="hotspot-card"><div class="hotspot-num">03</div><div class="hotspot-flag">🇨🇩</div><div class="hotspot-name">Kongo</div><div class="hotspot-region">Afrika Tengah</div><div class="hotspot-desc">Hutan hujan terbesar kedua dunia. Rumah gorila, bonobo, dan okapi. Lembah Kongo menjadi "paru-paru hijau" benua Afrika.</div></div>
      <div class="hotspot-card"><div class="hotspot-num">04</div><div class="hotspot-flag">🇮🇩</div><div class="hotspot-name">Papua</div><div class="hotspot-region">Australasia · Indonesia</div><div class="hotspot-desc">Salah satu kawasan paling tidak terjamah di dunia. Ribuan spesies belum teridentifikasi. Hutan pegunungan dengan fauna endemik luar biasa.</div></div>
      <div class="hotspot-card"><div class="hotspot-num">05</div><div class="hotspot-flag">🇮🇩</div><div class="hotspot-name">Sundaland</div><div class="hotspot-region">Sumatera · Indonesia</div><div class="hotspot-desc">Semenanjung Malaya dan Sumatera sebagai hotspot biodiversitas kritis. Harimau Sumatera, badak Sumatera, dan gajah Kalimantan hidup di sini.</div></div>
      <div class="hotspot-card"><div class="hotspot-num">06</div><div class="hotspot-flag">🇲🇬</div><div class="hotspot-name">Madagaskar</div><div class="hotspot-region">Afrika</div><div class="hotspot-desc">90% spesies tumbuhan dan hewannya endemik. Evolusi terisolasi selama 88 juta tahun menciptakan kehidupan yang benar-benar unik.</div></div>
    </div>
  </div>
</section>

<footer>
  <strong>Hutan Hujan Tropis Indonesia</strong> — Menutupi &lt;6% permukaan bumi, namun menjadi tempat tinggal lebih dari 50% spesies yang diketahui.<br>
  Indonesia memiliki 10% hutan hujan tropis dunia, 17% spesies burung global, dan 12% spesies mamalia dunia.<br>
  Setiap tahun, hutan tropis menyerap 2,4 miliar ton karbon — senjata terpenting dalam melawan krisis iklim.
</footer>

<script>
// Rain
(function(){
  var c=document.getElementById('rain');
  for(var i=0;i<130;i++){
    var d=document.createElement('div');
    d.className='raindrop';
    var left=Math.random()*112-6;
    var h=12+Math.random()*32;
    var dur=0.55+Math.random()*0.75;
    var delay=-Math.random()*4;
    d.style.cssText='left:'+left+'%;height:'+h+'px;animation-duration:'+dur+'s;animation-delay:'+delay+'s;opacity:'+(0.25+Math.random()*0.45);
    c.appendChild(d);
  }
})();

// Fireflies
(function(){
  var c=document.getElementById('fireflies');
  c.style.cssText='position:absolute;inset:0;z-index:3;pointer-events:none;';
  var colors=['#BBFF80','#AAFFCC','#EEFFAA','#88FFBB'];
  for(var i=0;i<32;i++){
    var f=document.createElement('div');
    f.className='firefly';
    f.style.cssText='left:'+(5+Math.random()*90)+'%;top:'+(20+Math.random()*68)+'%;animation-duration:'+(4+Math.random()*7)+'s,'+(1.5+Math.random()*2.5)+'s;animation-delay:'+(-Math.random()*9)+'s,'+(-Math.random()*3)+'s;background:'+colors[Math.floor(Math.random()*colors.length)]+';width:'+(2+Math.random()*2)+'px;height:'+(2+Math.random()*2)+'px;box-shadow:0 0 '+(5+Math.random()*7)+'px '+(3+Math.random()*4)+'px rgba(160,255,90,0.55);';
    c.appendChild(f);
  }
})();

// Fauna tabs
function switchTab(id,el){
  document.querySelectorAll('.f-tab').forEach(function(t){t.classList.remove('active')});
  document.querySelectorAll('.f-panel').forEach(function(p){p.classList.remove('active')});
  el.classList.add('active');
  document.getElementById('fp-'+id).classList.add('active');
}

// SDA tabs
function switchSDA(id,el){
  document.querySelectorAll('.sda-cat-tab').forEach(function(t){t.classList.remove('active')});
  document.querySelectorAll('.sda-panel').forEach(function(p){p.classList.remove('active')});
  el.classList.add('active');
  document.getElementById('sdap-'+id).classList.add('active');
}

// Animate metric bars
var fills=document.querySelectorAll('.metric-fill');
var obs=new IntersectionObserver(function(entries){
  entries.forEach(function(e){
    if(e.isIntersecting){
      fills.forEach(function(f){f.style.width=f.dataset.w});
      obs.disconnect();
    }
  });
},{threshold:0.3});
var cs=document.getElementById('compareSection');
if(cs)obs.observe(cs);
</script>
</body>
</html>
