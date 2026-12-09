<html lang="en" class="focus-outline-visible"><head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hamna Heights - New Karachi</title>
<style>
body{background:#f0f0f0;font-family:Arial;margin:0;text-align:center}
.header{background:#0a5a2a;color:white;padding:30px}
.header h1{font-size:45px;margin:0}
.box{background:white;margin:20px;padding:20px;border-radius:15px;box-shadow:0 0 10px #aaa}
.btn{background:#22aa55;color:white;padding:12px 25px;border-radius:10px;text-decoration:none;font-weight:bold;display:inline-block;margin:10px}
.btn-blue{background:#0066ff}
.map{width:100%;height:350px;border:0;border-radius:15px}
.like-row{display:flex;gap:10px;justify-content:center}
.like-row button{flex:1;max-width:200px;padding:12px;font-size:18px;border:none;border-radius:10px;cursor:pointer;font-weight:bold}
#likeBtn{background:#d4edda} #dislikeBtn{background:#f8d7da}
#chatBox{height:160px;overflow-y:auto;border:1px solid #ddd;padding:10px;border-radius:10px;background:#fafafa;text-align:left;margin:10px 0}
.msg{padding:8px;background:#e3f2fd;border-radius:8px;margin:5px 0}
.msg.owner{background:#fff8dc;border-left:4px solid gold}
input,select{width:100%;padding:11px;margin:5px 0;border:1px solid #ccc;border-radius:8px;box-sizing:border-box}
.sendBtn{width:100%;padding:12px;background:#25D366;color:#fff;border:none;border-radius:8px;font-weight:bold;font-size:16px;cursor:pointer}
.sendBtn:disabled{background:#aaa}
.ownerPanel{background:#fff3cd;border:1px solid #ffc107;padding:12px;border-radius:10px;margin-top:15px;text-align:left}
.ownerPanel button{padding:8px 12px;margin:3px;border:none;border-radius:7px;cursor:pointer;font-weight:bold}
.ban{background:#dc3545;color:#fff} .kick{background:#fd7e14;color:#fff} .update{background:#0a3d62;color:#fff}
.footer{background:#000;color:white;padding:15px}
</style>
</head>
<body>

<div class="header">
<h1>🏠 Hamna Heights</h1>
<p>Your Own Home - New Karachi Town</p>
<p>Owner: Me 👑</p>
</div>

<div class="box">
<h2>📍 Address</h2>
<p><b>Plot Rs 4, Sector 5C/1</b></p>
<p>Sector 5 C 1, New Karachi Town, Karachi, Pakistan</p>
<a class="btn btn-blue" href="https://www.google.com/maps/search/?api=1&amp;query=Hamna+Heights+Sector+5C+1+New+Karachi+Town+Karachi+Pakistan" target="_blank">📍 Open in Google Maps</a>
</div>

<div class="box">
<h2>🗺️ Live Map</h2>
<iframe class="map" src="https://www.google.com/maps?q=Hamna+Heights+Sector+5C+1+New+Karachi+Town+Karachi&amp;output=embed"></iframe>
<p>⬆️ Upar Map me apna ghar dekho ⬆️</p>
</div>

<div class="box">
<h2>👍🏼 Like and Dislike 👎🏼</h2>
<div class="like-row">
<button id="likeBtn" onclick="like()">👍🏼 Like <span id="likeCount">0</span></button>
<button id="dislikeBtn" onclick="dislike()">👎🏼 Dislike <span id="dislikeCount">0</span></button>
</div>
</div>

<div class="box">
<h2>💬 Send Message - Chat</h2>
<p><b>Send Message:</b> true ✅ | <b>ChatMsg:</b> false ❌<br>
<b>Admins:</b> Disable 🔒 | <b>Admin Homes:</b> Enable ✅</p>
<input id="userName" value="Me" placeholder="Apna Naam">
<select id="userRole" onchange="checkRole()">
<option value="owner">Owner Me 👑</option>
<option value="admin">Admin Homes</option>
<option value="admin2">Admins</option>
<option value="user">Visitor</option>
</select>
<div id="chatBox"></div>
<input id="msgInput" placeholder="Message likho...">
<button id="sendBtn" class="sendBtn" onclick="sendMsg()">Send Message ➤</button>
<p id="statusMsg" style="font-size:13px;color:#666"></p>

<div class="ownerPanel" id="ownerPanel">
<b>👑 Owner Me - All Controls</b><br>
<small>Ban + Kick + Update Soon</small><br><br>
<input id="targetUser" placeholder="Kisko Ban / Kick karna hai?">
<button class="ban" onclick="banUser()">🚫 Ban</button>
<button class="kick" onclick="kickUser()">👢 Kick</button>
<button class="update" onclick="updateSoon()">🔄 Update Soon</button>
<p id="ownerMsg" style="font-weight:bold;color:#856404"></p>
<p>Banned: <span id="bannedList">Koi nahi</span></p>
</div>
</div>

<div class="box">
<h2>🏠 Home Details</h2>
<p>✅ Own Home</p>
<p>✅ Sector 5C/1 - New Karachi Town</p>
<p>✅ Karachi, Pakistan</p>
<p>✅ Near Main Road / Market / School</p>
<a class="btn" href="#">📞 Contact Owner</a>
<a class="btn btn-blue" href="#">🏠 View Photos</a>
</div>

<div class="footer">
<p>Hamna Heights © 2026 | Plot Rs 4, Sector 5C/1, New Karachi Town, Karachi</p>
</div>

<script>
let likes=0, dislikes=0, banned=[], sendMessage=true, chatMsg=false;
function like(){likes++; document.getElementById('likeCount').innerText=likes}
function dislike(){dislikes++; document.getElementById('dislikeCount').innerText=dislikes}
function checkRole(){
  let role=document.getElementById('userRole').value;
  let btn=document.getElementById('sendBtn');
  let panel=document.getElementById('ownerPanel');
  let st=document.getElementById('statusMsg');
  if(role==='owner'){panel.style.display='block';btn.disabled=false;btn.innerText='Send Message ➤ (Owner Me)';st.innerText='Owner Me: Sab enable ✅'}
  else if(role==='admin'){panel.style.display='none';btn.disabled=false;btn.innerText='Send Message ➤ (Admin Homes)';st.innerText='Admin Homes: Send Enable ✅'}
  else if(role==='admin2'){panel.style.display='none';btn.disabled=true;btn.innerText='Send Disabled 🔒 (Admins)';st.innerText='Admins: Send Disable ❌'}
  else{panel.style.display='none';btn.disabled=false;btn.innerText='Send Message ➤';st.innerText=''}
}
function sendMsg(){
  let name=document.getElementById('userName').value||'Me';
  let role=document.getElementById('userRole').value;
  if(role==='admin2'){alert('Admins ka Send Disable hai!');return}
  if(banned.includes(name)){alert(name+' Banned hai!');return}
  let inp=document.getElementById('msgInput'); if(inp.value.trim()==='')return;
  let box=document.getElementById('chatBox');
  box.innerHTML+=`<div class="msg ${role==='owner'?'owner':''}"><b>${name} ${role==='owner'?'👑 OWNER ME':''}:</b> ${inp.value}</div>`;
  inp.value=''; box.scrollTop=box.scrollHeight;
}
function banUser(){let t=document.getElementById('targetUser').value; if(!t)return alert('Naam likho!'); banned.push(t); document.getElementById('bannedList').innerText=banned.join(', '); document.getElementById('ownerMsg').innerText=t+' ko Ban kar diya! 🚫'; addSys(t+' ko BAN kiya 🚫')}
function kickUser(){let t=document.getElementById('targetUser').value; if(!t)return alert('Naam likho!'); document.getElementById('ownerMsg').innerText=t+' ko Kick kar diya! 👢'; addSys(t+' ko KICK kiya 👢')}
function updateSoon(){document.getElementById('ownerMsg').innerText='Update Soon... 🔄 Naya update aa raha hai!'; addSys('🔄 Update Soon - Owner Me')}
function addSys(t){document.getElementById('chatBox').innerHTML+=`<div class="msg" style="background:#fff3cd"><b>System:</b> ${t}</div>`}
checkRole(); addSys('Welcome to Hamna Heights! Plot Rs 4, Sector 5C/1');
</script>

</body></html>
