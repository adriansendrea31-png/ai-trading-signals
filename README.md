# ai-trading-signals

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080d18">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black">
<meta name="apple-mobile-web-app-title" content="AI Trading">
<link rel="manifest" href="manifest.json">
<title>AI Trading Signals</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080d18;color:#f4f6fc;font-family:-apple-system,BlinkMacSystemFont,Arial,sans-serif;padding:22px 17px}
header{display:flex;justify-content:space-between;align-items:center;margin:12px 0 25px}
h1{font-size:23px;margin:0}
small{color:#8995aa}
.logo{color:#46d6a0;font-weight:bold}
.panel{background:#121c2c;border:1px solid #24344a;border-radius:17px;padding:17px;margin:14px 0}
h2{font-size:17px;margin:0 0 15px}
.market{display:flex;justify-content:space-between;align-items:center;padding:14px 0;border-bottom:1px solid #293448}
.market:last-child{border:0}
.name{font-weight:600}
.wait{color:#f4c66b;font-weight:bold}
.status{background:#263044;padding:7px 12px;border-radius:20px;font-size:12px}
button{width:100%;padding:15px;border:0;border-radius:12px;background:#24c994;color:#07130f;font-size:16px;font-weight:bold;margin-top:12px}
footer{text-align:center;color:#77849b;font-size:12px;margin:25px 0}
</style>
</head>
<body>
<header>
 <div>
  <h1>AI Trading Signals</h1>
  <small>Libertex Edition</small>
 </div>
 <span class="logo">● ONLINE UI</span>
</header>

<div class="panel">
 <h2>Состояние системы</h2>
 <div class="market">
  <span>Подключение к рынку</span>
  <span class="wait">НЕ ПОДКЛЮЧЕНО</span>
 </div>
 <div class="market">
  <span>Анализ ИИ</span>
  <span class="wait">ОЖИДАНИЕ ДАННЫХ</span>
 </div>
 <div class="market">
  <span>Автоторговля</span>
  <span class="wait">ВЫКЛЮЧЕНА</span>
 </div>
</div>

<div class="panel">
 <h2>Торговые сигналы</h2>
 <div id="markets"></div>
 <button onclick="refresh()">Обновить интерфейс</button>
</div>

<div class="panel">
 <h2>Управление риском</h2>
 <div class="market"><span>Риск на сделку</span><b>0,25–0,5%</b></div>
 <div class="market"><span>Таймфреймы</span><b>D1 / H4 / H1 / M15</b></div>
 <div class="market"><span>Stop Loss / Take Profit</span><b>После анализа</b></div>
</div>

<footer>
 AI Trading Signals © 2026<br>
 Демо-интерфейс. Не является источником торговых сигналов.
</footer>

<script>
const instruments=[
 "EUR/USD","GBP/USD","USD/JPY","CAD/JPY",
 "XAU/USD","XAG/USD","BRENT","NASDAQ",
 "S&P 500","BTC/USD","ETH/USD"
];

function refresh(){
 document.getElementById("markets").innerHTML=
 instruments.map(name=>`
 <div class="market">
  <span class="name">${name}</span>
  <span class="status wait">WAIT</span>
 </div>`).join("");
}
refresh();

if("serviceWorker" in navigator){
 window.addEventListener("load",()=>{
  navigator.serviceWorker.register("./sw.js").catch(()=>{});
 });
}
</script>
</body>
</html>
