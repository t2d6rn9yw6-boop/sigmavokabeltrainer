<!DOCTYPE html>
<html lang="de"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><title>Vokabeltrainer Französisch</title>
<style>
:root{--bg:#f5f6fa;--card:#fff;--fg:#1c2033;--mut:#6b7085;--acc:#3b4cca;--line:#dfe1ea;--ok:#1f8a5b;--no:#c2453b}
@media(prefers-color-scheme:dark){:root{--bg:#12141c;--card:#1d202c;--fg:#eceef6;--mut:#9aa0b6;--acc:#8592f5;--line:#32364a;--ok:#46c28a;--no:#ef7a70}}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--fg);font:17px/1.45 -apple-system,system-ui,sans-serif;padding:max(16px,env(safe-area-inset-top)) 16px 40px}
main{max-width:560px;margin:auto}h1{font-size:22px;margin:4px 0 12px}
nav{display:flex;gap:8px;margin-bottom:16px}button{font:inherit;border:1px solid var(--line);background:var(--card);color:var(--fg);border-radius:12px;padding:12px 14px;min-height:46px;cursor:pointer}
nav button{flex:1}button.on,button.main{background:var(--acc);border-color:var(--acc);color:var(--bg)}
input,textarea{font:inherit;width:100%;padding:12px;border-radius:12px;border:1px solid var(--line);background:var(--card);color:var(--fg);margin-bottom:8px}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:32px 16px;text-align:center;margin-bottom:12px}
.word{font-size:32px;font-weight:600;overflow-wrap:anywhere}.sol{font-size:26px;margin-top:16px;color:var(--acc)}
.mut{color:var(--mut);font-size:14px}.row{display:flex;gap:8px}.row>*{flex:1}
li{display:flex;justify-content:space-between;align-items:center;gap:8px;border-bottom:1px solid var(--line);padding:6px 0}ul{list-style:none;padding:0}
</style></head><body><main>
<h1>Vokabeltrainer 🇫🇷</h1>
<nav><button data-v="learn" class="on">Lernen</button><button data-v="add">Neu</button><button data-v="list">Wörter</button></nav>
<div id="view"><p class="mut">Lädt …</p></div><p class="mut" id="status"></p>
</main>
<script>
const DAYS=[0,1,3,7,14,30],KEY='vok1';
let words=[],view='learn',open=false,dir='de',col=null,ready=false,cur=null;
const $=s=>document.querySelector(s);
const el=(t,p={},...k)=>{const e=Object.assign(document.createElement(t),p);e.append(...k);return e};
const today=()=>{const d=new Date();return Math.floor((d.getTime()-d.getTimezoneOffset()*6e4)/864e5)};
const local=()=>{if(!col)try{localStorage.setItem(KEY,JSON.stringify(words))}catch(e){}};
const fail=()=>$('#status').textContent='Speichern hat nicht geklappt. Bitte prüfe deine Verbindung.';
async function save(w){if(col){try{const {id,...d}=w;await col.doc(id).set(d)}catch(e){fail()}}else local()}
async function remove(w){words=words.filter(x=>x.id!==w.id);render();if(col){try{await col.doc(w.id).delete()}catch(e){fail()}}else local()}
function add(fr,de){fr=fr.trim();de=de.trim();if(!fr||!de)return false;
 const w={id:Date.now().toString(36)+Math.random().toString(36).slice(2,7),fr,de,box:0,due:today()};words.push(w);save(w);return true}
function say(t){if(!window.speechSynthesis)return;speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(t);u.lang='fr-FR';speechSynthesis.speak(u)}
function btn(t,f,c){return el('button',{textContent:t,onclick:f,className:c||''})}
function rate(ok){cur.box=ok?Math.min(cur.box+1,5):0;cur.due=today()+(ok?DAYS[cur.box]:0);save(cur);
 if(!ok){words=words.filter(x=>x!==cur).concat(cur)}open=false;render()}
function render(){
 if(!ready)return;const v=$('#view');v.textContent='';
 if(view==='learn'){
  if(!words.length){v.append(el('p',{textContent:'Noch keine Wörter. Füge unter „Neu“ eigene hinzu oder starte mit Beispielen.'}),btn('10 Beispielwörter laden',()=>{[['bonjour','hallo'],['merci','danke'],['la maison','das Haus'],['le livre','das Buch'],["l'eau (f)",'das Wasser'],['manger','essen'],['aller','gehen'],['aujourd’hui','heute'],['demain','morgen'],['s’il vous plaît','bitte']].forEach(a=>add(...a));render()},'main'));return}
  const due=words.filter(w=>w.due<=today());cur=due[0];
  const toggle=btn(dir==='de'?'Deutsch → Französisch':'Französisch → Deutsch',()=>{dir=dir==='de'?'fr':'de';open=false;render()});
  if(!cur){v.append(el('div',{className:'card'},el('div',{className:'word',textContent:'Fertig! 🎉'}),el('p',{className:'mut',textContent:'Heute ist nichts mehr fällig.'})));return}
  const c=el('div',{className:'card'},el('div',{className:'mut',textContent:'Noch '+due.length+' fällig · Fach '+(cur.box+1)+' von 6'}),el('div',{className:'word',textContent:dir==='de'?cur.de:cur.fr}));
  if(open)c.append(el('div',{className:'sol',textContent:dir==='de'?cur.fr:cur.de}));
  v.append(c);
  if(open){const r=el('div',{className:'row'},btn('✗ Nochmal',()=>rate(false)),btn('✓ Gewusst',()=>rate(true),'main'));v.append(r,el('p'))}
  else v.append(el('div',{className:'row'},btn('Lösung zeigen',()=>{open=true;render()},'main')),el('p'));
  const extra=el('div',{className:'row'},toggle);if(dir==='fr'||open)extra.append(btn('🔊 Anhören',()=>say(cur.fr)));v.append(extra);
 }else if(view==='add'){
  const fr=el('input',{placeholder:'Französisch',autocapitalize:'none',lang:'fr'}),de=el('input',{placeholder:'Deutsch'}),msg=el('p',{className:'mut'});
  const go=()=>{if(add(fr.value,de.value)){msg.textContent='Gespeichert: '+fr.value;fr.value=de.value='';fr.focus()}else msg.textContent='Bitte beide Felder ausfüllen.'};
  const bulk=el('textarea',{rows:5,placeholder:'Mehrere auf einmal, je Zeile:\nle chat = die Katze'});
  v.append(fr,de,btn('Hinzufügen',go,'main'),msg,bulk,btn('Liste importieren',()=>{let n=0;const rest=[];bulk.value.split('\n').forEach(l=>{const i=l.indexOf('=');if(i>0&&add(l.slice(0,i),l.slice(i+1)))n++;else if(l.trim())rest.push(l)});bulk.value=rest.join('\n');msg.textContent=n+' importiert'+(rest.length?', '+rest.length+' Zeilen ohne „=“ übrig':'')}));
 }else{
  const u=el('ul');words.slice().sort((a,b)=>a.fr.localeCompare(b.fr,'fr')).forEach(w=>{const b=btn('Löschen',()=>{if(b.textContent==='Sicher?')remove(w);else b.textContent='Sicher?'});u.append(el('li',{},el('span',{textContent:w.fr+' – '+w.de}),b))});
  v.append(el('p',{className:'mut',textContent:words.length+' Wörter'}),u);
 }
}
document.querySelectorAll('nav button').forEach(b=>b.onclick=()=>{view=b.dataset.v;open=false;document.querySelectorAll('nav button').forEach(x=>x.classList.toggle('on',x===b));render()});
function localStart(){try{words=JSON.parse(localStorage.getItem(KEY))||[]}catch(e){}ready=true;$('#status').textContent='Wörter werden nur auf diesem Gerät gespeichert.';render()}
(async()=>{
 if(!window.claude)return localStart();
 try{
  const db=await claude.use('db'),user=await claude.use('user');
  if(!db||!user)return localStart();
  col=db.collection('data/users/'+await user.id()+'/words');
  const t=setTimeout(()=>{if(!ready)$('#view').textContent='Deine Wörter laden nicht. Bitte prüfe die Verbindung.'},10000);
  col.onSnapshot(s=>{if(!s.docs.length&&s.metadata&&s.metadata.fromCache)return;clearTimeout(t);
   const order=words.map(w=>w.id);words=s.docs.map(d=>({id:d.id,...d.data()}));
   words.sort((a,b)=>(order.indexOf(a.id)>>>0)-(order.indexOf(b.id)>>>0));
   const first=!ready;ready=true;if(first||view!=='add')render()},()=>{clearTimeout(t);$('#view').textContent='Deine Wörter konnten nicht geladen werden.'});
 }catch(e){col=null;localStart()}
})();
</script></body></html>
