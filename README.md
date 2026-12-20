<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>二手週邊 · 選貨落單</title>
<style>
  :root{
    --bg:#fbf7f4;
    --card:#ffffff;
    --ink:#2c2521;
    --muted:#8b7f78;
    --line:#ece3dc;
    --accent:#c2683f;
    --accent-soft:#f6e6dd;
    --ok:#4b8b5f;
    --shadow:0 2px 10px rgba(120,90,70,.07);
  }
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  body{
    margin:0;
    background:var(--bg);
    color:var(--ink);
    font-family:"Noto Sans HK","PingFang HK","Microsoft JhengHei",-apple-system,"Segoe UI",sans-serif;
    padding-bottom:120px;
  }
  .wrap{max-width:1100px;margin:0 auto;padding:0 16px}

  /* ---------- Header ---------- */
  header{
    background:linear-gradient(160deg,#fff8f3,#f7ece4);
    border-bottom:1px solid var(--line);
    padding:34px 0 26px;
  }
  .eyebrow{
    font-size:12px;letter-spacing:.18em;color:var(--accent);
    font-weight:700;text-transform:uppercase;margin-bottom:10px;
  }
  h1{
    margin:0 0 10px;font-size:30px;line-height:1.25;letter-spacing:-.01em;
    font-family:"Noto Serif HK","Songti SC",serif;font-weight:700;
  }
  .sub{margin:0;color:var(--muted);font-size:14.5px;line-height:1.7;max-width:560px}
  .notice{
    margin-top:18px;display:flex;gap:10px;align-items:flex-start;
    background:#fff;border:1px solid var(--line);border-radius:12px;
    padding:12px 14px;font-size:13px;color:#6c5f57;line-height:1.65;
    box-shadow:var(--shadow);
  }
  .notice b{color:var(--accent)}

  /* ---------- Filters ---------- */
  .filters{
    display:flex;gap:8px;flex-wrap:wrap;
    padding:20px 0 4px;
  }
  .chip{
    border:1px solid var(--line);background:#fff;color:#6c5f57;
    padding:8px 15px;border-radius:999px;font-size:13.5px;cursor:pointer;
    transition:.18s;font-weight:500;
  }
  .chip:hover{border-color:#d9c9bd}
  .chip.active{background:var(--ink);border-color:var(--ink);color:#fff}

  /* ---------- Grid ---------- */
  .grid{
    display:grid;gap:16px;padding:18px 0 30px;
    grid-template-columns:repeat(auto-fill,minmax(230px,1fr));
  }
  .card{
    background:var(--card);border:1px solid var(--line);border-radius:16px;
    overflow:hidden;box-shadow:var(--shadow);display:flex;flex-direction:column;
    transition:.2s;
  }
  .card:hover{transform:translateY(-2px);box-shadow:0 8px 22px rgba(120,90,70,.11)}
  .card.out{opacity:.55}
  .thumb{
    aspect-ratio:1/1;position:relative;
    background:
      radial-gradient(circle at 30% 25%,#fdf3ec,#f1e3d8 70%);
    display:flex;align-items:center;justify-content:center;
    color:#c8b3a3;font-size:12.5px;letter-spacing:.05em;
    border-bottom:1px solid var(--line);
  }
  .thumb span{opacity:.9}
  .badge{
    position:absolute;top:10px;left:10px;
    font-size:11px;font-weight:700;padding:4px 9px;border-radius:999px;
    background:rgba(255,255,255,.92);color:var(--accent);
  }
  .badge.res{background:#f1ece6;color:#8b7f78}
  .body{padding:14px 14px 16px;display:flex;flex-direction:column;gap:8px;flex:1}
  .name{font-size:14.5px;font-weight:600;line-height:1.45;margin:0}
  .meta{font-size:12.5px;color:var(--muted);display:flex;gap:8px;align-items:center}
  .price-row{
    display:flex;align-items:center;justify-content:space-between;gap:10px;margin-top:auto;
  }
  .price{font-size:17px;font-weight:700;color:var(--accent);font-family:"Noto Serif HK",serif}
  .price small{font-size:11px;font-weight:500;color:var(--muted);margin-left:2px}

  /* stepper */
  .stepper{display:flex;align-items:center;border:1px solid var(--line);border-radius:999px;overflow:hidden;background:#fff}
  .stepper button{
    width:32px;height:32px;border:0;background:#fff;color:var(--ink);
    font-size:16px;cursor:pointer;line-height:1;
  }
  .stepper button:disabled{color:#d6cbc3;cursor:not-allowed}
  .stepper .q{min-width:26px;text-align:center;font-size:14px;font-weight:600}
  .stepper .q.zero{color:#c9bdb5}
  .add{
    border:0;background:var(--ink);color:#fff;border-radius:999px;
    padding:8px 16px;font-size:13.5px;cursor:pointer;font-weight:600;
  }
  .add:hover{background:#40352f}
  .add:disabled{background:#ddd3cc;cursor:not-allowed}

  /* ---------- Sticky bar ---------- */
  .bar{
    position:fixed;left:0;right:0;bottom:0;z-index:20;
    background:rgba(255,255,255,.96);backdrop-filter:blur(10px);
    border-top:1px solid var(--line);
    box-shadow:0 -4px 20px rgba(120,90,70,.07);
  }
  .bar-in{
    max-width:1100px;margin:0 auto;padding:12px 16px;
    display:flex;align-items:center;gap:14px;
  }
  .bar-info{flex:1;min-width:0}
  .bar-items{font-size:12.5px;color:var(--muted);margin-bottom:3px}
  .bar-items b{color:var(--ink)}
  .bar-total{font-size:20px;font-weight:700;font-family:"Noto Serif HK",serif}
  .bar-total small{font-size:11px;font-weight:500;color:var(--muted);margin-right:4px}
  .wa{
    display:inline-flex;align-items:center;gap:8px;
    background:#25D366;color:#fff;border:0;border-radius:999px;
    padding:13px 22px;font-size:14.5px;font-weight:700;cursor:pointer;
    white-space:nowrap;box-shadow:0 4px 14px rgba(37,211,102,.32);
  }
  .wa:hover{background:#1fbe5a}
  .wa:disabled{background:#d8d2cd;box-shadow:none;cursor:not-allowed;color:#fff}
  .wa svg{width:19px;height:19px;fill:currentColor}

  /* ---------- Cart drawer ---------- */
  .drawer{
    position:fixed;inset:0;z-index:40;display:none;
    background:rgba(44,37,33,.4);
  }
  .drawer.open{display:block}
  .panel{
    position:absolute;right:0;bottom:0;left:0;max-width:520px;margin:0 auto;
    background:#fff;border-radius:20px 20px 0 0;padding:20px 20px 26px;
    max-height:76vh;overflow:auto;
    animation:up .22s ease;
  }
  @keyframes up{from{transform:translateY(30px);opacity:.6}to{transform:none;opacity:1}}
  .panel h3{margin:0 0 4px;font-size:17px;font-family:"Noto Serif HK",serif}
  .panel .hint{font-size:12.5px;color:var(--muted);margin:0 0 16px}
  .line{
    display:flex;justify-content:space-between;gap:12px;
    padding:11px 0;border-bottom:1px dashed var(--line);font-size:14px;
  }
  .line .nm{flex:1}
  .line .nm em{display:block;font-style:normal;font-size:12px;color:var(--muted);margin-top:2px}
  .panel .sum{
    display:flex;justify-content:space-between;padding:16px 0 18px;
    font-size:16px;font-weight:700;
  }
  .panel .acts{display:flex;gap:10px}
  .ghost{
    flex:1;border:1px solid var(--line);background:#fff;color:var(--ink);
    border-radius:999px;padding:12px;font-size:14px;cursor:pointer;font-weight:600;
  }
  .panel .wa{flex:1.4;justify-content:center}

  .empty{
    text-align:center;color:var(--muted);font-size:14px;padding:40px 0 30px;line-height:1.8;
  }
  footer{
    text-align:center;color:#b3a69c;font-size:12px;padding:6px 0 28px;line-height:1.8;
  }
  @media(max-width:520px){
    h1{font-size:24px}
    header{padding:26px 0 20px}
    .bar-total{font-size:18px}
    .wa{padding:12px 16px;font-size:13.5px}
    .grid{grid-template-columns:repeat(auto-fill,minmax(158px,1fr));gap:12px}
  }
</style>
</head>
<body>

<!-- ===== Header ===== -->
<header>
  <div class="wrap">
    <div class="eyebrow">Second-hand Goods · 二手週邊</div>
    <h1>朋友嘅二手週邊出清</h1>
    <p class="sub">揀好想要嘅貨品同數量，一撳下面嘅 WhatsApp 按鈕，清單會自動幫你打好，之後我哋再喺 WhatsApp 傾交收同付款方式。</p>
    <div class="notice">
      <span>ℹ️</span>
      <div>貨品數量會人手更新，可能有延誤。<b>最終有冇貨以 WhatsApp 回覆確認為準</b>，見到「已預留」即代表有人已經落單。</div>
    </div>
  </div>
</header>

<!-- ===== Filters + Grid ===== -->
<div class="wrap">
  <div class="filters" id="filters"></div>
  <div class="grid" id="grid"></div>
  <footer>此頁只作展示及落單用途，不設線上付款 · 交收地點及時間於 WhatsApp 商議</footer>
</div>

<!-- ===== Sticky bar ===== -->
<div class="bar">
  <div class="bar-in">
    <div class="bar-info">
      <div class="bar-items" id="barItems">未揀任何貨品</div>
      <div class="bar-total"><small>HK$</small><span id="barTotal">0</span></div>
    </div>
    <button class="ghost" id="openCart" style="max-width:110px;display:none">睇清單</button>
    <button class="wa" id="sendWA" disabled>
      <svg viewBox="0 0 24 24"><path d="M12.04 2c-5.5 0-9.96 4.46-9.96 9.96 0 1.76.46 3.42 1.27 4.86L2 22l5.32-1.32a9.9 9.9 0 0 0 4.72 1.2c5.5 0 9.96-4.46 9.96-9.96S17.54 2 12.04 2zm0 18.13c-1.5 0-2.9-.4-4.12-1.1l-.3-.18-3.16.78.8-3.08-.19-.31a8.16 8.16 0 0 1-1.25-4.37c0-4.52 3.68-8.2 8.2-8.2s8.2 3.68 8.2 8.2-3.67 8.26-8.18 8.26zm4.5-6.13c-.24-.12-1.45-.72-1.68-.8-.22-.08-.39-.12-.55.12-.16.25-.63.8-.77.96-.14.16-.28.19-.52.07-.24-.12-1.02-.38-1.94-1.2-.72-.64-1.2-1.43-1.34-1.67-.14-.24-.02-.38.1-.5.11-.11.24-.28.36-.42.12-.14.16-.24.24-.4.08-.16.04-.3-.02-.42-.06-.12-.55-1.33-.76-1.82-.2-.48-.4-.42-.55-.42h-.47c-.16 0-.42.06-.64.3-.22.24-.84.82-.84 2s.86 2.32.98 2.48c.12.16 1.7 2.68 4.12 3.66.58.24 1.03.39 1.38.5.58.18 1.11.16 1.53.1.46-.07 1.45-.6 1.66-1.17.2-.58.2-1.07.14-1.17-.06-.11-.22-.17-.46-.29z"/></svg>
      WhatsApp 落單
    </button>
  </div>
</div>

<!-- ===== Cart drawer ===== -->
<div class="drawer" id="drawer">
  <div class="panel">
    <h3>你揀咗嘅貨品</h3>
    <p class="hint">撳「WhatsApp 落單」會自動把以下清單填入訊息，你只需要按發送。</p>
    <div id="cartLines"></div>
    <div class="sum">
      <span>總數</span>
      <span id="cartTotal">HK$0</span>
    </div>
    <div class="acts">
      <button class="ghost" id="closeCart">繼續揀</button>
      <button class="wa" id="drawerWA" disabled>發送清單</button>
    </div>
  </div>
</div>

<script>
/* =========================================================
   ① 你要改嘅地方：電話號碼（852 + 8 位，唔要空格）
   ========================================================= */
const PHONE = "85212345678";   // ← 改做你自己 WhatsApp 號碼

/* =========================================================
   ② 貨品資料（現在係樣板，之後照你 Google Sheet 改）
      stock = 可賣數量；reserved = 已預留（唔可以揀）
   ========================================================= */
const PRODUCTS = [
  { id:"P01", name:"角色亞克力鎖匙扣 A", cat:"鎖匙扣", price:35,  stock:4, reserved:false, cond:"無盒，有小花" },
  { id:"P02", name:"畫集套裝（上下冊）", cat:"畫集",  price:120, stock:2, reserved:false, cond:"書角有輕微磨損" },
  { id:"P03", name:"亞克力立牌 B",       cat:"立牌",  price:45,  stock:1, reserved:true,  cond:"已有人預留，等付款" },
  { id:"P04", name:"角色胸章（一套 3 個）", cat:"胸章",  price:60,  stock:3, reserved:false, cond:"全新未拆" },
  { id:"P05", name:"明信片 5 張",         cat:"紙品",  price:25,  stock:6, reserved:false, cond:"有輕微壓痕" },
  { id:"P06", name:"毛絨掛件",            cat:"掛件",  price:78,  stock:2, reserved:false, cond:"拆袋齊吊牌" }
];

/* =========================================================
   ③ 以下係程式，一般唔需要改
   ========================================================= */
const cart = {};      // { id: qty }
let activeCat = "全部";

const $ = s => document.querySelector(s);
const money = n => n.toLocaleString("en-HK");

/* -------- 分類 -------- */
function renderFilters(){
  const cats = ["全部", ...new Set(PRODUCTS.map(p=>p.cat))];
  $("#filters").innerHTML = cats.map(c =>
    `<button class="chip ${c===activeCat?"active":""}" data-cat="${c}">${c}</button>`
  ).join("");
  $("#filters").querySelectorAll(".chip").forEach(b=>{
    b.onclick = () => { activeCat = b.dataset.cat; renderFilters(); renderGrid(); };
  });
}

/* -------- 貨品卡 -------- */
function renderGrid(){
  const list = PRODUCTS.filter(p => activeCat==="全部" || p.cat===activeCat);
  $("#grid").innerHTML = list.map(p=>{
    const q = cart[p.id] || 0;
    const soldOut = p.reserved || p.stock<=0;
    const badge = p.reserved
      ? `<div class="badge res">已預留</div>`
      : (p.stock<=0 ? `<div class="badge res">售罄</div>`
                    : `<div class="badge">剩 ${p.stock} 件</div>`);

    return `
    <div class="card ${soldOut?"out":""}">
      <div class="thumb">
        ${badge}
        <span>你的貨品相片<br>（此處放圖）</span>
      </div>
      <div class="body">
        <p class="name">${p.name}</p>
        <div class="meta">${p.id} · ${p.cond}</div>
        <div class="price-row">
          <div class="price">${money(p.price)}<small>HKD</small></div>
          ${ soldOut
            ? `<button class="add" disabled>不可選</button>`
            : `<div class="stepper">
                 <button data-dec="${p.id}" ${q<=0?"disabled":""}>−</button>
                 <span class="q ${q?"":"zero"}">${q}</span>
                 <button data-inc="${p.id}" ${q>=p.stock?"disabled":""}>+</button>
               </div>`
          }
        </div>
      </div>
    </div>`;
  }).join("");

  $("#grid").querySelectorAll("[data-inc]").forEach(b=>{
    b.onclick = () => change(b.dataset.inc, +1);
  });
  $("#grid").querySelectorAll("[data-dec]").forEach(b=>{
    b.onclick = () => change(b.dataset.dec, -1);
  });
}

/* -------- 加減數量 -------- */
function change(id, d){
  const p = PRODUCTS.find(x=>x.id===id);
  if(!p || p.reserved) return;
  const cur = cart[id] || 0;
  const next = Math.min(Math.max(cur + d, 0), p.stock);
  if(next === 0) delete cart[id]; else cart[id] = next;
  renderAll();
}

/* -------- 底部總計 + 按鈕狀態 -------- */
function totals(){
  let items = 0, amount = 0;
  Object.entries(cart).forEach(([id,q])=>{
    const p = PRODUCTS.find(x=>x.id===id);
    if(!p) return;
    items += q;
    amount += p.price * q;
  });
  return { items, amount };
}

function renderBar(){
  const {items, amount} = totals();
  $("#barTotal").textContent = money(amount);
  $("#barItems").innerHTML = items
    ? `已揀 <b>${items} 件</b>貨品`
    : "未揀任何貨品";
  const has = items > 0;
  $("#sendWA").disabled = !has;
  $("#drawerWA").disabled = !has;
  $("#openCart").style.display = has ? "inline-block" : "none";
}

/* -------- 訊息內容 -------- */
function buildMessage(){
  const lines = ["你好，我想買以下二手週邊：",""];
  Object.entries(cart).forEach(([id,q])=>{
    const p = PRODUCTS.find(x=>x.id===id);
    if(!p) return;
    lines.push(`• ${p.id} ${p.name} × ${q} = HK$${money(p.price*q)}`);
  });
  const {items, amount} = totals();
  lines.push("");
  lines.push(`共 ${items} 件，總額 HK$${money(amount)}`);
  lines.push("");
  lines.push("想問交收地點同付款方式，謝謝！");
  return lines.join("\n");
}

function sendWA(){
  const {items} = totals();
  if(!items) return;
  const url = `https://wa.me/${PHONE}?text=${encodeURIComponent(buildMessage())}`;
  window.open(url, "_blank");
}
$("#sendWA").onclick = sendWA;
$("#drawerWA").onclick = sendWA;

/* -------- 清單彈窗 -------- */
function renderCart(){
  const entries = Object.entries(cart);
  if(!entries.length){
    $("#cartLines").innerHTML = `<div class="empty">仲未揀任何貨品<br>撳「繼續揀」返去選購</div>`;
  } else {
    $("#cartLines").innerHTML = entries.map(([id,q])=>{
      const p = PRODUCTS.find(x=>x.id===id);
      return `<div class="line">
        <div class="nm">${p.name}<em>${p.id} × ${q}</em></div>
        <div>HK$${money(p.price*q)}</div>
      </div>`;
    }).join("");
  }
  const {amount} = totals();
  $("#cartTotal").textContent = `HK$${money(amount)}`;
}

$("#openCart").onclick = () => { renderCart(); $("#drawer").classList.add("open"); };
$("#closeCart").onclick = () => $("#drawer").classList.remove("open");
$("#drawer").onclick = e => { if(e.target.id==="drawer") $("#drawer").classList.remove("open"); };

/* -------- 一次過重畫 -------- */
function renderAll(){ renderGrid(); renderBar(); renderCart(); }

renderFilters();
renderAll();
</script>
</body>
</html>
