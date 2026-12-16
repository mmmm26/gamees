[index (12).html](https://github.com/user-attachments/files/36471573/index.12.html)[Uploading i<!DOCTYPE html>
<html lang="vi"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Gameshow – Inventions for the Classroom</title>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#14213d;--bg2:#1d2f55;--ink:#fff8e7;--red:#ef476f;--yel:#ffd166;--mint:#06d6a0;--mut:#9fb0d0;font-family:system-ui,sans-serif}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);min-height:100vh}
h1,h2,.big,.hd{font-family:'Baloo 2',system-ui,sans-serif}
button,input,select,textarea{font:inherit;border-radius:10px;border:0;padding:.55em .9em}
button{background:var(--bg2);color:var(--ink);cursor:pointer;border:2px solid #34508a}
button:hover{border-color:var(--yel)}button.pri{background:var(--yel);color:#222;border-color:var(--yel);font-weight:700}
button.ok{background:var(--mint);color:#032;border-color:var(--mint)}button.no{background:var(--red);border-color:var(--red)}
input,select,textarea{background:#fff;color:#111}
.row{display:flex;gap:.5rem;flex-wrap:wrap;margin:.7rem 0;align-items:center}
.card{background:var(--bg2);border-radius:18px;padding:1.2rem 1.5rem;margin:.7rem 0}
.big{font-size:clamp(1.4rem,2.6vw,2.4rem);line-height:1.3;font-weight:600}
.center{text-align:center;padding:1rem}
/* landing + player */
.land{max-width:460px;margin:8vh auto;padding:1rem}.land input{width:100%;margin:.4rem 0}
.bellwrap{display:flex;flex-direction:column;align-items:center;gap:1.2rem;padding:1rem}
#bell{width:min(78vw,340px);height:min(78vw,340px);border-radius:50%;font:800 clamp(2rem,9vw,3rem) 'Baloo 2';color:#fff;border:10px solid #fff8e7;background:radial-gradient(circle at 35% 30%,#ff8fab,var(--red) 60%,#b3123a);box-shadow:0 14px 0 #8d0f2f;touch-action:manipulation}
#bell:active{transform:translateY(10px);box-shadow:0 4px 0 #8d0f2f}
#bell.lock{background:#4a5675;box-shadow:0 14px 0 #2c3650;border-color:#6d7a9c;font-size:1.3rem;padding:1.2rem}
#bell.win{background:radial-gradient(circle at 35% 30%,#7cf2cf,var(--mint) 60%,#038a67);box-shadow:0 14px 0 #02624a;color:#032}
.score{font:800 2.2rem 'Baloo 2';color:var(--yel)}
/* admin */
#top{position:sticky;top:0;z-index:5}
#banner{padding:.7rem 1.2rem;background:#0d1730;font:800 clamp(1.3rem,3vw,2.6rem) 'Baloo 2';text-align:center}
#banner.hit{background:var(--red);animation:pulse .6s 3}
@keyframes pulse{50%{transform:scale(1.03)}}
#wrap{display:grid;grid-template-columns:1fr 330px;gap:1rem;padding:1rem}
@media(max-width:900px){#wrap{grid-template-columns:1fr}}
nav{display:flex;gap:.4rem;flex-wrap:wrap}nav button.on{background:var(--yel);color:#222}
#tm{display:flex;gap:.5rem;align-items:center;margin:.7rem 0}
#timer{font:800 3rem 'Baloo 2';min-width:90px;text-align:center;background:#0d1730;border-radius:14px}#timer.red{color:var(--red)}
.nums{display:flex;gap:.4rem;flex-wrap:wrap}.n{min-width:3rem}.n.on{background:var(--yel);color:#222}
.opts{display:grid;grid-template-columns:1fr;gap:.8rem;margin-top:1rem}
.opt{background:#0d1730;border-radius:14px;padding:.9rem 1.1rem;font-size:clamp(1.1rem,2vw,1.7rem)}.opt b{color:var(--yel);margin-right:.5rem}
.opts .opt{cursor:pointer}.opt.bad{background:var(--red);text-decoration:line-through}.opt.ok{background:var(--mint);color:#032}.opt.ok b{color:#032}
.rank{display:flex;align-items:center;gap:.5rem;padding:.55rem .7rem;border-radius:12px;cursor:pointer;margin:.3rem 0;background:#0d1730}
.rank.sel{outline:3px solid var(--yel)}.rank .nm{flex:1;font-weight:700}.rank .pt{font:800 1.6rem 'Baloo 2';color:var(--yel)}
.wheelwrap{position:relative;width:300px;margin:1rem auto}.ptr{position:absolute;top:-22px;left:50%;transform:translateX(-50%);font-size:2rem;color:var(--red);z-index:2}
#wheel{width:300px;height:300px;border-radius:50%;position:relative;border:6px solid var(--ink);transition:transform 4s cubic-bezier(.12,.7,.1,1)}
#wheel span{position:absolute;left:50%;top:50%;font:700 .85rem system-ui;color:#111;width:90px;text-align:center}
.board{display:flex;flex-direction:column;gap:.35rem;margin:.8rem 0}.brow{display:flex;gap:.3rem;align-items:center;cursor:pointer;padding:.2rem .4rem;border-radius:12px;border:3px solid transparent}.brow.sel{border-color:var(--yel)}.brow.fin{cursor:default}
.bn{width:2.2rem;color:var(--mut);font:800 1.3rem 'Baloo 2'}.cell{width:clamp(30px,3.6vw,56px);height:clamp(30px,3.6vw,56px);border-radius:8px;background:#0d1730;border:2px solid #34508a;display:flex;align-items:center;justify-content:center;font:800 clamp(1.1rem,2.2vw,2rem) 'Baloo 2'}
.cell.sp{visibility:hidden}.cell.key{border-color:var(--yel);box-shadow:0 0 0 3px #ffd16655}.cell.on{background:#fff8e7;color:#14213d}.cell.key.on{background:var(--yel)}
.stroop{font:800 clamp(4rem,14vw,10rem) 'Baloo 2';text-align:center}
textarea{width:100%;height:50vh;font-family:monospace;font-size:.8rem}
small,.mut{color:var(--mut)}

/* ===== NÂNG CẤP HÌNH ẢNH & HIỆU ỨNG ===== */
body{background:radial-gradient(1100px 600px at 85% -10%,#2f4f9655,transparent),radial-gradient(900px 500px at -10% 110%,#ef476f25,transparent),var(--bg)}
body::before{content:'';position:fixed;inset:0;background-image:linear-gradient(#ffffff09 1px,transparent 1px),linear-gradient(90deg,#ffffff09 1px,transparent 1px);background-size:44px 44px;pointer-events:none}
#app{position:relative;z-index:1}
.card{background:linear-gradient(160deg,#25396b,#1a2c52);border:1px solid #ffffff1c;box-shadow:0 10px 28px #0006}
button{transition:transform .15s,border-color .15s,box-shadow .15s}button:hover{transform:translateY(-2px);box-shadow:0 6px 14px #0005}button:active{transform:translateY(1px)}
button.pri{background:linear-gradient(180deg,#ffe08f,#ffc23d);box-shadow:0 4px 0 #b98a14}button.ok{box-shadow:0 4px 0 #04946f}button.no{box-shadow:0 4px 0 #a32347}
nav button{border-radius:999px;padding:.5em 1.1em}nav button.on{box-shadow:0 0 18px #ffd16688}
.land h1{font-size:2.4rem;line-height:1.1;background:linear-gradient(90deg,var(--yel),#ff8fab);-webkit-background-clip:text;background-clip:text;color:transparent}
#banner{background:linear-gradient(90deg,#0d1730,#16264a,#0d1730);border-bottom:3px solid #34508a}
#banner.hit{background:linear-gradient(90deg,#ef476f,#ff8fab,#ef476f);background-size:200% 100%;animation:pulse .6s 3,slide 2s linear infinite;border-color:#fff8e7;box-shadow:0 8px 40px #ef476f99}
.ring{display:inline-block;transform-origin:50% 0;animation:ring .5s ease 6}
#timer{box-shadow:inset 0 0 0 3px #34508a,0 0 20px #0006}#timer.red{animation:pop .5s infinite}
.opt{display:flex;align-items:center;border:2px solid #ffffff14;transition:transform .2s,border-color .2s,background .2s}
.opts .opt:hover{transform:translateY(-3px);border-color:var(--yel)}
.opt b{display:inline-grid;place-items:center;width:2.2rem;height:2.2rem;border-radius:50%;background:var(--yel);color:#222;margin-right:.8rem;flex:none}
.opt.ok{animation:pulseok .8s 2}.opt.bad{animation:shake .5s}.opt.ok b,.opt.bad b{background:#fff;color:#222}
.rank{position:relative;border:1px solid #ffffff14;background:linear-gradient(90deg,#0d1730,#12204a)}.rank.sel{box-shadow:0 0 16px #ffd16666}
.pt.pop{display:inline-block;animation:pop .6s}
.fl{position:absolute;right:.8rem;top:-.3rem;font:800 1.6rem 'Baloo 2';color:var(--mint);animation:floatup 1.4s forwards;pointer-events:none;text-shadow:0 2px 6px #000a}.fl.neg{color:var(--red)}
.wheelwrap{width:328px;padding:14px;border-radius:50%;margin:1.8rem auto;background:conic-gradient(#ffd166,#ef476f,#ffd166,#06d6a0,#ffd166);box-shadow:0 14px 40px #000a,0 0 50px #ffd16644;transform:scale(1.12)}
.wheelwrap::before{content:'';position:absolute;inset:2px;border-radius:50%;background:repeating-conic-gradient(#fff8e7 0 4deg,transparent 4deg 15deg);-webkit-mask:radial-gradient(farthest-side,transparent calc(100% - 10px),#000 calc(100% - 9px));mask:radial-gradient(farthest-side,transparent calc(100% - 10px),#000 calc(100% - 9px));animation:blinkr 1s steps(2) infinite}
#wheel{border:4px solid #14213d;box-shadow:inset 0 0 24px #0006}
#wheel::after{content:'';position:absolute;left:50%;top:50%;width:48px;height:48px;transform:translate(-50%,-50%);border-radius:50%;background:radial-gradient(#fff8e7,#ffd166);border:5px solid #14213d;box-shadow:0 3px 8px #0008}
#wheel span{font-weight:800;text-shadow:0 1px 0 #fff8}
.ptr{top:-6px;font-size:2.6rem;filter:drop-shadow(0 4px 0 #0007);z-index:3}
#wres:not(:empty){animation:pop .5s}
.brow{background:#ffffff08}.cell{box-shadow:inset 0 -3px 0 #0006}
.cell.key:not(.on){animation:glow 2.4s ease-in-out infinite}
.cell.flip{animation:flip .6s both;animation-delay:var(--d,0ms)}
#bell:not(.lock):not(.win){animation:idle 1.8s ease-in-out infinite}#bell.win{animation:pop .6s}
#bell::after{content:'';position:absolute;inset:-10px;border-radius:50%;border:4px solid #fff8e7;opacity:0}#bell{position:relative}#bell:active::after{animation:ripple .5s}
@keyframes ring{0%,100%{transform:rotate(0)}20%{transform:rotate(22deg)}40%{transform:rotate(-20deg)}60%{transform:rotate(12deg)}80%{transform:rotate(-8deg)}}
@keyframes pop{0%{transform:scale(.7)}60%{transform:scale(1.18)}100%{transform:scale(1)}}
@keyframes shake{20%,60%{transform:translateX(-10px)}40%,80%{transform:translateX(10px)}}
@keyframes pulseok{50%{transform:scale(1.04);box-shadow:0 0 28px var(--mint)}}
@keyframes floatup{from{transform:translateY(0);opacity:1}to{transform:translateY(-46px);opacity:0}}
@keyframes flip{from{transform:perspective(400px) rotateX(-90deg) scale(.7);opacity:0}to{transform:none;opacity:1}}
@keyframes idle{50%{transform:scale(1.04)}}
@keyframes ripple{from{transform:scale(.9);opacity:.9}to{transform:scale(1.25);opacity:0}}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}

/* ===== TINH GỌN GIAO DIỆN ===== */
:root{--bg:#0f1a31;--bg2:#17254a;--ink:#f3efe3;--yel:#f2c75c;--red:#e5566f;--mint:#4fd1a5;--mut:#8fa1c4}
body::before{background-image:linear-gradient(#ffffff05 1px,transparent 1px),linear-gradient(90deg,#ffffff05 1px,transparent 1px);background-size:56px 56px}
h2.hd{font:600 .85rem system-ui,sans-serif;letter-spacing:.16em;text-transform:uppercase;color:var(--mut);margin:.2rem 0 .6rem}
.card{background:#ffffff09;border:1px solid #ffffff14;box-shadow:none;border-radius:16px;backdrop-filter:blur(6px)}
button{background:#ffffff0d;border:1px solid #ffffff24;box-shadow:none!important;font-weight:500;border-radius:10px}
button:hover{background:#ffffff1a;border-color:#ffffff4d;transform:none}
button.pri{background:var(--yel);color:#1b1b1b;border-color:var(--yel);font-weight:600}
button.ok{background:var(--mint);color:#06281d;border-color:var(--mint);font-weight:600}
button.no{background:#e5566f26;color:#ffb4c1;border-color:#e5566f80}
nav button{padding:.45em 1.1em;font-size:.95rem}nav button.on{background:var(--yel);color:#1b1b1b;border-color:var(--yel);box-shadow:none}
#banner{background:#0a1224;border-bottom:1px solid #ffffff14;font-size:clamp(1.1rem,2.4vw,2rem)}
#banner.hit{background:linear-gradient(90deg,#c93a58,#e5566f);animation:pulse .5s 2;box-shadow:none;border-color:transparent}
#timer{box-shadow:none;border:1px solid #ffffff24;background:#ffffff08;font-size:2.4rem;border-radius:12px}
.opt{background:#ffffff0a;border:1px solid #ffffff1a;border-radius:12px}
.opts .opt:hover{transform:none;background:#ffffff14;border-color:var(--yel)}
.opt b{width:2rem;height:2rem;background:#ffffff14;color:var(--yel);font-size:.95rem}
.opt.ok{background:var(--mint);color:#05281d;border-color:var(--mint)}.opt.ok b{background:#05281d22;color:#05281d}
.opt.bad{background:#e5566f26;border-color:var(--red);text-decoration:none;opacity:.75}.opt.bad b{background:#e5566f40;color:#ffd0d8}
.rank{background:#ffffff0a;border:1px solid #ffffff12}.rank.sel{box-shadow:none;border-color:var(--yel)}.rank .pt{font-size:1.5rem}
.wheelwrap{transform:none;background:conic-gradient(#f2c75c,#b98f2e,#f2c75c,#b98f2e,#f2c75c);box-shadow:0 12px 30px #0008}
.wheelwrap::before{animation:none;opacity:.8}.ptr{font-size:2.2rem}
.brow{background:none}.brow.sel{background:#ffffff0a}
.cell{background:#ffffff0a;border:1px solid #ffffff22;box-shadow:none;border-radius:7px}
.cell.key{border-color:var(--yel);box-shadow:none}.cell.key:not(.on){animation:none;background:#f2c75c14}
.cell.on{background:#f3efe3}.cell.key.on{background:var(--yel)}
.shop{display:grid;grid-template-columns:1fr 1fr;gap:.8rem;padding:1rem}.item{background:#ffffff0a;border:1px solid #ffffff1a;border-radius:16px;padding:1rem;text-align:center}.item .em{font-size:2.6rem}.item .nm{font-weight:700;margin:.2rem 0}.item button{width:100%;margin-top:.6rem;padding:.65em}button:disabled{opacity:.35;pointer-events:none}
#bell{border-width:6px}
.pb .cell{width:min(26px,5.4vw);height:min(26px,5.4vw);font-size:.95rem;border-radius:5px}.pb .brow{gap:.2rem;padding:.35rem .4rem;border-radius:10px;background:#ffffff0a}.pb .bn{width:1.6rem;font-size:1.1rem}
.ov{display:none;position:fixed;inset:0;z-index:70;background:#000d;overflow:auto;padding:1rem}.ov.show{display:flex}.ovin{margin:auto;width:min(720px,100%);text-align:center}.ovx{float:right}
#net{position:fixed;left:10px;bottom:8px;z-index:50;font:600 .75rem system-ui,sans-serif;padding:.3em .8em;border-radius:999px;background:#000b;color:#fff8e7}
</style></head><body><div id="app"></div>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>
<script>
/* ===== CẤU HÌNH FIREBASE: dán config vào đây để chơi qua mạng. Để null = chế độ offline (cùng trình duyệt) =====
   Ví dụ: const FIREBASE_CONFIG = {apiKey:"...",authDomain:"...",databaseURL:"https://xxx-default-rtdb.asia-southeast1.firebasedatabase.app",projectId:"...",appId:"..."}; */
const FIREBASE_CONFIG = {
  apiKey: "AIzaSyB2m0MQPGqbyfoBnCu2oPBW4CyN_jW-hEM",
  authDomain: "game-6464d.firebaseapp.com",
  databaseURL: "https://game-6464d-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "game-6464d",
  storageBucket: "game-6464d.firebasestorage.app",
  messagingSenderId: "394649377063",
  appId: "1:394649377063:web:838d80d55cc0dc1a54f102",
  measurementId: "G-82GQT25DPZ"
};
</script>
<script>
/* ===== 2. LỚP ĐỒNG BỘ (Firebase hoặc BroadcastChannel+localStorage) ===== */
let useFB=!!(typeof FIREBASE_CONFIG!=='undefined'&&FIREBASE_CONFIG&&window.firebase),fdb;
if(useFB){try{firebase.initializeApp(FIREBASE_CONFIG);fdb=firebase.database()}catch(e){console.error('Firebase lỗi, chuyển sang offline:',e);useFB=false}}
const TS=()=>useFB?firebase.database.ServerValue.TIMESTAMP:Date.now();
let SO=0;const NOW=()=>Date.now()+SO;if(useFB){try{fdb.ref('.info/serverTimeOffset').on('value',s=>{SO=s.val()||0})}catch(e){}}
const LK='gs_local',bc=window.BroadcastChannel?new BroadcastChannel('gs'):{postMessage(){}},lis=[];let store=JSON.parse(localStorage.getItem(LK)||'{}');
const ks=p=>p.split('/').filter(Boolean);
function lget(p){let o=store;for(const x of ks(p)){if(o==null)return null;o=o[x]}return o===undefined?null:o}
function lset(p,v){const k=ks(p);let o=store;k.slice(0,-1).forEach(x=>{if(typeof o[x]!='object'||o[x]==null)o[x]={};o=o[x]});v==null?delete o[k.at(-1)]:o[k.at(-1)]=v}
const fire=()=>lis.forEach(([p,cb])=>cb(lget(p)));
bc.onmessage=()=>{store=JSON.parse(localStorage.getItem(LK)||'{}');fire()};
const VER='bản 16/12-portable';
function net(t){let c=document.getElementById('net');if(!c){c=document.createElement('div');c.id='net';document.body.appendChild(c)}c.textContent=t+' · '+VER}
const DEV=localStorage.getItem('gs_dev')||(v=>{localStorage.setItem('gs_dev',v);return v})(Math.random().toString(36).slice(2)+Date.now().toString(36));
const DB={set(p,v){if(useFB)return fdb.ref(p).set(v).catch(e=>net('🔴 Firebase từ chối ghi dữ liệu ('+(e.code||e.message)+') – kiểm tra Rules'));lset(p,v);localStorage.setItem(LK,JSON.stringify(store));bc.postMessage(1);fire()},
 on(p,cb){if(useFB)fdb.ref(p).on('value',s=>cb(s.val()));else{lis.push([p,cb]);cb(lget(p))}},
 once(p,cb){useFB?fdb.ref(p).once('value',s=>cb(s.val())):cb(lget(p))},
 claim(p,dev,data,cb){if(useFB)fdb.ref(p).transaction(c=>(c&&c.owner&&c.owner!==dev)?undefined:data,(e,ok)=>cb(!e&&ok));else{const c=lget(p);if(c&&c.owner&&c.owner!==dev)return cb(false);lset(p,data);localStorage.setItem(LK,JSON.stringify(store));bc.postMessage(1);fire();cb(true)}}};

/* ===== 3. NGÂN HÀNG CÂU HỎI ===== */
const DEF={
"r1": [
{
"q": "Which device is small enough to fit in your pocket and helps students search information quickly?",
"o": [
"Smartphone",
"Smart TV",
"Projector",
"Desktop computer"
],
"a": 0
},
{
"q": "What device has a flat touch screen and helps students read e-books without carrying heavy books?",
"o": [
"Keyboard",
"Tablet",
"Speaker",
"Mouse"
],
"a": 1
},
{
"q": "Which portable computer can students open and close easily to make presentations and do group work?",
"o": [
"Laptop",
"Smartwatch",
"Printer",
"Camera"
],
"a": 0
},
{
"q": "Which device has a big screen in front of the class so teachers can show slides and videos to everyone?",
"o": [
"Headphones",
"Flash drive",
"Interactive whiteboard / Smart TV",
"USB cable"
],
"a": 2
},
{
"q": "Which tool helps students check the meaning and pronunciation of new English words fast?",
"o": [
"Digital dictionary / Learning apps",
"Screen protector",
"Power bank",
"Webcam"
],
"a": 0
},
{
"q": "Complete the sentence from our slide: \"Smartphones are very ______ because we can carry them anywhere.\"",
"o": [
"noisy",
"portable",
"heavy",
"difficult"
],
"a": 1
},
{
"q": "What is one similar advantage of both a tablet and a laptop compared to heavy school bags?",
"o": [
"They never need charging",
"They are lighter and easier to carry",
"They have no screen",
"They replace all teachers"
],
"a": 1
},
{
"q": "Which of these is a problem when students use smartphones or tablets for too many hours?",
"o": [
"Better handwriting",
"More free time",
"Distraction and eye strain",
"Heavier textbooks"
],
"a": 2
},
{
"q": "Why do teachers use an interactive whiteboard or Smart TV in class?",
"o": [
"To print paper worksheets automatically",
"To show slides, videos, and interactive activities on a big screen",
"To replace students' notebooks completely",
"To lock phones in a box"
],
"a": 1
},
{
"q": "Which statement matches the lesson message about classroom inventions?",
"o": [
"Inventions can completely replace teachers.",
"Students should never turn off their phones in class.",
"Inventions support learning, but teachers still guide students.",
"Only expensive devices help students learn English."
],
"a": 2
},
{
"q": "What is the main function of a smartphone?",
"o": [
"To clean the house.",
"To communicate and access the Internet.",
"To wash clothes.",
"To cook food."
],
"a": 1
},
{
"q": "Which of the following is a benefit of smartphones?",
"o": [
"They help people communicate quickly.",
"They make people do more housework.",
"They use more paper.",
"They make studying more difficult."
],
"a": 0
},
{
"q": "What can users do by installing applications on smartphones?",
"o": [
"Only make phone calls.",
"Only listen to music.",
"Learn languages, play games and communicate.",
"Repair other electronic devices."
],
"a": 2
},
{
"q": "What is an iPad?",
"o": [
"A household appliance.",
"A tablet computer.",
"A cleaning device.",
"A musical instrument."
],
"a": 1
},
{
"q": "Why is an iPad useful for students?",
"o": [
"It helps them clean classrooms.",
"It helps them repair computers.",
"It helps them read e-books and study online.",
"It helps them cook meals."
],
"a": 2
},
{
"q": "Which feature makes an iPad convenient to carry?",
"o": [
"Its large size and heavy weight.",
"Its portability and lightweight design.",
"Its complicated installation.",
"Its need for a large desk."
],
"a": 1
},
{
"q": "What is the main function of a vacuum cleaner?",
"o": [
"To store information.",
"To display images.",
"To remove dust and dirt.",
"To communicate with people."
],
"a": 2
},
{
"q": "How does a vacuum cleaner benefit people?",
"o": [
"It helps save time and effort when cleaning.",
"It helps people access the Internet.",
"It helps people store documents.",
"It helps people make video calls."
],
"a": 0
},
{
"q": "Which of the following is a suitable place to use a vacuum cleaner?",
"o": [
"On a computer screen.",
"On a smartphone display.",
"On a laptop keyboard.",
"On carpets and floors."
],
"a": 3
},
{
"q": "What can people use a laptop for?",
"o": [
"Cleaning floors.",
"Studying, working and storing information.",
"Washing dishes.",
"Removing dust from carpets."
],
"a": 1
},
{
"q": "What is one advantage of a laptop compared to a desktop computer?",
"o": [
"It is easier to carry from place to place.",
"It does not need software.",
"It can clean the house.",
"It never needs charging."
],
"a": 0
},
{
"q": "What is the function of storage space in a laptop?",
"o": [
"To clean the keyboard.",
"To charge the battery.",
"To save files, photos and documents.",
"To make video calls."
],
"a": 2
},
{
"q": "What can people use a smartphone camera for?",
"o": [
"To clean dirty floors.",
"To take photos and record videos.",
"To store clothes.",
"To charge other devices."
],
"a": 1
},
{
"q": "Why should people charge their smartphones regularly?",
"o": [
"To increase their screen size.",
"To install more hardware.",
"To keep the battery working.",
"To improve the camera."
],
"a": 2
},
{
"q": "Which activity is NOT a common use of an iPad?",
"o": [
"Reading e-books.",
"Watching educational videos.",
"Attending online classes.",
"Removing dust from furniture."
],
"a": 3
},
{
"q": "What makes an iPad useful for entertainment?",
"o": [
"Its ability to display movies, music and games.",
"Its ability to wash clothes.",
"Its ability to remove stains.",
"Its ability to repair computers."
],
"a": 0
},
{
"q": "Which part of a vacuum cleaner helps collect dust and dirt?",
"o": [
"The camera.",
"The keyboard.",
"The suction system.",
"The display."
],
"a": 2
},
{
"q": "What is one advantage of a modern cordless vacuum cleaner?",
"o": [
"It can access the Internet.",
"It is easier to move around without a power cord.",
"It can store digital documents.",
"It can make phone calls."
],
"a": 1
},
{
"q": "Which component is important for a laptop to process information?",
"o": [
"A vacuum bag.",
"A camera lens.",
"A cleaning brush.",
"A processor."
],
"a": 3
},
{
"q": "Why is storage space important in a laptop?",
"o": [
"It helps users save files, pictures and videos.",
"It helps users clean their rooms.",
"It makes the laptop lighter.",
"It helps the laptop wash clothes."
],
"a": 0
}
],
"r2": [
{
"l": "P",
"q": "To do exercises again and again to improve your English skills.",
"a": "Practice"
},
{
"l": "O",
"q": "Connected to the internet (for example, doing ______ quizzes).",
"a": "Online"
},
{
"l": "R",
"q": "To look at lessons and vocabulary again before a test.",
"a": "Review"
},
{
"l": "T",
"q": "A thin device with a touch screen used for reading e-books and taking notes.",
"a": "Tablet"
},
{
"l": "A",
"q": "A small program on a smartphone or tablet, such as a dictionary ______.",
"a": "App"
},
{
"l": "B",
"q": "The part that gives power to a phone or laptop so it can work without a plug.",
"a": "Battery"
},
{
"l": "L",
"q": "A portable computer that you can open and close easily for typing and slides.",
"a": "Laptop"
},
{
"l": "E",
"q": "Simple to use and understand, not difficult for students.",
"a": "Easy"
}
],
"kw": [
{
"q": "Based on our 5 inventions, what does the keyword PORTABLE mean in Vietnamese and why is it helpful for students?",
"a": "Gọn nhẹ, dễ mang theo — giúp học sinh mang thiết bị đi học và dùng linh hoạt ở nhiều nơi."
},
{
"q": "Which TWO of the 5 inventions in our slides are most clearly portable for individual students?",
"a": "Smartphone, tablet, or laptop (chọn bất kỳ 2 thiết bị cá nhân nào trong 3 thiết bị này)."
}
],
"r3": {
"easy": [
{
"q": "Choose the best word: \"A tablet is ______ than a bag full of heavy textbooks.\" (lighter / heavier / slower)",
"a": "lighter"
},
{
"q": "Fill in the blank: \"Teachers use a Smart TV to show videos on a ______ screen.\" (big / small / broken)",
"a": "big"
},
{
"q": "True or False: \"Digital dictionaries can help students learn word meanings quickly.\"",
"a": "True"
},
{
"q": "Fill in the blank with the right word from Slide 5: \"Students use learning apps to ______ new words every day.\" (practice / hide / lose)",
"a": "practice"
}
],
"mid": [
{
"q": "Put the words in the right order: inventions / classroom / useful / are / very / .",
"a": "Classroom inventions are very useful."
},
{
"q": "Give ONE good reason why a smartphone is helpful during an English lesson.",
"a": "Look up new words / take photos of notes / do online quizzes / practice listening."
},
{
"q": "Give ONE bad habit when students keep a smartphone on their desk during class.",
"a": "Playing games / chatting / scrolling social media / losing focus."
}
],
"hard": [
{
"q": "Compare a smartphone and a laptop in ONE short sentence for classroom work.",
"a": "Đáp án gợi ý: \"A smartphone is smaller for quick word checks, while a laptop is better for typing and making slides.\""
},
{
"q": "Give ONE practical tip to prevent eye strain when using a tablet or laptop to study.",
"a": "Đáp án gợi ý: Take breaks every 20–30 minutes / adjust screen brightness / sit in a well-lit room."
},
{
"q": "In ONE sentence, how can students use classroom inventions smartly without letting them hurt their study habits?",
"a": "Đáp án gợi ý: \"Students should set time limits, turn off distractions, and use inventions mainly for studying.\""
}
]
}
};
let Q=JSON.parse(localStorage.getItem('gs_bank_v2')||'null')||DEF;
const PTS={easy:200,mid:400,hard:700},LVN={easy:'Dễ',mid:'Trung bình',hard:'Khó'};
const SHOP=[{id:'lolli',e:'🍭',n:'Kẹo mút',p:100},{id:'choco',e:'🍫',n:'Kẹo socola',p:200}];

/* ===== 4. TIỆN ÍCH CHUNG ===== */
const $=s=>document.querySelector(s),qs=new URLSearchParams(location.search),role=qs.get('role'),room=(qs.get('room')||'').toUpperCase();
const R=p=>`rooms/${room}/${p}`;let D={teams:{},state:{turn:0,scores:{}},presses:{}};
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
let AC;function beep(f=880,d=.4){try{AC=AC||new AudioContext();const o=AC.createOscillator(),g=AC.createGain();o.frequency.value=f;o.connect(g);g.connect(AC.destination);g.gain.setValueAtTime(.3,AC.currentTime);g.gain.exponentialRampToValueAtTime(.001,AC.currentTime+d);o.start();o.stop(AC.currentTime+d)}catch(e){}}
const TEAMS={'111':{id:'t1',name:'Tổ 1'},'112':{id:'t2',name:'Tổ 2'},'114':{id:'t4',name:'Tổ 4'}};
const tids=()=>['t1','t2','t4'];
const cdLeft=()=>{const c=D.state.cd;return c&&c.q===(D.state.q||0)?c.t0+3000-NOW():null};
function order(){const q=D.state.q||0,wr=D.state.wrong||[],c=D.state.cd;if(!c||c.q!==q)return[];return Object.entries(D.presses||{}).filter(([id,v])=>v.q===q&&!wr.includes(id)&&v.t>=c.t0+3000-500).map(([id,v])=>({id,t:v.t})).sort((a,b)=>a.t-b.t)}
const winner=()=>order()[0]||null,tn=id=>Object.values(TEAMS).find(t=>t.id===id)?.name||'?';

function confetti(n=140){n=Math.round(n*.6);if(window.matchMedia&&matchMedia('(prefers-reduced-motion:reduce)').matches)return;const c=document.createElement('canvas');c.style.cssText='position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:99';c.width=innerWidth;c.height=innerHeight;document.body.appendChild(c);const x=c.getContext('2d');if(!x){c.remove();return}const cl=['#ffd166','#06d6a0','#ef476f','#8ecae6','#fff8e7'],p=Array.from({length:n},()=>({x:innerWidth/2+(Math.random()-.5)*240,y:innerHeight*.62,vx:(Math.random()-.5)*18,vy:-Math.random()*19-6,s:6+Math.random()*8,r:Math.random()*6,vr:(Math.random()-.5)*.4,c:cl[Math.random()*5|0]}));let f=0;(function a(){x.clearRect(0,0,c.width,c.height);p.forEach(q=>{q.vy+=.45;q.x+=q.vx;q.y+=q.vy;q.r+=q.vr;x.save();x.translate(q.x,q.y);x.rotate(q.r);x.fillStyle=q.c;x.fillRect(-q.s/2,-q.s/4,q.s,q.s/2);x.restore()});++f<130?requestAnimationFrame(a):c.remove()})()}
const chime=()=>[523,659,784,1046].forEach((f,i)=>setTimeout(()=>beep(f,.3),i*110)),buzz=()=>{beep(140,.5);setTimeout(()=>beep(110,.5),120)};
function ticks(){for(let k=0;k<28;k++)setTimeout(()=>beep(1500,.04),4000*Math.pow(k/28,1.6))}
/* ===== 5. LANDING ===== */
function landing(){
 const code=localStorage.getItem('gs_room')||'LOP10';
 $('#app').innerHTML=`<div class="land"><h1>🔔 Inventions for the Classroom</h1><p class="mut">Gameshow lớp 10 – bấm chuông thời gian thực</p>
 <p>Mã phòng <small class="mut">(Admin và điện thoại phải nhập GIỐNG HỆT nhau)</small></p><input id="rc" value="${code}" maxlength="8" style="text-transform:uppercase">
 <div class="row"><button class="pri" onclick="go('admin')">Tôi là Admin / MC</button><button onclick="go('')">Tôi là Người chơi</button></div>
 <p class="mut">${useFB?'🟢 Đang dùng Firebase (qua mạng).':'🟡 Chế độ offline: chỉ đồng bộ giữa các tab cùng trình duyệt. Xem hướng dẫn để bật Firebase.'}</p></div>`}
function go(r){const c=$('#rc').value.trim().toUpperCase().replace(/\s+/g,'');if(c){localStorage.setItem('gs_room',c);}if(c)location.search=`?room=${c}${r?'&role='+r:''}`}

/* ===== 6. NGƯỜI CHƠI ===== */
function player(){
 let id=null;
 const join=()=>{$('#app').innerHTML=`<div class="land"><h1>Phòng ${room}</h1><p>Nhập mã tổ để vào chơi <small class="mut">(phải xác nhận lại mỗi lần vào)</small></p><input id="tcode" inputmode="numeric" maxlength="3" placeholder="VD: 111" autocomplete="off" onkeydown="if(event.key==='Enter')doJoin()" style="font-size:2rem;text-align:center"><div id="err" style="color:var(--red);min-height:1.5em"></div><button class="pri" style="width:100%;font-size:1.2rem" onclick="doJoin()">Vào chơi</button></div>`};
 window.doJoin=()=>{const code=$('#tcode').value.trim(),t=TEAMS[code];if(!t){$('#err').textContent='Mã không đúng. Hỏi giáo viên nhé!';return}DB.claim(R('teams/'+t.id),DEV,{name:t.name,owner:DEV,j:Date.now()},ok=>{if(!ok){$('#err').textContent='Tổ này đã có người vào bằng thiết bị khác. Hỏi giáo viên nếu cần vào lại.';return}id=t.id;window._wm=false;start()})};
 const shopView=()=>{const o=D.orders?.[id]||{},bal=(D.state.scores?.[id]||0)-(o.spent||0);
  $('#app').innerHTML=`<div class="center"><div class="hd" style="font-size:1.4rem">${esc(tn(id))}</div><div class="mut">Điểm có thể dùng để đổi quà</div><div class="score">${bal}</div></div>
  <div class="shop">${SHOP.map((it,k)=>`<div class="item"><div class="em">${it.e}</div><div class="nm">${it.n}</div><div class="mut">${it.p} điểm</div><button class="pri" ${bal<it.p?'disabled':''} onclick="buy(${k})">Mua</button></div>`).join('')}</div>
  <div class="center mut">${Object.entries(o.items||{}).map(([k,c])=>{const it=SHOP.find(x=>x.id===k);return it?it.e+' ×'+c:''}).join(' &nbsp; ')||'Chưa mua gì'}</div>`};
 window.buy=k=>{const it=SHOP[k],o=D.orders?.[id]||{},bal=(D.state.scores?.[id]||0)-(o.spent||0);if(bal<it.p)return;if(!confirm(`Mua ${it.n} với ${it.p} điểm?`))return;const items={...(o.items||{})};items[it.id]=(items[it.id]||0)+1;DB.set(R('orders/'+id),{spent:(o.spent||0)+it.p,items});navigator.vibrate?.(60)};
 const r3View=()=>{const r=D.state.r3||{};if(r.phase!=='pick'&&r.phase!=='show')return waitView('Chặng 3 sắp bắt đầu…');const mine=r.tid===id;let h;
  if(r.phase==='pick')h=mine?`<div class="big center">Chọn độ khó câu hỏi của tổ bạn</div>${['easy','mid','hard'].map(k=>`<button class="pri" style="display:block;width:100%;margin:.7rem 0;padding:1rem;font-size:1.3rem" onclick="pick3('${k}')">${LVN[k]} · +${PTS[k]} điểm</button>`).join('')}`:`<div class="big center">⏳ ${esc(tn(r.tid))} đang chọn độ khó…</div>`;
  else h=`<div class="big center">${mine?'🎯 Câu '+LVN[r.lv]+' của tổ bạn!<br>Nhìn lên màn hình và trả lời nhé.':esc(tn(r.tid))+' đang trả lời câu '+LVN[r.lv]}</div>`;
  $('#app').innerHTML=`<div class="center"><div class="hd" style="font-size:1.4rem">${esc(tn(id))}</div><div class="score">${D.state.scores?.[id]||0} điểm</div></div><div style="padding:1rem;max-width:480px;margin:auto">${h}</div>`};
 window.pick3=lv=>{const r=D.state.r3;if(!r||r.phase!=='pick'||r.tid!==id)return;navigator.vibrate?.(60);DB.set(R('pick3'),{tid:id,lv,seq:r.seq})};
 const hdr=()=>`<div class="center"><div class="hd" style="font-size:1.4rem">${esc(tn(id))}</div><div class="score">${D.state.scores?.[id]||0} điểm</div></div>`;
 const waitView=m=>{$('#app').innerHTML=hdr()+`<div class="big center" style="padding:1.5rem">${m}</div>`};
 const r2View=()=>{const r=D.state.r2||{},mine=r.tid===id;let h;
  const rows=r.rows||Array.from({length:8},()=>({n:6,k:0})),dn=String(r.done||''),can=r.phase==='pick'&&mine,mk=Math.max(0,...rows.map(x=>x.k));
  const board=`<div class="board pb">${rows.map((x,i)=>{const open=dn[i]==='1',a=String((r.ans||[])[i]||''),tap=can&&!open;return `<div class="brow ${r.phase==='show'&&r.sel===i?'sel':''} ${open?'fin':''}" style="${tap?'':'cursor:default;'}${r.phase==='pick'&&!tap&&!open?'opacity:.6':''}" ${tap?`onclick="pick2('q',${i})"`:''}><span class="bn">${i+1}</span>${'<span class="cell sp"></span>'.repeat(mk-x.k)}${Array.from({length:x.n},(_,k)=>`<span class="cell ${k==x.k?'key':''} ${open?'on':''}">${open?esc((a[k]||'').toUpperCase()):''}</span>`).join('')}</div>`}).join('')}</div>`;
  if(r.phase==='pick')h=`<div class="big center">${mine?'🎯 Đến lượt tổ bạn! Chạm vào một câu (1–8):':'⏳ Chưa đến lượt – '+esc(tn(r.tid))+' đang chọn'}</div>${board}${mine?`<button class="ok" style="display:block;width:100%;padding:1rem;font-size:1.2rem" onclick="pick2('k')">🔑 Trả lời từ khóa</button>`:''}`;
  else if(r.phase==='show')h=`<div class="big center">${mine?'Câu '+((r.sel||0)+1)+' của tổ bạn!<br>Nhìn lên màn hình và trả lời nhé.':esc(tn(r.tid))+' đang trả lời câu '+((r.sel||0)+1)}</div>${board}`;
  else if(r.phase==='kw')h=`<div class="big center">🔑 ${mine?'Tổ bạn đang đoán từ khóa!':esc(tn(r.tid))+' đang đoán từ khóa'}</div>${board}`;
  else h=`<div class="big center">${r.phase==='end'?'🏁 Chặng 2 đã kết thúc':'Chặng 2 sắp bắt đầu…'}</div>`;
  $('#app').innerHTML=hdr()+`<div style="padding:1rem;max-width:480px;margin:auto">${h}</div>`};
 window.pick2=(act,i)=>{const r=D.state.r2;if(!r||r.phase!=='pick'||r.tid!==id)return;navigator.vibrate?.(60);DB.set(R('pick2'),{tid:id,act,i:i??0,seq:r.seq})};
 const draw=()=>{if(!id)return;if(D.state.shop)return shopView();if(D.state.stage==='r2')return r2View();if(D.state.stage==='r3')return r3View();if(D.state.stage==='end')return waitView('Đang tổng kết…');const w=winner(),mine=w&&w.id===id;if(mine&&!window._wm)confetti(90);window._wm=!!mine;const blk=(D.state.wrong||[]).includes(id),sc=D.state.scores?.[id]||0,cl=cdLeft(),wait=!w&&!blk&&(cl==null||cl>0);clearTimeout(window._ct);if(cl!=null&&cl>0)window._ct=setTimeout(draw,Math.min(cl,200));
  $('#app').innerHTML=`<div class="center"><div class="hd" style="font-size:1.6rem">${esc(tn(id))}</div><div class="score">${sc} điểm</div></div>
  <div class="bellwrap"><button id="bell" class="${w?(mine?'win':'lock'):(blk||wait)?'lock':''}" ${w||blk||wait?'disabled':''}>${blk?'Bạn đã trả lời sai câu này':!w?(cl==null?'⏳ Chờ đọc xong câu hỏi…':cl>0?'<span style="font-size:6rem;line-height:1">'+Math.ceil(cl/1000)+'</span>':'BẤM!'):mine?'🎉 Bạn nhanh nhất!':'Đội '+esc(tn(w.id))+' đã giành quyền bấm chuông trước!'}</button>
  <div class="mut center">${blk?'Nhường tổ khác – chờ câu tiếp theo…':!w?(cl==null?'Nghe câu hỏi, chưa được bấm nhé!':cl>0?'Chuẩn bị… chưa được bấm!':'Bấm thật nhanh!'):mine?'Giơ tay trả lời!':'Chờ Admin mở khóa lượt mới…'}</div></div>`;
  const b=$('#bell');b.onclick=()=>{if(winner()||(D.state.wrong||[]).includes(id)||cdLeft()==null||cdLeft()>0)return;navigator.vibrate?.(80);DB.set(R('presses/'+id),{turn:D.state.turn||0,q:D.state.q||0,t:TS()})}};
 const start=()=>{DB.on(R('ver'),v=>{let o=document.getElementById('oldver');if(!v||v===VER){o&&o.remove();return}if(!o){o=document.createElement('div');o.id='oldver';o.style.cssText='position:fixed;top:0;left:0;right:0;z-index:60;background:#e5566f;color:#fff;padding:.7rem;text-align:center;font-weight:700';o.innerHTML='⚠ Điện thoại đang chạy bản CŨ. <button class="pri" onclick="location.replace(location.pathname+\'?room='+room+'&v=\'+Date.now())">Tải bản mới</button>';document.body.appendChild(o)}});DB.on(R('teams'),v=>{D.teams=v||{};if(id&&(!D.teams[id]||D.teams[id].owner!==DEV)){id=null;join();return}draw()});DB.on(R('state'),v=>{D.state=v||{turn:0,scores:{}};draw()});DB.on(R('presses'),v=>{D.presses=v||{};draw()});DB.on(R('orders'),v=>{D.orders=v||{};draw()})};
 join();
}

/* ===== 7. ADMIN ===== */
const U={tab:'r1',i1:0,rev:0,sel:null,done:Array(8).fill(0),bk:0,lv:'easy',i3:0,cur:null,sign:1,lastW:'',cr:null,hid:1,sw:null};
const TABS=[['r1','Chặng 1'],['r2','Chặng 2'],['r3','Chặng 3'],['end','Tổng kết']];
let tv=null,tl=0;
function T(s){clearInterval(tv);tl=s;tick();tv=setInterval(()=>{tl--;tick();if(tl<=0){clearInterval(tv);beep(300,1)}},1000)}
function tick(){const e2=$('#timer2');if(e2)e2.textContent=tl>0?'⏱ '+tl:'';const e=$('#timer');e.textContent=Math.max(tl,0);e.className=tl>0&&tl<=5?'red':''}
const save=()=>DB.set(R('state'),D.state);
function ptsTo(id,n,sg){D.state.scores=D.state.scores||{};D.state.scores[id]=(D.state.scores[id]||0)+n*(sg||1);U.pop=U.pop||{};U.pop[id]=(U.pop[id]||0)+n*(sg||1);save()}
function pts(n){if(!U.cur)return alert('Hãy bấm chọn một tổ ở hàng "Tổ đang chấm" trước.');ptsTo(U.cur,n,U.sign)}
function newTurn(){D.state.turn=(D.state.turn||0)+1;D.state.q=(D.state.q||0)+1;D.state.wrong=[];U.cur=null;save()}
function reopen(){const w=winner();if(w){D.state.wrong=[...(D.state.wrong||[]),w.id];U.cur=null;save()}}
const blocked=id=>(D.state.wrong||[]).includes(id);
function resetAll(){const b=$('#rbtn'),T0='🔄 Đặt tất cả điểm về 0';
 if(!U.rc){U.rc=1;b.textContent='⚠ Bấm lần nữa để XÁC NHẬN';setTimeout(()=>{U.rc=0;b.textContent=T0},4000);return}
 U.rc=0;b.textContent='✅ Đã đặt lại';setTimeout(()=>b.textContent=T0,2000);
 D.state={turn:(D.state.turn||0)+1,q:(D.state.q||0)+1,scores:{},wrong:[],seq2:D.state.seq2||0,seq3:D.state.seq3||0,stage:U.tab,r2:{phase:'off'},r3:{phase:'off'}};
 save();DB.set(R('orders'),null);DB.set(R('presses'),null);DB.set(R('pick2'),null);DB.set(R('pick3'),null);
 Object.assign(U,{done:Array(8).fill(0),sel:null,ord:null,ord3:null,tp:0,tp3:0,skip:{},msg:'',cur:null,i1:0,bad:[],aw:0,rev:0,u3:{}});WG=mainWheel();wres='';main()}
function kick(id){DB.set(R('teams/'+id),null)}
function startCd(){if(U.tab!=='r1')return;const q=D.state.q||0;D.presses={};DB.set(R('presses'),null);D.state.cd={q,t0:NOW()+400};save();U.lastW='';[400,1400,2400].forEach(d=>setTimeout(()=>beep(660,.15),d));setTimeout(()=>beep(1318,.5),3400);side()}
function press(i){const id=tids()[i];if(U.tab==='r1'&&id&&!winner()&&!blocked(id)&&cdLeft()!=null&&cdLeft()<=0)DB.set(R('presses/'+id),{turn:D.state.turn||0,q:D.state.q||0,t:TS()})}

async function sha(t){try{const b=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(t));return[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')}catch(e){let h=5381;for(const c of t)h=((h<<5)+h+c.charCodeAt(0))|0;return'x'+(h>>>0).toString(16)}}
function admin(){DB.once(R('adminpw'),cur=>{
 if(cur&&sessionStorage.getItem('gs_ok_'+room)===cur)return adminStart();
 const first=!cur;
 $('#app').innerHTML=`<div class="land"><h1>🔐 Admin – Phòng ${room}</h1><p>${first?'Phòng này chưa có mật khẩu. Tạo mật khẩu Admin (ít nhất 4 ký tự):':'Nhập mật khẩu Admin:'}</p><input id="apw" type="password" autocomplete="off" onkeydown="if(event.key==='Enter')apwGo()"><div id="aerr" style="color:var(--red);min-height:1.5em"></div><button class="pri" style="width:100%;font-size:1.2rem" onclick="apwGo()">${first?'Tạo mật khẩu & vào':'Vào'}</button></div>`;
 window.apwGo=async()=>{const v=$('#apw').value;if(first&&v.length<4){$('#aerr').textContent='Mật khẩu cần ít nhất 4 ký tự.';return}const h=await sha(room+':'+v);
  if(first){DB.set(R('adminpw'),h)}else if(h!==cur){$('#aerr').textContent='Sai mật khẩu.';return}
  sessionStorage.setItem('gs_ok_'+room,h);adminStart()}})}
function adminStart(){
 DB.set(R('ver'),VER);
 const link=location.origin+location.pathname+'?room='+room;
 $('#app').innerHTML=`<div id="top"><div id="banner"></div></div><div id="wrap"><main><div id="nav"></div>
 <div id="tm"><span id="timer">0</span>${[15,20,45,60].map(s=>`<button onclick="T(${s})">${s}s</button>`).join('')}<button onclick="clearInterval(tv);tl=0;tick()">Dừng</button></div><div id="view"></div></main>
 <aside><div class="row"><button class="no" onclick="reopen()">❌ Sai → cho tổ khác bấm</button><button class="pri" onclick="newTurn()">🔓 Câu mới – mở cho tất cả (Space)</button></div><div id="side"></div><div class="row"><button id="rbtn" class="no" style="width:100%" onclick="resetAll()">🔄 Đặt tất cả điểm về 0</button></div></aside></div>`;
 DB.on(R('teams'),v=>{D.teams=v||{};side()});
 DB.on(R('state'),v=>{D.state=v||{};D.state.turn=D.state.turn||0;D.state.q=D.state.q||0;D.state.scores=D.state.scores||{};side();if(!U.loaded){U.loaded=1;main()}else if(U.tab==='end')main()});
 DB.on(R('presses'),v=>{D.presses=v||{};side()});
 DB.on(R('orders'),v=>{D.orders=v||{};if(U.tab==='end')main()});
 DB.on(R('pick3'),v=>{const r=D.state.r3;if(!v||!r||r.phase!=='pick'||v.seq!==r.seq||v.tid!==r.tid||!Q.r3[v.lv])return;const L=Q.r3[v.lv];U.u3=U.u3||{};const i=(U.u3[v.lv]||0)%L.length;U.u3[v.lv]=(U.u3[v.lv]||0)+1;U.rev=0;D.state.r3={phase:'show',tid:r.tid,lv:v.lv,i,seq:r.seq};save();if(U.tab==='r3')main()});
 DB.on(R('pick2'),v=>{const r=D.state.r2;if(!v||!r||r.phase!=='pick'||v.seq!==r.seq||v.tid!==r.tid)return;applyPick2(v.act,v.i)});
 addEventListener('keydown',e=>{if(/INPUT|TEXTAREA|SELECT/.test(e.target.tagName))return;if(e.code==='Space'){e.preventDefault();newTurn()}else if(e.code==='Enter'&&e.target.tagName!=='BUTTON'&&U.tab==='r1')startCd();else if(/^[1-9]$/.test(e.key))press(+e.key-1)});
 main();
}
function side(){
 const w=winner(),key=w?w.id+'|'+D.state.q+'|'+(D.state.wrong||[]).length:'',b=$('#banner');if(!b)return;
 if(key!==U.lastW){U.lastW=key;if(w){beep(988,.5);setTimeout(()=>beep(1318,.6),250);U.cur=w.id}}
 const o=order(),used=tids().filter(i=>blocked(i)).map(tn),cl=cdLeft(),WAIT=cl==null?'⏸ Chưa mở chuông – đọc xong câu hỏi rồi bấm "Đã đọc xong"':cl>0?'⏱ Đếm ngược '+Math.ceil(cl/1000)+'…':'Đang chờ bấm chuông… <small>(phím 1-3 = bấm thay tổ)</small>';clearTimeout(U.sT);if(cl!=null&&cl>0)U.sT=setTimeout(side,Math.min(cl,200));
 const inBell=U.tab!=='r2'&&U.tab!=='r3',st=U.tab==='r2'?U.ord?.[U.tp%3]:D.state.r3?.tid,nb='Chặng '+(U.tab==='r2'?2:3)+(st?' · Lượt của <span style="color:var(--yel)">'+esc(tn(st))+'</span>':'');
 b.className=w&&inBell?'hit':'';
 b.innerHTML=inBell?(w?`<span class="ring">🔔</span> ${esc(tn(w.id))} bấm chuông đầu tiên!${o.length>1?`<div style="font-size:1rem;font-weight:400">${o.map((x,i)=>`${i+1}. ${esc(tn(x.id))} (+${((x.t-o[0].t)/1000).toFixed(2)}s)`).join(' &nbsp; ')}</div>`:''}`:WAIT+(used.length?`<div style="font-size:1rem;font-weight:400">Đã trả lời sai (bị khóa câu này): ${used.join(', ')}</div>`:'')):nb;
 const ids=tids().sort((a,b)=>(D.state.scores[b]||0)-(D.state.scores[a]||0));
 $('#side').innerHTML=`<div class="card"><div class="hd" style="font-size:1.4rem">🏆 Bảng xếp hạng</div>${ids.map((id,i)=>`<div class="rank ${U.cur===id?'sel':''}" data-id="${id}" onclick="U.cur='${id}';side()"><span>${D.teams[id]?'🟢':'⚪'}</span><span class="nm">${i==0&&(D.state.scores[id]||0)>0?'👑':i+1+'.'} ${esc(tn(id))}</span><span class="pt">${D.state.scores[id]||0}</span>${D.teams[id]?`<button title="Giải phóng tổ cho thiết bị khác" style="padding:.1em .5em" onclick="event.stopPropagation();kick('${id}')">⏏</button>`:''}</div>`).join('')}
 <details ${U.dt?'open':''} ontoggle="U.dt=this.open" style="margin-top:.6rem"><summary class="mut">Chỉnh điểm thủ công</summary>
 <p class="mut">Bấm tên tổ để chọn. Đang chọn: <b style="color:var(--yel)">${U.cur?esc(tn(U.cur)):'—'}</b></p>
 <div class="row"><button class="${U.sign>0?'ok':'no'}" onclick="U.sign*=-1;side()">${U.sign>0?'CỘNG (+)':'TRỪ (−)'}</button>${[100,200].map(n=>`<button onclick="pts(${n})">${U.sign>0?'+':'−'}${n}</button>`).join('')}</div>
 <div class="row"><input id="cp" type="number" style="width:90px" placeholder="điểm"><button onclick="pts(+$('#cp').value||0)">Áp dụng</button></div></details></div>`;
 Object.entries(U.pop||{}).forEach(([id,n])=>{const r=document.querySelector(`.rank[data-id="${id}"]`);if(!r||!n)return;r.querySelector('.pt').classList.add('pop');const f=document.createElement('span');f.className='fl'+(n<0?' neg':'');f.textContent=(n>0?'+':'−')+Math.abs(n);r.appendChild(f);setTimeout(()=>f.remove(),1400)});U.pop={};
 }
function main(){
 if(U.loaded){let ch=0;const a=D.state.r3?.phase,b=D.state.r2?.phase;
  if(U.tab!=='r3'&&a&&a!=='off'){D.state.r3={phase:'off'};ch=1}
  if(U.tab!=='r2'&&b&&b!=='off'){D.state.r2={phase:'off'};ch=1}
  if(D.state.stage!==U.tab){D.state.stage=U.tab;ch=1}
  if(ch)save()}
 $('#nav').innerHTML=`<nav>${TABS.map(([k,n])=>`<button class="${U.tab===k?'on':''}" onclick="U.tab='${k}';main()">${n}</button>`).join('')}</nav>`;
 $('#view').innerHTML=({r1,r2,r3,end})[U.tab]();
 if(U.loaded&&U.tab==='r2'&&(!D.state.r2||D.state.r2.phase==='off'))startPick2();
 side();
}
const set=(k,v)=>{U[k]=v;main()};


function r1(){const q=Q.r1[U.i1];return `<h2 class="hd">Chặng 1 – Bấm chuông + Vòng quay</h2><div class="mut">Câu ${U.i1+1}/${Q.r1.length}</div>
 <div class="row"><button class="pri" id="cdbtn" style="font-size:1.2rem;padding:.7em 1.3em" onclick="startCd()">🔔 Đã đọc xong – bắt đầu đếm ngược 3s (Enter)</button></div>
 <div class="card"><div class="big">${esc(q.q)}</div><div class="opts">${q.o.map((o,i)=>`<div class="opt ${U.rev&&i==q.a?'ok':''} ${(U.bad||[]).includes(i)?'bad':''}" onclick="pick(${i})"><b>${'ABCD'[i]}</b>${esc(o)}</div>`).join('')}</div></div>
 <div id="r1msg" class="big" style="color:var(--yel);min-height:1.4em"></div>
 <div class="row"><button onclick="revealAns()">👁 Hiện đáp án</button><button onclick="nextQ()">➡️ Câu tiếp</button></div>
 <small class="mut">Chỉ cần bấm vào đáp án tổ trả lời. Đúng → tự quay và cộng điểm cho tổ bấm nhanh nhất hợp lệ. Sai → tổ đó bị khóa, tổ khác được trả lời. Cả 3 tổ sai hoặc quay xong thì tự sang câu tiếp.</small><div id="r1ov" class="ov"><div class="ovin"><button class="ovx" onclick="closeOv()">✖ Đóng</button><div id="timer2" class="big center" style="color:var(--yel);min-height:1.3em"></div><div id="wheelbox">${wheelHTML()}</div><div id="punbox"></div></div></div>`}
function goQ(i){U.i1=i;U.rev=0;U.bad=[];U.aw=0;wres='';WG=mainWheel();newTurn();main()}
function autoNext(ms){const k=U.i1+'|'+D.state.q;setTimeout(()=>{if(U.tab==='r1'&&U.i1+'|'+D.state.q===k)nextQ()},ms)}
function nextQ(){if(U.i1+1<Q.r1.length)return goQ(U.i1+1);if(U.go2)return;U.go2=1;const m=$('#r1msg');if(m)m.textContent='🏁 Hết câu hỏi Chặng 1 – chuyển sang Chặng 2…';setTimeout(()=>{U.go2=0;if(U.tab==='r1')toR2()},2500)}
function toR2(){U.tab='r2';U.ord=null;U.done=Array(8).fill(0);U.skip={};U.msg='';U.sel=null;D.state.r2={phase:'off'};main()}
function revealAns(){U.rev=1;document.querySelectorAll('.opt')[Q.r1[U.i1].a]?.classList.add('ok')}
function pick(i){const q=Q.r1[U.i1],w=winner(),m=$('#r1msg');if(U.aw)return;
 if(!w){m.textContent='⏳ Chưa có tổ nào bấm chuông hợp lệ.';return}
 const el=document.querySelectorAll('.opt')[i];
 if(i===q.a){U.aw=1;U.rev=1;el.classList.add('ok');m.textContent=`✅ ${tn(w.id)} trả lời đúng! Đang quay…`;chime();spin(w.id)}
 else{if((U.bad||[]).includes(i))return;U.bad=[...(U.bad||[]),i];el.classList.add('bad');buzz();
  D.state.wrong=[...(D.state.wrong||[]),w.id];save();
  if(D.state.wrong.length>=3){U.aw=1;revealAns();m.textContent='❌ Cả 3 tổ đều sai – chuyển sang câu tiếp…';autoNext(3500)}
  else m.textContent=`❌ ${tn(w.id)} sai – bị khóa câu này. Chờ tổ khác bấm chuông.`}}

const W1=[100,200,300,150,250,'🔁 +100 & quay lại','😈 Hình phạt','😈 Hình phạt'],W1C=['#ffd166','#06d6a0','#8ecae6','#fff8e7','#f4a261','#b8f2e6','#ef476f','#ef476f'];
const PUN=['🥤 Xếp cốc giấy','🐾 Miêu tả sinh vật','🎨 Đọc màu chữ'],PUNC=['#f4a261','#8ecae6','#cdb4db'];
const mainWheel=()=>({segs:W1,cols:W1C,rot:0});let WG=mainWheel(),wres='';
function wheelHTML(){const n=WG.segs.length,a=360/n;return `<div class="wheelwrap"><div class="ptr">▼</div><div id="wheel" style="transform:rotate(${WG.rot}deg);background:conic-gradient(${WG.cols.map((c,i)=>`${c} ${i*a}deg ${(i+1)*a}deg`).join(',')})">${WG.segs.map((t,i)=>`<span style="transform:translate(-50%,-50%) rotate(${i*a+a/2}deg) translateY(-105px)">${t}</span>`).join('')}</div></div><div id="wres" class="center big" style="color:var(--yel)">${wres}</div>`}
function closeOv(){$('#r1ov')?.classList.remove('show')}
function spin(tid){$('#r1ov')?.classList.add('show');const n=WG.segs.length,a=360/n,i=Math.floor(Math.random()*n),wl=$('#wheel');
 WG.rot+=1800+((((360-(i+.5)*a-WG.rot%360)%360)+360)%360);wres='';
 if(wl){void wl.offsetWidth;wl.style.transform=`rotate(${WG.rot}deg)`;$('#wres').textContent=''}ticks();
 setTimeout(()=>spinDone(tid,i),4100)}
function spinDone(tid,i){const pun=WG.segs===PUN,v=WG.segs[i];let t;
 if(pun){t=`😈 ${tn(tid)} nhận hình phạt: ${v}`;startPun(i,tid)}
 else if(typeof v==='number'){if(v){ptsTo(tid,v);confetti(v>=250?170:100)}t=v?`+${v} điểm cho ${tn(tid)}!`:'Không được điểm 😅';autoNext(4000)}
 else if(i===5){ptsTo(tid,100);confetti(70);t=`+100 điểm cho ${tn(tid)} – quay lại!`;setTimeout(()=>spin(tid),1800)}
 else{t=`😈 ${tn(tid)} dính HÌNH PHẠT! Quay hình phạt lần 2…`;setTimeout(()=>{WG={segs:PUN,cols:PUNC,rot:0};const b=$('#wheelbox');if(b)b.innerHTML=wheelHTML();setTimeout(()=>spin(tid),700)},1800)}
 wres=t;const e=$('#wres');if(e)e.textContent=t;beep(pun||i>5?300:1046,.5)}
function startPun(i,tid){U.pa=0;let h=`<div class="card"><div class="hd" style="font-size:1.6rem">😈 Hình phạt của ${esc(tn(tid))}: ${PUN[i]}</div>`;
 if(i===0)h+=`<p class="big">Xếp càng nhiều cốc đứng vững càng tốt. Cốc đổ hoặc hết 15 giây thì dừng.</p><button class="pri" onclick="T(15)">▶ Bắt đầu 15s</button>`;
 if(i===1){U.cr=CRE[Math.floor(Math.random()*CRE.length)];U.hid=1;h+=`<p class="big">Miêu tả 1 sinh vật gần gũi cho tổ đoán (60 giây). Chỉ được chốt đáp án 1 lần.</p><div class="big" id="crbox" style="color:var(--yel)">••••••</div><div class="row"><button onclick="crToggle()">👁 Hiện / Ẩn (cho người làm đề)</button><button class="pri" onclick="T(60)">▶ Bắt đầu 60s</button></div>`}
 if(i===2)h+=`<p class="big">Đọc đúng MÀU của chữ, không đọc mặt chữ!</p><div id="stroop" class="stroop"></div><div class="row"><button class="pri" onclick="stroopNext()">Từ tiếp</button><button id="sauto" onclick="stroopAuto()">▶ Tự chạy (2s)</button><button onclick="T(30)">⏱ 30s</button></div>`;
 h+=`<div class="row"><b>Thưởng nếu làm được:</b>${[200,100,50,0].map(n=>`<button class="${n?'ok':'no'}" onclick="punPay('${tid}',${n})">${n?'+'+n:'Không được'}</button>`).join('')}</div><div id="punmsg" class="big" style="color:var(--mint)"></div></div>`;
 $('#punbox').innerHTML=h;if(i===2)stroopNext()}
function crToggle(){U.hid=!U.hid;$('#crbox').textContent=U.hid?'••••••':U.cr}
function punPay(tid,n){if(U.pa)return;U.pa=1;if(n){ptsTo(tid,n);confetti(80)}$('#punmsg').textContent=n?`+${n} điểm cho ${tn(tid)}`:'Không được thưởng lần này';autoNext(3500)}

const ord2=desc=>tids().sort((a,b)=>desc?(D.state.scores[b]||0)-(D.state.scores[a]||0)||a.localeCompare(b):(D.state.scores[a]||0)-(D.state.scores[b]||0)||a.localeCompare(b));
function r2(){const h=r2raw();U.fresh=null;return h}
function r2raw(){if(!U.ord){U.ord=ord2(1);U.tp=0;U.skip={};U.m2='q'}
 const n=U.ord.length,tid=U.ord[U.tp%n],ph=D.state.r2?.phase,q=Q.r2[U.sel],k0=c=>Math.max(0,c.a.toUpperCase().indexOf(c.l)),mk=Math.max(...Q.r2.map(k0));
 return `<h2 class="hd">Chặng 2 – Từ khóa bí mật</h2>
 <div class="card"><div class="row"><span class="mut">Thứ tự lượt (điểm cao → thấp):</span>${U.ord.map((id,i)=>`<span style="font-weight:700;${i==U.tp%n?'color:var(--yel)':'opacity:.5'}">${i==U.tp%n?'👉 ':''}${tn(id)} (${D.state.scores[id]||0}đ)</span>`).join(' → ')}<button onclick="U.ord=null;main()">🔄 Xếp lại theo điểm</button></div>
 <div class="big">Lượt của: <span style="color:var(--yel)">${tn(tid)}</span></div>
 <div class="row"><span class="mut">${ph==='pick'?'📱 Đang chờ '+tn(tid)+' chọn câu trên điện thoại…':ph==='kw'?'🔑 '+tn(tid)+' đang đoán từ khóa':''}</span>${ph==='pick'?`<button onclick="applyPick2('k')">🔑 Từ khóa (chọn thay)</button>`:''}</div>
 <div class="big" style="color:var(--red)">${U.msg||''}</div></div>
 <div class="board">${Q.r2.map((c,i)=>{const open=U.done[i];return `<div class="brow ${U.sel===i?'sel':''} ${open?'fin':''}" onclick="selRow(${i})"><span class="bn">${i+1}</span>${'<span class="cell sp"></span>'.repeat(mk-k0(c))}${[...c.a].map((ch,k)=>`<span class="cell ${k==k0(c)?'key':''} ${open?'on':''} ${open&&(U.fresh===i||U.fresh==='all')?'flip':''}" style="--d:${k*90}ms">${open?esc(ch.toUpperCase()):''}</span>`).join('')}</div>`}).join('')}</div>
 ${U.m2=='q'?(q?`<div class="card"><small class="mut">Câu ${U.sel+1} ${U.bk?'(câu dự phòng)':''}</small><div class="big">${esc(U.bk?q.b:q.q)}</div>${U.rev?`<div class="big" style="color:var(--mint)">→ ${esc(U.bk?q.ba:q.a)}</div>`:''}
 <div class="row"><button class="ok" onclick="r2ok('${tid}')">✅ Đúng +100 cho ${tn(tid)} (mở hàng)</button><button class="no" onclick="U.msg='❌ '+tn('${tid}')+' trả lời sai – nhường lượt.';nextTurn()">❌ Sai → nhường lượt</button>${U.bk||!q.b?'':`<button onclick="set('bk',1)">🔁 Câu dự phòng</button>`}<button onclick="set('rev',!U.rev)">👁 Đáp án</button></div></div>`:'<p class="mut">⏳ Chờ tổ chọn câu trên điện thoại…</p>'):
 `<div class="card"><div class="big">🔑 ${tn(tid)} trả lời từ khóa (hàng chữ vàng ghép thành cột từ khóa)</div><div class="row"><button class="ok" onclick="kwOk('${tid}')">✅ Đoán đúng +800</button><button class="no" onclick="kwBad('${tid}')">❌ Đoán sai: 0đ, mất lượt kế tiếp</button><button onclick="set('kwv',!U.kwv)">👁 Xem từ khóa (Admin)</button></div>${U.kwv?`<div class="big" style="color:var(--yel)">${Q.r2.map(c=>c.l).join('')}</div>`:''}${(Q.kw||[]).map((k,j)=>`<div class="card"><small class="mut">Câu phụ ${j+1}</small><div class="big">${esc(k.q)}</div>${U.kwv?`<div class="big" style="color:var(--mint);margin-top:.6rem">→ ${esc(k.a)}</div>`:''}</div>`).join('')}</div>`}`}
function applyPick2(act,i){const r=D.state.r2;if(!r||r.phase!=='pick')return;
 if(act==='q'){if(U.done[i])return;U.m2='q';U.sel=i;U.bk=0;U.rev=0;U.msg='';D.state.r2={...r,phase:'show',sel:i}}
 else{U.m2='k';U.sel=null;U.msg='';D.state.r2={...r,phase:'kw'}}
 save();if(U.tab==='r2')main()}
function startPick2(){if(!U.ord)return;const tid=U.ord[U.tp%U.ord.length],seq=(D.state.seq2||0)+1;D.state.seq2=seq;const k0=c=>Math.max(0,c.a.toUpperCase().indexOf(c.l));D.state.r2={phase:'pick',tid,seq,done:U.done.join(''),rows:Q.r2.map(c=>({n:c.a.length,k:k0(c)})),ans:Q.r2.map((c,i)=>U.done[i]?c.a:'')};save();DB.set(R('pick2'),null);if(U.tab==='r2')main()}
function selRow(i){if(D.state.r2?.phase!=='pick'||U.done[i])return;applyPick2('q',i)}
function nextTurn(){const n=U.ord.length;for(let k=0;k<n+1;k++){U.tp++;const id=U.ord[U.tp%n];if(U.skip[id]){U.skip[id]=0;if(!U.msg2)U.msg2=tn(id)+' bị mất lượt này.';continue}break}U.sel=null;U.bk=0;U.rev=0;U.m2='q';if(U.msg2){U.msg=(U.msg||'')+' '+U.msg2;U.msg2=''}startPick2()}
function r2ok(tid){ptsTo(tid,100);U.fresh=U.sel;U.done[U.sel]=1;chime();U.msg='';beep(1046,.4);nextTurn()}
function kwOk(tid){ptsTo(tid,800);U.fresh='all';confetti(240);chime();U.done=U.done.map(()=>1);U.msg='🎉 '+tn(tid)+' đoán đúng từ khóa! +800';U.m2='q';beep(1318,.8);D.state.r2={phase:'end',tid:D.state.r2?.tid,seq:D.state.r2?.seq||0,done:'11111111'};save();main()}
function kwBad(tid){U.skip[tid]=1;U.msg='❌ '+tn(tid)+' đoán sai từ khóa – mất lượt kế tiếp.';beep(200,.8);nextTurn()}

function r3(){if(!U.ord3){U.ord3=ord2();U.tp3=0}
 const n=U.ord3.length,r=D.state.r3||{},tid=U.ord3[U.tp3%n];let b;
 if(r.phase==='show'){const q=Q.r3[r.lv][r.i];b=`<div class="card"><small class="mut">${LVN[r.lv]} · +${PTS[r.lv]} điểm · ${tn(r.tid)}</small><div class="big">${esc(q.q)}</div>${U.rev?`<div class="big" style="color:var(--mint);margin-top:1rem">→ ${esc(q.a)}</div>`:''}</div>
  <div class="row"><button class="ok" onclick="r3ok()">✅ Đúng +${PTS[r.lv]} cho ${tn(r.tid)}</button><button class="no" onclick="r3bad()">❌ Sai / hết giờ</button><button onclick="set('rev',!U.rev)">👁 Đáp án</button><button onclick="T(45)">⏱ 45s</button><button onclick="T(60)">⏱ 60s</button></div>`}
 else if(r.phase==='pick')b=`<div class="card center"><div class="big">📱 ${tn(r.tid)} đang chọn độ khó trên điện thoại…</div><div class="row" style="justify-content:center"><small class="mut">Dự phòng, chọn thay:</small>${['easy','mid','hard'].map(k=>`<button onclick="adminPick3('${k}')">${LVN[k]}</button>`).join('')}</div></div>`;
 else b=`<div class="row"><button class="pri" style="font-size:1.2rem" onclick="startPick3()">▶ Bắt đầu: ${tn(tid)} chọn độ khó</button></div>`;
 return `<h2 class="hd">Chặng 3 – Chọn độ khó</h2><div class="row"><span class="mut">Thứ tự lượt (điểm thấp → cao):</span>${U.ord3.map((id,i)=>`<span style="font-weight:700;${i==U.tp3%n?'color:var(--yel)':'opacity:.5'}">${tn(id)}</span>`).join(' → ')}<button onclick="U.ord3=null;main()">🔄 Xếp lại</button></div>${b}`}
function startPick3(){const tid=U.ord3[U.tp3%U.ord3.length],seq=(D.state.seq3||0)+1;D.state.seq3=seq;D.state.r3={phase:'pick',tid,seq};save();DB.set(R('pick3'),null);main()}
function adminPick3(lv){const r=D.state.r3;DB.set(R('pick3'),{tid:r.tid,lv,seq:r.seq})}
function r3next(){U.tp3++;U.rev=0;startPick3()}
function r3ok(){const r=D.state.r3;ptsTo(r.tid,PTS[r.lv]);chime();confetti(100);r3next()}
function r3bad(){buzz();r3next()}
const CRE=['Cat','Elephant','Butterfly','Dog','Frog','Monkey','Duck','Snake','Spider','Fish','Rabbit','Bird'],SC=[['RED','#e11d48'],['BLUE','#2563eb'],['GREEN','#16a34a'],['YELLOW','#facc15'],['ORANGE','#f97316'],['PURPLE','#9333ea']];let auto=null;
function stroopNext(){const e=$('#stroop');if(!e){clearInterval(auto);auto=null;return}const w=SC[Math.floor(Math.random()*6)];let c;do{c=SC[Math.floor(Math.random()*6)]}while(c===w);e.textContent=w[0];e.style.color=c[1]}
function stroopAuto(){const b=$('#sauto');if(auto){clearInterval(auto);auto=null;b.textContent='▶ Tự chạy (2s)'}else{auto=setInterval(stroopNext,2000);b.textContent='⏹ Dừng'}}

function end(){const ids=tids().sort((a,b)=>(D.state.scores[b]||0)-(D.state.scores[a]||0));
 return `<h2 class="hd">Tổng kết</h2>
 <div class="row"><button class="${D.state.shop?'no':'pri'}" style="font-size:1.1rem" onclick="D.state.shop=!D.state.shop;save();main()">${D.state.shop?'⏹ Đóng cửa hàng':'🛍️ Mở cửa hàng trên điện thoại người chơi'}</button></div>
 <p class="mut">Khi mở, điện thoại các tổ hiện số điểm và các món để mua. Khi đóng, quay lại nút chuông.</p>
 ${ids.map((id,i)=>{const o=D.orders?.[id]||{},sc=D.state.scores[id]||0,sp=o.spent||0;return `<div class="card"><div class="big">${i==0&&sc>0?'👑':i+1+'.'} ${esc(tn(id))} — ${sc} điểm</div><div class="mut">Đã dùng ${sp} · Còn ${sc-sp}</div><div class="big">${Object.entries(o.items||{}).map(([k,c])=>{const it=SHOP.find(x=>x.id===k);return it?it.e+' '+it.n+' ×'+c:''}).join(' · ')||'<span class="mut">Chưa mua gì</span>'}</div></div>`}).join('')}
 <div class="row"><button class="no" onclick="if(confirm('Xóa toàn bộ đơn mua?'))DB.set(R('orders'),null)">Xóa đơn mua</button><button class="no" onclick="if(confirm('Đặt lại toàn bộ điểm về 0?')){D.state.scores={};save()}">Reset điểm</button></div>`}

/* ===== 8. KHỞI ĐỘNG ===== */
if(!room)landing();else if(role==='admin')admin();else player();
if(room)useFB?fdb.ref('.info/connected').on('value',x=>net('Phòng '+room+' · '+(x.val()?'🟢 Online – đã kết nối Firebase':'🔴 Chưa kết nối Firebase'+(FIREBASE_CONFIG.databaseURL?'':' – config THIẾU databaseURL')))):net('Phòng '+room+' · 🟡 OFFLINE – chưa nối Firebase, máy khác sẽ KHÔNG kết nối được');
</script>
</body></html>
ndex (12).html…]()
