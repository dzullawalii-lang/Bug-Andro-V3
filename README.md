# Bug-Andro-V3
Bug Whatsapp
<!DOCTYPE html><html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>WhatsApp Bug Sender (FAKE)</title>
<style>
body{
margin:0;
font-family:Arial, sans-serif;
background:#0b141a;
color:#e9edef;
}
.header{
background:#202c33;
padding:15px;
text-align:center;
font-weight:bold;
}
.container{
padding:15px;
}
.box{
background:#111b21;
padding:15px;
border-radius:10px;
margin-top:10px;
}
input, button{
width:100%;
padding:10px;
margin-top:10px;
border-radius:8px;
border:none;
font-size:14px;
}
input{
background:#202c33;
color:white;
}
button{
background:#00a884;
color:white;
cursor:pointer;
font-weight:bold;
}
button:hover{
background:#029c78;
}
.log{
margin-top:10px;
height:200px;
overflow:auto;
background:black;
padding:10px;
border-radius:8px;
font-size:12px;
}
.fake-msg{
color:#00ff9d;
}
.error{
color:#ff4d4d;
}
.loading{
color:#ffd166;
}
</style>
</head>
<body><div class="header">WHATSAPP BUG SENDER (FAKE PRANK)</div><div class="container">
<div class="box">
<h3>Panel Kirim Bug (BOHONG)</h3>
<input id="nomor" placeholder="Masukkan nomor WhatsApp" />
<input id="pesan" placeholder="Jenis bug (contoh: crash / freeze / spam)" />
<button onclick="kirimBug()">Kirim Bug</button><div class="log" id="log"></div>
</div>
</div><script>
function addLog(text, type){
const log=document.getElementById('log');
const div=document.createElement('div');
div.className=type;
div.innerText=text;
log.appendChild(div);
log.scrollTop=log.scrollHeight;
}

function delay(ms){
return new Promise(res=>setTimeout(res,ms));
}

async function kirimBug(){
const nomor=document.getElementById('nomor').value;
const pesan=document.getElementById('pesan').value;

if(!nomor||!pesan){
addLog('ERROR: data tidak lengkap!', 'error');
return;
}

addLog('Menghubungkan ke server WhatsApp...', 'loading');
await delay(1000);

addLog('Membypass enkripsi end-to-end...', 'loading');
await delay(1200);

addLog('Menginject payload ke nomor '+nomor, 'loading');
await delay(1500);

addLog('Mengirim bug tipe: '+pesan, 'fake-msg');
await delay(1000);

addLog('Status: TARGET DOWN (FAKE)', 'error');
await delay(800);

addLog('⚠️ Ini hanya prank HTML, tidak ada bug asli terkirim.', 'error');
}
</script></body>
</html>
