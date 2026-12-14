# Husky-Robotics-Scout
Live scouting web app for VEX V5 robotics team 1744X — tracks team performance and helps pick the best alliance partners.


[index (1).html](https://github.com/user-attachments/files/36303916/index.1.html)<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="color-scheme" content="light">
<title>Husky Robotics Scouting</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#e9ddd0;--surface:#f7f0e8;--ink:#2e2118;--muted:#75604f;--line:#cdb9a6;--accent:#7a4a2b;--on:#fff;--win:#4f7a3c;--loss:#a8402f;--warn:#b8741f;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.45 system-ui,-apple-system,"Segoe UI",sans-serif}
main{max-width:1200px;margin:0 auto;padding:20px 16px 48px}
h1,h2{font-family:"Bricolage Grotesque",system-ui,sans-serif;margin:0}
h1{font-size:2rem;font-weight:800;letter-spacing:-.02em;margin:0;text-align:center}.hero{position:relative;display:flex;align-items:center;justify-content:center;min-height:190px;margin-bottom:16px}.logo{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);height:100%;max-height:200px;opacity:.16;mix-blend-mode:multiply;pointer-events:none}.ttl{position:relative;z-index:1;display:inline-block;padding:0 8px}.tag{text-align:right;margin:2px 0 0;color:var(--muted);font-weight:600;letter-spacing:.04em}
h2{font-size:1.15rem;font-weight:600;margin-bottom:10px}
section{background:var(--surface);border:1px solid var(--line);border-radius:10px;padding:16px;margin-bottom:16px}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px}
.stat b{display:block;font:800 1.6rem "Bricolage Grotesque",system-ui,sans-serif}.stat span{color:var(--muted);font-size:.9rem}
form{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px}
label{display:flex;flex-direction:column;font-size:.85rem;color:var(--muted);gap:3px}
input,select,textarea{font:inherit;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:6px;padding:7px}
.full{grid-column:1/-1}
button{font:inherit;font-weight:600;border:0;border-radius:6px;padding:9px 15px;background:var(--accent);color:var(--on);cursor:pointer}
button.ghost{background:transparent;color:var(--ink);border:1px solid var(--line);padding:3px 9px;font-size:.85rem}
button.star{background:none;border:0;color:var(--line);font-size:1.2rem;padding:0 4px}
button.star.on{color:var(--warn)}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.tools{display:flex;flex-wrap:wrap;gap:10px;align-items:center;margin-bottom:10px}
.tools input[type=text]{flex:1;min-width:200px}
.chk{flex-direction:row;align-items:center;gap:6px;color:var(--ink)}
.scroll{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:.88rem}
th,td{text-align:left;padding:6px 8px;border-bottom:1px solid var(--line);vertical-align:top}
th{color:var(--muted);font-weight:600;white-space:nowrap}
td.n{white-space:nowrap}
tr.us td{background:color-mix(in srgb,var(--warn) 24%,transparent)}
.r-Good{color:var(--win);font-weight:700}.r-Goodish{color:var(--win)}.r-Meh{color:var(--warn)}.r-Nah{color:var(--loss);font-weight:700}
.muted{color:var(--muted)}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center;justify-content:space-between}
body.view .own{display:none!important}
.bar{display:flex;flex-wrap:wrap;gap:8px;align-items:center;justify-content:space-between;background:var(--surface);border:1px solid var(--line);border-left:4px solid var(--accent);border-radius:10px;padding:10px 14px;margin-bottom:16px}
.bar[hidden]{display:none}
footer{text-align:center;margin-top:8px}
</style>
</head>
<body>
<main>
<header class="hero"><img class="logo" alt="" src="data:image/png;base64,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"><div class="ttl"><h1>Husky Robotics Scouting</h1><p class="tag">1744xplosion</p></div></header>
<div class="bar" id="bar" hidden><span id="bartxt"></span><span id="barbtn"></span></div>
<section><div class="stats" id="stats"></div></section>

<section><h2>Teams</h2>
<div class="tools">
<input type="text" id="q" placeholder="Search team number, name or notes" aria-label="Search teams">
<select id="sort" aria-label="Sort teams"><option value="num">Sort: team number</option><option value="total">Sort: avg total points</option><option value="auto">Sort: avg autonomous</option><option value="rating">Sort: rating</option><option value="rank">Sort: ranking</option></select>
<label class="chk"><input type="checkbox" id="favs"> Favorites only</label>
</div>
<div class="scroll"><table id="tt"></table></div></section>

<section class="own"><h2 id="th">Add a team</h2>
<form id="tf">
<label>Team number<input id="num" required placeholder="e.g. 1744X"></label>
<label>Name<input id="name"></label>
<label>Rating<select id="rating"><option value="">Unrated</option><option>Good</option><option>Goodish</option><option>Meh</option><option>Nah</option></select></label>
<label>Ranking right now<input type="number" id="rank" min="1"></label>
<label>Autonomous<input id="auto"></label>
<label>Driver strategy<input id="driver"></label>
<label>Endgame strategy<input id="endgame"></label>
<label>Getting / guarding toggles<input id="gg"></label>
<label>Scoring cycle time<input id="cycle" placeholder="e.g. 12 s"></label>
<label class="full">Notes<textarea id="notes" rows="2"></textarea></label>
<div class="full row"><div><button type="submit" id="tsb">Save team</button> <button type="button" class="ghost" id="tcancel" hidden>Cancel edit</button></div></div>
</form></section>

<section class="own"><h2>Log a match</h2>
<form id="mf">
<label>Team<input id="mteam" list="tl" required placeholder="Team number"></label>
<datalist id="tl"></datalist>
<label>Match<input id="mmatch" placeholder="e.g. Q12"></label>
<label>Autonomous objects scored<input type="number" id="mao" min="0"></label>
<label>Autonomous bonus<input type="number" id="mab" min="0"></label>
<label>Driver objects scored<input type="number" id="mdr" min="0"></label>
<label>Endgame tasks<input type="number" id="met" min="0"></label>
<label>Total match score<input id="mtot" readonly></label>
<label class="full">Match notes<textarea id="mnote" rows="2"></textarea></label>
<div class="full"><button type="submit">Save match</button></div>
</form></section>

<section><div class="row"><h2>Match log</h2><div><button class="ghost" id="dlt">Download teams CSV</button> <button class="ghost" id="dlm">Download matches CSV</button> <button class="ghost" id="bk">Download backup (all data)</button> <button class="ghost own" id="rsb">Restore backup</button><input type="file" id="rs" accept=".json,application/json" hidden> <button class="ghost own" id="bt1">Show backup text</button> <button class="ghost own" id="bt2">Restore from pasted text</button></div></div>
<textarea id="bt" rows="4" hidden placeholder="Backup text appears here. To restore, paste a backup here, then tap Restore from pasted text." style="width:100%;margin-bottom:10px"></textarea>
<div class="scroll"><table id="mt"></table></div></section>
<footer><button class="ghost" id="ownbtn">Owner sign-in</button></footer>
</main>
<script>
const KEY="vex-scout-v1";
const RT=["Good","Goodish","Meh","Nah"];
const T=(num,name,note,auto,driver)=>{const r=RT.find(x=>x.toLowerCase()==(note||"").toLowerCase())||"";return{num,name,notes:note||"",rating:r,rank:"",auto:auto||"",driver:driver||"",endgame:"",gg:"",cycle:"",fav:false}};
const SEED=[T("21C","Spur-Flys"),T("21S","Spur-Flys"),T("227R","Reverie"),T("334A","Supernova A"),T("334C","Supernova Chimera"),T("404M","ECR 404Y"),T("404S","Sticky Keys Enabled"),T("462A","HWR Astra"),T("462S","HWR S"),T("462V","HWR V"),T("462X","HWR X"),T("471A","APEX"),T("471B","Moonshot"),T("599X","Robodox X"),T("1590A","Blue Army"),T("1744C","CHOMP!"),T("1744X","Xplosion"),T("2468X","GOGO BOBA"),T("2468Y","Artemis"),T("2476S","Starfire"),T("2499V","Vortex"),T("2862A","Abyss"),T("2862B","Borealis"),T("3324Z","Circuit BreakerZ"),T("3588Y","Cyber Spacers"),T("6007X","Quantum Flux"),T("6627C","Knight Time Bots- Critical Mass"),T("6627D","Knight Time Bots- Dark Matter"),T("6627Y","Knight Time Bots- Yaks"),T("7314A","Rolling Robots- The Seven Pies"),T("7700E","Rolling Robots Electric Eels"),T("7700H","Rolling Robots Humuhumunuk"),T("7700P","Rolling Robots Platypuses"),T("7700R","Rolling Robots Ravens"),T("8737H","Honey Bears"),T("8737S","MEOW?"),T("8737Z","Z Special Unit"),T("11211Y","Yogurt"),T("25335A","Odyssey"),T("34873A","Agoura High School Robotics"),T("79793A","RoboPirates"),T("81822A","Double Deuce"),T("91364X","Taft Toreadors")];
const OKEY="vex-scout-owner";
let PASS=null;try{PASS=localStorage.getItem(OKEY)}catch(e){}
let OWNER=!!PASS;
let LOCAL=null;try{LOCAL=JSON.parse(localStorage.getItem(KEY))}catch(e){}
if(LOCAL&&!Array.isArray(LOCAL.teams))LOCAL=null;
let D=OWNER?(LOCAL||{teams:SEED,matches:[]}):{teams:[],matches:[]};
let pubT=null;
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(D))}catch(e){}if(OWNER){clearTimeout(pubT);bar("Saving for viewers…");pubT=setTimeout(publish,1200)}};
const $=id=>document.getElementById(id);
const esc=s=>String(s??"").replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const key=n=>{const m=/^(\d+)(.*)$/.exec(n);return m?[+m[1],m[2]]:[0,n]};
const cmp=(a,b)=>{const x=key(a),y=key(b);return x[0]-y[0]||x[1].localeCompare(y[1])};
const avg=a=>a.length?a.reduce((s,v)=>s+v,0)/a.length:null;
const f1=v=>v==null?"–":(Math.round(v*10)/10);
const mv=m=>({ao:m.ao??m.auto??0,ab:m.ab??0,dr:m.dr??m.drv??0,et:m.et??0});
function st(t){const ms=D.matches.filter(m=>m.team==t.num).map(m=>{const v=mv(m);return{...v,tot:v.ao+v.ab+v.dr+v.et}});return{n:ms.length,a:avg(ms.map(m=>m.ao+m.ab)),d:avg(ms.map(m=>m.dr)),e:avg(ms.map(m=>m.et)),t:avg(ms.map(m=>m.tot))}}
let ed=-1;
function render(){
$("stats").innerHTML=[[D.teams.length,"Teams"],[D.matches.length,"Matches logged"],[D.teams.filter(t=>t.fav).length,"Favorites"]].map(a=>`<div class="stat"><b>${a[0]}</b><span>${a[1]}</span></div>`).join("");
$("tl").innerHTML=D.teams.map(t=>`<option value="${esc(t.num)}">${esc(t.name)}</option>`).join("");
const q=$("q").value.toLowerCase(),so=$("sort").value,fo=$("favs").checked;
let rows=D.teams.map(t=>({t,s:st(t)})).filter(({t})=>(!fo||t.fav)&&(!q||(t.num+" "+t.name+" "+t.notes+" "+t.auto+" "+t.driver).toLowerCase().includes(q)));
const num=v=>v==null?-1:v;
rows.sort((x,y)=>so=="total"?num(y.s.t)-num(x.s.t)||cmp(x.t.num,y.t.num):so=="auto"?num(y.s.a)-num(x.s.a)||cmp(x.t.num,y.t.num):so=="rating"?(RT.indexOf(x.t.rating)<0?9:RT.indexOf(x.t.rating))-(RT.indexOf(y.t.rating)<0?9:RT.indexOf(y.t.rating))||cmp(x.t.num,y.t.num):so=="rank"?(+x.t.rank||999)-(+y.t.rank||999)||cmp(x.t.num,y.t.num):cmp(x.t.num,y.t.num));
$("tt").innerHTML="<tr><th></th><th>Team</th><th>Name</th><th>Rating</th><th>Autonomous</th><th>Driver strat</th><th>Endgame strat</th><th>Get/guard</th><th>Cycle</th><th>Avg auto</th><th>Avg driver</th><th>Avg endgame</th><th>Avg total</th><th>Matches</th><th>Rank</th><th>Notes</th><th class=own></th></tr>"+rows.map(({t,s})=>`<tr class="${t.num=="1744X"?"us":""}"><td><button class="star ${t.fav?"on":""}" ${OWNER?`onclick="fav('${t.num}')"`:"disabled"} aria-label="Favorite ${esc(t.num)}">★</button></td><td class="n"><b>${esc(t.num)}</b></td><td>${esc(t.name)}${t.num=="1744X"?" (our team)":""}</td><td class="r-${t.rating}">${esc(t.rating||"–")}</td><td>${esc(t.auto)}</td><td>${esc(t.driver)}</td><td>${esc(t.endgame)}</td><td>${esc(t.gg)}</td><td>${esc(t.cycle)}</td><td>${f1(s.a)}</td><td>${f1(s.d)}</td><td>${f1(s.e)}</td><td><b>${f1(s.t)}</b></td><td>${s.n}</td><td>${esc(t.rank)}</td><td>${esc(t.notes)}</td><td class="n own"><button class="ghost" onclick="logm('${t.num}')">+ Match</button> <button class="ghost" onclick="edit('${t.num}')">Edit</button></td></tr>`).join("")||"<tr><td colspan=17 class=muted>No teams match.</td></tr>";
$("mt").innerHTML="<tr><th>#</th><th>Match</th><th>Team</th><th>Auto objects</th><th>Auto bonus</th><th>Driver objects</th><th>Endgame</th><th>Total</th><th>Notes</th><th class=own></th></tr>"+(D.matches.length?[...D.matches.keys()].reverse().map(i=>{const m=D.matches[i],v=mv(m);return`<tr><td>${i+1}</td><td>${esc(m.match)}</td><td><b>${esc(m.team)}</b></td><td>${v.ao}</td><td>${v.ab}</td><td>${v.dr}</td><td>${v.et}</td><td><b>${v.ao+v.ab+v.dr+v.et}</b></td><td>${esc(m.note)}</td><td class=own><button class="ghost" onclick="delm(${i})">Delete</button></td></tr>`}).join(""):"<tr><td colspan=10 class=muted>"+(OWNER?"No matches yet. Log one above or tap + Match on a team.":"No matches logged yet.")+"</td></tr>")}
function fav(n){const t=D.teams.find(x=>x.num==n);t.fav=!t.fav;save();render()}
function delm(i){if(confirm("Delete this match?")){D.matches.splice(i,1);save();render()}}
function logm(n){$("mteam").value=n;$("mf").scrollIntoView({behavior:"smooth"});$("mmatch").focus()}
function edit(n){const t=D.teams.find(x=>x.num==n);ed=D.teams.indexOf(t);
["num","name","rating","rank","auto","driver","endgame","gg","cycle","notes"].forEach(k=>$(k).value=t[k==="num"?"num":k]||"");
$("num").readOnly=true;$("th").textContent="Edit team "+n;$("tsb").textContent="Save changes";$("tcancel").hidden=false;$("tf").scrollIntoView({behavior:"smooth"})}
function treset(){ed=-1;$("tf").reset();$("num").readOnly=false;$("th").textContent="Add a team";$("tsb").textContent="Save team";$("tcancel").hidden=true}
$("tcancel").onclick=treset;
$("tf").onsubmit=e=>{e.preventDefault();
const o={num:$("num").value.trim().toUpperCase(),name:$("name").value.trim(),rating:$("rating").value,rank:$("rank").value,auto:$("auto").value.trim(),driver:$("driver").value.trim(),endgame:$("endgame").value.trim(),gg:$("gg").value.trim(),cycle:$("cycle").value.trim(),notes:$("notes").value.trim()};
if(ed>=0){o.fav=D.teams[ed].fav;D.teams[ed]=o}else{if(D.teams.some(t=>t.num==o.num)){alert("Team "+o.num+" is already in the list. Use Edit on that team.");return}o.fav=false;D.teams.push(o)}
save();treset();render()};
$("mf").onsubmit=e=>{e.preventDefault();const n=$("mteam").value.trim().toUpperCase();
if(!D.teams.some(t=>t.num==n)){alert("Team "+n+" isn’t in the list yet. Add it first in Add a team.");return}
D.matches.push({team:n,match:$("mmatch").value.trim(),ao:+$("mao").value||0,ab:+$("mab").value||0,dr:+$("mdr").value||0,et:+$("met").value||0,note:$("mnote").value.trim()});
save();["mmatch","mao","mab","mdr","met","mtot","mnote"].forEach(i=>$(i).value="");$("mteam").value="";render()};
["q","sort","favs"].forEach(i=>$(i).oninput=render);
["mao","mab","mdr","met"].forEach(i=>$(i).oninput=()=>{$("mtot").value=["mao","mab","mdr","met"].reduce((s,k)=>s+(+$(k).value||0),0)});
async function saveFile(name,text,mime){try{if(window.claude&&claude.use){const d=await claude.use("downloads");if(d){await d.save({filename:name,data:text});return}}}catch(e){if(e&&e.code=="declined")return}
const a=document.createElement("a");a.href="data:"+mime+";charset=utf-8,"+encodeURIComponent(text);a.download=name;a.click()}
function csv(h,rows,name){const q=v=>'"'+String(v??"").replace(/"/g,'""')+'"';const t=[h.join(",")].concat(rows.map(r=>r.map(q).join(","))).join("\n");saveFile(name,t,"text/csv")}
$("dlt").onclick=()=>csv(["team","name","rating","ranking","autonomous","driver strat","endgame strat","get/guard","cycle time","avg auto","avg driver","avg endgame","avg total","matches","favorite","notes"],[...D.teams].sort((a,b)=>cmp(a.num,b.num)).map(t=>{const s=st(t);return[t.num,t.name,t.rating,t.rank,t.auto,t.driver,t.endgame,t.gg,t.cycle,f1(s.a),f1(s.d),f1(s.e),f1(s.t),s.n,t.fav?"yes":"",t.notes]}),"vex-teams.csv");
$("dlm").onclick=()=>csv(["match","team","auto objects","auto bonus","driver objects","endgame tasks","total","notes"],D.matches.map(m=>{const v=mv(m);return[m.match,m.team,v.ao,v.ab,v.dr,v.et,v.ao+v.ab+v.dr+v.et,m.note]}),"vex-matches.csv");
$("bk").onclick=()=>saveFile("scouting-backup.json",JSON.stringify(D),"application/json");
function restore(txt){try{const x=JSON.parse(txt);if(!x||!Array.isArray(x.teams)||!Array.isArray(x.matches))throw 0;if(confirm("Replace the data in this browser with the backup ("+x.teams.length+" teams, "+x.matches.length+" matches)?")){D=x;save();render()}}catch(err){alert("That doesn’t look like a scouting backup.")}}
$("bt1").onclick=()=>{const t=$("bt");t.hidden=false;t.value=JSON.stringify(D);t.focus();t.select()};
$("bt2").onclick=()=>{const t=$("bt");if(t.hidden){t.hidden=false;t.value="";t.focus();alert("Paste your backup text into the box, then tap Restore from pasted text again.");return}restore(t.value)};
$("rsb").onclick=()=>$("rs").click();
$("rs").onchange=e=>{const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{try{const x=JSON.parse(r.result);if(!x||!Array.isArray(x.teams)||!Array.isArray(x.matches))throw 0;if(confirm("Replace the data in this browser with the backup ("+x.teams.length+" teams, "+x.matches.length+" matches)?")){D=x;save();render()}}catch(err){alert("That file doesn’t look like a scouting backup.")}e.target.value=""};r.readAsText(f)};
function when(t){return t?new Date(t).toLocaleString([],{dateStyle:"medium",timeStyle:"short"}):""}
function bar(txt,btn){$("bar").hidden=false;$("bartxt").textContent=txt;$("barbtn").innerHTML=btn||""}
async function api(method,body){const r=await fetch("/api/data",{method,headers:{"content-type":"application/json",...(PASS?{"x-owner-passcode":PASS}:{})},body:body?JSON.stringify(body):undefined});const j=await r.json().catch(()=>({}));if(!r.ok){const e=new Error(j.error||"Request failed");e.status=r.status;throw e}return j}
async function publish(){try{const j=await api("POST",{data:D});bar("Owner mode. Viewers see this data. Last shared "+when(j.updatedAt)+".",'<button class="ghost" id="signout">Sign out on this device</button>');$("signout").onclick=signout}catch(e){if(e.status==401){OWNER=false;PASS=null;try{localStorage.removeItem(OKEY)}catch(_){}document.body.classList.add("view");$("ownbtn").hidden=false;render();bar("Your owner passcode no longer works. Sign in again to keep sharing.")}else{bar("Couldn’t share the latest changes ("+e.message+"). They’re saved on this device.",'<button class="ghost" id="retry">Try again</button>');$("retry").onclick=publish}}}
function signout(){if(!confirm("Stop editing on this device? Your data stays shared for viewers."))return;try{localStorage.removeItem(OKEY)}catch(e){}location.reload()}
$("ownbtn").onclick=async()=>{const p=prompt("Owner passcode");if(!p)return;PASS=p;try{await api("POST",{check:true})}catch(e){PASS=null;alert(e.status==401?"That passcode isn’t right.":"Couldn’t sign in: "+e.message);return}
try{localStorage.setItem(OKEY,p)}catch(e){}OWNER=true;document.body.classList.remove("view");$("ownbtn").hidden=true;
if(LOCAL){D=LOCAL}else{try{const j=await api("GET");D=j.data||{teams:SEED,matches:[]}}catch(e){D={teams:SEED,matches:[]}}try{localStorage.setItem(KEY,JSON.stringify(D))}catch(e){}}
render();bar("Sharing your data…");publish()};
if(OWNER){$("ownbtn").hidden=true;render();bar("Sharing your data…");publish()}
else{document.body.classList.add("view");render();bar("Loading scouting data…");
api("GET").then(j=>{if(j.data&&Array.isArray(j.data.teams)){D=j.data;render();bar("View only. Last updated "+when(j.updatedAt)+".")}else bar("No scouting data has been shared yet.")}).catch(()=>bar("Couldn’t load the scouting data. Check your connection and refresh."))}
</script>
</body>
</html>
