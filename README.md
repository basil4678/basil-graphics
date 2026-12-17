<!DOCTYPE html>
<html><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>BASIL GRAPHICS 1</title><style>
*{box-sizing:border-box}body{margin:0;font-family:Arial;background:#0a0a2e;color:#fff;padding:14px}
h1{color:gold;text-align:center}.card{background:#1a1a3a;padding:16px;border-radius:14px;max-width:560px;margin:14px auto}
input{width:100%;padding:12px;margin:7px 0;border-radius:9px;border:none;font-size:16px}
button{width:100%;padding:14px;border:none;border-radius:10px;background:gold;font-weight:900;font-size:16px}
button.sec{background:#fff}.row{display:flex;gap:8px}.row button{flex:1}
.toggle{display:flex;justify-content:space-between;background:#24244d;padding:10px;border-radius:10px;margin:7px 0}
.toggle input{width:22px}.hidden{display:none}img{width:100%;border-radius:10px;margin-top:8px}a{color:gold;word-break:break-all}.small{font-size:12px;color:#bbb}
</style></head><body>
<h1>BASIL GRAPHICS 1</h1><p style="text-align:center">Admin: Basil Graphics | 0726316026</p>
<div id="home" class="card"><div class="row"><button onclick="show('admin')">ADMIN</button><button class="sec" onclick="show('client')">CLIENT</button></div><p class="small" style="text-align:center">Admin: basil graphics / 2129</p></div>
<div id="admin" class="card hidden"><h2>ADMIN PANEL</h2>
<input id="a_user" placeholder="basil graphics"><input id="a_pass" type="password" placeholder="Password"><button onclick="adminLogin()">LOGIN</button>
<div id="adminPanel" class="hidden"><hr>
<label>Client Name</label><input id="clientName" placeholder="Jina la client">
<label>Client Payment Number (Optional)</label><input id="clientPayNum" placeholder="Namba ya client - acha wazi kama hutaki">
<div class="toggle"><span>Ask Client Payment Number?</span><input type="checkbox" id="askClientPay"></div>
<label># basil-graphics
Basil Graphics
