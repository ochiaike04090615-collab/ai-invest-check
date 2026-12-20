[index.html](https://github.com/user-attachments/files/36614466/index.html)
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#000000">
<title>AI投資判断 質問票 // THE GRID</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DotGothic16&family=Noto+Sans+JP:wght@400;500;700&family=Share+Tech+Mono&display=swap" rel="stylesheet">
<style>
:root{
  --g:#00ff66; --g2:#00c853; --gd:#0a3d1e; --gdd:#041a0c;
  --c:#33e1ff; --cd:#0b3440;
  --amber:#ffcc33;
  --bg:#000; --panel:rgba(0,14,6,.78);
  --txt:#c8ffd9; --mute:#5fae7c;
  --mono:'Share Tech Mono',ui-monospace,monospace;
  --dot:'DotGothic16','Share Tech Mono',monospace;
  --jp:'Noto Sans JP',system-ui,sans-serif;
}
*{box-sizing:border-box}
[hidden]{display:none!important}
html,body{margin:0;height:100%;background:var(--bg);color:var(--txt);font-family:var(--jp);overflow-x:hidden}
body{min-height:100vh}
#rain{position:fixed;inset:0;width:100%;height:100%;z-index:0;display:block}
.crt{pointer-events:none;position:fixed;inset:0;z-index:50;
  background:repeating-linear-gradient(to bottom,rgba(0,0,0,0) 0,rgba(0,0,0,0) 2px,rgba(0,0,0,.28) 3px,rgba(0,0,0,0) 4px);
  mix-blend-mode:multiply}
.vignette{pointer-events:none;position:fixed;inset:0;z-index:49;
  background:radial-gradient(ellipse at center,rgba(0,0,0,0) 45%,rgba(0,0,0,.85) 100%)}
.flicker{pointer-events:none;position:fixed;inset:0;z-index:48;background:rgba(0,255,102,.025);animation:flick 4s infinite steps(1)}
@keyframes flick{0%,100%{opacity:.4}7%{opacity:.9}8%{opacity:.2}50%{opacity:.6}51%{opacity:1}52%{opacity:.4}}
.flash{pointer-events:none;position:fixed;inset:0;z-index:60;background:var(--g);opacity:0}
.flash.on{animation:flash .45s ease-out}
.flash.cy.on{background:var(--c)}
@keyframes flash{0%{opacity:.35}100%{opacity:0}}

main{position:relative;z-index:10;min-height:100vh;display:flex;flex-direction:column;align-items:center;
  padding:max(16px,env(safe-area-inset-top)) 16px 40px}
header.hud{width:100%;max-width:880px;display:flex;justify-content:space-between;align-items:center;
  font-family:var(--mono);font-size:12px;color:var(--mute);letter-spacing:.12em;padding:6px 2px 12px}
header.hud b{color:var(--g)}
.hud-right{display:flex;gap:10px;align-items:center}
.blink{animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}

.panel{width:100%;max-width:880px;background:var(--panel);border:1px solid rgba(0,255,102,.35);
  box-shadow:0 0 0 1px rgba(0,255,102,.08) inset,0 0 40px rgba(0,255,102,.12),0 0 120px rgba(0,255,102,.06);
  backdrop-filter:blur(2px);-webkit-backdrop-filter:blur(2px);padding:28px 26px;position:relative}
.panel::before,.panel::after{content:"";position:absolute;width:18px;height:18px;border:2px solid var(--g)}
.panel::before{top:-2px;left:-2px;border-right:none;border-bottom:none}
.panel::after{bottom:-2px;right:-2px;border-left:none;border-top:none}
.screen{display:none}
.screen.active{display:block;animation:materialize .6s ease-out}
@keyframes materialize{0%{opacity:0;filter:blur(6px) brightness(3);transform:scale(1.02)}60%{opacity:1;filter:blur(0) brightness(1.4)}100%{filter:none;transform:none}}

.tag{font-family:var(--mono);font-size:12px;color:var(--g);letter-spacing:.25em;margin-bottom:8px;display:block}
h1,h2{font-family:var(--dot);font-weight:400;color:var(--g);margin:0 0 14px;line-height:1.35;
  text-shadow:0 0 6px rgba(0,255,102,.8),0 0 18px rgba(0,255,102,.4)}
h1{font-size:clamp(26px,5vw,42px)}
h2{font-size:clamp(20px,3.6vw,28px)}
p{line-height:1.85;margin:0 0 12px}
.mute{color:var(--mute)}
.small{font-size:13px}

.glitch{position:relative;display:inline-block}
.glitch::before,.glitch::after{content:attr(data-text);position:absolute;inset:0;overflow:hidden}
.glitch::before{color:var(--c);transform:translate(2px,0);clip-path:inset(0 0 60% 0);animation:gl1 2.8s infinite steps(2)}
.glitch::after{color:#ff2b6a;transform:translate(-2px,0);clip-path:inset(55% 0 0 0);animation:gl2 3.3s infinite steps(2)}
@keyframes gl1{0%,88%{transform:none;opacity:0}90%{transform:translate(3px,-1px);opacity:.8}94%{transform:translate(-3px,1px);clip-path:inset(20% 0 40% 0)}98%{opacity:0}}
@keyframes gl2{0%,84%{transform:none;opacity:0}86%{transform:translate(-4px,1px);opacity:.7}92%{transform:translate(2px,0);clip-path:inset(70% 0 5% 0)}96%{opacity:0}}

/* boot */
#boot{font-family:var(--mono);font-size:14px;color:var(--g);min-height:300px;white-space:pre-wrap;line-height:1.7}
#boot .dim{color:var(--mute)}
.cursor{display:inline-block;width:.6em;height:1.1em;background:var(--g);vertical-align:-3px;animation:blink .8s steps(1) infinite;box-shadow:0 0 8px var(--g)}

/* buttons */
.btn{font-family:var(--dot);font-size:18px;letter-spacing:.08em;color:var(--g);background:rgba(0,40,18,.6);
  border:1px solid var(--g);padding:14px 26px;cursor:pointer;position:relative;overflow:hidden;
  text-shadow:0 0 6px rgba(0,255,102,.7);box-shadow:0 0 14px rgba(0,255,102,.25) inset,0 0 10px rgba(0,255,102,.2);
  transition:background .15s,transform .1s,box-shadow .2s;min-height:52px}
.btn:hover{background:rgba(0,255,102,.14);box-shadow:0 0 24px rgba(0,255,102,.45) inset,0 0 26px rgba(0,255,102,.45)}
.btn:active{transform:scale(.97)}
.btn:focus-visible{outline:2px solid var(--amber);outline-offset:3px}
.btn::after{content:"";position:absolute;top:0;left:-120%;width:60%;height:100%;
  background:linear-gradient(90deg,transparent,rgba(0,255,102,.35),transparent);transform:skewX(-20deg)}
.btn:hover::after{animation:sweep .7s}
@keyframes sweep{to{left:160%}}
.btn.cy{color:var(--c);border-color:var(--c);background:rgba(0,30,40,.6);text-shadow:0 0 6px rgba(51,225,255,.7);
  box-shadow:0 0 14px rgba(51,225,255,.25) inset,0 0 10px rgba(51,225,255,.2)}
.btn.cy:hover{background:rgba(51,225,255,.14);box-shadow:0 0 24px rgba(51,225,255,.45) inset,0 0 26px rgba(51,225,255,.45)}
.btn.cy::after{background:linear-gradient(90deg,transparent,rgba(51,225,255,.35),transparent)}
.btn.ghost{border-color:rgba(0,255,102,.35);color:var(--mute);font-size:14px;padding:10px 16px;min-height:42px;box-shadow:none;text-shadow:none}
.btn[disabled]{opacity:.4;pointer-events:none}
.row{display:flex;gap:12px;flex-wrap:wrap;align-items:center}
.row.end{justify-content:flex-end}
.row.between{justify-content:space-between}

/* form */
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:16px 18px;margin:18px 0 22px}
@media (max-width:640px){.grid2{grid-template-columns:1fr}}
label.f{display:block;font-family:var(--mono);font-size:12px;letter-spacing:.2em;color:var(--g);margin-bottom:6px}
label.f .req{color:var(--amber);margin-left:6px}
input[type=text],input[type=password],input[type=date],select,textarea{width:100%;font-family:var(--jp);font-size:16px;color:var(--txt);
  background:rgba(0,20,8,.85);border:1px solid rgba(0,255,102,.35);padding:12px 12px;outline:none;border-radius:0;
  caret-color:var(--g);transition:border-color .2s,box-shadow .2s}
input:focus,select:focus,textarea:focus{border-color:var(--g);box-shadow:0 0 0 1px var(--g),0 0 18px rgba(0,255,102,.35)}
input.err{border-color:#ff5c8a;box-shadow:0 0 0 1px #ff5c8a}
textarea{min-height:80px;resize:vertical}
select option{background:#021}
input:-webkit-autofill,input:-webkit-autofill:hover,input:-webkit-autofill:focus,input:-webkit-autofill:active{
  -webkit-text-fill-color:var(--txt)!important;caret-color:var(--g);
  -webkit-box-shadow:0 0 0 1000px #021408 inset!important;box-shadow:0 0 0 1000px #021408 inset!important;
  transition:background-color 99999s ease-out 0s;background-image:none!important}
input:-webkit-autofill:focus{-webkit-box-shadow:0 0 0 1000px #021408 inset,0 0 0 1px var(--g)!important}
input:autofill{background:#021408!important}

.errmsg{color:#ff7aa0;font-size:13px;min-height:18px;margin-top:4px;font-family:var(--mono)}

/* tree HUD */
.tree{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;margin:0 0 22px}
.node{border:1px solid rgba(0,255,102,.25);padding:8px 6px 9px;text-align:center;font-family:var(--mono);font-size:11px;
  color:var(--mute);background:rgba(0,10,4,.6);position:relative;transition:all .4s}
.node b{display:block;font-family:var(--dot);font-weight:400;font-size:18px;color:var(--mute);letter-spacing:.05em}
.node .st{display:block;margin-top:2px;letter-spacing:.1em;font-size:10px}
.node.cur{border-color:var(--amber);color:var(--amber);box-shadow:0 0 14px rgba(255,204,51,.35)}
.node.cur b{color:var(--amber);text-shadow:0 0 8px rgba(255,204,51,.7)}
.node.yes{border-color:var(--g);color:var(--g);box-shadow:0 0 12px rgba(0,255,102,.3) inset}
.node.yes b{color:var(--g);text-shadow:0 0 8px rgba(0,255,102,.8)}
.node.no{border-color:var(--c);color:var(--c);box-shadow:0 0 12px rgba(51,225,255,.25) inset}
.node.no b{color:var(--c);text-shadow:0 0 8px rgba(51,225,255,.8)}
.node.cur::after{content:"";position:absolute;left:0;right:0;bottom:-1px;height:2px;background:var(--amber);animation:scanbar 1.2s linear infinite}
@keyframes scanbar{0%{transform:scaleX(0);transform-origin:left}50%{transform:scaleX(1);transform-origin:left}51%{transform-origin:right}100%{transform:scaleX(0);transform-origin:right}}

.qtext{font-family:var(--dot);font-size:clamp(20px,3.6vw,27px);line-height:1.6;color:#e6ffee;min-height:4.8em;margin:6px 0 10px;
  text-shadow:0 0 8px rgba(0,255,102,.45)}
.qhint{font-size:14px;color:var(--mute);margin-bottom:24px;border-left:2px solid var(--gd);padding-left:10px}
.yn{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.yn .btn{font-size:24px;padding:22px 10px;min-height:84px}
.yn .btn small{display:block;font-family:var(--mono);font-size:11px;letter-spacing:.2em;opacity:.7;margin-top:4px}

.chips{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:10px;margin:16px 0}
.chip{display:flex;align-items:center;gap:10px;padding:12px 12px;border:1px solid rgba(51,225,255,.35);cursor:pointer;
  background:rgba(0,24,32,.55);font-size:15px;user-select:none;transition:all .15s;min-height:48px}
.chip input{appearance:none;-webkit-appearance:none;width:18px;height:18px;border:1px solid var(--c);margin:0;flex:none;display:grid;place-items:center}
.chip input:checked{background:var(--c);box-shadow:0 0 10px var(--c)}
.chip input:checked::after{content:"✓";color:#001;font-size:13px;font-weight:700}
.chip:has(input:checked){border-color:var(--c);color:#e8fbff;box-shadow:0 0 14px rgba(51,225,255,.3) inset}
.note{border:1px dashed rgba(51,225,255,.4);padding:10px 12px;color:#bdefff;font-size:14px;margin:6px 0 4px;background:rgba(0,20,28,.4)}

/* confirm */
.kv{display:grid;grid-template-columns:140px 1fr;gap:6px 14px;font-size:15px;margin-bottom:18px}
.kv dt{font-family:var(--mono);color:var(--mute);font-size:12px;letter-spacing:.15em;padding-top:3px}
.kv dd{margin:0}
.ans{border:1px solid rgba(0,255,102,.22);padding:12px 14px;margin-bottom:10px;background:rgba(0,12,5,.55)}
.ans .h{display:flex;justify-content:space-between;align-items:center;gap:10px}
.ans .q{font-size:14px;color:var(--txt);margin:6px 0}
.pill{font-family:var(--mono);font-size:12px;letter-spacing:.15em;padding:3px 10px;border:1px solid}
.pill.yes{color:var(--g);border-color:var(--g)}
.pill.no{color:var(--c);border-color:var(--c)}
.sub{font-size:13px;color:#a8e8f5}

/* result */
.sec{margin:0 0 22px;padding:16px 16px 6px;border-left:3px solid var(--g);background:linear-gradient(90deg,rgba(0,255,102,.07),transparent 70%)}
.sec.cy{border-left-color:var(--c);background:linear-gradient(90deg,rgba(51,225,255,.07),transparent 70%)}
.sec.am{border-left-color:var(--amber);background:linear-gradient(90deg,rgba(255,204,51,.07),transparent 70%)}
.sec h3{font-family:var(--dot);font-weight:400;font-size:19px;margin:0 0 10px;color:var(--g)}
.sec.cy h3{color:var(--c)} .sec.am h3{color:var(--amber)}
.sec ul,.sec ol{margin:0 0 10px;padding-left:1.3em;line-height:1.8}
.sec li{margin-bottom:4px}
.decrypt{opacity:0}
.decrypt.on{opacity:1;animation:dec .5s ease-out}
@keyframes dec{0%{filter:blur(4px);letter-spacing:.3em}100%{filter:none;letter-spacing:normal}}

.status{font-family:var(--mono);font-size:12px;letter-spacing:.12em;padding:8px 12px;border:1px solid rgba(0,255,102,.3);margin:0 0 18px;color:var(--mute)}
.status.ok{color:var(--g);border-color:var(--g)}
.status.warn{color:var(--amber);border-color:var(--amber)}

/* overlay transmission */
#xmit{position:fixed;inset:0;z-index:70;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,.82);flex-direction:column;gap:18px}
#xmit.on{display:flex}
#xmit .big{font-family:var(--dot);font-size:clamp(22px,4vw,34px);color:var(--g);text-shadow:0 0 12px var(--g)}
#xmit .bar{width:min(420px,80vw);height:10px;border:1px solid var(--g);position:relative}
#xmit .bar i{position:absolute;left:0;top:0;bottom:0;background:var(--g);box-shadow:0 0 12px var(--g);width:0}
#xmit .hex{font-family:var(--mono);font-size:12px;color:var(--mute);width:min(520px,86vw);height:4.5em;overflow:hidden;word-break:break-all}

/* admin */
.tabs{display:flex;gap:8px;margin-bottom:16px;flex-wrap:wrap}
.filters{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:12px}
@media (max-width:760px){.filters{grid-template-columns:1fr 1fr}}
.filters input,.filters select{font-size:14px;padding:9px 10px}
.stats{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;margin:12px 0 18px}
@media (max-width:640px){.stats{grid-template-columns:1fr 1fr}}
.stat{border:1px solid rgba(0,255,102,.25);padding:10px;background:rgba(0,12,5,.55);font-family:var(--mono);font-size:12px}
.stat b{font-family:var(--dot);font-weight:400;font-size:16px;color:var(--g);display:block;margin-bottom:6px}
.barrow{display:flex;height:8px;margin:6px 0 4px;background:rgba(255,255,255,.05)}
.barrow .y{background:var(--g);box-shadow:0 0 6px var(--g)}
.barrow .n{background:var(--c);box-shadow:0 0 6px var(--c)}
.tbl{width:100%;border-collapse:collapse;font-size:13px}
.tbl th{font-family:var(--mono);font-weight:400;color:var(--mute);letter-spacing:.12em;font-size:11px;text-align:left;border-bottom:1px solid rgba(0,255,102,.35);padding:8px 6px}
.tbl td{border-bottom:1px solid rgba(0,255,102,.12);padding:9px 6px;vertical-align:top}
.tbl tr.r{cursor:pointer}
.tbl tr.r:hover td{background:rgba(0,255,102,.07)}
.tblwrap{overflow-x:auto}
.yn5{font-family:var(--mono);letter-spacing:.1em;white-space:nowrap}
.yn5 .y{color:var(--g)} .yn5 .n{color:var(--c)}
.unres{display:flex;flex-wrap:wrap;gap:6px;margin:8px 0 18px}
.unres span{font-size:12px;border:1px solid rgba(51,225,255,.4);padding:3px 8px;color:#bdefff;font-family:var(--jp)}
.unres span em{font-style:normal;color:var(--c);font-family:var(--mono);margin-left:6px}

#modal{position:fixed;inset:0;z-index:65;background:rgba(0,0,0,.78);display:none;align-items:flex-start;justify-content:center;overflow:auto;padding:40px 14px}
#modal.on{display:flex}
#modal .panel{max-width:720px}
.path{font-family:var(--mono);font-size:12px;color:var(--g);line-height:2;word-break:break-all}
.path span{border:1px solid rgba(0,255,102,.35);padding:2px 6px;margin-right:4px;white-space:nowrap}
.path span.n{border-color:rgba(51,225,255,.5);color:var(--c)}

.ripple{position:fixed;pointer-events:none;z-index:80;font-family:var(--mono);color:var(--g);font-size:14px;text-shadow:0 0 6px var(--g);animation:fly .9s ease-out forwards}
.ripple.cy{color:var(--c);text-shadow:0 0 6px var(--c)}
@keyframes fly{to{transform:translate(var(--dx),var(--dy));opacity:0}}
footer{position:relative;z-index:10;font-family:var(--mono);font-size:11px;color:#2c6b43;letter-spacing:.15em;text-align:center;padding-bottom:24px}
@media (prefers-reduced-motion:reduce){
  .flicker,.glitch::before,.glitch::after{animation:none;display:none}
  .screen.active{animation:none}
}
</style>
</head>
<body>
<canvas id="rain" aria-hidden="true"></canvas>
<div class="flicker"></div><div class="vignette"></div><div class="crt"></div>
<div class="flash" id="flash"></div>

<main>
  <header class="hud">
    <span>NODE://<b>AI-INVEST-QUERY</b> <span class="blink">▮</span></span>
    <span class="hud-right"><span id="clock">--:--:--</span><button class="btn ghost" id="adminBtn" hidden>管理画面</button></span>
  </header>

  <section class="panel">
    <!-- 0 boot -->
    <div class="screen active" id="s-boot">
      <div id="boot"></div>
      <div class="row end" style="margin-top:18px"><button class="btn" id="bootGo" hidden>接続する ▶</button></div>
    </div>

    <!-- 1 profile -->
    <div class="screen" id="s-profile">
      <span class="tag">// STEP 01 — IDENTIFY</span>
      <h1><span class="glitch" data-text="回答者情報">回答者情報</span></h1>
      <p class="mute">4項目すべて入力してください。回答日時と回答IDは自動で記録されます。</p>
      <form id="pform" novalidate>
        <div class="grid2">
          <div><label class="f" for="f-company">COMPANY 所属会社名<span class="req">必須</span></label><input type="text" id="f-company" autocomplete="organization"><div class="errmsg"></div></div>
          <div><label class="f" for="f-name">NAME 氏名<span class="req">必須</span></label><input type="text" id="f-name" autocomplete="name"><div class="errmsg"></div></div>
          <div><label class="f" for="f-title">ROLE 役職<span class="req">必須</span></label><input type="text" id="f-title" list="dl-title" autocomplete="organization-title"><div class="errmsg"></div></div>
          <div><label class="f" for="f-industry">SECTOR 業種<span class="req">必須</span></label><input type="text" id="f-industry" list="dl-ind"><div class="errmsg"></div></div>
        </div>
        <datalist id="dl-title"><option>代表取締役</option><option>取締役</option><option>部長</option><option>課長</option><option>係長・主任</option><option>担当者</option></datalist>
        <datalist id="dl-ind"><option>製造業</option><option>建設業</option><option>卸売業</option><option>小売業</option><option>運輸業</option><option>サービス業</option><option>飲食業</option><option>医療・福祉</option><option>情報通信業</option><option>不動産業</option></datalist>
        <div class="row between">
          <span class="mute small" style="font-family:var(--mono)">ID: <span id="rid">--------</span></span>
          <button class="btn" type="submit">質問を開始 ▶</button>
        </div>
      </form>
    </div>

    <!-- 2 question -->
    <div class="screen" id="s-q">
      <div class="tree" id="tree"></div>
      <span class="tag" id="qtag">// ROOT Q1</span>
      <div class="qtext" id="qtext" aria-live="polite"></div>
      <div class="qhint" id="qhint"></div>
      <div class="yn">
        <button class="btn" id="bYes">はい<small>YES // 把握している</small></button>
        <button class="btn cy" id="bNo">いいえ<small>NO // 補足を展開</small></button>
      </div>
      <div class="row between" style="margin-top:18px">
        <button class="btn ghost" id="qBack">◀ 戻る</button>
        <span class="mute small" style="font-family:var(--mono)">「いいえ」は低評価ではありません。整理すべき項目として記録します。</span>
      </div>
    </div>

    <!-- 2b supplement -->
    <div class="screen" id="s-sup">
      <div class="tree" id="tree2"></div>
      <span class="tag" style="color:var(--c)" id="stag">// BRANCH S1 — 補足確認</span>
      <h2 style="color:var(--c);text-shadow:0 0 8px rgba(51,225,255,.7)" id="stitle"></h2>
      <p id="sdesc"></p>
      <div class="note" id="snote"></div>
      <div class="chips" id="schips"></div>
      <label class="f" for="smemo" style="color:var(--c)">MEMO 補足メモ（任意）</label>
      <textarea id="smemo" placeholder="例：受注入力は事務の2名が担当。手順書はない。"></textarea>
      <div class="row between" style="margin-top:18px">
        <button class="btn ghost" id="sBack">◀ 質問に戻る</button>
        <button class="btn cy" id="sNext">記録して次へ ▶</button>
      </div>
    </div>

    <!-- 3 confirm -->
    <div class="screen" id="s-confirm">
      <span class="tag">// STEP 03 — VERIFY</span>
      <h1><span class="glitch" data-text="確認・送信">確認・送信</span></h1>
      <p class="mute">内容を確認してください。各項目の「修正」から戻って変更できます。</p>
      <dl class="kv" id="cprof"></dl>
      <div class="row end" style="margin:-8px 0 16px"><button class="btn ghost" id="editProf">回答者情報を修正</button></div>
      <div id="cans"></div>
      <div class="row end" style="margin-top:20px"><button class="btn" id="send">送信する ▶▶</button></div>
    </div>

    <!-- 4 result -->
    <div class="screen" id="s-result">
      <span class="tag">// STEP 04 — OUTPUT</span>
      <h1><span class="glitch" data-text="整理結果">整理結果</span></h1>
      <div class="status" id="saveStatus">...</div>
      <p class="mute">この結果は点数や順位ではありません。投資判断の前に、何が把握できていて、何を集めればよいかを示しています。</p>
      <div id="rbody"></div>
      <div class="row between" style="margin-top:10px">
        <span class="mute small" style="font-family:var(--mono)" id="rmeta"></span>
        <button class="btn ghost" id="restart">最初から回答する</button>
      </div>
    </div>

    <!-- admin -->
    <div class="screen" id="s-admin">
      <span class="tag">// OPERATOR CONSOLE</span>
      <h1><span class="glitch" data-text="管理画面">管理画面</span></h1>
      <div class="row" style="margin:-4px 0 12px"><button class="btn ghost" id="adClose">◀ 回答画面へ戻る</button></div>
      <div class="status" id="adStatus">> 管理キーを入力してください</div>
      <form id="keyForm" class="row" style="margin-bottom:14px" autocomplete="off">
        <input type="password" id="adKey" placeholder="管理キー" style="max-width:260px">
        <button class="btn ghost" type="submit">認証</button>
      </form>
      <div id="adBody" hidden>
      <div class="filters">
        <input type="text" id="flt-company" placeholder="会社名">
        <input type="text" id="flt-name" placeholder="氏名">
        <select id="flt-title"><option value="">役職：すべて</option></select>
        <select id="flt-ind"><option value="">業種：すべて</option></select>
        <input type="date" id="flt-from" aria-label="回答日 から">
        <input type="date" id="flt-to" aria-label="回答日 まで">
        <select id="flt-q"><option value="">質問：指定なし</option></select>
        <select id="flt-a"><option value="">回答：すべて</option><option value="yes">はい</option><option value="no">いいえ</option></select>
      </div>
      <div class="row between">
        <span class="mute small" style="font-family:var(--mono)" id="adCount"></span>
        <span class="row"><button class="btn ghost" id="adReload">再読込</button><a class="btn ghost" id="sheetLink" target="_blank" rel="noopener" hidden style="text-decoration:none;display:inline-flex;align-items:center">シートを開く</a><button class="btn ghost" id="csv">CSV出力</button></span>
      </div>
      <div class="stats" id="adStats"></div>
      <span class="tag" style="color:var(--c)">// 未整理項目の集計</span>
      <div class="unres" id="adUnres"></div>
      <div class="tblwrap"><table class="tbl"><thead><tr><th>回答日時</th><th>会社名</th><th>氏名</th><th>役職</th><th>業種</th><th>Q1-Q5</th></tr></thead><tbody id="adRows"></tbody></table></div>
      <textarea id="csvBox" readonly hidden style="margin-top:14px;min-height:140px;font-family:var(--mono);font-size:12px"></textarea>
      </div>
    </div>
  </section>
</main>
<footer>SPEC v1.0 // NO SCORE · NO RANK · NEXT DATA ONLY</footer>

<div id="xmit"><div class="big" id="xmitTxt">TRANSMITTING...</div><div class="bar"><i id="xmitBar"></i></div><div class="hex" id="xmitHex"></div></div>
<div id="modal"><div class="panel" id="modalBody"></div></div>

<script>window.API_URL = 'https://script.google.com/macros/s/AKfycbz9WKrPhloFGbeHRX1ZSKYkhc77gCmq3yPExnhc_NWD7SvD88z2eZQzs-5ZG72ddO9y/exec';
window.ADMIN_MODE = /^#admin$/.test(location.hash) || /[?&]admin=1/.test(location.search);</script>
<script>
(() => {
'use strict';
const SPEC_VERSION = 'v1.0';
const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
const $ = s => document.querySelector(s);
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

/* ===================== 質問・分岐定義 ===================== */
const QUESTIONS = [
 { id:'Q1', area:'業務', short:'業務の実態',
   text:'自社の業務の中で、誰が、何を、どのような手順で行っているかを把握していますか。',
   hint:'例：受注〜出荷、請求、日報など。対象業務を1つ思い浮かべて答えてください。',
   sup:{ id:'S1', title:'補足1：担当者・手順・頻度', desc:'業務の実態のうち、いま分かっているものにチェックしてください。',
     note:'チェックしなかった項目は「未整理」として結果に表示します。',
     items:['担当者','手順','頻度'] } },
 { id:'Q2', area:'負担', short:'時間・人手・費用',
   text:'その業務に、どれくらいの時間や人手、費用がかかっているかを把握していますか。',
   hint:'おおよその数字で構いません（例：月20時間、2人、外注費 月5万円）。',
   sup:{ id:'S2', title:'補足2：時間・件数・人数・費用', desc:'負担のうち、数字で答えられるものにチェックしてください。',
     note:'概算でも把握できていればチェックしてください。',
     items:['作業時間','件数','人数','費用'] } },
 { id:'Q3', area:'権限', short:'決定できる人',
   text:'その業務について、改善や変更を決められる人が誰か把握していますか。',
   hint:'最終的に「やる」と決める人、責任を持つ人、実際に動かす人。',
   sup:{ id:'S3', title:'補足3：決裁者・責任者・実行担当', desc:'誰か分かっている役割にチェックしてください。',
     note:'同じ人が兼ねていても構いません。',
     items:['決裁者','責任者','実行担当'] } },
 { id:'Q4', area:'改善目的', short:'良くしたいこと',
   text:'その業務について、もし改善するとしたら、何を良くしたいと考えますか。売上、利益、作業時間、品質など、思い当たるものはありますか。',
   hint:'「はい」＝良くしたいことが思い当たる。「いいえ」＝まだはっきりしない。',
   sup:{ id:'S4', title:'補足4：売上・利益・時間・品質・ミス・負担', desc:'少しでも「良くなるとうれしい」と思うものにチェックしてください。',
     note:'1つもなければチェックせずに次へ進んで構いません。',
     items:['売上','利益','作業時間','品質','ミス','負担'] } },
 { id:'Q5', area:'実行条件', short:'協力者・妨げる条件',
   text:'業務を変えるとしたら、社内で協力が必要な人や、導入を妨げそうな条件を把握していますか。',
   hint:'人・権限・データ・社内ルール・教育・予算・時間など。',
   sup:{ id:'S5', title:'補足5：協力者・権限・データ・ルール・教育・予算・時間', desc:'見通しが立っているものにチェックしてください。',
     note:'チェックしなかった項目は、導入前に確認する条件として表示します。',
     items:['協力者','権限','データ','ルール','教育','予算','時間'] } },
];
const NEXT_DATA = {
  S1:{担当者:'業務ごとの担当者一覧（誰が・どの作業を）',手順:'現状の作業手順の書き出し（紙・画面・写真でも可）',頻度:'業務の発生頻度（1日／週／月あたりの回数）'},
  S2:{作業時間:'1回あたり・月あたりの作業時間',件数:'月あたりの処理件数',人数:'その業務に関わっている人数',費用:'人件費・外注費・ツール費など現状のコスト'},
  S3:{決裁者:'改善・投資を最終決定する人',責任者:'その業務の責任者',実行担当:'実際に変更を進める担当者'},
  S4:{_:'改善したい指標の候補と、その現状値（例：ミス件数、残業時間、粗利）'},
  S5:{協力者:'協力が必要な人・部署の洗い出し',権限:'システム・データへのアクセス権限の有無',データ:'使えるデータの所在と形式（紙／Excel／基幹システム等）',ルール:'関係する社内ルール・規程・取引先との取り決め',教育:'使う人への教育・研修の必要性',予算:'使える予算の目安',時間:'導入にかけられる期間・工数'}
};
const ORDER_REASON = {
  Q1:'業務の実態（誰が・何を・どの手順で）を書き出す — 全ての前提になります',
  Q2:'時間・人手・費用を数字にする — 改善の効果を比べる基準になります',
  Q3:'決める人・責任者・実行担当を確定する — 進めるかどうかを判断できる状態にします',
  Q4:'何を良くしたいかを1〜2個に絞る — 投資の目的と効果の測り方が決まります',
  Q5:'協力者と妨げる条件を確認する — 実行できるかどうかの見通しを立てます'
};

/* ===================== 状態 ===================== */
const newId = () => {
  const t = Date.now().toString(36).toUpperCase();
  const r = Math.random().toString(36).slice(2,6).toUpperCase();
  return 'R-' + t + '-' + r;
};
let state;
function reset(){
  state = { id:newId(), startedAt:new Date().toISOString(), profile:{company:'',name:'',title:'',industry:''},
            idx:0, answers:{}, path:[], returnToConfirm:false };
}
reset();

/* ===================== Matrix rain ===================== */
const cv = $('#rain'), cx = cv.getContext('2d');
const GLYPHS = 'ｱｲｳｴｵｶｷｸｹｺｻｼｽｾｿﾀﾁﾂﾃﾄﾅﾆﾇﾈﾉﾊﾋﾌﾍﾎﾏﾐﾑﾒﾓﾔﾕﾖﾗﾘﾙﾚﾛﾜﾝ0123456789012345678901ABCDEF:=+*<>業務負担権限目的条件投資判断';
let cols=[], fs=16, W=0, H=0, speed=1, tint='g', tintUntil=0, words=[];
function resize(){
  const dpr = Math.min(devicePixelRatio||1, 2);
  W = innerWidth; H = innerHeight;
  cv.width = W*dpr; cv.height = H*dpr; cx.setTransform(dpr,0,0,dpr,0,0);
  fs = W < 600 ? 14 : 16;
  const n = Math.ceil(W/fs);
  cols = Array.from({length:n}, (_,i)=> cols[i] ?? { y: Math.random()*-H/fs, v: .35+Math.random()*.75 });
  cols.length = n;
  cx.fillStyle='#000'; cx.fillRect(0,0,W,H);
}
addEventListener('resize', resize); resize();
function injectWord(w){ // 縦に単語を流す
  const c = Math.floor(Math.random()*cols.length);
  words.push({c, y:-2, s:w, i:0, v:.6});
}
let last=0;
function frame(t){
  const dt = Math.min(50, t-last); last=t;
  const k = dt/16.7;
  cx.fillStyle = 'rgba(0,0,0,' + (0.08*k).toFixed(3) + ')';
  cx.fillRect(0,0,W,H);
  cx.font = fs+'px "Share Tech Mono", monospace';
  const now = performance.now();
  const cy = now < tintUntil && tint==='c';
  for(let i=0;i<cols.length;i++){
    const col = cols[i];
    const ch = GLYPHS[(Math.random()*GLYPHS.length)|0];
    const x = i*fs, y = col.y*fs;
    cx.fillStyle = cy ? '#d8fbff' : '#d6ffe4';
    cx.fillText(ch, x, y);
    cx.fillStyle = cy ? 'rgba(51,225,255,.85)' : 'rgba(0,255,102,.75)';
    cx.fillText(GLYPHS[(Math.random()*GLYPHS.length)|0], x, y-fs);
    col.y += col.v*speed*k*(reduce?.25:1);
    if (y > H && Math.random() > .975) { col.y = Math.random()*-20; col.v = .35+Math.random()*.75; }
  }
  for (let j=words.length-1;j>=0;j--){
    const w = words[j]; const x = w.c*fs;
    for (let m=0;m<w.s.length;m++){
      const yy = (w.y - m)*fs;
      if (yy<0||yy>H+fs) continue;
      cx.fillStyle = m===0 ? '#fff' : 'rgba(255,220,90,.9)';
      cx.fillText(w.s[w.s.length-1-m], x, yy);
    }
    w.y += w.v*speed*k;
    if ((w.y-w.s.length)*fs > H) words.splice(j,1);
  }
  speed += (1 - speed)*0.03*k;
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
function surge(kind){
  speed = reduce ? 1.5 : 5;
  tint = kind; tintUntil = performance.now() + 900;
  const f = $('#flash'); f.classList.toggle('cy', kind==='c');
  f.classList.remove('on'); void f.offsetWidth; if(!reduce) f.classList.add('on');
}

/* digit burst on click */
function burst(e, kind){
  if (reduce || !e || e.clientX===undefined) return;
  for(let i=0;i<14;i++){
    const s = document.createElement('span');
    s.className = 'ripple' + (kind==='c'?' cy':'');
    s.textContent = Math.random()<.5 ? (Math.random()*2|0) : GLYPHS[(Math.random()*GLYPHS.length)|0];
    const a = Math.random()*Math.PI*2, d = 40+Math.random()*90;
    s.style.left = e.clientX+'px'; s.style.top = e.clientY+'px';
    s.style.setProperty('--dx', Math.cos(a)*d+'px'); s.style.setProperty('--dy', Math.sin(a)*d+'px');
    document.body.appendChild(s); setTimeout(()=>s.remove(), 950);
  }
}

/* text scramble */
const SCR = 'ｱｲｳｴｵｶｷｸｹｺ01#$%&*<>[]=+ｻｼｽｾｿ';
function scramble(el, text, dur=900){
  if (reduce){ el.textContent = text; return Promise.resolve(); }
  return new Promise(res=>{
    const start = performance.now(); const len = text.length;
    (function step(now){
      const p = Math.min(1,(now-start)/dur);
      const reveal = Math.floor(p*len);
      let out = text.slice(0,reveal);
      for(let i=reveal;i<Math.min(len, reveal+12);i++) out += text[i]===' '||text[i]==='　' ? text[i] : SCR[(Math.random()*SCR.length)|0];
      el.textContent = out;
      if (p<1) requestAnimationFrame(step); else { el.textContent = text; res(); }
    })(start);
  });
}

/* clock */
setInterval(()=>{ $('#clock').textContent = new Date().toLocaleTimeString('ja-JP',{hour12:false}); }, 1000);

/* ===================== 画面遷移 ===================== */
let current = 's-boot';
function show(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  const el = document.getElementById(id); el.classList.add('active'); current = id;
  window.scrollTo({top:0, behavior: reduce?'auto':'smooth'});
}

/* ===================== Boot ===================== */
const BOOT = [
  ['dim','> establishing secure channel ........ OK'],
  ['dim','> loading logic tree [Q1][Q2][Q3][Q4][Q5] .. OK'],
  ['dim','> scoring module ..................... DISABLED'],
  ['dim','> ranking module ..................... DISABLED'],
  ['','> AI 投資判断 質問票 プロトコル 起動'],
  ['',''],
  ['','あなたの会社の「見えている部分」と「まだ見えていない部分」を、'],
  ['','5つの問いで可視化します。'],
  ['',''],
  ['','回答は「はい」「いいえ」の二択。所要 約3分。'],
];
async function runBoot(){
  const el = $('#boot'); el.textContent='';
  const cur = document.createElement('span'); cur.className='cursor';
  for (const [cls, line] of BOOT){
    const span = document.createElement('span'); if (cls) span.className = cls;
    el.appendChild(span); el.appendChild(cur);
    if (reduce){ span.textContent = line + '\n'; continue; }
    for (const ch of line){ span.textContent += ch; await sleep(cls ? 8 : 34); }
    span.textContent += '\n'; await sleep(cls?60:180);
  }
  injectWord('投資判断の前に');
  $('#bootGo').hidden = false; $('#bootGo').focus();
}
const sleep = ms => new Promise(r=>setTimeout(r,ms));
$('#bootGo').addEventListener('click', e=>{ burst(e,'g'); surge('g'); goProfile(); });

/* ===================== Profile ===================== */
const PF = { company:'#f-company', name:'#f-name', title:'#f-title', industry:'#f-industry' };
function goProfile(){
  $('#rid').textContent = state.id;
  for (const k in PF) $(PF[k]).value = state.profile[k];
  show('s-profile');
  setTimeout(()=>$('#f-company').focus(), 300);
}
$('#pform').addEventListener('submit', e=>{
  e.preventDefault();
  let ok = true;
  for (const k in PF){
    const inp = $(PF[k]); const v = inp.value.trim();
    const em = inp.parentElement.querySelector('.errmsg');
    if (!v){ ok=false; inp.classList.add('err'); em.textContent='> REQUIRED: 入力してください'; }
    else { inp.classList.remove('err'); em.textContent=''; state.profile[k]=v; }
  }
  if (!ok){ surge('c'); return; }
  surge('g'); injectWord(state.profile.company.slice(0,10));
  if (state.returnToConfirm){ state.returnToConfirm=false; goConfirm(); return; }
  state.idx = 0; goQuestion();
});

/* ===================== Tree HUD ===================== */
function renderTree(target){
  const el = $(target); el.innerHTML='';
  QUESTIONS.forEach((q,i)=>{
    const a = state.answers[q.id];
    const d = document.createElement('div');
    d.className = 'node' + (a ? (a.ans==='yes'?' yes':' no') : '') + (i===state.idx?' cur':'');
    d.innerHTML = '<b>'+q.id+'</b><span>'+esc(q.area)+'</span><span class="st">'+(a?(a.ans==='yes'?'■はい':'◆いいえ'):'—')+'</span>';
    el.appendChild(d);
  });
}

/* ===================== Question ===================== */
let qLock=false;
async function goQuestion(){
  const q = QUESTIONS[state.idx];
  show('s-q'); renderTree('#tree');
  $('#qtag').textContent = '// ROOT ' + q.id + ' — ' + q.short + '　[' + (state.idx+1) + '/5]';
  $('#qhint').textContent = q.hint;
  qLock = true; $('#bYes').disabled = $('#bNo').disabled = true;
  await scramble($('#qtext'), q.text, 1100);
  qLock = false; $('#bYes').disabled = $('#bNo').disabled = false;
}
function record(q, ans){
  const prev = state.answers[q.id];
  state.answers[q.id] = { qid:q.id, ans, at:new Date().toISOString(),
    sup: ans==='no' ? (prev && prev.sup ? prev.sup : { id:q.sup.id, checked:[], memo:'' }) : null };
  state.path.push(q.id + ':' + (ans==='yes'?'YES':'NO') + (ans==='no' ? '>' + q.sup.id : ''));
}
$('#bYes').addEventListener('click', e=>{
  if (qLock) return; burst(e,'g'); surge('g');
  const q = QUESTIONS[state.idx]; record(q,'yes'); advance();
});
$('#bNo').addEventListener('click', e=>{
  if (qLock) return; burst(e,'c'); surge('c');
  const q = QUESTIONS[state.idx]; record(q,'no'); injectWord(q.sup.id+' '+q.area); goSup();
});
$('#qBack').addEventListener('click', ()=>{
  if (state.returnToConfirm){ state.returnToConfirm=false; goConfirm(); return; }
  if (state.idx===0) goProfile(); else { state.idx--; goQuestion(); }
});
function advance(){
  if (state.returnToConfirm){ state.returnToConfirm=false; goConfirm(); return; }
  if (state.idx < QUESTIONS.length-1){ state.idx++; goQuestion(); }
  else goConfirm();
}

/* ===================== Supplement ===================== */
function goSup(){
  const q = QUESTIONS[state.idx]; const a = state.answers[q.id];
  show('s-sup'); renderTree('#tree2');
  $('#stag').textContent = '// BRANCH ' + q.sup.id + ' ← ' + q.id + ' いいえ';
  $('#stitle').textContent = '';
  scramble($('#stitle'), q.sup.title, 700);
  $('#sdesc').textContent = q.sup.desc;
  $('#snote').textContent = q.sup.note;
  const box = $('#schips'); box.innerHTML='';
  q.sup.items.forEach(it=>{
    const l = document.createElement('label'); l.className='chip';
    const c = document.createElement('input'); c.type='checkbox'; c.value=it; c.checked = a.sup.checked.includes(it);
    const s = document.createElement('span'); s.textContent = it;
    l.append(c,s); box.appendChild(l);
  });
  $('#smemo').value = a.sup.memo || '';
}
$('#sNext').addEventListener('click', e=>{
  const q = QUESTIONS[state.idx]; const a = state.answers[q.id];
  a.sup.checked = [...document.querySelectorAll('#schips input:checked')].map(x=>x.value);
  a.sup.memo = $('#smemo').value.trim().slice(0,1000);
  burst(e,'c'); surge('g'); advance();
});
$('#sBack').addEventListener('click', ()=>goQuestion());

/* ===================== Confirm ===================== */
function goConfirm(){
  show('s-confirm');
  const p = state.profile, dl = $('#cprof'); dl.innerHTML='';
  [['所属会社名',p.company],['氏名',p.name],['役職',p.title],['業種',p.industry],['回答ID',state.id]].forEach(([k,v])=>{
    const dt=document.createElement('dt'); dt.textContent=k; const dd=document.createElement('dd'); dd.textContent=v; dl.append(dt,dd);
  });
  const box = $('#cans'); box.innerHTML='';
  QUESTIONS.forEach((q,i)=>{
    const a = state.answers[q.id];
    const d = document.createElement('div'); d.className='ans';
    const h = document.createElement('div'); h.className='h';
    const t = document.createElement('span'); t.className='tag'; t.style.margin='0'; t.textContent = q.id+' // '+q.area;
    const right = document.createElement('span'); right.className='row';
    const pill = document.createElement('span'); pill.className='pill '+(a?a.ans:''); pill.textContent = a ? (a.ans==='yes'?'はい':'いいえ') : '未回答';
    const ed = document.createElement('button'); ed.className='btn ghost'; ed.textContent='修正';
    ed.addEventListener('click', ()=>{ state.idx=i; state.returnToConfirm=true; goQuestion(); });
    right.append(pill, ed); h.append(t,right);
    const qq = document.createElement('div'); qq.className='q'; qq.textContent=q.text;
    d.append(h,qq);
    if (a && a.ans==='no'){
      const s = document.createElement('div'); s.className='sub';
      s.textContent = '▸ ' + q.sup.title.replace(/^補足\d：/,'補足：') + ' — 把握済み: ' + (a.sup.checked.join('・')||'なし') + (a.sup.memo ? ' ／ メモ: ' + a.sup.memo : '');
      const e2 = document.createElement('button'); e2.className='btn ghost'; e2.textContent='補足を修正'; e2.style.marginTop='8px';
      e2.addEventListener('click', ()=>{ state.idx=i; state.returnToConfirm=true; goSup(); });
      d.append(s, e2);
    }
    box.appendChild(d);
  });
  const done = QUESTIONS.every(q=>state.answers[q.id]);
  $('#send').disabled = !done;
}
$('#editProf').addEventListener('click', ()=>{ state.returnToConfirm=true; goProfile(); });

/* ===================== 結果生成 ===================== */
function analyze(rec){
  const known=[], unres=[], sups=[], next=[], order=[];
  QUESTIONS.forEach(q=>{
    const a = rec.answers[q.id]; if (!a) return;
    if (a.ans==='yes'){ known.push(q.area+'：'+q.short+'を把握している'); return; }
    const chk = a.sup.checked, miss = q.sup.items.filter(x=>!chk.includes(x));
    if (q.id==='Q4'){
      if (chk.length){ known.push('改善目的の候補：'+chk.join('・')+'（まだ絞り込み前）'); unres.push('改善目的：何を一番良くしたいかが未確定'); }
      else unres.push('改善目的：良くしたいことがまだ思い当たらない');
      next.push(NEXT_DATA.S4._ + (chk.length ? '（候補：'+chk.join('・')+'）':''));
    } else {
      if (chk.length) known.push(q.area+'のうち：'+chk.join('・'));
      if (miss.length){ unres.push(q.area+'：'+miss.join('・')); miss.forEach(m=>next.push(NEXT_DATA[q.sup.id][m])); }
      else unres.push(q.area+'：個別には分かるが、全体として整理できていない');
    }
    sups.push(q.sup.title + (chk.length?' → 把握済み：'+chk.join('・'):' → 把握済み：なし') + (a.sup.memo?'（メモ：'+a.sup.memo+'）':''));
    order.push(q.id);
  });
  return {known, unres, sups, next, order};
}
function renderResult(rec){
  const r = analyze(rec);
  const body = $('#rbody'); body.innerHTML='';
  const mk = (cls, title, items, ordered, empty) => {
    const s = document.createElement('div'); s.className='sec decrypt '+cls;
    const h = document.createElement('h3'); h.textContent = title; s.appendChild(h);
    if (!items.length){ const p=document.createElement('p'); p.className='mute'; p.textContent=empty; s.appendChild(p); }
    else { const l=document.createElement(ordered?'ol':'ul'); items.forEach(t=>{const li=document.createElement('li'); li.textContent=t; l.appendChild(li);}); s.appendChild(l); }
    body.appendChild(s); return s;
  };
  const orderItems = r.order.map(id=>ORDER_REASON[id]);
  if (orderItems.length) orderItems.push('上記がそろったら、改善案と投資額・効果を比べて判断に進む');
  const secs = [
    mk('', '■ 把握できている項目', r.known, false, '現時点で把握できていると回答した項目はありません。'),
    mk('cy', '◆ 未整理の項目', r.unres, false, '未整理の項目はありません。5つの観点すべてを把握できています。'),
    mk('cy', '▸ 回答中に確認した補足項目', r.sups, false, '補足確認はありませんでした。'),
    mk('am', '▶ 次に集めるべきデータ', r.next, false, '追加で集めるデータはありません。把握している内容を数字と担当者付きで1枚にまとめておくと、判断がスムーズです。'),
    mk('am', '⇒ 投資判断に進む前に確認する順番', orderItems, true, '5つの観点が把握できています。改善案ごとに投資額と効果を比べる段階に進めます。'),
  ];
  secs.forEach((s,i)=> setTimeout(()=>{ s.classList.add('on'); if(!reduce) surge(i%2?'c':'g'); }, reduce?0:350+i*420));
  $('#rmeta').textContent = 'ID ' + rec.id + ' / ' + fmt(rec.submittedAt) + ' / SPEC ' + rec.specVersion;
}
const fmt = iso => { try { return new Date(iso).toLocaleString('ja-JP',{hour12:false}); } catch { return iso; } };

/* ===================== 保存（GAS） ===================== */
const HAS_GAS = !!window.API_URL;
// GAS(doPost)へ送る。text/plainにしてプリフライトを回避
async function gas(fn, ...args){
  if (!HAS_GAS) throw new Error('送信先が未設定です');
  const ctl = new AbortController(); const t = setTimeout(()=>ctl.abort(), 25000);
  try {
    const r = await fetch(window.API_URL, {method:'POST', headers:{'Content-Type':'text/plain;charset=utf-8'},
      body: JSON.stringify({fn, args}), redirect:'follow', signal: ctl.signal});
    const j = await r.json();
    if (!j.ok) throw new Error(j.error || 'エラー');
    return j.result;
  } finally { clearTimeout(t); }
}
if (window.ADMIN_MODE) $('#adminBtn').hidden = false;

function buildRecord(){
  const answers = {};
  QUESTIONS.forEach(q=>{ const a = state.answers[q.id]; answers[q.id] = { qid:q.id, ans:a.ans, at:a.at,
    supShown: a.ans==='no', supId: a.ans==='no'?q.sup.id:null,
    checked: a.sup?a.sup.checked.slice():[], memo: a.sup?a.sup.memo:'' }; });
  const rec = { id:state.id, specVersion:SPEC_VERSION, status:'submitted',
    startedAt:state.startedAt, submittedAt:new Date().toISOString(),
    profile:{...state.profile}, answers, path:state.path.slice() };
  const r = analyze({answers:Object.fromEntries(QUESTIONS.map(q=>[q.id,{ans:answers[q.id].ans,sup:{checked:answers[q.id].checked,memo:answers[q.id].memo}}]))});
  rec.unresolved = r.unres;
  rec.unresolvedItems = [];
  QUESTIONS.forEach(q=>{ const a=answers[q.id]; if(a.ans==='no') q.sup.items.filter(x=>!a.checked.includes(x)).forEach(x=>rec.unresolvedItems.push(q.area+'/'+x)); });
  return rec;
}
function toAnalyzeShape(rec){
  return {answers:Object.fromEntries(QUESTIONS.map(q=>{const a=rec.answers[q.id]||{}; return [q.id,{ans:a.ans,sup:{checked:a.checked||[],memo:a.memo||''}}];}))};
}

async function saveRecord(rec){
  if (!HAS_GAS) return {ok:false, why:'local'};
  for (let i=0;i<3;i++){
    try { await gas('saveResponse', rec); return {ok:true}; }
    catch(e){ if (i===2) return {ok:false, why:'error', msg:String(e && e.message || e)}; await sleep(800*(i+1)); }
  }
}

$('#send').addEventListener('click', async e=>{
  burst(e,'g');
  const rec = buildRecord();
  const ov = $('#xmit'); ov.classList.add('on'); speed = 7;
  const hex = $('#xmitHex'), bar = $('#xmitBar');
  let p=0; const iv = setInterval(()=>{ p=Math.min(92,p+3+Math.random()*7); bar.style.width=p+'%';
    hex.textContent = Array.from({length:120},()=> '0123456789ABCDEF'[(Math.random()*16)|0]).join('').replace(/(.{2})/g,'$1 '); speed = 6; }, 70);
  const [res] = await Promise.all([saveRecord(rec), sleep(reduce?200:1600)]);
  clearInterval(iv); bar.style.width='100%'; $('#xmitTxt').textContent = res.ok ? 'TRANSMISSION COMPLETE' : 'LOCAL OUTPUT MODE';
  await sleep(reduce?100:500); ov.classList.remove('on'); $('#xmitTxt').textContent='TRANSMITTING...'; bar.style.width='0';
  surge('g');
  const st = $('#saveStatus');
  if (res.ok){ st.className='status ok'; st.textContent='> 送信完了：回答を記録しました（ID '+rec.id+'）'; }
  else { st.className='status warn';
    st.textContent = res.why==='local' ? '> プレビュー表示のため保存していません。結果の表示のみ行います。'
      : '> 送信できませんでした（'+(res.msg||'通信エラー')+'）。電波の良い場所で「再送信」を押してください。';
    if (res.why!=='local'){ const rb=document.createElement('button'); rb.className='btn ghost'; rb.style.marginLeft='10px'; rb.textContent='再送信';
      rb.onclick=async()=>{ rb.disabled=true; rb.textContent='送信中...'; const r2=await saveRecord(rec);
        if(r2.ok){ st.className='status ok'; st.textContent='> 送信完了：回答を記録しました（ID '+rec.id+'）'; } else { rb.disabled=false; rb.textContent='再送信'; } };
      st.appendChild(rb); } }
  show('s-result'); renderResult(toAnalyzeShape(rec)); $('#rmeta').textContent = 'ID ' + rec.id + ' / ' + fmt(rec.submittedAt) + ' / SPEC ' + rec.specVersion;
});
$('#restart').addEventListener('click', e=>{ burst(e,'g'); reset(); goProfile(); });

/* ===================== 管理画面 ===================== */
let adminRows=[], adminKey='';
const AF = ['#flt-company','#flt-name','#flt-title','#flt-ind','#flt-from','#flt-to','#flt-q','#flt-a'];
QUESTIONS.forEach(q=>{ const o=document.createElement('option'); o.value=q.id; o.textContent=q.id+' '+q.area; $('#flt-q').appendChild(o); });
let lastScreen='s-boot';
function closeAdmin(){
  $('#modal').classList.remove('on');
  const back = (lastScreen && lastScreen!=='s-admin') ? lastScreen : 's-boot';
  show(back);
  if (back==='s-q') renderTree('#tree');
  if (back==='s-sup') renderTree('#tree2');
  if (back==='s-boot' && $('#bootGo').hidden) runBoot();
  $('#adminBtn').textContent='管理画面';
}
$('#adminBtn').addEventListener('click', ()=>{
  if (current==='s-admin'){ closeAdmin(); return; }
  lastScreen = current;
  $('#adminBtn').textContent='回答画面へ';
  show('s-admin');
  if (!adminKey) setTimeout(()=>$('#adKey').focus(), 300);
});
async function loadAdmin(){
  const st=$('#adStatus'); st.className='status'; st.textContent='> LOADING... 回答データを取得中';
  try {
    const res = await gas('getResponses', adminKey);
    adminRows = res.rows || [];
    if (res.sheetUrl && /^https:\/\//.test(res.sheetUrl)){ $('#sheetLink').href = res.sheetUrl; $('#sheetLink').hidden = false; }
    st.className='status ok'; st.textContent='> ACCESS GRANTED // '+new Date().toLocaleTimeString('ja-JP',{hour12:false})+' 時点のデータ';
    $('#keyForm').hidden = true; $('#adBody').hidden = false;
    refreshFilterOptions(); renderAdmin(); surge('g');
  } catch(e){
    st.className='status warn'; st.textContent='> '+(String(e && e.message || e).replace(/^Error:\s*/,'')); surge('c');
    if (/管理キー/.test(String(e))){ adminKey=''; $('#keyForm').hidden=false; $('#adBody').hidden=true; }
  }
}
$('#keyForm').addEventListener('submit', e=>{ e.preventDefault(); adminKey = $('#adKey').value.trim(); if (adminKey) loadAdmin(); });
$('#adReload').addEventListener('click', loadAdmin);
$('#adClose').addEventListener('click', closeAdmin);
AF.forEach(s=>$(s).addEventListener('input', renderAdmin));

function refreshFilterOptions(){
  const fill = (sel, vals, label) => { const el=$(sel), cur=el.value; el.innerHTML=''; const o0=document.createElement('option'); o0.value=''; o0.textContent=label; el.appendChild(o0);
    [...new Set(vals.filter(Boolean))].sort().forEach(v=>{const o=document.createElement('option'); o.value=v; o.textContent=v; el.appendChild(o);}); el.value=cur; };
  fill('#flt-title', adminRows.map(r=>r.profile&&r.profile.title), '役職：すべて');
  fill('#flt-ind', adminRows.map(r=>r.profile&&r.profile.industry), '業種：すべて');
}
function filtered(){
  const v = s => $(s).value.trim();
  const co=v('#flt-company').toLowerCase(), nm=v('#flt-name').toLowerCase(), ti=v('#flt-title'), ind=v('#flt-ind'),
        from=v('#flt-from'), to=v('#flt-to'), q=v('#flt-q'), a=v('#flt-a');
  return adminRows.filter(r=>{
    const p = r.profile||{};
    if (co && !String(p.company||'').toLowerCase().includes(co)) return false;
    if (nm && !String(p.name||'').toLowerCase().includes(nm)) return false;
    if (ti && p.title!==ti) return false;
    if (ind && p.industry!==ind) return false;
    const day = (r.submittedAt? new Date(r.submittedAt):null);
    const dstr = day ? day.toLocaleDateString('sv-SE') : '';
    if (from && dstr < from) return false;
    if (to && dstr > to) return false;
    if (q){ const ans = r.answers && r.answers[q]; if (!ans) return false; if (a && ans.ans!==a) return false; }
    else if (a){ if (!QUESTIONS.some(qq=>r.answers&&r.answers[qq.id]&&r.answers[qq.id].ans===a)) return false; }
    return true;
  }).sort((x,y)=>String(y.submittedAt||'').localeCompare(String(x.submittedAt||'')));
}
function renderAdmin(){
  const rows = filtered();
  $('#adCount').textContent = '表示 ' + rows.length + ' 件 / 全 ' + adminRows.length + ' 件';
  // 傾向
  const st = $('#adStats'); st.innerHTML='';
  QUESTIONS.forEach(q=>{
    let y=0,n=0; rows.forEach(r=>{ const a=r.answers&&r.answers[q.id]; if(a){ a.ans==='yes'?y++:n++; } });
    const t=y+n||1;
    const d=document.createElement('div'); d.className='stat';
    d.innerHTML = '<b>'+q.id+' '+esc(q.area)+'</b><div class="barrow"><div class="y" style="width:'+(y/t*100)+'%"></div><div class="n" style="width:'+(n/t*100)+'%"></div></div>'
      + '<span style="color:var(--g)">はい '+y+'</span>　<span style="color:var(--c)">いいえ '+n+'</span>';
    st.appendChild(d);
  });
  // 未整理集計
  const cnt = {}; rows.forEach(r=> (r.unresolvedItems||[]).forEach(k=>cnt[k]=(cnt[k]||0)+1));
  const ub = $('#adUnres'); ub.innerHTML='';
  const ents = Object.entries(cnt).sort((a,b)=>b[1]-a[1]);
  if (!ents.length){ const s=document.createElement('span'); s.textContent='なし'; ub.appendChild(s); }
  ents.forEach(([k,c])=>{ const s=document.createElement('span'); s.textContent=k; const em=document.createElement('em'); em.textContent=c+'件'; s.appendChild(em); ub.appendChild(s); });
  // 一覧
  const tb = $('#adRows'); tb.innerHTML='';
  if (!rows.length){ const tr=document.createElement('tr'); const td=document.createElement('td'); td.colSpan=6; td.className='mute'; td.textContent = adminRows.length? '条件に合う回答はありません。':'まだ回答はありません。'; tr.appendChild(td); tb.appendChild(tr); }
  rows.forEach(r=>{
    const p=r.profile||{}; const tr=document.createElement('tr'); tr.className='r';
    [fmt(r.submittedAt), p.company, p.name, p.title, p.industry].forEach(v=>{ const td=document.createElement('td'); td.textContent=v||''; tr.appendChild(td); });
    const td=document.createElement('td'); td.className='yn5';
    QUESTIONS.forEach(q=>{ const a=r.answers&&r.answers[q.id]; const s=document.createElement('span'); s.className=a?(a.ans==='yes'?'y':'n'):''; s.textContent=a?(a.ans==='yes'?'■':'◆'):'·'; td.appendChild(s); });
    tr.appendChild(td);
    tr.addEventListener('click', ()=>openDetail(r));
    tb.appendChild(tr);
  });
}
function openDetail(r){
  const m=$('#modal'), b=$('#modalBody'); b.innerHTML='';
  const p=r.profile||{};
  const h=document.createElement('h2'); h.textContent=(p.company||'')+'　'+(p.name||''); b.appendChild(h);
  const dl=document.createElement('dl'); dl.className='kv';
  [['回答ID',r.id],['役職',p.title],['業種',p.industry],['開始',fmt(r.startedAt)],['送信',fmt(r.submittedAt)],['状態',r.status],['仕様',r.specVersion]].forEach(([k,v])=>{const dt=document.createElement('dt');dt.textContent=k;const dd=document.createElement('dd');dd.textContent=v||'';dl.append(dt,dd);});
  b.appendChild(dl);
  const t1=document.createElement('span'); t1.className='tag'; t1.textContent='// 回答経路'; b.appendChild(t1);
  const pa=document.createElement('div'); pa.className='path';
  (r.path||[]).forEach(x=>{ const s=document.createElement('span'); s.textContent=x; if(/NO/.test(x)) s.className='n'; pa.appendChild(s); });
  b.appendChild(pa);
  const t2=document.createElement('span'); t2.className='tag'; t2.style.marginTop='14px'; t2.textContent='// 回答内容'; b.appendChild(t2);
  QUESTIONS.forEach(q=>{ const a=r.answers&&r.answers[q.id]; if(!a) return;
    const d=document.createElement('div'); d.className='ans';
    const hh=document.createElement('div'); hh.className='h'; const tg=document.createElement('span'); tg.className='tag'; tg.style.margin='0'; tg.textContent=q.id+' // '+q.area;
    const pl=document.createElement('span'); pl.className='pill '+a.ans; pl.textContent=a.ans==='yes'?'はい':'いいえ'; hh.append(tg,pl);
    const qq=document.createElement('div'); qq.className='q'; qq.textContent=q.text; d.append(hh,qq);
    if (a.ans==='no'){ const s=document.createElement('div'); s.className='sub'; s.textContent='▸ '+(a.supId||'')+' 把握済み：'+((a.checked||[]).join('・')||'なし')+(a.memo?' ／ メモ：'+a.memo:''); d.appendChild(s); }
    b.appendChild(d);
  });
  const res=document.createElement('div'); b.appendChild(res);
  const an = analyze(toAnalyzeShape(r));
  const sec=document.createElement('div'); sec.className='sec cy decrypt on'; const h3=document.createElement('h3'); h3.textContent='◆ 未整理の項目'; sec.appendChild(h3);
  const ul=document.createElement('ul'); (an.unres.length?an.unres:['なし']).forEach(x=>{const li=document.createElement('li'); li.textContent=x; ul.appendChild(li);}); sec.appendChild(ul); b.appendChild(sec);
  const row=document.createElement('div'); row.className='row end'; const cl=document.createElement('button'); cl.className='btn ghost'; cl.textContent='閉じる'; cl.onclick=()=>m.classList.remove('on'); row.appendChild(cl); b.appendChild(row);
  m.classList.add('on');
}
$('#modal').addEventListener('click', e=>{ if(e.target.id==='modal') e.currentTarget.classList.remove('on'); });
addEventListener('keydown', e=>{ if(e.key==='Escape') $('#modal').classList.remove('on'); });

/* CSV */
function csvCell(v){ v = v==null?'':String(v); if (/^[=+\-@]/.test(v)) v="'"+v; return '"'+v.replace(/"/g,'""')+'"'; }
function buildCSV(rows){
  const head = ['回答ID','回答日時','開始日時','状態','仕様','会社名','氏名','役職','業種'];
  QUESTIONS.forEach(q=>head.push(q.id+'_回答',q.id+'_回答日時',q.id+'_補足ID',q.id+'_補足_把握済み',q.id+'_補足_メモ'));
  head.push('回答経路','未整理項目');
  const lines=[head.map(csvCell).join(',')];
  rows.forEach(r=>{ const p=r.profile||{};
    const row=[r.id,fmt(r.submittedAt),fmt(r.startedAt),r.status,r.specVersion,p.company,p.name,p.title,p.industry];
    QUESTIONS.forEach(q=>{ const a=(r.answers||{})[q.id]||{}; row.push(a.ans==='yes'?'はい':a.ans==='no'?'いいえ':'', fmt(a.at), a.supId||'', (a.checked||[]).join('・'), a.memo||''); });
    row.push((r.path||[]).join(' → '), (r.unresolvedItems||[]).join('・'));
    lines.push(row.map(csvCell).join(','));
  });
  return '﻿'+lines.join('\r\n');
}
$('#csv').addEventListener('click', ()=>{
  const data = buildCSV(filtered());
  const name = 'ai-investment-answers_'+new Date().toLocaleDateString('sv-SE')+'.csv';
  try {
    const url = URL.createObjectURL(new Blob([data], {type:'text/csv;charset=utf-8'}));
    const a = document.createElement('a'); a.href=url; a.download=name; document.body.appendChild(a); a.click(); a.remove();
    setTimeout(()=>URL.revokeObjectURL(url), 5000);
  } catch(e){}
  // ダウンロードが制限される環境向け：コピー用にも表示
  const box=$('#csvBox'); box.value=data.replace(/^\uFEFF/,''); box.hidden=false;
  $('#adStatus').textContent='> CSVを出力しました（保存されない場合は下の欄をコピー）';
});

/* start */
runBoot();
})();
</script>
</body>
</html>
