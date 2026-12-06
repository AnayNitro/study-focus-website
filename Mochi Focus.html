<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Mochi Focus</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@500;700;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#f6f1ff;--sf:#fff;--tx:#2b2550;--mu:#756e9e;--ac:#ff7a4d;--ok:#2fae85;--ln:#e4dcf7;--pet:#ffb3cc;--pet2:#ff8fb3;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#16183a;--sf:#222552;--tx:#f1edff;--mu:#a9a3d6;--ac:#ff9568;--ok:#5fe0b3;--ln:#33376e;--pet:#ffb3cc;--pet2:#ff8fb3}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#16183a;--sf:#222552;--tx:#f1edff;--mu:#a9a3d6;--ac:#ff9568;--ok:#5fe0b3;--ln:#33376e}
*,*::before,*::after{box-sizing:inherit}
html,body{margin:0}
body{background:var(--bg);color:var(--tx);font:500 16px/1.45 Nunito,system-ui,sans-serif;padding:16px}
main{max-width:460px;margin:0 auto;display:grid;gap:14px}
.card{background:var(--sf);border:1px solid var(--ln);border-radius:20px;padding:16px}
h2{font-size:15px;margin:0 0 10px;font-weight:800}
button{font:inherit;color:inherit;cursor:pointer}
button:focus-visible,input:focus-visible{outline:3px solid var(--ac);outline-offset:2px}
.top{display:flex;align-items:center;gap:12px}
.lvl{font-weight:800;font-size:22px;white-space:nowrap}
.bar{flex:1;height:12px;background:var(--ln);border-radius:9px;overflow:hidden}
.bar i{display:block;height:100%;width:0;background:var(--ok);border-radius:9px;transition:width .4s}
.xp{font-size:13px;color:var(--mu);margin-top:6px}
#pet{display:block;margin:0 auto;width:190px;cursor:pointer;touch-action:manipulation;background:none;border:0;padding:0}
#pet svg{width:100%;height:auto;overflow:visible}
.bob{animation:bob 3s ease-in-out infinite;transform-origin:50% 90%}
.hop{animation:hop .5s}
@keyframes bob{50%{transform:scaleY(.97) translateY(2px)}}
@keyframes hop{30%{transform:translateY(-22px) scaleY(1.08)}60%{transform:translateY(0) scaleY(.92)}}
.blink{animation:blink 4s infinite;transform-origin:center;transform-box:fill-box}
@keyframes blink{0%,94%,100%{transform:scaleY(1)}97%{transform:scaleY(.1)}}
.say{text-align:center;color:var(--mu);font-size:14px;min-height:21px;margin:6px 0 0}
.mood{display:flex;align-items:center;gap:8px;font-size:13px;color:var(--mu);margin-top:8px}
.mood .bar{height:8px}.mood .bar i{background:var(--pet2)}
.heart{position:fixed;pointer-events:none;font-size:22px;animation:fl 1s forwards}
@keyframes fl{to{transform:translateY(-70px);opacity:0}}
.ring{position:relative;width:210px;margin:4px auto 12px}
.ring svg{width:100%;transform:rotate(-90deg)}
.ring circle{fill:none;stroke-width:10}
.ring .bg{stroke:var(--ln)}
.ring .fg{stroke:var(--ac);stroke-linecap:round;transition:stroke-dashoffset .5s linear}
.time{position:absolute;inset:0;display:grid;place-items:center;font-size:44px;font-weight:800;font-variant-numeric:tabular-nums}
.row{display:flex;gap:8px;justify-content:center;flex-wrap:wrap}
.chip{border:1px solid var(--ln);background:none;border-radius:999px;padding:6px 14px;font-weight:700;font-size:14px}
.chip[aria-pressed="true"]{background:var(--tx);color:var(--sf);border-color:var(--tx)}
.chip:disabled{opacity:.55;cursor:not-allowed}
.go{background:var(--ac);color:#2b1200;border:0;border-radius:14px;padding:12px 26px;font-weight:800;font-size:17px}
.ghost{background:none;border:1px solid var(--ln);border-radius:14px;padding:12px 18px;font-weight:700}
.note{font-size:13px;color:var(--mu);margin:10px 0 0}
.add{display:flex;gap:8px;margin-bottom:10px}
input[type=text]{flex:1;min-width:0;font:inherit;color:inherit;background:none;border:1px solid var(--ln);border-radius:12px;padding:9px 12px}
ul{list-style:none;margin:0;padding:0;display:grid;gap:6px}
li{display:flex;align-items:center;gap:10px;padding:8px 4px;border-bottom:1px solid var(--ln)}
li label{flex:1;cursor:pointer}
li.done label{text-decoration:line-through;color:var(--mu)}
input[type=checkbox]{width:20px;height:20px;accent-color:var(--ok)}
.x{background:none;border:0;color:var(--mu);font-size:18px}
.toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translate(-50%,30px);background:var(--tx);color:var(--sf);padding:10px 18px;border-radius:14px;font-weight:700;opacity:0;transition:.3s;max-width:90vw;text-align:center}
.toast.on{opacity:1;transform:translate(-50%,0)}
.lock{display:none;font-weight:800;color:var(--ac);text-align:center;margin-bottom:8px}
body.focus .lock{display:block}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<main>
  <section class="card">
    <div class="top"><div class="lvl" id="lvl">Lv 1</div><div class="bar" role="progressbar" aria-label="Level progress"><i id="xpbar"></i></div></div>
    <div class="xp" id="xptxt"></div>
  </section>

  <section class="card">
    <button id="pet" aria-label="Pet Mochi"></button>
    <p class="say" id="say">Hi! Pet me?</p>
    <div class="mood"><span>Mood</span><div class="bar"><i id="mood"></i></div></div>
  </section>

  <section class="card">
    <h2>Focus timer</h2>
    <div class="ring">
      <svg viewBox="0 0 120 120"><circle class="bg" cx="60" cy="60" r="52"/><circle class="fg" id="fg" cx="60" cy="60" r="52" stroke-dasharray="326.7" stroke-dashoffset="0"/></svg>
      <div class="time" id="time">25:00</div>
    </div>
    <div class="row" id="presets" style="margin-bottom:12px"></div>
    <div class="row"><button class="go" id="start">Start focus</button><button class="ghost" id="reset">Reset</button></div>
    <p class="note">Finish a session to earn 2 XP per minute. Leaving this tab mid-session makes Mochi sad.</p>
  </section>

  <section class="card">
    <h2>Blocked while focusing</h2>
    <div class="lock">Locked in. Edit after your session.</div>
    <div class="row" id="blocks"></div>
    <form class="add" id="blockform" style="margin-top:10px"><input type="text" id="blockin" placeholder="Add an app or site" aria-label="Add an app or site"><button class="ghost" type="submit">Add</button></form>
    <p class="note">A web page can't close other apps. This list shows a reminder during focus and tracks tab switching. For real blocking, use the Android or iOS version.</p>
  </section>

  <section class="card">
    <h2>Tasks <span style="color:var(--mu);font-weight:600">(+15 XP each)</span></h2>
    <form class="add" id="taskform"><input type="text" id="taskin" placeholder="What are you studying?" aria-label="New task"><button class="ghost" type="submit">Add</button></form>
    <ul id="tasks"></ul>
  </section>
</main>
<div class="toast" id="toast" role="status"></div>

<script>
(function(){
  var $=function(i){return document.getElementById(i)};
  var KEY="mochi-focus-v1";
  var S={xp:0,happy:80,sessions:0,tasks:[],blocks:[{n:"Instagram",on:true},{n:"YouTube",on:true},{n:"TikTok",on:true},{n:"Reddit",on:true},{n:"Games",on:false}]};
  try{var raw=localStorage.getItem(KEY);if(raw){var p=JSON.parse(raw);if(p&&typeof p==="object")S=Object.assign(S,p)}}catch(e){}
  function save(){try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}}

  // ---------- levels ----------
  function need(l){return 40+l*20}
  function calc(){var l=1,x=S.xp;while(x>=need(l)){x-=need(l);l++}return{l:l,x:x,n:need(l)}}
  function renderLevel(){var c=calc();$("lvl").textContent="Lv "+c.l;$("xpbar").style.width=(c.x/c.n*100)+"%";$("xptxt").textContent=c.x+" / "+c.n+" XP to level "+(c.l+1);drawPet()}
  function addXP(n){var before=calc().l;S.xp+=n;var after=calc().l;save();renderLevel();if(after>before){toast("Level up! You're now level "+after+" 🎉");say("We leveled up! I got fancier!");hop()}}

  // ---------- pet ----------
  var petEl=$("pet");
  function drawPet(){
    var c=calc().l,h=S.happy;
    var mouth=h>60?"M78 98 Q95 114 112 98":h>30?"M82 104 L108 104":"M80 110 Q95 96 110 110";
    var crown=c>=3?'<path d="M72 38 L78 22 L88 34 L95 18 L102 34 L112 22 L118 38 Z" fill="#ffd45e" stroke="#e0a800" stroke-width="2"/>':"";
    var bow=c>=5?'<path d="M95 138 L72 128 L72 150 Z M95 138 L118 128 L118 150 Z" fill="#7a6cff"/><circle cx="95" cy="139" r="5" fill="#5a4de0"/>':"";
    var cheeks=h>60?'<ellipse cx="66" cy="96" rx="9" ry="5" fill="#ff7aa0" opacity=".55"/><ellipse cx="124" cy="96" rx="9" ry="5" fill="#ff7aa0" opacity=".55"/>':"";
    petEl.innerHTML='<svg viewBox="0 0 190 170" aria-hidden="true"><g class="bob" id="pg">'+
      '<ellipse cx="95" cy="160" rx="55" ry="7" fill="#000" opacity=".12"/>'+
      '<path d="M52 62 Q48 24 70 36 Q76 48 74 62Z" fill="var(--pet2)"/><path d="M138 62 Q142 24 120 36 Q114 48 116 62Z" fill="var(--pet2)"/>'+
      '<path d="M95 40 C150 40 164 90 156 124 C150 152 120 158 95 158 C70 158 40 152 34 124 C26 90 40 40 95 40Z" fill="var(--pet)"/>'+
      crown+
      '<g class="blink"><ellipse cx="72" cy="80" rx="7" ry="9" fill="#2b2550"/><ellipse cx="118" cy="80" rx="7" ry="9" fill="#2b2550"/></g>'+
      '<circle cx="74" cy="77" r="2.4" fill="#fff"/><circle cx="120" cy="77" r="2.4" fill="#fff"/>'+
      cheeks+'<path d="'+mouth+'" fill="none" stroke="#2b2550" stroke-width="4" stroke-linecap="round"/>'+bow+
      '</g></svg>';
    $("mood").style.width=h+"%";
  }
  function hop(){var g=document.getElementById("pg");if(!g)return;g.classList.remove("hop");void g.getBoundingClientRect();g.classList.add("hop")}
  var sayT;
  function say(t){$("say").textContent=t;clearTimeout(sayT);sayT=setTimeout(function(){$("say").textContent=""},4000)}
  function hearts(x,y){for(var i=0;i<3;i++){var e=document.createElement("div");e.className="heart";e.textContent="💗";e.style.left=(x-10+(i-1)*22)+"px";e.style.top=(y-10)+"px";document.body.appendChild(e);setTimeout(function(el){el.remove()}.bind(null,e),1000)}}
  var lines=["Hehe, that tickles!","You're doing great!","Snack break? Not yet!","I believe in you!","Brain power rising."];
  petEl.addEventListener("click",function(ev){
    S.happy=Math.min(100,S.happy+6);save();drawPet();hop();
    var r=petEl.getBoundingClientRect();hearts(ev.clientX||r.left+r.width/2,ev.clientY||r.top+40);
    say(lines[Math.floor(Math.random()*lines.length)]);
  });

  // ---------- timer ----------
  var mins=25,left=mins*60,end=0,tick=null,hiddenAt=0;
  var presets=[15,25,50];
  function fmt(s){var m=Math.floor(s/60),r=s%60;return(m<10?"0":"")+m+":"+(r<10?"0":"")+r}
  function renderTime(){$("time").textContent=fmt(left);$("fg").style.strokeDashoffset=326.7*(1-left/(mins*60))}
  function buildPresets(){
    var box=$("presets");box.innerHTML="";
    presets.forEach(function(m){var b=document.createElement("button");b.className="chip";b.textContent=m+" min";b.setAttribute("aria-pressed",m===mins);b.disabled=!!tick;
      b.onclick=function(){mins=m;left=m*60;buildPresets();renderTime()};box.appendChild(b)});
  }
  function running(){return !!tick}
  function startTimer(){
    end=Date.now()+left*1000;document.body.classList.add("focus");$("start").textContent="Pause";buildPresets();buildBlocks();
    say("Let's focus together!");
    tick=setInterval(function(){
      left=Math.max(0,Math.round((end-Date.now())/1000));renderTime();
      if(left<=0)finish();
    },500);
  }
  function stopTimer(){clearInterval(tick);tick=null;document.body.classList.remove("focus");$("start").textContent=left<mins*60?"Resume":"Start focus";buildPresets();buildBlocks()}
  function finish(){
    stopTimer();var gain=mins*2;S.sessions++;S.happy=Math.min(100,S.happy+15);save();
    left=mins*60;renderTime();$("start").textContent="Start focus";
    toast("Session done! +"+gain+" XP");say("We did it! Proud of you!");hop();addXP(gain);
  }
  $("start").onclick=function(){running()?stopTimer():startTimer()};
  $("reset").onclick=function(){stopTimer();left=mins*60;renderTime();$("start").textContent="Start focus"};

  // leaving the tab during focus = penalty
  document.addEventListener("visibilitychange",function(){
    if(!running())return;
    if(document.hidden){hiddenAt=Date.now()}
    else if(hiddenAt){
      var secs=Math.round((Date.now()-hiddenAt)/1000);hiddenAt=0;
      if(secs>=5){S.happy=Math.max(0,S.happy-15);save();drawPet();toast("You left for "+secs+"s. Mochi missed you 🥺");say("Where did you go?")}
    }
  });

  // ---------- blocklist ----------
  function buildBlocks(){
    var box=$("blocks");box.innerHTML="";
    S.blocks.forEach(function(b,i){var c=document.createElement("button");c.className="chip";c.setAttribute("aria-pressed",b.on);
      c.textContent=(b.on&&running()?"🔒 ":"")+b.n;c.disabled=running();
      c.onclick=function(){b.on=!b.on;save();buildBlocks()};box.appendChild(c)});
  }
  $("blockform").onsubmit=function(e){e.preventDefault();var v=$("blockin").value.trim();if(!v||running())return;S.blocks.push({n:v.slice(0,24),on:true});$("blockin").value="";save();buildBlocks()};

  // ---------- tasks ----------
  function buildTasks(){
    var ul=$("tasks");ul.innerHTML="";
    if(!S.tasks.length){var li=document.createElement("li");li.textContent="No tasks yet. Add one above.";li.style.color="var(--mu)";ul.appendChild(li)}
    S.tasks.forEach(function(t){
      var li=document.createElement("li");if(t.done)li.className="done";
      var cb=document.createElement("input");cb.type="checkbox";cb.id="t"+t.id;cb.checked=t.done;
      var lb=document.createElement("label");lb.htmlFor=cb.id;lb.textContent=t.t;
      var x=document.createElement("button");x.className="x";x.textContent="×";x.setAttribute("aria-label","Delete "+t.t);
      cb.onchange=function(){
        if(cb.checked&&!t.done){t.done=true;S.happy=Math.min(100,S.happy+5);save();addXP(15);toast("Task done! +15 XP ✨")}
        else if(!cb.checked){t.done=false;save()}
        buildTasks();
      };
      x.onclick=function(){S.tasks=S.tasks.filter(function(k){return k!==t});save();buildTasks()};
      li.appendChild(cb);li.appendChild(lb);li.appendChild(x);ul.appendChild(li);
    });
  }
  $("taskform").onsubmit=function(e){e.preventDefault();var v=$("taskin").value.trim();if(!v)return;S.tasks.unshift({id:Date.now(),t:v.slice(0,80),done:false});$("taskin").value="";save();buildTasks()};

  // ---------- toast ----------
  var tt;function toast(m){var el=$("toast");el.textContent=m;el.classList.add("on");clearTimeout(tt);tt=setTimeout(function(){el.classList.remove("on")},2600)}

  // pet gets a little lonely over time
  setInterval(function(){if(!running()&&S.happy>20){S.happy--;save();drawPet()}},60000);

  renderLevel();buildPresets();renderTime();buildBlocks();buildTasks();
})();
</script>
</body>
</html>
