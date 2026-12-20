<!doctype html><meta charset=utf-8><title>Paper Flight</title>
<style>body{margin:0;background:#87ceeb;font-family:sans-serif}canvas{display:block;margin:auto;background:linear-gradient(#87ceeb,#e0f6ff)}</style>
<canvas id=c width=800 height=450></canvas><script>
let x=100,y=225,vy=0,score=0,obs=[],stars=[],t=0,alive=true;
addEventListener('keydown',e=>{if(e.code=='Space'||e.code=='ArrowUp')vy=-6;if(e.code=='ArrowDown')vy=6});
addEventListener('keyup',()=>vy=0);c.onclick=()=>vy=-6;
function loop(){let g=c.getContext('2d');g.clearRect(0,0,800,450);t++;
if(alive){y+=vy;y=Math.max(20,Math.min(430,y));score+=0.1;
if(t%70==0)obs.push({x:820,y:Math.random()*400+25});if(t%90==0)stars.push({x:820,y:Math.random()*400+25});
obs.forEach(o=>o.x-=4);stars.forEach(s=>s.x-=3);
obs=obs.filter(o=>o.x>-30);stars=stars.filter(s=>{if(Math.hypot(s.x-x,s.y-y)<30){score+=10;return false}return s.x>-30});
obs.forEach(o=>{if(Math.hypot(o.x-x,o.y-y)<35)alive=false});}
g.font='40px serif';g.fillText('✈️',x-20,y+15);
obs.forEach(o=>g.fillText('☁️',o.x,o.y));stars.forEach(s=>g.fillText('⭐',s.x,s.y));
g.fillStyle='#000';g.font='24px sans-serif';g.fillText('Score '+Math.floor(score),20,35);
if(!alive)g.fillText('Game Over - refresh to retry',250,225);
requestAnimationFrame(loop)}loop();
</script>
