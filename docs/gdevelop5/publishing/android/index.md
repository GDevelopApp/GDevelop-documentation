!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>FROSTFALL — Battle Royale</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#071522;color:#eaf7ff;font-family:system-ui,Arial}
canvas{display:block;width:100%;height:100%;touch-action:none}
#menu,#settings,#lobby{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;flex-direction:column;background:linear-gradient(180deg,#06172788,#061727dd),radial-gradient(ellipse at 50% 30%,#bceaff,#16466a 55%,#071522);z-index:5;text-align:center}
h1{font-size:clamp(42px,10vw,88px);letter-spacing:.12em;margin:0;text-shadow:0 5px 25px #64d8ff;font-weight:950}
.sub{letter-spacing:.35em;color:#a9d9ed;margin:8px 0 34px;font-size:12px}
button{border:1px solid #bdeeff;background:linear-gradient(135deg,#dff8ff,#5cb9dc);color:#062238;font-weight:900;letter-spacing:.08em;padding:14px 32px;border-radius:9px;margin:7px;min-width:180px;box-shadow:0 5px 20px #36b9e855}
button.secondary{background:#0d2b43;color:#dff8ff;border-color:#4b9abd}
.panel{background:#08243bd9;border:1px solid #7cc9e966;padding:24px;border-radius:14px;max-width:90vw}
#hud{position:fixed;inset:0;pointer-events:none;display:none}
.hudbox{position:absolute;background:#061b2dcc;border:1px solid #a4e6ff55;border-radius:8px;padding:8px 12px;font-size:13px;text-shadow:0 1px 3px #000}
#stats{left:12px;top:12px}#weapon{right:12px;top:12px;text-align:right}#hint{left:50%;top:12px;transform:translateX(-50%);text-align:center}
#cross{position:absolute;left:50%;top:50%;font-size:24px;transform:translate(-50%,-50%);color:#fff;text-shadow:0 0 6px #000}
#feed{right:12px;top:88px;text-align:right}
#controls{position:absolute;inset:0;pointer-events:none}
.touch{pointer-events:auto;position:absolute;border-radius:50%;width:58px;height:58px;min-width:0;padding:0;margin:0;background:#092b45aa;border:1px solid #b8edff;color:white;font-size:11px}
#stick{left:24px;bottom:35px;width:118px;height:118px;border-radius:50%;background:#d9f5ff22;border:1px solid #bcecff66;position:absolute;pointer-events:auto}
#nub{position:absolute;left:36px;top:36px;width:46px;height:46px;border-radius:50%;background:#bdeeff99}
#fire{right:24px;bottom:52px;width:76px;height:76px;background:#d34a4acc;color:white}
#jump{right:112px;bottom:42px}#reload{right:25px;bottom:142px}#crouch{right:112px;bottom:116px}#pick{left:150px;bottom:42px}#sprint{left:150px;bottom:112px}
#startmsg{position:fixed;bottom:12px;left:50%;transform:translateX(-50%);color:#d8f3ff88;font-size:11px;z-index:6}
.hide{display:none!important}
</style></head>
<body>
<canvas id="game"></canvas>
<div id="menu"><h1>FROSTFALL</h1><div class="sub">WINTER SURVIVAL • BATTLE ROYALE</div><button id="play">JOGAR</button><button class="secondary" id="settingsBtn">CONFIGURAÇÕES</button><div style="font-size:12px;color:#b8d9e8;margin-top:22px">Sobreviva ao frio. Seja o último de pé.</div></div>
<div id="settings" class="hide"><div class="panel"><h2>CONFIGURAÇÕES</h2><p>Qualidade visual: <select id="quality"><option>Alta</option><option>Média</option><option>Baixa</option></select></p><p><label><input type="checkbox" id="sound" checked> Efeitos sonoros</label></p><button id="back">VOLTAR</button></div></div>
<div id="lobby" class="hide"><div class="panel"><h2>LOBBY DE OPERAÇÕES</h2><p>Você está na fila solo. Convide amigos compartilhando o link do jogo hospedado.</p><p>Grupo: <b>1 / 4</b> • Modo: Sobrevivência solo</p><button id="drop">INICIAR PARTIDA</button><button class="secondary" id="lobbyBack">VOLTAR</button></div></div>
<div id="hud"><div id="stats" class="hudbox">♥ <span id="hp">100</span>　🛡 <span id="armor">0</span><br>☠ Kills: <span id="kills">0</span>　♙ <span id="players">12</span></div><div id="weapon" class="hudbox">🔫 <span id="wname">PISTOLA</span><br><span id="ammo">12 / 48</span></div><div id="hint" class="hudbox">WASD mover • Shift correr • Espaço pular • E pegar • R recarregar</div><div id="cross">+</div><div id="feed" class="hudbox">ZONA SEGURA: <span id="zone">120</span>s</div>
<div id="controls"><div id="stick"><div id="nub"></div></div><button class="touch" id="fire">ATIRAR</button><button class="touch" id="jump">PULAR</button><button class="touch" id="reload">REC.</button><button class="touch" id="crouch">AGACHAR</button><button class="touch" id="pick">PEGAR</button><button class="touch" id="sprint">CORRER</button></div></div>
<div id="startmsg">DEMO JOGÁVEL • PC E CELULAR</div>
<script>
(()=>{
const c=document.querySelector('canvas'),ctx=c.getContext('2d');let W,H,scale=1;
function resize(){W=c.width=innerWidth*devicePixelRatio;H=c.height=innerHeight*devicePixelRatio;scale=devicePixelRatio}addEventListener('resize',resize);resize();
const $=id=>document.getElementById(id);let state='menu',keys={},player,loot=[],bots=[],bullets=[],particles=[],zoneR=1450,zoneT=120,kills=0,elapsed=0,cam={x:0,y:0},last=0,fireHeld=false,moveTouch={x:0,y:0},audioCtx;
const weapons=[
{name:'PISTOLA',icon:'🔫',dmg:24,mag:12,ammo:48,reload:1.1,rate:260,recoil:2.1,spread:.06},
{name:'REVÓLVER',icon:'🔫',dmg:46,mag:6,ammo:30,reload:1.5,rate:520,recoil:4,spread:.035},
{name:'METRALHADORA',icon:'💥',dmg:13,mag:32,ammo:128,reload:1.7,rate:90,recoil:3.2,spread:.12},
{name:'ESPINGARDA',icon:'💣',dmg:12,mag:5,ammo:25,reload:1.8,rate:720,recoil:7,spread:.28,pellets:7},
{name:'RIFLE',icon:'🎯',dmg:32,mag:24,ammo:96,reload:1.8,rate:180,recoil:2.5,spread:.045},
{name:'SNIPER',icon:'🔭',dmg:92,mag:5,ammo:20,reload:2.2,rate:950,recoil:8,spread:.008}
];
let wi=0;
function sound(freq=170,dur=.07){if(!$('sound').checked)return;try{audioCtx=audioCtx||new AudioContext();let o=audioCtx.createOscillator(),g=audioCtx.createGain();o.type='square';o.frequency.value=freq;g.gain.value=.035;o.connect(g);g.connect(audioCtx.destination);o.start();g.gain.exponentialRampToValueAtTime(.001,audioCtx.currentTime+dur);o.stop(audioCtx.currentTime+dur)}catch(e){}}
function rnd(a,b){return a+Math.random()*(b-a)}function dist(a,b){return Math.hypot(a.x-b.x,a.y-b.y)}
function newGame(){player={x:0,y:0,angle:0,hp:100,armor:0,ammo:weapons.map(w=>w.mag),reserve:weapons.map(w=>w.ammo),speed:190,z:0,vz:0,ground:true,crouch:false,down:false,shootAt:0,reloadAt:0};wi=0;kills=0;elapsed=0;zoneR=1450;zoneT=120;loot=[];bots=[];bullets=[];particles=[];
for(let i=0;i<75;i++){let x=rnd(-1450,1450),y=rnd(-1450,1450);loot.push({x,y,type:['ammo','armor','helmet','med','bandage','weapon'][Math.floor(Math.random()*6)],weapon:Math.floor(rnd(0,6)),taken:false})}
for(let i=0;i<11;i++)bots.push({x:rnd(-1250,1250),y:rnd(-1250,1250),hp:100,angle:0,at:rnd(0,3),alive:true,armor:Math.random()<.4?25:0});
$('menu').classList.add('hide');$('lobby').classList.add('hide');$('hud').style.display='block';state='play';updateHud()}
function updateHud(){$('hp').textContent=Math.max(0,Math.ceil(player.hp));$('armor').textContent=player.armor;$('kills').textContent=kills;$('players').textContent=1+bots.filter(b=>b.alive).length;$('wname').textContent=weapons[wi].name;$('ammo').textContent=player.ammo[wi]+' / '+player.reserve[wi];$('zone').textContent=Math.max(0,Math.ceil(zoneT))}
function worldToScreen(x,y){return{x:W/2+(x-cam.x),y:H/2+(y-cam.y)}}
function draw(){ctx.setTransform(1,0,0,1,0,0);ctx.fillStyle='#d9eff8';ctx.fillRect(0,0,W,H);let tile=100*scale,ox=((W/2-cam.x*scale)%tile),oy=((H/2-cam.y*scale)%tile);
ctx.strokeStyle='#c3e0eb';ctx.lineWidth=1;for(let x=ox;x<W;x+=tile){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,H);ctx.stroke()}for(let y=oy;y<H;y+=tile){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(W,y);ctx.stroke()}
function circle(x,y,r,col){let p=worldToScreen(x,y);ctx.fillStyle=col;ctx.beginPath();ctx.arc(p.x,p.y,r*scale,0,Math.PI*2);ctx.fill()}
function rect(x,y,w,h,col){let p=worldToScreen(x,y);ctx.fillStyle=col;ctx.fillRect(p.x-w*scale/2,p.y-h*scale/2,w*scale,h*scale)}
// Roads and frozen lake
rect(0,0,3600,105,'#8baebc');rect(-420,260,130,330,'#8baebc');circle(720,-650,320,'#91cde2');circle(720,-650,270,'#b7e7f3');
for(let i=0;i<36;i++){let x=(i%6)*460-1150,y=Math.floor(i/6)*470-1100;rect(x,y,190,145,'#a8b9bd');rect(x,y,165,120,'#d7e7e8');rect(x,y-75,180,12,'#7895a3');}
for(let i=0;i<55;i++){let x=Math.sin(i*91)*1450,y=Math.cos(i*47)*1450;circle(x,y,22,'#286b58');circle(x,y,14,'#3e8a6c')}
loot.forEach(l=>{if(!l.taken){let p=worldToScreen(l.x,l.y);ctx.fillStyle=({ammo:'#e8b94e',armor:'#4e9ddd',helmet:'#9a83d8',med:'#e76e76',bandage:'#fff',weapon:'#f18e43'})[l.type];ctx.fillRect(p.x-6*scale,p.y-6*scale,12*scale,12*scale);ctx.strokeStyle='#18394b';ctx.strokeRect(p.x-6*scale,p.y-6*scale,12*scale,12*scale)}});
bots.forEach(b=>{if(!b.alive)return;circle(b.x,b.y,13,'#b34f4f');circle(b.x,b.y-3,6,'#f0c6a4')});
bullets.forEach(b=>circle(b.x,b.y,4,'#ffdf87'));particles.forEach(p=>circle(p.x,p.y,p.r,p.col));
circle(player.x,player.y,15,'#174d72');circle(player.x,player.y-4,7,'#e8c9ac');let p=worldToScreen(player.x,player.y);ctx.strokeStyle='#17364b';ctx.lineWidth=5*scale;ctx.beginPath();ctx.moveTo(p.x,p.y);ctx.lineTo(p.x+Math.cos(player.angle)*24*scale,p.y+Math.sin(player.angle)*24*scale);ctx.stroke();
// zone ring
let z=worldToScreen(0,0);ctx.beginPath();ctx.arc(z.x,z.y,zoneR*scale,0,Math.PI*2);ctx.strokeStyle='#38aaff';ctx.lineWidth=3*scale;ctx.setLineDash([12*scale,9*scale]);ctx.stroke();ctx.setLineDash([]);
}
function shoot(){let w=weapons[wi],now=performance.now();if(now-player.shootAt<w.rate||player.reloadAt>now||player.ammo[wi]<=0)return;player.shootAt=now;player.ammo[wi]--;sound(wi===5?75:wi===3?100:210,.06);for(let i=0;i<(w.pellets||1);i++){let a=player.angle+rnd(-w.spread,w.spread);bullets.push({x:player.x+Math.cos(a)*20,y:player.y+Math.sin(a)*20,vx:Math.cos(a)*720,vy:Math.sin(a)*720,life:1.1,dmg:w.dmg})}for(let i=0;i<5;i++)particles.push({x:player.x,y:player.y,r:rnd(3,8),col:'#c6dce3',life:.25});updateHud()}
function reload(){let w=weapons[wi];if(player.reloadAt>performance.now()||player.ammo[wi]>=w.mag||player.reserve[wi]<=0)return;player.reloadAt=performance.now()+w.reload*1000;setTimeout(()=>{if(state!=='play')return;let n=Math.min(w.mag-player.ammo[wi],player.reserve[wi]);player.ammo[wi]+=n;player.reserve[wi]-=n;updateHud();sound(450,.12)},w.reload*1000)}
function pickup(){let l=loot.find(v=>!v.taken&&dist(v,player)<65);if(!l)return;l.taken=true;sound(500,.08);if(l.type==='ammo'){player.reserve[wi]+=30}else if(l.type==='armor'){player.armor=Math.min(100,player.armor+35)}else if(l.type==='helmet'){player.armor=Math.min(100,player.armor+20)}else if(l.type==='med'){player.hp=Math.min(100,player.hp+45)}else if(l.type==='bandage'){player.hp=Math.min(100,player.hp+20)}else{wi=l.weapon;player.ammo[wi]=Math.max(player.ammo[wi],Math.min(weapons[wi].mag,8))}updateHud()}
function damage(target,n){let absorbed=Math.min(target.armor||0,n*.55);target.armor-=absorbed;target.hp-=n-absorbed}
function update(dt){if(state!=='play')return;elapsed+=dt;zoneT-=dt;if(zoneT<=0){zoneR=Math.max(170,zoneR-dt*5.5);zoneT=0}let dx=(keys.d||keys.ArrowRight?1:0)-(keys.a||keys.ArrowLeft?1:0)+moveTouch.x,dy=(keys.s||keys.ArrowDown?1:0)-(keys.w||keys.ArrowUp?1:0)+moveTouch.y;let len=Math.hypot(dx,dy)||1;let sp=player.speed*(keys.Shift?1.55:1)*(player.crouch?.48:1);player.x+=dx/len*sp*dt;player.y+=dy/len*sp*dt;if(Math.hypot(dx,dy)>.1)player.angle=Math.atan2(dy,dx);player.z+=player.vz*dt;player.vz-=600*dt;if(player.z<=0){player.z=0;player.vz=0;player.ground=true}
cam.x+=(player.x-cam.x)*Math.min(1,dt*5);cam.y+=(player.y-cam.y)*Math.min(1,dt*5);
if(fireHeld||keys[' '])shoot();
bullets.forEach(b=>{b.x+=b.vx*dt;b.y+=b.vy*dt;b.life-=dt;bots.forEach(bot=>{if(bot.alive&&dist(b,bot)<22){damage(bot,b.dmg);b.life=0;particles.push({x:bot.x,y:bot.y,r:14,col:'#e9a05e',life:.2});if(bot.hp<=0){bot.alive=false;kills++;loot.push({x:bot.x,y:bot.y,type:'ammo',taken:false});updateHud()}}})});bullets=bullets.filter(b=>b.life>0);
bots.forEach(b=>{if(!b.alive)return;let d=dist(b,player);b.angle=Math.atan2(player.y-b.y,player.x-b.x);if(d<520){b.x+=Math.cos(b.angle)*65*dt;b.y+=Math.sin(b.angle)*65*dt;b.at-=dt;if(d<360&&b.at<=0){b.at=1.4+rnd(0,1.5);let hit=Math.random()<.24;if(hit){damage(player,7);sound(90,.04)}}}});
if(Math.hypot(player.x,player.y)>zoneR){player.hp-=dt*5;if(Math.random()<dt*2)particles.push({x:player.x,y:player.y,r:10,col:'#5aaee8',life:.2})}
particles.forEach(p=>p.life-=dt);particles=particles.filter(p=>p.life>0);
if(player.hp<=0){endGame(false)}else if(bots.every(b=>!b.alive)){endGame(true)}updateHud()}
function endGame(win){state='end';$('hud').style.display='none';let el=document.createElement('div');el.id='end';el.style.cssText='position:fixed;inset:0;background:#061727dd;display:flex;align-items:center;justify-content:center;flex-direction:column;text-align:center';el.innerHTML=`<h1 style="font-size:clamp(38px,9vw,76px)">${win?'VOCÊ VENCEU':'FIM DE JOGO'}</h1><p>ELIMINAÇÕES: ${kills}</p><button id="again">JOGAR NOVAMENTE</button><button class="secondary" id="home">MENU PRINCIPAL</button>`;document.body.append(el);$('again').onclick=()=>{el.remove();newGame()};$('home').onclick=()=>{el.remove();state='menu';$('menu').classList.remove('hide')}}
function loop(t){let dt=Math.min(.04,(t-last)/1000||0);last=t;if(state==='play')update(dt);draw();requestAnimationFrame(loop)}requestAnimationFrame(loop);
$('play').onclick=()=>{$('menu').classList.add('hide');$('lobby').classList.remove('hide')};$('settingsBtn').onclick=()=>{$('menu').classList.add('hide');$('settings').classList.remove('hide')};$('back').onclick=()=>{$('settings').classList.add('hide');$('menu').classList.remove('hide')};$('drop').onclick=newGame;$('lobbyBack').onclick=()=>{$('lobby').classList.add('hide');$('menu').classList.remove('hide')};
addEventListener('keydown',e=>{keys[e.key]=true;if(e.key==='e'||e.key==='E')pickup();if(e.key.toLowerCase()==='r')reload();if(e.key>='1'&&e.key<='6'){wi=+e.key-1;updateHud()}if(e.key===' ')e.preventDefault()});addEventListener('keyup',e=>keys[e.key]=false);
$('fire').onpointerdown=e=>{fireHeld=true};$('fire').onpointerup=$('fire').onpointercancel=()=>fireHeld=false;$('reload').onclick=reload;$('pick').onclick=pickup;$('jump').onclick=()=>{if(player?.ground){player.vz=300;player.ground=false}};$('crouch').onclick=()=>{if(player)player.crouch=!player.crouch};$('sprint').onpointerdown=()=>keys.Shift=true;$('sprint').onpointerup=$('sprint').onpointercancel=()=>keys.Shift=false;
let stick=$('stick'),nub=$('nub');function stickMove(e){let r=stick.getBoundingClientRect(),x=e.clientX-(r.left+r.width/2),y=e.clientY-(r.top+r.height/2),m=Math.hypot(x,y),k=Math.min(1,48/(m||1));moveTouch={x:x*k/48,y:y*k/48};nub.style.transform=`translate(${moveTouch.x*36}px,${moveTouch.y*36}px)`}stick.onpointerdown=e=>{stick.setPointerCapture(e.pointerId);stickMove(e)};stick.onpointermove=e=>{if(e.buttons)stickMove(e)};stick.onpointerup=stick.onpointercancel=()=>{moveTouch={x:0,y:0};nub.style.transform=''};
c.addEventListener('pointerdown',e=>{if(e.clientX>innerWidth*.35&&e.clientY>innerHeight*.2&&state==='play'){let r=c.getBoundingClientRect();player.angle=Math.atan2(e.clientY-innerHeight/2,e.clientX-innerWidth/2);fireHeld=true}});c.addEventListener('pointerup',()=>fireHeld=false);
})();
</script></body></html>---
title: Publish your game to Android
---
# Publish your game to Android

GDevelop allows you to publish your games to multiple platforms, including Android and iOS with the Cloud Build services, or [manually](/gdevelop5/publishing/android_and_ios_with_cordova).

## Making sure that your game is ready for packaging

It is important to verify that your game is ready to be exported for Android:

  * In the game properties that are accessible from the [Project Manager](/gdevelop5/interface)), make sure to enter a valid _package name_. A package name is an identifier like this: `com.yourname.gamename`. It's like the address of a website but reversed. You can choose any package name provided that:
      * It is not used by another game or application on iOS or Android.
      * It is written with only letters, numbers, and dots. Only put one dot between words (for example, `com..mygame` or `..mygame` are not valid). _Limit this identifier to 2-5 words maximum._
  * Check that you've included the required icons.

## Launch export

Click on the **Share** button in the GDevelop toolbar, then choose **Android** and **One-click packaging**.

### Choose between APK or AAB export

Choose if you want to create an **APK** or an **Android App Bundle**:

- An **APK** allows you to send the generated file to your phone and install it. It's ideal to quickly **test your game on your Android device**.
- An **Android App Bundle** (also shorten to "AAB") is the format required to [publish to Google Play](/gdevelop5/publishing/android/play-store). When you create a game on the Google Play Developer Console, you'll need to upload an AAB file.

![](/gdevelop5/publishing/publish-mobile-options.png)

Once you are ready, click on **Package for Android**. Now, wait for the game to be built. There are a few steps, during which the game is exported, compressed, uploaded to the online build service and built.

In the end, you'll have a **Download** button to get the APK file that can be installed on Android, or the [AAB for publishing on Google Play](/gdevelop5/publishing/android/play-store).

![](/gdevelop5/publishing/publish-mobile-export.gif)

## Install the game on your Android phone (APK)

!!! note

    To test a game on your phone, you must have chosen APK when exporting the game. If you want to distribute it on Google Play, [read this page instead](/gdevelop5/publishing/android/play-store).

Plug your Android phone/tablet into your computer and put the APK file somewhere in a folder of the device. Alternatively, you can also store the APK on cloud storage ([Dropbox](https://www.dropbox.com/), [Google Drive](http://drive.google.com/), [OneDrive](https://onedrive.live.com/about/en-in/)...) and download it on your device.

Before installing the APK, you must allow installation from outside the Play Store. On **Android 8.0 and later**, Android no longer has a global "Unknown sources" toggle. Instead, when you open the APK file, Android will prompt you to allow the specific app (such as your file manager or browser) to install unknown apps. Tap **Settings** in that prompt, enable **Allow from this source**, then go back and install the APK. On older Android versions, go to **Settings > Security** and enable **Unknown sources**.

Finally, open a *File Manager*, go in the folder containing your APK and touch it to start the installation:

![](/gdevelop5/publishing/android-file-manager.png)

The application is installed. Click *Open* to run it:

![](/gdevelop5/publishing/android-app-installed.png)


### Play the game

The game is now nicely installed on your phone! Launch it like any other app or game.

You've created a *game for Android* directly from GDevelop! You can update it easily: just export and package the game again, send the APK to your phone or tablet and install it.

## Get a GDevelop membership to unlock more packagings each day

GDevelop cloud builds, which includes automatic packaging for Android, iOS and desktop, are part of GDevelop memberships. Check the [GDevelop website](https://gdevelop.io/pricing) to compare the different plans and which one will work best for you.

## Publish your game on the stores ("Android App Bundles")

Once you've built your game for Android and tested it, you can publish build it as an **Android App Bundle** to publish it on Google Play. Read [this page about publishing to Google Play Store](/gdevelop5/publishing/android/play-store).

You can also publish it on the [Amazon App Store](/gdevelop5/publishing/publishing-to-amazon-app-store) (using an **APK**).
