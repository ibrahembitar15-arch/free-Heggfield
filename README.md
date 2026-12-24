<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#070709">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>KinoField</title>
<style>
:root{--bg:#070709;--el:#111116;--card:#15151b;--ln:rgba(255,255,255,.09);--tx:#f5f5f7;--mu:#9898a6;--ac:#d4ff32;--ink:#090a06;--dg:#ff4d6d;--cy:#38e8ff}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:var(--bg);color:var(--tx);font:14px -apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif;overflow-x:hidden}
button,input,select,textarea{font:inherit;color:inherit;outline:none}
button{cursor:pointer;border:none;background:none}
.top{position:sticky;top:0;z-index:40;height:56px;display:flex;align-items:center;justify-content:space-between;padding:0 12px;background:rgba(10,10,14,.88);backdrop-filter:blur(16px);border-bottom:1px solid var(--ln)}
.brand{display:flex;align-items:center;gap:8px;font-weight:800;font-size:1rem}
.mark{width:28px;height:28px;border-radius:8px;background:var(--ac);color:var(--ink);display:grid;place-items:center;font-weight:900}
.dnav{display:none;gap:4px}.dnav button{padding:7px 12px;border-radius:99px;font-size:.82rem;font-weight:700;color:var(--mu)}.dnav button.on{background:var(--ac);color:var(--ink)}
.acts{display:flex;gap:7px;align-items:center}
.pill{padding:6px 10px;border-radius:99px;background:rgba(255,255,255,.07);border:1px solid var(--ln);font-size:.76rem;font-weight:700}
main{max-width:1200px;margin:0 auto;padding:12px 12px 84px}
.view{display:none}.view.on{display:block}
.hero{padding:18px;border-radius:18px;border:1px solid var(--ln);margin-bottom:12px;background:radial-gradient(circle at 85% 20%,rgba(212,255,50,.22),transparent 45%),linear-gradient(135deg,#13151a,#09090d)}
.hero h1{margin:6px 0;font-size:clamp(1.3rem,4.5vw,1.9rem);line-height:1.12}
.hero p{margin:0 0 12px;color:var(--mu);font-size:.85rem}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;padding:9px 15px;border-radius:99px;font-weight:800;font-size:.82rem;background:var(--ac);color:var(--ink)}
.btn2{display:inline-flex;align-items:center;justify-content:center;gap:6px;padding:9px 14px;border-radius:99px;font-weight:700;font-size:.8rem;background:rgba(255,255,255,.08);border:1px solid var(--ln);color:var(--tx)}
.row{display:flex;gap:7px;overflow-x:auto;padding:2px 0 10px;scrollbar-width:none}.row::-webkit-scrollbar{display:none}
.chip{flex:0 0 auto;padding:6px 13px;border-radius:99px;background:var(--el);border:1px solid var(--ln);color:var(--mu);font-size:.78rem;font-weight:700}.chip.on{background:var(--ac);color:var(--ink);border-color:var(--ac)}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.card{background:var(--card);border:1px solid var(--ln);border-radius:14px;overflow:hidden;cursor:pointer}
.card canvas{width:100%;aspect-ratio:16/11;display:block;background:#000}
.cm{padding:8px 9px;display:flex;flex-direction:column;gap:4px}
.ct{font-size:.8rem;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.cf{display:flex;justify-content:space-between;align-items:center;font-size:.72rem;color:var(--mu)}
.panel{background:var(--el);border:1px solid var(--ln);border-radius:16px;padding:12px;margin-bottom:12px}
.stage{position:relative;border-radius:12px;overflow:hidden;border:1px solid var(--ln);background:#000}
.stage canvas{width:100%;aspect-ratio:16/9;display:block}
#drawCv{position:absolute;inset:0;width:100%;height:100%;touch-action:none;display:none}#drawCv.on{display:block;cursor:crosshair}
.hud{position:absolute;top:8px;left:8px;right:8px;display:flex;justify-content:space-between;pointer-events:none;font:700 .66rem ui-monospace,monospace}
.hud span{background:rgba(0,0,0,.68);padding:3px 7px;border-radius:6px;border:1px solid rgba(255,255,255,.16)}
.ov{position:absolute;inset:0;background:rgba(7,7,9,.88);display:none;flex-direction:column;align-items:center;justify-content:center;gap:10px}.ov.on{display:flex}
.bar{width:76%;height:7px;border-radius:99px;background:rgba(255,255,255,.12);overflow:hidden}.bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--ac),var(--cy))}
.pgrid{display:grid;grid-template-columns:repeat(3,1fr);gap:6px}
.tile{padding:8px 5px;border-radius:10px;background:var(--bg);border:1px solid var(--ln);color:var(--mu);font-size:.71rem;font-weight:700;text-align:center}.tile.on{border-color:var(--ac);background:rgba(212,255,50,.12);color:var(--ac)}
label.lbl{display:flex;justify-content:space-between;font-size:.7rem;font-weight:800;color:var(--mu);text-transform:uppercase;margin:10px 0 5px}
textarea,input[type=text],select{width:100%;background:var(--bg);border:1px solid var(--ln);border-radius:10px;padding:9px 10px;font-size:.84rem}
textarea{min-height:66px;resize:vertical}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:8px}.g3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px}
.bnav{position:fixed;bottom:0;left:0;right:0;z-index:50;height:62px;padding-bottom:env(safe-area-inset-bottom,0);background:rgba(10,10,14,.94);backdrop-filter:blur(18px);border-top:1px solid var(--ln);display:grid;grid-template-columns:repeat(5,1fr)}
.bnav button{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;font-size:.66rem;font-weight:700;color:var(--mu)}.bnav button.on{color:var(--ac)}
.modal{position:fixed;inset:0;z-index:90;background:rgba(0,0,0,.85);display:none;align-items:flex-end;justify-content:center}.modal.on{display:flex}
.sheet{width:100%;max-width:760px;max-height:92vh;overflow-y:auto;background:var(--el);border:1px solid var(--ln);border-radius:20px 20px 0 0;padding:12px}
.toast{position:fixed;bottom:74px;left:50%;transform:translateX(-50%);background:#191b22;border:1px solid var(--ac);padding:8px 14px;border-radius:99px;font-size:.78rem;font-weight:700;opacity:0;pointer-events:none;transition:.2s;z-index:120}.toast.on{opacity:1}
.tl{display:flex;gap:8px;overflow-x:auto;padding-bottom:6px}.clip{flex:0 0 142px;background:var(--bg);border:1px solid var(--ln);border-radius:10px;overflow:hidden}.clip.on{border-color:var(--ac)}.clip canvas{width:100%;aspect-ratio:16/9;display:block}
.st{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:10px}.sb{background:var(--el);border:1px solid var(--ln);border-radius:12px;padding:10px;text-align:center}.sb b{display:block;font-size:1.1rem;color:var(--ac)}
@media(min-width:760px){.dnav{display:flex}.bnav{display:none}main{padding:16px 20px 36px}.grid{grid-template-columns:repeat(3,1fr)}.studio{display:grid;grid-template-columns:1.25fr .95fr;gap:12px;align-items:start}.modal{align-items:center}.sheet{border-radius:20px}}
</style>
</head>
<body>
<header class="top">
  <div class="brand" data-nav="explore" style="cursor:pointer"><span class="mark">▶️</span><span>KinoField</span></div>
  <nav class="dnav">
    <button data-nav="explore" class="on" data-t="exp">Explore</button>
    <button data-nav="create" data-t="cre">Create</button>
    <button data-nav="cinema" data-t="cin">Cinema</button>
    <button data-nav="search" data-t="sea">Search</button>
    <button data-nav="profile" data-t="pro">Profile</button>
  </nav>
  <div class="acts">
    <button class="pill" id="crBtn">● 250</button>
    <button class="pill" id="langBtn">ع</button>
  </div>
</header>

<main>
<section class="view on" id="v-explore">
  <div class="hero">
    <span class="pill" style="color:var(--ac);border-color:var(--ac)">LOCAL AI CINEMA · 100% FREE</span>
    <h1 data-t="h1">Direct cinema with real camera physics.</h1>
    <p data-t="hp">12 camera rigs, VFX, Draw-to-Video & timeline. Runs offline, exports PNG & WebM.</p>
    <div style="display:flex;gap:8px;flex-wrap:wrap">
      <button class="btn" data-nav="create">✦ <span data-t="cre">Create</span></button>
      <button class="btn2" data-nav="cinema">🎬 <span data-t="cin">Cinema</span></button>
      <button class="btn2" id="goDraw">✎ Draw-to-Video</button>
    </div>
  </div>
  <div class="row" id="cats"></div>
  <div class="grid" id="feed"></div>
</section>

<section class="view" id="v-create">
  <div class="studio">
    <div class="panel">
      <div class="stage">
        <canvas id="scv" width="800" height="450"></canvas>
        <canvas id="drawCv" width="800" height="450"></canvas>
        <div class="hud"><span id="hCam">CRASH ZOOM</span><span id="hOpt">35MM · NEON</span></div>
        <div class="ov" id="ov"><b style="color:var(--ac)">Rendering...</b><div class="bar"><i id="ovBar"></i></div><span id="ovPct">0%</span></div>
      </div>
      <div style="display:flex;gap:6px;flex-wrap:wrap;margin-top:9px;justify-content:space-between">
        <div style="display:flex;gap:6px">
          <button class="pill" id="playBtn">⏸</button>
          <button class="pill" id="clrPath">✕ Path</button>
        </div>
        <div style="display:flex;gap:6px">
          <button class="pill" id="pngBtn">⤓ PNG</button>
          <button class="pill" id="webmBtn">⤓ WebM</button>
          <button class="pill" id="tlBtn">+ TL</button>
          <button class="pill" id="pubBtn" style="color:var(--ac)">↑ Publish</button>
        </div>
      </div>
    </div>
    <div class="panel">
      <div class="g3" id="modes">
        <button class="chip on" data-m="video">Video</button>
        <button class="chip" data-m="effects">Effects</button>
        <button class="chip" data-m="draw">Draw</button>
      </div>
      <label class="lbl"><span>Prompt</span><button class="pill" id="enhBtn" style="color:var(--ac);padding:2px 8px">✨ Enhance</button></label>
      <textarea id="prIn" placeholder="Neon rain alley, anamorphic flare, shallow depth of field..."></textarea>
      <div class="g2" style="margin-top:8px">
        <label class="btn2" style="padding:7px">📷 Upload Photo<input id="fileIn" type="file" accept="image/*" hidden></label>
        <button class="btn2" id="clrImg" style="padding:7px">Clear Photo</button>
      </div>
      <div class="g3" style="margin-top:4px">
        <div><label class="lbl">Scene</label><select id="scSel"></select></div>
        <div><label class="lbl">Lens</label><select id="lnSel"><option>35mm Anam</option><option>24mm Wide</option><option>85mm f/1.2</option><option>12mm Fish</option></select></div>
        <div><label class="lbl">Sec</label><select id="duSel"><option>5</option><option>8</option><option>10</option></select></div>
      </div>
      <div id="camBlk"><label class="lbl"><span>Camera Rig</span><span id="intLbl">75%</span></label><div class="pgrid" id="camGrid"></div><input id="intSl" type="range" min="20" max="100" value="75" style="width:100%;margin-top:8px;accent-color:var(--ac)"></div>
      <div id="fxBlk" style="display:none"><label class="lbl">VFX Preset</label><div class="pgrid" id="fxGrid"></div></div>
      <label class="lbl">Color LUT</label><div class="row" id="lutRow"></div>
      <button class="btn" id="genBtn" style="width:100%;padding:12px;margin-top:8px">✦ Generate Shot (-5)</button>
    </div>
  </div>
</section>

<section class="view" id="v-cinema">
  <div class="panel">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
      <b data-t="cin">Cinema Studio</b>
      <div style="display:flex;gap:6px"><button class="btn" id="seqBtn">▶️ Play</button><button class="btn2" id="addClip">+ Shot</button></div>
    </div>
    <div class="stage"><canvas id="ccv" width="800" height="380"></canvas><div class="hud"><span id="sHud">SHOT 1</span><span id="sTm">0.0s</span></div></div>
    <div class="bar" style="width:100%;margin-top:9px"><i id="sBar"></i></div>
  </div>
  <div class="panel"><label class="lbl" style="margin-top:0">Storyboard Timeline</label><div class="tl" id="tlStrip"></div></div>
</section>

<section class="view" id="v-search">
  <input type="text" id="qIn" placeholder="Search shots, cameras, prompts..." style="border-radius:99px;padding:12px 15px;margin-bottom:10px">
  <div class="grid" id="sRes"></div>
</section>

<section class="view" id="v-profile">
  <div class="panel" style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px">
    <div><b style="font-size:1.1rem" id="pName">Alex Director</b><div style="color:var(--mu);font-size:.8rem" id="pHand">@alex.kinofield</div></div>
    <div style="display:flex;gap:6px"><button class="btn2" id="editP">Edit</button><button class="btn" id="addCr">+1000 Free</button></div>
  </div>
  <div class="st"><div class="sb"><b id="stG">0</b><span>Shots</span></div><div class="sb"><b id="stL">0</b><span>Liked</span></div><div class="sb"><b id="stS">0</b><span>Saved</span></div></div>
  <div class="grid" id="pGrid"></div>
</section>
</main>

<nav class="bnav">
  <button data-nav="explore" class="on">⊞<span data-t="exp">Explore</span></button>
  <button data-nav="search">⌕<span data-t="sea">Search</span></button>
  <button data-nav="create" style="color:var(--ac)">✚<span data-t="cre">Create</span></button>
  <button data-nav="cinema">▤<span data-t="cin">Cinema</span></button>
  <button data-nav="profile">◎<span data-t="pro">Profile</span></button>
</nav>

<div class="modal" id="mod">
  <div class="sheet">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
      <b id="mTitle">Shot</b><button class="pill" id="mClose">✕</button>
    </div>
    <div class="stage"><canvas id="mcv" width="800" height="450"></canvas><div class="hud"><span id="mCam"></span><span id="mMod"></span></div></div>
    <div style="display:flex;gap:6px;flex-wrap:wrap;margin:10px 0;justify-content:space-between">
      <div style="display:flex;gap:6px"><button class="btn2" id="mLike">♡ 0</button><button class="btn2" id="mSave">☆ Save</button><button class="btn2" id="mPng">⤓ PNG</button></div>
      <button class="btn" id="mRemix">↻ Remix</button>
    </div>
    <p id="mPr" style="color:var(--mu);font-size:.82rem;margin:0 0 8px"></p>
    <div id="mComs" style="display:flex;flex-direction:column;gap:6px;max-height:140px;overflow-y:auto;margin-bottom:8px"></div>
    <form id="cForm" style="display:flex;gap:6px"><input id="cIn" type="text" placeholder="Comment..." required><button class="btn">Post</button></form>
  </div>
</div>
<div class="toast" id="toast"></div>

<script>
(()=>{
const T={en:{exp:"Explore",cre:"Create",cin:"Cinema",sea:"Search",pro:"Profile",h1:"Direct cinema with real camera physics.",hp:"12 camera rigs, VFX, Draw-to-Video & timeline. Runs offline, exports PNG & WebM."},ar:{exp:"استكشف",cre:"إنشاء",cin:"سينما",sea:"بحث",pro:"حسابي",h1:"أخرج مشاهد سينمائية بفيزياء كاميرا حقيقية.",hp:"12 حركة كاميرا، مؤثرات، رسم للفيديو وتايملاين. يعمل بدون إنترنت."}};
const CAMS=[["crash_zoom","Crash Zoom","⤢"],["dolly_in","Dolly In","➤"],["pull_back","Pull Back","⟸"],["orbit_360","Orbit 360","⟳"],["fpv_dive","FPV Dive","✈️"],["crane_rise","Crane Rise","⇪"],["snorricam","Snorricam","◎"],["bullet_time","Bullet Time","✦"],["whip_pan","Whip Pan","⇄"],["dutch_roll","Dutch Roll","⟠"],["rack_focus","Rack Focus","◉"],["handheld","Handheld","≈"]];
const FXS=[["none","Clean"],["neon_rain","Neon Rain"],["lens_burst","Flare Burst"],["particles","Drift"],["embers","Embers"],["vhs","Retro 16mm"]];
const LUTS=[["neon","Acid Neon","#d4ff32","#1b0f35","contrast(1.18) saturate(1.3)"],["teal","Teal/Amber","#ff9a3c","#0f4c5c","contrast(1.12) saturate(1.15)"],["koda","Kodachrome","#f5a623","#2b1d2e","contrast(1.1) saturate(1.2)"],["noir","B&W Noir","#ffffff","#08080a","grayscale(1) contrast(1.28)"],["nat","Natural","#d8dee9","#1a202c","contrast(1.04)"]];
const SCENES=[["neon","Neon Alley"],["desert","Desert Monolith"],["orbit","Orbital Ring"],["tunnel","Hyper Tunnel"],["ocean","Ocean Dusk"],["volcano","Volcanic Rise"]];
const SEED=[
{id:"s1",title:"Midnight Neon Alley",cat:"Cinema",scene:"neon",cam:"dolly_in",fx:"neon_rain",lut:"neon",lens:"35mm Anam",dur:6,int:80,likes:1284,prompt:"Rain-soaked rooftop street with acid-lime & cyan reflections.",comments:[{a:"Maya",t:"Clean dolly motion!"}]},
{id:"s2",title:"Obsidian Monolith",cat:"Sci-Fi",scene:"desert",cam:"crash_zoom",fx:"lens_burst",lut:"teal",lens:"24mm Wide",dur:5,int:85,likes:2041,prompt:"Colossal monolith over golden desert dunes at dusk.",comments:[]},
{id:"s3",title:"Orbital Ring Wake",cat:"Sci-Fi",scene:"orbit",cam:"crane_rise",fx:"particles",lut:"nat",lens:"24mm Wide",dur:8,int:72,likes:1588,prompt:"Rotating orbital station over planetary horizon.",comments:[]},
{id:"s4",title:"Hyperdrive Tunnel",cat:"Effects",scene:"tunnel",cam:"bullet_time",fx:"lens_burst",lut:"neon",lens:"12mm Fish",dur:5,int:92,likes:2310,prompt:"Endless neon corridor in bullet time.",comments:[]},
{id:"s5",title:"Noir Harbor Fog",cat:"Cinema",scene:"ocean",cam:"dutch_roll",fx:"vhs",lut:"noir",lens:"35mm Anam",dur:7,int:60,likes:763,prompt:"Monochrome moonlight tide with tilted Dutch roll.",comments:[]},
{id:"s6",title:"Caldera Ember Rise",cat:"Effects",scene:"volcano",cam:"snorricam",fx:"embers",lut:"koda",lens:"35mm Anam",dur:6,int:88,likes:1192,prompt:"Glowing lava ridge erupting embers.",comments:[]}
];
const KEY="kf_lite_v1";
const S=Object.assign({lang:"en",cr:250,name:"Alex Director",hand:"@alex.kinofield",likes:[],saved:[],mine:[],coms:{},tl:["s2","s1","s4"]},JSON.parse(localStorage.getItem(KEY)||"{}"));
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch{}};
const all=()=>[...S.mine,...SEED];
const byId=id=>all().find(x=>x.id===id);
const toast=m=>{const e=document.getElementById("toast");e.textContent=m;e.classList.add("on");clearTimeout(toast.t);toast.t=setTimeout(()=>e.classList.remove("on"),2000)};
const imgMap=new Map();
const getImg=u=>{if(!u)return null;if(!imgMap.has(u)){const i=new Image();i.src=u;imgMap.set(u,i)}return imgMap.get(u)};
const D={id:"live",mode:"video",scene:"neon",cam:"crash_zoom",fx:"neon_rain",lut:"neon",lens:"35mm Anam",dur:5,int:75,prompt:"Neon rain alley, anamorphic flare, shallow depth of field.",img:null,path:[]};
let view="explore",cat="All",sPlay=true,sT=0,seqOn=false,seqT=0,modId=null,modT=0;

function drawScene(ctx,w,h,sc,p,lut){
  const g=ctx.createLinearGradient(0,0,0,h);
  if(sc==="desert"){g.addColorStop(0,"#142838");g.addColorStop(.6,"#c97b38");g.addColorStop(1,"#301a12");ctx.fillStyle=g;ctx.fillRect(0,0,w,h);ctx.fillStyle="#ffe8a3";ctx.beginPath();ctx.arc(w*.62,h*.36,w*.07,0,7);ctx.fill();ctx.fillStyle="#090a0d";ctx.fillRect(w*.45,h*.2,w*.09,h*.56);ctx.fillStyle="#1e0f0a";ctx.beginPath();ctx.moveTo(0,h*.72);ctx.quadraticCurveTo(w*.5,h*.58,w,h*.76);ctx.lineTo(w,h);ctx.lineTo(0,h);ctx.fill()}
  else if(sc==="orbit"){g.addColorStop(0,"#02040a");g.addColorStop(1,"#0c1a2e");ctx.fillStyle=g;ctx.fillRect(0,0,w,h);for(let i=0;i<50;i++){ctx.fillStyle="rgba(255,255,255,.7)";ctx.fillRect((i*97)%w,(i*53)%h,1.5,1.5)}ctx.strokeStyle="#d4ff32";ctx.lineWidth=6;ctx.beginPath();ctx.ellipse(w*.5,h*.45,w*.3,h*.1,-.2+Math.sin(p*6.28)*.04,0,7);ctx.stroke();ctx.fillStyle="rgba(56,232,255,.35)";ctx.beginPath();ctx.arc(w*.5,h*1.55,h,0,7);ctx.fill()}
  else if(sc==="tunnel"){ctx.fillStyle="#06060c";ctx.fillRect(0,0,w,h);for(let i=0;i<12;i++){const f=((i/12)+p)%1,s=f*f;ctx.save();ctx.translate(w/2,h/2);ctx.rotate(f*.5+p*1.5);ctx.strokeStyle=i%2?"#38e8ff":"#d4ff32";ctx.lineWidth=Math.max(1,s*6);ctx.strokeRect(-w*s*.6,-h*s*.6,w*s*1.2,h*s*1.2);ctx.restore()}}
  else if(sc==="ocean"){g.addColorStop(0,"#1c1f3b");g.addColorStop(.55,"#ee965b");g.addColorStop(.56,"#121f38");g.addColorStop(1,"#050812");ctx.fillStyle=g;ctx.fillRect(0,0,w,h);ctx.fillStyle="#ffe6a7";ctx.beginPath();ctx.arc(w*.5,h*.52,w*.08,0,7);ctx.fill();for(let i=0;i<18;i++){ctx.fillStyle="rgba(255,205,130,.35)";ctx.fillRect(w*.5-w*(.04+i*.012)+Math.sin(p*6.28+i)*8,h*.58+i*(h*.022),w*(.08+i*.024),2)}}
  else if(sc==="volcano"){g.addColorStop(0,"#140708");g.addColorStop(.6,"#4d140f");g.addColorStop(1,"#ff6a1a");ctx.fillStyle=g;ctx.fillRect(0,0,w,h);ctx.fillStyle="#0c0506";ctx.beginPath();ctx.moveTo(0,h);ctx.lineTo(w*.38,h*.5);ctx.lineTo(w*.62,h*.5);ctx.lineTo(w,h);ctx.fill();ctx.strokeStyle="#ffaa3b";ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(w*.5,h*.5);ctx.lineTo(w*.45,h*.75);ctx.lineTo(w*.53,h*.95);ctx.stroke()}
  else{g.addColorStop(0,"#090718");g.addColorStop(.6,"#181036");g.addColorStop(1,"#070a10");ctx.fillStyle=g;ctx.fillRect(0,0,w,h);const hz=ctx.createRadialGradient(w/2,h*.55,5,w/2,h*.55,w*.4);hz.addColorStop(0,"rgba(212,255,50,.35)");hz.addColorStop(1,"transparent");ctx.fillStyle=hz;ctx.fillRect(0,0,w,h);for(let i=0;i<5;i++){ctx.fillStyle="#0a0c16";ctx.fillRect(i*w*.07,h*.14+i*10,w*.06,h*.55);ctx.fillRect(w-i*w*.07-w*.06,h*.14+i*10,w*.06,h*.55);ctx.fillStyle=i%2?"#38e8ff":"#d4ff32";ctx.fillRect(i*w*.07+w*.04,h*.28,4,h*.11);ctx.fillRect(w-i*w*.07-w*.05,h*.25,4,h*.12)}ctx.fillStyle="#050608";ctx.beginPath();ctx.arc(w/2,h*.52,w*.022,0,7);ctx.fill();ctx.fillRect(w/2-w*.025,h*.55,w*.05,h*.18)}
  const t=ctx.createLinearGradient(0,0,w,h);t.addColorStop(0,lut[2]+"24");t.addColorStop(1,lut[3]+"40");ctx.fillStyle=t;ctx.fillRect(0,0,w,h);
}
function render(cv,sh,time){
  const ctx=cv.getContext("2d"),w=cv.width,h=cv.height,dur=+sh.dur||5,p=((time%dur)+dur)%dur/dur,k=(sh.int||75)/100;
  const lut=LUTS.find(x=>x[0]===sh.lut)||LUTS[0],wv=Math.sin(p*6.283),cw=Math.cos(p*6.283);
  let sc=1.08,tx=0,ty=0,rt=0;
  if(sh.cam==="crash_zoom"){const z=Math.pow(Math.abs(Math.sin(p*3.14)),2);sc=1.02+z*.6*k;tx=Math.sin(p*38)*.01*z*k}
  else if(sh.cam==="dolly_in")sc=1+p*.32*k;
  else if(sh.cam==="pull_back")sc=1.34-p*.3*k;
  else if(sh.cam==="orbit_360"){tx=wv*.1*k;rt=wv*.03*k;sc=1.18}
  else if(sh.cam==="fpv_dive"){tx=wv*.07*k;rt=wv*.12*k;sc=1.12+Math.sin(p*3.14)*.22*k}
  else if(sh.cam==="crane_rise"){ty=(.5-p)*.15*k;sc=1.18}
  else if(sh.cam==="snorricam"){rt=wv*.06*k;sc=1.2+Math.sin(p*12)*.05*k}
  else if(sh.cam==="bullet_time"){tx=wv*.08*k;rt=cw*.04*k;sc=1.16}
  else if(sh.cam==="whip_pan"){tx=Math.sign(wv)*Math.pow(Math.abs(wv),.4)*.15*k;sc=1.2}
  else if(sh.cam==="dutch_roll"){rt=wv*.13*k;sc=1.22}
  else if(sh.cam==="rack_focus")sc=1.08+.06*wv*k;
  else{tx=Math.sin(p*17)*.02*k;ty=Math.cos(p*23)*.016*k;sc=1.1}
  if(sh.path&&sh.path.length>1){const pt=sh.path[Math.floor(p*(sh.path.length-1))];tx+=(.5-pt.x)*.25*k;ty+=(.5-pt.y)*.25*k;sc+=.1*k}
  ctx.save();ctx.clearRect(0,0,w,h);ctx.filter=lut[4];ctx.translate(w/2+tx*w,h/2+ty*h);ctx.rotate(rt);ctx.scale(sc,sc);ctx.translate(-w/2,-h/2);
  const im=getImg(sh.img);
  if(im&&im.complete&&im.naturalWidth){const ir=im.naturalWidth/im.naturalHeight,cr=w/h;let dw=w,dh=h,dx=0,dy=0;if(ir>cr){dw=h*ir;dx=(w-dw)/2}else{dh=w/ir;dy=(h-dh)/2}ctx.drawImage(im,dx,dy,dw,dh)}
  else drawScene(ctx,w,h,sh.scene||"neon",p,lut);
  ctx.filter="none";
  if(sh.fx==="neon_rain"){ctx.strokeStyle="rgba(180,245,255,.45)";ctx.beginPath();for(let i=0;i<50;i++){const x=(i*41)%w,y=((i*73)+p*h*2.4)%h;ctx.moveTo(x,y);ctx.lineTo(x-5,y+20)}ctx.stroke()}
  if(sh.fx==="lens_burst"){const f=ctx.createLinearGradient(0,h*.44,w,h*.44);f.addColorStop(0,"transparent");f.addColorStop(.5,"rgba(212,255,50,.65)");f.addColorStop(1,"transparent");ctx.fillStyle=f;ctx.fillRect(0,h*.42,w,16)}
  if(sh.fx==="particles"||sh.fx==="embers"){for(let i=0;i<40;i++){ctx.fillStyle=sh.fx==="embers"?"#ff9f43":"#d4ff32";ctx.beginPath();ctx.arc((i*67+p*w*.3)%w,(i*39-p*h*.4+h)%h,2.2,0,7);ctx.fill()}}
  if(sh.fx==="vhs"){ctx.fillStyle="rgba(0,0,0,.22)";for(let y=0;y<h;y+=4)ctx.fillRect(0,y,w,1.5)}
  ctx.restore();
}
function nav(v){view=v;document.querySelectorAll(".view").forEach(e=>e.classList.toggle("on",e.id==="v-"+v));document.querySelectorAll("[data-nav]").forEach(b=>b.classList.toggle("on",b.dataset.nav===v));if(v==="explore")drawFeed();if(v==="cinema")drawTL();if(v==="search")drawSearch();if(v==="profile")drawProf();window.scrollTo(0,0)}
document.querySelectorAll("[data-nav]").forEach(b=>b.onclick=()=>nav(b.dataset.nav));
function applyLang(){document.documentElement.dir=S.lang==="ar"?"rtl":"ltr";document.getElementById("langBtn").textContent=S.lang==="ar"?"EN":"ع";document.querySelectorAll("[data-t]").forEach(e=>e.textContent=T[S.lang][e.dataset.t]);document.getElementById("crBtn").textContent="● "+S.cr}
document.getElementById("langBtn").onclick=()=>{S.lang=S.lang==="en"?"ar":"en";save();applyLang()};
const addCr=()=>{S.cr+=1000;save();applyLang();toast("+1000 Free Credits")};
document.getElementById("crBtn").onclick=addCr;document.getElementById("addCr").onclick=addCr;
function cardHTML(s){const lk=S.likes.includes(s.id);return `<div class="card" data-s="${s.id}"><canvas width="360" height="248" data-th="${s.id}"></canvas><div class="cm"><div class="ct">${s.title}</div><div class="cf"><span>${s.cam} · ${s.dur}s</span><button data-lk="${s.id}" style="color:${lk?"var(--dg)":"var(--mu)"}">${lk?"♥️":"♡"} ${(s.likes||0)+(lk?1:0)}</button></div></div></div>`}
function wireCards(el){el.querySelectorAll("[data-th]").forEach(c=>{const s=byId(c.dataset.th);if(s)render(c,s,1.2)});el.querySelectorAll("[data-lk]").forEach(b=>b.onclick=e=>{e.stopPropagation();const i=S.likes.indexOf(b.dataset.lk);i<0?S.likes.push(b.dataset.lk):S.likes.splice(i,1);save();drawFeed();drawProf();drawSearch()});el.querySelectorAll("[data-s]").forEach(c=>c.onclick=()=>openMod(c.dataset.s))}
function drawFeed(){const cats=["All","Cinema","Sci-Fi","Effects"];document.getElementById("cats").innerHTML=cats.map(c=>`<button class="chip ${c===cat?"on":""}" data-c="${c}">${c}</button>`).join("");document.querySelectorAll("[data-c]").forEach(b=>b.onclick=()=>{cat=b.dataset.c;drawFeed()});const list=all().filter(s=>cat==="All"||s.cat===cat);const f=document.getElementById("feed");f.innerHTML=list.map(cardHTML).join("");wireCards(f)}
function drawSearch(){const q=document.getElementById("qIn").value.toLowerCase();const f=document.getElementById("sRes");f.innerHTML=all().filter(s=>!q||(s.title+" "+s.prompt+" "+s.cam).toLowerCase().includes(q)).map(cardHTML).join("");wireCards(f)}
document.getElementById("qIn").oninput=drawSearch;
function drawProf(){document.getElementById("pName").textContent=S.name;document.getElementById("pHand").textContent=S.hand;document.getElementById("stG").textContent=S.mine.length;document.getElementById("stL").textContent=S.likes.length;document.getElementById("stS").textContent=S.saved.length;const f=document.getElementById("pGrid");f.innerHTML=S.mine.length?S.mine.map(cardHTML).join(""):"<div style='color:var(--mu);padding:16px'>Generate a shot in Create Studio!</div>";wireCards(f)}
document.getElementById("editP").onclick=()=>{const n=prompt("Display name:",S.name);if(n){S.name=n;save();drawProf()}};
function syncD(){document.getElementById("prIn").value=D.prompt;document.getElementById("scSel").value=D.scene;document.getElementById("lnSel").value=D.lens;document.getElementById("duSel").value=D.dur;document.getElementById("intSl").value=D.int;document.getElementById("intLbl").textContent=D.int+"%";document.querySelectorAll("#modes button").forEach(b=>b.classList.toggle("on",b.dataset.m===D.mode));document.querySelectorAll("#camGrid .tile").forEach(b=>b.classList.toggle("on",b.dataset.cam===D.cam));document.querySelectorAll("#fxGrid .tile").forEach(b=>b.classList.toggle("on",b.dataset.fx===D.fx));document.querySelectorAll("#lutRow .chip").forEach(b=>b.classList.toggle("on",b.dataset.lut===D.lut));document.getElementById("camBlk").style.display=D.mode==="effects"?"none":"block";document.getElementById("fxBlk").style.display=D.mode==="effects"?"block":"none";document.getElementById("drawCv").classList.toggle("on",D.mode==="draw");document.getElementById("hCam").textContent=D.cam.toUpperCase();document.getElementById("hOpt").textContent=D.lens.toUpperCase()+" · "+D.lut.toUpperCase()}
document.getElementById("scSel").innerHTML=SCENES.map(s=>`<option value="${s[0]}">${s[1]}</option>`).join("");
document.getElementById("camGrid").innerHTML=CAMS.map(c=>`<button class="tile" data-cam="${c[0]}">${c[2]}<br>${c[1]}</button>`).join("");
document.getElementById("fxGrid").innerHTML=FXS.map(f=>`<button class="tile" data-fx="${f[0]}">${f[1]}</button>`).join("");
document.getElementById("lutRow").innerHTML=LUTS.map(l=>`<button class="chip" data-lut="${l[0]}">${l[1]}</button>`).join("");
document.querySelectorAll("#modes button").forEach(b=>b.onclick=()=>{D.mode=b.dataset.m;syncD()});
document.querySelectorAll("#camGrid .tile").forEach(b=>b.onclick=()=>{D.cam=b.dataset.cam;syncD()});
document.querySelectorAll("#fxGrid .tile").forEach(b=>b.onclick=()=>{D.fx=b.dataset.fx;syncD()});
document.querySelectorAll("#lutRow .chip").forEach(b=>b.onclick=()=>{D.lut=b.dataset.lut;syncD()});
document.getElementById("prIn").oninput=e=>D.prompt=e.target.value;
document.getElementById("scSel").onchange=e=>D.scene=e.target.value;
document.getElementById("lnSel").onchange=e=>{D.lens=e.target.value;syncD()};
document.getElementById("duSel").onchange=e=>D.dur=+e.target.value;
document.getElementById("intSl").oninput=e=>{D.int=+e.target.value;document.getElementById("intLbl").textContent=D.int+"%"};
document.getElementById("enhBtn").onclick=()=>{D.prompt=(D.prompt||"Cinematic shot")+", "+D.lens+", volumetric light, 35mm grain.";syncD();toast("Prompt enhanced")};
document.getElementById("fileIn").onchange=e=>{const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=ev=>{D.img=ev.target.result;toast("Photo loaded!")};r.readAsDataURL(f)};
document.getElementById("clrImg").onclick=()=>{D.img=null;toast("Photo cleared")};
document.getElementById("playBtn").onclick=()=>{sPlay=!sPlay;document.getElementById("playBtn").textContent=sPlay?"⏸":"▶️"};
document.getElementById("goDraw").onclick=()=>{D.mode="draw";syncD();nav("create")};
const dcv=document.getElementById("drawCv"),dc=dcv.getContext("2d");let drw=false;
const gp=e=>{const r=dcv.getBoundingClientRect();return{x:(e.clientX-r.left)/r.width,y:(e.clientY-r.top)/r.height}};
dcv.onpointerdown=e=>{drw=true;D.path=[gp(e)];dc.clearRect(0,0,dcv.width,dcv.height);dc.beginPath();dc.moveTo(D.path[0].x*dcv.width,D.path[0].y*dcv.height)};
dcv.onpointermove=e=>{if(!drw)return;const pt=gp(e);D.path.push(pt);dc.strokeStyle="#d4ff32";dc.lineWidth=4;dc.lineTo(pt.x*dcv.width,pt.y*dcv.height);dc.stroke()};
dcv.onpointerup=dcv.onpointercancel=()=>{drw=false;toast("Motion path locked!")};
document.getElementById("clrPath").onclick=()=>{D.path=[];dc.clearRect(0,0,dcv.width,dcv.height)};
function commit(){const sh=Object.assign({},D,{id:"u"+Date.now(),cat:"Cinema",title:(D.prompt||"My Shot").split(" ").slice(0,3).join(" "),likes:1,comments:[]});S.mine.unshift(sh);save();return sh}
function dlPng(cv,name){const a=document.createElement("a");a.download=(name||"kinofield")+".png";a.href=cv.toDataURL("image/png");a.click();toast("PNG saved")}
document.getElementById("pngBtn").onclick=()=>dlPng(document.getElementById("scv"),"kinofield");
document.getElementById("webmBtn").onclick=()=>{const cv=document.getElementById("scv");if(!cv.captureStream||!window.MediaRecorder)return dlPng(cv,"kinofield");const rec=new MediaRecorder(cv.captureStream(24)),ch=[];rec.ondataavailable=e=>ch.push(e.data);rec.onstop=()=>{const u=URL.createObjectURL(new Blob(ch,{type:"video/webm"}));const a=document.createElement("a");a.href=u;a.download="kinofield.webm";a.click();toast("WebM exported!")};toast("Recording 3s...");rec.start();setTimeout(()=>rec.stop(),3000)};
document.getElementById("tlBtn").onclick=()=>{const s=commit();S.tl.push(s.id);save();toast("Added to Timeline")};
document.getElementById("pubBtn").onclick=()=>{commit();toast("Published!");nav("explore")};
document.getElementById("genBtn").onclick=()=>{if(S.cr<5)addCr();S.cr-=5;save();applyLang();const ov=document.getElementById("ov"),b=document.getElementById("ovBar"),pc=document.getElementById("ovPct");ov.classList.add("on");let n=0;const iv=setInterval(()=>{n=Math.min(100,n+14);b.style.width=n+"%";pc.textContent=n+"%";if(n>=100){clearInterval(iv);setTimeout(()=>{ov.classList.remove("on");commit();toast("Shot saved!")},180)}},100)};
function drawTL(){const st=document.getElementById("tlStrip"),list=S.tl.map(byId).filter(Boolean);st.innerHTML=list.map((s,i)=>`<div class="clip" data-ci="${i}"><canvas width="220" height="124" data-tl="${s.id}"></canvas><div style="padding:5px;display:flex;justify-content:space-between;font-size:.7rem"><span>${i+1}. ${s.dur}s</span><button data-del="${i}" style="color:var(--dg)">✕</button></div></div>`).join("");st.querySelectorAll("[data-tl]").forEach(c=>render(c,byId(c.dataset.tl),1));st.querySelectorAll("[data-del]").forEach(b=>b.onclick=()=>{S.tl.splice(+b.dataset.del,1);save();drawTL()})}
document.getElementById("seqBtn").onclick=()=>{seqOn=!seqOn;document.getElementById("seqBtn").textContent=seqOn?"■ Stop":"▶️ Play"};
document.getElementById("addClip").onclick=()=>{const a=all();S.tl.push(a[Math.floor(Math.random()*a.length)].id);save();drawTL()};
function openMod(id){modId=id;modT=0;document.getElementById("mod").classList.add("on");syncMod()}
function syncMod(){const s=byId(modId);if(!s)return;document.getElementById("mTitle").textContent=s.title;document.getElementById("mCam").textContent=s.cam.toUpperCase();document.getElementById("mMod").textContent=s.lens;document.getElementById("mPr").textContent=s.prompt;const lk=S.likes.includes(s.id),sv=S.saved.includes(s.id);document.getElementById("mLike").textContent=(lk?"♥️ ":"♡ ")+((s.likes||0)+(lk?1:0));document.getElementById("mSave").textContent=sv?"★ Saved":"☆ Save";const cm=[...(s.comments||[]),...(S.coms[s.id]||[])];document.getElementById("mComs").innerHTML=cm.map(c=>`<div style="background:var(--bg);padding:7px 9px;border-radius:9px;font-size:.78rem"><b>${c.a}:</b> ${c.t}</div>`).join("")}
document.getElementById("mClose").onclick=()=>{modId=null;document.getElementById("mod").classList.remove("on")};
document.getElementById("mLike").onclick=()=>{const i=S.likes.indexOf(modId);i<0?S.likes.push(modId):S.likes.splice(i,1);save();syncMod()};
document.getElementById("mSave").onclick=()=>{const i=S.saved.indexOf(modId);i<0?S.saved.push(modId):S.saved.splice(i,1);save();syncMod()};
document.getElementById("mPng").onclick=()=>dlPng(document.getElementById("mcv"),"shot");
document.getElementById("mRemix").onclick=()=>{const s=byId(modId);Object.assign(D,{scene:s.scene,cam:s.cam,fx:s.fx,lut:s.lut,lens:s.lens,dur:s.dur,int:s.int||75,prompt:s.prompt,img:s.img||null});modId=null;document.getElementById("mod").classList.remove("on");syncD();nav("create");toast("Remixed!")};
document.getElementById("cForm").onsubmit=e=>{e.preventDefault();const v=document.getElementById("cIn").value.trim();if(!v)return;(S.coms[modId]=S.coms[modId]||[]).push({a:S.name,t:v});save();document.getElementById("cIn").value="";syncMod()};
let last=performance.now();
function loop(now){const dt=Math.min(.05,(now-last)/1000);last=now;if(view==="create"){if(sPlay)sT+=dt;render(document.getElementById("scv"),D,sT)}if(view==="cinema"){const list=S.tl.map(byId).filter(Boolean);if(list.length){const tot=list.reduce((a,b)=>a+(+b.dur||5),0);if(seqOn)seqT=(seqT+dt)%tot;let acc=0,idx=0,lt=0;for(let i=0;i<list.length;i++){const d=+list[i].dur||5;if(seqT<acc+d){idx=i;lt=seqT-acc;break}acc+=d}render(document.getElementById("ccv"),list[idx],lt);document.getElementById("sHud").textContent=`SHOT ${idx+1}/${list.length}`;document.getElementById("sTm").textContent=seqT.toFixed(1)+"s";document.getElementById("sBar").style.width=(seqT/tot*100)+"%";document.querySelectorAll(".clip").forEach((c,i)=>c.classList.toggle("on",i===idx))}}if(modId){const s=byId(modId);if(s){modT+=dt;render(document.getElementById("mcv"),s,modT)}}requestAnimationFrame(loop)}
applyLang();syncD();drawFeed();requestAnimationFrame(loop);
})();
</script>
</body>
</html># free-Heggfield