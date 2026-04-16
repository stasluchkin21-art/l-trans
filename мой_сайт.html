<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>L-Trans | Международная логистика</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">

  <style>
    *{margin:0;padding:0;box-sizing:border-box;font-family:Inter,sans-serif}

    body{
      background: radial-gradient(circle at top,#0b1220,#050814);
      color:#e5e7eb;
      min-height:100vh;
    }

    header{
      position:sticky;top:0;
      backdrop-filter:blur(12px);
      background:rgba(17,24,39,.7);
      display:flex;
      justify-content:space-between;
      align-items:center;
      padding:16px 30px;
      border-bottom:1px solid rgba(255,255,255,.05);
    }

    .logo{
      display:flex;align-items:center;gap:10px;
      font-weight:800;color:#60a5fa;font-size:20px;
    }

    nav a{
      margin-left:15px;
      color:#cbd5e1;
      text-decoration:none;
      font-weight:500;
    }

    nav a:hover{color:#60a5fa}

    .hero{
      text-align:center;
      padding:80px 20px;
    }

    .hero h1{
      font-size:44px;
      background:linear-gradient(90deg,#60a5fa,#a78bfa);
      -webkit-background-clip:text;
      -webkit-text-fill-color:transparent;
    }

    .btn{
      margin-top:15px;
      padding:10px 18px;
      border:none;
      border-radius:10px;
      background:linear-gradient(90deg,#2563eb,#4f46e5);
      color:white;
      cursor:pointer;
      font-weight:600;
    }

    .section{padding:60px 20px;text-align:center}

    .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:15px;max-width:900px;margin:auto}

    .card{background:rgba(17,24,39,.7);padding:15px;border-radius:12px;border:1px solid rgba(255,255,255,.05)}

    input{
      padding:10px;border-radius:8px;border:none;outline:none;width:220px
    }

    footer{text-align:center;padding:25px;color:#94a3b8}

    /* MODALS */
    .modal{
      display:none;
      position:fixed;top:0;left:0;width:100%;height:100%;
      background:rgba(0,0,0,.7);
      justify-content:center;align-items:center;
    }

    .modal-box{
      background:#111827;
      padding:20px;
      border-radius:12px;
      width:320px;
    }

    ul{margin-top:10px;text-align:left}

    .small{font-size:12px;color:#94a3b8}
  </style>
</head>
<body>

<header>
  <div class="logo">🚚 L-Trans</div>
  <nav>
    <a href="#services">Услуги</a>
    <a href="#tracking">Трекинг</a>
    <a href="#map">Маршруты</a>
    <a href="#about">О нас</a>
    <a href="#" onclick="openLogin()">Кабинет</a>
  </nav>
</header>

<section class="hero">
  <h1>Европа ↔ Азия логистика</h1>
  <p>Международные перевозки L-Trans под управлением СТАСА (Казахстан)</p>
  <button class="btn" onclick="openLogin()">Войти</button>
</section>

<section id="services" class="section">
  <h2>Услуги</h2>
  <div class="cards">
    <div class="card">🚛 Авто перевозки</div>
    <div class="card">✈️ Авиадоставка</div>
    <div class="card">🚢 Морские грузы</div>
    <div class="card">🏬 Складирование</div>
  </div>
</section>

<section id="tracking" class="section">
  <h2>Трекинг груза</h2>
  <input id="trackInput" placeholder="LTX-0000" />
  <button class="btn" onclick="track()">Проверить</button>
  <p id="trackResult" class="small"></p>
</section>

<section id="map" class="section">
  <h2>Маршруты Европа ↔ Азия</h2>
  <p class="small">Берлин → Варшава → Алматы → Пекин</p>
</section>

<section id="about" class="section">
  <h2>О компании</h2>
  <p style="max-width:700px;margin:auto;color:#cbd5e1">
    L-Trans основана СТАСОМ из Казахстана после колледжа ACALT. Компания выросла с нуля до международного уровня.
  </p>
</section>

<footer>© 2026 L-Trans</footer>

<!-- LOGIN / DASHBOARD -->
<div class="modal" id="loginModal">
  <div class="modal-box">
    <h3>Личный кабинет</h3>

    <div id="loginForm">
      <input id="user" placeholder="Логин" /><br><br>
      <input id="pass" type="password" placeholder="Пароль" /><br><br>
      <button class="btn" onclick="login()">Войти</button>
      <button class="btn" onclick="register()">Регистрация</button>
    </div>

    <div id="dash" style="display:none">
      <p>Добро пожаловать 🚚</p>
      <p class="small">Ваши грузы:</p>
      <ul id="orders"></ul>
      <button class="btn" onclick="createOrder()">Создать груз</button>
      <button class="btn" onclick="logout()">Выйти</button>
    </div>
  </div>
</div>

<script>
let db = JSON.parse(localStorage.getItem('ltrans')||'{}');
let currentUser = null;

function openLogin(){
  document.getElementById('loginModal').style.display='flex';
}

function login(){
  let u=document.getElementById('user').value;
  let p=document.getElementById('pass').value;
  if(db[u] && db[u].pass===p){
    currentUser=u;
    showDash();
  } else alert('Ошибка входа');
}

function register(){
  let u=document.getElementById('user').value;
  let p=document.getElementById('pass').value;
  db[u]={pass:p,orders:[]};
  localStorage.setItem('ltrans',JSON.stringify(db));
  alert('Аккаунт создан');
}

function showDash(){
  document.getElementById('loginForm').style.display='none';
  document.getElementById('dash').style.display='block';
  renderOrders();
}

function renderOrders(){
  let list=document.getElementById('orders');
  list.innerHTML='';
  db[currentUser].orders.forEach(o=>{
    let li=document.createElement('li');
    li.innerText=o;
    list.appendChild(li);
  });
}

function createOrder(){
  let code='LTX-'+Math.floor(Math.random()*9000+1000);
  db[currentUser].orders.push(code+' → В пути 🚚');
  localStorage.setItem('ltrans',JSON.stringify(db));
  renderOrders();
}

function logout(){
  location.reload();
}

function track(){
  let val=document.getElementById('trackInput').value;
  document.getElementById('trackResult').innerText='Статус: '+val+' → В пути 🚚';
}
</script>

</body>
</html>
