<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#0d0d1a">
<title>Мопс vs Сапсан v9.0 — финал!</title>
<style>
  * { box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
  html, body {
    margin:0; padding:0; overflow:hidden; background:#0d0d1a;
    font-family:'Arial Black',Arial,sans-serif;
    height:100vh; height:100dvh;
    user-select:none; -webkit-user-select:none;
    touch-action:none; overscroll-behavior:none;
    position:fixed; inset:0;
  }
  #game { position:relative; width:100vw; height:100vh; height:100dvh; overflow:hidden; }
  canvas { display:block; width:100%; height:100%; }
  #game.shake { animation:screenShake 0.3s infinite; }
  @keyframes screenShake {
    0%,100% { transform: translate(0,0); }
    25% { transform: translate(-2px,1px); }
    50% { transform: translate(2px,-1px); }
    75% { transform: translate(-1px,-2px); }
  }

  #hud {
    position:absolute; top:calc(10px + env(safe-area-inset-top)); left:10px; right:10px;
    display:flex; justify-content:space-between; gap:6px;
    pointer-events:none; z-index:10;
  }
  .stat {
    background:rgba(0,0,0,.6); color:#fff; padding:5px 10px;
    border-radius:10px; font-size:12px; backdrop-filter:blur(6px);
    border:2px solid rgba(255,255,255,.15); text-align:center; flex:1;
  }
  .stat b { color:#ffd166; font-size:15px; display:block; }

  #wagonIndicator {
    position:absolute; top:calc(64px + env(safe-area-inset-top));
    left:50%; transform:translateX(-50%);
    background:rgba(0,0,0,.65); color:#fff; padding:5px 16px;
    border-radius:20px; font-size:12px; z-index:10;
    pointer-events:none; backdrop-filter:blur(4px);
    border:1px solid rgba(255,255,255,.2); white-space:nowrap;
  }
  #wagonIndicator b { color:#ffd166; }

  #emotion {
    position:absolute; top:calc(96px + env(safe-area-inset-top));
    left:50%; transform:translateX(-50%);
    color:#fff; font-size:13px; background:rgba(0,0,0,.55);
    padding:4px 14px; border-radius:20px; z-index:10;
    opacity:0; transition:opacity .3s; pointer-events:none;
    white-space:nowrap; backdrop-filter:blur(4px);
    border:1px solid rgba(255,255,255,.2);
  }

  #progressBar {
    position:absolute; top:calc(126px + env(safe-area-inset-top));
    left:10%; right:10%; height:8px; background:rgba(0,0,0,.6);
    border-radius:4px; border:1px solid rgba(255,255,255,.3);
    overflow:hidden; z-index:10; opacity:0; transition:opacity .3s;
  }
  #progressFill {
    height:100%; width:0%;
    background:linear-gradient(90deg,#4caf50,#ffd166 70%,#e63946);
    transition:width .1s;
  }

  #gripMeter {
    position:absolute; top:calc(146px + env(safe-area-inset-top));
    left:50%; transform:translateX(-50%);
    width:180px; height:14px; background:rgba(0,0,0,.6);
    border-radius:7px; border:2px solid rgba(255,255,255,.25);
    overflow:hidden; z-index:10; opacity:0; transition:opacity .3s;
  }
  #gripFill {
    height:100%; width:100%;
    background:linear-gradient(90deg,#e63946,#ffd166,#4caf50);
    transition:width .1s;
  }
  #gripLabel {
    position:absolute; top:calc(164px + env(safe-area-inset-top));
    left:50%; transform:translateX(-50%);
    color:#fff; font-size:10px; z-index:10;
    text-shadow:0 1px 4px #000; opacity:0; transition:opacity .3s;
  }

  #friendStatus {
    position:absolute; top:calc(186px + env(safe-area-inset-top));
    left:50%; transform:translateX(-50%);
    color:#fff; font-size:11px; background:rgba(0,0,0,.55);
    padding:4px 14px; border-radius:20px; z-index:10;
    white-space:nowrap; backdrop-filter:blur(4px);
    border:1px solid rgba(255,255,255,.2); opacity:0; transition:opacity .3s;
  }
  #friendStatus b { color:#aaa; }

  /* ЧАТ */
  #chatPanel {
    position:absolute; bottom:calc(200px + env(safe-area-inset-bottom));
    left:10px; right:10px; max-width:440px; margin:0 auto;
    z-index:15; display:none; flex-direction:column; gap:6px;
  }
  #chatLog {
    max-height:120px; overflow-y:auto; display:flex;
    flex-direction:column; gap:4px; padding:4px;
    background:rgba(0,0,0,.5); border-radius:10px;
    backdrop-filter:blur(4px);
    scrollbar-width:none;
  }
  #chatLog::-webkit-scrollbar { display:none; }
  .chatMsg {
    padding:5px 10px; border-radius:12px; font-size:11px;
    max-width:85%; word-wrap:break-word;
    animation:chatMsgIn .3s ease-out;
    font-family:Arial;
    font-weight:normal;
  }
  @keyframes chatMsgIn { from { opacity:0; transform:translateY(10px); } to { opacity:1; transform:translateY(0); } }
  .chatMsg.me { background:#4a90d9; color:#fff; align-self:flex-end; }
  .chatMsg.friend { background:#3a3a4a; color:#ffd166; align-self:flex-start; border:1px solid #ffd166; }
  .chatMsg.system { background:#8a1a1a; color:#fff; align-self:center; font-size:10px; font-style:italic; }

  #chatInputRow {
    display:flex; gap:6px;
  }
  #chatInput {
    flex:1; background:rgba(0,0,0,.75); border:2px solid rgba(255,209,102,.5);
    color:#fff; padding:8px 12px; border-radius:20px; font-size:13px;
    font-family:Arial; outline:none;
  }
  #chatInput:focus { border-color:#ffd166; }
  #chatSend {
    background:#ffd166; color:#1a1a2e; border:none;
    padding:8px 16px; border-radius:20px; font-weight:bold;
    font-size:13px; cursor:pointer; min-width:50px;
  }
  #chatSend:active { transform:scale(0.95); }
  #chatToggle {
    position:absolute; bottom:calc(240px + env(safe-area-inset-bottom));
    right:10px; width:50px; height:50px; border-radius:50%;
    background:rgba(255,209,102,.85); border:2px solid #ffd166;
    color:#1a1a2e; font-size:22px; display:flex;
    align-items:center; justify-content:center;
    cursor:pointer; z-index:16; backdrop-filter:blur(4px);
    opacity:0; transition:opacity .3s;
  }
  #chatToggle:active { transform:scale(0.9); }
  #chatToggle .badge {
    position:absolute; top:-4px; right:-4px;
    background:#e63946; color:#fff; font-size:10px;
    width:18px; height:18px; border-radius:50%;
    display:flex; align-items:center; justify-content:center;
    font-weight:bold;
  }

  /* БЫСТРЫЕ КОМАНДЫ */
  #quickCmds {
    display:flex; gap:4px; flex-wrap:wrap;
    margin-top:4px;
  }
  .quickCmd {
    background:rgba(255,209,102,.2); border:1px solid rgba(255,209,102,.5);
    color:#ffd166; padding:5px 10px; border-radius:14px;
    font-size:10px; cursor:pointer; font-family:Arial;
    font-weight:bold;
  }
  .quickCmd:active { background:rgba(255,209,102,.5); }

  #speedPanel {
    position:absolute; bottom:calc(10px + env(safe-area-inset-bottom));
    left:50%; transform:translateX(-50%);
    width:calc(100% - 20px); max-width:440px; z-index:10; text-align:center;
  }
  #speedLabel { color:#fff; font-size:12px; margin-bottom:4px; text-shadow:0 2px 8px #000; }
  #speedLabel b { color:#ffd166; font-size:16px; }
  #speedBar {
    position:relative; height:22px; background:rgba(0,0,0,.7);
    border-radius:11px; border:2px solid rgba(255,255,255,.25);
    overflow:hidden; margin-bottom:6px;
  }
  #speedFill {
    height:100%; width:0%;
    background:linear-gradient(90deg,#4caf50,#ffd166 50%,#e63946);
    transition:width .08s linear;
  }
  #speedMarks {
    position:absolute; inset:0; pointer-events:none;
    display:flex; justify-content:space-between; align-items:center;
    padding:0 6px; font-size:8px; color:rgba(255,255,255,.7);
  }
  .speedRow { display:grid; grid-template-columns:repeat(6,1fr); gap:4px; }
  .speedBtn {
    background:rgba(255,255,255,.1); border:2px solid rgba(255,255,255,.3);
    color:#fff; padding:8px 2px; border-radius:8px; font-size:11px;
    font-weight:bold; cursor:pointer; display:flex;
    align-items:center; justify-content:center; min-height:38px;
  }
  .speedBtn:active { transform:scale(0.95); }
  .speedBtn.active { background:#e63946; border-color:#e63946; }

  #touchControls {
    position:absolute; bottom:calc(150px + env(safe-area-inset-bottom));
    left:0; right:0; padding:0 10px;
    display:flex; justify-content:space-between; align-items:flex-end;
    pointer-events:none; z-index:9; gap:8px;
  }
  .touchBtn {
    width:60px; height:60px; border-radius:50%;
    background:rgba(255,255,255,.15); border:3px solid rgba(255,255,255,.4);
    color:#fff; font-size:22px; display:flex;
    align-items:center; justify-content:center;
    pointer-events:auto; cursor:pointer;
    backdrop-filter:blur(6px); transition:all .1s; user-select:none; flex-shrink:0;
  }
  .touchBtn:active { transform:scale(0.9); background:rgba(255,255,255,.3); }
  .touchBtn.jump {
    width:68px; height:68px;
    background:rgba(230,57,70,.5); border-color:rgba(230,57,70,.8);
  }
  .touchBtn.grip {
    width:68px; height:68px;
    background:rgba(76,175,80,.5); border-color:rgba(76,175,80,.8);
  }
  .touchBtn.grip.active {
    background:rgba(76,175,80,.9);
    box-shadow:0 0 30px rgba(76,175,80,.8);
  }
  .touchBtn.save {
    width:68px; height:68px;
    background:rgba(255,209,102,.6); border-color:#ffd166;
    font-size:24px;
    animation:pulseSave 1s infinite;
  }
  @keyframes pulseSave {
    0%,100% { box-shadow:0 0 0 rgba(255,209,102,0); }
    50% { box-shadow:0 0 20px rgba(255,209,102,.8); }
  }

  #danger {
    position:absolute; inset:0; pointer-events:none;
    box-shadow:inset 0 0 100px rgba(230,57,70,.9);
    opacity:0; transition:opacity .2s; z-index:5;
  }

  #electricFlash {
    position:absolute; inset:0; pointer-events:none; z-index:22;
    background:radial-gradient(circle at center,rgba(255,255,100,.8),rgba(100,150,255,.6) 40%,transparent 70%);
    opacity:0; transition:opacity .1s;
  }

  #slowMoOverlay {
    position:absolute; inset:0; pointer-events:none; z-index:24;
    background:radial-gradient(circle at center,transparent 30%,rgba(0,0,0,.6) 100%);
    opacity:0; transition:opacity .3s;
  }
  #slowMoOverlay::before {
    content:''; position:absolute; inset:0;
    background:repeating-linear-gradient(0deg,transparent,transparent 3px,rgba(255,255,255,.03) 3px,rgba(255,255,255,.03) 6px);
  }

  #momentFlash {
    position:absolute; inset:0; pointer-events:none; z-index:20;
    background:#fff; opacity:0;
  }
  #momentText {
    position:absolute; top:42%; left:50%;
    transform:translate(-50%,-50%) scale(0.5);
    color:#fff; font-size:26px; font-weight:bold; text-align:center;
    text-shadow:0 4px 20px #000, 0 0 30px #e63946;
    z-index:25; opacity:0; pointer-events:none;
    letter-spacing:1px; white-space:nowrap; padding:0 16px;
  }
  #momentText.show { animation:momentPop 1.8s ease-out forwards; }
  @keyframes momentPop {
    0%   { opacity:0; transform:translate(-50%,-50%) scale(0.3) rotate(-5deg); }
    20%  { opacity:1; transform:translate(-50%,-50%) scale(1.15) rotate(2deg); }
    40%  { transform:translate(-50%,-50%) scale(1) rotate(0deg); }
    80%  { opacity:1; }
    100% { opacity:0; transform:translate(-50%,-50%) scale(1.1); }
  }

  /* ФИНАЛ */
  #finale {
    position:absolute; inset:0; background:#000;
    z-index:200; display:none; justify-content:center;
    align-items:center; overflow:hidden;
  }
  #finale.show { display:flex; animation:fadeIn 1s ease-out forwards; }
  @keyframes fadeIn { from { opacity:0; } to { opacity:1; } }
  #finaleCanvas { position:absolute; inset:0; width:100%; height:100%; }
  .finaleContent {
    position:relative; z-index:2; text-align:center;
    color:#fff; padding:20px; max-width:90%;
  }
  .finaleContent h1 {
    font-size:32px; font-weight:bold; margin:0 0 20px;
    letter-spacing:2px; animation:fadeSlideIn 1.5s ease-out .5s both;
  }
  .finaleContent .line {
    font-size:16px; color:#ddd; line-height:1.7;
    margin:12px auto; max-width:380px; font-style:italic;
    animation:fadeSlideIn 1.5s ease-out both;
    font-family:Arial;
    font-weight:normal;
  }
  .finaleContent .line:nth-child(2) { animation-delay:1.5s; }
  .finaleContent .line:nth-child(3) { animation-delay:3.5s; }
  .finaleContent .line:nth-child(4) { animation-delay:5.5s; }
  .finaleContent .line:nth-child(5) { animation-delay:7.5s; }
  .finaleContent .finalWords {
    font-size:20px; color:#ffd166; font-weight:bold;
    margin-top:30px; animation:fadeSlideIn 2s ease-out 9.5s both;
  }
  @keyframes fadeSlideIn {
    from { opacity:0; transform:translateY(20px); }
    to   { opacity:1; transform:translateY(0); }
  }
  .finaleContent button {
    background:#ffd166; color:#1a1a2e; border:none;
    padding:14px 32px; border-radius:12px; font-size:15px;
    font-weight:bold; cursor:pointer; margin-top:24px;
    min-height:48px;
    animation:fadeSlideIn 1s ease-out 11s both;
  }
  .finaleContent button:active { transform:scale(0.96); }

  .overlay {
    position:absolute; inset:0; background:rgba(13,13,26,.95);
    display:flex; flex-direction:column; justify-content:center;
    align-items:center; color:#fff; z-index:100;
    transition:opacity .4s; padding:20px; text-align:center; overflow-y:auto;
  }
  .overlay.hidden { opacity:0; pointer-events:none; }
  .overlay h1 { color:#e63946; font-size:24px; margin:0 0 6px; letter-spacing:1px; text-shadow:0 0 20px rgba(230,57,70,.5); }
  .overlay h2 { color:#ffd166; font-size:14px; margin:0 0 12px; }
  .overlay p { color:#bbb; font-size:12px; max-width:380px; line-height:1.5; margin:0 0 12px; }
  .overlay button {
    background:#e63946; color:#fff; border:none; padding:14px 32px;
    border-radius:12px; font-size:15px; font-weight:bold; cursor:pointer;
    min-height:48px; margin:4px;
  }
  .overlay button:active { transform:scale(0.96); background:#c1121f; }

  .versionChoice { display:flex; gap:14px; margin:14px 0 20px; flex-wrap:wrap; justify-content:center; }
  .versionBtn {
    background:rgba(255,255,255,.06); border:3px solid rgba(255,255,255,.2);
    color:#fff; padding:16px 20px; border-radius:16px; cursor:pointer;
    transition:all .2s; min-width:120px;
  }
  .versionBtn:hover, .versionBtn:active { border-color:#ffd166; background:rgba(255,209,102,.1); transform:scale(1.05); }
  .versionBtn .icon { font-size:36px; display:block; margin-bottom:6px; }
  .versionBtn .name { font-size:13px; font-weight:bold; color:#ffd166; }
  .versionBtn .desc { font-size:10px; color:#888; margin-top:4px; }

  #easterEgg {
    position:fixed; inset:0; background:rgba(0,0,0,.95);
    display:none; justify-content:center; align-items:center;
    z-index:300; padding:20px; text-align:center;
  }
  #easterEgg.show { display:flex; animation:eggIn .5s ease-out; }
  @keyframes eggIn { from { opacity:0; } to { opacity:1; } }
  .eggContent {
    max-width:380px; padding:22px;
    background:linear-gradient(135deg,#1a1a2e,#2a1a3e);
    border:3px solid #ffd166; border-radius:20px;
    box-shadow:0 0 60px rgba(255,209,102,.5);
    animation:eggGlow 2s infinite alternate;
  }
  @keyframes eggGlow {
    from { box-shadow:0 0 40px rgba(255,209,102,.4); }
    to   { box-shadow:0 0 80px rgba(255,209,102,.8); }
  }
  .eggContent h1 { color:#ffd166; font-size:26px; margin:0 0 10px; text-shadow:0 0 20px rgba(255,209,102,.8); }
  .eggContent .pugBadge { font-size:56px; margin:8px 0; }
  .eggContent p { color:#ddd; font-size:13px; line-height:1.5; margin:8px 0; font-family:Arial; font-weight:normal; }
  .eggContent .sign { color:#ffd166; font-size:15px; font-weight:bold; margin-top:14px; font-style:italic; }
  .eggContent button { background:#ffd166; color:#1a1a2e; border:none; padding:12px 26px; border-radius:10px; font-size:14px; font-weight:bold; cursor:pointer; margin-top:14px; min-height:44px; }

  #secretBtn {
    position:absolute; bottom:4px; right:4px;
    width:30px; height:30px; opacity:0.05;
    z-index:50; cursor:pointer; border-radius:50%; background:#ffd166;
  }
  #secretBtn:hover, #secretBtn:active { opacity:0.3; }

  @media (max-height:640px) {
    #touchControls { bottom:calc(130px + env(safe-area-inset-bottom)); }
    .touchBtn { width:52px; height:52px; font-size:18px; }
    .touchBtn.jump, .touchBtn.grip, .touchBtn.save { width:58px; height:58px; }
    #chatPanel { bottom:calc(175px + env(safe-area-inset-bottom)); }
    #chatToggle { bottom:calc(215px + env(safe-area-inset-bottom)); }
  }

  #pcHint {
    position:absolute; bottom:calc(140px + env(safe-area-inset-bottom));
    left:50%; transform:translateX(-50%);
    color:#fff; font-size:11px; background:rgba(0,0,0,.55);
    padding:6px 16px; border-radius:20px; z-index:9;
    display:none; pointer-events:none; white-space:nowrap; text-align:center;
  }
</style>
</head>
<body>

<div id="game">
  <canvas id="cv"></canvas>

  <div id="hud" style="display:none">
    <div class="stat">🐶<b id="lives">3</b></div>
    <div class="stat">🐕<b id="friendLives">3</b></div>
    <div class="stat">⭐<b id="score">0</b></div>
  </div>

  <div id="wagonIndicator" style="display:none">Вагон: <b id="wagonName">середина</b></div>
  <div id="emotion"></div>
  <div id="progressBar" style="display:none"><div id="progressFill"></div></div>
  <div id="gripMeter"><div id="gripFill"></div></div>
  <div id="gripLabel">🖐 ХВАТКА</div>
  <div id="friendStatus">🐕 Друг: <b id="friendEmotion">идёт</b></div>

  <div id="chatToggle" style="display:none">
    💬
    <div class="badge" id="chatBadge">0</div>
  </div>

  <div id="chatPanel">
    <div id="chatLog"></div>
    <div id="chatInputRow">
      <input id="chatInput" type="text" placeholder="Напиши другу..." maxlength="40">
      <button id="chatSend">→</button>
    </div>
    <div id="quickCmds">
      <div class="quickCmd" data-cmd="держись за меня">🤝 Держись за меня</div>
      <div class="quickCmd" data-cmd="покрепче держись">💪 Покрепче держись</div>
      <div class="quickCmd" data-cmd="прыгай">🦘 Прыгай</div>
      <div class="quickCmd" data-cmd="вперёд">➡️ Вперёд</div>
    </div>
  </div>

  <div id="touchControls" style="display:none">
    <div class="touchBtn" id="btnLeft">◀</div>
    <div style="display:flex;gap:6px">
      <div class="touchBtn save" id="btnSave" style="display:none">🆘</div>
      <div class="touchBtn grip" id="btnGrip">🖐</div>
      <div class="touchBtn jump" id="btnJump">↑</div>
    </div>
    <div class="touchBtn" id="btnRight">▶</div>
  </div>

  <div id="pcHint">⌨️ A/D — бег · W — прыжок · Пробел — ХВАТКА · S — СПАСТИ · T — чат · 1-6 — скорость</div>

  <div id="speedPanel" style="display:none">
    <div id="speedLabel">Скорость: <b id="spd">0</b> км/ч</div>
    <div id="speedBar">
      <div id="speedFill"></div>
      <div id="speedMarks">
        <span>0</span><span>250</span><span>500</span><span>750</span><span>1000</span>
      </div>
    </div>
    <div class="speedRow">
      <div class="speedBtn" data-speed="100">100</div>
      <div class="speedBtn" data-speed="300">300</div>
      <div class="speedBtn" data-speed="500">500</div>
      <div class="speedBtn" data-speed="700">700</div>
      <div class="speedBtn" data-speed="900">900</div>
      <div class="speedBtn" data-speed="1000">1K</div>
    </div>
  </div>

  <div id="danger"></div>
  <div id="electricFlash"></div>
  <div id="slowMoOverlay"></div>
  <div id="momentFlash"></div>
  <div id="momentText"></div>

  <div id="secretBtn" title="..."></div>

  <div class="overlay" id="menu">
    <h1>🐶🐕 МОПС vs САПСАН</h1>
    <h2>v9.0 — ФИНАЛ: 10 км 💬</h2>
    <p>Мопсы бегут по крыше Сапсана!<br>
       💬 <b style="color:#ffd166">Чат с другом</b> — давай команды!<br>
       🎬 <b style="color:#ffd166">Спаси друга</b> в замедленной съёмке!<br>
       🛤️ Доезжай до <b>10 км</b> — и узнаешь концовку...</p>

    <div class="versionChoice">
      <div class="versionBtn" onclick="chooseVersion('pc')">
        <span class="icon">💻</span>
        <span class="name">ВЕРСИЯ ДЛЯ ПК</span>
        <span class="desc">Клавиатура</span>
      </div>
      <div class="versionBtn" onclick="chooseVersion('mobile')">
        <span class="icon">📱</span>
        <span class="name">ВЕРСИЯ ДЛЯ ТЕЛЕФОНА</span>
        <span class="desc">Тач-кнопки</span>
      </div>
    </div>

    <button onclick="startGame()">▶ ПОЕХАЛИ!</button>
  </div>

  <div class="overlay hidden" id="gameover">
    <h1 id="goTitle">ИГРА ОКОНЧЕНА</h1>
    <div id="finalScore">Очки: 0</div>
    <div id="rank">Ранг: Щенок</div>
    <p id="goReason"></p>
    <button onclick="startGame()">🔁 ЕЩЁ РАЗ</button>
    <button onclick="backToMenu()" style="background:#444;margin-top:6px">◀ В МЕНЮ</button>
  </div>

  <div id="finale">
    <canvas id="finaleCanvas"></canvas>
    <div class="finaleContent">
      <h1 id="finaleTitle">🏁 10 КМ!</h1>
      <div class="line" id="finaleLine1"></div>
      <div class="line" id="finaleLine2"></div>
      <div class="line" id="finaleLine3"></div>
      <div class="line" id="finaleLine4"></div>
      <div class="finalWords" id="finaleWords"></div>
      <button onclick="backToMenu()">◀ В МЕНЮ</button>
    </div>
  </div>

  <div id="easterEgg">
    <div class="eggContent">
      <div class="pugBadge">🐶✨</div>
      <h1>VENSUSA</h1>
      <p>Ты нашёл пасхалку! 🎉</p>
      <p>Эти мопсы доехали до 10 км благодаря <b>Vensusa</b> — легенде, которая всегда верила в мопсов.</p>
      <div class="sign">— С любовью, Мопс Зацеп и чёрный друг 🐾</div>
      <button onclick="closeEgg()">ЗАКРЫТЬ</button>
    </div>
  </div>
</div>

<script>
// ===================== КАНВАС =====================
const cv = document.getElementById('cv');
const ctx = cv.getContext('2d');
let W = 0, H = 0, DPR = 1;
let GROUND_Y = 0, TRAIN_TOP = 0;
let TRAIN_X = 0, TRAIN_W = 0;

let inputMode = 'mobile';

function applyMode() {
  const isPC = inputMode === 'pc';
  document.getElementById('touchControls').style.display =
    (state === 'playing' && !isPC) ? 'flex' : 'none';
  document.getElementById('pcHint').style.display =
    (state === 'playing' && isPC) ? 'block' : 'none';
}

function chooseVersion(mode) {
  inputMode = mode;
  document.querySelectorAll('.versionBtn').forEach(b => {
    b.style.borderColor = 'rgba(255,255,255,.2)';
    b.style.background = 'rgba(255,255,255,.06)';
  });
  const idx = mode === 'pc' ? 0 : 1;
  const btns = document.querySelectorAll('.versionBtn');
  if (btns[idx]) {
    btns[idx].style.borderColor = '#ffd166';
    btns[idx].style.background = 'rgba(255,209,102,.15)';
  }
  localStorage.setItem('pug_input_mode', mode);
  applyMode();
}

function resize() {
  DPR = Math.min(window.devicePixelRatio || 1, 2);
  W = window.innerWidth;
  H = window.innerHeight;
  cv.width = W * DPR;
  cv.height = H * DPR;
  cv.style.width = W + 'px';
  cv.style.height = H + 'px';
  ctx.setTransform(DPR, 0, 0, DPR, 0, 0);

  TRAIN_TOP = H * 0.45;
  GROUND_Y = H * 0.62;
  TRAIN_W = W * 2;

  initDecor();
  initPantographs();
  if (pug) { pug.x = pug.posOnTrain * TRAIN_W; pug.y = TRAIN_TOP; }
  if (friendPug) { friendPug.x = friendPug.posOnTrain * TRAIN_W; friendPug.y = TRAIN_TOP; }
}

window.addEventListener('resize', resize);
window.addEventListener('orientationchange', () => setTimeout(resize, 300));

// ===================== СОСТОЯНИЕ =====================
let state = 'menu';
let speed = 0, speedTarget = 100, speedSmooth = 100;
let score = 0, distance = 0, lives = 3, friendLives = 3, gameTime = 0;
let lastTime = 0;
let blinkTimer = 0, blinkPhase = 0;
let earTimer = 0, earWiggle = 0;
let tailWag = 0;
let pugEmotion = 'idle';
let emotionCooldown = 0;
let wagonCameraX = 0;

// ПРОГРЕСС К 10 КМ
const TARGET_DISTANCE = 10000; // 10 км = 10000 м
let progress = 0;

// ЗАМЕДЛЕННАЯ СЪЁМКА
let slowMoActive = false;
let slowMoTime = 0;
let slowMoScale = 0.15;
let saveWindow = 0;      // окно для спасения
let friendSaving = false; // друг в процессе спасения
let friendSaved = false;

// ДИАЛОГИ
let chatOpen = false;
let unreadMessages = 0;

let tears = [];
let friendLost = false;

let gripHold = 1.0;
let gripClicks = 0;
let gripPulse = 0;
let gripLastClick = 0;

const pug = {
  x: 0, y: 0, vy: 0, angle: 0,
  runSpeed: 0, attached: true, flying: false,
  flyX: 0, flyY: 0, flyVX: 0, flyVY: 0, flyRot: 0,
  gripBoost: 0, onTrain: true, posOnTrain: 0.5,
  invulnerable: 0
};

const friendPug = {
  x: 0, y: 0, vy: 0, angle: 0,
  runSpeed: 0, posOnTrain: 0.4,
  direction: -1, state: 'walk', stateTimer: 1.5,
  blinkTimer: 0, blinkPhase: 0,
  earTimer: 0, earWiggle: 0, tailWag: 0, emotion: 'idle',
  flying: false, flyX: 0, flyY: 0, flyVX: 0, flyVY: 0, flyRot: 0,
  invulnerable: 0,
  followingMain: false,
  gripBoost: 0
};

// ===================== ПАНТОГРАФЫ =====================
let pantographs = [];
const PANT_W = 70;

function initPantographs() {
  pantographs = [];
  const positions = [0.16, 0.33, 0.66, 0.83];
  positions.forEach((p, idx) => {
    pantographs.push({
      id: idx, posOnTrain: p, x: p * TRAIN_W,
      zapped: 0, spark: 0, height: 0
    });
  });
}

// ===================== ВВОД =====================
const keys = {};
addEventListener('keydown', e => {
  keys[e.key] = true;
  if (e.key >= '1' && e.key <= '6') setSpeed([100,300,500,700,900,1000][+e.key-1]);
  if (e.key === ' ') { e.preventDefault(); doGrip(); }
  if ((e.key === 's' || e.key === 'S' || e.key === 'ы' || e.key === 'Ы') && !chatOpen) { e.preventDefault(); doSaveFriend(); }
  if ((e.key === 't' || e.key === 'T' || e.key === 'е' || e.key === 'Е') && !chatOpen) { e.preventDefault(); toggleChat(); }
  if (chatOpen && e.key === 'Escape') { chatOpen = false; applyChat(); }
  if ([' ','ArrowUp','ArrowLeft','ArrowRight','ArrowDown'].includes(e.key)) e.preventDefault();
});
addEventListener('keyup', e => keys[e.key] = false);

let touchLeft = false, touchRight = false;
const btnLeft = document.getElementById('btnLeft');
const btnRight = document.getElementById('btnRight');
const btnJump = document.getElementById('btnJump');
const btnGrip = document.getElementById('btnGrip');
const btnSave = document.getElementById('btnSave');

function bindHold(el, onDown, onUp) {
  const down = e => { e.preventDefault(); onDown(); };
  const up = e => { e.preventDefault(); onUp(); };
  el.addEventListener('touchstart', down, { passive: false });
  el.addEventListener('touchend', up, { passive: false });
  el.addEventListener('touchcancel', up, { passive: false });
  el.addEventListener('mousedown', down);
  el.addEventListener('mouseup', up);
  el.addEventListener('mouseleave', up);
}
bindHold(btnLeft, () => touchLeft = true, () => touchLeft = false);
bindHold(btnRight, () => touchRight = true, () => touchRight = false);
btnJump.addEventListener('touchstart', e => { e.preventDefault(); doJump(); }, { passive: false });
btnJump.addEventListener('mousedown', e => { e.preventDefault(); doJump(); });
btnGrip.addEventListener('touchstart', e => { e.preventDefault(); doGrip(); }, { passive: false });
btnGrip.addEventListener('mousedown', e => { e.preventDefault(); doGrip(); });
btnSave.addEventListener('touchstart', e => { e.preventDefault(); doSaveFriend(); }, { passive: false });
btnSave.addEventListener('mousedown', e => { e.preventDefault(); doSaveFriend(); });

let touchStartX = 0, touchStartY = 0, touchStartTime = 0;
cv.addEventListener('touchstart', e => {
  const t = e.touches[0];
  touchStartX = t.clientX; touchStartY = t.clientY;
  touchStartTime = Date.now();
}, { passive: true });
cv.addEventListener('touchend', e => {
  if (state !== 'playing') return;
  const t = e.changedTouches[0];
  const dx = t.clientX - touchStartX, dy = t.clientY - touchStartY;
  const dt = Date.now() - touchStartTime;
  if (Math.abs(dx) < 30 && Math.abs(dy) < 30 && dt < 300) doJump();
}, { passive: true });

document.querySelectorAll('.speedBtn').forEach(btn => {
  const handler = e => {
    e.preventDefault();
    setSpeed(+btn.dataset.speed);
    document.querySelectorAll('.speedBtn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
  };
  btn.addEventListener('touchstart', handler, { passive: false });
  btn.addEventListener('click', handler);
});

// Чат
const chatToggle = document.getElementById('chatToggle');
const chatPanel = document.getElementById('chatPanel');
const chatInput = document.getElementById('chatInput');
const chatSend = document.getElementById('chatSend');
const chatLog = document.getElementById('chatLog');
const chatBadge = document.getElementById('chatBadge');

chatToggle.addEventListener('click', toggleChat);
chatSend.addEventListener('click', sendChat);
chatInput.addEventListener('keydown', e => {
  if (e.key === 'Enter') { e.preventDefault(); sendChat(); }
});

document.querySelectorAll('.quickCmd').forEach(cmd => {
  cmd.addEventListener('click', () => {
    const text = cmd.dataset.cmd;
    chatInput.value = text;
    sendChat();
  });
});

function toggleChat() {
  chatOpen = !chatOpen;
  applyChat();
  if (chatOpen) {
    unreadMessages = 0;
    chatBadge.style.display = 'none';
    setTimeout(() => chatInput.focus(), 100);
  }
}

function applyChat() {
  chatPanel.style.display = chatOpen ? 'flex' : 'none';
}

function sendChat() {
  const text = chatInput.value.trim();
  if (!text) return;
  addChatMessage(text, 'me');
  chatInput.value = '';
  processCommand(text);
  unreadMessages = 0;
  chatBadge.style.display = 'none';
}

function addChatMessage(text, who) {
  const msg = document.createElement('div');
  msg.className = 'chatMsg ' + who;
  msg.textContent = text;
  chatLog.appendChild(msg);
  chatLog.scrollTop = chatLog.scrollHeight;
  if (who === 'friend' && !chatOpen) {
    unreadMessages++;
    chatBadge.textContent = unreadMessages;
    chatBadge.style.display = 'flex';
  }
}

function processCommand(text) {
  const lower = text.toLowerCase();
  setTimeout(() => {
    if (/держись|держи|за меня|хватай/.test(lower)) {
      friendPug.followingMain = true;
      addChatMessage('Хорошо! Держусь за тебя! 🐾', 'friend');
      showMoment('🐕 Друг держится за тебя!');
      addChatMessage('[Система] Друг будет держаться крепче', 'system');
    } else if (/покрепче|сильнее|крепче/.test(lower)) {
      friendPug.gripBoost = 0.8;
      gripHold = Math.min(1, gripHold + 0.3);
      addChatMessage('Держусь покрепче! 💪', 'friend');
      showMoment('💪 Хватка усилена!');
    } else if (/прыгай|прыжок/.test(lower)) {
      if (friendPug.vy === 0 && !friendPug.flying && !friendLost) {
        friendPug.vy = -13;
        addChatMessage('Прыгаю! 🦘', 'friend');
      } else {
        addChatMessage('Не могу сейчас...', 'friend');
      }
    } else if (/вперёд|беги|давай/.test(lower)) {
      addChatMessage('Побежали! 🏃', 'friend');
      friendPug.direction = 1;
      friendPug.state = 'walk';
      friendPug.stateTimer = 2;
    } else if (/стой|стоп/.test(lower)) {
      addChatMessage('Стою! 🛑', 'friend');
      friendPug.state = 'idle';
      friendPug.stateTimer = 2;
    } else if (/спаси|помоги|улетаю|тону/.test(lower)) {
      addChatMessage('Помоги!!! 🆘', 'friend');
      showMoment('🆘 ДРУГ ЗОВЁТ НА ПОМОЩЬ!');
    } else if (/люблю|друг|спасибо/.test(lower)) {
      addChatMessage('Я тебя тоже люблю! ❤️', 'friend');
    } else if (/привет|хай|здорово/.test(lower)) {
      addChatMessage('Привет! 🐶', 'friend');
    } else {
      const replies = [
        'Понял! 🐾', 'Ага!', 'Хорошо!', 'Ок!',
        'Понял, держусь!', 'Ты лучший друг! ❤️',
        'Давай доедем до 10 км!'
      ];
      addChatMessage(replies[Math.floor(Math.random() * replies.length)], 'friend');
    }
  }, 500 + Math.random() * 400);
}

// ===================== ДЕЙСТВИЯ =====================
function doJump() {
  if (state !== 'playing' || pug.flying) return;
  if (pug.vy === 0) {
    pug.vy = -14;
    showMoment('🦘 ПРЫЖОК!');
    showEmotion('excited', 700);
  }
}

function doGrip() {
  if (state !== 'playing' || pug.flying) return;
  const now = performance.now();
  if (now - gripLastClick < 400) gripClicks++;
  else gripClicks = 1;
  gripLastClick = now;
  gripHold = Math.min(1, gripHold + 0.15);
  gripPulse = 1;
  pug.gripBoost = 0.5;
  btnGrip.classList.add('active');
  setTimeout(() => btnGrip.classList.remove('active'), 150);
  if (gripClicks >= 5) {
    gripHold = Math.min(1, gripHold + 0.2);
    if (gripClicks === 5) showMoment('💪 КРЕПКАЯ ХВАТКА!');
  }
  if (gripClicks >= 10) { gripHold = 1; showMoment('🔥 СУПЕР-ХВАТКА!'); }
  if (navigator.vibrate) navigator.vibrate(30);
}

// СПАСТИ ДРУГА
function doSaveFriend() {
  if (state !== 'playing') return;
  if (saveWindow > 0 && friendSaving) {
    // УСПЕШНОЕ СПАСЕНИЕ
    friendSaved = true;
    friendSaving = false;
    saveWindow = 0;
    friendPug.flying = false;
    friendPug.posOnTrain = pug.posOnTrain;
    friendPug.x = pug.x;
    friendPug.y = pug.y;
    friendPug.vy = 0;
    friendPug.flyRot = 0;
    friendPug.invulnerable = 2;
    showMoment('🎬 СПАС! Друг спасён!');
    addChatMessage('[Система] 🎉 Ты спас друга в последний момент!', 'system');
    addChatMessage('Спасибо, друг! Я думал, всё... 😭', 'friend');
    endSlowMo();
    setTimeout(() => {
      friendPug.state = 'walk';
      friendPug.stateTimer = 1;
    }, 500);
    if (navigator.vibrate) navigator.vibrate([100, 50, 200, 50, 100]);
  }
}

function startSlowMo() {
  slowMoActive = true;
  slowMoTime = 2.5;
  document.getElementById('slowMoOverlay').style.opacity = 1;
  document.getElementById('game').classList.add('shake');
}

function endSlowMo() {
  slowMoActive = false;
  document.getElementById('slowMoOverlay').style.opacity = 0;
  document.getElementById('game').classList.remove('shake');
}

function setSpeed(v) {
  speedTarget = v;
  showMoment(getSpeedMoment(v));
}

// ===================== МОМЕНТЫ =====================
const momentText = document.getElementById('momentText');
const momentFlash = document.getElementById('momentFlash');
const electricFlash = document.getElementById('electricFlash');

function getSpeedMoment(v) {
  if (v >= 1000) return '💥 1000 — ВЗЛЕТАЕМ!';
  if (v >= 900)  return '🔥 900 — ПОЧТИ 1000!';
  if (v >= 700)  return '🌪️ 700 — ДЕРЖИСЬ!';
  if (v >= 500)  return '⚠️ 500 — СДУВАЕТ!';
  if (v >= 300)  return '💨 СКОРОСТЬ РАСТЁТ!';
  return '🌅 СПОКОЙНЫЙ РАЗГОН';
}

let momentTimeout = null;
function showMoment(text) {
  momentText.textContent = text;
  momentText.classList.remove('show');
  void momentText.offsetWidth;
  momentText.classList.add('show');
  momentFlash.style.opacity = 0.6;
  setTimeout(() => momentFlash.style.opacity = 0, 100);
  if (momentTimeout) clearTimeout(momentTimeout);
  momentTimeout = setTimeout(() => momentText.classList.remove('show'), 1800);
}

// ===================== ЭМОЦИИ =====================
const emotionEl = document.getElementById('emotion');
const friendEmotionEl = document.getElementById('friendEmotion');
const EMOTION_LABELS = {
  idle: '😊 Спокоен', happy: '😄 Весело!',
  scared: '😨 Страшно!', panic: '😱 ПАНИКА!',
  excited: '🤩 Восторг!', flying: '😱 ЛЕЧУ!',
  hurt: '😫 Больно!', zapped: '⚡ ТОК!',
  crying: '😭 Плачет...'
};
const FRIEND_STATE_LABELS = {
  walk: 'идёт', jump: 'прыгает', idle: 'стоит',
  flying: 'летит!', hurt: 'ушибся', zapped: 'током!',
  following: 'за тобой', dead: 'улетел 💔'
};

function showEmotion(em, duration = 1200) {
  pugEmotion = em;
  emotionEl.textContent = EMOTION_LABELS[em] || em;
  emotionEl.style.opacity = 1;
  emotionCooldown = duration / 1000;
}

function pickEmotionForSpeed(sp) {
  if (sp < 200) return 'idle';
  if (sp < 500) return 'happy';
  if (sp < 700) return 'scared';
  if (sp < 900) return 'scared';
  return 'panic';
}

// ===================== ВАГОНЫ =====================
const wagonNames = ['начало', 'вагон 1', 'вагон 2', 'середина', 'вагон 4', 'вагон 5', 'конец'];
const wagonEl = document.getElementById('wagonName');
function updateWagonIndicator() {
  const idx = Math.min(6, Math.max(0, Math.floor(pug.posOnTrain * 6.99)));
  wagonEl.textContent = wagonNames[idx];
}

// ===================== ДЕКОРАЦИИ =====================
const train = { wheels: 0 };
let clouds = [], poles = [], sparkles = [], dust = [], passengers = [];

function initDecor() {
  clouds = [];
  for (let i = 0; i < 6; i++) {
    clouds.push({
      x: Math.random() * W, y: H * 0.05 + Math.random() * H * 0.28,
      r: 25 + Math.random() * 35, speed: 0.3 + Math.random() * 0.5
    });
  }
  poles = [];
  for (let i = 0; i < 10; i++) poles.push({ x: i * (W / 6) });
  sparkles = []; dust = [];
  initPassengers();
}

function initPassengers() {
  passengers = [];
  const nWagons = 7;
  const wagonLen = TRAIN_W / nWagons;
  for (let i = 0; i < nWagons; i++) {
    const count = 2 + Math.floor(Math.random() * 2);
    for (let j = 0; j < count; j++) {
      passengers.push({
        wagonIdx: i, x: i * wagonLen + 20 + Math.random() * (wagonLen - 40),
        reaction: 'idle', reactionTimer: 0, lookUp: 0, bounce: 0,
        color: ['#ffd166','#e63946','#4a90d9','#5a8f3c','#8a5a2b','#cdefff','#ff88aa'][Math.floor(Math.random()*7)]
      });
    }
  }
}

// ===================== ФИЗИКА =====================
function updateGame(dt) {
  // Замедленная съёмка
  if (slowMoActive) {
    dt *= slowMoScale;
    slowMoTime -= 0.016; // реальное время
    if (saveWindow > 0) saveWindow -= 0.016;
    if (slowMoTime <= 0) {
      if (friendSaving && saveWindow <= 0) {
        // не успел спасти — друг улетел
        friendSaving = false;
        friendLost = true;
        showMoment('💔 Не успел...');
        addChatMessage('[Система] 💔 Друг улетел...', 'system');
      }
      endSlowMo();
    }
  }

  gameTime += dt;
  speedSmooth += (speedTarget - speedSmooth) * dt * 3;
  speed = speedSmooth;
  distance += speed / 3.6 * dt;
  score += speed * dt * 0.02;

  // прогресс к 10 км
  progress = Math.min(1, distance / TARGET_DISTANCE);
  document.getElementById('progressFill').style.width = (progress * 100) + '%';

  // ПРОВЕРКА ФИНАЛА — 10 км
  if (distance >= TARGET_DISTANCE && state === 'playing') {
    triggerFinale();
    return;
  }

  // ТРЯСКА НА БОЛЬШОЙ СКОРОСТИ
  if (speed > 800) {
    document.getElementById('game').classList.add('shake');
  } else {
    document.getElementById('game').classList.remove('shake');
  }

  gripHold -= dt * 0.15;
  gripHold = Math.max(0, Math.min(1, gripHold));
  gripPulse = Math.max(0, gripPulse - dt * 4);

  if (pug.invulnerable > 0) pug.invulnerable -= dt;
  if (friendPug.invulnerable > 0) friendPug.invulnerable -= dt;

  blinkTimer += dt;
  if (blinkTimer > 2.5 + Math.random() * 2) { blinkPhase = 1; blinkTimer = 0; }
  if (blinkPhase > 0) { blinkPhase -= dt * 5; if (blinkPhase < 0) blinkPhase = 0; }

  earTimer += dt;
  earWiggle = Math.sin(earTimer * 8) * 0.15;

  const wagSpeed = pugEmotion === 'excited' || pugEmotion === 'happy' ? 20 :
                   pugEmotion === 'scared' || pugEmotion === 'panic' ? 4 : 8;
  tailWag += dt * wagSpeed;

  // ===== ГЛАВНЫЙ МОПС =====
  if (!pug.flying) {
    let moveX = 0;
    if (keys['ArrowLeft'] || keys['a'] || keys['A'] || touchLeft) moveX -= 1;
    if (keys['ArrowRight'] || keys['d'] || keys['D'] || touchRight) moveX += 1;

    const runFactor = 1 - Math.min(0.6, speed / 1500);
    pug.runSpeed = moveX * 280 * runFactor;
    pug.posOnTrain += (pug.runSpeed * dt) / TRAIN_W;
    pug.posOnTrain = Math.max(0, Math.min(1, pug.posOnTrain));
    pug.x = pug.posOnTrain * TRAIN_W;

    const shake = (speed / 1000) * 2 * (1 - gripHold * 0.5);
    const shakeY = Math.sin(gameTime * 30) * shake;

    const tiltForce = Math.sin(gameTime * 1.8) * (speed / 1000) * 0.9 * (1 - gripHold * 0.7);
    pug.angle += (tiltForce + moveX * 0.6) * dt;
    pug.angle *= 0.95;
    pug.angle *= (1 - gripHold * 0.3);

    if (Math.abs(pug.angle) > 0.9 && gripHold < 0.5 && !slowMoActive) detachPug();

    if ((keys['ArrowUp'] || keys['w'] || keys['W']) && pug.vy === 0 && !chatOpen) doJump();

    pug.y += pug.vy;
    pug.vy += 40 * dt;
    const baseY = TRAIN_TOP + shakeY;
    if (pug.y > baseY) { pug.y = baseY; pug.vy = 0; }
    if (pug.y === 0) pug.y = baseY;

    checkPantographCollision(pug, true);

    if (speed >= 995 && Math.random() < dt * (1.5 + (1 - gripHold) * 2) && !slowMoActive) {
      if (gripHold < 0.3) detachPug(true);
    }

    document.getElementById('danger').style.opacity =
      speed > 500 ? Math.min(1, (speed - 500) / 500) * (1 - gripHold * 0.5) : 0;

    const camTarget = Math.max(0, Math.min(TRAIN_W - W, pug.x - W / 2));
    wagonCameraX += (camTarget - wagonCameraX) * dt * 3;
  } else {
    pug.flyX += pug.flyVX * dt;
    pug.flyY += pug.flyVY * dt;
    pug.flyVY += 300 * dt;
    pug.flyRot += dt * 8;

    if (pug.flyY > GROUND_Y - 20) {
      pug.flyY = GROUND_Y - 20;
      pug.flying = false; pug.attached = false;
      lives--;
      showMoment('💥 ПАДЕНИЕ!');
      showEmotion('hurt', 1500);
      spawnDust(pug.flyX - wagonCameraX, pug.flyY);
      updateHUD();
      if (lives <= 0) gameOver('Главный мопс разбился...');
      else setTimeout(() => respawn(), 900);
    }
  }

  // ===== ДРУГ =====
  if (!friendLost) updateFriendPug(dt);
  else updateMourning(dt);

  pantographs.forEach(p => {
    if (p.zapped > 0) p.zapped -= dt;
    if (p.spark > 0) p.spark -= dt;
  });

  updatePassengers(dt);

  tears = tears.filter(t => {
    t.x += t.vx * dt; t.y += t.vy * dt; t.vy += 200 * dt; t.life -= dt;
    return t.life > 0;
  });

  train.wheels += speed * dt * 0.1;

  clouds.forEach(c => {
    c.x -= (speed / 1000) * c.speed * 300 * dt;
    if (c.x < -c.r * 2) { c.x = W + c.r * 2; c.y = H * 0.05 + Math.random() * H * 0.28; }
  });
  poles.forEach(p => {
    p.x -= (speed / 1000) * 900 * dt;
    if (p.x < -60) p.x += 10 * (W / 6);
  });

  sparkles = sparkles.filter(s => { s.x += s.vx*dt; s.y += s.vy*dt; s.life -= dt; return s.life > 0; });
  dust = dust.filter(d => { d.x += d.vx*dt; d.y += d.vy*dt; d.r += dt*20; d.life -= dt; return d.life > 0; });

  if (emotionCooldown > 0) emotionCooldown -= dt;
  else if (!pug.flying && pugEmotion !== 'zapped' && !friendLost) {
    showEmotion(pickEmotionForSpeed(speed), 800);
  }

  updateHUD();
  updateGripUI();
  updateFriendStatus();
  updateWagonIndicator();

  // показать кнопку спасения
  if (friendSaving && saveWindow > 0) {
    btnSave.style.display = 'flex';
  } else {
    btnSave.style.display = 'none';
  }
}

// ДРУГ
function updateFriendPug(dt) {
  if (friendPug.invulnerable > 0) friendPug.invulnerable -= dt;

  if (!friendPug.flying) {
    friendPug.stateTimer -= dt;
    if (friendPug.stateTimer <= 0 && !friendPug.followingMain) {
      const r = Math.random();
      if (r < 0.35) {
        friendPug.state = 'walk'; friendPug.direction = Math.random() < 0.5 ? -1 : 1;
        friendPug.stateTimer = 1 + Math.random() * 2;
      } else if (r < 0.75) {
        friendPug.state = 'jump';
        if (friendPug.vy === 0) friendPug.vy = -12 - Math.random() * 3;
        friendPug.stateTimer = 1.5;
      } else {
        friendPug.state = 'idle'; friendPug.stateTimer = 1 + Math.random() * 1.5;
      }
    }

    // если следует за главным — держится рядом
    if (friendPug.followingMain) {
      const targetPos = pug.posOnTrain - 0.05;
      const diff = targetPos - friendPug.posOnTrain;
      friendPug.posOnTrain += Math.sign(diff) * Math.min(Math.abs(diff), dt * 0.3);
      friendPug.runSpeed = Math.sign(diff) * 100;
      friendPug.state = 'walk';
    } else if (friendPug.state === 'walk') {
      const runFactor = 1 - Math.min(0.6, speed / 1500);
      friendPug.posOnTrain += (friendPug.direction * 200 * runFactor * dt) / TRAIN_W;
      if (friendPug.posOnTrain <= 0.05) { friendPug.posOnTrain = 0.05; friendPug.direction = 1; }
      if (friendPug.posOnTrain >= 0.95) { friendPug.posOnTrain = 0.95; friendPug.direction = -1; }
      friendPug.runSpeed = friendPug.direction * 200 * runFactor;
    } else friendPug.runSpeed = 0;

    friendPug.x = friendPug.posOnTrain * TRAIN_W;

    const shake = (speed / 1000) * 2 * (1 - gripHold * 0.5);
    const shakeY = Math.sin(gameTime * 30 + 1) * shake;

    friendPug.y += friendPug.vy;
    friendPug.vy += 40 * dt;
    const baseY = TRAIN_TOP + shakeY;
    if (friendPug.y > baseY) { friendPug.y = baseY; friendPug.vy = 0; }
    if (friendPug.y === 0) friendPug.y = baseY;

    friendPug.angle = Math.sin(gameTime * 1.8 + 0.5) * (speed / 1000) * 0.6 * (1 - gripHold * 0.6);
    friendPug.angle *= 0.95;

    checkPantographCollision(friendPug, false);

    friendPug.blinkTimer += dt;
    if (friendPug.blinkTimer > 2 + Math.random() * 2.5) { friendPug.blinkPhase = 1; friendPug.blinkTimer = 0; }
    if (friendPug.blinkPhase > 0) { friendPug.blinkPhase -= dt * 5; if (friendPug.blinkPhase < 0) friendPug.blinkPhase = 0; }

    friendPug.earTimer += dt;
    friendPug.earWiggle = Math.sin(friendPug.earTimer * 8 + 1) * 0.15;

    const wSpeed = friendPug.emotion === 'excited' || friendPug.emotion === 'happy' ? 20 :
                   friendPug.emotion === 'scared' || friendPug.emotion === 'panic' ? 4 : 8;
    friendPug.tailWag += dt * wSpeed;

    if (friendPug.emotion !== 'zapped') friendPug.emotion = pickEmotionForSpeed(speed);
    else if (friendPug.invulnerable <= 0) friendPug.emotion = pickEmotionForSpeed(speed);
  } else {
    friendPug.flyX += friendPug.flyVX * dt;
    friendPug.flyY += friendPug.flyVY * dt;
    friendPug.flyVY += 300 * dt;
    friendPug.flyRot += dt * 8;

    // ДРУГ ПАДАЕТ — есть шанс спасти
    if (!friendSaving && !friendSaved && friendPug.flyY > GROUND_Y * 0.3) {
      // ЗАПУСК ЗАМЕДЛЕННОЙ СЪЁМКИ
      friendSaving = true;
      saveWindow = 2.5;
      startSlowMo();
      showMoment('🎬 СПАСИ ДРУГА! ЖМИ 🆘');
      addChatMessage('[Система] 🆘 Нажми СПАСТИ чтобы поймать друга!', 'system');
      if (navigator.vibrate) navigator.vibrate([100, 100, 100]);
    }

    if (friendPug.flyY > GROUND_Y - 20) {
      friendPug.flyY = GROUND_Y - 20;
      friendPug.flying = false;
      friendLives--;
      spawnDust(friendPug.flyX, friendPug.flyY);
      updateHUD();

      if (friendLives <= 0) {
        friendLost = true;
        showMoment('💔 ДРУГ УЛЕТЕЛ...');
        friendPug.emotion = 'dead';
        friendPug.posOnTrain = -1;
        addChatMessage('[Система] 💔 Друг улетел навсегда...', 'system');
      } else {
        setTimeout(() => {
          if (state !== 'playing' || friendLost) return;
          friendPug.posOnTrain = 0.3;
          friendPug.y = TRAIN_TOP;
          friendPug.x = friendPug.posOnTrain * TRAIN_W;
          friendPug.angle = 0; friendPug.flying = false;
          friendPug.invulnerable = 1;
          friendPug.state = 'walk'; friendPug.stateTimer = 1.5;
          showMoment('🐕 ДРУГ ВЕРНУЛСЯ!');
          addChatMessage('Фух... я вернулся! 🐕', 'friend');
        }, 1200);
      }
    }
  }
}

function updateMourning(dt) {
  pug.runSpeed = 0;
  pugEmotion = 'crying';
  if (Math.random() < dt * 4) {
    const sx = pug.x - wagonCameraX + 40;
    const sy = pug.y - 25;
    tears.push({ x: sx, y: sy, vx: (Math.random() - 0.3) * 30, vy: -20 - Math.random() * 30, life: 1.2 });
  }
}

function checkPantographCollision(char, isMain) {
  for (const p of pantographs) {
    const dx = Math.abs(char.x - p.x);
    const pantTopY = TRAIN_TOP - 30 - p.height * 90;
    const onTopOfPant = char.y < TRAIN_TOP - 30 + 10;
    if (dx < PANT_W / 2 && !onTopOfPant) {
      if (char.invulnerable > 0) continue;
      zapCharacter(char, isMain, p);
    }
  }
}

function zapCharacter(char, isMain, pantograph) {
  pantograph.zapped = 0.6;
  pantograph.spark = 0.8;
  electricFlash.style.opacity = 0.9;
  setTimeout(() => electricFlash.style.opacity = 0, 150);
  if (navigator.vibrate) navigator.vibrate([100, 50, 100]);

  char.vy = -10 - Math.random() * 6;
  char.invulnerable = 1.2;

  if (isMain) {
    showMoment('⚡ ТОК! ПЕРЕПРЫГИВАЙ!');
    showEmotion('zapped', 1500);
    gripHold = Math.max(0, gripHold - 0.3);
    if (gripHold < 0.1 && Math.random() < 0.5) detachPug();
  } else {
    friendPug.emotion = 'zapped';
    friendPug.state = 'hurt';
    friendPug.stateTimer = 1;
    if (Math.random() < 0.3) detachFriendPug();
  }

  for (let i = 0; i < 15; i++) {
    sparkles.push({
      x: pantograph.x - wagonCameraX, y: TRAIN_TOP - 20 - pantograph.height * 60,
      vx: (Math.random()-0.5)*250, vy: (Math.random()-0.5)*250 - 50,
      life: 0.5, color: Math.random() < 0.5 ? '#ffff00' : '#88ccff'
    });
  }
}

function detachFriendPug() {
  if (friendPug.flying) return;
  friendPug.flying = true;
  friendPug.flyX = friendPug.x - wagonCameraX;
  friendPug.flyY = friendPug.y;
  friendPug.flyVX = (Math.random()-0.5)*200 + 150;
  friendPug.flyVY = -400;
  friendPug.flyRot = 0;
  showMoment('🐕 ДРУГА УНЕСЛО!');
  addChatMessage('Ааа! Помоги!!! 🆘', 'friend');
  friendPug.emotion = 'flying';
}

function respawn() {
  if (state !== 'playing') return;
  pug.posOnTrain = 0.5;
  pug.y = TRAIN_TOP;
  pug.x = pug.posOnTrain * TRAIN_W;
  pug.angle = 0; pug.flying = false; pug.attached = true;
  pug.invulnerable = 1.5;
  gripHold = 0.7;
  speedTarget = 200; speedSmooth = 200;
  showMoment('✨ МОПС ВЕРНУЛСЯ!');
  showEmotion('happy', 1000);
}

function spawnDust(x, y) {
  for (let i = 0; i < 12; i++) {
    dust.push({ x, y, vx: (Math.random()-0.5)*200, vy: -Math.random()*100-20, r: 4+Math.random()*8, life: 0.8 });
  }
}

function detachPug(fromMax = false) {
  if (pug.flying) return;
  pug.flying = true; pug.attached = false;
  pug.flyX = pug.x - wagonCameraX;
  pug.flyY = pug.y;
  pug.flyVX = (Math.random()-0.5)*200 + (fromMax ? 250 : 100);
  pug.flyVY = fromMax ? -420 : -200;
  pug.flyRot = 0;
  showMoment(fromMax ? '🌪️ УНЕСЛО НА 1000!' : '😱 МОПС СОРВАЛСЯ!');
  showEmotion('flying', 2000);
  for (let i = 0; i < 20; i++) {
    sparkles.push({ x: pug.flyX, y: pug.flyY, vx: (Math.random()-0.5)*300, vy: (Math.random()-0.5)*300-100, life: 0.6, color: '#ffd166' });
  }
  if (fromMax) gameOver('МОПСА УНЕСЛО НА 1000 км/ч! 🌪️🐶');
}

function updatePassengers(dt) {
  const allPugs = [];
  if (!pug.flying) allPugs.push({ x: pug.x });
  if (!friendLost && !friendPug.flying && friendPug.posOnTrain >= 0) allPugs.push({ x: friendPug.x });

  passengers.forEach(p => {
    let nearestDist = Infinity;
    allPugs.forEach(pg => { const d = Math.abs(pg.x - p.x); if (d < nearestDist) nearestDist = d; });
    if (nearestDist < 120) { p.reaction = 'surprised'; p.lookUp = Math.min(1, p.lookUp + dt * 3); p.reactionTimer = 1.5; }
    else if (nearestDist < 250) { p.reaction = 'scared'; p.lookUp = Math.min(1, p.lookUp + dt * 2); p.reactionTimer = 1.5; }
    else {
      p.lookUp = Math.max(0, p.lookUp - dt * 2);
      if (p.reactionTimer > 0) p.reactionTimer -= dt;
      else { p.reaction = 'idle'; p.lookUp = Math.max(0, p.lookUp - dt); }
    }
    if (speed > 700) { p.reaction = 'scared'; p.bounce += dt * 10; }
    else if (speed > 400) { p.bounce += dt * 5; }
    else { p.bounce *= 0.95; }
  });
}

// ===================== ФИНАЛ =====================
const finaleEl = document.getElementById('finale');
const finaleCanvas = document.getElementById('finaleCanvas');
const finaleCtx = finaleCanvas.getContext('2d');
let finaleActive = false;
let finaleTime = 0;
let finaleStars = [];

function triggerFinale() {
  state = 'finale';
  finaleActive = true;
  finaleTime = 0;
  
  finaleCanvas.width = W * DPR;
  finaleCanvas.height = H * DPR;
  finaleCanvas.style.width = W + 'px';
  finaleCanvas.style.height = H + 'px';
  finaleCtx.setTransform(DPR, 0, 0, DPR, 0, 0);
  
  finaleStars = [];
  for (let i = 0; i < 150; i++) {
    finaleStars.push({
      x: Math.random() * W, y: Math.random() * H,
      r: Math.random() * 2 + 0.5, a: Math.random(),
      speed: 0.1 + Math.random() * 0.3
    });
  }

  // скрыть HUD
  document.getElementById('hud').style.display = 'none';
  document.getElementById('wagonIndicator').style.display = 'none';
  document.getElementById('speedPanel').style.display = 'none';
  document.getElementById('touchControls').style.display = 'none';
  document.getElementById('pcHint').style.display = 'none';
  document.getElementById('danger').style.opacity = 0;
  document.getElementById('emotion').style.opacity = 0;
  document.getElementById('gripMeter').style.opacity = 0;
  document.getElementById('gripLabel').style.opacity = 0;
  document.getElementById('friendStatus').style.opacity = 0;
  document.getElementById('chatToggle').style.display = 'none';
  chatPanel.style.display = 'none';
  document.getElementById('progressBar').style.display = 'none';

  finaleEl.classList.add('show');

  const withFriend = !friendLost;
  const titleEl = document.getElementById('finaleTitle');
  const l1 = document.getElementById('finaleLine1');
  const l2 = document.getElementById('finaleLine2');
  const l3 = document.getElementById('finaleLine3');
  const l4 = document.getElementById('finaleLine4');
  const words = document.getElementById('finaleWords');

  if (withFriend) {
    titleEl.textContent = '🏁 10 КМ! ВМЕСТЕ! 🐶🐕';
    titleEl.style.color = '#4caf50';
    l1.textContent = 'Сапсан замедляется. Мопсы спрыгивают с крыши...';
    l2.textContent = 'Они стояли на перроне, тяжело дыша, но улыбаясь.';
    l3.textContent = '«Мы это сделали... вместе», — прошептал чёрный друг.';
    l4.textContent = 'И они пошли вдвоём в закат — два мопса, один путь.';
    words.textContent = '🐾 КОНЕЦ. Спасибо, что были рядом. 🐾';
    words.style.color = '#ffd166';
  } else {
    titleEl.textContent = '🏁 10 КМ... ОДИН 💔';
    titleEl.style.color = '#e63946';
    l1.textContent = 'Сапсан замедляется. Мопс спрыгивает с крыши...';
    l2.textContent = 'Он обернулся — но друга рядом не было.';
    l3.textContent = 'Слёзы катились по его морде, но он шёл вперёд.';
    l4.textContent = 'Он доехал. Один. Но он это сделал.';
    words.textContent = '💔 КОНЕЦ. Помни друга. 💔';
    words.style.color = '#e63946';
  }
}

function drawFinale(dt) {
  if (!finaleActive) return;
  finaleTime += dt;

  finaleCtx.clearRect(0, 0, W, H);

  // градиент неба (закат)
  const grad = finaleCtx.createLinearGradient(0, 0, 0, H);
  const withFriend = !friendLost;
  if (withFriend) {
    grad.addColorStop(0, '#ff9966');
    grad.addColorStop(0.5, '#ffcc99');
    grad.addColorStop(1, '#cc9966');
  } else {
    grad.addColorStop(0, '#1a1a3a');
    grad.addColorStop(0.5, '#3a2a4a');
    grad.addColorStop(1, '#1a1a2a');
  }
  finaleCtx.fillStyle = grad;
  finaleCtx.fillRect(0, 0, W, H);

  // звёзды (для грустной концовки)
  if (!withFriend) {
    finaleStars.forEach(s => {
      const a = 0.3 + Math.sin(finaleTime * 2 + s.x) * 0.3 + s.a * 0.4;
      finaleCtx.fillStyle = `rgba(255,220,150,${a})`;
      finaleCtx.beginPath();
      finaleCtx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
      finaleCtx.fill();
    });
  }

  // Солнце/луна
  if (withFriend) {
    finaleCtx.fillStyle = 'rgba(255,220,100,.8)';
    finaleCtx.beginPath();
    finaleCtx.arc(W * 0.7, H * 0.4, W * 0.15, 0, Math.PI * 2);
    finaleCtx.fill();
  } else {
    finaleCtx.fillStyle = 'rgba(220,220,255,.5)';
    finaleCtx.beginPath();
    finaleCtx.arc(W * 0.7, H * 0.3, W * 0.12, 0, Math.PI * 2);
    finaleCtx.fill();
  }

  // земля
  finaleCtx.fillStyle = withFriend ? '#5a8f3c' : '#2a3a2a';
  finaleCtx.fillRect(0, H * 0.75, W, H * 0.25);

  // Силуэты на перроне
  const baseY = H * 0.78;
  const walkProgress = Math.min(1, finaleTime / 12);
  const offsetX = walkProgress * W * 0.5;

  // главный мопс
  finaleCtx.fillStyle = '#d4a373';
  finaleCtx.beginPath();
  finaleCtx.ellipse(W / 2 - 60 - offsetX, baseY, 30, 20, 0, 0, Math.PI * 2);
  finaleCtx.fill();
  finaleCtx.beginPath();
  finaleCtx.arc(W / 2 - 40 - offsetX, baseY - 20, 18, 0, Math.PI * 2);
  finaleCtx.fill();
  // уши
  finaleCtx.fillStyle = '#5a3a1a';
  finaleCtx.beginPath(); finaleCtx.ellipse(W / 2 - 50 - offsetX, baseY - 35, 6, 8, 0, 0, Math.PI*2); finaleCtx.fill();
  finaleCtx.beginPath(); finaleCtx.ellipse(W / 2 - 32 - offsetX, baseY - 35, 6, 8, 0, 0, Math.PI*2); finaleCtx.fill();

  // чёрный друг (только если вместе)
  if (withFriend) {
    finaleCtx.fillStyle = '#2a2a2e';
    finaleCtx.beginPath();
    finaleCtx.ellipse(W / 2 + 60 - offsetX, baseY, 30, 20, 0, 0, Math.PI * 2);
    finaleCtx.fill();
    finaleCtx.beginPath();
    finaleCtx.arc(W / 2 + 40 - offsetX, baseY - 20, 18, 0, Math.PI * 2);
    finaleCtx.fill();
    finaleCtx.fillStyle = '#000';
    finaleCtx.beginPath(); finaleCtx.ellipse(W / 2 + 50 - offsetX, baseY - 35, 6, 8, 0, 0, Math.PI*2); finaleCtx.fill();
    finaleCtx.beginPath(); finaleCtx.ellipse(W / 2 + 32 - offsetX, baseY - 35, 6, 8, 0, 0, Math.PI*2); finaleCtx.fill();
  } else {
    // слёзы
    if (finaleTime > 2) {
      for (let i = 0; i < 3; i++) {
        const tearY = baseY - 25 + ((finaleTime * 30 + i * 20) % 60);
        finaleCtx.fillStyle = `rgba(120,180,255,${1 - tearY / (baseY + 20)})`;
        finaleCtx.beginPath();
        finaleCtx.arc(W / 2 - 40 - offsetX + (i-1)*5, tearY, 2, 0, Math.PI * 2);
        finaleCtx.fill();
      }
    }
  }
}

// ===================== ОТРИСОВКА =====================
function drawPug(x, y, angle, flying = false, options = {}) {
  const { color = 'brown', blink = 0, earWiggleVal = 0, tailWagVal = 0,
    emotion = 'idle', runSpeed = 0, flyRot = 0, invulnerable = 0 } = options;

  const s = Math.max(0.7, Math.min(1.15, W / 700));
  const bodyColor = color === 'black' ? '#2a2a2e' : '#d4a373';
  const bodyStroke = color === 'black' ? '#0a0a0e' : '#8a5a2b';
  const earColor = color === 'black' ? '#000' : '#5a3a1a';
  const tailColor = color === 'black' ? '#444448' : '#b8895a';

  ctx.save();
  ctx.translate(x, y);
  ctx.rotate(angle);
  if (flying) ctx.rotate(flyRot);
  ctx.scale(s, s);

  if (invulnerable > 0 && Math.floor(invulnerable * 10) % 2 === 0) ctx.globalAlpha = 0.6;

  if (emotion === 'zapped') {
    ctx.strokeStyle = '#ffff00'; ctx.lineWidth = 2;
    for (let i = 0; i < 6; i++) {
      const a = Math.random() * Math.PI * 2;
      ctx.beginPath();
      ctx.moveTo(Math.cos(a) * 30, Math.sin(a) * 30);
      ctx.lineTo(Math.cos(a + 0.3) * 45, Math.sin(a + 0.3) * 45);
      ctx.stroke();
    }
  }

  if (!flying) {
    ctx.fillStyle = 'rgba(0,0,0,.2)';
    ctx.beginPath(); ctx.ellipse(0, 28, 38, 8, 0, 0, Math.PI*2); ctx.fill();
  }

  const tailAngle = emotion === 'crying' ? 0.3 : Math.sin(tailWagVal) * 0.4;
  ctx.save(); ctx.translate(-32, -6); ctx.rotate(tailAngle);
  ctx.strokeStyle = tailColor; ctx.lineWidth = 9; ctx.lineCap = 'round';
  ctx.beginPath(); ctx.moveTo(0,0); ctx.quadraticCurveTo(-23,-19,-16,-39); ctx.stroke();
  ctx.restore();

  ctx.fillStyle = bodyColor; ctx.strokeStyle = bodyStroke; ctx.lineWidth = 3;
  ctx.beginPath(); ctx.ellipse(0,0,38,26,0,0,Math.PI*2); ctx.fill(); ctx.stroke();

  ctx.strokeStyle = bodyColor; ctx.lineWidth = 10; ctx.lineCap = 'round';
  const runPhase = gameTime * 18;
  const legA = Math.abs(runSpeed) > 10 ? Math.sin(runPhase) * 0.6 : 0;
  const legB = Math.abs(runSpeed) > 10 ? Math.sin(runPhase + Math.PI) * 0.6 : 0;
  const legSwing = flying ? Math.sin(gameTime*20)*0.5 : 0;
  ctx.beginPath(); ctx.moveTo(-20,15); ctx.lineTo(-25 + legA*10 + legSwing*10, 30); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(-8,18); ctx.lineTo(-10 + legB*10, 32); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(20,15); ctx.lineTo(25 + legB*10 - legSwing*10, 30); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(8,18); ctx.lineTo(10 + legA*10, 32); ctx.stroke();

  const headYOffset = emotion === 'crying' ? 6 : 0;
  ctx.fillStyle = bodyColor; ctx.strokeStyle = bodyStroke; ctx.lineWidth = 3;
  ctx.beginPath(); ctx.arc(38, -12 + headYOffset, 24, 0, Math.PI*2); ctx.fill(); ctx.stroke();

  const earDroop = emotion === 'crying' ? 0.9 :
                   emotion === 'scared' || emotion === 'panic' || emotion === 'zapped' ? 0.6 : 
                   emotion === 'excited' || emotion === 'happy' ? -0.2 : 0;
  ctx.fillStyle = earColor;
  ctx.save(); ctx.translate(30,-32 + headYOffset); ctx.rotate(-0.3 + earWiggleVal + earDroop);
  ctx.beginPath(); ctx.ellipse(0,0,9,12,0,0,Math.PI*2); ctx.fill(); ctx.restore();
  ctx.save(); ctx.translate(46,-32 + headYOffset); ctx.rotate(0.3 - earWiggleVal + earDroop);
  ctx.beginPath(); ctx.ellipse(0,0,9,12,0,0,Math.PI*2); ctx.fill(); ctx.restore();

  ctx.fillStyle = color === 'black' ? '#000' : '#3a2a1a';
  ctx.beginPath(); ctx.ellipse(50,-6 + headYOffset,13,10,0,0,Math.PI*2); ctx.fill();

  const blinkFactor = blink > 0 ? 0.15 : 1;
  ctx.fillStyle = '#fff';
  ctx.beginPath(); ctx.ellipse(32,-20 + headYOffset,6,6*blinkFactor,0,0,Math.PI*2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(48,-20 + headYOffset,6,6*blinkFactor,0,0,Math.PI*2); ctx.fill();

  const pupilSize = emotion === 'crying' ? 4 :
                    emotion === 'scared' || emotion === 'flying' || emotion === 'zapped' ? 1.5 :
                    emotion === 'excited' ? 3.5 : emotion === 'panic' ? 1 : 3;
  const pupilY = (emotion === 'scared' || emotion === 'panic') ? -1 : 0;
  ctx.fillStyle = '#111';
  if (blink < 0.5) {
    ctx.beginPath(); ctx.arc(33,-20 + headYOffset + pupilY,pupilSize,0,Math.PI*2); ctx.fill();
    ctx.beginPath(); ctx.arc(49,-20 + headYOffset + pupilY,pupilSize,0,Math.PI*2); ctx.fill();
  }

  if (emotion === 'crying') {
    ctx.fillStyle = 'rgba(120,180,255,.85)';
    const tearY = -12 + headYOffset + Math.sin(gameTime * 4) * 3;
    ctx.beginPath(); ctx.ellipse(30, tearY, 3, 5, 0, 0, Math.PI*2); ctx.fill();
    ctx.beginPath(); ctx.ellipse(46, tearY + 2, 2.5, 4, 0, 0, Math.PI*2); ctx.fill();
  }

  ctx.strokeStyle = color === 'black' ? '#000' : '#5a3a1a'; ctx.lineWidth = 2.5;
  if (emotion === 'crying') {
    ctx.beginPath(); ctx.moveTo(26,-28 + headYOffset); ctx.lineTo(36,-32 + headYOffset); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(44,-32 + headYOffset); ctx.lineTo(54,-28 + headYOffset); ctx.stroke();
  } else if (emotion === 'scared' || emotion === 'flying' || emotion === 'panic' || emotion === 'zapped') {
    ctx.beginPath(); ctx.moveTo(26,-30 + headYOffset); ctx.lineTo(36,-27 + headYOffset); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(44,-27 + headYOffset); ctx.lineTo(54,-30 + headYOffset); ctx.stroke();
  } else if (emotion === 'excited' || emotion === 'happy') {
    ctx.beginPath(); ctx.moveTo(26,-28 + headYOffset); ctx.lineTo(36,-31 + headYOffset); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(44,-31 + headYOffset); ctx.lineTo(54,-28 + headYOffset); ctx.stroke();
  }

  ctx.fillStyle = '#111';
  ctx.beginPath(); ctx.ellipse(60,-2 + headYOffset,4,3,0,0,Math.PI*2); ctx.fill();

  if (emotion === 'crying') {
    ctx.strokeStyle = color === 'black' ? '#000' : '#8a5a2b'; ctx.lineWidth = 2.5;
    ctx.beginPath(); ctx.arc(53, 14 + headYOffset, 6, Math.PI, 0, true); ctx.stroke();
  } else if (emotion === 'panic' || emotion === 'flying' || emotion === 'zapped') {
    ctx.fillStyle = '#8a1a1a';
    ctx.beginPath(); ctx.ellipse(55,6 + headYOffset,7,9,0,0,Math.PI*2); ctx.fill();
    ctx.fillStyle = '#e77';
    ctx.beginPath(); ctx.ellipse(53,10 + headYOffset,5,4,0,0,Math.PI*2); ctx.fill();
  } else if (emotion === 'scared') {
    ctx.fillStyle = '#8a1a1a';
    ctx.beginPath(); ctx.ellipse(55,6 + headYOffset,5,6,0,0,Math.PI*2); ctx.fill();
  } else if (emotion === 'excited' || emotion === 'happy') {
    ctx.strokeStyle = color === 'black' ? '#000' : '#8a5a2b'; ctx.lineWidth = 2.5;
    ctx.beginPath(); ctx.arc(53,4 + headYOffset,8,0,Math.PI); ctx.stroke();
    ctx.fillStyle = '#e77';
    ctx.beginPath(); ctx.ellipse(53,9 + headYOffset,3,4,0,0,Math.PI*2); ctx.fill();
  } else {
    ctx.strokeStyle = color === 'black' ? '#000' : '#8a5a2b'; ctx.lineWidth = 2.5;
    ctx.beginPath(); ctx.moveTo(48,6 + headYOffset); ctx.lineTo(60,6 + headYOffset); ctx.stroke();
  }

  ctx.restore();
}

function drawPantograph(p) {
  const x = p.x - wagonCameraX;
  if (x < -100 || x > W + 100) return;
  ctx.save();
  ctx.translate(x, TRAIN_TOP);
  const h = 30 + p.height * 90;
  ctx.fillStyle = '#666';
  ctx.fillRect(-PANT_W/2, -8, PANT_W, 8);
  ctx.strokeStyle = p.zapped > 0 ? '#ffff00' : '#888';
  ctx.lineWidth = 4;
  ctx.beginPath(); ctx.moveTo(-PANT_W/2 + 5, -8); ctx.lineTo(PANT_W/2 - 5, -h + 8); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(PANT_W/2 - 5, -8); ctx.lineTo(-PANT_W/2 + 5, -h + 8); ctx.stroke();
  ctx.fillStyle = '#999';
  ctx.fillRect(-PANT_W/2, -h, PANT_W, 6);
  const zapActive = p.zapped > 0;
  ctx.strokeStyle = zapActive ? '#ffff00' : '#ffdd00';
  ctx.lineWidth = zapActive ? 4 : 2;
  ctx.shadowColor = '#ffff00';
  ctx.shadowBlur = zapActive ? 20 : 8;
  ctx.beginPath();
  ctx.moveTo(-PANT_W/2+10, -h-5); ctx.lineTo(-10, -h-15); ctx.lineTo(5, -h-5);
  ctx.lineTo(-5, -h+5); ctx.lineTo(PANT_W/2-10, -h-10);
  ctx.stroke();
  ctx.shadowBlur = 0;
  ctx.restore();
}

function drawPassengers() {
  const trainH = Math.max(50, H * 0.12);
  const winH = trainH * 0.35;
  const winY = TRAIN_TOP + 10 + trainH * 0.2;
  passengers.forEach(p => {
    const screenX = p.x - wagonCameraX;
    if (screenX < -50 || screenX > W + 50) return;
    const bounceY = Math.sin(p.bounce + p.x) * 3;
    const headY = winY + winH * 0.45 + bounceY;
    ctx.fillStyle = p.color;
    ctx.beginPath(); ctx.ellipse(screenX, headY + 15, 12, 8, 0, 0, Math.PI * 2); ctx.fill();
    ctx.fillStyle = '#f5d5b8';
    ctx.beginPath(); ctx.arc(screenX, headY, 8, 0, Math.PI * 2); ctx.fill();
    ctx.fillStyle = '#5a3a1a';
    ctx.beginPath(); ctx.arc(screenX, headY - 3, 8, Math.PI, 0); ctx.fill();
    const eyeY = headY - p.lookUp * 2;
    if (p.reaction === 'scared' || p.reaction === 'surprised') {
      ctx.fillStyle = '#fff';
      ctx.beginPath(); ctx.arc(screenX - 3, eyeY, 2.5, 0, Math.PI*2); ctx.fill();
      ctx.beginPath(); ctx.arc(screenX + 3, eyeY, 2.5, 0, Math.PI*2); ctx.fill();
      ctx.fillStyle = '#111';
      ctx.beginPath(); ctx.arc(screenX - 3, eyeY - p.lookUp*2, 1.3, 0, Math.PI*2); ctx.fill();
      ctx.beginPath(); ctx.arc(screenX + 3, eyeY - p.lookUp*2, 1.3, 0, Math.PI*2); ctx.fill();
    } else {
      ctx.fillStyle = '#111';
      ctx.beginPath(); ctx.arc(screenX - 3, eyeY, 1.2, 0, Math.PI*2); ctx.fill();
      ctx.beginPath(); ctx.arc(screenX + 3, eyeY, 1.2, 0, Math.PI*2); ctx.fill();
    }
  });
}

function drawTrain() {
  const trainH = Math.max(50, H * 0.12);
  const trainY = TRAIN_TOP + 10;
  ctx.save();
  ctx.translate(-wagonCameraX, trainY);
  const totalLen = TRAIN_W;
  ctx.fillStyle = '#e63946'; ctx.strokeStyle = '#a4161a'; ctx.lineWidth = 4;
  ctx.beginPath(); ctx.roundRect(-20, 0, totalLen + 40, trainH, 12); ctx.fill(); ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(totalLen + 20, 0);
  ctx.quadraticCurveTo(totalLen + 80, trainH / 2, totalLen + 20, trainH);
  ctx.closePath(); ctx.fill(); ctx.stroke();
  ctx.fillStyle = '#fff';
  ctx.fillRect(-20, trainH * 0.65, totalLen + 40, 6);
  const nWagons = 7;
  const wagonLen = totalLen / nWagons;
  ctx.strokeStyle = '#a4161a'; ctx.lineWidth = 3;
  for (let i = 1; i < nWagons; i++) {
    ctx.beginPath(); ctx.moveTo(i * wagonLen, 0); ctx.lineTo(i * wagonLen, trainH); ctx.stroke();
  }
  ctx.fillStyle = '#cdefff'; ctx.strokeStyle = '#333'; ctx.lineWidth = 2;
  const winW = 30, winH = trainH * 0.35;
  for (let i = 0; i < nWagons; i++) {
    const startX = i * wagonLen + 10;
    const endX = (i + 1) * wagonLen - 10;
    for (let x = startX; x < endX - winW; x += 45) {
      ctx.beginPath(); ctx.roundRect(x, trainH * 0.2, winW, winH, 5); ctx.fill(); ctx.stroke();
    }
  }
  ctx.fillStyle = '#222';
  for (let x = 20; x < totalLen; x += 60) {
    ctx.beginPath(); ctx.arc(x, trainH + 12, 12, 0, Math.PI*2); ctx.fill();
    ctx.strokeStyle = '#555'; ctx.lineWidth = 2;
    for (let a = 0; a < 6; a++) {
      const ang = train.wheels + a * Math.PI / 3;
      ctx.beginPath();
      ctx.moveTo(x, trainH + 12);
      ctx.lineTo(x + Math.cos(ang) * 10, trainH + 12 + Math.sin(ang) * 10);
      ctx.stroke();
    }
  }
  ctx.restore();
}

function drawScene() {
  const skyGrad = ctx.createLinearGradient(0, 0, 0, GROUND_Y);
  if (speed > 900) {
    skyGrad.addColorStop(0,'#0a0a2a'); skyGrad.addColorStop(0.5,'#3a1a5a'); skyGrad.addColorStop(1,'#8a3a5a');
  } else if (speed > 700) {
    skyGrad.addColorStop(0,'#1a1a4a'); skyGrad.addColorStop(0.5,'#4a3a7a'); skyGrad.addColorStop(1,'#8a6a9a');
  } else if (speed > 500) {
    skyGrad.addColorStop(0,'#3a5a8a'); skyGrad.addColorStop(1,'#c0a0c0');
  } else {
    skyGrad.addColorStop(0,'#4a90d9'); skyGrad.addColorStop(1,'#87CEEB');
  }
  ctx.fillStyle = skyGrad;
  ctx.fillRect(0, 0, W, GROUND_Y);

  ctx.fillStyle = speed > 700 ? 'rgba(200,180,255,.7)' : 'rgba(255,255,255,.85)';
  clouds.forEach(c => {
    ctx.beginPath();
    ctx.arc(c.x, c.y, c.r, 0, Math.PI*2);
    ctx.arc(c.x+c.r*0.7, c.y-c.r*0.3, c.r*0.7, 0, Math.PI*2);
    ctx.arc(c.x-c.r*0.6, c.y+c.r*0.1, c.r*0.6, 0, Math.PI*2);
    ctx.fill();
  });

  ctx.fillStyle = speed > 700 ? '#3a4a2a' : '#5a8f3c';
  ctx.fillRect(0, GROUND_Y, W, H - GROUND_Y);
  ctx.fillStyle = '#3f6b28';
  ctx.fillRect(0, GROUND_Y, W, 6);

  if (speed > 300) {
    const intensity = Math.min(1, (speed - 300) / 700);
    ctx.strokeStyle = `rgba(255,255,255,${intensity * 0.7})`;
    ctx.lineWidth = 2;
    for (let i = 0; i < 15; i++) {
      const y = H*0.1 + (i * (GROUND_Y - H*0.15)) / 15;
      const len = 40 + intensity * 160;
      const x = (i * 173 + gameTime * speed * 2) % (W + 300) - 150;
      ctx.beginPath(); ctx.moveTo(x, y); ctx.lineTo(x - len, y); ctx.stroke();
    }
  }

  poles.forEach(p => {
    ctx.fillStyle = '#8a6a4a';
    ctx.fillRect(p.x, GROUND_Y - 60, 5, 60);
    ctx.fillStyle = '#6a4a2a';
    ctx.fillRect(p.x - 12, GROUND_Y - 65, 30, 6);
  });

  ctx.fillStyle = '#777';
  ctx.fillRect(0, GROUND_Y + 8, W, 5);

  drawTrain();
  drawPassengers();
  pantographs.forEach(p => drawPantograph(p));

  sparkles.forEach(s => {
    ctx.fillStyle = s.color;
    ctx.globalAlpha = s.life / 0.6;
    ctx.beginPath(); ctx.arc(s.x, s.y, 4, 0, Math.PI*2); ctx.fill();
    ctx.globalAlpha = 1;
  });

  dust.forEach(d => {
    ctx.fillStyle = `rgba(180,160,120,${d.life})`;
    ctx.beginPath(); ctx.arc(d.x, d.y, d.r, 0, Math.PI*2); ctx.fill();
  });

  if (!friendLost && friendPug.posOnTrain >= 0) {
    const friendScreenX = friendPug.flying ? friendPug.flyX : (friendPug.x - wagonCameraX);
    drawPug(friendScreenX, friendPug.y, friendPug.angle, friendPug.flying, {
      color: 'black', blink: friendPug.blinkPhase, earWiggleVal: friendPug.earWiggle,
      tailWagVal: friendPug.tailWag, emotion: friendPug.emotion,
      runSpeed: friendPug.runSpeed, flyRot: friendPug.flyRot, invulnerable: friendPug.invulnerable
    });
  }

  if (pug.flying) {
    drawPug(pug.flyX, pug.flyY, pug.angle, true, {
      color: 'brown', blink: blinkPhase, earWiggleVal: earWiggle,
      tailWagVal: tailWag, emotion: pugEmotion, runSpeed: 0,
      flyRot: pug.flyRot, invulnerable: pug.invulnerable
    });
  } else {
    const screenX = pug.x - wagonCameraX;
    drawPug(screenX, pug.y, pug.angle, false, {
      color: 'brown', blink: blinkPhase, earWiggleVal: earWiggle,
      tailWagVal: tailWag, emotion: pugEmotion, runSpeed: pug.runSpeed,
      invulnerable: pug.invulnerable
    });
  }

  tears.forEach(t => {
    ctx.fillStyle = `rgba(120,180,255,${Math.min(1, t.life * 2)})`;
    ctx.beginPath(); ctx.arc(t.x, t.y, 3, 0, Math.PI*2); ctx.fill();
  });

  if (friendLost && !pug.flying) {
    ctx.save();
    ctx.globalAlpha = 0.5 + Math.sin(gameTime * 2) * 0.3;
    ctx.font = '24px Arial';
    ctx.textAlign = 'center';
    ctx.fillText('💔', pug.x - wagonCameraX + 20, pug.y - 60);
    ctx.restore();
  }

  if (speed > 900 && !pug.flying && !friendLost) {
    ctx.save();
    ctx.fillStyle = '#e63946'; ctx.strokeStyle = '#fff'; ctx.lineWidth = 4;
    ctx.font = `bold ${Math.max(18, W*0.04)}px Arial`;
    ctx.textAlign = 'center';
    ctx.globalAlpha = 0.7 + Math.sin(gameTime * 10) * 0.3;
    ctx.strokeText('⚡ ПЕРЕПРЫГИВАЙ ПАНТОГРАФЫ! ⚡', W/2, H*0.15);
    ctx.fillText('⚡ ПЕРЕПРЫГИВАЙ ПАНТОГРАФЫ! ⚡', W/2, H*0.15);
    ctx.restore();
  }
}

function updateHUD() {
  document.getElementById('lives').textContent = lives;
  document.getElementById('friendLives').textContent = friendLost ? '💔' : friendLives;
  document.getElementById('score').textContent = Math.floor(score);
  document.getElementById('spd').textContent = Math.floor(speed);
  document.getElementById('speedFill').style.width = Math.min(100, speed/10) + '%';
}

function updateGripUI() {
  const gm = document.getElementById('gripMeter');
  const gl = document.getElementById('gripLabel');
  const gf = document.getElementById('gripFill');
  if (state === 'playing') {
    gm.style.opacity = 1; gl.style.opacity = 1;
    gf.style.width = (gripHold * 100) + '%';
    if (gripHold > 0.6) gf.style.background = 'linear-gradient(90deg,#4caf50,#8bc34a)';
    else if (gripHold > 0.3) gf.style.background = 'linear-gradient(90deg,#ffd166,#ff9800)';
    else gf.style.background = 'linear-gradient(90deg,#e63946,#ff5722)';
  } else {
    gm.style.opacity = 0; gl.style.opacity = 0;
  }
}

function updateFriendStatus() {
  const el = document.getElementById('friendStatus');
  el.style.opacity = 1;
  if (friendLost) { friendEmotionEl.textContent = 'улетел 💔'; return; }
  let st = friendPug.followingMain ? 'following' : friendPug.state;
  if (friendPug.flying) st = 'flying';
  if (friendPug.emotion === 'zapped') st = 'zapped';
  friendEmotionEl.textContent = FRIEND_STATE_LABELS[st] || st;
}

// ===================== ЦИКЛ =====================
function gameLoop(ts) {
  if (!lastTime) lastTime = ts;
  let dt = (ts - lastTime) / 1000;
  lastTime = ts;
  dt = Math.min(dt, 0.05);

  if (state === 'playing') updateGame(dt);
  else clouds.forEach(c => { c.x -= 0.2; if (c.x < -80) c.x = W + 80; });

  drawScene();
  if (finaleActive) drawFinale(dt);
  requestAnimationFrame(gameLoop);
}

// ===================== СТАРТ =====================
function startGame() {
  state = 'playing';
  speedSmooth = 100; speedTarget = 100;
  score = 0; distance = 0; progress = 0;
  lives = 3; friendLives = 3; gameTime = 0;
  gripHold = 0.7; gripClicks = 0; gripLastClick = 0;
  pug.posOnTrain = 0.5;
  pug.x = pug.posOnTrain * TRAIN_W;
  pug.y = TRAIN_TOP;
  pug.vy = 0; pug.angle = 0; pug.runSpeed = 0;
  pug.flying = false; pug.attached = true; pug.gripBoost = 0;
  pug.invulnerable = 1;
  friendPug.posOnTrain = 0.4;
  friendPug.x = friendPug.posOnTrain * TRAIN_W;
  friendPug.y = TRAIN_TOP;
  friendPug.vy = 0; friendPug.angle = 0;
  friendPug.state = 'walk'; friendPug.stateTimer = 1.5;
  friendPug.flying = false; friendPug.emotion = 'idle';
  friendPug.invulnerable = 1;
  friendPug.followingMain = false;
  friendPug.gripBoost = 0;
  friendLost = false;
  friendSaving = false; friendSaved = false;
  tears = [];
  train.wheels = 0;
  sparkles = []; dust = [];
  wagonCameraX = Math.max(0, Math.min(TRAIN_W - W, pug.x - W / 2));
  initDecor();
  initPantographs();
  endSlowMo();

  // очистить чат
  chatLog.innerHTML = '';
  addChatMessage('[Система] 🎬 Погнали до 10 км!', 'system');
  addChatMessage('Привет! Погнали! 🐾', 'friend');

  document.getElementById('menu').classList.add('hidden');
  document.getElementById('gameover').classList.add('hidden');
  document.getElementById('finale').classList.remove('show');
  finaleActive = false;
  document.getElementById('hud').style.display = 'flex';
  document.getElementById('wagonIndicator').style.display = 'block';
  document.getElementById('speedPanel').style.display = 'block';
  document.getElementById('progressBar').style.display = 'block';
  document.getElementById('chatToggle').style.display = 'flex';
  document.getElementById('danger').style.opacity = 0;
  document.querySelectorAll('.speedBtn').forEach(b => b.classList.remove('active'));
  showMoment('🎬 ПОЕХАЛИ! ДО 10 КМ!');
  showEmotion('happy', 1500);
  updateHUD();
  applyMode();
}

function gameOver(reason) {
  state = 'gameover';
  document.getElementById('goTitle').textContent =
    reason.includes('1000') ? 'МОПСА УНЕСЛО! 🌪️🐶' : 'ИГРА ОКОНЧЕНА';
  document.getElementById('finalScore').textContent = 'Очки: ' + Math.floor(score);
  document.getElementById('rank').textContent = 'Ранг: ' + getRank(Math.floor(score));
  document.getElementById('goReason').textContent = reason;
  document.getElementById('gameover').classList.remove('hidden');
  document.getElementById('hud').style.display = 'none';
  document.getElementById('wagonIndicator').style.display = 'none';
  document.getElementById('speedPanel').style.display = 'none';
  document.getElementById('touchControls').style.display = 'none';
  document.getElementById('pcHint').style.display = 'none';
  document.getElementById('danger').style.opacity = 0;
  document.getElementById('emotion').style.opacity = 0;
  document.getElementById('gripMeter').style.opacity = 0;
  document.getElementById('gripLabel').style.opacity = 0;
  document.getElementById('friendStatus').style.opacity = 0;
  document.getElementById('chatToggle').style.display = 'none';
  document.getElementById('progressBar').style.display = 'none';
  chatPanel.style.display = 'none';
}

function backToMenu() {
  state = 'menu';
  document.getElementById('gameover').classList.add('hidden');
  document.getElementById('menu').classList.remove('hidden');
  document.getElementById('finale').classList.remove('show');
  finaleActive = false;
  document.getElementById('touchControls').style.display = 'none';
  document.getElementById('pcHint').style.display = 'none';
  chatPanel.style.display = 'none';
  chatOpen = false;
}

function getRank(s) {
  if (s < 500) return 'Щенок 🐾';
  if (s < 1500) return 'Мопс-стажёр 🐶';
  if (s < 3000) return 'Мопс-зацеп 🦴';
  if (s < 5000) return 'Мопс-пилот ✈️';
  if (s < 8000) return 'Супер-мопс 🚀';
  return 'ЛЕГЕНДА САПСАНА 🌟';
}

// ===================== ПАСХАЛКА =====================
const eggEl = document.getElementById('easterEgg');
const secretBtn = document.getElementById('secretBtn');
function openEgg() { eggEl.classList.add('show'); if (navigator.vibrate) navigator.vibrate([100, 50, 100, 50, 300]); }
function closeEgg() { eggEl.classList.remove('show'); }
secretBtn.addEventListener('click', openEgg);
secretBtn.addEventListener('touchstart', e => { e.preventDefault(); openEgg(); }, { passive: false });

let hudTaps = 0, hudTapTimer = null;
const scoreStat = document.getElementById('score').parentElement;
scoreStat.addEventListener('click', () => {
  hudTaps++;
  clearTimeout(hudTapTimer);
  hudTapTimer = setTimeout(() => hudTaps = 0, 1000);
  if (hudTaps >= 3) { openEgg(); hudTaps = 0; }
});
window.Vensusa = () => { openEgg(); console.log('🐶 Vensusa найден!'); };

// ===================== СТАРТ =====================
resize();
requestAnimationFrame(gameLoop);

if (!CanvasRenderingContext2D.prototype.roundRect) {
  CanvasRenderingContext2D.prototype.roundRect = function(x,y,w,h,r){
    this.beginPath();
    this.moveTo(x+r,y);
    this.arcTo(x+w,y,x+w,y+h,r);
    this.arcTo(x+w,y+h,x,y+h,r);
    this.arcTo(x,y+h,x,y,r);
    this.arcTo(x,y,x+w,y,r);
    this.closePath();
    return this;
  };
}

const savedMode = localStorage.getItem('pug_input_mode');
if (savedMode) {
  inputMode = savedMode;
  chooseVersion(savedMode);
}
</script>
</body>
</html>
