<!DOCTYPE html>
<html><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>BASIL GRAPHICS 1</title><style>
*{box-sizing:border-box}body{margin:0;font-family:Arial;background:#0a0a2e;color:#fff;padding:14px}
h1{color:gold;text-align:center}.card{background:#1a1a4a;padding:16px;border-radius:12px;margin:12px 0}
input{width:100%;padding:12px;margin:7px 0;border-radius:8px;border:none}
button{width:100%;padding:14px;border:none;border-radius:8px;background:gold;font-weight:bold;margin:7px 0}
button.sec{background:#fff}.row{display:flex;gap:10px}
.toggle{display:flex;justify-content:space-between;align-items:center;margin:8px 0}
.toggle input{width:22px}.hidden{display:none}
label{font-size:13px;color:#ccc}
</style></head><body>
<h1>BASIL GRAPHICS 1</h1>
<p style="text-align:center">Welcome to Basil Graphics — Admin & Client Portal</p>

<div id="home" class="card"><div class="row">
<button onclick="show('admin')">ADMIN</button>
<button class="sec" onclick="show('client')">CLIENT</button>
</div></div>

<div id="admin" class="card hidden"><h2>ADMIN LOGIN</h2>
<input id="a_user" placeholder="Admin Username - basil graphics">
<input id="a_pass" type="password" placeholder="Password - 2129">
<button onclick="login()">LOGIN</button>
<button class="sec" onclick="show('home')">BACK</button></div>

<div id="adminPanel" class="hidden"><div class="card"><h2>Admin Panel</h2><hr>
<label>Client Name</label><input id="clientName" placeholder="Client Name">
<label>Client Payment Number</label><input id="clientPay" placeholder="e.g 072...">
<div class="toggle"><span>Ask Client Payment Number?</span><input type="checkbox" id="askPay" checked></div>
<label>Admin Pay Number</label><input id="payNum" placeholder="Admin Pay Number">
<label>Price per Photo</label><input id="price" type="number" value="100">
<label>Photos Count</label><input id="photoCount" type="number" value="1">
<div class="toggle"><span>Payment Required?</span><input type="checkbox" id="payReq" checked></div>
<div class="toggle"><span>Verification Code Required?</span><input type="checkbox" id="verReq"></div>
<label>Verification Code</label><input id="verCode" placeholder="Verification Code">
<label>Select Photos</label><input id="photoInput" type="file" multiple accept="image/*">
<button onclick="generateLink()">GENERATE CLIENT LINK</button>
<div id="linkOut" style="word-break:break-all;margin-top:10px;color:gold"></div>
</div><div class="card"><h3>Payments Received</h3><div id="paymentsList">No payments yet.</div></div>
<button class="sec" onclick="show('home')">BACK TO HOME</button></div>

<div id="client" class="card hidden"><h2>CLIENT</h2>
<p>Welcome Client! Fill below to access your photos.</p>
<input id="c_name" placeholder="Your Name">
<input id="c_pay" placeholder="Your Payment Number">
<input id="c_ver" placeholder="Verification Code (if required)">
<button onclick="clientAccess()">ACCESS PHOTOS</button>
<div id="clientOut" style="margin-top:10px"></div>
<button class="sec" onclick="show('home')">BACK</button></div>

<script>
function show(id){['home','admin','adminPanel','client'].forEach(x=>document.getElementById(x).classList.add('hidden'));document.getElementById(id).classList.remove('hidden');window.scrollTo(0,0)}
function login(){var u=document.getElementById('a_user').value.trim().toLowerCase();var p=document.getElementById('a_pass').value.trim();if(u==='basil graphics'&&p==='2129'){show('adminPanel')}else{alert('Wrong Admin or Password')}}
function generateLink(){var n=document.getElementById('clientName').value||'Client';var pr=document.getElementById('price').value||100;var c=document.getElementById('photoCount').value||1;var link=location.origin+location.pathname+'?client='+encodeURIComponent(n)+'&price='+pr+'&photos='+c;document.getElementById('linkOut').innerHTML='Copy this link for client:<br><b>'+link+'</b>';alert('Link Generated!')}
function clientAccess(){document.getElementById('clientOut').innerHTML='Hello <b>'+(document.getElementById('c_name').value||'Client')+'</b>! Your request has been received. Admin will verify payment and release your photos.'}
var q=new URLSearchParams(location.search);if(q.get('client')){show('client');document.getElementById('c_name').value=q.get('client')}
</script></body></html>
