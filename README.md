<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Ultimate Arcade PRO ALL</title>
<style>
body{margin:0;background:radial-gradient(circle,#020617,#000);color:#fff;text-align:center;font-family:sans-serif}
canvas{background:#000;box-shadow:0 0 25px #22c55e;border-radius:12px}
button{margin:5px;padding:10px;background:#22c55e;border:none;border-radius:10px;box-shadow:0 0 15px #22c55e;transition:.2s}
button:hover{transform:scale(1.1)}
.screen{display:none}.active{display:block}
#board{display:grid;grid-template-columns:repeat(3,80px);gap:5px;justify-content:center}
.cell{width:80px;height:80px;background:#111;display:flex;align-items:center;justify-content:center;font-size:28px;box-shadow:0 0 10px #22c55e}
</style>
</head>
<body>
<h2>🎮 Arcade PRO ALL</h2>

<div id="menu" class="active">
<button onclick="openGame('ttt')">TicTacToe</button>
<button onclick="openGame('snake')">Snake</button>
<button onclick="openGame('flappy')">Flappy</button>
<button onclick="openGame('shoot')">Shooter</button>
</div>

<div id="ttt" class="screen">
<div id="board"></div>
<p id="status"></p>
<button onclick="resetTTT()">Reset</button>
<button onclick="goMenu()">Back</button>
</div>

<div id="snake" class="screen">
<canvas id="c" width="300" height="300"></canvas>
<p id="snakeScore"></p>
<button onclick="startSnake()">Start</button>
<button onclick="goMenu()">Back</button>
</div>

<div id="flappy" class="screen">
<canvas id="fb" width="300" height="400"></canvas>
<p id="flapScore"></p>
<button onclick="startFlappy()">Start</button>
<button onclick="goMenu()">Back</button>
</div>

<div id="shoot" class="screen">
<canvas id="sh" width="300" height="400"></canvas>
<p id="shootScore"></p>
<button onclick="startShoot()">Start</button>
<button onclick="goMenu()">Back</button>
</div>

<audio id="bgm" src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" loop></audio>

<script>
/* music */
document.body.addEventListener('click',()=>{bgm.volume=0.3;bgm.play()},{once:true})

/* nav */
function openGame(id){menu.classList.remove('active');document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));document.getElementById(id).classList.add('active')}
function goMenu(){document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));menu.classList.add('active');clearInterval(loop);clearInterval(loopF);cancelAnimationFrame(loopS)}

/* ================= TTT PRO ================= */
let b=Array(9).fill(''),active=true
const win=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]]
function draw(){board.innerHTML='';b.forEach((v,i)=>{let d=document.createElement('div');d.className='cell';d.textContent=v;d.onclick=()=>move(i);board.appendChild(d)})}
function move(i){if(b[i]||!active)return;b[i]='X';draw();if(check('X'))return end('You Win');let m=minimax(b,'O').index;b[m]='O';draw();if(check('O'))return end('AI Wins')}
function minimax(n,p){let a=n.map((v,i)=>v==''?i:null).filter(v=>v!=null)
if(checkState(n,'X'))return{score:-10};if(checkState(n,'O'))return{score:10};if(!a.length)return{score:0}
let moves=[];for(let i of a){let m={};m.index=i;n[i]=p;let r=minimax(n,p==='O'?'X':'O');m.score=r.score;n[i]='';moves.push(m)}
return moves.reduce((best,m)=>p==='O'?m.score>best.score?m:best:m.score<best.score?m:best)}
function check(p){return win.some(c=>c.every(i=>b[i]==p))}
function checkState(br,p){return win.some(c=>c.every(i=>br[i]==p))}
function end(msg){status.textContent=msg;active=false}
function resetTTT(){b=Array(9).fill('');active=true;status.textContent='';draw()}draw()

/* ================= SNAKE PRO ================= */
let ctx=c.getContext('2d'),snake,food,dx,dy,loop,scoreS
function startSnake(){snake=[{x:150,y:150}];dx=10;dy=0;scoreS=0;food=spawn();clearInterval(loop);loop=setInterval(drawSnake,90)}
function spawn(){return{x:Math.floor(Math.random()*30)*10,y:Math.floor(Math.random()*30)*10}}
function drawSnake(){ctx.clearRect(0,0,300,300);let h={x:snake[0].x+dx,y:snake[0].y+dy}
if(h.x<0||h.y<0||h.x>=300||h.y>=300||snake.some(s=>s.x==h.x&&s.y==h.y)){clearInterval(loop);return}
snake.unshift(h);if(h.x==food.x&&h.y==food.y){scoreS++;food=spawn()}else snake.pop()
snake.forEach(s=>{ctx.fillStyle='#22c55e';ctx.fillRect(s.x,s.y,10,10)})
ctx.fillStyle='red';ctx.fillRect(food.x,food.y,10,10)
snakeScore.textContent='Score: '+scoreS}

/* ================= FLAPPY PRO ================= */
let fbctx=fb.getContext('2d'),bird,pipe,vel,loopF,scoreF
function startFlappy(){bird={x:50,y:150};pipe={x:300,y:150};vel=0;scoreF=0;clearInterval(loopF);loopF=setInterval(drawF,30)}
function drawF(){fbctx.clearRect(0,0,300,400);vel+=0.5;bird.y+=vel;pipe.x-=3
if(pipe.x<-40){pipe.x=300;pipe.y=Math.random()*200;scoreF++}
fbctx.fillStyle='yellow';fbctx.fillRect(bird.x,bird.y,20,20)
fbctx.fillStyle='green';fbctx.fillRect(pipe.x,0,40,pipe.y)
fbctx.fillRect(pipe.x,pipe.y+120,40,400)
if(bird.y>400||bird.y<0||(bird.x<pipe.x+40&&bird.x+20>pipe.x&&(bird.y<pipe.y||bird.y>pipe.y+120))){clearInterval(loopF)}
flapScore.textContent='Score: '+scoreF}
fb.addEventListener('click',()=>{vel=-8})

/* ================= SHOOTER PRO ================= */
let shctx=sh.getContext('2d'),player,bullets=[],enemies=[],particles=[],loopS,aimX=0,aimY=-1,score=0
function startShoot(){player={x:140,y:350};bullets=[];enemies=[spawnE()];particles=[];score=0;gameLoop()}
function spawnE(){return{x:Math.random()*260,y:0}}
function gameLoop(){drawS();loopS=requestAnimationFrame(gameLoop)}
function drawS(){if(!player)return;shctx.clearRect(0,0,300,400)
shctx.shadowBlur=20;shctx.shadowColor='#22c55e'
shctx.fillStyle='cyan';shctx.fillRect(player.x,player.y,30,30)
shctx.shadowBlur=0
bullets.forEach(b=>{b.x+=b.vx;b.y+=b.vy;shctx.fillStyle='yellow';shctx.fillRect(b.x,b.y,4,4)})
enemies.forEach(e=>{e.y+=2;shctx.fillStyle='red';shctx.fillRect(e.x,e.y,30,30)})
particles.forEach(p=>{p.x+=p.vx;p.y+=p.vy;p.life--;shctx.fillStyle='orange';shctx.fillRect(p.x,p.y,3,3)})
particles=particles.filter(p=>p.life>0)
bullets.forEach(b=>{enemies.forEach(e=>{if(b.x<e.x+30&&b.x+4>e.x&&b.y<e.y+30&&b.y+4>e.y){explode(e.x,e.y);e.y=0;e.x=Math.random()*260;score++}})})
if(enemies.length<5&&Math.random()<0.02) enemies.push(spawnE())
shootScore.textContent='Score: '+score}
function shoot(){if(!player)return;bullets.push({x:player.x+15,y:player.y,vx:aimX*6,vy:aimY*6})}
function explode(x,y){for(let i=0;i<10;i++){particles.push({x,y,vx:(Math.random()-0.5)*4,vy:(Math.random()-0.5)*4,life:20})}}
addEventListener('mousemove',e=>{let r=sh.getBoundingClientRect();let x=e.clientX-r.left-150;let y=e.clientY-r.top-350;let len=Math.hypot(x,y);if(len>0){aimX=x/len;aimY=y/len}})
addEventListener('click',shoot)

/* keyboard */
addEventListener('keydown',e=>{
if(e.key==='ArrowUp'){dx=0;dy=-10}
if(e.key==='ArrowDown'){dx=0;dy=10}
if(e.key==='ArrowLeft'){dx=-10;dy=0;player&&(player.x-=10)}
if(e.key==='ArrowRight'){dx=10;dy=0;player&&(player.x+=10)}
if(e.key===' ')shoot()
})
</script>
</body>
</html>
