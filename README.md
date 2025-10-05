<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>duckyt.store — Sunucu & Mağaza</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">

<style>
:root{
  --bg-1:#050506; --bg-2:#0d0d0f; --accent:#ff8c00; --accent-2:#ffb347; --muted:#bdbdbd; --glass:rgba(255,255,255,0.03);
}
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;font-family:"Inter",sans-serif;background:radial-gradient(circle at 10% 10%, rgba(255,140,0,0.03), transparent 6%),linear-gradient(180deg,var(--bg-1) 0%,var(--bg-2) 100%);color:#fff;overflow:auto;}

/* Kayan yazı */
#top-marquee{
  width:100%;
  background:rgba(0,0,0,0.3);
  padding:8px 0;
  position:fixed;
  top:0;
  left:0;
  z-index:999;
  text-align:center;
  overflow:hidden;
  white-space:nowrap;
}
#marquee-text{
  display:inline-block;
  padding-left:100%;
  animation:scroll 15s linear infinite;
}
@keyframes scroll{
  0% { transform: translateX(0%); }
  100% { transform: translateX(-100%); }
}
body { padding-top:40px; } /* Üst yazı yüksekliği kadar boşluk */

/* Mevcut stiller */
.wrap{position:relative;z-index:2;width:100%;min-height:100vh;display:flex;flex-direction:column;}
header{display:flex;justify-content:space-between;align-items:center;padding:22px 40px;backdrop-filter:blur(6px);background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.00));border-bottom:1px solid rgba(255,255,255,0.02);z-index:8;}
.logo{display:flex;flex-direction:column;align-items:flex-start;gap:8px;}
.logo .top{display:flex;align-items:center;gap:12px;}
.logo .mark{width:48px;height:48px;border-radius:10px;background: linear-gradient(135deg, var(--accent), var(--accent-2));display:flex;align-items:center;justify-content:center;font-weight:800;color:#111;font-size:18px;}
.logo h1{font-size:18px;color:#fff;font-weight:700;text-transform:lowercase;}
nav{position:relative;}
nav a{color:var(--muted);text-decoration:none;margin-left:18px;font-weight:600;transition:color .18s;}
nav a:hover{color:var(--accent);}
#reg-toggle{margin-left:20px;background:var(--accent);color:#111;padding:6px 10px;border-radius:8px;font-weight:700;font-size:13px;cursor:pointer;transition:.3s;}
#reg-toggle:hover{background:var(--accent-2);}
#logout-btn{margin-left:20px;background:#d32f2f;color:#fff;padding:6px 10px;border-radius:8px;font-weight:700;font-size:13px;cursor:pointer;transition:.3s;display:none;}
#logout-btn:hover{background:#f44336;}

/* Kayıt formu */
#register-section{width:100%;padding:60px 0;display:none;flex-direction:column;align-items:center;justify-content:center;gap:22px;animation:fadeIn .3s ease;}
#register-form{background:#151515;padding:30px;border-radius:14px;display:flex;flex-direction:column;gap:12px;width:320px;box-shadow:0 10px 40px rgba(0,0,0,0.6);border:1px solid rgba(255,255,255,0.03);}
#register-form input{padding:10px;border-radius:8px;border:none;outline:none;background:#222;color:#fff;}
#register-form button{background:var(--accent);color:#111;padding:10px;border-radius:8px;font-weight:700;cursor:pointer;transition:.3s;}
#register-form button:hover{background:#ffb74d;}
#registered-users{display:flex;flex-wrap:wrap;gap:14px;justify-content:center;margin-top:20px;}
.user-card{display:flex;flex-direction:column;align-items:center;gap:6px;background:rgba(255,255,255,0.03);padding:12px;border-radius:12px;border:1px solid rgba(255,255,255,0.05);}
.user-card img{width:50px;height:50px;border-radius:50%;border:2px solid var(--accent);}
.user-card span{font-weight:600;font-size:14px;color:#fff;}
@keyframes fadeIn{from{opacity:0;transform:translateY(20px);}to{opacity:1;transform:translateY(0);}}

/* Hero & Card */
.hero{flex:1;display:flex;align-items:center;justify-content:center;padding:40px;}
.card{width:1100px;max-width:calc(100%-80px);background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:18px;padding:40px;display:grid;grid-template-columns:1fr 420px;gap:28px;border:1px solid rgba(255,255,255,0.03);box-shadow:0 30px 80px rgba(2,2,6,0.6);}
.left{display:flex;flex-direction:column;gap:22px;}
.title{font-size:28px;font-weight:700;color:#fff;}
.subtitle{color:var(--muted);font-weight:500;margin-top:6px;}
.ip-row{display:flex;gap:18px;align-items:center;margin-top:10px;}
.ip-box{background:var(--glass);padding:16px 20px;border-radius:12px;border:1px solid rgba(255,255,255,0.03);display:flex;gap:12px;align-items:center;cursor:pointer;transition:.15s;min-width:230px;}
.ip-box:hover{transform:translateY(-4px);box-shadow:0 18px 60px rgba(0,0,0,0.6);}
.ip-box .label{font-weight:600;color:var(--muted);font-size:13px;}
.ip-box .ip{font-weight:800;color:var(--accent);font-size:15px;}
.btn{background:linear-gradient(90deg,var(--accent),var(--accent-2));color:#111;padding:12px 18px;border-radius:12px;border:none;font-weight:800;cursor:pointer;letter-spacing:0.3px;box-shadow:0 16px 40px rgba(255,140,0,0.08);transition: transform .12s ease, opacity .12s ease;}
.btn:active{transform:scale(.98);}
.right{background: linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.00));border-radius:12px;padding:18px;display:flex;flex-direction:column;gap:12px;align-items:center;justify-content:center;text-align:center;}
.right .big{width:100%;height:260px;border-radius:10px;background: linear-gradient(180deg, rgba(255,140,0,0.02), rgba(255,255,255,0.00));display:flex;align-items:center;justify-content:center;font-weight:800;color:#fff;border:1px solid rgba(255,255,255,0.02);}
.right small{ color:var(--muted) }
.games{display:grid;grid-template-columns: repeat(4, 1fr);gap:14px;margin-top:18px;}
.game{background: linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.00));border-radius:10px;padding:14px;border:1px solid rgba(255,255,255,0.02);display:flex;flex-direction:column;gap:6px;justify-content:space-between;transition: transform .14s ease, box-shadow .14s ease;cursor:pointer;}
.game:hover{transform:translateY(-8px);box-shadow:0 20px 60px rgba(0,0,0,0.6);}
.g-title{ font-weight:800; color:#fff }
.g-sub{ color:var(--muted); font-weight:600; font-size:13px }
@media (max-width:1100px){.card{grid-template-columns:1fr;padding:22px;gap:18px}.right{order:2}.games{grid-template-columns: repeat(2, 1fr)}}
@media (max-width:640px){.card{padding:18px}.games{grid-template-columns:1fr}}
</style>
</head>
<body>

<!-- Üstten kayan yazı -->
<div id="top-marquee">
  <span id="marquee-text">100 abonede yetenek sizsiniz duck geliyor &nbsp;&nbsp;&nbsp;&nbsp; Sitemizden VIP almayı unutma</span>
</div>

<div class="wrap">
<header>
  <div class="logo">
    <div class="top">
      <div class="mark">D</div>
      <h1>duckyt.store</h1>
    </div>
    <div id="registered-users"></div>
  </div>
  <nav>
    <a href="#" id="nav-home">Ana Sayfa</a>
    <span id="reg-toggle">Kayıt Ol</span>
    <span id="logout-btn">Çıkış Yap</span>
    <a href="https://site-31s5j3pt3.godaddysites.com/" target="_blank">Ürünler</a>
    <a href="https://www.youtube.com/@duck213t" target="_blank">Kanalım</a>
  </nav>
</header>

<main class="hero">
<section class="card">
<div class="left">
<div>
  <div class="title">duckyt.store — Sunucu & Mağaza</div>
  <div class="subtitle">Sunucumuza katıl, mağazamızı ziyaret et ve etkinliklere katıl!</div>
</div>

<div class="ip-row">
<div class="ip-box" id="ipBox"><div><div class="label">Sunucu IP</div><div class="ip" id="server-ip">duckyt.aternos.me</div></div></div>
<div style="display:flex;gap:10px"><button class="btn" id="joinBtn">Sunucuya Katıl</button></div>
</div>

<!-- Oyuncu sayısı -->
<small id="player-count">Oyuncu sayısı: ...</small>

<div class="games">
<div class="game" data-game="SkyWars"><div><div class="g-title">SkyWars</div><div class="g-sub">Uçuş, zırh, kovalamaca</div></div><div style="text-align:right"><small>Hemen oyna</small></div></div>
<div class="game" data-game="Towny"><div><div class="g-title">Towny</div><div class="g-sub">Kendi kasabani kur</div></div><div style="text-align:right"><small>Katıl</small></div></div>
<div class="game" data-game="Yarışma"><div><div class="g-title">Yarışma</div><div class="g-sub">Haftalık ödüller</div></div><div style="text-align:right"><small>Bilgi</small></div></div>
<div class="game" data-game="Squid Game"><div><div class="g-title">Squid Game</div><div class="g-sub">Hayatta kal ve kazan</div></div><div style="text-align:right"><small>Giriş</small></div></div>
</div>
</div>

<aside class="right">
<div class="big" id="visualArea">duckyt.aternos.me</div>
<small>Sunucu sürümü: <strong id="srvVer">1.20.1</strong></small>
</aside>
</section>
</main>

<!-- Alt kayıt bölümü -->
<section id="register-section">
  <h2>Kayıt Ol</h2>
  <form id="register-form">
    <input type="text" id="mc-name" placeholder="Minecraft İsminiz">
    <input type="password" id="mc-pass" placeholder="Şifreniz">
    <button id="submit-register" type="button">Tamam</button>
  </form>
</section>
</div>

<script>
// ---------- IP kopya ----------
const SERVER_IP = "duckyt.aternos.me";
document.getElementById("ipBox").addEventListener("click",()=>{navigator.clipboard.writeText(SERVER_IP); alert("Kopyalandı — "+SERVER_IP);});

// ---------- Kayıt sistemi ----------
const form=document.getElementById("register-form");
const regSection=document.getElementById("register-section");
const regToggle=document.getElementById("reg-toggle");
const logoutBtn=document.getElementById("logout-btn");
const submitBtn=document.getElementById("submit-register");
const mcName=document.getElementById("mc-name");
const mcPass=document.getElementById("mc-pass");
const userList=document.getElementById("registered-users");

function loadUser(){
  const user=JSON.parse(localStorage.getItem("duckyt_user"));
  userList.innerHTML="";
  if(user){
    const div=document.createElement("div");
    div.className="user-card";
    div.innerHTML=`<img src="https://minotar.net/avatar/${user.nick}/64"><span>${user.nick}</span>`;
    userList.appendChild(div);
    regToggle.style.display="none";
    logoutBtn.style.display="inline-block";
  } else {
    regToggle.style.display="inline-block";
    logoutBtn.style.display="none";
  }
}

submitBtn.addEventListener("click",()=>{
  const existing=localStorage.getItem("duckyt_user");
  if(existing){ alert("Zaten bir kullanıcı giriş yaptı! Önce çıkış yapın."); return; }
  const nick=mcName.value.trim();
  const pass=mcPass.value.trim();
  if(!nick||!pass){alert("Boş bırakmayın!");return;}
  const user={nick,pass};
  localStorage.setItem("duckyt_user",JSON.stringify(user));
  mcName.value=""; mcPass.value="";
  regSection.style.display="none";
  loadUser();
  alert("Kayıt başarılı! Hoş geldin "+nick+" 👋");
});

logoutBtn.addEventListener("click",()=>{
  localStorage.removeItem("duckyt_user");
  alert("Çıkış yapıldı!");
  loadUser();
});

regToggle.addEventListener("click",()=>{
  regSection.style.display = regSection.style.display === "flex" ? "none" : "flex";
  if(regSection.style.display==="flex") regSection.scrollIntoView({behavior:"smooth"});
});

loadUser();

// ---------- Games tıklama ----------
document.querySelectorAll(".game").forEach(el=>{ el.addEventListener("click",()=>{alert(el.getAttribute("data-game")+" bölümü yakında!");}); });

// ---------- Oyuncu sayısı ----------
fetch('https://api.mcsrvstat.us/3/duckyt.aternos.me')
  .then(res => res.json())
  .then(data => {
    const countEl = document.getElementById('player-count');
    if(data.online){
      countEl.textContent = `Oyuncu sayısı: ${data.players.online}`;
    } else {
      countEl.textContent = 'Sunucu kapalı';
    }
  })
  .catch(e=>{
    document.getElementById('player-count').textContent = 'Sunucu bilgisi alınamadı';
    console.error(e);
  });
</script>

</body>
</html>
