<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZK PromiseLink</title>
<style>
body{background:#000;color:#fff;font-family:Arial,sans-serif;margin:0;padding:20px}
.box{max-width:800px;margin:auto;border:3px solid purple;border-radius:20px;padding:25px;text-align:center}
h1{color:gold}h2{color:#ff4fd8}h3{color:cyan}
input,button{width:90%;padding:14px;margin:8px;border-radius:12px;border:2px solid purple;font-size:16px}
button{background:purple;color:#fff;font-weight:bold}
.seal{color:gold;font-weight:bold;margin-top:20px}
</style>
</head>
<body>
<div class="box">
<h1>TX ZARA TECHNOLOGIES (PTY) LTD</h1>
<h2>POWERSTARS</h2>
<h3>ZK PromiseLink - Report 232</h3>
<p>Human Mind + Robotic Science Top Pattern</p>
<p>Word become record. Record protect people. No lies, no scam.</p>
<input id="buyer" placeholder="Buyer name">
<input id="seller" placeholder="Seller name">
<input id="promise" placeholder="Write promise">
<button onclick="savePromise()">Save Promise</button>
<button onclick="sharePromise()">Share Promise Link</button>
<div id="list"></div>
<p class="seal">Sun is the Power. Zara AI Operate. Vision Locked.</p>
</div>
<script>
let promises=JSON.parse(localStorage.getItem('promises')||'[]');
function show(){document.getElementById('list').innerHTML=promises.map((p,i)=>'<p>'+p+' <button onclick="del('+i+')">Delete</button></p>').join('')}
function savePromise(){let p=new Date().toLocaleString()+' | Buyer: '+buyer.value+' | Seller: '+seller.value+' | '+promise.value;promises.push(p);localStorage.setItem('promises',JSON.stringify(promises));show()}
function del(i){promises.splice(i,1);localStorage.setItem('promises',JSON.stringify(promises));show()}
function sharePromise(){navigator.share?navigator.share({title:'ZK PromiseLink',text:promise.value,url:location.href}):alert(location.href)}
show();
</script>
</body>
</html>