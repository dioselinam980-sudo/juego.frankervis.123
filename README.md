<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>BIO-VILLAGE • ALDEA 1 & ALDEA 2</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;user-select:none;-webkit-user-select:none;touch-action:none}
html,body,#game-container{width:100%;height:100%;overflow:hidden;background:#0f172a;color:#f0f4f0;font-family:'Courier New',Courier,monospace}
#game-container{position:relative}
canvas{display:block;width:100%;height:100%}
#hud,#touch-controls{position:absolute;inset:0;pointer-events:none}
#hud{display:none;z-index:5}
#touch-controls{display:none;z-index:8}
.hud-panel{position:absolute;background:rgba(12,19,29,.88);border:1px solid #38bdf8;padding:6px 10px;box-shadow:0 4px 12px rgba(0,0,0,.65);border-radius:5px}

/* MINIMAPA */
#minimap-panel{top:8px;left:8px;width:94px;height:94px;padding:0;border-radius:50%;border:2px solid #38bdf8;background:radial-gradient(circle,rgba(10,24,38,.95) 0%,rgba(6,13,22,.98) 100%);overflow:hidden;z-index:6;box-shadow:0 0 14px rgba(56,189,248,.35),inset 0 0 10px rgba(0,0,0,.75)}
#minimap-canvas{width:100%;height:100%;border-radius:50%;display:block}
.radar-tag{position:absolute;font-size:7.5px;font-weight:bold;color:rgba(186,230,253,.8);pointer-events:none}
#radar-n{top:3px;left:50%;transform:translateX(-50%)}
#radar-s{bottom:2px;left:50%;transform:translateX(-50%)}
#radar-w{left:4px;top:50%;transform:translateY(-50%)}
#radar-e{right:4px;top:50%;transform:translateY(-50%)}

/* VIDA Y RPG */
#vitals{top:10px;left:108px;width:162px;padding:6px 9px;font-size:10px;border-radius:7px;border-color:#38bdf8;background:rgba(10,18,28,.9)}
.vitals-top{display:flex;justify-content:space-between;align-items:center;gap:4px}
.hp-bar-container{width:100%;height:10px;background:#09111c;border:1px solid #2b4c6b;margin-top:4px;border-radius:5px;overflow:hidden;padding:1px}
#hp-bar-fill{width:100%;height:100%;background:linear-gradient(90deg,#0284c7,#38bdf8);border-radius:3px;transition:width .2s,background .3s}
.ecg-container{width:100%;height:11px;background:#040a12;border:1px solid #1b3650;margin-top:4px;border-radius:3px;overflow:hidden}
#ecg-canvas{width:100%;height:100%}
#status-text{font-weight:bold;font-size:10px;letter-spacing:.5px}
.status-fine{color:#38bdf8}.status-caution{color:#facc15}.status-danger{color:#ef4444;animation:pulse 1s infinite}

#rpg-stats{top:72px;left:108px;width:162px;padding:4px 8px;font-size:9.5px;border-radius:6px}
.bar-bg{width:100%;height:5px;background:#1a1a1a;margin-top:3px;border-radius:2px}
#xp-bar{width:0%;height:100%;background:#38bdf8;transition:width .3s}

#story-toast{position:fixed;top:68px;left:50%;transform:translateX(-50%);max-width:min(540px,90vw);background:rgba(10,18,30,.96);border:1.5px solid #38bdf8;color:#e0f2fe;padding:8px 14px;border-radius:8px;font-size:11.5px;line-height:1.38;text-align:center;display:none;z-index:55;box-shadow:0 4px 18px rgba(0,0,0,.85)}
#boss-hud{position:absolute;top:118px;left:50%;transform:translateX(-50%);width:min(390px,80vw);background:rgba(28,8,34,.94);border:2px solid #c084fc;border-radius:6px;padding:6px 10px;display:none;z-index:12;box-shadow:0 0 18px rgba(192,132,252,.65)}
#boss-name{font-size:11px;font-weight:bold;color:#e9d5ff;letter-spacing:1px;display:flex;justify-content:space-between}
#boss-hp-bg{width:100%;height:10px;background:#1a0722;border:1px solid #7e22ce;margin-top:4px;border-radius:3px;overflow:hidden}
#boss-hp-fill{width:100%;height:100%;background:linear-gradient(90deg,#7e22ce,#c084fc,#f43f5e);transition:width .15s}
#wave-banner{position:absolute;top:145px;left:50%;transform:translateX(-50%);background:rgba(10,18,28,.94);border:2px solid #38bdf8;color:#38bdf8;padding:8px 18px;border-radius:8px;font-size:15px;font-weight:bold;letter-spacing:2px;display:none;z-index:20;text-align:center;box-shadow:0 0 20px rgba(56,189,248,.5)}
#cinematic-bars{position:fixed;inset:0;pointer-events:none;display:none;z-index:60}
.cine-bar-top,.cine-bar-bot{position:absolute;left:0;width:100%;height:12vh;background:#000}
.cine-bar-top{top:0}.cine-bar-bot{bottom:0;display:flex;justify-content:center;align-items:center}
#cine-caption{color:#38bdf8;font-size:clamp(12px,2.8vw,17px);font-weight:bold;letter-spacing:1.5px;text-align:center;padding:0 16px}
#pause-btn{position:fixed;top:10px;right:10px;width:52px;height:52px;background:rgba(10,18,28,.96);border:2px solid #38bdf8;border-radius:8px;color:#38bdf8;font-size:22px;font-weight:bold;display:none;justify-content:center;align-items:center;pointer-events:auto!important;cursor:pointer;z-index:95;touch-action:manipulation;box-shadow:0 3px 12px rgba(0,0,0,.8)}
#pause-btn:active{background:#38bdf8;color:#000;transform:scale(.92)}
#weapon-hud{top:10px;right:66px;text-align:right;min-width:155px;pointer-events:auto;cursor:pointer;z-index:12}
#weapon-name{font-size:12px;color:#7dd3fc;font-weight:bold;letter-spacing:.5px}
#weapon-cat{font-size:9px;color:#facc15;font-weight:bold}
#ammo-display{font-size:21px;font-weight:bold;color:#fff}#ammo-reserve{font-size:12px;color:#aaa}
#reload-indicator{color:#facc15;font-size:11px;font-weight:bold;display:none;margin-top:2px}
#crosshair{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:26px;height:26px;pointer-events:none;z-index:7;transition:transform .08s}
#crosshair::before,#crosshair::after{content:'';position:absolute;background:rgba(255,255,255,.92);box-shadow:0 0 3px #000}
#crosshair::before{top:12px;left:2px;width:22px;height:2px}#crosshair::after{left:12px;top:2px;width:2px;height:22px}
#crosshair-dot{position:absolute;top:10px;left:10px;width:6px;height:6px;background:#fff;border-radius:50%;border:1px solid #000}
#crosshair.locked #crosshair-dot{background:#ef4444;transform:scale(1.3)}
#crosshair.locked::before,#crosshair.locked::after{background:#ef4444}
#crosshair.hit-marker{transform:translate(-50%,-50%) scale(1.32)}
.dmg-popup{position:absolute;font-weight:bold;pointer-events:none;z-index:9;text-shadow:1px 1px 3px #000;animation:floatUp .65s ease-out forwards}
@keyframes floatUp{0%{opacity:1;transform:translate(-50%,0) scale(1.15)}100%{opacity:0;transform:translate(-50%,-38px) scale(.9)}}
#camera-touch-zone{position:absolute;top:0;right:0;width:65%;height:100%;pointer-events:auto}
.hud-draggable{position:absolute;pointer-events:auto}
.hud-draggable.editing{outline:2px dashed #facc15;background:rgba(250,204,21,.25)!important;z-index:40}
#ctrl-joystick{bottom:26px;left:26px;width:118px;height:118px;background:rgba(255,255,255,.12);border:2px solid rgba(255,255,255,.45);border-radius:50%;display:flex;justify-content:center;align-items:center}
#joystick-knob{width:46px;height:46px;background:radial-gradient(circle,rgba(255,255,255,.9),rgba(200,200,200,.65));border-radius:50%;box-shadow:0 2px 8px rgba(0,0,0,.5)}
#ctrl-shoot-left{bottom:160px;left:30px;width:56px;height:56px}#ctrl-medkit{bottom:164px;left:100px;width:50px;height:50px}
#ctrl-molotov{bottom:164px;left:156px;width:52px;height:52px;border-color:#fb923c}
#ctrl-shoot-right{bottom:40px;right:32px;width:78px;height:78px;background:rgba(220,38,38,.82)!important;border-color:#fca5a5!important}
#ctrl-jump{bottom:146px;right:24px;width:56px;height:56px}#ctrl-aim{bottom:146px;right:94px;width:56px;height:56px}
#ctrl-crouch{bottom:24px;right:124px;width:54px;height:54px}#ctrl-reload{top:76px;right:72px;width:48px;height:48px}#ctrl-switch{top:76px;right:128px;width:48px;height:48px}
#ctrl-pickup{bottom:218px;right:32px;width:auto;min-width:116px;height:48px;padding:0 14px;border-radius:24px;background:rgba(2,132,199,.92)!important;border:2px solid #7dd3fc!important;color:#fff;font-size:11px;display:none;box-shadow:0 0 14px rgba(56,189,248,.65);animation:pulseLoot 1.1s infinite}
@keyframes pulseLoot{0%,100%{transform:scale(1)}50%{transform:scale(1.05)}}
.ff-btn{border-radius:50%;background:rgba(12,19,29,.76);border:2px solid rgba(255,255,255,.58);color:#fff;font:bold 11px inherit;display:flex;flex-direction:column;justify-content:center;align-items:center;cursor:pointer;box-shadow:0 3px 10px rgba(0,0,0,.45)}
.ff-btn:active,.ff-btn.active{transform:scale(.92);background:rgba(56,189,248,.9);color:#050505;border-color:#fff}
.ff-btn span.sub{font-size:8.5px;opacity:.95;font-weight:normal}
.overlay-screen{position:absolute;inset:0;background:radial-gradient(circle,rgba(12,22,36,.95),rgba(5,9,16,.98));display:flex;flex-direction:column;justify-content:center;align-items:center;z-index:30;text-align:center;padding:16px}
h1{font-size:clamp(22px,5vw,40px);color:#38bdf8;text-shadow:0 0 18px rgba(56,189,248,.45);letter-spacing:3px;margin-bottom:8px}
.subtitle{color:#93c5fd;margin-bottom:14px;font-size:13px;letter-spacing:2px}
.village-pick{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;margin-bottom:14px}
button.menu-btn{background:#152232;color:#f0f4f0;border:1px solid #38bdf8;padding:11px 20px;font:14px inherit;cursor:pointer;letter-spacing:1.2px;transition:.2s;margin:4px;border-radius:5px}
button.menu-btn:hover,button.menu-btn:active,button.menu-btn.selected{background:#38bdf8;color:#050505;font-weight:bold}
#pause-modal{display:none;z-index:80}
.inv-box{background:#0b131e;border:2px solid #0284c7;padding:14px;width:620px;max-width:96vw;max-height:92vh;overflow-y:auto;touch-action:pan-y;-webkit-overflow-scrolling:touch;text-align:left;border-radius:8px}
.inv-header{display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #23354b;padding-bottom:8px;margin-bottom:10px;color:#38bdf8;font-size:14px}
.inv-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.inv-card{background:#111c2b;border:1px solid #243b55;padding:10px;border-radius:5px}
.inv-card h3{font-size:12.5px;color:#38bdf8;margin-bottom:6px;border-bottom:1px solid #1e334a;padding-bottom:4px}
.inv-card p{font-size:11px;color:#cbd5e1;margin-bottom:4px}

/* SCROLL EN TODO EL APARTADO DE AJUSTES */
.settings-scroll-body{max-height:210px;overflow-y:auto;touch-action:pan-y;-webkit-overflow-scrolling:touch;padding-right:4px}
.settings-scroll-body::-webkit-scrollbar{width:5px}
.settings-scroll-body::-webkit-scrollbar-track{background:#08101a;border-radius:4px}
.settings-scroll-body::-webkit-scrollbar-thumb{background:#38bdf8;border-radius:4px}

.settings-scroll-box{margin-top:6px;background:#0b1420;border:1px solid #1e3a5f;border-radius:5px;padding:6px 8px;max-height:76px;overflow-y:auto;touch-action:pan-y;-webkit-overflow-scrolling:touch;font-size:10px;color:#cbd5e1;line-height:1.45}
.settings-scroll-box::-webkit-scrollbar{width:4px}
.settings-scroll-box::-webkit-scrollbar-thumb{background:#38bdf8;border-radius:3px}
.settings-scroll-title{font-weight:bold;color:#7dd3fc;margin-bottom:2px;font-size:10px}

/* SCROLL EN MISIONES */
.mission-box{margin-top:10px;background:#0e1926;border:1px solid #38bdf8;border-radius:6px;padding:10px;max-height:126px;overflow-y:auto;touch-action:pan-y;-webkit-overflow-scrolling:touch}
.mission-box::-webkit-scrollbar{width:6px}
.mission-box::-webkit-scrollbar-track{background:#09111b;border-radius:4px}
.mission-box::-webkit-scrollbar-thumb{background:#38bdf8;border-radius:4px}
.mission-box h3{font-size:12.5px;color:#38bdf8;margin-bottom:6px;position:sticky;top:0;background:#0e1926;padding-bottom:3px;z-index:1}
.mission-list{list-style:none;font-size:11px;color:#e2e8f0;line-height:1.6}
.mission-list li{padding:3px 0;border-bottom:1px dashed rgba(56,189,248,.18)}
.mission-list li:last-child{border-bottom:none}

.small-btn{padding:8px 10px;font:bold 11.5px inherit;width:100%;margin:4px 0;background:#152232;color:#f0f4f0;border:1px solid #38bdf8;cursor:pointer;border-radius:4px}
.small-btn.warn{border-color:#facc15;color:#facc15}.small-btn.active-opt{background:#0284c7;color:#fff;border-color:#7dd3fc}
.small-btn:disabled{border-color:#334155;color:#475569;cursor:not-allowed;background:#0b111a}
input[type="range"]{width:100%;accent-color:#38bdf8;margin:2px 0 7px}
#hud-editor-bar{position:absolute;top:12px;left:50%;transform:translateX(-50%);background:rgba(10,16,24,.96);border:2px solid #38bdf8;padding:10px 16px;border-radius:8px;z-index:50;display:none;text-align:center;box-shadow:0 5px 20px rgba(0,0,0,.85)}
#damage-flash{position:absolute;inset:0;background:radial-gradient(circle,transparent 40%,rgba(200,0,0,.65));pointer-events:none;opacity:0;transition:opacity .15s;z-index:4}
@media (orientation:portrait){
#minimap-panel{width:78px;height:78px}
#vitals{top:10px;left:94px;width:132px;padding:5px 7px;font-size:9px}
#rpg-stats{top:66px;left:94px;width:132px;padding:4px 7px;font-size:8.5px}
#weapon-hud{min-width:120px;right:60px}.inv-grid{grid-template-columns:1fr}
}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.4}}
</style>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>
<div id="game-container">
<div id="damage-flash"></div>
<div id="crosshair"><div id="crosshair-dot"></div></div>
<div id="cinematic-bars"><div class="cine-bar-top"></div><div class="cine-bar-bot"><div id="cine-caption">🚁 ¡HELICÓPTERO DE RESCATE REPARADO EN CAMINO!</div></div></div>
<button id="pause-btn" type="button" title="Pausar Juego">⏸</button>
<div id="hud">
<div id="minimap-panel" class="hud-panel">
<span id="radar-n" class="radar-tag">N</span><span id="radar-s" class="radar-tag">S</span>
<span id="radar-w" class="radar-tag">O</span><span id="radar-e" class="radar-tag">E</span>
<canvas id="minimap-canvas" width="94" height="94"></canvas>
</div>
<div id="vitals" class="hud-panel">
<div class="vitals-top"><span>❤️ <span id="status-text" class="status-fine">FINE</span></span><span id="hp-numeric" style="font-size:9.5px;font-weight:bold">120/120</span></div>
<div class="hp-bar-container"><div id="hp-bar-fill"></div></div>
<div class="ecg-container"><canvas id="ecg-canvas" width="200" height="20"></canvas></div>
</div>
<div id="rpg-stats" class="hud-panel">
<div style="display:flex;justify-content:space-between"><span>NV.<strong id="lvl-val" style="color:#38bdf8">1</strong></span><span>SP:<strong id="sp-val" style="color:#facc15">1</strong></span><span id="village-badge" style="color:#4ade80;font-weight:bold">A1</span></div>
<div class="bar-bg"><div id="xp-bar"></div></div>
<div style="margin-top:4px;display:flex;justify-content:space-between;color:#cbd5e1"><span>OLEADA <strong id="wave-val" style="color:#fff">1/5</strong></span><span>BAJAS:<strong id="kills-val" style="color:#fff">0</strong></span></div>
</div>
<div id="story-toast"></div>
<div id="boss-hud">
<div id="boss-name"><span id="boss-title-txt">☣️ TITÁN ABISMAL DEL PUERTO</span><span id="boss-hp-txt">2200 / 2200</span></div>
<div id="boss-hp-bg"><div id="boss-hp-fill"></div></div>
</div>
<div id="wave-banner">OLEADA 1 / 5</div>
<div id="weapon-hud" class="hud-panel" title="Toca para cambiar arma">
<div id="weapon-name">PISTOLA G18</div><div id="weapon-cat">CORTA DISTANCIA</div>
<div><span id="ammo-display">15</span><span id="ammo-reserve">/ 75</span></div>
<div id="reload-indicator">[ RECARGANDO ]</div>
</div>
</div>
<div id="hud-editor-bar">
<div style="color:#38bdf8;font-weight:bold;font-size:13px;margin-bottom:8px">ARRASTRA LOS BOTONES PARA ACOMODAR TU HUD</div>
<button class="menu-btn" style="padding:7px 14px;font-size:12px" id="btn-hud-reset">RESTAURAR FREE FIRE</button>
<button class="menu-btn" style="padding:7px 14px;font-size:12px;background:#0284c7;color:#fff" id="btn-hud-save">GUARDAR Y VOLVER</button>
</div>
<div id="touch-controls">
<div id="camera-touch-zone"></div>
<div id="ctrl-joystick" class="hud-draggable"><div id="joystick-knob"></div></div>
<button id="ctrl-shoot-left" class="hud-draggable ff-btn">DISPARO<span class="sub">IZQ</span></button>
<button id="ctrl-medkit" class="hud-draggable ff-btn">CURAR<span class="sub" id="hud-med-count">3</span></button>
<button id="ctrl-molotov" class="hud-draggable ff-btn">FUEGO<span class="sub" id="hud-molotov-count">3</span></button>
<button id="ctrl-shoot-right" class="hud-draggable ff-btn" style="font-size:13px">DISPARAR</button>
<button id="ctrl-jump" class="hud-draggable ff-btn">SALTAR</button>
<button id="ctrl-aim" class="hud-draggable ff-btn">MIRA</button>
<button id="ctrl-crouch" class="hud-draggable ff-btn">AGACHAR</button>
<button id="ctrl-reload" class="hud-draggable ff-btn">RECARGA</button>
<button id="ctrl-switch" class="hud-draggable ff-btn">ARMA</button>
<button id="ctrl-pickup" class="hud-draggable ff-btn">🖐 RECOGER</button>
</div>
<div id="start-screen" class="overlay-screen">
<h1>BIO-VILLAGE • DOS ALDEAS</h1>
<div class="subtitle" id="start-subtitle">ALDEA 1 (RURAL) + ALDEA 2 (PUERTO INDUSTRIAL)</div>
<div class="village-pick">
<button class="menu-btn selected" id="btn-pick-a1" type="button">🌲 EMPEZAR EN ALDEA 1</button>
<button class="menu-btn" id="btn-pick-a2" type="button">⚓ EMPEZAR EN ALDEA 2</button>
</div>
<p style="max-width:560px;color:#cbd5e1;margin-bottom:18px;font-size:13.5px;line-height:1.5">Explora <strong>Aldea 1</strong> y <strong>Aldea 2</strong> en un solo juego. Reúne los <strong>3 Núcleos de Combustible</strong>, calibra los <strong>3 Repetidores</strong>, activa los <strong>2 Generadores</strong> y derrota al <strong>Titán</strong> de cada aldea.</p>
<button class="menu-btn" id="btn-start">JUGAR AHORA</button>
</div>
<div id="gameover-screen" class="overlay-screen" style="display:none">
<h1 style="color:#dc2626">HAS CAÍDO EN COMBATE</h1>
<div class="subtitle" id="gameover-stats">Sobreviviste hasta la Oleada 1</div>
<button class="menu-btn" id="btn-restart">REINTENTAR ALDEA</button>
</div>
<div id="pause-modal" class="overlay-screen">
<div class="inv-box">
<div class="inv-header"><strong id="pause-village-title">⏸ PAUSA • ALDEA 1</strong><span>PUNTOS SP: <strong id="inv-sp" style="color:#facc15">1</strong></span></div>
<div class="inv-grid">
<div class="inv-card">
<h3>⚙️ MIRA Y CONTROLES (SCROLL ↕)</h3>
<div class="settings-scroll-body" id="settings-main-scroll">
<p>Modo de Apuntado:</p>
<button class="small-btn active-opt" id="btn-toggle-aim-assist">🎯 DEFECTO DE MIRA: ACTIVADO (PECHO)</button>
<p style="margin-top:6px">Sensibilidad General: <strong id="sens-gen-val" style="color:#facc15">125</strong></p>
<input type="range" id="sens-gen-slider" min="40" max="200" step="5" value="125">
<p>Sensibilidad de Mira: <strong id="sens-aim-val" style="color:#facc15">80</strong></p>
<input type="range" id="sens-aim-slider" min="20" max="160" step="5" value="80">
<button class="small-btn warn" id="btn-open-hud-editor">🎛️ CUSTOM HUD</button>
<div class="settings-scroll-box" id="settings-mini-scroll">
<div class="settings-scroll-title">📌 QUÉ HACER (DESLIZA ↕)</div>
<div id="settings-mini-tasks"></div>
</div>
</div>
</div>
<div class="inv-card">
<h3>🎒 MOCHILA, ALDEAS Y MEJORAS</h3>
<p>Kits: <strong id="inv-herbs" style="color:#38bdf8">3</strong> | Molotovs [G]: <strong id="inv-molotovs" style="color:#fb923c">3</strong></p>
<button class="small-btn" id="btn-use-herb">USAR KIT MÉDICO [H]</button>
<button class="small-btn active-opt" id="btn-switch-village">🔁 VIAJAR A ALDEA 2 (PUERTO)</button>
<p style="margin-top:6px">Potencia Armas (Nv.<span id="upg-dmg-lvl">1</span>): +<strong id="upg-dmg-val">0</strong>% Daño</p>
<button class="small-btn" id="btn-upg-dmg">MEJORAR DAÑO (1 SP)</button>
<p style="margin-top:4px">Cargadores (Nv.<span id="upg-cap-lvl">1</span>) / Recarga (Nv.<span id="upg-rel-lvl">1</span>)</p>
<div style="display:flex;gap:6px"><button class="small-btn" id="btn-upg-cap">+BALAS (1 SP)</button><button class="small-btn" id="btn-upg-rel">+RECARGA (1 SP)</button></div>
</div>
</div>
<div class="mission-box" id="mission-scroll-box">
<h3>📋 MISIONES DE LAS ALDEAS (DESLIZA AQUÍ ↕)</h3>
<ul class="mission-list" id="pause-mission-list"></ul>
</div>
<div style="display:flex;justify-content:space-between;margin-top:12px">
<button class="small-btn" style="width:auto;padding:9px 14px" id="btn-inv-switch-wep">CAMBIAR ARMA</button>
<button class="small-btn" style="width:auto;padding:9px 22px;background:#0284c7;color:#fff" id="btn-close-pause">▶ REANUDAR</button>
</div>
</div>
</div>
</div>
<script>
const $=id=>document.getElementById(id);

class SoundFX{
    constructor(){this.ctx=null}
    init(){if(!this.ctx)this.ctx=new(window.AudioContext||window.webkitAudioContext)();if(this.ctx.state==='suspended')this.ctx.resume()}
    tone(type,f0,f1,dur,vol,delay=0){
        if(!this.ctx)return;const t=this.ctx.currentTime+delay,o=this.ctx.createOscillator(),g=this.ctx.createGain();
        o.type=type;o.frequency.setValueAtTime(f0,t);
        if(f1<0){o.frequency.linearRampToValueAtTime(-f1,t+dur*.5);o.frequency.linearRampToValueAtTime(f0*1.2,t+dur)}
        else o.frequency.exponentialRampToValueAtTime(Math.max(20,f1),t+dur);
        g.gain.setValueAtTime(vol,t);g.gain.exponentialRampToValueAtTime(.01,t+dur+.01);
        o.connect(g);g.connect(this.ctx.destination);o.start(t);o.stop(t+dur+.02);
    }
    playShoot(type='pistol'){
        if(!this.ctx)return;
        if(type==='chainsaw'){this.tone('sawtooth',115,-215,.16,.28);this.tone('square',58,-108,.16,.2);return}
        if(type==='launcher'){this.tone('sawtooth',240,42,.35,.65);this.tone('sine',110,28,.45,.6);return}
        const t=this.ctx.currentTime,dur=type==='sniper'?.32:(type==='shotgun'?.26:(type==='smg'?.1:.15));
        const buf=this.ctx.createBuffer(1,this.ctx.sampleRate*dur,this.ctx.sampleRate),d=buf.getChannelData(0);
        for(let i=0;i<d.length;i++)d[i]=(Math.random()*2-1)*Math.exp(-i/(this.ctx.sampleRate*dur*.25));
        const src=this.ctx.createBufferSource();src.buffer=buf;
        const flt=this.ctx.createBiquadFilter();flt.type='lowpass';
        flt.frequency.setValueAtTime(type==='sniper'?2200:(type==='shotgun'?950:1550),t);flt.frequency.exponentialRampToValueAtTime(140,t+dur*.9);
        const g=this.ctx.createGain();g.gain.setValueAtTime(type==='sniper'||type==='shotgun'?.72:.45,t);g.gain.exponentialRampToValueAtTime(.01,t+dur);
        src.connect(flt);flt.connect(g);g.connect(this.ctx.destination);src.start(t);
    }
    playExplosion(){this.tone('sawtooth',150,24,.55,.75);this.tone('sine',95,22,.6,.7)}
    playFirework(){this.tone('sine',320,980,.28,.35);this.tone('triangle',640,1240,.22,.25,.08)}
    playKiss(){this.tone('sine',520,780,.14,.28);this.tone('triangle',780,1040,.18,.24,.1)}
    playBossSlam(){this.tone('sine',120,28,.45,.75)}
    playHelicopter(){this.tone('triangle',48,-64,.25,.25)}
    playGeneratorPulse(){this.tone('sine',180,620,.32,.45);this.tone('triangle',320,880,.28,.3,.08)}
    playEmpty(){this.tone('square',900,300,.04,.2)}
    playReloadStep(p=600){this.tone('triangle',p,p*1.4,.07,.22)}
    playJump(){this.tone('sine',160,340,.12,.16)}
    playPickup(){this.tone('sine',520,520,.07,.2);this.tone('sine',820,820,.11,.2,.07)}
    playZombieHit(hs=false){this.tone(hs?'triangle':'sawtooth',hs?680:165,hs?1050:60,.11,.26)}
}
const sfx=new SoundFX();

const weapons={
    pistol:{id:'pistol',name:'PISTOLA G18',category:'CORTA DISTANCIA',unlocked:true,ammo:15,maxAmmo:15,reserve:75,damage:36,headMult:2.3,range:36,fireRate:.2,reloadTime:1.3,pellets:1,spread:.015,barrelLen:.3,zoomFov:52},
    launcher:{id:'launcher',name:'🚀 LANZAGRANADAS RPG',category:'EXPLOSIVO • ÁREA',unlocked:false,ammo:4,maxAmmo:4,reserve:20,damage:260,headMult:1.5,range:68,fireRate:.85,reloadTime:2.2,pellets:1,spread:.01,barrelLen:.78,zoomFov:42,isExplosive:true},
    chainsaw:{id:'chainsaw',name:'MOTOSIERRA STIHL',category:'CUERPO A CUERPO (LETAL)',unlocked:false,isMelee:true,ammo:100,maxAmmo:100,reserve:999,damage:68,headMult:1.6,range:3.6,fireRate:.14,reloadTime:.8,pellets:1,spread:0,barrelLen:.72,zoomFov:58},
    smg:{id:'smg',name:'SUBFUSIL MP40',category:'CORTA DISTANCIA (RÁFAGA)',unlocked:false,ammo:28,maxAmmo:28,reserve:140,damage:27,headMult:2.2,range:34,fireRate:.085,reloadTime:1.5,pellets:1,spread:.032,barrelLen:.44,zoomFov:50},
    shotgun:{id:'shotgun',name:'ESCOPETA M1014',category:'CORTA DISTANCIA (PERDIGONES)',unlocked:false,ammo:6,maxAmmo:6,reserve:30,damage:26,headMult:2.1,range:22,fireRate:.7,reloadTime:1.8,pellets:6,spread:.12,barrelLen:.6,zoomFov:54},
    rifle:{id:'rifle',name:'RIFLE AK-47',category:'LARGA DISTANCIA (ASALTO)',unlocked:false,ammo:30,maxAmmo:30,reserve:150,damage:45,headMult:2.5,range:70,fireRate:.13,reloadTime:1.6,pellets:1,spread:.012,barrelLen:.58,zoomFov:40},
    sniper:{id:'sniper',name:'FRANCOTIRADOR AWM',category:'LARGA DISTANCIA (FRANCO)',unlocked:false,ammo:5,maxAmmo:5,reserve:25,damage:160,headMult:3,range:98,fireRate:1.05,reloadTime:2.1,pellets:1,spread:.002,barrelLen:.82,zoomFov:24}
};

function makeVillageProgress(){
    return {wave:1,maxWaves:5,waveSpawnRemaining:11,spawnTimer:1,bossSpawned:false,bossDefeated:false,extractionEscortSpawned:false,suppliesCollected:0,questDone:false,antennasActive:0,notesFound:0,chestOpened:false};
}

const state={
    selectedStartVillage:1,
    village:1,
    villageState:{1:makeVillageProgress(),2:makeVillageProgress()},
    running:false,paused:false,editingHud:false,aimAssist:true,
    hp:120,maxHp:120,xp:0,nextXp:120,level:1,sp:1,kills:0,
    suppliesGoal:3,antennasGoal:3,
    talkedToSurvivor:false,talkedToElena:false,hasRustyKey:false,
    molotovs:3,
    cinematicActive:false,cinematicMode:'none',cinematicTimer:0,
    windowVaultTimer:0,medkits:3,
    velY:0,isGrounded:true,isCrouching:false,crouchLerp:0,
    currentWeapon:'pistol',fireCooldown:0,isReloading:false,reloadTimer:0,reloadSoundStage:0,
    isAiming:false,recoilOffset:0,muzzleFlashTimer:0,hitMarkerTimer:0,
    isHealing:false,healTimer:0,healDuration:1.6,lockedZombie:null,
    sensGeneral:125,sensAim:80,dmgLvl:1,capLvl:1,relLvl:1,
    dmgBonusMult:1,reloadSpeedMult:1,shootHeld:false,chainsawRev:0
};
const vProg=()=>state.villageState[state.village];

const keys={},joyInput={x:0,y:0,active:false};
let cameraYaw=0,cameraPitch=.08;

const scene=new THREE.Scene();
scene.background=new THREE.Color(0x4a6b4c);
scene.fog=new THREE.FogExp2(0x567858,.0034);
const camera=new THREE.PerspectiveCamera(62,window.innerWidth/window.innerHeight,.1,230);
const renderer=new THREE.WebGLRenderer({antialias:false,powerPreference:'high-performance',stencil:false});
renderer.setPixelRatio(Math.min(window.devicePixelRatio||1,1.35));
renderer.setSize(window.innerWidth,window.innerHeight);
renderer.shadowMap.enabled=false;
$('game-container').appendChild(renderer.domElement);

const sharedParticleGeo=new THREE.BoxGeometry(.12,.12,.12);
const particleMatCache={
    red:new THREE.MeshBasicMaterial({color:0xdc2626}),
    gold:new THREE.MeshBasicMaterial({color:0xfacc15}),
    green:new THREE.MeshBasicMaterial({color:0x4ade80}),
    acid:new THREE.MeshBasicMaterial({color:0xc084fc}),
    fire:new THREE.MeshBasicMaterial({color:0xf97316}),
    electric:new THREE.MeshBasicMaterial({color:0x38bdf8}),
    fwPink:new THREE.MeshBasicMaterial({color:0xf472b6}),
    fwCyan:new THREE.MeshBasicMaterial({color:0x22d3ee}),
    fwGold:new THREE.MeshBasicMaterial({color:0xfacc15}),
    fwLime:new THREE.MeshBasicMaterial({color:0xa3e635}),
    heart:new THREE.MeshBasicMaterial({color:0xfb7185})
};

const getBaseFov=()=>window.innerWidth<window.innerHeight?74:62;
function updateCameraAspect(){
    camera.aspect=window.innerWidth/window.innerHeight;
    camera.fov=state.isAiming?weapons[state.currentWeapon].zoomFov:getBaseFov();
    camera.updateProjectionMatrix();renderer.setSize(window.innerWidth,window.innerHeight);
}
window.addEventListener('resize',updateCameraAspect);
window.addEventListener('orientationchange',()=>setTimeout(updateCameraAspect,150));
updateCameraAspect();

const hemiLight=new THREE.HemisphereLight(0xdff7e2,0x1e293b,1.25);hemiLight.position.set(0,45,0);scene.add(hemiLight);
const sunLight=new THREE.DirectionalLight(0xfff1d6,1.02);sunLight.position.set(34,46,24);scene.add(sunLight);
const plazaLight=new THREE.PointLight(0x38bdf8,.7,20);plazaLight.position.set(0,3.4,0);scene.add(plazaLight);

/* ESCENARIO DINÁMICO: ALDEA 1 (RURAL) Y ALDEA 2 (PUERTO INDUSTRIAL) */
const ARENA_SIZE=84;
const worldGroup=new THREE.Group();scene.add(worldGroup);
const hills=[];
const obstacles=[],windowPassZones=[],houseBounds=[],mapStructures=[];
const generators=[],antennas=[],explosiveBarrels=[],buoys=[];
let nearGenerator=null,nearAntenna=null,nearMilitaryChest=false;
let survivorGroup=null,nearSurvivor=false,elenaNpcGroup=null,elenaArmL=null,elenaArmR=null,nearElena=false;
let militaryChestGroup=null,militaryChestLid=null;
let craneHookGroup=null,cargoShipGroup=null;
let baseGroundMat=null,waterPlane=null,dockPlank=null,plazaStripe=null;

function getTerrainHeight(x,z){
    let h=0;
    for(let i=0;i<hills.length;i++){
        const hl=hills[i],dx=x-hl.x,dz=z-hl.z,dSq=dx*dx+dz*dz;
        if(dSq<hl.rSq){
            const t=1-(Math.sqrt(dSq)/hl.radius);
            h+=hl.height*(t*t*(3-2*t));
        }
    }
    return h;
}

const hillGeo=new THREE.ConeGeometry(1,2,10);
const hillMats=[new THREE.MeshLambertMaterial({color:0x3f5e42}),new THREE.MeshLambertMaterial({color:0x475569}),new THREE.MeshLambertMaterial({color:0x3b493f})];
function createHill(x,z,radius,height,matIdx=0){
    hills.push({x,z,radius,rSq:radius*radius,height});
    const m=new THREE.Mesh(hillGeo,hillMats[matIdx%hillMats.length]);
    m.scale.set(radius,height,radius);
    m.position.set(x,-height*.42,z);
    worldGroup.add(m);
    mapStructures.push({x,z,w:radius*1.35,d:radius*1.35,color:0x475569,kind:'hill'});
}

const fenceMat=new THREE.MeshLambertMaterial({color:0x334155});
const crateMat=new THREE.MeshLambertMaterial({color:0x9a5b25});
const wallMats=[0xd6d3d1,0xe2e8f0,0xcbd5e1,0xe7e5e4,0xdbe4ee].map(c=>new THREE.MeshLambertMaterial({color:c}));
const roofMats=[0x7f1d1d,0x1e3a5f,0x374151,0x0f766e].map(c=>new THREE.MeshLambertMaterial({color:c}));
const stoneBaseMat=new THREE.MeshLambertMaterial({color:0x475569});
const floorMat=new THREE.MeshLambertMaterial({color:0x57534e});
const frameMat=new THREE.MeshLambertMaterial({color:0x292524});
const doorWoodMat=new THREE.MeshLambertMaterial({color:0x0284c7});
const knobMat=new THREE.MeshBasicMaterial({color:0xfacc15});
const containerMats=[0xdc2626,0x2563eb,0xd97706,0x059669].map(c=>new THREE.MeshLambertMaterial({color:c}));
const barrelGeo=new THREE.CylinderGeometry(.42,.42,1.15,10),barrelMat=new THREE.MeshLambertMaterial({color:0xdc2626});
const barrelBandGeo=new THREE.CylinderGeometry(.435,.435,.16,10),barrelBandMat=new THREE.MeshBasicMaterial({color:0xfacc15});

const unitBoxGeo=new THREE.BoxGeometry(1,1,1);
const unitConeGeo=new THREE.ConeGeometry(1,1,4);
const unitPlaneGeo=new THREE.PlaneGeometry(1,1);

function addCollider(x,z,w,d,topY,isSolidWall=true){obstacles.push({minX:x-w/2-.32,maxX:x+w/2+.32,minZ:z-d/2-.32,maxZ:z+d/2+.32,topY,isSolidWall})}
function registerStructure(x,z,w,d,color,kind){mapStructures.push({x,z,w,d,color,kind})}

function createCrate(x,z,w=2.3,h=1.25,d=2.3){
    const baseY=getTerrainHeight(x,z);
    const m=new THREE.Mesh(unitBoxGeo,crateMat);m.scale.set(w,h,d);m.position.set(x,baseY+h/2,z);worldGroup.add(m);
    addCollider(x,z,w,d,baseY+h,false);registerStructure(x,z,w,d,0x9a5b25,'crate');
}
function createShippingContainer(x,z,rotY=0,colIdx=0){
    const w=2.6,h=2.5,d=6.2;
    const g=new THREE.Group();g.position.set(x,0,z);g.rotation.y=rotY;
    const body=new THREE.Mesh(unitBoxGeo,containerMats[colIdx%containerMats.length]);body.scale.set(w,h,d);body.position.y=h/2;
    const stripe=new THREE.Mesh(unitBoxGeo,frameMat);stripe.scale.set(w+.06,.22,d+.06);stripe.position.y=h-.22;
    g.add(body,stripe);worldGroup.add(g);
    const cosR=Math.cos(rotY),effW=Math.abs(cosR)>.5?w:d,effD=Math.abs(cosR)>.5?d:w;
    addCollider(x,z,effW,effD,h,false);registerStructure(x,z,effW,effD,0x38bdf8,'container');
}

function createPortLandmarks(){
    const crane=new THREE.Group();crane.position.set(-44,0,-68);
    const legMat=new THREE.MeshLambertMaterial({color:0xd97706}),darkSteel=new THREE.MeshLambertMaterial({color:0x1e293b});
    const addC=(geo,mat,x,y,z,rx=0,ry=0,rz=0)=>{const m=new THREE.Mesh(geo,mat);m.position.set(x,y,z);m.rotation.set(rx,ry,rz);crane.add(m);return m};
    addC(unitBoxGeo,legMat,-3.4,6.5,0,.04,0,0);
    addC(unitBoxGeo,legMat,3.4,6.5,0,-.04,0,0);
    addC(unitBoxGeo,darkSteel,0,13.2,0);
    addC(unitBoxGeo,legMat,4.5,14.8,0,0,0,-.12);
    craneHookGroup=new THREE.Group();craneHookGroup.position.set(8.8,13.5,0);
    const cable=new THREE.Mesh(new THREE.CylinderGeometry(.04,.04,5.5,6),darkSteel);cable.position.y=-2.75;
    const loadCrate=new THREE.Mesh(unitBoxGeo,containerMats[1]);loadCrate.scale.set(2.2,1.6,2.2);loadCrate.position.y=-6.2;
    craneHookGroup.add(cable,loadCrate);crane.add(craneHookGroup);
    crane.children.forEach(c=>{if(c!==craneHookGroup&&c.geometry===unitBoxGeo){
        if(c.position.y<12)c.scale.set(.55,13,.55);
        else if(c.position.y<14)c.scale.set(22,.7,1.4);
        else c.scale.set(14,.55,.8);
    }});
    worldGroup.add(crane);
    registerStructure(-44,-68,8,4,0xf59e0b,'tower');

    cargoShipGroup=new THREE.Group();cargoShipGroup.position.set(28,.05,-ARENA_SIZE-17);
    const hull=new THREE.Mesh(unitBoxGeo,new THREE.MeshLambertMaterial({color:0x7f1d1d}));hull.scale.set(24,3.4,7.6);hull.position.y=1.7;
    const deck=new THREE.Mesh(unitBoxGeo,new THREE.MeshLambertMaterial({color:0x334155}));deck.scale.set(23.6,.35,7.2);deck.position.y=3.5;
    const bridge=new THREE.Mesh(unitBoxGeo,new THREE.MeshLambertMaterial({color:0xe2e8f0}));bridge.scale.set(5.2,3.6,4.6);bridge.position.set(-7.5,5.3,0);
    const c1=new THREE.Mesh(unitBoxGeo,containerMats[2]);c1.scale.set(5.8,2.2,2.4);c1.position.set(3.5,4.7,-1.5);
    const c2=new THREE.Mesh(unitBoxGeo,containerMats[3]);c2.scale.set(5.8,2.2,2.4);c2.position.set(3.5,4.7,1.5);
    const beacon=new THREE.Mesh(new THREE.SphereGeometry(.28,6,6),new THREE.MeshBasicMaterial({color:0x38bdf8}));beacon.position.set(-7.5,7.35,0);
    cargoShipGroup.add(hull,deck,bridge,c1,c2,beacon);worldGroup.add(cargoShipGroup);

    for(const [bx,bz,col] of [[-26,-ARENA_SIZE-11,0xfacc15],[8,-ARENA_SIZE-14,0x38bdf8],[52,-ARENA_SIZE-12,0xf97316]]){
        const bg=new THREE.Group();bg.position.set(bx,.05,bz);
        const floatBase=new THREE.Mesh(new THREE.CylinderGeometry(.9,1.1,.45,8),new THREE.MeshLambertMaterial({color:0x1e293b}));floatBase.position.y=.22;
        const spire=new THREE.Mesh(new THREE.ConeGeometry(.55,1.5,8),new THREE.MeshLambertMaterial({color:col}));spire.position.y=1.1;
        const lamp=new THREE.Mesh(new THREE.SphereGeometry(.2,6,6),new THREE.MeshBasicMaterial({color:col}));lamp.position.y=1.95;
        bg.add(floatBase,spire,lamp);worldGroup.add(bg);
        buoys.push({mesh:bg,baseX:bx,baseZ:bz,phase:bx*.1});
    }
}

/* CASAS SIN HUECOS: TRAMOS EXACTOS EN TODOS LOS MUROS */
function createHouse(x,z,w,d,rotY=0){
    const baseY=0;
    const house=new THREE.Group();house.position.set(x,baseY,z);house.rotation.y=rotY;
    const plinthH=.24,wallH=3.45,wallT=.34;
    const doorW=1.35,doorH=2.25,doorX=-w*.22;
    const winW=1.2,winSillY=.95,winTopY=2.15;
    const winH=winTopY-winSillY,winCenterY=winSillY+winH/2;
    const topOverWinH=wallH-winTopY,topOverDoorH=wallH-doorH;

    const wallMat=wallMats[Math.floor(Math.random()*wallMats.length)];
    const addBox=(bw,bh,bd,bx,by,bz,mat=wallMat)=>{
        if(bw<=.01||bh<=.01||bd<=.01)return;
        const m=new THREE.Mesh(unitBoxGeo,mat);m.scale.set(bw,bh,bd);m.position.set(bx,by,bz);house.add(m);
    };

    addBox(w+wallT,plinthH,d+wallT,0,plinthH/2,0,stoneBaseMat);
    const floor=new THREE.Mesh(unitPlaneGeo,floorMat);floor.scale.set(w,d,1);
    floor.rotation.x=-Math.PI/2;floor.position.y=plinthH+.01;house.add(floor);

    const wyOff=plinthH,innerSpan=w-wallT;

    const backWinLX=-innerSpan*.22,backWinRX=innerSpan*.22;
    const bSeg1=Math.max(.1,(backWinLX-winW/2)-(-innerSpan/2));
    const bSeg2=Math.max(.1,(backWinRX-winW/2)-(backWinLX+winW/2));
    const bSeg3=Math.max(.1,(innerSpan/2)-(backWinRX+winW/2));
    addBox(bSeg1,wallH,wallT,-innerSpan/2+bSeg1/2,wyOff+wallH/2,-d/2);
    addBox(bSeg2,wallH,wallT,(backWinLX+winW/2)+bSeg2/2,wyOff+wallH/2,-d/2);
    addBox(bSeg3,wallH,wallT,(backWinRX+winW/2)+bSeg3/2,wyOff+wallH/2,-d/2);
    for(const wx of [backWinLX,backWinRX]){
        addBox(winW,winSillY,wallT,wx,wyOff+winSillY/2,-d/2);
        addBox(winW,topOverWinH,wallT,wx,wyOff+winTopY+topOverWinH/2,-d/2);
    }

    const frontWinX=innerSpan*.24;
    const fSegLeft=Math.max(.1,(doorX-doorW/2)-(-innerSpan/2));
    const fSegMid=Math.max(.1,(frontWinX-winW/2)-(doorX+doorW/2));
    const fSegRight=Math.max(.1,(innerSpan/2)-(frontWinX+winW/2));
    addBox(fSegLeft,wallH,wallT,-innerSpan/2+fSegLeft/2,wyOff+wallH/2,d/2);
    addBox(fSegMid,wallH,wallT,(doorX+doorW/2)+fSegMid/2,wyOff+wallH/2,d/2);
    addBox(fSegRight,wallH,wallT,(frontWinX+winW/2)+fSegRight/2,wyOff+wallH/2,d/2);
    addBox(doorW,topOverDoorH,wallT,doorX,wyOff+doorH+topOverDoorH/2,d/2);
    addBox(winW,winSillY,wallT,frontWinX,wyOff+winSillY/2,d/2);
    addBox(winW,topOverWinH,wallT,frontWinX,wyOff+winTopY+topOverWinH/2,d/2);

    for(const dx of [doorX-doorW/2,doorX+doorW/2])addBox(.12,doorH,wallT+.08,dx,wyOff+doorH/2,d/2,frameMat);
    addBox(doorW+.24,.12,wallT+.08,doorX,wyOff+doorH,d/2,frameMat);
    const doorLeaf=new THREE.Group();doorLeaf.position.set(doorX-doorW/2+.06,wyOff+doorH/2,d/2);doorLeaf.rotation.y=-1.15;
    const dlMesh=new THREE.Mesh(unitBoxGeo,doorWoodMat);dlMesh.scale.set(doorW-.1,doorH-.06,.08);dlMesh.position.set((doorW-.1)/2,0,0);
    const dlKnob=new THREE.Mesh(unitBoxGeo,knobMat);dlKnob.scale.set(.07,.07,.14);dlKnob.position.set(doorW-.26,-.05,0);
    doorLeaf.add(dlMesh,dlKnob);house.add(doorLeaf);

    const sideSegD=Math.max(.1,(d-winW)/2);
    for(const sgn of [-1,1]){
        const lx=sgn*(w/2);
        addBox(wallT,wallH,sideSegD,lx,wyOff+wallH/2,-d/2+sideSegD/2);
        addBox(wallT,wallH,sideSegD,lx,wyOff+wallH/2,d/2-sideSegD/2);
        addBox(wallT,winSillY,winW,lx,wyOff+winSillY/2,0);
        addBox(wallT,topOverWinH,winW,lx,wyOff+winTopY+topOverWinH/2,0);
    }

    for(const cx of [-w/2,w/2])for(const cz of [-d/2,d/2])addBox(.28,wallH+.06,.28,cx,wyOff+wallH/2,cz,frameMat);

    const addWinFrame=(fx,fz,isFrontBack)=>{
        const fw=isFrontBack?winW:wallT,fd=isFrontBack?wallT:winW;
        addBox(fw+.16,.09,fd+.16,fx,wyOff+winSillY,fz,frameMat);
        addBox(fw+.16,.09,fd+.16,fx,wyOff+winTopY,fz,frameMat);
        if(isFrontBack){
            addBox(.08,winH,fd+.12,fx-winW/2,wyOff+winCenterY,fz,frameMat);
            addBox(.08,winH,fd+.12,fx+winW/2,wyOff+winCenterY,fz,frameMat);
        }else{
            addBox(fw+.12,winH,.08,fx,wyOff+winCenterY,fz-winW/2,frameMat);
            addBox(fw+.12,winH,.08,fx,wyOff+winCenterY,fz+winW/2,frameMat);
        }
    };
    addWinFrame(backWinLX,-d/2,true);addWinFrame(backWinRX,-d/2,true);
    addWinFrame(frontWinX,d/2,true);addWinFrame(-w/2,0,false);addWinFrame(w/2,0,false);

    addBox(w+wallT+.12,.14,d+wallT+.12,0,wyOff+wallH+.05,0,frameMat);
    const roofH=1.7,roof=new THREE.Mesh(unitConeGeo,roofMats[Math.floor(Math.random()*roofMats.length)]);
    const rRad=Math.max(w,d)*.82;roof.scale.set(rRad,roofH,rRad);
    roof.position.y=wyOff+wallH+roofH/2+.06;roof.rotation.y=Math.PI/4;house.add(roof);
    addBox(.65,.9,.65,w*.24,wyOff+wallH+roofH*.72,-d*.18,frameMat);
    worldGroup.add(house);

    const cosR=Math.cos(rotY),sinR=Math.sin(rotY);
    for(const lw of [{lx:backWinLX,lz:-d/2},{lx:backWinRX,lz:-d/2},{lx:frontWinX,lz:d/2},{lx:-w/2,lz:0},{lx:w/2,lz:0}]){
        windowPassZones.push({x:x+lw.lx*cosR+lw.lz*sinR,z:z-lw.lx*sinR+lw.lz*cosR,radius:1.15,sillY:wyOff+winSillY});
    }
    const addWorldSeg=(lx,lz,lw,ld)=>{
        const wx=x+lx*cosR+lz*sinR,wz=z-lx*sinR+lz*cosR;
        addCollider(wx,wz,Math.max(.35,Math.abs(lw*cosR)+Math.abs(ld*sinR)),Math.max(.35,Math.abs(lw*sinR)+Math.abs(ld*cosR)),wyOff+wallH,true);
    };
    addWorldSeg(-innerSpan/2+bSeg1/2,-d/2,bSeg1,wallT);
    addWorldSeg((backWinLX+winW/2)+bSeg2/2,-d/2,bSeg2,wallT);
    addWorldSeg((backWinRX+winW/2)+bSeg3/2,-d/2,bSeg3,wallT);
    addWorldSeg(-innerSpan/2+fSegLeft/2,d/2,fSegLeft,wallT);
    addWorldSeg((doorX+doorW/2)+fSegMid/2,d/2,fSegMid,wallT);
    addWorldSeg((frontWinX+winW/2)+fSegRight/2,d/2,fSegRight,wallT);
    for(const sgn of [-1,1]){
        addWorldSeg(sgn*(w/2),-d/2+sideSegD/2,wallT,sideSegD);
        addWorldSeg(sgn*(w/2),d/2-sideSegD/2,wallT,sideSegD);
    }
    const effW=Math.abs(cosR)>.5?w:d,effD=Math.abs(cosR)>.5?d:w;
    houseBounds.push({minX:x-effW/2-.6,maxX:x+effW/2+.6,minZ:z-effD/2-.6,maxZ:z+effD/2+.6});
    registerStructure(x,z,effW,effD,0x94a3b8,'house');
}
const isInsideAnyHouseArea=(x,z)=>houseBounds.some(hb=>x>=hb.minX&&x<=hb.maxX&&z>=hb.minZ&&z<=hb.maxZ);

const treeTrunkGeo=new THREE.CylinderGeometry(.26,.36,2.4,6),treeTrunkMat=new THREE.MeshLambertMaterial({color:0x4b3621});
const treeLeafGeo=new THREE.DodecahedronGeometry(1.6,0),treeLeafMat=new THREE.MeshLambertMaterial({color:0x2f6b35});
function createTree(x,z){
    const baseY=getTerrainHeight(x,z);
    const trunk=new THREE.Mesh(treeTrunkGeo,treeTrunkMat);trunk.position.set(x,baseY+1.2,z);
    const leaves=new THREE.Mesh(treeLeafGeo,treeLeafMat);leaves.position.set(x,baseY+3.1,z);
    worldGroup.add(trunk,leaves);addCollider(x,z,.8,.8,baseY+4,false);registerStructure(x,z,1.8,1.8,0x22c55e,'tree');
}

const lampPostGeo=new THREE.CylinderGeometry(.08,.12,4.4,6),lampPostMat=new THREE.MeshLambertMaterial({color:0x1e293b}),lampHeadMat=new THREE.MeshBasicMaterial({color:0x7dd3fc});
function createLampPost(x,z){
    const baseY=getTerrainHeight(x,z);
    const post=new THREE.Mesh(lampPostGeo,lampPostMat);post.position.set(x,baseY+2.2,z);
    const head=new THREE.Mesh(unitBoxGeo,lampHeadMat);head.scale.set(.34,.18,.34);head.position.set(x,baseY+4.45,z);
    worldGroup.add(post,head);addCollider(x,z,.4,.4,baseY+4.5,false);registerStructure(x,z,.6,.6,0x38bdf8,'lamp');
}

function createWatchTower(x,z){
    const baseY=getTerrainHeight(x,z);
    const g=new THREE.Group();g.position.set(x,baseY,z);
    const steel=new THREE.MeshLambertMaterial({color:0x334155});
    for(const px of [-1.7,1.7])for(const pz of [-1.7,1.7]){
        const leg=new THREE.Mesh(unitBoxGeo,steel);leg.scale.set(.22,2.8,.22);leg.position.set(px,1.4,pz);g.add(leg);
    }
    const deck=new THREE.Mesh(unitBoxGeo,steel);deck.scale.set(3.8,.22,3.8);deck.position.set(0,2.8,0);g.add(deck);
    const ramp=new THREE.Mesh(unitBoxGeo,steel);ramp.scale.set(1.4,.18,4.6);ramp.position.set(0,1.4,3.4);ramp.rotation.x=-Math.atan2(2.8,3.6);g.add(ramp);
    worldGroup.add(g);
    addCollider(x-1.7,z-1.7,.3,.3,baseY+2.9,false);addCollider(x+1.7,z-1.7,.3,.3,baseY+2.9,false);
    addCollider(x-1.7,z+1.7,.3,.3,baseY+2.9,false);addCollider(x+1.7,z+1.7,.3,.3,baseY+2.9,false);
    obstacles.push({minX:x-1.8,maxX:x+1.8,minZ:z-1.8,maxZ:z+1.8,topY:baseY+2.91,isSolidWall:false});
    registerStructure(x,z,3.8,3.8,0xf59e0b,'tower');
}

function createPortGenerator(x,z,id){
    const g=new THREE.Group();g.position.set(x,0,z);
    const base=new THREE.Mesh(unitBoxGeo,new THREE.MeshLambertMaterial({color:0x1e293b}));base.scale.set(1.2,.92,1.0);base.position.y=.46;
    const core=new THREE.Mesh(new THREE.CylinderGeometry(.25,.25,.48,10),new THREE.MeshBasicMaterial({color:0x38bdf8}));core.position.y=1.1;
    const cap=new THREE.Mesh(unitBoxGeo,new THREE.MeshLambertMaterial({color:0xfacc15}));cap.scale.set(1.28,.14,1.06);cap.position.y=1.38;
    const ring=new THREE.Mesh(new THREE.RingGeometry(1.15,1.4,16),new THREE.MeshBasicMaterial({color:0x38bdf8,side:THREE.DoubleSide}));ring.rotation.x=-Math.PI/2;ring.position.y=.05;
    g.add(base,core,cap,ring);worldGroup.add(g);
    addCollider(x,z,1.2,1.0,1.4,false);registerStructure(x,z,1.2,1.0,0x38bdf8,'generator');
    generators.push({group:g,core,ring,x,z,id,cooldown:0,maxCd:20});
}

function activateGenerator(gen){
    if(!gen||gen.cooldown>0)return;
    gen.cooldown=gen.maxCd;
    state.molotovs+=1;
    ['pistol','launcher','smg','shotgun','rifle','sniper'].forEach(k=>{if(weapons[k].unlocked)weapons[k].reserve+=Math.ceil(weapons[k].maxAmmo*.5)});
    sfx.playGeneratorPulse();
    spawnParticles(new THREE.Vector3(gen.x,1.1,gen.z),16,'electric',2.5,.75,7.5);
    plazaLight.intensity=2.5;setTimeout(()=>{plazaLight.intensity=.7},1400);
    const center=new THREE.Vector3(gen.x,0,gen.z);
    for(let i=zombies.length-1;i>=0;i--){
        const z=zombies[i],d=z.mesh.position.distanceTo(center);
        if(d<=12){
            const push=z.mesh.position.clone().sub(center).normalize().multiplyScalar(2.6);
            moveWithObstacleSliding(z.mesh.position,push.x,push.z,0,.25,true);
            applyZombieDamage(z,68,false,z.mesh.position.clone().add(new THREE.Vector3(0,1.2*z.scale,0)));
        }
    }
    gainXP(50);updateHUD();
    showStoryToast(`⚡ ¡GENERADOR #${gen.id} ACTIVADO! +1 Molotov y munición.`,5200);
}

function createVillageNPCs(isPort){
    survivorGroup=new THREE.Group();survivorGroup.position.set(3.2,0,-2.8);
    const body=new THREE.Mesh(unitBoxGeo,new THREE.MeshLambertMaterial({color:isPort?0x1e3a8a:0x166534}));body.scale.set(.58,.76,.34);body.position.y=1.14;
    const hd=new THREE.Mesh(unitBoxGeo,new THREE.MeshLambertMaterial({color:0xd9a077}));hd.scale.set(.34,.36,.34);hd.position.y=1.74;
    const radio=new THREE.Mesh(unitBoxGeo,new THREE.MeshLambertMaterial({color:0x18181b}));radio.scale.set(.36,.28,.24);radio.position.set(.52,.14,.25);
    const ant=new THREE.Mesh(new THREE.CylinderGeometry(.02,.02,.65,6),new THREE.MeshBasicMaterial({color:0x38bdf8}));ant.position.set(.62,.55,.25);
    const ring=new THREE.Mesh(new THREE.RingGeometry(.95,1.15,16),new THREE.MeshBasicMaterial({color:0x38bdf8,side:THREE.DoubleSide}));ring.rotation.x=-Math.PI/2;ring.position.y=.05;
    survivorGroup.add(body,hd,radio,ant,ring);worldGroup.add(survivorGroup);
    addCollider(3.2,-2.8,.7,.7,1.9,false);registerStructure(3.2,-2.8,1.2,1.2,0x38bdf8,'npc');

    elenaNpcGroup=new THREE.Group();elenaNpcGroup.position.set(-2.6,0,2.4);elenaNpcGroup.scale.setScalar(.94);
    const eShirt=new THREE.MeshLambertMaterial({color:0xec4899}),ePants=new THREE.MeshLambertMaterial({color:0x1e3a8a}),eHair=new THREE.MeshLambertMaterial({color:0x3b1d0a}),eSkin=new THREE.MeshLambertMaterial({color:0xd9a077});
    const eBody=new THREE.Mesh(new THREE.BoxGeometry(.54,.74,.32),eShirt);eBody.position.y=1.1;
    const eHead=new THREE.Mesh(new THREE.BoxGeometry(.34,.34,.34),eSkin);eHead.position.y=1.68;
    const eHairM=new THREE.Mesh(new THREE.BoxGeometry(.36,.16,.36),eHair);eHairM.position.set(0,1.83,-.02);
    const pony=new THREE.Mesh(new THREE.BoxGeometry(.16,.36,.16),eHair);pony.position.set(0,1.68,-.22);
    const bow=new THREE.Mesh(new THREE.BoxGeometry(.18,.08,.08),new THREE.MeshBasicMaterial({color:0xf43f5e}));bow.position.set(0,1.92,.06);
    const eLegL=new THREE.Mesh(new THREE.BoxGeometry(.2,.72,.22),ePants);eLegL.position.set(-.15,.36,0);
    const eLegR=new THREE.Mesh(new THREE.BoxGeometry(.2,.72,.22),ePants);eLegR.position.set(.15,.36,0);
    elenaArmL=new THREE.Mesh(new THREE.BoxGeometry(.16,.5,.16),eShirt);elenaArmL.position.set(-.38,1.35,0);elenaArmL.rotation.z=.35;
    elenaArmR=new THREE.Mesh(new THREE.BoxGeometry(.16,.5,.16),eShirt);elenaArmR.position.set(.38,1.35,0);elenaArmR.rotation.z=-.35;
    const eRing=new THREE.Mesh(new THREE.RingGeometry(.95,1.15,16),new THREE.MeshBasicMaterial({color:0xf472b6,side:THREE.DoubleSide}));eRing.rotation.x=-Math.PI/2;eRing.position.y=.05;
    elenaNpcGroup.add(eBody,eHead,eHairM,pony,bow,eLegL,eLegR,elenaArmL,elenaArmR,eRing);worldGroup.add(elenaNpcGroup);
    addCollider(-2.6,2.4,.7,.7,1.9,false);registerStructure(-2.6,2.4,1.2,1.2,0xf472b6,'npc');
}

function createAntennas(){
    const prog=vProg();
    for(const [ax,az,idx] of [[-28,-28,1],[28,-28,2],[0,36,3]]){
        const by=getTerrainHeight(ax,az);
        const ag=new THREE.Group();ag.position.set(ax,by,az);
        const pole=new THREE.Mesh(new THREE.CylinderGeometry(.12,.2,4.6,6),new THREE.MeshLambertMaterial({color:0x334155}));pole.position.y=2.3;
        const dish=new THREE.Mesh(new THREE.ConeGeometry(.65,.55,8),new THREE.MeshLambertMaterial({color:0x0284c7}));dish.position.y=4.75;
        const active=prog.antennasActive>=idx;
        const light=new THREE.Mesh(new THREE.SphereGeometry(.18,6,6),new THREE.MeshBasicMaterial({color:active?0x4ade80:0xef4444}));light.position.y=5.15;
        const ring=new THREE.Mesh(new THREE.RingGeometry(1.2,1.45,16),new THREE.MeshBasicMaterial({color:active?0x4ade80:0xfacc15,side:THREE.DoubleSide}));ring.rotation.x=-Math.PI/2;ring.position.y=.05;
        ag.add(pole,dish,light,ring);worldGroup.add(ag);
        addCollider(ax,az,.6,.6,by+4.7,false);registerStructure(ax,az,1.2,1.2,0x38bdf8,'antenna');
        antennas.push({mesh:ag,light,ring,x:ax,z:az,y:by,id:idx,active});
    }
}

function createMilitaryChest(){
    const prog=vProg();
    militaryChestGroup=new THREE.Group();militaryChestGroup.position.set(-4.5,0,-3.4);
    const base=new THREE.Mesh(unitBoxGeo,new THREE.MeshLambertMaterial({color:0x0f172a}));base.scale.set(1.25,.7,.85);base.position.y=.35;
    militaryChestLid=new THREE.Group();militaryChestLid.position.set(0,.7,-.42);
    if(prog.chestOpened)militaryChestLid.rotation.x=-1.4;
    const lid=new THREE.Mesh(unitBoxGeo,new THREE.MeshLambertMaterial({color:0x0284c7}));lid.scale.set(1.27,.22,.87);lid.position.set(0,.11,.42);
    const lock=new THREE.Mesh(unitBoxGeo,new THREE.MeshBasicMaterial({color:0xfacc15}));lock.scale.set(.24,.2,.08);lock.position.set(0,.04,.86);
    militaryChestLid.add(lid,lock);
    const ring=new THREE.Mesh(new THREE.RingGeometry(1.1,1.3,16),new THREE.MeshBasicMaterial({color:0xfacc15,side:THREE.DoubleSide}));ring.rotation.x=-Math.PI/2;ring.position.y=.06;
    militaryChestGroup.add(base,militaryChestLid,ring);worldGroup.add(militaryChestGroup);
    addCollider(-4.5,-3.4,1.25,.85,1,false);registerStructure(-4.5,-3.4,1.3,1,0xfacc15,'chest');
}

function createExplosiveBarrel(x,z){
    const by=getTerrainHeight(x,z);
    const m=new THREE.Mesh(barrelGeo,barrelMat);m.position.set(x,by+.575,z);
    const band=new THREE.Mesh(barrelBandGeo,barrelBandMat);band.position.y=.12;m.add(band);
    worldGroup.add(m);addCollider(x,z,.85,.85,by+1.2,false);registerStructure(x,z,.9,.9,0xef4444,'barrel');
    explosiveBarrels.push({mesh:m,x,z,y:by,hp:35,exploded:false});
}

function buildVillageWorld(vNum){
    state.village=vNum;
    const isPort=(vNum===2);
    worldGroup.clear();
    hills.length=0;obstacles.length=0;windowPassZones.length=0;houseBounds.length=0;mapStructures.length=0;
    generators.length=0;antennas.length=0;explosiveBarrels.length=0;buoys.length=0;
    craneHookGroup=null;cargoShipGroup=null;waterPlane=null;dockPlank=null;

    scene.background=new THREE.Color(isPort?0x3b556e:0x4a6b4c);
    scene.fog=new THREE.FogExp2(isPort?0x46627c:0x567858,isPort?.0038:.0034);
    hemiLight.color.setHex(isPort?0xbae6fd:0xdff7e2);

    baseGroundMat=new THREE.MeshLambertMaterial({color:isPort?0x475569:0x52734d});
    const baseGround=new THREE.Mesh(new THREE.PlaneGeometry(ARENA_SIZE*2.4,ARENA_SIZE*2.4),baseGroundMat);
    baseGround.rotation.x=-Math.PI/2;worldGroup.add(baseGround);

    if(isPort){
        waterPlane=new THREE.Mesh(new THREE.PlaneGeometry(ARENA_SIZE*2.8,44),new THREE.MeshBasicMaterial({color:0x075985}));
        waterPlane.rotation.x=-Math.PI/2;waterPlane.position.set(0,.01,-ARENA_SIZE-20);
        dockPlank=new THREE.Mesh(new THREE.PlaneGeometry(ARENA_SIZE*2,14),new THREE.MeshLambertMaterial({color:0x6b4423}));
        dockPlank.rotation.x=-Math.PI/2;dockPlank.position.set(0,.02,-ARENA_SIZE+7);
        worldGroup.add(waterPlane,dockPlank);
    }

    const roadMat=new THREE.MeshLambertMaterial({color:isPort?0x334155:0x6e583f});
    const roadNS=new THREE.Mesh(new THREE.PlaneGeometry(8,ARENA_SIZE*2),roadMat);roadNS.rotation.x=-Math.PI/2;roadNS.position.y=.025;
    const roadEW=new THREE.Mesh(new THREE.PlaneGeometry(ARENA_SIZE*2,8),roadMat);roadEW.rotation.x=-Math.PI/2;roadEW.position.y=.025;
    const plaza=new THREE.Mesh(new THREE.CylinderGeometry(8.5,8.5,.045,16),new THREE.MeshLambertMaterial({color:isPort?0x64748b:0x8c7a65}));plaza.position.y=.025;
    plazaStripe=new THREE.Mesh(new THREE.RingGeometry(6.8,7.2,24),new THREE.MeshBasicMaterial({color:isPort?0x38bdf8:0xfacc15,side:THREE.DoubleSide}));
    plazaStripe.rotation.x=-Math.PI/2;plazaStripe.position.y=.035;
    worldGroup.add(roadNS,roadEW,plaza,plazaStripe);

    [
        [-70,-62,12,2.8,isPort?1:0],[70,-62,12,2.9,1],[-70,66,13,2.7,2],[70,66,13,2.8,0],
        [-72,0,11,2.6,1],[72,0,11,2.7,1],[0,72,12,2.5,2],[-26,70,9,1.8,0],[26,70,9,1.9,1]
    ].forEach(h=>createHill(...h));

    const fH=1.7;
    for(const [x,y,z,w,h,d,cw,cd] of [[0,fH/2,-ARENA_SIZE,ARENA_SIZE*2,fH,.6,ARENA_SIZE*2,.8],[0,fH/2,ARENA_SIZE,ARENA_SIZE*2,fH,.6,ARENA_SIZE*2,.8],[-ARENA_SIZE,fH/2,0,.6,fH,ARENA_SIZE*2,.8,ARENA_SIZE*2],[ARENA_SIZE,fH/2,0,.6,fH,ARENA_SIZE*2,.8,ARENA_SIZE*2]]){
        const m=new THREE.Mesh(unitBoxGeo,fenceMat);m.scale.set(w,h,d);m.position.set(x,y,z);worldGroup.add(m);addCollider(x,z,cw,cd,4,false);
    }

    const houseList=isPort?[
        [-15,-15,8,6.2,0],[15,-15,7.5,6.5,-Math.PI/2],[-16,15,8.2,6.2,Math.PI/2],[15,16,7.5,6.2,Math.PI],
        [-29,-5,6.5,7.8,Math.PI/2],[29,5,6.5,7.8,-Math.PI/2],[0,-30,9,6.2,0],[0,30,9,6.2,Math.PI],
        [-40,-30,8.5,6.5,0],[40,-30,8.2,6.5,-Math.PI/2],[-40,30,8.5,6.5,Math.PI/2],[40,30,8.2,6.5,Math.PI],
        [-54,-10,7.8,6.5,Math.PI/2],[54,10,7.8,6.5,-Math.PI/2],[-18,-50,8.2,6.2,0],[18,-50,8.2,6.2,0],
        [-18,50,8.2,6.2,Math.PI],[18,50,8.2,6.2,Math.PI],[-46,12,7.4,6,Math.PI/2],[46,-12,7.4,6,-Math.PI/2],
        [-28,-18,7,6,0],[28,18,7,6,Math.PI],[-16,28,7.4,6,Math.PI/2],[16,-28,7.4,6,-Math.PI/2]
    ]:[
        [-15,-15,7.8,6.2,0],[15,-15,7.6,6.2,-Math.PI/2],[-16,15,8.0,6.2,Math.PI/2],[15,16,7.6,6.2,Math.PI],
        [-28,-6,6.8,7.2,Math.PI/2],[28,6,6.8,7.2,-Math.PI/2],[0,-28,8.4,6.2,0],[0,28,8.4,6.2,Math.PI],
        [-38,-28,7.8,6.2,0],[38,-28,7.8,6.2,-Math.PI/2],[-38,28,7.8,6.2,Math.PI/2],[38,28,7.8,6.2,Math.PI],
        [-48,14,7.4,6.0,Math.PI/2],[48,-14,7.4,6.0,-Math.PI/2],[-18,46,7.8,6.0,Math.PI],[18,-46,7.8,6.0,0]
    ];
    houseList.forEach(h=>createHouse(...h));

    if(isPort){
        createPortLandmarks();
        [[-12,-62,0,0],[12,-62,0,1],[-26,-62,0,2],[26,-62,0,3],[-36,0,Math.PI/2,1],[36,0,Math.PI/2,2],[-22,40,0,0],[22,40,0,3]].forEach(c=>createShippingContainer(...c));
    }else{
        [[-22,-36,0,2],[22,-36,0,3],[-36,0,Math.PI/2,0],[36,0,Math.PI/2,1]].forEach(c=>createShippingContainer(...c));
    }

    [[-7,-7,2.3,1.25,2.3],[7,7,2.3,1.25,2.3],[9,-8,2.1,1.2,2.1],[-9,8,2.1,1.2,2.1],[-20,3,2.4,1.25,2.4],[20,-3,2.4,1.25,2.4],[-32,-14,2.3,1.2,2.3],[32,14,2.3,1.2,2.3]].forEach(c=>createCrate(...c));
    [[-6,-6],[6,-6],[-6,6],[6,6],[-6,-25],[6,-25],[-6,25],[6,25],[-25,-6],[25,-6],[-25,6],[25,6]].forEach(([x,z])=>createLampPost(x,z));

    const trees=isPort
        ?[[-24,-24],[24,-24],[-24,24],[24,24],[-35,-44],[35,-44],[-35,44],[35,44],[-60,-26],[60,26],[-60,26],[60,-26]]
        :[[-12,-24],[12,-24],[-12,24],[12,24],[-24,-24],[24,-24],[-24,24],[24,24],[-36,-42],[36,-42],[-36,42],[36,42],[-54,-20],[54,20],[-54,20],[54,-20],[0,-48],[0,48]];
    trees.forEach(([x,z])=>createTree(x,z));

    createWatchTower(0,-15);createWatchTower(0,16);
    createPortGenerator(0,-4.5,1);createPortGenerator(0,4.5,2);
    createVillageNPCs(isPort);createAntennas();createMilitaryChest();
    [[-12,-12],[12,-12],[-12,12],[12,12],[-19,0],[19,0],[0,-22],[0,22],[-24,-42],[24,-42],[-34,0],[34,0]].forEach(([x,z])=>createExplosiveBarrel(x,z));

    $('village-badge').innerText=isPort?'A2':'A1';
    $('pause-village-title').innerText=isPort?'⏸ PAUSA • ALDEA 2 (PUERTO)':'⏸ PAUSA • ALDEA 1 (RURAL)';
    $('btn-switch-village').innerText=isPort?'🔁 VIAJAR A ALDEA 1 (RURAL)':'🔁 VIAJAR A ALDEA 2 (PUERTO)';
}

function showStoryToast(msg,duration=5500){
    const el=$('story-toast');el.innerText=msg;el.style.display='block';
    clearTimeout(showStoryToast._t);showStoryToast._t=setTimeout(()=>el.style.display='none',Math.min(6000,Math.max(5000,duration)));
}

/* JUGADOR */
const player=new THREE.Group();scene.add(player);
const upperBody=new THREE.Group();player.add(upperBody);
const matJacket=new THREE.MeshLambertMaterial({color:0x1e3a5f}),matPants=new THREE.MeshLambertMaterial({color:0x18181b}),matSkin=new THREE.MeshLambertMaterial({color:0xd9a077}),matHair=new THREE.MeshLambertMaterial({color:0x4a3520});
const torso=new THREE.Mesh(new THREE.BoxGeometry(.62,.78,.34),matJacket);torso.position.y=1.15;
const head=new THREE.Mesh(new THREE.BoxGeometry(.36,.38,.36),matSkin);head.position.y=1.76;
const hair=new THREE.Mesh(new THREE.BoxGeometry(.38,.16,.4),matHair);hair.position.set(0,1.92,-.02);
upperBody.add(torso,head,hair);

function makeLeg(x){const p=new THREE.Group();p.position.set(x,.76,0);const m=new THREE.Mesh(new THREE.BoxGeometry(.22,.76,.24),matPants);m.position.y=-.38;p.add(m);player.add(p);return p}
const leftLegPivot=makeLeg(-.17),rightLegPivot=makeLeg(.17);

const rightArmPivot=new THREE.Group();rightArmPivot.position.set(.4,1.44,0);
const rightArm=new THREE.Mesh(new THREE.BoxGeometry(.18,.56,.18),matJacket);rightArm.position.set(0,-.22,.12);rightArm.rotation.x=-Math.PI/4;rightArmPivot.add(rightArm);

const gunGroup=new THREE.Group();gunGroup.position.set(0,-.38,.36);
const gunMeshesContainer=new THREE.Group();gunGroup.add(gunMeshesContainer);

const matMetalDark=new THREE.MeshLambertMaterial({color:0x18181b}),matMetalSteel=new THREE.MeshLambertMaterial({color:0xd1d5db}),matWood=new THREE.MeshLambertMaterial({color:0x78350f}),matPolymer=new THREE.MeshLambertMaterial({color:0x27272a}),matScopeGlass=new THREE.MeshBasicMaterial({color:0x38bdf8}),matOlive=new THREE.MeshLambertMaterial({color:0x166534}),matChainsawOrange=new THREE.MeshLambertMaterial({color:0xea580c});
let gunSlide=new THREE.Mesh(),gunMag=new THREE.Mesh(),chainsawTeeth=[];

function buildDetailedWeaponModel(type){
    gunMeshesContainer.clear();chainsawTeeth=[];
    const g=new THREE.Group();
    const addP=(geo,mat,px,py,pz,rx=0,ry=0,rz=0)=>{const m=new THREE.Mesh(geo,mat);m.position.set(px,py,pz);m.rotation.set(rx,ry,rz);g.add(m);return m};
    if(type==='launcher'){
        gunSlide=addP(new THREE.CylinderGeometry(.09,.09,.78,10),matOlive,0,.04,.22,Math.PI/2);gunMag=addP(new THREE.BoxGeometry(.09,.18,.12),matPolymer,0,-.12,.06);
        addP(new THREE.ConeGeometry(.11,.22,10),matMetalDark,0,.04,.68,Math.PI/2);addP(new THREE.BoxGeometry(.12,.14,.24),matPolymer,0,.04,-.24);
    }else if(type==='chainsaw'){
        gunSlide=addP(new THREE.BoxGeometry(.22,.22,.34),matChainsawOrange,0,.03,.02);gunMag=addP(new THREE.BoxGeometry(.07,.15,.18),matPolymer,0,.02,-.22);
        addP(new THREE.BoxGeometry(.19,.06,.28),matPolymer,0,.15,.01);
        addP(new THREE.BoxGeometry(.018,.12,.56),matMetalSteel,.02,.01,.45);
        const toothMat=new THREE.MeshBasicMaterial({color:0xf8fafc});
        for(let i=0;i<10;i++)chainsawTeeth.push({mesh:addP(new THREE.BoxGeometry(.026,.024,.022),toothMat,0,0,0),phase:i/10});
    }else if(type==='pistol'){
        gunSlide=addP(new THREE.BoxGeometry(.076,.062,.29),matMetalSteel,0,.058,.04);gunMag=addP(new THREE.BoxGeometry(.05,.17,.065),matMetalDark,0,-.11,-.065,.24);
        addP(new THREE.BoxGeometry(.068,.16,.085),matPolymer,0,-.09,-.06,.24);addP(new THREE.BoxGeometry(.072,.055,.28),matPolymer,0,.01,.04);
    }else if(type==='smg'){
        gunSlide=addP(new THREE.BoxGeometry(.09,.02,.02),matMetalSteel,-.03,.05,.04);gunMag=addP(new THREE.BoxGeometry(.044,.28,.058),matMetalDark,0,-.16,.14);
        addP(new THREE.CylinderGeometry(.038,.038,.36,8),matMetalDark,0,.04,.06,Math.PI/2);addP(new THREE.CylinderGeometry(.016,.016,.24,6),matMetalSteel,0,.045,.32,Math.PI/2);
    }else if(type==='shotgun'){
        gunSlide=addP(new THREE.BoxGeometry(.088,.075,.24),matWood,0,.012,.32);gunMag=addP(new THREE.CylinderGeometry(.02,.02,.48,6),matMetalSteel,0,.018,.31,Math.PI/2);
        addP(new THREE.BoxGeometry(.082,.10,.28),matMetalDark,0,.03,.06);addP(new THREE.CylinderGeometry(.024,.024,.54,8),matMetalDark,0,.062,.34,Math.PI/2);
    }else if(type==='rifle'){
        gunSlide=addP(new THREE.BoxGeometry(.078,.095,.32),matMetalDark,0,.03,.06);
        addP(new THREE.BoxGeometry(.068,.14,.28),matWood,0,-.03,-.24,-.14);addP(new THREE.BoxGeometry(.076,.085,.22),matWood,0,.028,.30);
        addP(new THREE.CylinderGeometry(.016,.016,.36,6),matMetalDark,0,.045,.48,Math.PI/2);
        gunMag=addP(new THREE.BoxGeometry(.052,.22,.075),matMetalDark,0,-.12,.14,-.25);
    }else if(type==='sniper'){
        gunSlide=addP(new THREE.CylinderGeometry(.024,.024,.32,8),matMetalDark,0,.125,.10,Math.PI/2);gunMag=addP(new THREE.BoxGeometry(.056,.14,.09),matMetalDark,0,-.08,.08);
        addP(new THREE.BoxGeometry(.08,.10,.42),matOlive,0,.02,.10);addP(new THREE.CylinderGeometry(.02,.017,.62,8),matMetalDark,0,.048,.54,Math.PI/2);
        addP(new THREE.CircleGeometry(.032,8),matScopeGlass,0,.125,.306);
    }
    gunMeshesContainer.add(g);
}
buildDetailedWeaponModel('pistol');

function updateChainsawAnimation(dt){
    if(state.currentWeapon!=='chainsaw'||!chainsawTeeth.length)return;
    const rev=(state.shootHeld||state.fireCooldown>0)?4.8:.7;
    state.chainsawRev=THREE.MathUtils.lerp(state.chainsawRev,rev,dt*10);
    gunMeshesContainer.position.set((Math.random()-.5)*.012*state.chainsawRev,(Math.random()-.5)*.012*state.chainsawRev,0);
    for(const t of chainsawTeeth){
        t.phase=(t.phase+dt*state.chainsawRev)%1;const p=t.phase;
        let z=.18,y=.075;
        if(p<.45){z=.18+(p/.45)*.55}
        else if(p<.55){const ang=Math.PI/2-((p-.45)/.1)*Math.PI;z=.73+Math.cos(ang)*.065;y=.01+Math.sin(ang)*.065}
        else{z=.73-((p-.55)/.45)*.55;y=-.055}
        t.mesh.position.set(.02,y,z);
    }
}

const muzzleFlash=new THREE.PointLight(0xffaa00,0,7);muzzleFlash.position.set(0,.05,.45);
const muzzleMesh=new THREE.Mesh(new THREE.SphereGeometry(.09,6,6),new THREE.MeshBasicMaterial({color:0xffdd44,transparent:true,opacity:0}));muzzleMesh.position.set(0,.05,.35);
const laserBeam=new THREE.Line(new THREE.BufferGeometry().setFromPoints([new THREE.Vector3(0,.02,.2),new THREE.Vector3(0,.02,26)]),new THREE.LineBasicMaterial({color:0xff1111,transparent:true,opacity:.85}));laserBeam.visible=false;
gunGroup.add(muzzleFlash,muzzleMesh,laserBeam);
rightArmPivot.add(gunGroup);upperBody.add(rightArmPivot);

const leftArmPivot=new THREE.Group();leftArmPivot.position.set(-.4,1.44,0);
const leftArm=new THREE.Mesh(new THREE.BoxGeometry(.18,.56,.18),matJacket);leftArm.position.set(0,-.24,0);leftArmPivot.add(leftArm);
const handMedkitGroup=new THREE.Group();
const hmBox=new THREE.Mesh(new THREE.BoxGeometry(.24,.16,.18),new THREE.MeshBasicMaterial({color:0xf8fafc}));
const hmC1=new THREE.Mesh(new THREE.BoxGeometry(.12,.04,.19),new THREE.MeshBasicMaterial({color:0xdc2626}));
const hmC2=new THREE.Mesh(new THREE.BoxGeometry(.04,.11,.19),new THREE.MeshBasicMaterial({color:0xdc2626}));
handMedkitGroup.add(hmBox,hmC1,hmC2);handMedkitGroup.position.set(0,-.48,.14);handMedkitGroup.visible=false;leftArmPivot.add(handMedkitGroup);
upperBody.add(leftArmPivot);

function updateWeaponModelVisuals(){
    gunMeshesContainer.position.set(0,0,0);buildDetailedWeaponModel(state.currentWeapon);
    muzzleMesh.position.z=weapons[state.currentWeapon].barrelLen+.08;updateCameraAspect();
}

function getMissionEntries(){
    const p1=state.villageState[1],p2=state.villageState[2];
    const cur=vProg();
    return [
        `📍 Aldea actual: Aldea ${state.village} (${state.village===1?'Rural':'Puerto Industrial'})`,
        `${p1.bossDefeated?'✅':'⬜'} Aldea 1: Sobrevivir oleadas (${p1.wave}/${p1.maxWaves}) y derrotar al Guardián`,
        `${p2.bossDefeated?'✅':'⬜'} Aldea 2: Sobrevivir oleadas (${p2.wave}/${p2.maxWaves}) y derrotar al Titán Abismal`,
        `${cur.questDone?'✅':'⬜'} Núcleos de combustible aquí: ${cur.suppliesCollected}/${state.suppliesGoal}`,
        `${cur.antennasActive>=state.antennasGoal?'✅':'⬜'} Repetidores calibrados aquí: ${cur.antennasActive}/${state.antennasGoal}`,
        `${state.talkedToElena?'✅':'⬜'} Hablar con Elena en la plaza central`,
        `${state.talkedToSurvivor?'✅':'⬜'} Coordinar con el Superviviente de Radio`,
        `${cur.notesFound>=5?'✅':'⬜'} Bitácoras leídas aquí: ${cur.notesFound}/5`,
        `${state.hasRustyKey?'✅':'⬜'} Tarjeta Militar (15, 16) y Caja RPG`
    ];
}

function updateMissionsInPause(){
    const list=$('pause-mission-list');
    const mini=$('settings-mini-tasks');
    const entries=getMissionEntries();
    if(list)list.innerHTML=entries.map(t=>`<li>${t}</li>`).join('');
    if(mini)mini.innerHTML=entries.map(t=>`<div>${t}</div>`).join('');
}

function setHudForCinematic(active,caption=''){
    state.cinematicActive=active;if(!active)state.cinematicMode='none';
    const d=active?'none':'block';
    ['hud','touch-controls','crosshair'].forEach(id=>$(id).style.display=d);
    $('pause-btn').style.display=active?'none':'flex';
    $('cinematic-bars').style.display=active?'block':'none';
    if(active)$('cine-caption').innerText=caption;else updateCameraAspect();
}

function triggerSuppliesCinematic(){
    const p=vProg();
    if(p.questDone)return;
    p.questDone=true;state.sp+=1;state.medkits+=1;gainXP(180);sfx.playPickup();
    state.cinematicMode='supplies';state.cinematicTimer=0;state.isAiming=false;state.shootHeld=false;
    setHudForCinematic(true,'⛽ ¡NÚCLEOS DE COMBUSTIBLE ASEGURADOS! (+1 SP)');updateHUD();
}
function updateSuppliesCinematic(dt){
    state.cinematicTimer+=dt;const t=state.cinematicTimer;
    if(t>=2.6){
        const gy=getTerrainHeight(player.position.x,player.position.z);
        player.position.y=gy;state.velY=0;state.isGrounded=true;
        setHudForCinematic(false);
        showStoryToast('✅ ¡Núcleos reunidos! Continúa limpiando la aldea y derrota al jefe.',5500);
        showWaveBanner('⛽ ¡COMBUSTIBLE LISTO!',2400);return;
    }
    const ang=t*.65;
    camera.position.lerp(new THREE.Vector3(player.position.x+Math.sin(ang)*4.5,player.position.y+2.6,player.position.z+Math.cos(ang)*4.5),dt*6);
    camera.lookAt(player.position.clone().add(new THREE.Vector3(0,1.3,0)));
}

/* ZOMBIS Y JEFES */
const zombies=[],lootItems=[],particles=[],villagers=[],fireworkRockets=[],molotovProjectiles=[],fireZones=[];
let nearLootItem=null,finalBoss=null;
const zombieTypes={
    walker:{name:'Aldeano Infectado',hpBase:90,speedMin:1.65,speedMax:2.2,scale:1,damage:18,xp:40,skinColor:0x526b5c,clothColor:0x1e3a5f},
    runner:{name:'Corredor',hpBase:68,speedMin:3.6,speedMax:4.5,scale:.95,damage:16,xp:50,skinColor:0x991b1b,clothColor:0x450a0a},
    acid:{name:'Mutante Ácido',hpBase:85,speedMin:3.1,speedMax:3.9,scale:1.04,damage:24,xp:75,skinColor:0xa855f7,clothColor:0x3b0764,isAcid:true},
    brute:{name:'Bruto Blindado',hpBase:250,speedMin:1.25,speedMax:1.65,scale:1.32,damage:34,xp:105,skinColor:0x334155,clothColor:0x0f172a},
    exploder:{name:'Contenedor Bio',hpBase:70,speedMin:3.0,speedMax:3.7,scale:1.06,damage:40,xp:85,skinColor:0x4ade80,clothColor:0x14532d,isExploder:true}
};
const zTorsoGeo=new THREE.BoxGeometry(.72,.86,.44),zHeadGeo=new THREE.BoxGeometry(.46,.46,.46),zLegGeo=new THREE.BoxGeometry(.24,.76,.28),zArmGeo=new THREE.BoxGeometry(.16,.16,.62);
const zHpBgGeo=new THREE.PlaneGeometry(.88,.12),zHpFillGeo=new THREE.PlaneGeometry(.84,.08),zHpBgMat=new THREE.MeshBasicMaterial({color:0x111111,side:THREE.DoubleSide});

function spawnZombie(forcedType=null){
    if(zombies.length>=22)return;
    const p=vProg();
    const r=Math.random(),typeKey=forcedType||(r<.16?'exploder':(r<.36?'acid':(r<.58?'runner':(r>.82?'brute':'walker')))),zType=zombieTypes[typeKey];
    const zGroup=new THREE.Group();
    let sx=0,sz=-24;
    for(let a=0;a<10;a++){const ang=Math.random()*Math.PI*2,dist=23+Math.random()*20,cx=Math.cos(ang)*dist,cz=Math.sin(ang)*dist;if(!checkObstacleCollision(cx,cz,.5,.25)){sx=cx;sz=cz;break}}
    zGroup.position.set(sx,getTerrainHeight(sx,sz),sz);zGroup.scale.setScalar(zType.scale);
    const matZS=new THREE.MeshLambertMaterial({color:zType.skinColor,emissive:zType.isExploder?0x15803d:(zType.isAcid?0x581c87:0x000000)});
    const matZC=new THREE.MeshLambertMaterial({color:zType.clothColor});
    const zTorso=new THREE.Mesh(zTorsoGeo,matZC);zTorso.position.y=1.15;
    const zHead=new THREE.Mesh(zHeadGeo,matZS);zHead.position.y=1.80;
    const zLegL=new THREE.Mesh(zLegGeo,matPants);zLegL.position.set(-.17,.38,0);
    const zLegR=new THREE.Mesh(zLegGeo,matPants);zLegR.position.set(.17,.38,0);
    const hpBg=new THREE.Mesh(zHpBgGeo,zHpBgMat);hpBg.position.y=2.26;
    const hpCol=zType.isExploder?0x4ade80:(zType.isAcid?0xc084fc:(typeKey==='brute'?0xf59e0b:0xef4444));
    const hpFill=new THREE.Mesh(zHpFillGeo,new THREE.MeshBasicMaterial({color:hpCol,side:THREE.DoubleSide}));hpFill.position.set(0,2.26,.01);
    zGroup.add(zTorso,zHead,zLegL,zLegR,hpBg,hpFill);
    for(const ax of [-.38,.38]){const za=new THREE.Mesh(zArmGeo,matZS);za.position.set(ax,1.38,.28);zGroup.add(za)}
    scene.add(zGroup);
    const maxHp=Math.round(zType.hpBase*(1+(p.wave-1)*.18));
    zombies.push({mesh:zGroup,head:zHead,torso:zTorso,legL:zLegL,legR:zLegR,hpBg,hpFill,scale:zType.scale,typeKey,isExploder:!!zType.isExploder,isAcid:!!zType.isAcid,hp:maxHp,maxHp,speed:zType.speedMin+Math.random()*(zType.speedMax-zType.speedMin)+Math.min(.9,p.wave*.07),damage:zType.damage,xpReward:zType.xp,attackCooldown:0,staggerTimer:0,walkPhase:Math.random()*10});
}

function triggerAreaExplosion(center,radius,dmg,colorKey='fire'){
    sfx.playExplosion();
    spawnParticles(center.clone().add(new THREE.Vector3(0,.6,0)),14,colorKey,3.5,.75,7.5);
    const fl=$('damage-flash');fl.style.background='radial-gradient(circle,rgba(251,146,60,.28) 20%,rgba(220,38,38,.55))';fl.style.opacity='.75';
    setTimeout(()=>{fl.style.opacity='0';fl.style.background='radial-gradient(circle,transparent 40%,rgba(200,0,0,.65))'},220);
    for(const b of explosiveBarrels){
        if(!b.exploded&&b.mesh.position.distanceTo(center)<radius){
            b.exploded=true;scene.remove(b.mesh);
            setTimeout(()=>triggerAreaExplosion(new THREE.Vector3(b.x,b.y,b.z),5.5,175,'fire'),90);
        }
    }
    for(let i=zombies.length-1;i>=0;i--){
        const z=zombies[i],d=z.mesh.position.distanceTo(center);
        if(d<=radius){
            const fall=Math.max(.35,1-d/(radius*1.15));
            applyZombieDamage(z,Math.round(dmg*fall),false,z.mesh.position.clone().add(new THREE.Vector3(0,1.2*z.scale,0)),true);
        }
    }
    if(player.position.distanceTo(center)<radius*.72&&colorKey==='fire')damagePlayer(15);
}

function throwMolotov(){
    if(!state.running||state.paused||state.cinematicActive||state.molotovs<=0)return;
    state.molotovs--;updateHUD();
    const mMesh=new THREE.Mesh(new THREE.CylinderGeometry(.09,.11,.26,6),new THREE.MeshBasicMaterial({color:0xf97316}));
    mMesh.position.copy(player.position).add(new THREE.Vector3(0,1.5,0));
    const dir=new THREE.Vector3(Math.sin(cameraYaw)*Math.cos(cameraPitch),-Math.sin(cameraPitch)+.22,Math.cos(cameraYaw)*Math.cos(cameraPitch)).normalize();
    scene.add(mMesh);
    molotovProjectiles.push({mesh:mMesh,vel:dir.multiplyScalar(15.5)});
    sfx.playJump();
}

function spawnVillageBoss(){
    const p=vProg();
    if(p.bossSpawned)return;
    p.bossSpawned=true;
    const isPort=(state.village===2);
    const bossTitle=isPort?'☣️ TITÁN ABISMAL DEL PUERTO (ALDEA 2)':'☣️ COLOSO DE LA ALDEA 1';
    const bossHp=isPort?2200:1650;
    $('boss-title-txt').innerText=bossTitle;
    showWaveBanner(`☣️ ¡${bossTitle}! ☣️`,3400);

    const bossScale=2.65,zGroup=new THREE.Group();zGroup.position.set(0,getTerrainHeight(0,-26),-26);zGroup.scale.setScalar(bossScale);
    const matBS=new THREE.MeshLambertMaterial({color:isPort?0x3b0764:0x14532d}),matBV=new THREE.MeshLambertMaterial({color:isPort?0x0284c7:0xd97706}),matBSh=new THREE.MeshLambertMaterial({color:0x0f172a});
    const addBM=(g,m,x,y,z)=>{const b=new THREE.Mesh(g,m);b.position.set(x,y,z);zGroup.add(b);return b};
    const zTorso=addBM(new THREE.BoxGeometry(1.1,.98,.6),matBS,0,1.22,0);
    for(const sx of [-.25,.25])addBM(new THREE.BoxGeometry(.46,.36,.15),matBS,sx,1.42,.31);
    for(const sx of [-.65,.65])addBM(new THREE.SphereGeometry(.32,6,6),matBV,sx,1.55,0);
    addBM(new THREE.BoxGeometry(.26,.26,.64),new THREE.MeshBasicMaterial({color:0x4ade80}),0,1.32,0);
    const zHead=addBM(new THREE.BoxGeometry(.52,.5,.5),matBS,0,1.94,0);
    const eyeMat=new THREE.MeshBasicMaterial({color:isPort?0x38bdf8:0xfacc15});
    for(const sx of [-.13,.13])addBM(new THREE.BoxGeometry(.1,.05,.04),eyeMat,sx,1.98,.25);
    const armLPivot=new THREE.Group();armLPivot.position.set(-.68,1.52,0);
    const zArmL=new THREE.Mesh(new THREE.BoxGeometry(.34,.88,.34),matBS);zArmL.position.set(0,-.35,.15);zArmL.rotation.x=-.35;armLPivot.add(zArmL);
    const armRPivot=new THREE.Group();armRPivot.position.set(.68,1.52,0);
    const zArmR=new THREE.Mesh(new THREE.BoxGeometry(.36,.9,.36),matBS);zArmR.position.set(0,-.36,.12);zArmR.rotation.x=-.45;armRPivot.add(zArmR);
    const maceGroup=new THREE.Group();maceGroup.position.set(0,-.74,.35);
    const mH=new THREE.Mesh(new THREE.CylinderGeometry(.065,.08,1.55,6),new THREE.MeshLambertMaterial({color:0x1e293b}));mH.rotation.x=Math.PI/2;mH.position.set(0,0,.44);
    const mHd=new THREE.Mesh(new THREE.CylinderGeometry(.3,.3,.6,8),new THREE.MeshBasicMaterial({color:isPort?0xa855f7:0xf97316}));mHd.rotation.z=Math.PI/2;mHd.position.set(0,0,1.1);
    maceGroup.add(mH,mHd);armRPivot.add(maceGroup);zGroup.add(armLPivot,armRPivot);
    const zLegL=addBM(new THREE.BoxGeometry(.35,.78,.37),matBSh,-.27,.39,0),zLegR=addBM(new THREE.BoxGeometry(.35,.78,.37),matBSh,.27,.39,0);
    const hpBg=addBM(new THREE.PlaneGeometry(1.35,.14),zHpBgMat,0,2.42,0);
    const hpFill=addBM(new THREE.PlaneGeometry(1.28,.10),new THREE.MeshBasicMaterial({color:isPort?0xc084fc:0xf59e0b,side:THREE.DoubleSide}),0,2.42,.01);
    scene.add(zGroup);
    const bossObj={mesh:zGroup,head:zHead,torso:zTorso,legL:zLegL,legR:zLegR,armLPivot,armRPivot,maceGroup,hpBg,hpFill,scale:bossScale,typeKey:'boss',isBoss:true,hp:bossHp,maxHp:bossHp,speed:2.55,damage:isPort?48:38,xpReward:650,attackCooldown:0,isSlamming:false,slamTimer:0,slamHitDone:false,staggerTimer:0,walkPhase:0,idlePhase:0};
    zombies.push(bossObj);finalBoss=bossObj;$('boss-hud').style.display='block';updateBossHUD();
}
function updateBossHUD(){if(!finalBoss)return;$('boss-hp-fill').style.width=`${Math.max(0,(finalBoss.hp/finalBoss.maxHp)*100)}%`;$('boss-hp-txt').innerText=`${Math.max(0,finalBoss.hp)} / ${finalBoss.maxHp}`}

/* CELEBRACIÓN Y EXTRACCIÓN */
let celebrationActive=false,fireworkTimer=0,kissGirl=null,kissSoundPlayed=false;
function spawnVillagersAndFireworks(cx,cz){
    clearCelebration();
    if(elenaNpcGroup)elenaNpcGroup.visible=false;
    celebrationActive=true;fireworkTimer=.15;kissSoundPlayed=false;
    const configs=[
        {dx:-3.4,dz:2.2,sc:1.0,shirt:0x0284c7,pants:0x1e293b,hair:0x451a03,isKissGirl:false},
        {dx:3.4,dz:2.2,sc:1.0,shirt:0xd97706,pants:0x0f172a,hair:0x78350f,isKissGirl:false},
        {dx:-1.9,dz:2.9,sc:.94,shirt:0xec4899,pants:0x1e3a8a,hair:0x3b1d0a,isKissGirl:true},
        {dx:2.0,dz:3.6,sc:.72,shirt:0x10b981,pants:0x334155,hair:0x5c2d0c,isKissGirl:false},
        {dx:0,dz:4.4,sc:1.02,shirt:0xe11d48,pants:0x1f2937,hair:0x18181b,isKissGirl:false},
        {dx:-4.4,dz:-1.0,sc:.74,shirt:0xf59e0b,pants:0x0284c7,hair:0x3f2305,isKissGirl:false}
    ];
    configs.forEach((c,idx)=>{
        const vg=new THREE.Group();
        const vx=cx+c.dx,vz=cz+c.dz;
        vg.position.set(vx,getTerrainHeight(vx,vz),vz);
        vg.scale.setScalar(c.sc);
        const sMat=new THREE.MeshLambertMaterial({color:c.shirt}),pMat=new THREE.MeshLambertMaterial({color:c.pants}),hMat=new THREE.MeshLambertMaterial({color:c.hair});
        const vBody=new THREE.Mesh(new THREE.BoxGeometry(.54,.74,.32),sMat);vBody.position.y=1.1;
        const vHead=new THREE.Mesh(new THREE.BoxGeometry(.34,.34,.34),matSkin);vHead.position.y=1.68;
        const vHair=new THREE.Mesh(new THREE.BoxGeometry(.36,.16,.36),hMat);vHair.position.set(0,1.83,-.02);
        const vLegL=new THREE.Mesh(new THREE.BoxGeometry(.2,.72,.22),pMat);vLegL.position.set(-.15,.36,0);
        const vLegR=new THREE.Mesh(new THREE.BoxGeometry(.2,.72,.22),pMat);vLegR.position.set(.15,.36,0);
        const armL=new THREE.Mesh(new THREE.BoxGeometry(.16,.5,.16),sMat);armL.position.set(-.38,1.35,0);armL.rotation.z=.75;
        const armR=new THREE.Mesh(new THREE.BoxGeometry(.16,.5,.16),sMat);armR.position.set(.38,1.35,0);armR.rotation.z=-.75;
        vg.add(vBody,vHead,vHair,vLegL,vLegR,armL,armR);
        if(c.isKissGirl){
            const pony=new THREE.Mesh(new THREE.BoxGeometry(.16,.36,.16),hMat);pony.position.set(0,1.68,-.22);
            const bow=new THREE.Mesh(new THREE.BoxGeometry(.18,.08,.08),new THREE.MeshBasicMaterial({color:0xf43f5e}));bow.position.set(0,1.92,.06);
            vg.add(pony,bow);
            kissGirl={mesh:vg,head:vHead,armL,armR,startX:vx,startZ:vz};
        }
        scene.add(vg);
        villagers.push({mesh:vg,armL,armR,phase:idx*1.1,isKissGirl:c.isKissGirl});
    });

    state.cinematicMode='kiss';state.cinematicTimer=0;state.isAiming=false;state.shootHeld=false;
    player.rotation.y=0;
    setHudForCinematic(true,'💋 ¡ELENA CELEBRA LA VICTORIA CON UN BESO BAJO LOS FUEGOS ARTIFICIALES! 🎆');
}

function updateKissCinematic(dt){
    state.cinematicTimer+=dt;const t=state.cinematicTimer;
    updateCelebration(dt,true);
    if(kissGirl){
        const targetX=player.position.x-.46,targetZ=player.position.z+.42;
        if(t<1.8){
            const k=t/1.8;
            kissGirl.mesh.position.x=THREE.MathUtils.lerp(kissGirl.startX,targetX,k);
            kissGirl.mesh.position.z=THREE.MathUtils.lerp(kissGirl.startZ,targetZ,k);
            kissGirl.mesh.rotation.y=Math.atan2(player.position.x-kissGirl.mesh.position.x,player.position.z-kissGirl.mesh.position.z);
            kissGirl.armL.rotation.z=.25;kissGirl.armR.rotation.z=-.25;
        }else if(t<3.6){
            const lean=Math.sin(((t-1.8)/1.8)*Math.PI);
            kissGirl.mesh.position.set(targetX+lean*.14,player.position.y,targetZ-lean*.12);
            kissGirl.mesh.rotation.z=-lean*.18;kissGirl.head.rotation.z=-lean*.22;
            player.rotation.y=THREE.MathUtils.lerp(player.rotation.y,-.35,dt*6);
            if(!kissSoundPlayed&&t>=2.4){kissSoundPlayed=true;sfx.playKiss();spawnParticles(player.position.clone().add(new THREE.Vector3(-.15,1.88,.15)),18,'heart',1.5,1.4,2.4)}
        }else{kissGirl.mesh.rotation.z=0;kissGirl.head.rotation.z=0}
    }
    const camPos=new THREE.Vector3(player.position.x+2.4,player.position.y+1.75,player.position.z+3.1);
    camera.position.lerp(camPos,dt*5);camera.lookAt(player.position.x-.15,player.position.y+2.2,player.position.z);
    if(t>=5.4){
        setHudForCinematic(false);cameraPitch=-.32;
        const otherV=state.village===1?2:1;
        showWaveBanner(`🎆 ¡ALDEA ${state.village} COMPLETADA!`,3200);
        showStoryToast(`🎆 ¡Victoria en Aldea ${state.village}! Abre Pausa [⏸] para viajar a la Aldea ${otherV}.`,5800);
    }
}

function launchFireworkRocket(origin){
    const colors=['fwPink','fwCyan','fwGold','fwLime'];
    const matKey=colors[Math.floor(Math.random()*colors.length)];
    const rMesh=new THREE.Mesh(new THREE.CylinderGeometry(.05,.05,.45,6),particleMatCache[matKey]);
    rMesh.position.set(origin.x+(Math.random()-.5)*18,origin.y+1.5,origin.z+(Math.random()-.5)*18);
    scene.add(rMesh);
    fireworkRockets.push({mesh:rMesh,vy:13.5+Math.random()*4,targetY:origin.y+12.5+Math.random()*6,matKey});
}
function updateCelebration(dt,skipKissGirl=false){
    if(elenaNpcGroup&&elenaNpcGroup.visible)elenaArmL.rotation.z=.35+Math.sin(performance.now()*.004)*.15;
    if(!celebrationActive)return;
    for(const v of villagers){
        if(skipKissGirl&&v.isKissGirl)continue;
        v.phase+=dt*7;v.mesh.rotation.y=Math.sin(v.phase*.4)*.5;
        v.armL.rotation.z=.6+Math.sin(v.phase)*.45;v.armR.rotation.z=-.6-Math.sin(v.phase)*.45;
        v.mesh.position.y=getTerrainHeight(v.mesh.position.x,v.mesh.position.z)+Math.abs(Math.sin(v.phase*.8))*.16;
    }
    fireworkTimer-=dt;
    if(fireworkTimer<=0){fireworkTimer=.48+Math.random()*.45;launchFireworkRocket(player.position)}
    for(let i=fireworkRockets.length-1;i>=0;i--){
        const rk=fireworkRockets[i];rk.mesh.position.y+=rk.vy*dt;
        if(rk.mesh.position.y>=rk.targetY){
            const bp=rk.mesh.position.clone();scene.remove(rk.mesh);fireworkRockets.splice(i,1);
            sfx.playFirework();spawnParticles(bp,22,rk.matKey,2.5,1.2,8.8);
        }
    }
}
function clearCelebration(){
    celebrationActive=false;kissGirl=null;
    if(elenaNpcGroup)elenaNpcGroup.visible=true;
    villagers.forEach(v=>scene.remove(v.mesh));villagers.length=0;
    fireworkRockets.forEach(r=>scene.remove(r.mesh));fireworkRockets.length=0;
}

let heliGroup=null,heliMainRotor=null,heliTailRotor=null,heliRope=null,savedGroundX=0,savedGroundZ=0;
function startHelicopterCinematic(){
    const p=vProg();
    p.bossDefeated=true;state.cinematicMode='heli';state.cinematicTimer=0;
    savedGroundX=player.position.x;savedGroundZ=player.position.z;
    state.isAiming=state.isReloading=state.isHealing=false;
    $('boss-hud').style.display='none';
    setHudForCinematic(true,`🚁 ¡JEFE DE ALDEA ${state.village} DERROTADO! HELICÓPTERO DE RESCATE LLEGANDO...`);
    heliGroup=new THREE.Group();
    const mBody=new THREE.MeshLambertMaterial({color:0x0c4a6e}),mSkid=new THREE.MeshLambertMaterial({color:0x0f172a});
    const addH=(g,m,x,y,z)=>{const b=new THREE.Mesh(g,m);b.position.set(x,y,z);heliGroup.add(b)};
    addH(new THREE.BoxGeometry(2.4,2.0,5.4),mBody,0,0,0);addH(new THREE.BoxGeometry(2.1,1.5,1.8),new THREE.MeshBasicMaterial({color:0x38bdf8}),0,-.1,3.1);
    addH(new THREE.BoxGeometry(.65,.7,4.8),mBody,0,.3,-4.8);addH(new THREE.BoxGeometry(.25,1.6,.9),mBody,0,.9,-7.0);
    for(const sx of [-1.15,1.15])addH(new THREE.BoxGeometry(.18,.18,4.6),mSkid,sx,-1.45,.4);
    heliMainRotor=new THREE.Group();heliMainRotor.position.set(0,1.25,.2);
    heliMainRotor.add(new THREE.Mesh(new THREE.BoxGeometry(10.5,.08,.42),mSkid),new THREE.Mesh(new THREE.BoxGeometry(.42,.08,10.5),mSkid));
    heliTailRotor=new THREE.Group();heliTailRotor.position.set(.25,1.1,-7.0);heliTailRotor.add(new THREE.Mesh(new THREE.BoxGeometry(.08,2.2,.22),mSkid));
    heliRope=new THREE.Mesh(new THREE.CylinderGeometry(.06,.06,11.5,6),new THREE.MeshLambertMaterial({color:0xfacc15}));
    heliRope.position.set(0,-5.8,.3);heliRope.scale.y=.01;heliRope.visible=false;
    heliGroup.add(heliMainRotor,heliTailRotor,heliRope);heliGroup.position.set(savedGroundX-32,24,savedGroundZ-28);scene.add(heliGroup);
}
function updateHelicopterCinematic(dt){
    state.cinematicTimer+=dt;const t=state.cinematicTimer;const p=vProg();
    if(heliMainRotor)heliMainRotor.rotation.y+=dt*26;if(heliTailRotor)heliTailRotor.rotation.x+=dt*32;
    if(Math.floor(t*5)!==Math.floor((t-dt)*5))sfx.playHelicopter();
    const tx=savedGroundX,tz=savedGroundZ,baseY=getTerrainHeight(tx,tz),hoverY=baseY+11.2,cap=$('cine-caption');
    if(t<3){
        const e=1-Math.pow(1-Math.min(1,t/3),3);
        heliGroup.position.set(THREE.MathUtils.lerp(tx-32,tx,e),THREE.MathUtils.lerp(24,hoverY,e),THREE.MathUtils.lerp(tz-28,tz,e));
        heliGroup.rotation.y=Math.atan2(tx-heliGroup.position.x,tz-heliGroup.position.z);
        if(!p.extractionEscortSpawned&&t>=.8){p.extractionEscortSpawned=true;for(let i=0;i<6;i++)spawnZombie(i%2===0?'acid':'runner')}
    }
    else if(t<4.5){cap.innerText='🪢 ¡SOGA DE RESCATE LANZADA! ¡RESISTE!';const k=(t-3)/1.5;heliRope.visible=true;heliRope.scale.y=Math.max(.01,k);heliRope.position.y=-5.6*k}
    else if(t<7.8){cap.innerText='🧗 ASCENDIENDO AL HELICÓPTERO...';const k=(t-4.5)/3.3;player.position.set(tx,THREE.MathUtils.lerp(baseY,hoverY-1.4,k),tz+.3);const w=Math.sin(t*11);rightArmPivot.rotation.x=-2.4+w*.45;leftArmPivot.rotation.x=-2.4-w*.45;leftLegPivot.rotation.x=w*.55;rightLegPivot.rotation.x=-w*.55}
    else if(t<10.2){cap.innerText=`🎉 ¡ALDEA ${state.village} ASEGURADA! CELEBRACIÓN EN CAMINO...`;const k=(t-7.8)/2.4;heliGroup.position.y=hoverY+k*24;heliGroup.position.z=tz+k*34;player.position.y=heliGroup.position.y-1.4;player.position.z=heliGroup.position.z+.3}
    else{
        if(heliGroup){scene.remove(heliGroup);heliGroup=null}
        zombies.forEach(z=>scene.remove(z.mesh));zombies.length=0;
        player.position.set(tx,baseY,tz);state.velY=0;state.isGrounded=true;
        rightArmPivot.rotation.z=leftArmPivot.rotation.z=torso.rotation.x=0;
        spawnVillagersAndFireworks(tx,tz);
        return;
    }
    const ang=t*.45;camera.position.lerp(new THREE.Vector3(player.position.x+Math.sin(ang)*11,Math.max(baseY+3.2,player.position.y+3.5),player.position.z+Math.cos(ang)*11),dt*6);camera.lookAt(player.position.x,player.position.y+2.5,player.position.z);
}

function showWaveBanner(text,duration=2200){const b=$('wave-banner');b.innerText=text;b.style.display='block';clearTimeout(showWaveBanner._t);showWaveBanner._t=setTimeout(()=>b.style.display='none',duration)}
function findSafeOutdoorPos(x,z){
    if(!isInsideAnyHouseArea(x,z))return new THREE.Vector3(x,getTerrainHeight(x,z),z);
    for(const [dx,dz] of [[5,0],[-5,0],[0,5],[0,-5],[6,6],[-6,-6],[6,-6],[-6,6],[8,0],[-8,0],[0,8],[0,-8]])if(!isInsideAnyHouseArea(x+dx,z+dz)&&!checkObstacleCollision(x+dx,z+dz,0,.3))return new THREE.Vector3(x+dx,getTerrainHeight(x+dx,z+dz),z+dz);
    return new THREE.Vector3(0,0,2);
}

const storyNotes=[
    '"Bitácora 1: Asegura los 3 núcleos de combustible y calibra los repetidores para mantener la comunicación."',
    '"Bitácora 2: Los mutantes morados escupen ácido corrosivo. ¡Mantenlos a distancia!"',
    '"Bitácora 3: Los generadores centrales emiten un pulso eléctrico [E] contra las hordas cercanas."',
    '"Bitácora 4: La Tarjeta Militar está en el almacén sureste (15, 16) para abrir la caja del RPG."',
    '"Bitácora 5: Puedes alternar entre Aldea 1 y Aldea 2 desde Pausa para completar ambas."'
];

function spawnLoot(pos,forceType=null,noteText=null){
    const sp=noteText?new THREE.Vector3(pos.x,getTerrainHeight(pos.x,pos.z),pos.z):findSafeOutdoorPos(pos.x,pos.z),type=forceType||(Math.random()<.65?'ammo':'medkit'),group=new THREE.Group();group.position.set(sp.x,sp.y+.35,sp.z);
    const addRing=(r1,r2,col)=>{const rg=new THREE.Mesh(new THREE.RingGeometry(r1,r2,12),new THREE.MeshBasicMaterial({color:col,side:THREE.DoubleSide}));rg.rotation.x=-Math.PI/2;rg.position.y=-.25;group.add(rg)};
    if(type==='supply'){group.add(new THREE.Mesh(new THREE.CylinderGeometry(.22,.22,.44,8),new THREE.MeshLambertMaterial({color:0x0284c7})),new THREE.Mesh(new THREE.CylinderGeometry(.24,.24,.1,8),new THREE.MeshBasicMaterial({color:0x38bdf8})));addRing(.56,.74,0x38bdf8)}
    else if(type==='note'){group.add(new THREE.Mesh(new THREE.BoxGeometry(.44,.06,.34),new THREE.MeshBasicMaterial({color:0xfef08a})));addRing(.45,.62,0xfacc15)}
    else if(type==='key'){group.add(new THREE.Mesh(new THREE.BoxGeometry(.34,.04,.22),new THREE.MeshBasicMaterial({color:0x38bdf8})),new THREE.Mesh(new THREE.BoxGeometry(.34,.04,.06),new THREE.MeshBasicMaterial({color:0xfacc15})));addRing(.48,.66,0x38bdf8)}
    else if(type==='molotov'){group.add(new THREE.Mesh(new THREE.CylinderGeometry(.12,.14,.34,6),new THREE.MeshBasicMaterial({color:0xf97316})));addRing(.42,.58,0xfb923c)}
    else if(type==='medkit'){group.add(new THREE.Mesh(new THREE.BoxGeometry(.48,.32,.36),new THREE.MeshBasicMaterial({color:0xf8fafc})),new THREE.Mesh(new THREE.BoxGeometry(.24,.07,.38),new THREE.MeshBasicMaterial({color:0xdc2626})),new THREE.Mesh(new THREE.BoxGeometry(.07,.22,.38),new THREE.MeshBasicMaterial({color:0xdc2626})))}
    else if(type==='ammo'){group.add(new THREE.Mesh(new THREE.BoxGeometry(.42,.28,.3),new THREE.MeshLambertMaterial({color:0x1e3a8a})),new THREE.Mesh(new THREE.BoxGeometry(.44,.07,.32),new THREE.MeshBasicMaterial({color:0x38bdf8})))}
    else if(type==='chainsaw'){const bar=new THREE.Mesh(new THREE.BoxGeometry(.03,.14,.58),new THREE.MeshBasicMaterial({color:0xd1d5db}));bar.position.set(0,0,.45);group.add(new THREE.Mesh(new THREE.BoxGeometry(.26,.24,.38),new THREE.MeshLambertMaterial({color:0xea580c})),bar);addRing(.56,.72,0xf97316)}
    else{
        const isLong=type==='rifle'||type==='sniper',col=type==='sniper'?0x166534:(type==='rifle'?0x78350f:0x27272a);
        const rec=new THREE.Mesh(new THREE.BoxGeometry(.11,.13,isLong?.48:.36),new THREE.MeshLambertMaterial({color:col}));
        const brl=new THREE.Mesh(new THREE.CylinderGeometry(.025,.025,isLong?.55:.35,6),matMetalDark);brl.rotation.x=Math.PI/2;brl.position.set(0,.03,isLong?.38:.26);
        group.add(rec,brl);addRing(.52,.66,isLong?0x38bdf8:0xf97316);
    }
    worldGroup.add(group);lootItems.push({mesh:group,type,noteText});
}

function populateVillageLoot(){
    const p=vProg(),isPort=(state.village===2);
    [
        [3.0,-3.8,'chainsaw'],[-4.5,-4.5,'smg'],[5.5,-4.5,'rifle'],[-9,-9,'shotgun'],[10,10,'sniper'],
        [-22,9,'rifle'],[22,-10,'shotgun'],[-31,-19,'chainsaw'],[31,-19,'sniper'],[-31,19,'rifle'],
        [31,19,'shotgun'],[0,-38,'sniper'],[0,38,'rifle'],[-48,-22,'shotgun'],[48,22,'sniper'],
        [-48,24,'smg'],[48,-24,'rifle'],[-42,56,'rifle'],[42,56,'shotgun']
    ].concat(isPort?[[-14,-68,'chainsaw'],[14,-68,'sniper']]:[[-24,-54,'chainsaw'],[24,-54,'sniper']]).forEach(([x,z,t])=>spawnLoot(new THREE.Vector3(x,0,z),t));

    if(!p.questDone){
        [[-22,-12],[22,12],[0,24]].forEach(([x,z])=>spawnLoot(new THREE.Vector3(x,0,z),'supply'));
    }
    if(!state.hasRustyKey)spawnLoot(new THREE.Vector3(15,0,16),'key');
    spawnLoot(new THREE.Vector3(-15,0,-15),'note',storyNotes[0]);
    spawnLoot(new THREE.Vector3(15,0,-15),'note',storyNotes[1]);
    spawnLoot(new THREE.Vector3(0,0,-15),'note',storyNotes[2]);
    spawnLoot(new THREE.Vector3(-16,0,15),'note',storyNotes[3]);
    spawnLoot(new THREE.Vector3(0,0,30),'note',storyNotes[4]);

    [
        [-3.5,4.5,'molotov'],[4.5,4.5,'molotov'],[-18,-18,'molotov'],[18,18,'molotov'],[-36,18,'molotov'],[36,-18,'molotov'],[0,-52,'molotov'],[0,54,'molotov'],
        [-10,-7,'ammo'],[10,-7,'medkit'],[-10,7,'medkit'],[10,7,'ammo'],
        [-14,-22,'ammo'],[14,-22,'medkit'],[-14,22,'medkit'],[14,22,'ammo'],
        [-24,0,'ammo'],[24,0,'medkit'],[0,-24,'medkit'],[0,24,'ammo'],
        [-34,-24,'ammo'],[34,-24,'medkit'],[-34,24,'medkit'],[34,24,'ammo'],
        [-44,-12,'ammo'],[44,-12,'medkit'],[-44,12,'medkit'],[44,12,'ammo'],
        [-52,-36,'medkit'],[52,-36,'ammo'],[-52,36,'ammo'],[52,36,'medkit'],
        [-24,-66,'medkit'],[24,-66,'ammo'],[-38,-66,'ammo'],[38,-66,'medkit'],
        [-28,54,'medkit'],[28,54,'ammo'],[-54,0,'medkit'],[54,0,'ammo']
    ].forEach(([x,z,t])=>spawnLoot(new THREE.Vector3(x,0,z),t));
}

function collectNearLoot(){
    const p=vProg();
    if(nearGenerator&&nearGenerator.cooldown<=0){activateGenerator(nearGenerator);return}
    if(nearElena){
        state.talkedToElena=true;sfx.playPickup();updateMissionsInPause();
        showStoryToast('💖 Elena: "¡Sigamos adelante! Recorre ambas aldeas y mantente firme."',5600);
        return;
    }
    if(nearSurvivor){
        state.talkedToSurvivor=true;sfx.playPickup();updateMissionsInPause();
        showStoryToast('📻 Superviviente: "Reúne los 3 núcleos y calibra los 3 repetidores de la aldea."',5600);
        return;
    }
    if(nearAntenna&&!nearAntenna.active){
        nearAntenna.active=true;p.antennasActive++;
        nearAntenna.light.material.color.setHex(0x4ade80);nearAntenna.ring.material.color.setHex(0x4ade80);
        gainXP(90);sfx.playPickup();updateMissionsInPause();
        showStoryToast(`📡 ¡Repetidor ${p.antennasActive}/${state.antennasGoal} calibrado en Aldea ${state.village}!`,5200);
        return;
    }
    if(nearMilitaryChest&&!p.chestOpened){
        if(!state.hasRustyKey){showStoryToast('🔒 Caja blindada: busca la Tarjeta Militar en el almacén sureste (15, 16).',5200);return}
        p.chestOpened=true;
        if(militaryChestLid)militaryChestLid.rotation.x=-1.4;
        weapons.launcher.unlocked=true;weapons.launcher.ammo=weapons.launcher.maxAmmo;weapons.launcher.reserve=20;
        switchWeapon('launcher');sfx.playPickup();updateHUD();updateMissionsInPause();
        showStoryToast('🚀 ¡CAJA ABIERTA! Obtuviste el Lanzagranadas RPG.',5200);
        return;
    }
    if(!nearLootItem)return;
    const idx=lootItems.indexOf(nearLootItem);
    if(idx>-1){
        const t=nearLootItem.type,nt=nearLootItem.noteText;
        if(t==='supply'){
            p.suppliesCollected++;
            if(p.suppliesCollected>=state.suppliesGoal&&!p.questDone){worldGroup.remove(nearLootItem.mesh);lootItems.splice(idx,1);nearLootItem=null;$('ctrl-pickup').style.display='none';triggerSuppliesCinematic();return}
            showStoryToast(`⛽ Núcleo de combustible (${p.suppliesCollected}/${state.suppliesGoal}).`,5000);
        }else if(t==='key'){state.hasRustyKey=true;showStoryToast('💳 ¡Tarjeta Militar recogida!',5400)}
        else if(t==='note'){p.notesFound++;gainXP(60);showStoryToast(`📜 Bitácora ${p.notesFound}/5: ${nt}`,5800)}
        else if(t==='molotov'){state.molotovs+=2;showStoryToast('🔥 +2 Cócteles Molotov [G o botón FUEGO].',5000)}
        else if(t==='ammo'){['pistol','launcher','smg','shotgun','rifle','sniper'].forEach(k=>weapons[k].reserve+=weapons[k].maxAmmo);weapons.chainsaw.ammo=weapons.chainsaw.maxAmmo}
        else if(t==='medkit')state.medkits++;
        else if(weapons[t]){weapons[t].unlocked=true;if(t==='chainsaw')weapons[t].ammo=weapons.chainsaw.maxAmmo;else weapons[t].reserve+=weapons[t].maxAmmo;switchWeapon(t)}
        sfx.playPickup();worldGroup.remove(nearLootItem.mesh);lootItems.splice(idx,1);nearLootItem=null;$('ctrl-pickup').style.display='none';updateHUD();updateMissionsInPause();
    }
}

function spawnParticles(pos,count,matKey,vyBase,life,spreadV=4){
    const mat=particleMatCache[matKey]||particleMatCache.red;
    for(let i=0;i<count;i++){
        if(particles.length>=65){const old=particles.shift();scene.remove(old.mesh)}
        const p=new THREE.Mesh(sharedParticleGeo,mat);p.position.copy(pos);scene.add(p);
        particles.push({mesh:p,vel:new THREE.Vector3((Math.random()-.5)*spreadV,vyBase+Math.random()*2.8,(Math.random()-.5)*spreadV),life});
    }
}
const spawnBloodParticles=(pos,count,hs)=>spawnParticles(pos,count,hs?'gold':'red',1,.4,4);
const spawnHealParticles=(pos,count)=>spawnParticles(pos,count,'electric',1.8,.7,.8);

function showFloatingDamage(worldPos,dmg,isHeadshot){
    const proj=worldPos.clone().project(camera);if(proj.z>1)return;
    const el=document.createElement('div');el.className='dmg-popup';
    el.style.left=`${(proj.x*.5+.5)*window.innerWidth}px`;el.style.top=`${(-proj.y*.5+.5)*window.innerHeight}px`;
    el.style.color=isHeadshot?'#facc15':'#fff';el.style.fontSize=isHeadshot?'21px':'15px';
    el.innerText=isHeadshot?`💥 CRÍTICO -${dmg}`:`-${dmg}`;
    $('game-container').appendChild(el);setTimeout(()=>el.remove(),650);
}

function updateAimAssist(dt){
    const ch=$('crosshair');
    if(!state.aimAssist||!zombies.length){state.lockedZombie=null;ch.classList.remove('locked');return}
    const w=weapons[state.currentWeapon],maxDist=w.isMelee?7.5:w.range,camFwd=new THREE.Vector3(0,0,-1).applyQuaternion(camera.quaternion);
    let best=null,bestScore=Infinity;
    for(const z of zombies){
        const toC=z.mesh.position.clone().add(new THREE.Vector3(0,1.18*z.scale,0)).sub(camera.position),dist=toC.length();
        if(dist>maxDist||dist<1.1)continue;
        const ang=camFwd.angleTo(toC.clone().normalize());
        if(ang<(state.isAiming?.25:.18)){const sc=ang*10+dist*.04;if(sc<bestScore){bestScore=sc;best=z}}
    }
    state.lockedZombie=best;
    if(best){
        ch.classList.add('locked');
        const toZ=new THREE.Vector3().subVectors(best.mesh.position,player.position);
        cameraYaw=lerpAngle(cameraYaw,Math.atan2(toZ.x,toZ.z),dt*(state.isAiming?11:5.5));
        if(cameraPitch>.22)cameraPitch=THREE.MathUtils.lerp(cameraPitch,.08,dt*6);else if(cameraPitch<-.22)cameraPitch=THREE.MathUtils.lerp(cameraPitch,-.05,dt*6);
    }else ch.classList.remove('locked');
}

function switchWeapon(forceKey=null){
    if(state.isReloading)return;
    const order=['pistol','launcher','chainsaw','smg','shotgun','rifle','sniper'].filter(k=>weapons[k].unlocked);
    state.currentWeapon=(forceKey&&weapons[forceKey]?.unlocked)?forceKey:order[(order.indexOf(state.currentWeapon)+1)%order.length];
    updateWeaponModelVisuals();updateHUD();updatePauseUI();
}
function triggerJump(){if(!state.running||state.paused||!state.isGrounded)return;if(state.isCrouching)toggleCrouch(false);state.velY=6.8;state.isGrounded=false;sfx.playJump()}
function toggleCrouch(forceVal=null){if(!state.running||state.paused)return;state.isCrouching=forceVal!==null?forceVal:!state.isCrouching;$('ctrl-crouch').classList.toggle('active',state.isCrouching)}
function toggleAim(forceVal=null){if(!state.running||state.paused)return;state.isAiming=forceVal!==null?forceVal:!state.isAiming;$('ctrl-aim').classList.toggle('active',state.isAiming);updateCameraAspect()}

function startReload(){
    const w=weapons[state.currentWeapon];
    if(w.isMelee||state.isReloading||w.ammo>=w.maxAmmo||w.reserve<=0)return;
    state.isReloading=true;state.reloadTimer=state.reloadSoundStage=0;$('reload-indicator').style.display='block';sfx.playReloadStep(420);
}
function updateReloadAnimation(dt){
    const w=weapons[state.currentWeapon],total=Math.max(.65,w.reloadTime*state.reloadSpeedMult);
    if(!state.isReloading){if(!w.isMelee){gunMag.position.set(0,-.12,-.08);gunMag.visible=true;gunSlide.position.z=THREE.MathUtils.lerp(gunSlide.position.z,(w.barrelLen-.32)/2,dt*18)}return}
    state.reloadTimer+=dt;const p=Math.min(1,state.reloadTimer/total);
    if(p<.35){const k=p/.35;rightArmPivot.rotation.x=THREE.MathUtils.lerp(-Math.PI/2,-.6,k);rightArmPivot.rotation.z=THREE.MathUtils.lerp(0,.45,k);gunMag.position.y=-.12-k*.35;leftArmPivot.rotation.x=THREE.MathUtils.lerp(-.4,-.2,k)}
    else if(p<.75){const k=(p-.35)/.4;if(state.reloadSoundStage===0){sfx.playReloadStep(680);state.reloadSoundStage=1}rightArmPivot.rotation.z=.45;leftArmPivot.rotation.x=THREE.MathUtils.lerp(-.2,-1.15,k);leftArmPivot.rotation.z=THREE.MathUtils.lerp(0,-.45,k);gunMag.position.y=THREE.MathUtils.lerp(-.45,-.12,k)}
    else{const k=(p-.75)/.25;if(state.reloadSoundStage===1){sfx.playReloadStep(920);state.reloadSoundStage=2}gunSlide.position.z=((w.barrelLen-.32)/2)-Math.sin(k*Math.PI)*.09;rightArmPivot.rotation.z=THREE.MathUtils.lerp(.45,0,k);leftArmPivot.rotation.z=THREE.MathUtils.lerp(-.45,0,k)}
    if(p>=1){const load=Math.min(w.maxAmmo-w.ammo,w.reserve);w.ammo+=load;w.reserve-=load;state.isReloading=false;$('reload-indicator').style.display='none';updateHUD()}
}

function applyZombieDamage(z,dmg,hs,pos,fromExplosion=false){
    z.hp-=dmg;z.staggerTimer=z.isBoss?.025:(z.typeKey==='brute'?.06:(hs?.32:.13));
    const pct=Math.max(0,z.hp/z.maxHp);z.hpFill.scale.x=Math.max(.001,pct);z.hpFill.position.x=-(1-pct)*(z.isBoss?.64:.42);
    if(z.isBoss)updateBossHUD();
    showFloatingDamage(pos,dmg,hs);spawnBloodParticles(pos,hs?6:3,hs);if(z.hp<=0)killZombie(z,fromExplosion);
}

function shoot(){
    if(!state.running||state.paused||state.editingHud||state.cinematicActive||state.isReloading||state.isHealing||state.fireCooldown>0)return;
    const w=weapons[state.currentWeapon];
    if(w.isMelee){
        player.rotation.y=cameraYaw;state.fireCooldown=w.fireRate;state.recoilOffset=.28;sfx.playShoot('chainsaw');
        const fwd=new THREE.Vector3(Math.sin(cameraYaw),0,Math.cos(cameraYaw));let hitAny=false;
        for(let i=zombies.length-1;i>=0;i--){
            const z=zombies[i],toZ=new THREE.Vector3().subVectors(z.mesh.position,player.position);toZ.y=0;const dist=toZ.length();
            if(dist<=w.range+(z.isBoss?1.9:.4)&&(fwd.dot(toZ.clone().normalize())>.25||dist<1.8)){applyZombieDamage(z,Math.round(w.damage*state.dmgBonusMult),false,z.mesh.position.clone().add(new THREE.Vector3(0,1.25*z.scale,0)));hitAny=true}
        }
        if(hitAny)sfx.playZombieHit(false);return;
    }
    if(w.ammo<=0){sfx.playEmpty();startReload();return}
    if(state.aimAssist&&state.lockedZombie){const toZ=new THREE.Vector3().subVectors(state.lockedZombie.mesh.position,player.position);cameraYaw=Math.atan2(toZ.x,toZ.z)}
    player.rotation.y=cameraYaw;w.ammo--;state.fireCooldown=w.fireRate;state.recoilOffset=(w.id==='shotgun'||w.id==='sniper'||w.id==='launcher')?.45:.22;state.muzzleFlashTimer=.06;
    gunSlide.position.z-=.09;sfx.playShoot(w.id);updateHUD();
    const aimF=state.isAiming?.32:(state.isCrouching?.65:1);
    for(let p=0;p<w.pellets;p++){
        const rc=new THREE.Raycaster();rc.setFromCamera(new THREE.Vector2((Math.random()-.5)*w.spread*aimF,(Math.random()-.5)*w.spread*aimF),camera);rc.near=1.2;rc.far=w.range;
        for(const b of explosiveBarrels){
            if(!b.exploded){const bh=rc.intersectObject(b.mesh,false);if(bh.length){b.exploded=true;scene.remove(b.mesh);triggerAreaExplosion(new THREE.Vector3(b.x,b.y,b.z),6.4,195,'fire');return}}
        }
        let cz=null,cDist=Infinity,isHs=false,hpPt=null;
        for(const z of zombies){
            const hh=rc.intersectObject(z.head,false);if(hh.length&&hh[0].distance<cDist){cDist=hh[0].distance;cz=z;isHs=true;hpPt=hh[0].point}
            const bh=rc.intersectObjects([z.torso,z.legL,z.legR],false);if(bh.length&&bh[0].distance<cDist){cDist=bh[0].distance;cz=z;isHs=false;hpPt=bh[0].point}
        }
        if(!cz&&state.aimAssist&&state.lockedZombie&&w.pellets===1){cz=state.lockedZombie;isHs=cameraPitch<-.045;hpPt=cz.mesh.position.clone().add(new THREE.Vector3(0,(isHs?1.80:1.18)*cz.scale,0))}
        if(w.isExplosive){
            const impPos=hpPt||(cz?cz.mesh.position.clone().add(new THREE.Vector3(0,1,0)):camera.position.clone().addScaledVector(rc.ray.direction,Math.min(28,w.range)));
            triggerAreaExplosion(impPos,6.8,Math.round(w.damage*state.dmgBonusMult),'fire');
            return;
        }
        if(cz){
            const dmg=Math.round((w.damage*state.dmgBonusMult)*(isHs?w.headMult:1));
            state.hitMarkerTimer=.12;$('crosshair').classList.add('hit-marker');
            sfx.playZombieHit(isHs);applyZombieDamage(cz,dmg,isHs,hpPt);
        }
    }
    if(state.aimAssist&&state.lockedZombie&&cameraPitch>-.14)cameraPitch-=.014;
}

function killZombie(z,fromExplosion=false){
    const idx=zombies.indexOf(z);if(idx<0)return;
    const deathPos=z.mesh.position.clone();
    scene.remove(z.mesh);zombies.splice(idx,1);if(state.lockedZombie===z)state.lockedZombie=null;
    state.kills++;gainXP(z.xpReward);
    if(z.isExploder&&!fromExplosion)triggerAreaExplosion(deathPos,4.8,70,'green');
    if(z.isAcid)spawnParticles(deathPos.clone().add(new THREE.Vector3(0,.8,0)),10,'acid',2,.55,4);
    if(z.isBoss){finalBoss=null;spawnBloodParticles(deathPos.clone().add(new THREE.Vector3(0,2,0)),16,true);startHelicopterCinematic();return}
    if(Math.random()<.62)spawnLoot(deathPos);
    updateHUD();
}
function gainXP(amt){state.xp+=amt;while(state.xp>=state.nextXp){state.xp-=state.nextXp;state.level++;state.sp++;state.nextXp=Math.round(state.nextXp*1.35)}updateHUD()}

function useMedkit(){
    if(state.isHealing||state.medkits<=0||state.hp>=state.maxHp)return;
    if(state.isReloading){state.isReloading=false;$('reload-indicator').style.display='none'}
    state.isAiming=false;$('ctrl-aim').classList.remove('active');updateCameraAspect();
    state.isHealing=true;state.healTimer=0;handMedkitGroup.visible=true;gunGroup.visible=false;
    sfx.playReloadStep(520);if(state.paused)closePauseMenu();
}
function updateHealingAnimation(dt){
    if(!state.isHealing){handMedkitGroup.visible=false;gunGroup.visible=true;return}
    state.healTimer+=dt;const p=Math.min(1,state.healTimer/state.healDuration),w=Math.sin(p*Math.PI*4)*.28;
    leftArmPivot.rotation.x=-1.25+w;leftArmPivot.rotation.z=-.52;rightArmPivot.rotation.x=-1.10-w;rightArmPivot.rotation.z=.48;torso.rotation.x=.16;
    if(Math.random()<.2)spawnHealParticles(player.position,1);
    if(p>=1){
        state.isHealing=handMedkitGroup.visible=false;gunGroup.visible=true;
        rightArmPivot.rotation.z=leftArmPivot.rotation.z=torso.rotation.x=0;
        if(state.medkits>0){state.medkits--;state.hp=Math.min(state.maxHp,state.hp+65);spawnHealParticles(player.position,8);sfx.playPickup();updateHUD();updatePauseUI()}
    }
}

const isNearWindowOpening=(x,z)=>windowPassZones.some(wz=>Math.hypot(x-wz.x,z-wz.z)<=wz.radius);
function checkObstacleCollision(x,z,footY,pad=0,allowWin=false){
    if(allowWin&&isNearWindowOpening(x,z))return false;
    return obstacles.some(o=>x>o.minX-pad&&x<o.maxX+pad&&z>o.minZ-pad&&z<o.maxZ+pad&&footY<o.topY-.1);
}
function moveWithObstacleSliding(pos,dx,dz,footY,pad=0,allowWin=false){
    const cx=!checkObstacleCollision(pos.x+dx,pos.z,footY,pad,allowWin),cz=!checkObstacleCollision(pos.x,pos.z+dz,footY,pad,allowWin);
    if(cx)pos.x+=dx;if(cz)pos.z+=dz;return cx||cz;
}
function getGroundHeight(x,z,curY){
    let g=getTerrainHeight(x,z);
    for(const o of obstacles)if(!o.isSolidWall&&x>o.minX&&x<o.maxX&&z>o.minZ&&z<o.maxZ&&curY>=o.topY-.25&&o.topY>g)g=o.topY;
    return g;
}

let walkCycle=0;
function updatePlayer(dt){
    if(state.fireCooldown>0)state.fireCooldown-=dt;
    if(state.hitMarkerTimer>0){state.hitMarkerTimer-=dt;if(state.hitMarkerTimer<=0)$('crosshair').classList.remove('hit-marker')}
    if(state.shootHeld||keys['KeyF'])shoot();
    updateAimAssist(dt);updateChainsawAnimation(dt);

    const fwdC=new THREE.Vector3(Math.sin(cameraYaw),0,Math.cos(cameraYaw)),rightC=new THREE.Vector3(Math.cos(cameraYaw),0,-Math.sin(cameraYaw));
    const moveDir=new THREE.Vector3();
    if(keys['KeyW']||keys['ArrowUp'])moveDir.add(fwdC);if(keys['KeyS']||keys['ArrowDown'])moveDir.sub(fwdC);
    if(keys['KeyA']||keys['ArrowLeft'])moveDir.add(rightC);if(keys['KeyD']||keys['ArrowRight'])moveDir.sub(rightC);
    if(joyInput.active){moveDir.addScaledVector(fwdC,-joyInput.y);moveDir.addScaledVector(rightC,-joyInput.x)}

    const moveMag=Math.min(1,moveDir.length()),isMoving=moveMag>.05;
    const isRunning=((keys['ShiftLeft']||keys['ShiftRight'])||moveMag>.85)&&!state.isAiming&&!state.isCrouching;

    if(state.windowVaultTimer>0){
        state.windowVaultTimer-=dt;player.position.y=Math.max(player.position.y,getTerrainHeight(player.position.x,player.position.z)+Math.sin((1-state.windowVaultTimer/.45)*Math.PI)*.95);
    }else{
        state.velY-=18.5*dt;player.position.y+=state.velY*dt;
        const fh=getGroundHeight(player.position.x,player.position.z,player.position.y);
        if(player.position.y<=fh){player.position.y=fh;state.velY=0;state.isGrounded=true}else state.isGrounded=false;
    }

    state.crouchLerp=THREE.MathUtils.lerp(state.crouchLerp,state.isCrouching?1:0,dt*14);
    upperBody.position.y=-state.crouchLerp*.42;torso.rotation.x=state.crouchLerp*.22;
    laserBeam.visible=state.isAiming&&!state.isReloading&&state.currentWeapon!=='chainsaw';
    if(state.isAiming)player.rotation.y=lerpAngle(player.rotation.y,cameraYaw,dt*18);

    if(isMoving){
        moveDir.normalize();
        const spd=state.isCrouching?2.4:(state.isAiming?3.0:(isRunning?7.0:4.7));
        const wasWin=isNearWindowOpening(player.position.x,player.position.z);
        moveWithObstacleSliding(player.position,moveDir.x*spd*dt,moveDir.z*spd*dt,player.position.y,0,true);
        if(!wasWin&&isNearWindowOpening(player.position.x,player.position.z)&&state.windowVaultTimer<=0){state.windowVaultTimer=.45;state.isGrounded=false;sfx.playJump()}
        if(!state.isAiming&&state.fireCooldown<=0)player.rotation.y=lerpAngle(player.rotation.y,Math.atan2(moveDir.x,moveDir.z),dt*12);
        if(state.isGrounded){
            walkCycle+=dt*(isRunning?14:(state.isCrouching?6:9));
            const sw=Math.sin(walkCycle)*(isRunning?.75:.45);
            leftLegPivot.rotation.x=sw-state.crouchLerp*.5;rightLegPivot.rotation.x=-sw-state.crouchLerp*.5;torso.position.y=1.15+Math.abs(Math.cos(walkCycle))*.04;
        }
    }else{
        leftLegPivot.rotation.x=rightLegPivot.rotation.x=THREE.MathUtils.lerp(leftLegPivot.rotation.x,-state.crouchLerp*.55,dt*10);torso.position.y=1.15;
    }

    if(state.windowVaultTimer>0){const vp=Math.sin((1-state.windowVaultTimer/.45)*Math.PI);torso.rotation.x=.65*vp;leftLegPivot.rotation.x=-.8*vp;rightLegPivot.rotation.x=.4*vp}
    else if(!state.isGrounded){leftLegPivot.rotation.x=-.45;rightLegPivot.rotation.x=.35}

    state.recoilOffset=THREE.MathUtils.lerp(state.recoilOffset,0,dt*14);
    if(state.isHealing)updateHealingAnimation(dt);
    else if(!state.isReloading){
        handMedkitGroup.visible=false;gunGroup.visible=true;
        if(state.currentWeapon==='chainsaw'){const sw=state.fireCooldown>0?Math.sin(state.fireCooldown*35)*.35:0;rightArmPivot.rotation.set(-1.15+sw,sw*.4,0);leftArmPivot.rotation.set(-1.25,-.55,0)}
        else if(state.isAiming||state.fireCooldown>0){rightArmPivot.rotation.set(-Math.PI/2-state.recoilOffset,0,0);leftArmPivot.rotation.set(-Math.PI/2.15,-.38,0)}
        else{rightArmPivot.rotation.set(-.45-state.recoilOffset,0,0);leftArmPivot.rotation.set(isMoving?-Math.sin(walkCycle)*.35:0,0,0)}
    }
    updateReloadAnimation(dt);

    if(state.muzzleFlashTimer>0){state.muzzleFlashTimer-=dt;muzzleFlash.intensity=4;muzzleMesh.material.opacity=.9}
    else{muzzleFlash.intensity=muzzleMesh.material.opacity=0}

    const port=window.innerWidth<window.innerHeight,shOff=state.isAiming?(port?.50:.68):.48;
    const camDist=state.isAiming?(port?2.2:1.95):(port?4.5:3.9),camH=(state.isAiming?1.58:1.85)-state.crouchLerp*.4;
    const camYOff=Math.max(-.95,Math.sin(cameraPitch)*1.8);
    const desiredCam=player.position.clone().add(new THREE.Vector3(-Math.sin(cameraYaw)*camDist-Math.cos(cameraYaw)*shOff,camH+camYOff,-Math.cos(cameraYaw)*camDist+Math.sin(cameraYaw)*shOff));
    if(!isInsideAnyHouseArea(player.position.x,player.position.z)&&isInsideAnyHouseArea(desiredCam.x,desiredCam.z)){
        const toC=desiredCam.clone().sub(player.position),len=toC.length();toC.normalize();
        for(let s=len;s>=.4;s-=.25){const tp=player.position.clone().addScaledVector(toC,s);if(!isInsideAnyHouseArea(tp.x,tp.z)){desiredCam.copy(tp);break}}
    }
    camera.position.lerp(desiredCam,dt*22);
    const lookY=(1.42-state.crouchLerp*.38)-Math.sin(cameraPitch)*13.5;
    camera.lookAt(player.position.clone().add(new THREE.Vector3(Math.sin(cameraYaw)*14-Math.cos(cameraYaw)*shOff,lookY,Math.cos(cameraYaw)*14+Math.sin(cameraYaw)*shOff)));
}

const lerpAngle=(a,b,t)=>{let d=b-a;while(d<-Math.PI)d+=Math.PI*2;while(d>Math.PI)d-=Math.PI*2;return a+d*Math.min(1,t)};

function updatePortEnvironment(nowSec){
    if(craneHookGroup)craneHookGroup.rotation.z=Math.sin(nowSec*1.1)*.055;
    if(cargoShipGroup){cargoShipGroup.position.y=.05+Math.sin(nowSec*1.3)*.12;cargoShipGroup.rotation.z=Math.sin(nowSec*1.1)*.014}
    for(const b of buoys){b.mesh.position.y=.05+Math.sin(nowSec*2.1+b.phase)*.16;b.mesh.rotation.z=Math.cos(nowSec*1.8+b.phase)*.12}
}

function updateZombies(dt){
    const p=vProg();
    if(p.waveSpawnRemaining>0){p.spawnTimer-=dt;if(p.spawnTimer<=0){spawnZombie();p.waveSpawnRemaining--;p.spawnTimer=Math.max(.55,1.55-p.wave*.15)}}
    else if(!zombies.length&&!p.bossDefeated){
        if(p.wave<p.maxWaves){p.wave++;p.waveSpawnRemaining=10+p.wave*3;spawnLoot(new THREE.Vector3((Math.random()-.5)*14,0,(Math.random()-.5)*14),'medkit');updateHUD();updateMissionsInPause();showWaveBanner(`🔥 ALDEA ${state.village} • OLEADA ${p.wave} / ${p.maxWaves}`,2200)}
        else if(p.wave===p.maxWaves&&!p.bossSpawned)spawnVillageBoss();
    }
    for(const z of zombies){
        z.hpBg.lookAt(camera.position);z.hpFill.lookAt(camera.position);
        if(z.isBoss){
            const toP=new THREE.Vector3().subVectors(player.position,z.mesh.position);toP.y=0;const dist=toP.length();
            if(z.attackCooldown>0)z.attackCooldown-=dt;
            if(z.isSlamming){
                z.slamTimer+=dt;const sp=Math.min(1,z.slamTimer/.82);
                if(sp<.45){const k=sp/.45;z.armRPivot.rotation.x=THREE.MathUtils.lerp(-.45,-2.55,k);z.armRPivot.rotation.z=THREE.MathUtils.lerp(0,-.35,k);z.torso.rotation.x=-.18*k}
                else{
                    const k=(sp-.45)/.55;z.armRPivot.rotation.x=THREE.MathUtils.lerp(-2.55,.65,k);z.armRPivot.rotation.z=THREE.MathUtils.lerp(-.35,.25,k);z.torso.rotation.x=.24*Math.sin(k*Math.PI);
                    if(!z.slamHitDone&&sp>=.72){z.slamHitDone=true;sfx.playBossSlam();const imp=z.mesh.position.clone().add(new THREE.Vector3(Math.sin(z.mesh.rotation.y)*2.5,.2,Math.cos(z.mesh.rotation.y)*2.5));spawnParticles(imp,12,'acid',2,.6,5);if(player.position.distanceTo(imp)<3.6||dist<3.8)damagePlayer(z.damage)}
                }
                if(sp>=1){z.isSlamming=false;z.slamTimer=0;z.attackCooldown=1.35;z.torso.rotation.x=0}
                continue;
            }
            z.idlePhase+=dt*4.8;z.armRPivot.rotation.x=-.55+Math.sin(z.idlePhase)*.35;z.armRPivot.rotation.z=Math.cos(z.idlePhase*.7)*.18;z.maceGroup.rotation.z=Math.sin(z.idlePhase*1.4)*.25;
            if(dist>3.2){
                toP.normalize();
                if(!moveWithObstacleSliding(z.mesh.position,toP.x*z.speed*dt,toP.z*z.speed*dt,0,.55,true))moveWithObstacleSliding(z.mesh.position,-toP.z*z.speed*dt*.85,toP.x*z.speed*dt*.85,0,.55,true);
                z.mesh.position.y=getTerrainHeight(z.mesh.position.x,z.mesh.position.z);
                z.mesh.rotation.y=Math.atan2(toP.x,toP.z);z.walkPhase+=dt*(z.speed*2.6);z.legL.rotation.x=Math.sin(z.walkPhase)*.45;z.legR.rotation.x=-Math.sin(z.walkPhase)*.45;z.armLPivot.rotation.x=-Math.sin(z.walkPhase)*.4;
            }else{z.mesh.rotation.y=Math.atan2(toP.x,toP.z);if(z.attackCooldown<=0){z.isSlamming=true;z.slamTimer=z.slamHitDone=false}}
            continue;
        }
        if(z.staggerTimer>0){z.staggerTimer-=dt;z.mesh.rotation.x=-.22;continue}
        z.mesh.rotation.x=0;
        const toP=new THREE.Vector3().subVectors(player.position,z.mesh.position);toP.y=0;const dist=toP.length();
        if(dist>(state.isCrouching?16:60))continue;
        if(dist>.98){
            toP.normalize();const sgn=(z.walkPhase%2)>1?1:-1;
            if(!moveWithObstacleSliding(z.mesh.position,toP.x*z.speed*dt,toP.z*z.speed*dt,0,.25,true))moveWithObstacleSliding(z.mesh.position,-toP.z*z.speed*dt*.85*sgn,toP.x*z.speed*dt*.85*sgn,0,.25,true);
            z.mesh.position.y=getTerrainHeight(z.mesh.position.x,z.mesh.position.z);
            z.mesh.rotation.y=Math.atan2(toP.x,toP.z);z.walkPhase+=dt*(z.speed*3.2);z.legL.rotation.x=Math.sin(z.walkPhase)*.5;z.legR.rotation.x=-Math.sin(z.walkPhase)*.5;
        }else if(Math.abs(player.position.y-z.mesh.position.y)<1.2){
            z.attackCooldown-=dt;
            if(z.attackCooldown<=0){
                z.attackCooldown=1.25;
                if(z.isExploder){const pos=z.mesh.position.clone();killZombie(z,false);triggerAreaExplosion(pos,4.8,z.damage,'green')}
                else{if(z.isAcid)spawnParticles(player.position.clone().add(new THREE.Vector3(0,1.1,0)),6,'acid',1.2,.45,2.5);damagePlayer(z.damage)}
            }
        }
    }
}

function damagePlayer(amt){
    if(state.cinematicActive)return;
    const p=vProg();
    state.hp=Math.max(0,state.hp-amt);sfx.playZombieHit(false);
    const fl=$('damage-flash');fl.style.opacity='1';setTimeout(()=>fl.style.opacity='0',180);updateHUD();
    if(state.hp<=0){
        state.running=false;document.exitPointerLock?.();
        $('gameover-stats').innerText=`Aldea ${state.village} • Oleada ${p.wave}/5 | Bajas: ${state.kills} | Nivel: ${state.level}`;
        $('gameover-screen').style.display='flex';
    }
}

function updateLootAndParticles(dt){
    const p=vProg();
    nearGenerator=null;
    for(const gen of generators){
        if(gen.cooldown>0){gen.cooldown=Math.max(0,gen.cooldown-dt);gen.core.material.color.setHex(0xef4444);gen.ring.material.color.setHex(0x64748b)}
        else{gen.core.rotation.y+=dt*3;gen.core.material.color.setHex(0x38bdf8);gen.ring.material.color.setHex(0x38bdf8)}
        if(Math.hypot(player.position.x-gen.x,player.position.z-gen.z)<2.4)nearGenerator=gen;
    }

    nearLootItem=null;nearSurvivor=false;nearElena=false;nearAntenna=null;nearMilitaryChest=false;
    if(elenaNpcGroup&&elenaNpcGroup.visible&&Math.hypot(player.position.x-elenaNpcGroup.position.x,player.position.z-elenaNpcGroup.position.z)<2.4)nearElena=true;
    if(survivorGroup&&Math.hypot(player.position.x-survivorGroup.position.x,player.position.z-survivorGroup.position.z)<2.4)nearSurvivor=true;
    for(const a of antennas)if(!a.active&&Math.hypot(player.position.x-a.x,player.position.z-a.z)<2.5){nearAntenna=a;break}
    if(militaryChestGroup&&!p.chestOpened&&Math.hypot(player.position.x-militaryChestGroup.position.x,player.position.z-militaryChestGroup.position.z)<2.4)nearMilitaryChest=true;

    for(let i=lootItems.length-1;i>=0;i--){
        lootItems[i].mesh.rotation.y+=dt*2;
        if(lootItems[i].mesh.position.distanceTo(player.position)<2.2){nearLootItem=lootItems[i];if(keys['KeyE']){keys['KeyE']=false;collectNearLoot();break}}
    }
    if(keys['KeyE']&&(nearGenerator||nearElena||nearSurvivor||nearAntenna||nearMilitaryChest)){keys['KeyE']=false;collectNearLoot()}

    const pb=$('ctrl-pickup');
    const labels={supply:'⛽ RECOGER NÚCLEO',key:'💳 RECOGER TARJETA',note:'📜 LEER BITÁCORA',molotov:'🔥 RECOGER MOLOTOV',launcher:'🚀 RECOGER LANZAGRANADAS',ammo:'🖐 RECOGER BALAS',medkit:'🖐 RECOGER BOTIQUÍN',chainsaw:'🖐 RECOGER MOTOSIERRA',smg:'🖐 RECOGER MP40',shotgun:'🖐 RECOGER M1014',rifle:'🖐 RECOGER AK-47',sniper:'🖐 RECOGER AWM'};
    if(nearGenerator){pb.style.display='flex';pb.innerText=nearGenerator.cooldown>0?`⚡ CARGANDO (${Math.ceil(nearGenerator.cooldown)}s)`:`⚡ GENERADOR #${nearGenerator.id}`}
    else if(nearMilitaryChest){pb.style.display='flex';pb.innerText=state.hasRustyKey?'🧰 ABRIR CAJA RPG':'🔒 CAJA (FALTA TARJETA)'}
    else if(nearAntenna){pb.style.display='flex';pb.innerText='📡 CALIBRAR REPETIDOR'}
    else if(nearElena){pb.style.display='flex';pb.innerText='💖 HABLAR CON ELENA'}
    else if(nearSurvivor){pb.style.display='flex';pb.innerText='📻 HABLAR SUPERVIVIENTE'}
    else if(nearLootItem){pb.style.display='flex';pb.innerText=labels[nearLootItem.type]||'🖐 RECOGER OBJETO'}
    else if(!state.editingHud)pb.style.display='none';

    for(let i=molotovProjectiles.length-1;i>=0;i--){
        const mp=molotovProjectiles[i];mp.vel.y-=16*dt;mp.mesh.position.addScaledVector(mp.vel,dt);mp.mesh.rotation.x+=dt*12;
        const gy=getTerrainHeight(mp.mesh.position.x,mp.mesh.position.z);
        if(mp.mesh.position.y<=gy+.15){
            const fp=mp.mesh.position.clone();fp.y=gy+.05;
            scene.remove(mp.mesh);molotovProjectiles.splice(i,1);
            const ring=new THREE.Mesh(new THREE.CircleGeometry(3.2,12),new THREE.MeshBasicMaterial({color:0xf97316,transparent:true,opacity:.55,side:THREE.DoubleSide}));
            ring.rotation.x=-Math.PI/2;ring.position.copy(fp);scene.add(ring);
            fireZones.push({pos:fp,ring,life:4.5,tick:0});
            triggerAreaExplosion(fp,3.6,60,'fire');
        }
    }
    for(let i=fireZones.length-1;i>=0;i--){
        const fz=fireZones[i];fz.life-=dt;fz.tick-=dt;
        if(Math.random()<.25)spawnParticles(fz.pos.clone().add(new THREE.Vector3((Math.random()-.5)*4,.1,(Math.random()-.5)*4)),1,'fire',1.6,.45,1.8);
        if(fz.tick<=0){
            fz.tick=.45;
            for(let j=zombies.length-1;j>=0;j--){const z=zombies[j];if(z.mesh.position.distanceTo(fz.pos)<3.4)applyZombieDamage(z,26,false,z.mesh.position.clone().add(new THREE.Vector3(0,1,0)))}
        }
        if(fz.life<=0){scene.remove(fz.ring);fireZones.splice(i,1)}
    }

    for(let i=particles.length-1;i>=0;i--){const p=particles[i];p.life-=dt;p.vel.y-=9.8*dt;p.mesh.position.addScaledVector(p.vel,dt);if(p.life<=0){scene.remove(p.mesh);particles.splice(i,1)}}
}

const ecgCanvas=$('ecg-canvas'),ecgCtx=ecgCanvas.getContext('2d');let ecgX=0;
function updateECG(dt){
    ecgCtx.fillStyle='rgba(4,10,18,.16)';ecgCtx.fillRect(0,0,ecgCanvas.width,ecgCanvas.height);
    const col=state.hp<=30?'#ef4444':(state.hp<=72?'#facc15':'#38bdf8'),spd=state.hp<=30?165:(state.hp<=72?120:85);
    ecgCtx.strokeStyle=col;ecgCtx.lineWidth=2;ecgCtx.beginPath();
    const px=ecgX;ecgX=(ecgX+spd*dt)%ecgCanvas.width;const mid=ecgCanvas.height/2,bp=ecgX%55;
    const y=bp>10&&bp<16?mid-9:(bp>=16&&bp<22?mid+8:(bp>=22&&bp<28?mid-4:mid));
    if(ecgX>px){ecgCtx.moveTo(px,mid);ecgCtx.lineTo(ecgX,y);ecgCtx.stroke()}
}

function updateHUD(){
    const p=vProg();
    $('hp-numeric').innerText=`${state.hp}/${state.maxHp}`;
    const hpFill=$('hp-bar-fill'),st=$('status-text');hpFill.style.width=`${(state.hp/state.maxHp)*100}%`;
    if(state.hp>72){st.innerText='FINE';st.className='status-fine';hpFill.style.background='linear-gradient(90deg,#0284c7,#38bdf8)'}
    else if(state.hp>30){st.innerText='CAUTION';st.className='status-caution';hpFill.style.background='linear-gradient(90deg,#ca8a04,#facc15)'}
    else{st.innerText='DANGER';st.className='status-danger';hpFill.style.background='linear-gradient(90deg,#b91c1c,#ef4444)'}
    $('lvl-val').innerText=state.level;$('sp-val').innerText=state.sp;$('xp-bar').style.width=`${(state.xp/state.nextXp)*100}%`;
    $('wave-val').innerText=p.bossSpawned?'JEFE':`${p.wave}/${p.maxWaves}`;$('kills-val').innerText=state.kills;
    $('hud-med-count').innerText=state.medkits;$('hud-molotov-count').innerText=state.molotovs;
    const w=weapons[state.currentWeapon];
    $('weapon-name').innerText=w.name;$('weapon-cat').innerText=w.category;
    $('ammo-display').innerText=w.isMelee?'∞':w.ammo;$('ammo-reserve').innerText=w.isMelee?'GAS':`/ ${w.reserve}`;
}

function updatePauseUI(){
    $('inv-sp').innerText=state.sp;$('inv-herbs').innerText=state.medkits;$('inv-molotovs').innerText=state.molotovs;
    $('btn-use-herb').disabled=state.medkits<=0||state.hp>=state.maxHp;
    $('upg-dmg-lvl').innerText=state.dmgLvl;$('upg-dmg-val').innerText=Math.round((state.dmgBonusMult-1)*100);$('btn-upg-dmg').disabled=state.sp<1;
    $('upg-cap-lvl').innerText=state.capLvl;$('btn-upg-cap').disabled=state.sp<1;
    $('upg-rel-lvl').innerText=state.relLvl;$('btn-upg-rel').disabled=state.sp<1||state.reloadSpeedMult<=.45;
    updateMissionsInPause();
}
function openPauseMenu(){if(state.editingHud||state.cinematicActive)return;state.running=state.paused=true;state.shootHeld=false;try{document.exitPointerLock?.()}catch(e){}updatePauseUI();$('pause-modal').style.display='flex'}
function closePauseMenu(){state.running=true;state.paused=false;$('pause-modal').style.display='none'}
function togglePauseMenu(){const m=$('pause-modal');if(state.paused||(m&&m.style.display==='flex'))closePauseMenu();else openPauseMenu()}

function clearCurrentVillageEntities(){
    clearCelebration();
    zombies.forEach(z=>scene.remove(z.mesh));zombies.length=0;finalBoss=null;$('boss-hud').style.display='none';
    lootItems.forEach(l=>worldGroup.remove(l.mesh));lootItems.length=0;
    molotovProjectiles.forEach(m=>scene.remove(m.mesh));molotovProjectiles.length=0;
    fireZones.forEach(f=>scene.remove(f.ring));fireZones.length=0;
    if(heliGroup){scene.remove(heliGroup);heliGroup=null}
}

function loadVillage(vNum,announce=true){
    clearCurrentVillageEntities();
    buildVillageWorld(vNum);
    const p=vProg();
    player.position.set(1.8,getTerrainHeight(1.8,1.6),1.6);state.velY=0;state.isGrounded=true;cameraYaw=0;cameraPitch=.08;
    populateVillageLoot();
    if(p.bossSpawned&&!p.bossDefeated)spawnVillageBoss();
    else if(!p.bossDefeated&&p.waveSpawnRemaining>0&&zombies.length===0){
        const initCount=Math.min(6,p.waveSpawnRemaining);
        for(let i=0;i<initCount;i++){spawnZombie();p.waveSpawnRemaining--}
    }
    updateHUD();updatePauseUI();
    if(announce){
        showWaveBanner(vNum===2?'⚓ ALDEA 2 (PUERTO INDUSTRIAL)':'🌲 ALDEA 1 (RURAL)',2200);
        showStoryToast(vNum===2?'⚓ Entraste a la Aldea 2 (Puerto Industrial).':'🌲 Entraste a la Aldea 1 (Rural).',5000);
    }
}

$('btn-pick-a1').onclick=()=>{state.selectedStartVillage=1;$('btn-pick-a1').classList.add('selected');$('btn-pick-a2').classList.remove('selected')};
$('btn-pick-a2').onclick=()=>{state.selectedStartVillage=2;$('btn-pick-a2').classList.add('selected');$('btn-pick-a1').classList.remove('selected')};
$('btn-switch-village').onclick=()=>{
    const nextV=state.village===1?2:1;
    closePauseMenu();
    loadVillage(nextV,true);
};

['settings-main-scroll','mission-scroll-box','settings-mini-scroll'].forEach(id=>{
    const box=$(id);
    if(!box)return;
    ['touchstart','touchmove','touchend','wheel'].forEach(ev=>box.addEventListener(ev,e=>e.stopPropagation(),{passive:true}));
});

const draggableControls=document.querySelectorAll('.hud-draggable');
(()=>{try{const s=JSON.parse(localStorage.getItem('biovillage_2aldeas_hud_v1')||'null');if(s)draggableControls.forEach(el=>{if(s[el.id]){el.style.top=s[el.id].top;el.style.left=s[el.id].left;el.style.bottom=el.style.right='auto'}})}catch(e){}})();
function exitHudEditor(save){
    state.editingHud=false;$('hud-editor-bar').style.display='none';draggableControls.forEach(el=>el.classList.remove('editing'));
    if(!nearLootItem&&!nearSurvivor&&!nearElena&&!nearAntenna&&!nearMilitaryChest&&!nearGenerator)$('ctrl-pickup').style.display='none';
    if(save){const l={};draggableControls.forEach(el=>{const r=el.getBoundingClientRect();l[el.id]={top:`${r.top}px`,left:`${r.left}px`}});try{localStorage.setItem('biovillage_2aldeas_hud_v1',JSON.stringify(l))}catch(e){}}
    $('pause-modal').style.display='flex';
}
$('btn-open-hud-editor').onclick=()=>{state.editingHud=true;$('pause-modal').style.display='none';$('hud-editor-bar').style.display='block';$('ctrl-pickup').style.display='flex';draggableControls.forEach(el=>el.classList.add('editing'))};
$('btn-hud-save').onclick=()=>exitHudEditor(true);
$('btn-hud-reset').onclick=()=>{try{localStorage.removeItem('biovillage_2aldeas_hud_v1')}catch(e){}draggableControls.forEach(el=>{el.style.top=el.style.bottom=el.style.left=el.style.right=''})};

draggableControls.forEach(el=>{
    let dragging=false,ox=0,oy=0;
    const start=(cx,cy)=>{if(!state.editingHud)return;dragging=true;const r=el.getBoundingClientRect();ox=cx-r.left;oy=cy-r.top};
    const move=(cx,cy)=>{if(!dragging||!state.editingHud)return;el.style.left=`${THREE.MathUtils.clamp(cx-ox,4,window.innerWidth-el.offsetWidth-4)}px`;el.style.top=`${THREE.MathUtils.clamp(cy-oy,4,window.innerHeight-el.offsetHeight-4)}px`;el.style.right=el.style.bottom='auto'};
    el.addEventListener('touchstart',e=>{if(state.editingHud){e.preventDefault();e.stopPropagation();start(e.changedTouches[0].clientX,e.changedTouches[0].clientY)}},{passive:false});
    el.addEventListener('touchmove',e=>{if(dragging&&state.editingHud){e.preventDefault();e.stopPropagation();move(e.changedTouches[0].clientX,e.changedTouches[0].clientY)}},{passive:false});
    el.addEventListener('touchend',()=>dragging=false);
    el.addEventListener('mousedown',e=>{if(state.editingHud){e.stopPropagation();start(e.clientX,e.clientY)}});
    window.addEventListener('mousemove',e=>move(e.clientX,e.clientY));window.addEventListener('mouseup',()=>dragging=false);
});

const joyZone=$('ctrl-joystick'),joyKnob=$('joystick-knob');let joyTouchId=null;
function handleJoystickMove(cx,cy){
    if(state.editingHud)return;const r=joyZone.getBoundingClientRect(),maxR=r.width*.36;
    let dx=cx-(r.left+r.width/2),dy=cy-(r.top+r.height/2);const dist=Math.hypot(dx,dy);
    if(dist>maxR){dx=(dx/dist)*maxR;dy=(dy/dist)*maxR}
    joyKnob.style.transform=`translate(${dx}px,${dy}px)`;joyInput.x=dx/maxR;joyInput.y=dy/maxR;joyInput.active=true;
}
function resetJoystick(){joyTouchId=null;joyInput.x=joyInput.y=0;joyInput.active=false;joyKnob.style.transform='translate(0,0)'}
joyZone.addEventListener('touchstart',e=>{if(state.editingHud)return;e.preventDefault();const t=e.changedTouches[0];joyTouchId=t.identifier;handleJoystickMove(t.clientX,t.clientY)},{passive:false});
joyZone.addEventListener('touchmove',e=>{if(state.editingHud)return;e.preventDefault();for(const t of e.changedTouches)if(t.identifier===joyTouchId)handleJoystickMove(t.clientX,t.clientY)},{passive:false});
joyZone.addEventListener('touchend',e=>{for(const t of e.changedTouches)if(t.identifier===joyTouchId)resetJoystick()});
joyZone.addEventListener('touchcancel',resetJoystick);
let mouseJoyDown=false;
joyZone.addEventListener('mousedown',e=>{if(!state.editingHud){mouseJoyDown=true;handleJoystickMove(e.clientX,e.clientY)}});
window.addEventListener('mousemove',e=>{if(mouseJoyDown&&!state.editingHud)handleJoystickMove(e.clientX,e.clientY)});
window.addEventListener('mouseup',()=>{if(mouseJoyDown){mouseJoyDown=false;resetJoystick()}});

const camZone=$('camera-touch-zone');let camTouchId=null,lastCamX=0,lastCamY=0;
camZone.addEventListener('touchstart',e=>{if(state.editingHud||state.paused)return;const t=e.changedTouches[0];camTouchId=t.identifier;lastCamX=t.clientX;lastCamY=t.clientY},{passive:true});
camZone.addEventListener('touchmove',e=>{
    if(state.editingHud||state.paused)return;
    for(const t of e.changedTouches)if(t.identifier===camTouchId){
        const f=((state.isAiming?state.sensAim:state.sensGeneral)/100)*.0085;
        cameraYaw-=(t.clientX-lastCamX)*f;
        cameraPitch=THREE.MathUtils.clamp(cameraPitch+(t.clientY-lastCamY)*(f*.65),-.82,.65);
        lastCamX=t.clientX;lastCamY=t.clientY;
    }
},{passive:true});
camZone.addEventListener('touchend',e=>{for(const t of e.changedTouches)if(t.identifier===camTouchId)camTouchId=null});

function bindShootBtn(id){
    const el=$(id);
    const dn=e=>{if(state.editingHud)return;if(e.cancelable)e.preventDefault();e.stopPropagation();sfx.init();state.shootHeld=true;shoot()};
    el.addEventListener('touchstart',dn,{passive:false});el.addEventListener('mousedown',dn);
    ['touchend','touchcancel'].forEach(ev=>el.addEventListener(ev,()=>state.shootHeld=false));
    window.addEventListener('mouseup',()=>state.shootHeld=false);
}
function bindActionBtn(id,fn){
    const el=$(id);
    const act=e=>{if(state.editingHud)return;if(e.cancelable)e.preventDefault();e.stopPropagation();sfx.init();fn()};
    el.addEventListener('touchstart',act,{passive:false});el.addEventListener('mousedown',act);
}
bindShootBtn('ctrl-shoot-right');bindShootBtn('ctrl-shoot-left');
bindActionBtn('ctrl-aim',()=>toggleAim());bindActionBtn('ctrl-jump',triggerJump);bindActionBtn('ctrl-crouch',()=>toggleCrouch());
bindActionBtn('ctrl-reload',startReload);bindActionBtn('ctrl-switch',()=>switchWeapon());bindActionBtn('ctrl-medkit',useMedkit);
bindActionBtn('ctrl-molotov',throwMolotov);bindActionBtn('ctrl-pickup',collectNearLoot);

const pauseBtnEl=$('pause-btn');let lastPauseMs=0;
const handlePauseTrigger=e=>{const n=Date.now();if(n-lastPauseMs<250)return;lastPauseMs=n;if(e?.cancelable)e.preventDefault();e?.stopPropagation?.();togglePauseMenu()};
['touchstart','pointerdown','click'].forEach(ev=>pauseBtnEl.addEventListener(ev,handlePauseTrigger,{passive:false}));
$('weapon-hud').addEventListener('click',()=>switchWeapon());

const aimAssistBtn=$('btn-toggle-aim-assist');
aimAssistBtn.onclick=()=>{state.aimAssist=!state.aimAssist;aimAssistBtn.innerText=state.aimAssist?'🎯 DEFECTO DE MIRA: ACTIVADO (PECHO)':'🎯 DEFECTO DE MIRA: PRECISIÓN LIBRE';aimAssistBtn.classList.toggle('active-opt',state.aimAssist)};
$('sens-gen-slider').addEventListener('input',e=>{$('sens-gen-val').innerText=state.sensGeneral=parseInt(e.target.value,10)});
$('sens-aim-slider').addEventListener('input',e=>{$('sens-aim-val').innerText=state.sensAim=parseInt(e.target.value,10)});

const digitWeapons={Digit1:'pistol',Digit2:'launcher',Digit3:'chainsaw',Digit4:'smg',Digit5:'shotgun',Digit6:'rifle',Digit7:'sniper'};
window.addEventListener('keydown',e=>{
    keys[e.code]=true;
    if(e.code==='Space'){e.preventDefault();triggerJump()}
    else if(e.code==='KeyC'||e.code==='ControlLeft')toggleCrouch();
    else if(e.code==='KeyR')startReload();
    else if(e.code==='KeyH')useMedkit();
    else if(e.code==='KeyG')throwMolotov();
    else if(e.code==='KeyQ')switchWeapon();
    else if(e.code==='KeyE'){keys['KeyE']=false;collectNearLoot()}
    else if(e.code==='KeyF')shoot();
    else if(digitWeapons[e.code])switchWeapon(digitWeapons[e.code]);
    else if(['Escape','Tab','KeyP'].includes(e.code)){e.preventDefault();togglePauseMenu()}
});
window.addEventListener('keyup',e=>keys[e.code]=false);

renderer.domElement.addEventListener('mousedown',e=>{
    if(!state.running||state.paused||state.editingHud||state.cinematicActive)return;
    sfx.init();
    if(document.pointerLockElement!==renderer.domElement&&!('ontouchstart' in window))renderer.domElement.requestPointerLock?.();
    if(e.button===0){state.shootHeld=true;shoot()}if(e.button===2)toggleAim(true);
});
window.addEventListener('mouseup',e=>{if(e.button===0)state.shootHeld=false;if(e.button===2)toggleAim(false)});
window.addEventListener('contextmenu',e=>e.preventDefault());
window.addEventListener('mousemove',e=>{
    if(!state.running||state.paused||state.editingHud||state.cinematicActive||document.pointerLockElement!==renderer.domElement)return;
    const f=((state.isAiming?state.sensAim:state.sensGeneral)/100)*.004;
    cameraYaw-=e.movementX*f;
    cameraPitch=THREE.MathUtils.clamp(cameraPitch+e.movementY*(f*.65),-.82,.65);
});

$('btn-use-herb').onclick=useMedkit;
$('btn-inv-switch-wep').onclick=()=>{switchWeapon();updatePauseUI()};
$('btn-close-pause').onclick=closePauseMenu;
$('btn-upg-dmg').onclick=()=>{if(state.sp>=1){state.sp--;state.dmgLvl++;state.dmgBonusMult+=.25;sfx.playPickup();updatePauseUI();updateHUD()}};
$('btn-upg-cap').onclick=()=>{if(state.sp>=1){state.sp--;state.capLvl++;Object.values(weapons).forEach(w=>{if(!w.isMelee){w.maxAmmo=Math.round(w.maxAmmo*1.35);w.ammo=w.maxAmmo;w.reserve+=w.maxAmmo*2}});sfx.playPickup();updatePauseUI();updateHUD()}};
$('btn-upg-rel').onclick=()=>{if(state.sp>=1&&state.reloadSpeedMult>.45){state.sp--;state.relLvl++;state.reloadSpeedMult=Math.max(.45,state.reloadSpeedMult-.18);sfx.playPickup();updatePauseUI()}};

function startGame(){
    sfx.init();
    ['start-screen','gameover-screen','pause-modal','boss-hud','cinematic-bars','story-toast'].forEach(id=>$(id).style.display='none');
    ['hud','touch-controls'].forEach(id=>$(id).style.display='block');
    $('pause-btn').style.display='flex';

    state.villageState[1]=makeVillageProgress();
    state.villageState[2]=makeVillageProgress();
    Object.assign(state,{running:true,paused:false,editingHud:false,hp:120,maxHp:120,xp:0,nextXp:120,level:1,sp:1,kills:0,talkedToSurvivor:false,talkedToElena:false,hasRustyKey:false,molotovs:3,cinematicActive:false,cinematicMode:'none',cinematicTimer:0,windowVaultTimer:0,medkits:3,isCrouching:false,crouchLerp:0,isAiming:false,isReloading:false,isHealing:false,dmgLvl:1,capLvl:1,relLvl:1,dmgBonusMult:1,reloadSpeedMult:1,currentWeapon:'pistol',shootHeld:false});

    ['launcher','chainsaw','smg','shotgun','rifle','sniper'].forEach(k=>weapons[k].unlocked=false);
    weapons.pistol.ammo=weapons.pistol.maxAmmo=15;weapons.pistol.reserve=75;

    updateCameraAspect();updateWeaponModelVisuals();
    loadVillage(state.selectedStartVillage,true);
}

/* MINIMAPA */
const minimapCanvas=$('minimap-canvas'),minimapCtx=minimapCanvas.getContext('2d');
function updateMinimap(){
    const sz=minimapCanvas.width,half=sz/2,rClip=half-2,sc=rClip/64;
    minimapCtx.clearRect(0,0,sz,sz);
    minimapCtx.save();minimapCtx.beginPath();minimapCtx.arc(half,half,rClip,0,Math.PI*2);minimapCtx.clip();
    minimapCtx.fillStyle='#0a1624';minimapCtx.fillRect(0,0,sz,sz);
    minimapCtx.translate(half,half);
    minimapCtx.fillStyle='#1e293b';minimapCtx.fillRect(-4*sc,-sz,8*sc,sz*2);minimapCtx.fillRect(-sz,-4*sc,sz*2,8*sc);
    minimapCtx.strokeStyle='rgba(56,189,248,.22)';minimapCtx.lineWidth=1;
    minimapCtx.beginPath();minimapCtx.arc(0,0,rClip*.48,0,Math.PI*2);minimapCtx.stroke();
    minimapCtx.beginPath();minimapCtx.arc(0,0,rClip*.82,0,Math.PI*2);minimapCtx.stroke();

    for(const s of mapStructures){
        const sx=(s.x-player.position.x)*sc,sy=(s.z-player.position.z)*sc;
        if(Math.hypot(sx,sy)>rClip+4)continue;
        minimapCtx.fillStyle=s.kind==='house'?'#94a3b8':(s.kind==='container'?'#0284c7':(s.kind==='tree'?'#22c55e':(s.kind==='hill'?'#334155':(s.kind==='barrel'?'#ef4444':(s.kind==='tower'?'#f59e0b':'#38bdf8')))));
        minimapCtx.fillRect(sx-Math.max(2,s.w*sc)/2,sy-Math.max(2,s.d*sc)/2,Math.max(2,s.w*sc),Math.max(2,s.d*sc));
    }
    for(const it of lootItems){
        const ix=(it.mesh.position.x-player.position.x)*sc,iy=(it.mesh.position.z-player.position.z)*sc;
        if(Math.hypot(ix,iy)>rClip-2)continue;
        minimapCtx.fillStyle=(it.type==='supply'||it.type==='key'||it.type==='note')?'#38bdf8':'#facc15';
        minimapCtx.beginPath();minimapCtx.arc(ix,iy,(it.type==='supply'||it.type==='key')?3.2:2.1,0,Math.PI*2);minimapCtx.fill();
    }
    for(const z of zombies){
        const zx=(z.mesh.position.x-player.position.x)*sc,zz=(z.mesh.position.z-player.position.z)*sc;
        if(Math.hypot(zx,zz)<=rClip-2){
            minimapCtx.fillStyle=z.isBoss?'#c084fc':(z.isAcid?'#a855f7':(z.isExploder?'#4ade80':'#ef4444'));
            minimapCtx.beginPath();minimapCtx.arc(zx,zz,z.isBoss?4.5:2.4,0,Math.PI*2);minimapCtx.fill();
        }
    }
    minimapCtx.save();minimapCtx.rotate(-cameraYaw);
    minimapCtx.fillStyle='rgba(56,189,248,.22)';minimapCtx.beginPath();minimapCtx.moveTo(0,0);minimapCtx.arc(0,0,18,-Math.PI/2-.42,-Math.PI/2+.42);minimapCtx.closePath();minimapCtx.fill();
    minimapCtx.fillStyle='#38bdf8';minimapCtx.beginPath();minimapCtx.moveTo(0,-5);minimapCtx.lineTo(-3.6,3.8);minimapCtx.lineTo(3.6,3.8);minimapCtx.closePath();minimapCtx.fill();
    minimapCtx.restore();
    minimapCtx.restore();
}

$('btn-start').onclick=$('btn-restart').onclick=startGame;

let lastTime=performance.now(),frameCount=0;
const cineUpdaters={heli:updateHelicopterCinematic,supplies:updateSuppliesCinematic,kiss:updateKissCinematic};
function animate(){
    requestAnimationFrame(animate);
    const now=performance.now(),dt=Math.min(.05,(now-lastTime)/1000);lastTime=now;frameCount++;
    updatePortEnvironment(now*.001);
    if(state.running&&!state.paused&&!state.editingHud){
        if(state.cinematicActive){cineUpdaters[state.cinematicMode]?.(dt);updateLootAndParticles(dt)}
        else{updatePlayer(dt);updateZombies(dt);updateLootAndParticles(dt);updateCelebration(dt);if(frameCount%2===0){updateECG(dt*2);updateMinimap()}}
    }
    renderer.render(scene,camera);
}
animate();
</script>
</body>
</html>

