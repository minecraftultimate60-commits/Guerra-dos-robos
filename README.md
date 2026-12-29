# Guerra-dos-robos
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>Zona Robô 3D</title>
<meta name="claude:search" content="Jogo 3D de tiro em primeira pessoa em mundo aberto contra robôs, em partidas de 10 minutos. Tem três armas, carro, missões, melhorias, anoitecer e um chefão. Use o direcional para andar, arraste para mirar e segure para atirar.">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<style>
:root{color-scheme:dark}
html,body{margin:0;height:100%;overflow:hidden;font-family:system-ui,sans-serif;color:#fff;user-select:none;-webkit-user-select:none;touch-action:none;background:#000}
canvas{display:block;position:fixed;inset:0}
.h{position:fixed;font-weight:800;text-shadow:0 1px 4px #000;pointer-events:none}
#vida{top:10px;left:12px}#placar{top:10px;right:12px;text-align:right;font-size:14px}
#relogio{top:34px;left:0;right:0;text-align:center;font-size:26px}
#missao{top:128px;left:8px;right:8px;text-align:center;font-size:13px;color:#ffe066}
#aviso{top:28%;left:10px;right:10px;text-align:center;font-size:24px}
#mira{left:50%;top:50%;width:16px;height:16px;margin:-10px;border:2px solid #fff;border-radius:50%}
#mira.acerto{border-color:#f33;transform:scale(1.5)}
canvas#radar{inset:auto;top:36px;left:10px;border-radius:50%;background:#0008;pointer-events:none}
#joy{position:fixed;left:18px;bottom:28px;width:120px;height:120px;border-radius:50%;background:#fff2;border:2px solid #fff6}
#pino{position:absolute;left:35px;top:35px;width:50px;height:50px;border-radius:50%;background:#fff9}
button{color:#fff;font-weight:800;border:2px solid #fff;border-radius:40px;background:#0007;font-size:13px;touch-action:none}
.b{position:fixed;width:62px;height:62px;border-radius:50%}
#fogo{right:18px;bottom:34px;width:92px;height:92px;background:#e33c}
#trocar{right:120px;bottom:30px}#pulo{right:30px;bottom:138px}#carro{right:104px;bottom:110px;background:#07bc}
#pausa{position:fixed;top:36px;right:10px;width:38px;height:34px}
#dano{position:fixed;inset:0;background:red;opacity:0;pointer-events:none}
#tela{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;background:#000c;text-align:center;padding:20px;overflow:auto}
#tela h1{font-size:40px;margin:0 0 8px}#tela p{line-height:1.6;font-size:15px}
#jogar{font-size:22px;padding:14px 46px;background:#e33;border:0}
</style>
</head>
<body>
<div id="dano"></div><div id="mira" class="h"></div>
<div id="vida" class="h"></div><div id="placar" class="h"></div><div id="relogio" class="h"></div><div id="missao" class="h"></div><div id="aviso" class="h"></div>
<canvas id="radar" width="88" height="88"></canvas>
<button id="pausa">II</button>
<div id="joy"><div id="pino"></div></div>
<button class="b" id="fogo">ATIRAR</button><button class="b" id="trocar">ARMA</button><button class="b" id="pulo">PULAR</button><button class="b" id="carro">CARRO</button>
<div id="tela"><h1 id="titulo">ZONA ROBÔ</h1><p id="msg"><b>Sobreviva 10 minutos!</b><br>Esquerda: andar (até o fim = correr)<br>Arraste a tela: mirar<br>Ache o carro azul e atropele robôs<br>Caixas: 🟩 vida · 🟨 munição<br>No minuto 8 chega o CHEFÃO<br><small>PC: WASD, mouse, espaço atira, J pula, Q arma, E carro, P pausa</small></p><button id="jogar">JOGAR</button></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=i=>document.getElementById(i),rnd=(a,b)=>a+Math.random()*(b-a),L=130,DUR=600,V=(x,y,z)=>new THREE.Vector3(x,y,z);
const R=new THREE.WebGLRenderer({antialias:true});R.setPixelRatio(Math.min(devicePixelRatio,1.7));document.body.prepend(R.domElement);
const cena=new THREE.Scene();cena.background=new THREE.Color();cena.fog=new THREE.Fog(0,40,150);
const cam=new THREE.PerspectiveCamera(75,1,.1,400);cam.rotation.order='YXZ';cena.add(cam);
function tam(){R.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix()}addEventListener('resize',tam);tam();
const hemi=new THREE.HemisphereLight(0xffffff,0x446622,.9),sol=new THREE.DirectionalLight(0xffffff,.6);sol.position.set(3,8,2);cena.add(hemi,sol);
const geo=new THREE.BoxGeometry(1,1,1),mats={};
const mat=c=>mats[c]||(mats[c]=new THREE.MeshLambertMaterial({color:c}));
const luz=c=>new THREE.MeshBasicMaterial({color:c});
function cx(w,h,d,c,x,y,z,p=cena){const m=new THREE.Mesh(geo,typeof c==='number'?mat(c):c);m.scale.set(w,h,d);m.position.set(x,y,z);p.add(m);return m}
// mundo
cx(L*2,1,L*2,0x5da84a,0,-.5,0);
for(const s of[-1,1]){cx(L*2,5,2,0x665544,0,2.5,s*L);cx(2,5,L*2,0x665544,s*L,2.5,0)}
for(const r of[0,-65,65]){cx(8,.05,L*2,0x555555,r,.01,0);cx(L*2,.05,8,0x555555,0,.02,r)}
for(let i=-L;i<L;i+=8){cx(.2,.02,3,0xeeeeee,0,.05,i);cx(3,.02,.2,0xeeeeee,i,.06,0)}
const solidos=[],paredes=[],janela=luz(0x334455);
function solido(x,z,w,d,h,c){paredes.push(cx(w,h,d,c,x,h/2,z));solidos.push({x,z,w:w/2,d:d/2})}
const rua=(a,m)=>[0,-65,65].some(r=>Math.abs(a-r)<m);
const livre=m=>{let x,z,t=0;do{x=rnd(-L+9,L-9);z=rnd(-L+9,L-9)}while((Math.hypot(x,z)<15||rua(x,m)||rua(z,m))&&++t<200);return[x,z]};
for(let i=0;i<75;i++){const[x,z]=livre(10),w=rnd(5,11),d=rnd(5,11),h=rnd(4,14);solido(x,z,w,d,h,[0xc9a27a,0xb5604a,0x8d99a6,0xe0d3b0,0x7a8f6a][i%5]);
  cx(w+.4,.4,d+.4,0x4a3b35,x,h+.2,z);for(let y=2;y<h-1;y+=3){cx(w+.05,.9,d*.6,janela,x,y,z);cx(w*.6,.9,d+.05,janela,x,y,z)}}
const cone=new THREE.ConeGeometry(2,4,7);
for(let i=0;i<160;i++){const[x,z]=livre(6);solido(x,z,.7,.7,2.4,0x6b4423);const f=new THREE.Mesh(cone,mat(0x2f7d32));f.position.set(x,4,z);cena.add(f)}
for(let x=-118;x<=118;x+=26)for(const s of[-5,5]){cx(.2,5,.2,0x333333,x,2.5,s);cx(.7,.3,.7,luz(0xffee99),x,5,s)}
// carro
const carro=new THREE.Group();cena.add(carro);
cx(2.2,.7,3.8,0x1177dd,0,.8,0,carro);cx(1.8,.6,1.5,0x99ddff,0,1.4,.6,carro);
for(const x of[-1.15,1.15])for(const z of[-1.3,1.3])cx(.4,.8,.8,0x111111,x,.4,z,carro);
for(const x of[-.7,.7])cx(.4,.2,.1,luz(0xffffcc),x,.85,-1.92,carro);
// armas
const ARMAS=[{n:'Pistola',cad:.28,dano:2,tiros:1,esp:0,mun:Infinity,som:600,len:.3},{n:'Rifle',cad:.11,dano:1.3,tiros:1,esp:.02,mun:240,som:420,len:.55},{n:'Escopeta',cad:.75,dano:1.4,tiros:8,esp:.08,mun:40,som:200,len:.45}];
const arma=new THREE.Group();cam.add(arma);arma.scale.setScalar(.65);
const cano=cx(.07,.08,.5,0x222222,0,0,0,arma);cx(.06,.13,.07,0x553322,0,-.1,.1,arma);
const flash=cx(.09,.09,.09,luz(0xffee55),0,0,-.3,arma);flash.visible=false;

let estado='menu',J,robos=[],itens=[],bolas=[],parts=[],tracos=[],ac,yaw=0,pit=0,mx=0,my=0,atira=false,recorde=0;
try{recorde=+localStorage.getItem('zonarobo')||0}catch(e){}
function bip(f,d,t='square',v=.05){if(!ac)return;const o=ac.createOscillator(),g=ac.createGain(),n=ac.currentTime;o.type=t;o.frequency.setValueAtTime(f,n);o.frequency.exponentialRampToValueAtTime(f/4,n+d);g.gain.setValueAtTime(v,n);g.gain.exponentialRampToValueAtTime(.001,n+d);o.connect(g).connect(ac.destination);o.start();o.stop(n+d)}
function avisar(t){$('aviso').textContent=t;J.av=2.5}
function colide(p,r){for(const s of solidos)if(Math.abs(p.x-s.x)<s.w+r&&Math.abs(p.z-s.z)<s.d+r)return true;return Math.abs(p.x)>L-1-r||Math.abs(p.z)>L-1-r}
function andar(p,dx,dz,r){let ok=true;p.x+=dx;if(colide(p,r)){p.x-=dx;ok=false}p.z+=dz;if(colide(p,r)){p.z-=dz;ok=false}return ok}
function vaga(c,min,max,r){const p=V(0,0,0);let t=0;do{const a=rnd(0,7),d=rnd(min,max);p.set(c.x+Math.cos(a)*d,0,c.z+Math.sin(a)*d)}while(colide(p,r)&&++t<80);if(t>=80)p.set(0,0,0);return p}
const TIPOS={normal:{c:0xcc2233,e:1,hp:3,v:4,d:10,pts:10},rapido:{c:0xff8800,e:.75,hp:2,v:7.5,d:8,pts:15},tanque:{c:0x6633aa,e:1.6,hp:14,v:2.5,d:22,pts:40},atirador:{c:0x118877,e:1,hp:4,v:3.5,d:6,pts:25},chefe:{c:0x222222,e:3.2,hp:260,v:3.6,d:30,pts:1000}};
function robo(tipo){
  const k=TIPOS[tipo],g=new THREE.Group(),m=new THREE.MeshLambertMaterial({color:k.c});
  g.position.copy(vaga(cam.position,28,55,k.e*.6));
  const c=cx(1,1.1,.6,m,0,1.15,0,g),h=cx(.6,.5,.5,0x777f8a,0,2,0,g);
  cx(.45,.1,.1,luz(tipo==='chefe'?0xff0000:0xffee00),0,2.05,.27,g);
  for(const x of[-.3,.3])cx(.3,.6,.3,0x333333,x,.3,0,g);
  for(const x of[-.7,.7])cx(.25,.9,.25,0x555555,x,1.2,0,g);
  g.scale.setScalar(k.e);cena.add(g);
  robos.push({g,c,h,tipo,k,hp:k.hp,t:0,lado:Math.random()<.5?1:-1,cd:rnd(1,3),des:0});
}
function item(tipo,pos){const m=cx(.9,.9,.9,luz(tipo==='vida'?0x22ff66:0xffdd22),pos.x,.6,pos.z);itens.push({m,tipo})}
function efeito(p,c,n){const m=luz(c);for(let i=0;i<n&&parts.length<150;i++){const o=cx(.15,.15,.15,m,p.x,p.y,p.z);parts.push({m:o,v:V(rnd(-5,5),rnd(1,8),rnd(-5,5)),t:.6})}}
const MISSOES=[['Derrube 10 robôs',j=>j.abates,10],['Dirija 200 metros',j=>j.km,200],['Acerte 8 na cabeça',j=>j.cabecas,8],['Atropele 8 robôs',j=>j.atrop,8],['Derrube 3 tanques',j=>j.tanques,3],['Derrube 100 robôs',j=>j.abates,100]];
function comecar(){
  try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();ac.resume()}catch(e){}
  if(estado!=='pausa'){
    for(const o of[...robos.map(r=>r.g),...itens.map(i=>i.m),...bolas.map(b=>b.m),...parts.map(p=>p.m),...tracos.map(t=>t.m)])cena.remove(o);
    robos=[];itens=[];bolas=[];parts=[];tracos=[];
    J={t:0,vida:100,max:100,pts:0,abates:0,cabecas:0,atrop:0,tanques:0,km:0,mis:0,arma:0,mun:ARMAS.map(a=>a.mun),forca:1,cad:0,dano:0,av:0,spawn:0,sup:8,y:0,vy:0,noCarro:false,vc:0,chefe:false,hit:0};
    yaw=pit=0;cam.position.set(0,1.7,0);carro.position.set(3,0,-9);carro.rotation.y=0;trocar(0);avisar('Sobreviva 10 minutos!');
    for(let i=0;i<4;i++)robo('normal');
    for(let i=0;i<16;i++)item(i%2?'vida':'mun',vaga(cam.position,15,110,1));
  }
  estado='jogo';$('tela').style.display='none';
}
$('jogar').onclick=comecar;
function parar(){atira=false;mx=my=0;joyId=null;$('pino').style.transform='';for(const k in tec)tec[k]=0}
function tela(t,m,b){$('titulo').textContent=t;$('msg').innerHTML=m;$('jogar').textContent=b;$('tela').style.display='flex'}
function pausar(){if(estado!=='jogo')return;estado='pausa';parar();tela('PAUSA','O relógio está parado.','CONTINUAR')}
$('pausa').onclick=pausar;document.addEventListener('visibilitychange',()=>{if(document.hidden)pausar()});
function fim(venceu){
  estado='fim';parar();J.pts+=venceu?2000:0;const novo=J.pts>recorde;
  if(novo){recorde=J.pts;try{localStorage.setItem('zonarobo',recorde)}catch(e){}}
  tela(venceu?'VITÓRIA! 🏆':'FIM DE JOGO',`${novo?'<b>Novo recorde!</b><br>':''}Pontos: ${J.pts}<br>Robôs: ${J.abates} · Na cabeça: ${J.cabecas}<br>Atropelados: ${J.atrop}<br>Missões: ${J.mis}/${MISSOES.length}<br>Tempo: ${relogio(J.t)} · Recorde: ${recorde}`,'DE NOVO');
}
const relogio=s=>Math.floor(s/60)+':'+String(Math.floor(s%60)).padStart(2,'0');
function trocar(i){J.arma=i;const a=ARMAS[i];cano.scale.z=a.len;cano.position.z=.14-a.len/2;cano.scale.x=i===2?.13:.07;flash.position.z=cano.position.z-a.len/2-.04}
function proxima(){if(estado!=='jogo'||J.noCarro)return;let i=J.arma;do i=(i+1)%3;while(J.mun[i]<=0);trocar(i);avisar(ARMAS[i].n)}
function pular(){if(estado==='jogo'&&!J.noCarro&&J.y===0){J.vy=7;bip(300,.1)}}
function entrar(){
  if(estado!=='jogo')return;
  if(J.noCarro){const s=V(Math.cos(carro.rotation.y),0,-Math.sin(carro.rotation.y));
    for(const k of[2.4,-2.4]){const p=carro.position.clone().addScaledVector(s,k);if(!colide(p,.6)){cam.position.set(p.x,1.7,p.z);J.noCarro=false;J.vc=0;return}}
    avisar('Sem espaço para sair')}
  else if(Math.hypot(cam.position.x-carro.position.x,cam.position.z-carro.position.z)<5){J.noCarro=true;J.y=J.vy=0;yaw=carro.rotation.y;pit=-.1;atira=false;avisar('Empurre para frente')}
}
function acertar(r,d,cabeca){
  r.hp-=d;r.t=.08;J.hit=.1;
  if(r.hp>0||!robos.includes(r))return;
  robos.splice(robos.indexOf(r),1);cena.remove(r.g);r.c.material.dispose();
  efeito(r.g.position.clone().setY(1.2),r.k.c,r.tipo==='chefe'?80:14);bip(130,.3,'sawtooth');
  J.abates++;J.pts+=r.k.pts+(cabeca?5:0);if(cabeca)J.cabecas++;if(r.tipo==='tanque')J.tanques++;
  if(r.tipo==='chefe'){avisar('CHEFÃO DERRUBADO! +1000');J.vida=J.max}
  if(Math.random()<.18)item(Math.random()<.5?'vida':'mun',r.g.position);
}
const ray=new THREE.Raycaster();
function tiro(){
  const a=ARMAS[J.arma];if(J.mun[J.arma]<=0){trocar(0);return}
  J.mun[J.arma]--;J.cad=a.cad;bip(a.som,.1,J.arma===2?'sawtooth':'square');flash.visible=true;
  cena.updateMatrixWorld();
  const frente=cam.getWorldDirection(V(0,0,0));let base=frente.clone(),melhor=.98;
  for(const r of robos){const v=r.g.position.clone().setY(1.3*r.k.e).sub(cam.position),dist=v.length(),k=v.normalize().dot(frente);if(k>melhor&&dist<70){melhor=k;base=v}}
  const alvos=paredes.concat(robos.flatMap(r=>[r.c,r.h]));
  for(let i=0;i<a.tiros;i++){
    const dir=base.clone().add(V(rnd(-1,1),rnd(-1,1),rnd(-1,1)).multiplyScalar(a.esp)).normalize();
    ray.set(cam.position,dir);ray.far=J.arma===2?35:120;
    const hit=ray.intersectObjects(alvos)[0];if(!hit)continue;
    efeito(hit.point,0xffee88,2);
    const r=robos.find(r=>r.c===hit.object||r.h===hit.object);
    if(r){const cab=hit.object===r.h;acertar(r,a.dano*J.forca*(cab?2.5:1),cab)}
  }
}
// controles
let joyId=null,olhar=null,ux=0,uy=0;const tec={};
function joy(e){const b=$('joy').getBoundingClientRect();let x=(e.clientX-b.left-60)/48,y=(e.clientY-b.top-60)/48;const m=Math.hypot(x,y);if(m>1){x/=m;y/=m}mx=x;my=y;$('pino').style.transform=`translate(${x*35}px,${y*35}px)`}
$('joy').onpointerdown=e=>{joyId=e.pointerId;$('joy').setPointerCapture(joyId);joy(e)};
$('joy').onpointermove=e=>{if(e.pointerId===joyId)joy(e)};
$('joy').onpointerup=$('joy').onpointercancel=()=>{joyId=null;mx=my=0;$('pino').style.transform=''};
for(const el of[R.domElement,$('fogo')]){
  el.addEventListener('pointerdown',e=>{el.setPointerCapture(e.pointerId);olhar=e.pointerId;ux=e.clientX;uy=e.clientY;if(el===$('fogo'))atira=true});
  el.addEventListener('pointermove',e=>{if(e.pointerId!==olhar)return;yaw-=(e.clientX-ux)*.006;pit=Math.max(-1,Math.min(1,pit-(e.clientY-uy)*.005));ux=e.clientX;uy=e.clientY});
  for(const n of['pointerup','pointercancel'])el.addEventListener(n,e=>{if(el===$('fogo'))atira=false;if(e.pointerId===olhar)olhar=null});
}
$('trocar').onpointerdown=proxima;$('pulo').onpointerdown=pular;$('carro').onpointerdown=entrar;
addEventListener('keydown',e=>{if(e.code==='Space')e.preventDefault();tec[e.code]=1;if(e.repeat)return;({KeyQ:proxima,KeyJ:pular,KeyE:entrar,KeyP:pausar}[e.code]||(()=>{}))()});
addEventListener('keyup',e=>tec[e.code]=0);
const rc=$('radar').getContext('2d');
function radar(){
  rc.clearRect(0,0,88,88);rc.fillStyle='#fff';rc.fillRect(42,42,5,5);
  const s=Math.sin(yaw),c=Math.cos(yaw);
  const ponto=(p,cor,t=4)=>{const dx=p.x-cam.position.x,dz=p.z-cam.position.z;let x=(dx*c-dz*s)*.7,y=(dx*s+dz*c)*.7;const m=Math.hypot(x,y);if(m>40){x*=40/m;y*=40/m}rc.fillStyle=cor;rc.fillRect(44+x-t/2,44+y-t/2,t,t)};
  itens.forEach(i=>ponto(i.m.position,i.tipo==='vida'?'#4f8':'#fd2',3));
  robos.forEach(r=>ponto(r.g.position,r.tipo==='chefe'?'#f0f':'#f44',r.tipo==='chefe'?9:4));
  if(!J.noCarro)ponto(carro.position,'#4af',7);
}
const DIA=new THREE.Color(0x87c5eb),TARDE=new THREE.Color(0xf08a5d),NOITE=new THREE.Color(0x0b1030);
function passo(dt){
  J.t+=dt;if(J.t>=DUR){J.t=DUR;fim(true);return}
  const p=cam.position;
  let ex=mx+(tec.KeyD?1:0)-(tec.KeyA?1:0),ez=my+(tec.KeyS?1:0)-(tec.KeyW?1:0);
  if(J.noCarro){
    J.vc+=(-ez*24-J.vc)*Math.min(1,dt*1.8);
    carro.rotation.y-=ex*dt*2*Math.max(-1,Math.min(1,J.vc/8));
    yaw-=ex*dt*2*Math.max(-1,Math.min(1,J.vc/8));
    const a=carro.rotation.y,antes=carro.position.clone();
    if(!andar(carro.position,-Math.sin(a)*J.vc*dt,-Math.cos(a)*J.vc*dt,1.5))J.vc*=.5;
    J.km+=antes.distanceTo(carro.position);
    p.set(carro.position.x+Math.sin(yaw)*6,4.2,carro.position.z+Math.cos(yaw)*6);
  }else{
    const s=Math.sin(yaw),c=Math.cos(yaw),n=Math.max(1,Math.hypot(ex,ez)),v=(Math.hypot(mx,my)>.95||tec.ShiftLeft?12:8)*dt/n;
    andar(p,(ex*c+ez*s)*v,(ez*c-ex*s)*v,.6);
    J.vy-=20*dt;J.y=Math.max(0,J.y+J.vy*dt);if(!J.y)J.vy=0;p.y=1.7+J.y;
  }
  cam.rotation.set(J.noCarro?Math.min(pit,0)-.2:pit,yaw,0);
  arma.visible=!J.noCarro;arma.position.set(.18,-.22,-.6+(J.cad>ARMAS[J.arma].cad-.05?.05:0));
  J.cad-=dt;J.dano-=dt;J.hit-=dt;J.av-=dt;if(J.cad<ARMAS[J.arma].cad-.06||J.noCarro)flash.visible=false;
  if((atira||tec.Space)&&J.cad<=0&&!J.noCarro)tiro();
  // ritmo dos 10 minutos
  const min=J.t/60;
  J.spawn-=dt;
  if(J.spawn<=0){
    J.spawn=Math.max(.9,3-min*.22);
    if(robos.length<Math.min(6+min*2.5,28)){const r=Math.random();robo(min>4&&r<.1?'tanque':min>2&&r<.28?'atirador':min>1&&r<.52?'rapido':'normal')}
  }
  if(!J.chefe&&J.t>=480){J.chefe=true;robo('chefe');avisar('⚠️ O CHEFÃO CHEGOU!');bip(90,1.2,'sawtooth',.12)}
  J.sup-=dt;if(J.sup<=0){J.sup=12;if(itens.length<22)item(Math.random()<.5?'vida':'mun',vaga(p,15,50,1))}
  const alvo=J.noCarro?carro.position:p;
  for(const r of[...robos]){
    if(!robos.includes(r))continue;
    const q=r.g.position,dx=alvo.x-q.x,dz=alvo.z-q.z,d=Math.hypot(dx,dz)||1,raio=.55*r.k.e;
    r.g.rotation.y=Math.atan2(dx,dz);r.t-=dt;r.cd-=dt;r.des-=dt;r.c.material.emissive.setHex(r.t>0?0xffffff:0);
    if(J.noCarro&&d<2+raio&&Math.abs(J.vc)>6){
      const antes=J.abates;acertar(r,r.tipo==='chefe'?15:20,false);J.vc*=.8;
      if(J.abates>antes)J.atrop++;else andar(q,-dx/d*4,-dz/d*4,raio);continue;
    }
    if((r.tipo==='atirador'||r.tipo==='chefe')&&d<35&&r.cd<=0){
      r.cd=r.tipo==='chefe'?1.1:2.6;
      const o=q.clone().setY(1.5*r.k.e),m=cx(.35,.35,.35,luz(0xff44ff),o.x,o.y,o.z);
      bolas.push({m,v:V(alvo.x,1.4,alvo.z).sub(o).normalize().multiplyScalar(17),t:3,d:r.tipo==='chefe'?15:9});bip(900,.15,'sine');
    }
    if(d>1.2+raio&&!(r.tipo==='atirador'&&d<18)){
      const sp=r.k.v*(1+min*.035)*dt;
      // preso num obstáculo: desvia de lado por um instante
      let vx=dx/d,vz=dz/d;if(r.des>0){vx=dz/d*r.lado;vz=-dx/d*r.lado}
      if(!andar(q,vx*sp,vz*sp,raio)){if(r.des<=0)r.des=.9;else r.lado*=-1}
      if(d>90)q.copy(vaga(p,30,50,raio));
    }else if(d<=1.2+raio){J.vida-=r.k.d*dt*(J.noCarro?.3:1);J.dano=.15}
  }
  for(let i=bolas.length-1;i>=0;i--){
    const b=bolas[i];b.t-=dt;b.m.position.addScaledVector(b.v,dt);
    const acertou=b.m.position.distanceTo(V(alvo.x,J.noCarro?1.4:p.y-.3,alvo.z))<1.1;
    if(acertou){J.vida-=b.d*(J.noCarro?.5:1);J.dano=.2;bip(100,.2,'sawtooth')}
    if(acertou||b.t<=0||colide(b.m.position,.1)){cena.remove(b.m);bolas.splice(i,1)}
  }
  for(let i=itens.length-1;i>=0;i--){
    const it=itens[i];it.m.rotation.y+=dt*2;
    if(Math.hypot(it.m.position.x-alvo.x,it.m.position.z-alvo.z)<(J.noCarro?2.6:1.4)){
      if(it.tipo==='vida'){J.vida=Math.min(J.max,J.vida+35);avisar('+35 vida')}
      else{J.mun[1]+=90;J.mun[2]+=16;avisar('+ munição')}
      bip(1400,.2,'sine');cena.remove(it.m);itens.splice(i,1);
    }
  }
  const m=MISSOES[J.mis];
  if(m&&m[1](J)>=m[2]){J.mis++;J.pts+=200;J.forca+=.15;J.max+=15;J.vida=J.max;J.mun[1]+=90;J.mun[2]+=16;avisar('Missão cumprida! Dano e vida ⬆️');bip(1600,.5,'triangle')}
  if(J.vida<=0){J.vida=0;fim(false)}
}
function hud(){
  const a=ARMAS[J.arma],m=MISSOES[J.mis];
  $('vida').textContent=`❤️ ${Math.ceil(J.vida)}/${J.max}`;
  $('placar').textContent=`⭐ ${J.pts} · 🤖 ${J.abates}`;
  $('relogio').textContent=relogio(Math.ceil(DUR-J.t));
  const chefe=robos.find(r=>r.tipo==='chefe');
  $('missao').textContent=(chefe?`CHEFÃO ${Math.ceil(chefe.hp/TIPOS.chefe.hp*100)}% · `:'')+(m?`🎯 ${m[0]} (${Math.min(m[2],Math.floor(m[1](J)))}/${m[2]})`:'Todas as missões feitas!')+` · ${J.noCarro?'🚙':a.n+' '+(a.mun===Infinity?'∞':J.mun[J.arma])}`;
  $('aviso').style.opacity=J.av>0?1:0;
  $('mira').className='h'+(J.hit>0?' acerto':'');$('mira').style.display=J.noCarro?'none':'';
  $('carro').style.display=J.noCarro||Math.hypot(cam.position.x-carro.position.x,cam.position.z-carro.position.z)<5?'':'none';
  $('carro').textContent=J.noCarro?'SAIR':'CARRO';
  $('dano').style.opacity=J.dano>0&&estado==='jogo'?.3:0;
  // dia → tarde → noite
  const k=J.t/DUR,ceu=cena.background;
  if(k<.6)ceu.copy(DIA).lerp(TARDE,Math.max(0,(k-.3)/.3));else ceu.copy(TARDE).lerp(NOITE,Math.min(1,(k-.6)/.25));
  cena.fog.color.copy(ceu);const l=1-Math.max(0,Math.min(1,(k-.5)/.35))*.55;hemi.intensity=.9*l;sol.intensity=.6*l;
  radar();
}
let antes=performance.now();
function loop(ag){
  requestAnimationFrame(loop);let dt=Math.min((ag-antes)/1000,.25);antes=ag;
  // passos pequenos: o relógio segue o tempo real mesmo com poucos quadros
  while(dt>0&&estado==='jogo'){const h=Math.min(dt,.05);passo(h);dt-=h}
  for(let i=parts.length-1;i>=0;i--){const q=parts[i];if(estado==='pausa')break;q.t-=.016;q.v.y-=.3;q.m.position.addScaledVector(q.v,.016);if(q.t<=0){cena.remove(q.m);parts.splice(i,1)}}
  if(J)hud();R.render(cena,cam);
}
comecar();estado='menu';$('tela').style.display='flex';ac=null;requestAnimationFrame(loop);
</script>
</body>
</html>
