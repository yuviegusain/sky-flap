<div align="center">

# Sky Flap

**An entire Flappy Bird clone crammed into a single browser URL.**

[![Size](https://img.shields.io/badge/size-~2.5%20KB-brightgreen?style=flat-square)](https://github.com/yuviegusain/sky-flap)
[![Dependencies](https://img.shields.io/badge/dependencies-0-blue?style=flat-square)](https://github.com/yuviegusain/sky-flap)
[![Live Demo](https://img.shields.io/badge/play-GitHub%20Pages-orange?style=flat-square)](https://yuviegusain.github.io/sky-flap/)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](./LICENSE)

<br>

<!-- Drop a 5-second looping GIF of your gameplay here and uncomment the line below -->
<!-- <img src="./demo.gif" alt="Sky Flap Gameplay" width="320" /> -->

</div>

---

## Why Does This Exist?

Most modern web games ship with megabytes of sprite sheets, audio files, and build pipelines. **Sky Flap** goes in the opposite direction: the entire game—physics, collision detection, particle effects, parallax hills, and a smooth day/night cycle—fits inside a single `data:text/html` URL under **2.5 KB**.

No servers, no downloads, no external assets, and no internet connection required once you have the link.

---

## Play It Right Now

### Option 1: One-Click Play
Play the hosted version directly in your browser:
👉 **[Play Sky Flap on Page](data:text/html,<meta name=viewport content="width=device-width,initial-scale=1"><title>Sky Flap</title><body style="margin:0;background:black;display:flex;justify-content:center;align-items:center;height:100vh;overflow:hidden"><canvas id=c width=360 height=600 style="max-width:100vw;max-height:100vh;touch-action:none"></canvas><script>const x=c.getContext('2d');let y,v,P,F,score,best=0,state,t=0,gap=160;function reset(){y=280;v=0;P=[];F=[];score=0;state=0}function puff(n,col){while(n--)F.push({x:90,y:y,a:Math.random()*4-3,b:Math.random()*4-2,l:30,c:col})}function flap(){if(state==2){reset();return}state=1;v=-6.5;puff(5,'white')}onkeydown=e=>{if(e.code=='Space'||e.code=='ArrowUp'){e.preventDefault();if(!e.repeat)flap()}};c.onpointerdown=flap;function oval(a,b,r,s,col){x.fillStyle=col;x.beginPath();x.ellipse(a,b,r,s,0,0,7);x.fill()}function die(){if(state!=2){state=2;best=Math.max(best,score);puff(30,'orange')}}function update(){t++;if(state==0)y=280+Math.sin(t/15)*8;if(state==1){v+=0.35;y+=v;if(!P.length||P[P.length-1].x<150)P.push({x:360,h:60+Math.random()*260,s:false});for(const p of P){p.x-=2.5;if(104>p.x&&76<p.x+60&&(y-12<p.h||y+12>p.h+gap))die();if(!p.s&&p.x+60<76){p.s=true;score++}}P=P.filter(p=>p.x>-70);if(y>548||y<0)die()}if(state==2&&y<548){v+=0.5;y=Math.min(548,y+v)}for(const f of F){f.x+=f.a;f.y+=f.b;f.l--}F=F.filter(f=>f.l>0)}function draw(){const n=(1-Math.cos(t/900))/2,g=x.createLinearGradient(0,0,0,600);g.addColorStop(0,'rgb('+[90-80*n,180-165*n,255-195*n]+')');g.addColorStop(1,'rgb('+[255-170*n,215-165*n,180-60*n]+')');x.fillStyle=g;x.fillRect(0,0,360,600);for(let i=0;i<40;i++)oval(i*97-Math.floor(i*97/360)*360,i*53-Math.floor(i*53/300)*300,1.5,1.5,'rgba(255,255,255,'+n*(0.6+0.4*Math.sin(t/10+i))+')');oval(290,90,30,30,n>0.5?'lightyellow':'gold');for(let k=1;k<3;k++){x.fillStyle=k==1?'rgba(60,130,120,0.6)':'rgb(40,120,80)';x.beginPath();x.moveTo(0,600);for(let i=0;i<=360;i+=10)x.lineTo(i,430+k*45+Math.sin((i+t*k*0.7)/50)*25);x.lineTo(360,600);x.fill()}for(const p of P){const q=x.createLinearGradient(p.x,0,p.x+60,0);q.addColorStop(0,'darkgreen');q.addColorStop(0.4,'lightgreen');q.addColorStop(1,'green');x.fillStyle=q;x.fillRect(p.x,0,60,p.h);x.fillRect(p.x-5,p.h-20,70,20);x.fillRect(p.x,p.h+gap,60,560-p.h-gap);x.fillRect(p.x-5,p.h+gap,70,20)}x.fillStyle='peru';x.fillRect(0,560,360,40);x.fillStyle='yellowgreen';x.fillRect(0,560,360,10);x.fillStyle='olivedrab';for(let i=0;i<14;i++)x.fillRect(i*30-(t*2.5-Math.floor(t*2.5/30)*30),560,15,10);for(const f of F){x.globalAlpha=f.l/30;oval(f.x,f.y,4,4,f.c)}x.globalAlpha=1;x.save();x.translate(90,y);x.rotate(Math.max(-0.4,Math.min(1.2,v/10)));oval(0,0,17,14,'gold');oval(-6,state==2?3:Math.sin(t/3)*6,10,6,'orange');oval(8,-5,6,6,'white');oval(10,-5,3,3,'black');oval(17,4,9,4,'orangered');x.restore();x.textAlign='center';x.fillStyle='white';x.strokeStyle='black';x.lineWidth=4;function text(s,b,z){x.font='bold '+z+'px sans-serif';x.strokeText(s,180,b);x.fillText(s,180,b)}text(score,70,50);if(state==0)text('Tap or Space to flap',360,24);if(state==2){text('Game Over',240,44);text('Best: '+best,285,24);text('Tap to retry',360,22)}}reset();let last=0,acc=0;function loop(now){acc+=Math.min(100,now-last);last=now;while(acc>=16.6){update();acc-=16.6}draw();requestAnimationFrame(loop)}requestAnimationFrame(loop)</script>)**

### Option 2: Run It Directly From Your Address Bar
Because the whole game is just a data URI, you can run it offline in any browser without cloning a single file:

1. Copy the entire line below.
2. Paste it into your browser's address bar and press **Enter**.
3. **Pro Tip:** Bookmark it to keep a tiny, zero-lag offline game sitting in your toolbar whenever the Wi-Fi drops.

```text
data:text/html,<meta name=viewport content="width=device-width,initial-scale=1"><title>Sky Flap</title><body style="margin:0;background:black;display:flex;justify-content:center;align-items:center;height:100vh;overflow:hidden"><canvas id=c width=360 height=600 style="max-width:100vw;max-height:100vh;touch-action:none"></canvas><script>const x=c.getContext('2d');let y,v,P,F,score,best=0,state,t=0,gap=160;function reset(){y=280;v=0;P=[];F=[];score=0;state=0}function puff(n,col){while(n--)F.push({x:90,y:y,a:Math.random()*4-3,b:Math.random()*4-2,l:30,c:col})}function flap(){if(state==2){reset();return}state=1;v=-6.5;puff(5,'white')}onkeydown=e=>{if(e.code=='Space'||e.code=='ArrowUp'){e.preventDefault();if(!e.repeat)flap()}};c.onpointerdown=flap;function oval(a,b,r,s,col){x.fillStyle=col;x.beginPath();x.ellipse(a,b,r,s,0,0,7);x.fill()}function die(){if(state!=2){state=2;best=Math.max(best,score);puff(30,'orange')}}function update(){t++;if(state==0)y=280+Math.sin(t/15)*8;if(state==1){v+=0.35;y+=v;if(!P.length||P[P.length-1].x<150)P.push({x:360,h:60+Math.random()*260,s:false});for(const p of P){p.x-=2.5;if(104>p.x&&76<p.x+60&&(y-12<p.h||y+12>p.h+gap))die();if(!p.s&&p.x+60<76){p.s=true;score++}}P=P.filter(p=>p.x>-70);if(y>548||y<0)die()}if(state==2&&y<548){v+=0.5;y=Math.min(548,y+v)}for(const f of F){f.x+=f.a;f.y+=f.b;f.l--}F=F.filter(f=>f.l>0)}function draw(){const n=(1-Math.cos(t/900))/2,g=x.createLinearGradient(0,0,0,600);g.addColorStop(0,'rgb('+[90-80*n,180-165*n,255-195*n]+')');g.addColorStop(1,'rgb('+[255-170*n,215-165*n,180-60*n]+')');x.fillStyle=g;x.fillRect(0,0,360,600);for(let i=0;i<40;i++)oval(i*97-Math.floor(i*97/360)*360,i*53-Math.floor(i*53/300)*300,1.5,1.5,'rgba(255,255,255,'+n*(0.6+0.4*Math.sin(t/10+i))+')');oval(290,90,30,30,n>0.5?'lightyellow':'gold');for(let k=1;k<3;k++){x.fillStyle=k==1?'rgba(60,130,120,0.6)':'rgb(40,120,80)';x.beginPath();x.moveTo(0,600);for(let i=0;i<=360;i+=10)x.lineTo(i,430+k*45+Math.sin((i+t*k*0.7)/50)*25);x.lineTo(360,600);x.fill()}for(const p of P){const q=x.createLinearGradient(p.x,0,p.x+60,0);q.addColorStop(0,'darkgreen');q.addColorStop(0.4,'lightgreen');q.addColorStop(1,'green');x.fillStyle=q;x.fillRect(p.x,0,60,p.h);x.fillRect(p.x-5,p.h-20,70,20);x.fillRect(p.x,p.h+gap,60,560-p.h-gap);x.fillRect(p.x-5,p.h+gap,70,20)}x.fillStyle='peru';x.fillRect(0,560,360,40);x.fillStyle='yellowgreen';x.fillRect(0,560,360,10);x.fillStyle='olivedrab';for(let i=0;i<14;i++)x.fillRect(i*30-(t*2.5-Math.floor(t*2.5/30)*30),560,15,10);for(const f of F){x.globalAlpha=f.l/30;oval(f.x,f.y,4,4,f.c)}x.globalAlpha=1;x.save();x.translate(90,y);x.rotate(Math.max(-0.4,Math.min(1.2,v/10)));oval(0,0,17,14,'gold');oval(-6,state==2?3:Math.sin(t/3)*6,10,6,'orange');oval(8,-5,6,6,'white');oval(10,-5,3,3,'black');oval(17,4,9,4,'orangered');x.restore();x.textAlign='center';x.fillStyle='white';x.strokeStyle='black';x.lineWidth=4;function text(s,b,z){x.font='bold '+z+'px sans-serif';x.strokeText(s,180,b);x.fillText(s,180,b)}text(score,70,50);if(state==0)text('Tap or Space to flap',360,24);if(state==2){text('Game Over',240,44);text('Best: '+best,285,24);text('Tap to retry',360,22)}}reset();let last=0,acc=0;function loop(now){acc+=Math.min(100,now-last);last=now;while(acc>=16.6){update();acc-=16.6}draw();requestAnimationFrame(loop)}requestAnimationFrame(loop)</script>
