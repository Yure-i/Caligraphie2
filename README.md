<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Le rouleau de Yūrei</title>
<meta name="claude:search" content="Jeu d’écriture japonaise sur un rouleau fantôme (yūrei), sur fond de feuillage. On retrace à la souris ou au doigt des hiragana, des katakana et des kanji des éléments, puis on obtient une note et un rang.">
<link href="https://fonts.googleapis.com/css2?family=Yuji+Syuku&family=Zen+Kaku+Gothic+New:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{box-sizing:border-box;--fond:#17351f;--texte:#f2f7e8;--papier:#dce6ea;--encre:#1b1612;--sceau:#b3261e;--bois:#2f2a38;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:inherit}
body{margin:0;min-height:100vh;background:var(--fond) url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cdefs%3E%3Cg id='f'%3E%3Cpath d='M0-32C22-18 22 14 0 32C-22 14-22-18 0-32Z'/%3E%3Cpath d='M0-26V40M0-8L11-17M0 6L-12-4M0 18L10 9' stroke='%2317351f' stroke-width='2' fill='none'/%3E%3C/g%3E%3C/defs%3E%3Cuse href='%23f' fill='%232f6b34' transform='translate(40 42) rotate(35)'/%3E%3Cuse href='%23f' fill='%23245a2c' transform='translate(118 70) rotate(-50)'/%3E%3Cuse href='%23f' fill='%233d7a35' transform='translate(62 122) rotate(110) scale(.8)'/%3E%3Cuse href='%23f' fill='%23275f30' transform='translate(136 138) rotate(15) scale(.7)'/%3E%3C/svg%3E");color:var(--texte);font-family:"Zen Kaku Gothic New",sans-serif;text-align:center}
main{max-width:600px;margin:auto;padding:20px 14px;text-shadow:0 1px 4px #000}
.rang button{background-color:#10240f}
.papier{text-shadow:none}
.rang button[aria-pressed="true"],.rang button.fort{background-color:var(--sceau)}
.papier .rang button:not(.fort){background:#eef5f7;color:var(--encre)}
h1{font:400 2.2rem "Yuji Syuku",serif;margin:0}
p{margin:8px 0}
.rang{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin:12px 0}
button{font:700 .95rem "Zen Kaku Gothic New",sans-serif;padding:9px 14px;border:2px solid var(--papier);background:none;color:var(--texte);border-radius:4px;cursor:pointer}
button[aria-pressed="true"],button.fort{background:var(--sceau);border-color:var(--sceau);color:#fff}
button:focus-visible{outline:3px solid #fff;outline-offset:2px}
.baton{height:28px;border-radius:14px;background:linear-gradient(#8a5528,var(--bois) 50%,#2e190b);position:relative;z-index:1}
.papier{position:relative;margin:-8px 18px;background:radial-gradient(circle at 12% 10%,#a8e6ff 0,transparent 22%),radial-gradient(circle at 90% 82%,#b9d4ff 0,transparent 25%),linear-gradient(var(--papier),#eef3f4 45%,#b7b9d0);color:var(--encre);padding:22px 12px;box-shadow:0 0 28px #bfeaff,inset 18px 0 24px -18px #4b4a78,inset -18px 0 24px -18px #4b4a78;animation:ouvre .8s ease-out}
@keyframes ouvre{from{clip-path:inset(0 0 100% 0)}to{clip-path:inset(0)}}
@media(prefers-reduced-motion:reduce){.papier{animation:none}}
.papier button{color:var(--encre);border-color:var(--encre)}
.papier button.fort{color:#fff;border-color:var(--sceau)}
#nom{font-size:1.3rem;font-weight:700}
.zone{position:relative;width:min(100%,380px);aspect-ratio:1;margin:10px auto;border:2px solid var(--sceau)}
canvas{position:absolute;inset:0;width:100%;height:100%}
#dessin{touch-action:none;cursor:crosshair}
#note{min-height:3em;font-weight:700}
[hidden]{display:none!important}
input{font:inherit;padding:9px;border-radius:4px;border:2px solid #10240f;max-width:100%}
.copie{background:#fff;color:#1b1612;text-shadow:none;text-align:left;padding:14px;margin:14px 0;border-left:6px solid var(--sceau);overflow-wrap:anywhere}
.ame{position:absolute;width:18px;height:18px;border-radius:50% 0 50% 50%;background:#e8fbff;box-shadow:0 0 14px 7px #67c8ee;transform:rotate(-45deg);pointer-events:none;animation:flotte 4s ease-in-out infinite alternate}
@keyframes flotte{to{translate:0 -14px;opacity:.6}}
@media(prefers-reduced-motion:reduce){.ame{animation:none}}
</style>
</head>
<body>
<main>
<h1>Le rouleau de Yūrei</h1>
<p>Recopie le signe à l’encre pour monter en rang.</p>
<div class="rang" id="series"></div>
<div class="rang" id="entree"><input id="candidat" maxlength="30" placeholder="Ton prénom" aria-label="Ton prénom"><button id="examen" class="fort">Passer l’examen</button></div>
<p>Examen : 10 signes sans modèle, note sur 20. À la fin, envoie une capture de ton bulletin à l’auteur du site.</p>
<div class="baton"></div>
<section class="papier">
  <span class="ame" style="left:16px;top:70px" aria-hidden="true"></span>
  <span class="ame" style="right:18px;top:150px;animation-delay:-2s" aria-hidden="true"></span>
  <div id="nom"></div>
  <div class="zone"><canvas id="modele" width="400" height="400"></canvas><canvas id="dessin" width="400" height="400" aria-label="Zone d’écriture"></canvas></div>
  <div class="rang">
    <button id="annuler">Annuler le trait</button>
    <button id="effacer">Effacer</button>
    <button id="guide" aria-pressed="false">Cacher le modèle</button>
  </div>
  <div class="rang">
    <button id="valider" class="fort">Valider</button>
    <button id="suivant">Signe suivant</button>
  </div>
  <p id="note" aria-live="polite"></p>
</section>
<div class="baton"></div>
<p id="score"></p>
<div class="copie" id="bulletin" aria-live="polite" hidden></div>
<div class="copie" id="registre" hidden></div>
</main>
<script>
const liste = s => s.split(" ").map(x => x.split(":"));
const SERIES = {
  "Hiragana": liste("あ:a い:i う:u え:e お:o か:ka き:ki く:ku け:ke こ:ko さ:sa し:shi す:su せ:se そ:so た:ta ち:chi つ:tsu て:te と:to な:na に:ni ぬ:nu ね:ne の:no は:ha ひ:hi ふ:fu へ:he ほ:ho ま:ma み:mi む:mu め:me も:mo や:ya ゆ:yu よ:yo ら:ra り:ri る:ru れ:re ろ:ro わ:wa を:wo ん:n"),
  "Katakana": liste("ア:a イ:i ウ:u エ:e オ:o カ:ka キ:ki ク:ku ケ:ke コ:ko サ:sa シ:shi ス:su セ:se ソ:so タ:ta チ:chi ツ:tsu テ:te ト:to ナ:na ニ:ni ヌ:nu ネ:ne ノ:no ハ:ha ヒ:hi フ:fu ヘ:he ホ:ho マ:ma ミ:mi ム:mu メ:me モ:mo ヤ:ya ユ:yu ヨ:yo ラ:ra リ:ri ル:ru レ:re ロ:ro ワ:wa ヲ:wo ン:n"),
  "Éléments ninja": liste("火:feu 水:eau 風:vent 土:terre 雷:foudre 忍:ninja 力:force 心:cœur")
};
const $ = id => document.getElementById(id);
const m = $("modele").getContext("2d"), d = $("dessin").getContext("2d");
let serie = "Hiragana", i = 0, traits = [], actif = null, cache = false, reussis = new Set();

function glyphe(ctx, couleur){
  ctx.fillStyle = couleur;
  ctx.font = '300px "Yuji Syuku", serif';
  ctx.textAlign = "center"; ctx.textBaseline = "middle";
  ctx.fillText(SERIES[serie][i][0], 200, 210);
}
function fond(){
  m.clearRect(0,0,400,400);
  m.strokeStyle = "rgba(179,38,30,.35)"; m.setLineDash([8,8]);
  m.beginPath(); m.moveTo(200,0); m.lineTo(200,400); m.moveTo(0,200); m.lineTo(400,200); m.stroke();
  if(!cache) glyphe(m, "rgba(27,22,18,.18)");
}
function trace(ctx, largeur){
  ctx.lineWidth = largeur; ctx.lineCap = ctx.lineJoin = "round"; ctx.strokeStyle = "#1b1612";
  for(const t of traits){
    ctx.beginPath(); ctx.moveTo(...t[0]);
    for(const p of t) ctx.lineTo(...p);
    ctx.stroke();
  }
}
function redessine(){ d.clearRect(0,0,400,400); trace(d,18); }
function affiche(){
  const [signe, lecture] = SERIES[serie][i];
  $("nom").textContent = cache ? "Écris : " + lecture : signe + " se lit « " + lecture + " »";
  fond();
}
function nouveau(){ traits = []; actif = null; $("note").textContent = ""; redessine(); affiche(); }

function pos(e){
  const r = $("dessin").getBoundingClientRect();
  return [(e.clientX-r.left)*400/r.width, (e.clientY-r.top)*400/r.height];
}
$("dessin").onpointerdown = e => { e.target.setPointerCapture(e.pointerId); actif = [pos(e)]; traits.push(actif); redessine(); };
$("dessin").onpointermove = e => { if(actif){ actif.push(pos(e)); redessine(); } };
$("dessin").onpointerup = $("dessin").onpointercancel = () => actif = null;

// Deux mesures : part du modèle couverte, et part de l'encre proche du modèle
function masque(dessiner){
  const c = document.createElement("canvas"); c.width = c.height = 400;
  const x = c.getContext("2d", {willReadFrequently:true});
  dessiner(x);
  const px = x.getImageData(0,0,400,400).data;
  return k => px[k*4+3] > 100;
}
let exam = null;
function question(){
  i = exam.ordre[exam.notes.length]; nouveau();
  $("note").textContent = "Question " + (exam.notes.length+1) + " sur 10";
}
function mode(on){
  $("series").hidden = $("entree").hidden = $("guide").hidden = $("score").hidden = on;
  $("suivant").textContent = on ? "Je ne sais pas" : "Signe suivant";
}
$("examen").onclick = () => {
  const nom = $("candidat").value.trim();
  if(!nom){ $("candidat").focus(); $("note").textContent = "Écris ton prénom pour commencer l’examen."; return; }
  const ordre = SERIES[serie].map((_,k) => [Math.random(),k]).sort((a,b) => a[0]-b[0]).slice(0,10).map(x => x[1]);
  while(ordre.length < 10) ordre.push(ordre[ordre.length % SERIES[serie].length]);
  exam = {nom, ordre, notes:[], avant:cache}; cache = true; $("bulletin").hidden = true; mode(true); question();
};
function ligne(boite, texte){ const p = document.createElement("p"); p.textContent = texte; boite.append(p); }
async function repondre(n){
  exam.notes.push(n);
  if(exam.notes.length < 10) return question();
  const fini = exam; exam = null;
  const sur20 = Math.round(fini.notes.reduce((a,b) => a+b, 0) / 50 * 2) / 2;
  const mention = sur20>=16 ? "Très bien" : sur20>=14 ? "Bien" : sur20>=12 ? "Assez bien" : sur20>=10 ? "Passable" : "À repasser";
  const detail = fini.ordre.map((k,q) => SERIES[serie][k][0] + " " + fini.notes[q] + "/100").join(", ");
  cache = fini.avant; mode(false); nouveau();
  const b = $("bulletin"); b.textContent = ""; b.hidden = false;
  ligne(b, "Bulletin de " + fini.nom + " (" + serie + ")");
  ligne(b, "Note : " + sur20 + " / 20, mention « " + mention + " »");
  ligne(b, detail);
  b.scrollIntoView({behavior:"smooth"});
  const copie = {nom:fini.nom, serie, note:sur20, mention, date:new Date().toLocaleString("fr-BE")};
  try{
    const db = await window.claude.use("db"), user = await window.claude.use("user");
    await db.doc("copies/" + await user.id()).set(copie);
    ligne(b, "Note envoyée.");
  }catch(err){ ligne(b, "Fais une capture de ce bulletin pour l’envoyer."); }
}
async function registre(){
  try{
    const user = await window.claude.use("user");
    if(!user || !await user.canEdit()) return;
    const db = await window.claude.use("db"), r = $("registre");
    db.collection("copies").onSnapshot(s => {
      r.textContent = ""; r.hidden = false;
      ligne(r, "Notes des candidats (visible par toi et les éditeurs)");
      if(!s.docs.length) ligne(r, "Aucune copie pour le moment.");
      for(const doc of s.docs){ const c = doc.data(); ligne(r, c.nom + " : " + c.note + "/20, " + c.mention + " (" + c.serie + ", " + c.date + ")"); }
    }, () => { r.hidden = false; r.textContent = "Les notes n’ont pas pu être chargées."; });
  }catch(err){}
}
registre();
function noter(){
  if(!traits.length) return $("note").textContent = "Trace d’abord le signe sur le rouleau.";
  const forme = masque(x => glyphe(x,"#000"));
  const large = masque(x => { glyphe(x,"#000"); x.lineWidth = 28; x.lineJoin = "round"; x.strokeText(SERIES[serie][i][0],200,210); });
  const encre = masque(x => trace(x,18));
  const epais = masque(x => trace(x,42));
  let f=0, couvert=0, e=0, juste=0;
  for(let k=0;k<160000;k++){
    if(forme(k)){ f++; if(epais(k)) couvert++; }
    if(encre(k)){ e++; if(large(k)) juste++; }
  }
  const a = couvert/f, b = juste/e;
  const n = Math.round(200*a*b/(a+b || 1));
  if(exam) return repondre(n);
  const rang = n>=90 ? "Maître" : n>=75 ? "Ninja confirmé" : n>=60 ? "Apprenti" : "Élève";
  if(n>=75) reussis.add(SERIES[serie][i][0]);
  $("note").textContent = n + " / 100, rang « " + rang + " ». " + (n>=75 ? "Technique maîtrisée !" : a<b ? "Il manque des parties du signe." : "Reste plus près du modèle.");
  total();
}
function total(){ $("score").textContent = "Signes maîtrisés : " + reussis.size; }

for(const nom of Object.keys(SERIES)){
  const bt = document.createElement("button");
  bt.textContent = nom; bt.setAttribute("aria-pressed", nom===serie);
  bt.onclick = () => {
    serie = nom; i = 0;
    for(const x of $("series").children) x.setAttribute("aria-pressed", x===bt);
    nouveau();
  };
  $("series").append(bt);
}
$("effacer").onclick = nouveau;
$("annuler").onclick = () => { traits.pop(); $("note").textContent = ""; redessine(); };
$("suivant").onclick = () => { if(exam) return repondre(0); i = (i+1) % SERIES[serie].length; nouveau(); };
$("guide").onclick = () => {
  cache = !cache;
  $("guide").setAttribute("aria-pressed", cache);
  $("guide").textContent = cache ? "Montrer le modèle" : "Cacher le modèle";
  affiche();
};
$("valider").onclick = noter;
total(); nouveau();
document.fonts.load('300px "Yuji Syuku"', "あア火水風土雷忍力心").then(fond, fond);
</script>
</body>
</html>
