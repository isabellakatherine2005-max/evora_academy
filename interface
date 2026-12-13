(function(){var b=document.getElementById('authEye'),i=document.getElementById('authPassword'),sc=document.getElementById('authScreen');if(!b||!i||!sc)return;b.addEventListener('click',function(){var show=i.type==='password';i.type=show?'text':'password';b.classList.toggle('on',show);b.setAttribute('aria-pressed',String(show));b.setAttribute('aria-label',show?'Ocultar senha':'Mostrar senha')});})();
;
/* Évora · mascote v3 (mola, inclinação 3D, reações) */
(function(){
var sc=document.getElementById('authScreen'),o=sc&&sc.querySelector('.lg-owl'),body=o&&o.querySelector('.lg-body'),eyes=o&&o.querySelector('.lg-eyes');
if(!sc||!o||!body||!eyes||!window.matchMedia)return;
var reduce=matchMedia('(prefers-reduced-motion:reduce)').matches,fine=matchMedia('(hover:hover) and (pointer:fine)').matches;
var pw=document.getElementById('authPassword'),cf=document.getElementById('authConfirm'),eye=document.getElementById('authEye'),fb=document.getElementById('authFeedback');
var locked=false,idle=0,raf=0,mx=0,my=0;
/* estado da mola: alvo (t) e atual (c) */
var t={px:0,py:0,rot:0,rx:0,ry:0,lx:0,ly:0},c={px:0,py:0,rot:0,rx:0,ry:0,lx:0,ly:0},imp={py:0,rot:0};
function clamp(v){return Math.max(-1,Math.min(1,v))}
function tick(){
 raf=0;var busy=false,k;
 for(k in t){var d=t[k]-c[k];if(Math.abs(d)>.02){c[k]+=d*(k==='lx'||k==='ly'?.26:.085);busy=true}else c[k]=t[k]}
 imp.py*=.86;imp.rot*=.88;if(Math.abs(imp.py)>.05||Math.abs(imp.rot)>.05)busy=true;else{imp.py=0;imp.rot=0}
 o.style.setProperty('--px',c.px.toFixed(2)+'px');
 o.style.setProperty('--py',(c.py+imp.py).toFixed(2)+'px');
 o.style.setProperty('--rot',(c.rot+imp.rot).toFixed(2)+'deg');
 o.style.setProperty('--rx',c.rx.toFixed(2)+'deg');
 o.style.setProperty('--ry',c.ry.toFixed(2)+'deg');
 eyes.style.setProperty('--lx',c.lx.toFixed(2)+'px');
 eyes.style.setProperty('--ly',c.ly.toFixed(2)+'px');
 if(busy)raf=requestAnimationFrame(tick)
}
function kick(){if(!raf&&!reduce)raf=requestAnimationFrame(tick)}
/* paralaxe + inclinação 3D conforme o mouse na tela */
if(fine&&!reduce){
 sc.addEventListener('pointermove',function(e){var r=sc.getBoundingClientRect(),x=((e.clientX-r.left)/r.width-.5)*2,y=((e.clientY-r.top)/r.height-.5)*2;t.px=x*14;t.py=y*8;t.rot=x*2.2;t.ry=x*10;t.rx=-y*7;kick()});
 sc.addEventListener('pointerleave',function(){t.px=t.py=t.rot=t.ry=t.rx=0;kick()})
}
/* pupilas */
function apply(){var r=o.getBoundingClientRect();if(!r.width)return;var k=r.width/490,nx=clamp((mx-(r.left+r.width/2))/(innerWidth*.45)),ny=clamp((my-(r.top+r.height*.42))/(innerHeight*.45));t.lx=nx*(nx<0?9:11)*k;t.ly=ny*(ny<0?2.5:9)*k;kick()}
var pend=0;function look(x,y){if(reduce)return;mx=x;my=y;body.classList.add('tracking');clearTimeout(idle);idle=setTimeout(function(){if(locked)return;body.classList.remove('tracking');t.lx=0;t.ly=0;kick()},4500);if(!pend){pend=1;requestAnimationFrame(function(){pend=0;apply()})}}
if(fine)document.addEventListener('pointermove',function(e){if(sc.hidden||locked)return;look(e.clientX,e.clientY)});
function isPass(x){return x===pw||x===cf}
function aim(x){var r=x.getBoundingClientRect(),n=Math.min(1,(x.value||'').length/26);look(r.left+18+n*Math.max(0,r.width-36),r.top+r.height/2)}
function shy(on){body.classList.toggle('shy',on)}
function perk(){if(reduce)return;imp.py=-6;imp.rot=(Math.random()<.5?-1:1)*1.6;kick()}
sc.addEventListener('focusin',function(e){var x=e.target;if(!x||x.tagName!=='INPUT')return;perk();if(isPass(x)&&x.type==='password'){shy(true);return}locked=true;aim(x)});
sc.addEventListener('focusout',function(e){if(isPass(e.target))shy(false);locked=false});
sc.addEventListener('input',function(e){var x=e.target;if(!x||x.tagName!=='INPUT')return;if(!reduce){imp.py=-3.2;imp.rot=(Math.random()-.5)*2.6;kick()}if(!isPass(x))aim(x)});
if(eye)eye.addEventListener('click',function(){setTimeout(function(){if(document.activeElement===pw||document.activeElement===eye)shy(pw.type==='password')},0)});
if(reduce)return;
/* ações da coruja */
var ACTS=['hop','nope','curious','ruffle','twirl'],NAMES={'lg-hop':1,'lg-nope':1,'lg-curious':1,'lg-ruffle':1,'lg-twirl':1};
function play(n){o.classList.remove.apply(o.classList,ACTS);void o.offsetWidth;o.classList.add(n)}
o.addEventListener('animationend',function(e){if(e.target===o&&NAMES[e.animationName])o.classList.remove.apply(o.classList,ACTS)});
var cols=['#B49AFF','#C4B5FD','#EDE5FF','#F1C86E','#9FD3FF'];
function burst(n){var k=Math.max(.6,o.offsetWidth/300),f=document.createDocumentFragment();for(var i=0;i<n;i++){var s=document.createElement('i'),a=Math.PI*2*i/n+Math.random()*.6,d=(80+Math.random()*90)*k;s.className='lg-burst';s.style.setProperty('--dx',(Math.cos(a)*d).toFixed(1)+'px');s.style.setProperty('--dy',(Math.sin(a)*d-30*k).toFixed(1)+'px');s.style.setProperty('--r',Math.round(Math.random()*90)+'deg');s.style.setProperty('--s',((6+Math.random()*9)*k).toFixed(1)+'px');s.style.setProperty('--c',cols[i%cols.length]);s.addEventListener('animationend',function(){this.remove()});f.appendChild(s)}o.appendChild(f)}
var last=0;
o.addEventListener('click',function(){var n=Date.now();if(n-last<420){play('twirl');burst(18)}else{play('hop');burst(9)}last=n});
if(fb&&window.MutationObserver)new MutationObserver(function(){if(!fb.textContent.trim()||sc.hidden)return;if(fb.classList.contains('error'))play('nope');else if(fb.classList.contains('success')){play('hop');burst(16)}}).observe(fb,{childList:true,characterData:true,subtree:true,attributes:true,attributeFilter:['class']});
/* vida própria: de tempos em tempos inclina a cabeça ou se sacode */
(function loop(){setTimeout(function(){if(!document.hidden&&!sc.hidden&&!locked&&!body.classList.contains('shy')&&!ACTS.some(function(a){return o.classList.contains(a)}))play(Math.random()<.62?'curious':'ruffle');loop()},7000+Math.random()*6000)})();
/* poeira de estrelas ao fundo */
var dust=document.createElement('div');dust.className='lg-dust';dust.setAttribute('aria-hidden','true');
for(var i=0;i<18;i++){var p=document.createElement('i');p.style.cssText='--x:'+(Math.random()*100).toFixed(1)+'%;--y:'+(10+Math.random()*85).toFixed(1)+'%;--s:'+(2+Math.random()*3.5).toFixed(1)+'px;--o:'+(.25+Math.random()*.5).toFixed(2)+';--d:'+(7+Math.random()*7).toFixed(1)+'s;--dl:-'+(Math.random()*12).toFixed(1)+'s;--dx:'+((Math.random()-.5)*50).toFixed(0)+'px';dust.appendChild(p)}
sc.insertBefore(dust,sc.firstChild);
})();
;
/* Évora · site v3 (entrada escalonada, contagem, holofote, faíscas) */
(function(){
var content=document.getElementById('content'),label=document.getElementById('pageLabel');
if(!content||!window.matchMedia||matchMedia('(prefers-reduced-motion:reduce)').matches)return;
var fine=matchMedia('(hover:hover) and (pointer:fine)').matches,lastKey='',tm=0;
var SEL='.intro,.hero,.metric,.card:not(.metric),.day,.notes,.subject-card,.week-label';
function ease(x){return 1-Math.pow(1-x,3)}
function countUp(el,delay){
 if(el.children.length)return;var txt=el.textContent,m=/^(\d+)([.,]?)(\d*)(\D.*)?$/.exec(txt.trim());if(!m)return;
 var dec=m[3].length,sep=m[2]||',',target=parseFloat(m[1]+'.'+(m[3]||'0')),suf=m[4]||'';
 if(!isFinite(target)||target===0)return;
 var t0=0,dur=750;
 function f(ts){
  if(!el.isConnected)return;if(!t0)t0=ts;var p=Math.min(1,Math.max(0,(ts-t0-delay)/dur));
  if(p<=0){el.textContent=(0).toFixed(dec).replace('.',sep)+suf;requestAnimationFrame(f);return}
  if(p>=1){el.textContent=txt;return}
  el.textContent=(target*ease(p)).toFixed(dec).replace('.',sep)+suf;requestAnimationFrame(f)
 }
 requestAnimationFrame(f)
}
function onRender(){
 var h=content.querySelector('h2'),key=(label?label.textContent:'')+'|'+(h?h.textContent:'');
 if(key===lastKey)return;lastKey=key;
 var i=0;content.querySelectorAll(SEL).forEach(function(el){el.style.setProperty('--i',Math.min(i++,14))});
 content.classList.add('enter');clearTimeout(tm);tm=setTimeout(function(){content.classList.remove('enter')},1300);
 content.querySelectorAll('.number').forEach(function(el,n){countUp(el,120+n*70)})
}
if(window.MutationObserver)new MutationObserver(onRender).observe(content,{childList:true});
/* holofote que segue o mouse */
if(fine){var raf=0,ev=null;
 content.addEventListener('pointermove',function(e){ev=e;if(raf)return;raf=requestAnimationFrame(function(){raf=0;var c=ev.target.closest&&ev.target.closest('.card,.day,.notes');if(!c)return;var r=c.getBoundingClientRect();c.style.setProperty('--mx',(ev.clientX-r.left)+'px');c.style.setProperty('--my',(ev.clientY-r.top)+'px')})});
 content.addEventListener('pointerout',function(e){var c=e.target.closest&&e.target.closest('.card,.day,.notes');if(c&&!c.contains(e.relatedTarget)){c.style.removeProperty('--mx');c.style.removeProperty('--my')}})
}
/* faíscas ao marcar algo como concluído */
document.addEventListener('change',function(e){
 var x=e.target;if(!x||x.type!=='checkbox'||!x.checked||!content.contains(x))return;
 var r=x.getBoundingClientRect();if(!r.width)return;var cx=r.left+r.width/2,cy=r.top+r.height/2,cols=['#86C9A3','#C4B5FD','#EAC779','#B49AFF'];
 for(var i=0;i<9;i++){var s=document.createElement('i'),a=Math.PI*2*i/9+Math.random()*.5,d=22+Math.random()*26;s.className='ev-spark';s.style.left=cx+'px';s.style.top=cy+'px';s.style.setProperty('--dx',(Math.cos(a)*d).toFixed(1)+'px');s.style.setProperty('--dy',(Math.sin(a)*d).toFixed(1)+'px');s.style.setProperty('--s',(5+Math.random()*5).toFixed(1)+'px');s.style.setProperty('--c',cols[i%cols.length]);s.addEventListener('animationend',function(){this.remove()});document.body.appendChild(s)}
},true);
})();
;
/* Évora · mascote acena e pisca o olho (apenas visual) */
(function(){
var sc=document.getElementById('authScreen'),body=sc&&sc.querySelector('.lg-body');
if(!sc||!body||!window.matchMedia||matchMedia('(prefers-reduced-motion:reduce)').matches)return;
var timer=0;
function busy(){var a=document.activeElement;return sc.hidden||document.hidden||body.classList.contains('shy')||body.classList.contains('waving')||(a&&a.tagName==='INPUT')}
function stop(){clearTimeout(timer);body.classList.remove('waving','winking')}
function greet(){if(busy())return;body.classList.add('waving');timer=setTimeout(function(){if(body.classList.contains('waving'))body.classList.add('winking')},1500)}
body.addEventListener('animationend',function(e){if(e.animationName==='lg-arm')stop();else if(e.animationName==='lg-wink')body.classList.remove('winking')});
sc.addEventListener('focusin',function(e){if(e.target&&e.target.tagName==='INPUT')stop()});
(function loop(){setTimeout(function(){greet();loop()},15000+Math.random()*9000)})();
setTimeout(greet,1800);
if(window.MutationObserver)new MutationObserver(function(){if(sc.hidden)stop();else setTimeout(greet,900)}).observe(sc,{attributes:true,attributeFilter:['hidden']});
})();
