
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ETHIO PLAY</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080808;color:white;font-family:Arial;text-align:center}
header{background:#f5c400;color:#080808;padding:22px;font-size:27px;font-weight:bold}
h2{color:#f5c400}
.page{display:none;padding:25px 15px}
.active{display:block}
.card{background:#191919;border:1px solid #f5c400;border-radius:15px;padding:22px;margin:15px auto;max-width:420px}
input{display:block;width:100%;padding:14px;margin:12px 0;border-radius:8px;border:1px solid #aaa;font-size:16px}
button{background:#f5c400;color:#080808;border:0;border-radius:9px;padding:14px;width:100%;font-weight:bold;font-size:16px;margin:7px 0}
button.secondary{background:#333;color:white;border:1px solid #f5c400}
.small{color:#bbb;font-size:13px}
.menu{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.menu button{min-height:75px}
footer{padding:25px;color:#aaa}
</style>
</head>
<body>
<header>💛 ETHIO PLAY 🎮</header>

<section id="login" class="page active">
<div class="card">
<h2>WELCOME BACK</h2>
<p>Login to ETHIO PLAY</p>
<input id="loginEmail" placeholder="Email address">
<input id="loginPass" type="password" placeholder="Password">
<button onclick="login()">LOGIN</button>
<p>Don't have an account?</p>
<button class="secondary" onclick="show('signup')">CREATE ACCOUNT</button>
</div>
</section>

<section id="signup" class="page">
<div class="card">
<h2>CREATE ACCOUNT</h2>
<input id="newName" placeholder="Full name">
<input id="newEmail" type="email" placeholder="Email address">
<input id="newPass" type="password" placeholder="Create password">
<input id="confirmPass" type="password" placeholder="Confirm password">
<button onclick="signup()">SIGN UP</button>
<button class="secondary" onclick="show('login')">BACK TO LOGIN</button>
</div>
</section>

<section id="home" class="page">
<h2>WELCOME TO ETHIO PLAY</h2>
<p>PLAY • ENJOY • HAVE FUN</p>
<div class="card">
<h2>MAIN MENU</h2>
<div class="menu">
<button onclick="show('account')">👤 MY ACCOUNT</button>
<button onclick="show('games')">🎮 GAMES</button>
<button onclick="show('history')">📊 GAME HISTORY</button>
<button onclick="show('help')">ℹ️ HELP</button>
</div>
</div>
<button class="secondary" onclick="logout()">LOG OUT</button>
</section>

<section id="account" class="page">
<div class="card">
<h2>👤 MY ACCOUNT</h2>
<p id="accountName"></p>
<p id="accountEmail"></p>
<p>Balance: 0.00 (Demo)</p>
<button onclick="show('home')">BACK</button>
</div>
</section>

<section id="games" class="page">
<h2>🎮 SELECT YOUR GAME</h2>
<div class="card">
<button onclick="show('keno')">🎯 KENO</button>
<button onclick="show('dice')">🎲 DICE</button>
<button onclick="show('spin')">🎡 SPINNING</button>
<button class="secondary" onclick="show('home')">BACK</button>
</div>
</section>

<section id="keno" class="page">
<div class="card">
<h2>🎯 KENO DEMO</h2>
<p id="kenoResult">Choose your numbers</p>
<button onclick="keno()">PLAY KENO</button>
<button class="secondary" onclick="show('games')">BACK</button>
</div>
</section>

<section id="dice" class="page">
<div class="card">
<h2>🎲 DICE DEMO</h2>
<h1 id="diceResult">🎲</h1>
<button onclick="dice()">ROLL DICE</button>
<button class="secondary" onclick="show('games')">BACK</button>
</div>
</section>

<section id="spin" class="page">
<div class="card">
<h2>🎡 SPINNING DEMO</h2>
<h2 id="spinResult">⭐</h2>
<button onclick="spin()">SPIN NOW</button>
<button class="secondary" onclick="show('games')">BACK</button>
</div>
</section>

<section id="history" class="page">
<div class="card">
<h2>📊 GAME HISTORY</h2>
<p>No history yet.</p>
<button onclick="show('home')">BACK</button>
</div>
</section>

<section id="help" class="page">
<div class="card">
<h2>ℹ️ HELP CENTER</h2>
<p>Telegram Support: @ETHO123456</p>
<button onclick="show('home')">BACK</button>
</div>
</section>

<footer>ETHIO PLAY © 2026<br>DEMO GAMES ONLY</footer>

<script>
let currentUser=null;
function show(id){
document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
document.getElementById(id).classList.add('active');
}
function signup(){
let name=document.getElementById('newName').value.trim();
let email=document.getElementById('newEmail').value.trim();
let pass=document.getElementById('newPass').value;
let confirm=document.getElementById('confirmPass').value;
if(!name||!email||!pass){alert('Please fill in all fields');return}
if(pass!==confirm){alert('Passwords do not match');return}
alert('This is a design preview. Secure account registration must be connected before real accounts can be created.');
}
function login(){
alert('Secure login is not connected yet. Please wait for the account system setup.');
}
function logout(){currentUser=null;show('login')}
function keno(){
let n=[];
while(n.length<5){
let x=Math.floor(Math.random()*80)+1;
if(!n.includes(x))n.push(x);
}
n.sort((a,b)=>a-b);
document.getElementById('kenoResult').innerText=n.join(' - ');
}
function dice(){
document.getElementById('diceResult').innerText=Math.floor(Math.random()*6)+1;
}
function spin(){
let p=['STAR ⭐','DIAMOND 💎','GIFT 🎁','CLOVER 🍀'];
document.getElementById('spinResult').innerText=p[Math.floor(Math.random()*p.length)];
}
</script>
</body>
</html>
