<!doctype html><html lang="vi"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Thiệp Giáng Sinh</title>
<meta name="claude:search" content="Thiệp chúc mừng Giáng sinh hoạt hình: cây thông tự vẽ, lá thư gõ chữ, ảnh và lời chúc bay. Người dùng nhập tên, lời chúc, chọn ảnh rồi mở thiệp.">
<link href="https://fonts.googleapis.com/css2?family=Lobster&family=Dancing+Script:wght@600&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0}
html,body{height:100%}
body{background:#4d0210;color:#fff;font:600 19px "Dancing Script",cursive;overflow:hidden;display:flex;justify-content:center}
#app{position:relative;width:100%;max-width:440px;height:100%;overflow:hidden;background:radial-gradient(circle at 50% 30%,#f0203c,#a90720 55%,#5c0313)}
.deco{position:absolute;left:0;right:0;text-align:center;white-space:nowrap;pointer-events:none;z-index:3}
.top{top:env(safe-area-inset-top,0px);font-size:26px}
.bot{bottom:env(safe-area-inset-bottom,0px);display:flex;justify-content:space-between;align-items:end;padding:0 14px;font-size:92px;line-height:1.1;filter:drop-shadow(0 6px 4px #0006)}
.bot small{font-size:30px}
.scene{position:absolute;inset:40px 20px 130px;display:none;flex-direction:column;align-items:center;justify-content:center;text-align:center;z-index:2}
.on{display:flex}
h1{font:400 clamp(48px,15vw,68px)/1.15 Lobster,cursive;text-shadow:0 3px 0 #9fd4ff,0 6px 14px #0008;animation:pop .9s cubic-bezier(.2,1.6,.4,1) both}
@keyframes pop{from{transform:scale(.2);opacity:0}}
svg{width:75%;fill:none;stroke:#fff;stroke-width:2.5;stroke-linecap:round;filter:drop-shadow(0 0 6px #fff)}
path{stroke-dasharray:1;stroke-dashoffset:1;animation:draw 3s forwards}
@keyframes draw{to{stroke-dashoffset:0}}
input,textarea{width:100%;font:16px system-ui,sans-serif;padding:10px;border:0;border-radius:8px;margin-top:4px;background:#fff;color:#300}
label{width:100%;text-align:left;margin-top:10px}
button{font:400 22px Lobster,cursive;background:#ffd45c;color:#6b0014;border:0;border-radius:99px;padding:10px 30px;margin-top:16px;cursor:pointer}
#card{width:100%;height:100%;padding:28px 22px;text-align:left;background:#d90f26;border:3px double #ffd9a0;border-radius:6px 16px 16px 6px;box-shadow:-10px 0 0 #8d0618,0 14px 30px #0008;overflow:auto;transform-origin:left;animation:open 1.2s both}
@keyframes open{from{transform:perspective(900px) rotateY(-85deg)}}
#letter{white-space:pre-wrap;line-height:1.7;font-size:21px}
#card div{text-align:right;font-size:64px}
.fly{position:absolute;white-space:nowrap;top:0;animation:fall linear infinite;text-shadow:0 2px 6px #0007;z-index:1}
img.fly{width:78px;height:104px;object-fit:cover;border:3px solid #fff;z-index:2;cursor:pointer}
@keyframes fall{from{transform:translateY(-140px)}to{transform:translateY(105vh)}}
#zoom{position:absolute;inset:0;background:#000c;display:none;place-items:center;z-index:9}
#zoom img{max-width:88%;max-height:75vh;border:6px solid #fff}
@media(prefers-reduced-motion:reduce){h1,#card{animation:none}}
#form{inset:56px 20px 120px;justify-content:safe center;overflow-y:auto}#form>*{flex:none}
@media(max-height:700px){.bot{font-size:56px}#form{bottom:80px}}
</style></head><body><main id="app">
<div class="deco top">🌿🔔🌿🎁🌿🔴🌿🔔🌿🎁🌿</div>
<section class="scene on" id="form">
<h1 style="font-size:40px">Làm thiệp Noel</h1>
<label>Gửi đến<input id="to" value="Em yêu"></label>
<label>Lời chúc<textarea id="msg" rows="4">Giáng sinh an lành! Chúc em có một mùa Giáng sinh thật ấm áp, ngày càng vui vẻ và xinh đẹp. Mong rằng những mùa Giáng sinh sau mình vẫn có nhau.</textarea></label>
<label>Người gửi<input id="from" value="Anh"></label>
<label>Ảnh kỷ niệm (tối đa 6)<input id="pics" type="file" accept="image/*" multiple></label>
<button id="go">Mở thiệp</button>
</section>
<section class="scene" id="tree"><svg viewBox="0 0 200 240"><path pathLength="1" d="M20 200Q90 230 175 195Q130 205 100 190L175 180L125 130L155 132L112 80L135 82L100 30L65 82L88 80L45 132L75 130L25 180L100 190"/><path pathLength="1" d="M100 6l5 11 12 2-9 8 2 12-10-6-10 6 2-12-9-8 12-2z"/></svg></section>
<section class="scene" id="title"></section>
<section class="scene" id="mail"><article id="card"><p id="letter"></p><div>🎄</div></article><button id="next" hidden>Xem điều bất ngờ</button></section>
<div class="deco bot"><span>🎅</span><small>🎁🔴🎁🔔</small><span>⛄</span></div>
<div id="zoom"><img alt="Ảnh phóng to"></div>
</main>
<script>
const $=s=>document.querySelector(s),wait=ms=>new Promise(r=>setTimeout(r,ms));
const show=id=>document.querySelectorAll('.scene').forEach(e=>e.classList.toggle('on',e.id===id));
let photos=[];
$('#pics').onchange=e=>photos=[...e.target.files].slice(0,6).map(f=>URL.createObjectURL(f));
function music(){ // Jingle Bells (giai điệu công cộng)
 const a=new (window.AudioContext||window.webkitAudioContext)(),n={C:262,D:294,E:330,F:349,G:392};
 const s='E E E2 E E E2 E G C D E4 F F F F F E E E E D D E D2 G2'.split(' ');
 (function play(){let t=a.currentTime+.1;for(const x of s){const d=(+x[1]||1)*.25,o=a.createOscillator(),g=a.createGain();o.type='triangle';o.frequency.value=n[x[0]]*2;g.gain.setValueAtTime(.12,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g).connect(a.destination);o.start(t);o.stop(t+d);t+=d}setTimeout(play,(t-a.currentTime+1)*1000)})();
}
function rain(){
 const words=['Giáng sinh vui vẻ','Merry Christmas','Giáng sinh an lành',$('#to').value,'❄','❄','🎁'];
 const add=(el,i,total)=>{el.classList.add('fly');const dur=7+Math.random()*6;el.style.left=Math.random()*75+'%';el.style.animationDuration=dur+'s';el.style.animationDelay=-(i/total)*dur+'s';$('#app').append(el)};
 for(let i=0;i<30;i++){const p=document.createElement('span');p.textContent=words[i%words.length];p.style.fontSize=14+Math.random()*16+'px';add(p,i,30)}
 const list=photos.length?[...photos,...photos].slice(0,8):[];
 list.forEach((u,i)=>{const im=new Image();im.src=u;im.alt='Ảnh kỷ niệm';im.onclick=()=>{$('#zoom img').src=u;$('#zoom').style.display='grid'};add(im,i,list.length)});
}
$('#zoom').onclick=e=>e.currentTarget.style.display='none';
$('#go').onclick=async()=>{
 try{music()}catch(e){}
 show('tree');await wait(3600);
 show('title');$('#title').innerHTML='<h1>Merry</h1>';await wait(1100);
 $('#title').innerHTML='<h1>🍭 Merry<br>Christmas 🎅</h1><p style="font-size:40px">🎄🔔⛄</p>';await wait(2800);
 show('mail');await wait(1300);
 const text=`Gửi ${$('#to').value},\n\n${$('#msg').value}\n\n${$('#from').value}`;
 for(const c of text){$('#letter').textContent+=c;$('#card').scrollTop=9999;await wait(45)}
 $('#next').hidden=false;
};
$('#next').onclick=()=>{show('');rain()};
</script></body></html>
