<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fatwa Engine 2.0 - Waris Syafi'i</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;800&family=Cairo:wght@400;700&display=swap" rel="stylesheet">

<style>
:root{
--gold:#d4af37;
--bg:#0b0b10;
--card:#151522;
--text:#f3f4f6;
--soft:#bfc3cf;
--green:#0f9d58;
--blue:#2563eb;
--red:#dc2626;
}

*{margin:0;padding:0;box-sizing:border-box}

body{
font-family:'Poppins',sans-serif;
background:radial-gradient(circle at top,#111827,#05050a);
color:var(--text);
}

header{
text-align:center;
padding:25px;
border-bottom:2px solid var(--gold);
background:#0a0a0f;
}

.logo{
width:110px;height:110px;border-radius:50%;
border:4px solid var(--gold);
object-fit:cover;
}

h1{
color:var(--gold);
font-size:1.8rem;
margin-top:10px;
}

.sub{
color:var(--soft);
margin-top:8px;
line-height:1.6;
}

.arab{
font-family:'Cairo',sans-serif;
color:var(--gold);
margin-top:8px;
}

.container{
max-width:1200px;
margin:auto;
padding:20px;
display:grid;
grid-template-columns:1fr 1fr;
gap:20px;
}

.card{
background:var(--card);
padding:20px;
border-radius:16px;
border:1px solid rgba(212,175,55,.2);
}

label{display:block;margin:8px 0 4px;font-weight:600}

input,select{
width:100%;
padding:12px;
border-radius:10px;
border:none;
background:#222;
color:#fff;
}

button{
width:100%;
padding:14px;
margin-top:15px;
border:none;
border-radius:12px;
background:linear-gradient(135deg,var(--gold),#f5d76e);
font-weight:800;
cursor:pointer;
}

.box{
background:#1f2937;
padding:12px;
margin:10px 0;
border-left:4px solid var(--gold);
border-radius:10px;
}

.badge{padding:4px 10px;border-radius:20px;font-size:.8rem}
.furudh{background:var(--green)}
.ashabah{background:var(--blue)}
.mahjub{background:var(--red)}
.warn{background:#f59e0b;color:#000}

@media(max-width:900px){
.container{grid-template-columns:1fr}
}
</style>
</head>

<body>

<header>
<img src="logo.png" class="logo">
<h1>FATWA ENGINE 2.0</h1>

<div class="sub">
KALKULATOR WARIS SYAFI'I (SETARA MESIN FATWA)<br>
Pesantren Digital Indonesia<br>
Disusun oleh: <b>Abu Badar</b>
</div>

<div class="arab">علم الفرائض على مذهب الإمام الشافعي</div>
</header>

<div class="container">

<!-- INPUT -->
<div class="card">
<h3>Input Data Ahli Waris</h3>

<label>Harta</label>
<input id="harta" type="number">

<label>Suami</label>
<select id="suami"><option value="0">Tidak</option><option value="1">Ada</option></select>

<label>Istri</label>
<select id="istri"><option value="0">0</option><option value="1">1</option><option value="2">2</option><option value="3">3</option><option value="4">4</option></select>

<label>Anak L</label>
<input id="anakL" type="number" value="0">

<label>Anak P</label>
<input id="anakP" type="number" value="0">

<label>Ayah</label>
<select id="ayah"><option value="0">Tidak</option><option value="1">Ada</option></select>

<label>Ibu</label>
<select id="ibu"><option value="0">Tidak</option><option value="1">Ada</option></select>

<button onclick="hitung()">RUN FATWA ENGINE</button>
</div>

<!-- OUTPUT -->
<div class="card">
<h3>Hasil Fatwa</h3>
<div id="hasil"></div>
</div>

</div>

<script>

function rp(x){
return new Intl.NumberFormat('id-ID',{style:'currency',currency:'IDR'}).format(x);
}

function box(t,tag){
return `<div class="box">${t}<br><span class="badge ${tag}">${tag}</span></div>`;
}

function hitung(){

let harta=+document.getElementById('harta').value||0;
let suami=+document.getElementById('suami').value;
let istri=+document.getElementById('istri').value;
let anakL=+document.getElementById('anakL').value||0;
let anakP=+document.getElementById('anakP').value||0;
let ayah=+document.getElementById('ayah').value;
let ibu=+document.getElementById('ibu').value;

let adaAnak=(anakL+anakP)>0;

let hasil="";
let sisa=harta;
let furudhTotal=0;

// ===== DATABASE HIGJAB ENGINE =====
let hijab = {
ibu: adaAnak ? "mahjub_tanqish" : null,
suami: null,
istri: null,
ayah: null
};

// SUAMI
if(suami){
let b=adaAnak?1/4:1/2;
let n=harta*b;
furudhTotal+=b;
sisa-=n;
hasil+=box(`Suami: ${rp(n)}`,"furudh");
}

// ISTRI
if(istri){
let b=adaAnak?1/8:1/4;
let n=harta*b;
furudhTotal+=b;
sisa-=n;
hasil+=box(`${istri} Istri: ${rp(n)}`,"furudh");
}

// IBU (with hijab logic)
if(ibu){
if(hijab.ibu==="mahjub_tanqish"){
let b=1/6;
let n=harta*b;
furudhTotal+=b;
sisa-=n;
hasil+=box(`Ibu (mahjub tanqish): ${rp(n)}`,"furudh");
}else{
let b=1/3;
let n=harta*b;
furudhTotal+=b;
sisa-=n;
hasil+=box(`Ibu: ${rp(n)}`,"furudh");
}
}

// AYAH
if(ayah){
if(adaAnak){
let b=1/6;
let n=harta*b;
furudhTotal+=b;
sisa-=n;
hasil+=box(`Ayah: ${rp(n)}`,"furudh");
}else{
hasil+=box(`Ayah mengambil sisa ('ashabah): ${rp(sisa)}`,"ashabah");
sisa=0;
}
}

// ANAK ENGINE
if(anakL+anakP>0){

if(anakL>0){
let unit=(anakL*2)+anakP;
let per=sisa/unit;

hasil+=box(`
Anak ('ashabah):<br>
Laki: ${rp(per*2)}<br>
Perempuan: ${rp(per)}
`,"ashabah");

sisa=0;
}else{
let b=(anakP===1)?1/2:2/3;
let n=harta*b;
furudhTotal+=b;
sisa-=n;

hasil+=box(`Anak perempuan: ${rp(n)}`,"furudh");
}
}

// AUL DETECTION ENGINE
if(furudhTotal>1){
hasil+=box(`'AUL DETECTED (${furudhTotal.toFixed(3)})`,"warn");
}

// RADD ENGINE
if(sisa>0 && anakL===0 && !ayah){
hasil+=box(`RADD ACTIVE: ${rp(sisa)}`,"warn");
}

document.getElementById('hasil').innerHTML=hasil;
}

</script>

</body>
</html>


