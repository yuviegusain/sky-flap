# Sky Flap

<p align="center">
  <strong>A complete Flappy Bird clone crammed into a single browser URL.</strong><br>
  No images. No audio files. No frameworks. Just ~2.5 KB of raw HTML5 Canvas and vanilla JavaScript.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/size-~2.5%20KB-brightgreen?style=flat-square" alt="Size">
  <img src="https://img.shields.io/badge/dependencies-none-blue?style=flat-square" alt="Dependencies">
  <img src="https://img.shields.io/badge/works-offline-orange?style=flat-square" alt="Offline">
  <img src="https://img.shields.io/github/license/yuviegusain/sky-flap?style=flat-square" alt="License">
</p>

<!-- Upload a short 5-second gameplay GIF as demo.gif and uncomment the line below -->
<!-- <p align="center"><img src="./demo.gif" alt="Sky Flap Gameplay" width="320"></p> -->

---

## Why This Exists

Most web games today pull in megabytes of assets, game engines, and build tools just to render a few sprites. **Sky Flap** goes in the opposite direction: how much polish—day/night cycles, parallax hills, particle effects, and smooth physics—can you fit into a single `data:text/html` URI?

Because the entire game *is* the link, you can paste it into any browser, bookmark it to your toolbar, and play it completely offline without ever downloading a file.

---

## Play It Right Now

### Option 1: The One-Line URL (Works Offline)
GitHub disables clickable `data:` links for security reasons, so just copy and paste it:

1. Copy the code block below.
2. Paste it into your browser's address bar and press **Enter**.
3. **Pro tip:** Bookmark the page once it loads to keep a permanent offline arcade game in your bookmarks bar.

```text
data:text/html,<meta name=viewport content="width=device-width,initial-scale=1"><title>Sky Flap</title><body style="margin:0;background:black;display:flex;justify-content:center;align-items:center;height:100vh;overflow:hidden"><canvas id=c width=360 height=600 style="max-width:100vw;max-height:100vh;touch-action:none"></canvas><script>const x=c.getContext('2d');let y,v,P,F,score,best=0,state,t=0,gap=160;function reset(){y=280;v=0;P=[];F=[];score=0;state=0}function puff(n,col){while(n--)F.push({x:90,y:y,a:Math.random()*4-3,b:Math.random()*4-2,l:30,c:col})}function flap(){if(state==2){reset();return}state=1;v=-6.5;puff(5,'white')}onkeydown=e=>{if(e.code=='Space'||e.code=='ArrowUp'){e.preventDefault();if(!e.repeat)flap()}};c.onpointerdown=flap;function oval(a,b,r,s,col){x.fillStyle=col;x.beginPath();x.ellipse(a,b,r,s,0,0,7);x.fill()}function die(){if(state!=2){state=2;best=Math.max(best,score);puff(30,'orange')}}function update(){t++;if(state==0)y=280+Math.sin(t/15)*8;if(state==1){v+=0.35;y+=v;if(!P.length||P[P.length-1].x<150)P.push({x:360,h:60+Math.random()*260,s:false});for(const p of P){p.x-=2.5;if(104>p.x&&76<p.x+60&&(y-12<p.h||y+12>p.h+gap))die();if(!p.s&&p.x+60<76){p.s=true;score++}}P=P.filter(p=>p.x>-70);if(y>548||y<0)die()}if(state==2&&y<548){v+=0.5;y=Math.min(548,y+v)}for(const f of F){f.x+=f.a;f.y+=f.b;f.l--}F=F.filter(f=>f.l>0)}function draw(){const n=(1-Math.cos(t/900))/2,g=x.createLinearGradient(0,0,0,600);g.addColorStop(0,'rgb('+[90-80*n,180-165*n,255-195*n]+')');g.addColorStop(1,'rgb('+[255-170*n,215-165*n,180-60*n]+')');x.fillStyle=g;x.fillRect(0,0,360,600);for(let i=0;i<40;i++)oval(i*97-Math.floor(i*97/360)*360,i*53-Math.floor(i*53/300)*300,1.5,1.5,'rgba(255,255,255,'+n*(0.6+0.4*Math.sin(t/10+i))+')');oval(290,90,30,30,n>0.5?'lightyellow':'gold');for(let k=1;k<3;k++){x.fillStyle=k==1?'rgba(60,130,120,0.6)':'rgb(40,120,80)';x.beginPath();x.moveTo(0,600);for(let i=0;i<=360;i+=10)x.lineTo(i,430+k*45+Math.sin((i+t*k*0.7)/50)*25);x.lineTo(360,600);x.fill()}for(const p of P){const q=x.createLinearGradient(p.x,0,p.x+60,0);q.addColorStop(0,'darkgreen');q.addColorStop(0.4,'lightgreen');q.addColorStop(1,'green');x.fillStyle=q;x.fillRect(p.x,0,60,p.h);x.fillRect(p.x-5,p.h-20,70,20);x.fillRect(p.x,p.h+gap,60,560-p.h-gap);x.fillRect(p.x-5,p.h+gap,70,20)}x.fillStyle='peru';x.fillRect(0,560,360,40);x.fillStyle='yellowgreen';x.fillRect(0,560,360,10);x.fillStyle='olivedrab';for(let i=0;i<14;i++)x.fillRect(i*30-(t*2.5-Math.floor(t*2.5/30)*30),560,15,10);for(const f of F){x.globalAlpha=f.l/30;oval(f.x,f.y,4,4,f.c)}x.globalAlpha=1;x.save();x.translate(90,y);x.rotate(Math.max(-0.4,Math.min(1.2,v/10)));oval(0,0,17,14,'gold');oval(-6,state==2?3:Math.sin(t/3)*6,10,6,'orange');oval(8,-5,6,6,'white');oval(10,-5,3,3,'black');oval(17,4,9,4,'orangered');x.restore();x.textAlign='center';x.fillStyle='white';x.strokeStyle='black';x.lineWidth=4;function text(s,b,z){x.font='bold '+z+'px sans-serif';x.strokeText(s,180,b);x.fillText(s,180,b)}text(score,70,50);if(state==0)text('Tap or Space to flap',360,24);if(state==2){text('Game Over',240,44);text('Best: '+best,285,24);text('Tap to retry',360,22)}}reset();let last=0,acc=0;function loop(now){acc+=Math.min(100,now-last);last=now;while(acc>=16.6){update();acc-=16.6}draw();requestAnimationFrame(loop)}requestAnimationFrame(loop)</script>
