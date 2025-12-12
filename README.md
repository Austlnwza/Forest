/**
 * server.js
 * Single-file demo: Frontend (index.html) + Backend (Express)
 *
 * Usage:
 * 1) npm init -y
 * 2) npm install express cors helmet express-rate-limit dotenv omise uuid fs-extra body-parser
 * 3) create .env (see sample below)
 * 4) node server.js
 *
 * Notes:
 * - Frontend is served at GET /
 * - POST /checkout accepts { items: [...], method: 'truemoney'|'kbank' }
 * - Minimum for truemoney/kbank is 20 THB (validated on server)
 * - If OMISE keys configured, will attempt to create charge (Omise SDK required)
 * - orders.json stores orders for demo
 */

const express = require('express');
const fs = require('fs-extra');
const path = require('path');
const helmet = require('helmet');
const cors = require('cors');
const rateLimit = require('express-rate-limit');
const { v4: uuidv4 } = require('uuid');
require('dotenv').config();
const bodyParser = require('body-parser');
const crypto = require('crypto');

const PORT = process.env.PORT || 3000;
const ORDERS_FILE = path.join(__dirname, 'orders.json');

// ensure orders file exists
if (!fs.existsSync(ORDERS_FILE)) fs.writeJsonSync(ORDERS_FILE, []);

// helpers
async function saveOrder(order) {
  const orders = await fs.readJson(ORDERS_FILE);
  orders.push(order);
  await fs.writeJson(ORDERS_FILE, orders, { spaces: 2 });
}
async function updateOrder(id, patch) {
  const orders = await fs.readJson(ORDERS_FILE);
  const idx = orders.findIndex(o => o.id === id);
  if (idx === -1) return null;
  orders[idx] = { ...orders[idx], ...patch };
  await fs.writeJson(ORDERS_FILE, orders, { spaces: 2 });
  return orders[idx];
}
async function getOrder(id) {
  const orders = await fs.readJson(ORDERS_FILE);
  return orders.find(o => o.id === id);
}

// Omise init (optional)
let omise = null;
if (process.env.OMISE_PUBLIC_KEY && process.env.OMISE_SECRET_KEY) {
  try {
    omise = require('omise')({
      publicKey: process.env.OMISE_PUBLIC_KEY,
      secretKey: process.env.OMISE_SECRET_KEY
    });
    console.log('Omise SDK initialized.');
  } catch (e) {
    console.warn('Omise SDK not initialized:', e.message);
  }
} else {
  console.warn('OMISE keys not set — checkout will return demo URL.');
}

const app = express();

app.use(helmet());
app.use(cors());
app.use(express.json({ limit: '200kb' }));

// rate limiter (basic)
app.use(rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 250
}));

// ---------- FRONTEND (embedded) ----------
const FRONTEND_HTML = `<!doctype html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Forest Shop</title>
<style>
  body { font-family: system-ui, sans-serif; background: linear-gradient(180deg,#072b07 0%, #0a2e0a 100%); color: #fff; margin:0; padding:20px;}
  .container { max-width:900px; margin:0 auto; }
  h1 { margin-top:0; }
  .product { background:#145214; padding:14px; border-radius:8px; margin-bottom:10px; }
  button { padding:8px 12px; border-radius:6px; border:none; cursor:pointer; background:#1fa73a; color:#fff; }
  select, button, input { font-size:1rem; }
  .cart { background: rgba(255,255,255,0.03); padding:12px; border-radius:8px; margin-top:8px;}
  .muted { opacity:0.9; font-size:0.95rem; color:#dbead5; }
  .note { font-size:0.9rem; opacity:0.9; color:#cfe8c9; }
  .error { color: #ffb4b4; }
</style>
</head>
<body>
  <div class="container">
    <h1>Forest Shop</h1>
    <p class="muted">ร้านขายรหัสเกม — ทดลองบนเครื่องได้เลย</p>

    <h2>สินค้า</h2>
    <div id="product-list"></div>

    <h2>ตะกร้า</h2>
    <div id="cart" class="cart"></div>

    <h3>เลือกช่องทางชำระเงิน</h3>
    <div>
      <select id="method">
        <option value="truemoney">TrueMoney Wallet</option>
        <option value="kbank">Bank - กสิกรไทย</option>
      </select>
      <p class="note">ขั้นต่ำเติมเงิน: TrueMoney 20 บาท / กสิกรไทย 20 บาท</p>
    </div>

    <div style="margin-top:12px">
      <button onclick="checkout()">ชำระเงิน</button>
      <span id="status" class="muted" style="margin-left:12px"></span>
    </div>

    <hr style="margin:20px 0 10px 0; border-color: rgba(255,255,255,0.06)">

    <h3>คำสั่งซื้อ (ทดสอบ)</h3>
    <p class="note">หลังสร้างคำสั่งซื้อ หน้าแสดงคำสั่งซื้อจะเปิด/redirect ตาม provider (หรือ local demo ถ้าไม่มี config)</p>

  </div>

<script>
const products = [
  { id: 1, name: "Garena Shell 100", price: 35 },
  { id: 2, name: "Steam Wallet 50 THB", price: 50 },
  { id: 3, name: "Robux 100", price: 45 }
];

let cart = [];

function renderProducts(){
  let html = '';
  products.forEach(p=>{
    html += '<div class="product">';
    html += '<h3>' + p.name + '</h3>';
    html += '<p class="muted">' + p.price + ' บาท</p>';
    html += '<button onclick="addToCart(' + p.id + ')">เพิ่มลงตะกร้า</button>';
    html += '</div>';
  });
  document.getElementById('product-list').innerHTML = html;
}

function renderCart(){
  const el = document.getElementById('cart');
  if (cart.length === 0) {
    el.innerHTML = '<p class="muted">ตะกร้าว่าง</p>';
    return;
  }
  let html = '';
  cart.forEach((c,i)=>{
    html += '<div style="display:flex;justify-content:space-between;align-items:center;padding:6px 0">';
    html += '<div><strong>' + c.name + '</strong><div class="muted">' + c.price + ' บาท</div></div>';
    html += '<div><button onclick="removeItem(' + i + ')">ลบ</button></div>';
    html += '</div>';
  });
  const total = cart.reduce((s,it)=>s+it.price,0);
  html += '<hr style="border-color: rgba(255,255,255,0.04)">';
  html += '<div><strong>รวม: ' + total + ' บาท</strong></div>';
  el.innerHTML = html;
}

function addToCart(id){
  const it = products.find(p=>p.id===id);
  if (!it) return alert('สินค้าไม่ถูกต้อง');
  cart.push(it);
  renderCart();
}

function removeItem(i){
  cart.splice(i,1);
  renderCart();
}

async function checkout(){
  if (cart.length === 0) return alert('ตะกร้าไม่มีสินค้า');
  const method = document.getElementById('method').value;
  const total = cart.reduce((s,it)=>s+it.price,0);
  // frontend quick-check (server will validate too)
  if ((method === 'truemoney' || method === 'kbank') && total < 20) {
    return alert('ขั้นต่ำการชำระสำหรับช่องทางนี้คือ 20 บาท');
  }

  document.getElementById('status').textContent = 'กำลังสร้างคำสั่งซื้อ...';

  try {
    const res = await fetch('/checkout', {
      method: 'POST',
      headers: {'Content-Type':'application/json'},
      body: JSON.stringify({ items: cart, method })
    });
    const data = await res.json();
    if (!res.ok) throw new Error(data?.error || 'เกิดข้อผิดพลาด');
    // clear cart
    cart = [];
    renderCart();
    document.getElementById('status').textContent = 'คำสั่งซื้อถูกสร้าง — กำลังไปยังหน้าเกตเวย์ชำระเงิน...';
    // redirect to payment_url
    if (data.payment_url) {
      window.location.href = data.payment_url;
    } else {
      alert('สร้างคำสั่งซื้อแล้ว: ' + (data.order_id || 'id: ?'));
      document.getElementById('status').textContent = '';
    }
  } catch (err) {
    console.error(err);
    alert('Checkout failed: ' + err.message);
    document.getElementById('status').textContent = '';
  }
}

renderProducts();
renderCart();
</script>
</body>
</html>`;

// serve frontend
app.get('/', (req,res) => {
  res.set('Content-Type','text/html; charset=utf-8');
  res.send(FRONTEND_HTML);
});

// API: checkout
app.post('/checkout', async (req,res) => {
  try {
    const items = Array.isArray(req.body.items) ? req.body.items : [];
    const method = req.body.method || 'truemoney';

    if (!items.length) return res.status(400).json({ error: 'No items provided' });

    // validate items
    for (const it of items) {
      if (!it || typeof it.price !== 'number' || !it.name) {
        return res.status(400).json({ error: 'Invalid item format' });
      }
      if (it.price < 0 || it.price > 1000000) {
        return res.status(400).json({ error: 'Invalid item price' });
      }
    }

    const total = items.reduce((s,i)=>s + Number(i.price), 0);

    // Minimum rules: TrueMoney 20 THB, KBank 20 THB
    if ((method === 'truemoney' || method === 'kbank') && total < 20) {
      return res.status(400).json({ error: (method === 'truemoney' ? 'TrueMoney ต้องขั้นต่ำ 20 บาท' : 'กสิกรไทยต้องขั้นต่ำ 20 บาท') });
    }

    const orderId = uuidv4();
    const order = {
      id: orderId,
      items,
      total,
      currency: 'THB',
      method,
      status: 'pending',
      created_at: new Date().toISOString()
    };

    await saveOrder(order);

    // If Omise configured, create charge (amount in satang)
    if (omise) {
      try {
        const amountSatang = Math.round(total * 100);
        const charge = await omise.charges.create({
          amount: amountSatang,
          currency: 'thb',
          description: `Forest Shop order #${orderId}`,
          return_uri: (process.env.RETURN_URI || `${req.protocol}://${req.get('host')}/order/${orderId}`)
        });
        await updateOrder(orderId, { status: 'created', provider_charge: { id: charge.id, authorize_uri: charge.authorize_uri } });
        const paymentUrl = charge.authorize_uri || (process.env.RETURN_URI || `${req.protocol}://${req.get('host')}/order/${orderId}`);
        return res.json({ payment_url: paymentUrl, order_id: orderId });
      } catch (err) {
        console.error('Omise create charge error:', err);
        // return fallback local order page
        return res.status(500).json({ error: 'Payment provider failed, try later', detail: err.message });
      }
    } else {
      // Fallback: return local order view (for testing)
      const demoUrl = `${req.protocol}://${req.get('host')}/order/${orderId}`;
      return res.json({ payment_url: demoUrl, order_id: orderId, warning: 'Omise not configured — using local demo URL' });
    }

  } catch (err) {
    console.error('Checkout error:', err);
    return res.status(500).json({ error: 'Failed to create checkout', detail: err.message });
  }
});

// order view (simple)
app.get('/order/:id', async (req,res) => {
  const id = req.params.id;
  const order = await getOrder(id);
  if (!order) return res.status(404).send('Order not found');
  res.set('Content-Type','text/html; charset=utf-8');
  res.send(`<h1>Forest Shop — Order ${id}</h1><pre>${JSON.stringify(order,null,2)}</pre><p><a href="/">กลับหน้าแรก</a></p>`);
});

// webhook example: raw body (for signature check if needed)
app.post('/webhook', bodyParser.raw({ type: '*/*' }), async (req,res) => {
  try {
    const headerSig = req.get('x-omise-signature') || req.get('x-signature') || '';
    const webhookSecret = process.env.OMISE_WEBHOOK_SECRET || '';
    let verified = false;
    if (webhookSecret && headerSig) {
      const hmac = crypto.createHmac('sha256', webhookSecret);
      hmac.update(req.body || '');
      const digest = hmac.digest('hex');
      verified = (digest === headerSig);
    } else {
      console.warn('Webhook received but no secret/header to verify.');
    }

    let payload;
    try { payload = JSON.parse(req.body.toString()); } catch (e) { payload = req.body.toString(); }

    console.log('Webhook payload:', payload, 'verified:', verified);

    if (payload && payload.data && payload.data.object && payload.data.object.description) {
      const desc = payload.data.object.description || '';
      const match = desc.match(/#([0-9a-fA-F-\\-]{8,})/);
      if (match) {
        const orderId = match[1];
        await updateOrder(orderId, { status: payload.event || 'paid', provider_webhook: payload, webhook_verified: verified });
      }
    }

    res.status(200).send('OK');
  } catch (err) {
    console.error('Webhook handling error:', err);
    res.status(500).send('ERR');
  }
});

// health
app.get('/health', (req,res) => res.json({ ok: true, ts: Date.now() }));

app.listen(PORT, () => {
  console.log(`Forest Shop running at http://localhost:${PORT}`);
  if (!process.env.OMISE_PUBLIC_KEY) {
    console.log('Note: OMISE keys not set — checkout will use local demo URL.');
  }
});
