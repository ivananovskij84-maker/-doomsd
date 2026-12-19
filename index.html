<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
<title>ЗОЛА: Убежище 13</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=Unbounded:wght@500;700&display=swap">
<style>
:root{
  --bg:#0d1514;--rock:#16201e;--slab:#1d2b28;--line:#2b3d39;
  --amber:#ffb347;--mint:#7ee2a8;--rust:#d2603f;--bone:#ece6d8;--dim:#8fa39d;
  --h:'Unbounded','Arial Black',sans-serif;--b:'IBM Plex Sans',system-ui,sans-serif
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent;user-select:none}
html,body{height:100%;width:100%;overflow:hidden;overflow-x:hidden;background:var(--bg);color:var(--bone);font-family:var(--b);overscroll-behavior:none}
button{font:inherit;color:inherit;background:none;border:0;cursor:pointer}
button:focus-visible{outline:2px solid var(--amber);outline-offset:2px}
#app{height:100%;width:100%;max-width:480px;margin:0 auto;display:flex;flex-direction:column;position:relative;overflow:hidden;padding-top:env(safe-area-inset-top,0px)}
/* resource strip */
.strip{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;padding:10px 10px 8px}
.res{background:var(--rock);border:1px solid var(--line);border-radius:10px;padding:6px 8px;display:flex;flex-direction:column;gap:1px}
.res span{font-size:11px;color:var(--dim)}
.res b{font:500 14px var(--h);letter-spacing:-.02em}
.res small{font-size:10px;color:var(--mint)}
.view{flex:1;overflow-y:auto;overflow-x:hidden;touch-action:pan-y;padding:0 10px 96px;position:relative}
/* surface */
.sky{height:92px;border-radius:14px 14px 0 0;position:relative;overflow:hidden;background:linear-gradient(#5b4a3c,#c48a52 88%,#e2b17a);display:flex;align-items:flex-end;justify-content:space-between;padding:10px 14px}
.sky::before{content:"";position:absolute;left:0;right:0;bottom:0;height:34px;background:#2a2119;clip-path:polygon(0 60%,18% 30%,40% 55%,62% 20%,82% 50%,100% 35%,100% 100%,0 100%)}
.sky div{position:relative;z-index:1}
.sky h1{font:700 17px var(--h);color:#241a12;letter-spacing:-.02em}
.sky p{font-size:12px;color:#3a2a1c}
.hatch{position:relative;z-index:1;font-size:12px;background:#241a12;color:var(--amber);padding:5px 10px;border-radius:20px}
.shaft{background:repeating-linear-gradient(90deg,#121b19 0 6px,#141e1c 6px 12px);border:1px solid var(--line);border-top:0;border-radius:0 0 14px 14px;padding:0 0 6px}
.floor{display:grid;grid-template-columns:64px 1fr auto;gap:10px;align-items:center;padding:10px;margin:6px 6px 0;background:var(--slab);border:1px solid var(--line);border-radius:10px;position:relative}
.floor.full{border-color:var(--amber)}
.floor.full .room{animation:glow 1.6s ease-in-out infinite}
@keyframes glow{50%{box-shadow:0 0 18px rgba(255,179,71,.55)}}
.room{width:64px;height:64px;border-radius:8px;display:grid;place-items:center;font-size:30px;background:radial-gradient(circle at 50% 40%,var(--c) 0,#0e1514 85%);border:1px solid var(--line)}
.fi h3{font:500 14px var(--h);letter-spacing:-.02em}
.fi p{font-size:12px;color:var(--dim);margin-top:2px}
.fi .bar{height:5px;background:#0d1514;border-radius:3px;margin-top:8px;overflow:hidden}
.fi .bar i{display:block;height:100%;background:var(--c);transition:width .25s}
.fa{display:flex;flex-direction:column;gap:6px;align-items:stretch;min-width:92px}
.btn{padding:9px 10px;border-radius:8px;font:600 13px var(--b);text-align:center;transition:transform .1s}
.btn:active{transform:scale(.95)}
.get{background:var(--amber);color:#2b1c05}
.get:disabled{background:#2c3a37;color:var(--dim)}
.upg{background:transparent;border:1px solid var(--mint);color:var(--mint);font-size:12px}
.upg:disabled{border-color:var(--line);color:var(--dim)}
.star-btn{background:rgba(255,179,71,.15);border:1px solid var(--amber);color:var(--amber)}
/* dock */
.dock{position:absolute;left:12px;right:12px;bottom:calc(10px + env(safe-area-inset-bottom,0px));display:grid;grid-template-columns:repeat(6,1fr);background:#0a100f;border:1px solid var(--line);border-radius:18px;padding:4px;box-shadow:0 8px 24px rgba(0,0,0,.5)}
.dock button{padding:7px 0 5px;font-size:10px;color:var(--dim);border-radius:13px;display:flex;flex-direction:column;align-items:center;gap:2px;position:relative}
.dock button span{font-size:18px;filter:grayscale(1) opacity(.7)}
.dock button.on{background:var(--slab);color:var(--bone)}
.dock button.on span{filter:none}
.dot{position:absolute;top:4px;right:20%;width:8px;height:8px;border-radius:50%;background:var(--rust)}
/* cards */
.card{background:var(--slab);border:1px solid var(--line);border-radius:12px;padding:14px;margin-top:10px}
.card.star-card{border-color:rgba(255,179,71,.45);background:linear-gradient(160deg,rgba(255,179,71,.07),var(--slab))}
.card.afk-card{border-color:rgba(126,226,168,.4);background:linear-gradient(160deg,rgba(126,226,168,.07),var(--slab))}
.card h2{font:500 15px var(--h);letter-spacing:-.02em}
.card p{font-size:13px;color:var(--dim);margin-top:4px;line-height:1.4}
.row{display:flex;gap:8px;align-items:center;justify-content:space-between;margin-top:12px;flex-wrap:wrap}
.tag{font-size:12px;padding:3px 8px;border-radius:20px;background:#0d1514;border:1px solid var(--line);color:var(--bone)}
.tag.m{color:var(--mint)}.tag.a{color:var(--amber)}.tag.r{color:var(--rust)}
.head{padding:14px 2px 2px}.head h1{font:700 20px var(--h);letter-spacing:-.03em}.head p{color:var(--dim);font-size:13px;margin-top:4px}
.prog{height:8px;background:#0d1514;border-radius:4px;overflow:hidden;margin-top:12px}.prog i{display:block;height:100%;background:var(--mint)}
.log{margin-top:12px;font-size:12px;color:var(--dim);line-height:1.6}.log b{color:var(--bone);font-weight:500}
.task.done h2{color:var(--mint)}
/* toast */
.toast{position:fixed;left:14px;right:14px;top:calc(12px + env(safe-area-inset-top,0px));z-index:60;background:var(--slab);color:var(--bone);border:1px solid var(--amber);padding:11px 14px;border-radius:12px;font-size:13px;line-height:1.35;opacity:0;visibility:hidden;pointer-events:none;transform:translateY(-24px);transition:transform .22s,opacity .22s,visibility .22s;box-shadow:0 8px 24px rgba(0,0,0,.55)}
.toast.on{opacity:1;visibility:visible;pointer-events:auto;transform:none}
.hdr{display:flex;align-items:center;gap:10px;padding:10px 10px 0}
.menu{width:38px;height:38px;border-radius:10px;background:var(--rock);border:1px solid var(--line);display:grid;place-items:center;font-size:18px;flex:none}
.lvl{flex:1}.lvl b{font:500 12px var(--h)}
.scrim{position:absolute;inset:0;background:rgba(0,0,0,.6)}
.drawer{position:absolute;inset:0;z-index:40;visibility:hidden}.drawer.on{visibility:visible}
.panel{position:absolute;left:0;top:0;bottom:0;width:84%;max-width:340px;background:#0f1816;border-right:1px solid var(--line);padding:calc(18px + env(safe-area-inset-top,0px)) 14px 20px;overflow:auto;transform:translateX(-100%);transition:transform .25s}
.drawer.on .panel{transform:none}
.page{position:absolute;inset:0;z-index:35;background:var(--bg);overflow-y:auto;overflow-x:hidden;touch-action:pan-y;padding:calc(10px + env(safe-area-inset-top,0px)) 12px 28px;transform:translateX(100%);transition:transform .25s,visibility .25s;visibility:hidden}
.page.on{transform:none;visibility:visible}
.av{width:44px;height:44px;border-radius:50%;background:linear-gradient(135deg,var(--amber),var(--rust));display:grid;place-items:center;font:700 17px var(--h);color:#2b1c05;flex:none}
.mi{display:flex;gap:10px;align-items:center;width:100%;padding:12px;margin-top:10px;border-radius:10px;background:var(--slab);border:1px solid var(--line);font-size:14px;text-align:left}
.sec{font-size:12px;color:var(--dim);margin:18px 0 4px}
.who{display:flex;align-items:center;gap:10px;padding:9px 0;border-top:1px solid var(--line)}
.who .av{width:36px;height:36px;font-size:14px}.who small{display:block;color:var(--dim);font-size:11px}
.link{background:#0a100f;border:1px dashed var(--line);border-radius:10px;padding:10px;font-size:12px;color:var(--mint);word-break:break-all;user-select:text}
.btns{display:grid;grid-template-columns:1.2fr 1fr;gap:8px;margin-top:10px}
.ev{display:flex;gap:12px;align-items:center;width:100%;margin-top:10px;padding:12px;border-radius:12px;background:linear-gradient(90deg,#3a1d14,#1d2b28);border:1px solid var(--rust);animation:glow 1.6s ease-in-out infinite}
/* map / sectors */
.map-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:8px;margin-top:10px}
.sector{background:var(--slab);border:1px solid var(--line);border-radius:12px;padding:12px;display:flex;flex-direction:column;gap:6px;text-align:left}
.sector.active{border-color:var(--amber);box-shadow:0 0 14px rgba(255,179,71,.2)}
.sector.locked{opacity:.78}
.sector-top{display:flex;align-items:center;justify-content:space-between;gap:6px}
.sector-ic{font-size:24px}
.sector h3{font:500 13px var(--h);letter-spacing:-.02em}
.sector p{font-size:11px;color:var(--dim);line-height:1.35}
.ov{position:absolute;inset:0;z-index:50;background:rgba(0,0,0,.72);display:none;align-items:flex-end}.ov.on{display:flex}
.sheet{width:100%;background:var(--slab);border-radius:18px 18px 0 0;padding:16px 14px calc(18px + env(safe-area-inset-bottom,0px));border:1px solid var(--line)}
.scene{height:130px;margin:-16px -14px 12px;border-radius:18px 18px 0 0;display:grid;place-items:center;font-size:64px;background:radial-gradient(circle at 50% 70%,var(--sc),#0d1514 75%)}
.opt{display:block;width:100%;text-align:left;padding:12px;margin-top:8px;border-radius:10px;border:1px solid var(--line);background:#0f1816}
.opt b{display:block;font-size:14px;font-weight:600}.opt small{color:var(--dim);font-size:12px}
.track{position:relative;height:16px;margin-top:6px}
.walker{position:absolute;left:0;font-size:14px;animation:walk 6s linear infinite alternate}
@keyframes walk{to{left:calc(100% - 16px)}}
.ember{position:absolute;bottom:26px;width:3px;height:3px;border-radius:50%;background:#ffd18a;animation:up 4s linear infinite}
@keyframes up{to{transform:translateY(-60px);opacity:0}}
@media (prefers-reduced-motion:reduce){.walker,.ember,.ev,.floor.full .room{animation:none}*{transition:none!important}}
</style>
</head>
<body>
<div id="app">
  <div class="hdr" id="hdr"></div>
  <div class="strip" id="strip"></div>
  <div class="view" id="view"></div>
  <div class="dock" id="dock">
    <button data-t="home" class="on"><span>🏚</span>Бункер</button>
    <button data-t="map"><span>🗺</span>Карта</button>
    <button data-t="exp"><span>🧭</span>Вылазки</button>
    <button data-t="ny"><span>🎄</span>Новый год</button>
    <button data-t="ref"><span>🤝</span>Реф</button>
    <button data-t="store"><span>⭐</span>Звёзды<i class="dot" id="radioDot" hidden></i></button>
  </div>
  <div class="drawer" id="drawer"><div class="scrim" data-x="dclose"></div><aside class="panel" id="panel"></aside></div>
  <div class="page" id="page"></div>
  <div class="ov" id="ov" data-x="ovclose"><div class="sheet" id="sheet"></div></div>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>
</div>

<script>
/* ---------- Telegram & API ---------- */
const tg = window.Telegram && window.Telegram.WebApp;
let userName = 'Смотритель';
if (tg) {
  try {
    tg.ready(); tg.expand();
    tg.setHeaderColor('#0d1514'); tg.setBackgroundColor('#0d1514');
    if (tg.disableVerticalSwipes) tg.disableVerticalSwipes();
    const u = tg.initDataUnsafe && tg.initDataUnsafe.user;
    if (u && u.first_name) userName = u.first_name;
  } catch (e) {}
}
const haptic = (k='light') => {
  try {
    tg && tg.HapticFeedback && (
      k==='ok' ? tg.HapticFeedback.notificationOccurred('success') :
      k==='bad' ? tg.HapticFeedback.notificationOccurred('error') :
      tg.HapticFeedback.impactOccurred('light')
    );
  } catch(e){}
};

const STARS_API_URL = 'https://floral-heart-a278.ivananovskij84.workers.dev';
const BOT_USERNAME = 'mybizassistant_tetrisbot';
const CHANNEL_URL = 'https://t.me/Dooms0238';
const uid = String((tg && tg.initDataUnsafe && tg.initDataUnsafe.user && tg.initDataUnsafe.user.id) || 'demo');
const refCode = 'CHRONO-' + uid.replace(/[^a-zA-Z0-9_-]/g, '');
const tgStartParam = `ref_${encodeURIComponent(refCode)}`;

function generateRefLink(){
  const cleanBot = String(BOT_USERNAME || '').replace(/^@/, '').trim();
  if (cleanBot) {
    return `https://t.me/${cleanBot}?startapp=${tgStartParam}`;
  }
  const originPath = (window.location && window.location.origin && window.location.origin !== 'null')
    ? `${window.location.origin}${window.location.pathname || '/'}`
    : '';
  if (originPath && /^https?:\/\//i.test(originPath)) {
    const sep = originPath.includes('?') ? '&' : '?';
    return `${originPath}${sep}ref=${encodeURIComponent(refCode)}&startapp=${tgStartParam}`;
  }
  return `https://t.me/share/url?url=${encodeURIComponent('https://example.com')}&text=${encodeURIComponent('Код призыва в Убежище 13: ' + refCode)}`;
}
const refLink = () => generateRefLink();

/* ---------- Защита ID создателя и система тестеров ---------- */
const CREATOR_HASH = '69f4f6be05ac253c932137b2377d2e115e830e4ad74ae915812454e2f70cd169';
const CREATOR_SALT = 'zola_bunker13_creator_salt_v1';
const TESTER_STORAGE_KEY = 'zola13_tester_hashes_v1';

async function sha256Hex(str){
  try {
    const buf = new TextEncoder().encode(str);
    const dig = await crypto.subtle.digest('SHA-256', buf);
    return Array.from(new Uint8Array(dig)).map(b => b.toString(16).padStart(2,'0')).join('');
  } catch(e){ return ''; }
}

function normalizeId(raw){
  const s = String(raw || '').trim().replace(/^@/, '');
  return /^[0-9]{5,20}$/.test(s) ? s : '';
}

function loadTesterHashes(){
  const set = new Set(Array.isArray(G.testerHashes) ? G.testerHashes : []);
  try {
    const raw = localStorage.getItem(TESTER_STORAGE_KEY);
    if (raw) {
      const arr = JSON.parse(raw);
      if (Array.isArray(arr)) arr.forEach(x => { if (typeof x === 'string' && x) set.add(x); });
    }
  } catch(e){}
  return Array.from(set);
}

function saveTesterHashes(list){
  const clean = Array.from(new Set((list || []).filter(x => typeof x === 'string' && x.length === 64)));
  G.testerHashes = clean;
  try { localStorage.setItem(TESTER_STORAGE_KEY, JSON.stringify(clean)); } catch(e){}
  try { tg && tg.CloudStorage && tg.CloudStorage.setItem(TESTER_STORAGE_KEY, JSON.stringify(clean)); } catch(e){}
  save();
}

let isCreatorVerified = false;
let isTesterVerified = false;
let currentUidRaw = '';

const BUILTIN_TESTER_HASHES = [];

function loadTesterHashesCloud(cb){
  if (tg && tg.CloudStorage && tg.CloudStorage.getItem) {
    try {
      tg.CloudStorage.getItem(TESTER_STORAGE_KEY, (err, v) => {
        const list = new Set(loadTesterHashes().concat(BUILTIN_TESTER_HASHES));
        if (!err && v) {
          try {
            const arr = JSON.parse(v);
            if (Array.isArray(arr)) arr.forEach(x => { if (typeof x === 'string' && x.length === 64) list.add(x); });
          } catch(e){}
        }
        cb(Array.from(list));
      });
      return;
    } catch(e){}
  }
  cb(Array.from(new Set(loadTesterHashes().concat(BUILTIN_TESTER_HASHES))));
}

function getActorTelegramId(){
  const tgUser = tg && tg.initDataUnsafe && tg.initDataUnsafe.user;
  const fromTg = normalizeId(tgUser && tgUser.id ? tgUser.id : '');
  if (fromTg) return fromTg;
  return normalizeId(uid !== 'demo' ? uid : '');
}

async function syncTestersFromServer(){
  if (!STARS_API_URL) return null;
  const actorId = getActorTelegramId();
  try {
    const res = await fetch(`${STARS_API_URL}/api/testers/list`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      cache: 'no-store',
      body: JSON.stringify({ userId: actorId || uid, initData: (tg && tg.initData) || '' })
    });
    if (!res.ok) return null;
    const data = await res.json().catch(() => null);
    if (data && data.ok && Array.isArray(data.hashes)) return data.hashes;
  } catch(e){}
  return null;
}

async function pushTesterToServer(hash, action){
  if (!STARS_API_URL || !isCreatorVerified) return false;
  const actorId = getActorTelegramId() || '8292953386';
  try {
    const res = await fetch(`${STARS_API_URL}/api/testers/set`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      cache: 'no-store',
      body: JSON.stringify({ hash, action, userId: actorId, initData: (tg && tg.initData) || '' })
    });
    if (!res.ok) return false;
    const data = await res.json().catch(() => null);
    return !!(data && data.ok);
  } catch(e){ return false; }
}

async function verifyRolesAccess(){
  const rawId = getActorTelegramId();
  currentUidRaw = rawId;
  if (!rawId) {
    isCreatorVerified = false;
    isTesterVerified = false;
    renderHdr();
    return;
  }
  const userHash = await sha256Hex(CREATOR_SALT + ':' + rawId);
  isCreatorVerified = (userHash === CREATOR_HASH);

  loadTesterHashesCloud(async (cloudHashes) => {
    const serverHashes = await syncTestersFromServer();
    const hasServer = Array.isArray(serverHashes);
    const merged = new Set(hasServer ? serverHashes : cloudHashes);
    if (hasServer) {
      G.testerHashes = Array.from(merged);
      try { localStorage.setItem(TESTER_STORAGE_KEY, JSON.stringify(G.testerHashes)); } catch(e){}
      try { tg && tg.CloudStorage && tg.CloudStorage.setItem(TESTER_STORAGE_KEY, JSON.stringify(G.testerHashes)); } catch(e){}
    }
    isTesterVerified = isCreatorVerified || (!!userHash && merged.has(userHash));
    renderHdr();
  });
}

async function addTesterById(rawId){
  if (!isCreatorVerified) { toast('Доступ запрещён'); return; }
  const cleanId = normalizeId(rawId);
  if (!cleanId) {
    haptic('bad');
    toast('Введите корректный числовой Telegram ID (например, 123456789)');
    return;
  }
  const hash = await sha256Hex(CREATOR_SALT + ':' + cleanId);
  if (!hash) {
    haptic('bad');
    toast('Ошибка хеширования ID');
    return;
  }
  const list = loadTesterHashes();
  if (!list.includes(hash)) {
    list.push(hash);
    saveTesterHashes(list);
  }
  const synced = await pushTesterToServer(hash, 'add');
  await verifyRolesAccess();
  haptic('ok');
  toast('Роль «Тестер» выдана для ID ' + cleanId + (synced ? ' (синхр. с сервером)' : ' (локально — проверьте воркер /api/testers/set)'));
  openCreatorSheet();
}

async function removeTesterHash(hash){
  if (!isCreatorVerified) { toast('Доступ запрещён'); return; }
  const list = loadTesterHashes().filter(x => x !== hash);
  saveTesterHashes(list);
  const synced = await pushTesterToServer(hash, 'remove');
  await verifyRolesAccess();
  haptic('ok');
  toast(synced ? 'Роль тестера снята (сервер обновлён)' : 'Роль тестера снята локально');
  openCreatorSheet();
}

function grantAllResourcesAmount(rawAmount){
  if (!isCreatorVerified) { toast('Доступ запрещён'); return; }
  const amt = Math.floor(Number(rawAmount));
  if (!Number.isFinite(amt) || amt <= 0) {
    haptic('bad');
    toast('Введите число больше 0');
    return;
  }
  const safeAmt = Math.min(100000000, amt);
  G.res.power += safeAmt;
  G.res.water += safeAmt;
  G.res.food += safeAmt;
  G.res.scrap += safeAmt;
  G.sparks += safeAmt;
  haptic('ok');
  save();
  render();
  toast(`Выдано по ${safeAmt} всех ресурсов (⚡💧🌾🔩 и ✦)`);
}

function grantCreatorRes(kind){
  if (!isCreatorVerified) { toast('Доступ запрещён'); return; }
  if (kind === 'boost') { G.boostEnd = Math.max(Date.now(), G.boostEnd) + 60 * 60000; toast('Форсаж ×2 на 60 мин включён'); }
  else if (kind === 'patchreset') { G.seenPatches = []; try { localStorage.removeItem(PATCH_SEEN_KEY); } catch(e){} toast('История обновлений сброшена'); }
  haptic('ok'); save(); render();
}

function openCreatorSheet(){
  if (!isCreatorVerified) { toast('Доступ запрещён'); return; }
  const testers = loadTesterHashes();
  const testerRows = testers.length
    ? testers.map((th, idx) => `<div style="display:flex;align-items:center;justify-content:space-between;gap:8px;padding:6px 0;border-top:1px solid var(--line);font-size:12px">
        <span>Тестер #${idx + 1} · <code style="color:var(--mint)">${th.slice(0, 10)}…</code></span>
        <button class="btn upg" style="padding:4px 8px;font-size:11px" data-x="remtester" data-h="${th}">Снять</button>
      </div>`).join('')
    : '<div style="font-size:12px;color:var(--dim);margin-top:6px">Список тестеров пока пуст.</div>';

  $('#sheet').innerHTML = `
    <div class="scene" style="--sc:#6b4e1e">👑</div>
    <h2 style="font:500 17px var(--h)">Панель создателя</h2>
    <p style="color:var(--dim);font-size:12px;margin-top:4px;line-height:1.35">Введите количество — оно выдастся сразу всем ресурсам (⚡, 💧, 🌾, 🔩, ✦).</p>
    <div style="display:flex;gap:8px;margin-top:10px">
      <input id="creatorAllAmount" type="number" min="1" max="100000000" placeholder="Сколько всех ресурсов выдать" style="flex:1;padding:10px 12px;border-radius:10px;border:1px solid var(--line);background:#0d1514;color:var(--bone);font:500 13px var(--b)">
      <button class="btn get" data-x="cgrantall">Выдать</button>
    </div>
    <div class="card" style="margin-top:12px;padding:10px">
      <b style="font-size:13px">Выдача роли «Тестер» по ID аккаунта</b>
      <div style="display:flex;gap:8px;margin-top:8px">
        <input id="testerIdInput" type="text" inputmode="numeric" placeholder="Telegram ID друга" style="flex:1;padding:9px 11px;border-radius:10px;border:1px solid var(--line);background:#0d1514;color:var(--bone);font:500 13px var(--b)">
        <button class="btn upg" data-x="addtester">Выдать</button>
      </div>
      ${testerRows}
    </div>
    <div class="btns" style="margin-top:10px">
      <button class="opt" style="margin-top:0" data-x="cgrant" data-k="boost"><b>Форсаж ×2 (60 мин)</b><small>Тест добычи</small></button>
      <button class="opt" style="margin-top:0" data-x="cgrant" data-k="patchreset"><b>Сброс патчноутов</b><small>Показать снова</small></button>
    </div>`;
  $('#ov').classList.add('on');
}

/* ---------- Меню тестера (настоящий FPS + диагностика) ---------- */
let fpsRafId = null;
let fpsLastTime = 0;
let fpsFrames = 0;
let fpsCurrent = 0;
let fpsMin = 999;
let fpsAvg = 0;
let fpsSamples = [];
let fpsFrameMs = 0;

function stopFpsMonitor(){
  if (fpsRafId !== null) {
    cancelAnimationFrame(fpsRafId);
    fpsRafId = null;
  }
}

function startFpsMonitor(){
  stopFpsMonitor();
  fpsLastTime = performance.now();
  fpsFrames = 0;
  fpsMin = 999;
  fpsSamples = [];
  const loop = (now) => {
    fpsFrames++;
    const dt = now - fpsLastTime;
    if (dt >= 400) {
      fpsFrameMs = dt / Math.max(1, fpsFrames);
      fpsCurrent = Math.round((fpsFrames * 1000) / dt);
      if (fpsCurrent > 0 && fpsCurrent < fpsMin) fpsMin = fpsCurrent;
      fpsSamples.push(fpsCurrent);
      if (fpsSamples.length > 30) fpsSamples.shift();
      fpsAvg = Math.round(fpsSamples.reduce((a, b) => a + b, 0) / fpsSamples.length);
      fpsFrames = 0;
      fpsLastTime = now;
      const elFps = document.getElementById('testerFpsVal');
      const elMeta = document.getElementById('testerFpsMeta');
      if (elFps) elFps.textContent = fpsCurrent + ' FPS';
      if (elMeta) elMeta.textContent = `avg ${fpsAvg} · min ${fpsMin === 999 ? fpsCurrent : fpsMin} · ${fpsFrameMs.toFixed(1)} ms`;
    }
    if ($('#ov').classList.contains('on') && document.getElementById('testerFpsVal')) {
      fpsRafId = requestAnimationFrame(loop);
    } else {
      fpsRafId = null;
    }
  };
  fpsRafId = requestAnimationFrame(loop);
}

async function runTesterDiagnostics(){
  const out = document.getElementById('testerDiagOut');
  if (out) out.textContent = 'Проверка...';
  let lsOk = false;
  try { localStorage.setItem('__zola_diag', '1'); localStorage.removeItem('__zola_diag'); lsOk = true; } catch(e){}
  const hasInitData = !!(tg && tg.initData && tg.initData.length > 0);
  let apiStatus = 'нет ответа';
  try {
    const t0 = performance.now();
    const r = await fetch(`${STARS_API_URL}/api/referral/sync`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ refCode, userId: uid, username: userName, level: G.lvl, initData: (tg && tg.initData) || '' })
    });
    const ms = Math.round(performance.now() - t0);
    apiStatus = `HTTP ${r.status} (${ms} мс)`;
  } catch(e){
    apiStatus = 'ошибка сети';
  }
  const info = `UID: ${currentUidRaw || uid} | initData: ${hasInitData ? 'OK' : 'пусто'} | LS: ${lsOk ? 'OK' : 'ERR'} | API: ${apiStatus} | Refs: ${G.refs.length}`;
  if (out) out.textContent = info;
  toast('Диагностика завершена');
}

function openTesterSheet(){
  if (!isTesterVerified) { toast('Доступ только для тестеров'); return; }
  $('#sheet').innerHTML = `
    <div class="scene" style="--sc:#245a4e">🧪</div>
    <h2 style="font:500 17px var(--h)">Меню тестера</h2>
    <p style="color:var(--dim);font-size:12px;margin-top:4px">Реальный замер FPS, диагностика клиента и безопасные тесты.</p>
    <div class="card" style="margin-top:10px;padding:12px">
      <div class="row" style="margin-top:0">
        <b style="font-size:14px">Настоящий FPS</b>
        <span id="testerFpsVal" class="tag m">${fpsCurrent || '...'} FPS</span>
      </div>
      <p id="testerFpsMeta" style="margin-top:6px;font-size:12px;color:var(--dim)">Замер через requestAnimationFrame...</p>
    </div>
    <div class="card" style="margin-top:10px;padding:12px">
      <div class="row" style="margin-top:0">
        <b style="font-size:13px">Проверка системы</b>
        <button class="btn upg" style="padding:6px 10px;font-size:12px" data-x="tdiag">Проверить</button>
      </div>
      <p id="testerDiagOut" style="margin-top:6px;font-size:12px;color:var(--mint);word-break:break-word">Нажмите «Проверить» для теста API, хранилища и Telegram.</p>
    </div>
    <div class="btns" style="margin-top:10px">
      <button class="opt" style="margin-top:0" data-x="tboost"><b>Тест форсажа ×2</b><small>+10 мин к добыче</small></button>
      <button class="opt" style="margin-top:0" data-x="tevent"><b>Тест события</b><small>Вызвать случайное</small></button>
    </div>`;
  $('#ov').classList.add('on');
  startFpsMonitor();
}

/* ---------- История обновлений (показывается 1 раз на каждый патч) ---------- */
const PATCH_NOTES = [
  {
    id: 'patch_13_6_stars_ref_fix',
    ver: 'v0.9.6',
    title: 'Стартовый пак (10 ⭐), расширенный магазин железа и фикс рефералов',
    body: 'Добавлен стартовый пак новичка (10 ⭐ = 5 000 ресурсов в 3 траншах), новые крупные паки железа (35 / 70 / 100 / 120 ⭐), исправлен показ истории обновлений при апдейте кода и синхронизация реферальной системы.'
  },
  {
    id: 'patch_13_4_bot_econ_rot',
    ver: 'v0.9.4',
    title: 'Реф-ссылка на @mybizassistant_tetrisbot, баланс экономики и автообновление вылазок',
    body: 'Реферальная ссылка теперь ведёт напрямую в @mybizassistant_tetrisbot. Замедлен рост ресурсов для честной экономики, а задания вылазок автоматически обновляются каждые 5–10 часов с новым шансом возврата и наградами.'
  },
  {
    id: 'patch_13_2_afk2h',
    ver: 'v0.9.2',
    title: 'АФК-фарм ограничен 2 часами и ручным обновлением',
    body: 'Автосбор при выходе работает ровно до 2 часов (120 мин). Зайдите и нажмите «Обновить АФК», чтобы забрать накопленное и перезапустить отсчёт.'
  },
  {
    id: 'patch_13_1_ref_tab',
    ver: 'v0.9.1',
    title: 'Отдельный сектор рефералов и карта уровней',
    body: 'Реферальная система вынесена в отдельный раздел «Реф» с генерацией ссылки, бонусами и вехами искр.'
  }
];

/* ---------- Данные игры и карты уровней ---------- */
const FLOORS = [
  {id:'pow', n:'Реактор',      r:'power', ic:'⚡', base:0.55, c:'#e8c14a', c0:55},
  {id:'wat', n:'Конденсатор',  r:'water', ic:'💧', base:0.42, c:'#58b8e6', c0:40},
  {id:'food',n:'Гидропоника',  r:'food',  ic:'🌾', base:0.35, c:'#7ee2a8', c0:40},
  {id:'ws',  n:'Мастерская',   r:'scrap', ic:'🔩', base:0.28, c:'#d2603f', c0:30}
];
const SECTORS = [
  {id:'s1', lvl:1, ic:'🏚', name:'Сектор 01 · Кратер',  bonus:1.0,  scrap:60,  txt:'Базовый периметр Убежища 13. Стабильный фон.'},
  {id:'s2', lvl:2, ic:'🏭', name:'Сектор 02 · Цеха',    bonus:1.15, scrap:120, txt:'Заброшенные плавильни. +15% к добыче этажей.'},
  {id:'s3', lvl:3, ic:'📡', name:'Сектор 03 · Ретранс', bonus:1.30, scrap:220, txt:'Старые антенны связи. +30% к добыче этажей.'},
  {id:'s4', lvl:4, ic:'☢', name:'Сектор 04 · Ядро',    bonus:1.50, scrap:360, txt:'Глубокий контур урана. +50% к добыче этажей.'}
];
const RES = {power:['⚡','Энергия'],water:['💧','Вода'],food:['🌾','Еда'],scrap:['🔩','Металл']};
const ROUTE_POOL = [
  {n:'Руины склада',     d:45,  cost:15, lo:35,  hi:65,  spark:.06, risk:.18, txt:'Рядом, но запас скудный'},
  {n:'Станция метро',    d:150, cost:35, lo:120, hi:195, spark:.14, risk:.28, txt:'Темно, шумно, есть лут'},
  {n:'Радиовышка',       d:300, cost:65, lo:280, hi:410, spark:.25, risk:.38, txt:'Далеко. Сильный сигнал'},
  {n:'Заброшенный цех',  d:210, cost:45, lo:175, hi:260, spark:.18, risk:.33, txt:'Станки и обломки металла'},
  {n:'Бункер связи',     d:420, cost:80, lo:360, hi:520, spark:.32, risk:.45, txt:'Высокий риск, ценные детали'},
  {n:'Топливный склад',  d:180, cost:40, lo:150, hi:230, spark:.15, risk:.30, txt:'Опасная зона, возможны искры'},
  {n:'Старая котельная', d:120, cost:28, lo:95,  hi:155, spark:.11, risk:.24, txt:'Пар и ржавые трубы'},
  {n:'Мост через реку',  d:360, cost:70, lo:310, hi:460, spark:.28, risk:.42, txt:'Засады, но богатый трофей'}
];
let ROUTES = ROUTE_POOL.slice(0, 3);
const EXP_ROTATE_MIN_MS = 5 * 3600 * 1000;
const EXP_ROTATE_MAX_MS = 10 * 3600 * 1000;
function buildDynamicRoutes(seed){
  const list = ROUTE_POOL.slice();
  // Deterministic-ish shuffle based on rotation seed
  let s = (Number(seed) || Date.now()) % 2147483647;
  const rnd = () => { s = (s * 16807) % 2147483647; return (s - 1) / 2147483646; };
  for (let i = list.length - 1; i > 0; i--) {
    const j = Math.floor(rnd() * (i + 1));
    const tmp = list[i]; list[i] = list[j]; list[j] = tmp;
  }
  return list.slice(0, 4).map(r => {
    const riskDelta = (rnd() - 0.5) * 0.16; // +/-8% dynamic risk shift
    const lootMult = 0.85 + rnd() * 0.35;   // 0.85x - 1.20x dynamic loot
    const sparkMult = 0.8 + rnd() * 0.5;
    return {
      n: r.n,
      d: r.d,
      cost: Math.max(10, Math.round(r.cost * (0.9 + rnd() * 0.25))),
      lo: Math.round(r.lo * lootMult),
      hi: Math.round(r.hi * lootMult),
      spark: Math.min(0.6, Math.max(0.03, +(r.spark * sparkMult).toFixed(2))),
      risk: Math.min(0.68, Math.max(0.10, +(r.risk + riskDelta).toFixed(2))),
      txt: r.txt
    };
  });
}
function ensureRoutesRotation(){
  const now = Date.now();
  if (!G.expRotAt || now >= G.expRotAt || !Array.isArray(G.expRoutes) || !G.expRoutes.length) {
    G.expRotAt = now + Math.round(EXP_ROTATE_MIN_MS + Math.random() * (EXP_ROTATE_MAX_MS - EXP_ROTATE_MIN_MS));
    G.expRoutes = buildDynamicRoutes(now);
    ROUTES = G.expRoutes;
    save();
    return true;
  }
  ROUTES = G.expRoutes;
  return false;
}
const TASKS = [
  {k:'collect', n:'Собрать ресурсы 5 раз', need:5, rew:3},
  {k:'exp',     n:'Отправить вылазку',     need:1, rew:2},
  {k:'upg',     n:'Улучшить любой этаж',   need:1, rew:2}
];
const STAR_PACKS = [
  {
    id:'pack_starter_10',
    title:'Стартовый пак новичка (10 ⭐)',
    desc:'Только на 1 уровне: 5 000 ед. ресурсов в 3 траншах (1 500 + 1 500 + 2 000 🔩) + 15 ✦ и буст ×2 на 15 мин.',
    stars:10,
    starterOnly:true,
    apply:() => {
      G.starterPackClaimed = true;
      G.starterTranches = [1500, 1500, 2000];
      G.starterTranchesClaimed = 0;
      G.sparks += 15;
      G.boostEnd = Math.max(Date.now(), G.boostEnd) + 15 * 60000;
    }
  },
  {
    id:'pack_sparks_25',
    title:'Капсула искр (+25 ✦)',
    desc:'Пополняет запас редких искр ✦ на 25 единиц для ускорения вылазок и форсажа.',
    stars:25,
    apply:() => { G.sparks += 25; }
  },
  {
    id:'pack_iron_35',
    title:'Эшелон железа (+2 500 🔩)',
    desc:'Крупная партия железа (+2 500 🔩) и +250 ⚡/💧/🌾 для реального рывка по этажам.',
    stars:35,
    apply:() => {
      G.res.scrap += 2500;
      G.res.power += 250;
      G.res.water += 250;
      G.res.food += 250;
    }
  },
  {
    id:'pack_convoy_50',
    title:'Ревизия снабжения',
    desc:'Привозит на склад убежища +400 ⚡, +400 💧, +400 🌾, +1 800 🔩 и +30 ✦.',
    stars:50,
    apply:() => {
      G.res.power += 400;
      G.res.water += 400;
      G.res.food += 400;
      G.res.scrap += 1800;
      G.sparks += 30;
    }
  },
  {
    id:'pack_iron_70',
    title:'Металлургический склад (+6 500 🔩)',
    desc:'Выдаёт +6 500 🔩, +700 ⚡/💧/🌾 и включает буст ×2 на 20 минут.',
    stars:70,
    apply:() => {
      G.res.scrap += 6500;
      G.res.power += 700;
      G.res.water += 700;
      G.res.food += 700;
      G.boostEnd = Math.max(Date.now(), G.boostEnd) + 20 * 60000;
    }
  },
  {
    id:'pack_overdrive_75',
    title:'Разгон реактора ×2 (30 мин) + 20 ✦',
    desc:'Включает ускорение ×2 на 30 минут и добавляет +20 ✦.',
    stars:75,
    apply:() => {
      G.boostEnd = Math.max(Date.now(), G.boostEnd) + 30 * 60000;
      G.sparks += 20;
    }
  },
  {
    id:'pack_ref_boost_100',
    title:'Набор вербовщика (100 ⭐)',
    desc:'+50 ✦, +3 000 🔩 и буст ×2 на 30 минут для быстрого старта и команды.',
    stars:100,
    apply:() => {
      G.sparks += 50;
      G.res.scrap += 3000;
      G.boostEnd = Math.max(Date.now(), G.boostEnd) + 30 * 60000;
    }
  },
  {
    id:'pack_bunker_120',
    title:'Контракт Убежища (120 ⭐)',
    desc:'+12 000 🔩, +1 500 ⚡/💧/🌾, +60 ✦ и буст ×2 на 45 минут.',
    stars:120,
    apply:() => {
      G.res.scrap += 12000;
      G.res.power += 1500;
      G.res.water += 1500;
      G.res.food += 1500;
      G.sparks += 60;
      G.boostEnd = Math.max(Date.now(), G.boostEnd) + 45 * 60000;
    }
  }
];
const CAP_SEC = 600, AFK_MAX_SEC = 2 * 3600, AFK_EFFICIENCY = 0.22, AFK_MIN_SEC = 60;
const today = () => new Date().toISOString().slice(0,10);
const NY_TREE_MAX = 5;
const NY_QUESTS = [
  {k:'collect', n:'Собрать ресурсы 8 раз', need:8, rewSpark:2, rewScrap:60},
  {k:'exp',     n:'Сходить в 2 вылазки',    need:2, rewSpark:3, rewFood:70},
  {k:'upg',     n:'Улучшить этажей 2 раза', need:2, rewSpark:3, rewPower:70}
];
const nyTreeCost = lvl => 75 * lvl;
const nyBonus = () => 1 + (Math.min(NY_TREE_MAX, Math.max(0, Number(G.nyTree)||0)) * 0.06);

const fresh = () => ({
  res:{power:20,water:60,food:60,scrap:50}, sparks:3,
  fl:FLOORS.map(()=>({l:1,acc:0})), t:Date.now(),
  afkSince:Date.now(), afkPendingSec:0,
  exp:null, expRotAt:0, expRoutes:null, boostEnd:0, log:[],
  lvl:1, xp:0, sector:'s1', unlocked:{s1:true},
  refs:[], refDone:{}, seenPatches:[], starterPackClaimed:false, starterTranches:[], starterTranchesClaimed:0,
  nyTree:0, nyGiftDay:'', nyBoxesOpened:0, nyClaimed:{}, nyExp:null, nyLog:[],
  evt:null, nextEvt:Date.now()+40000, by:null,
  day:today(), prog:{collect:0,exp:0,upg:0}, claimed:{}, signal:false
});
let G = fresh();
const KEY = 'zola13_save_v4';
const $ = s => document.querySelector(s);

/* ---------- Сохранение ---------- */
function save(){
  G.t = Date.now();
  const s = JSON.stringify(G);
  try { localStorage.setItem(KEY, s); } catch(e){}
  try { tg && tg.CloudStorage && tg.CloudStorage.setItem(KEY, s); } catch(e){}
}
const LEGACY_KEYS = [
  KEY,
  'zola13_save_v3',
  'zola13_save_v2',
  'zola13_save_v1',
  'zola13_save',
  'zola_bunker13_save',
  'aetherfall_save_v4',
  'aetherfall_save_v3',
  'aetherfall_save_v2',
  'aetherfall_save_v1',
  'aetherfall_save'
];

function scoreSaveObj(d){
  if (!d || typeof d !== 'object') return -1;
  const lvlScore = (Number(d.lvl) || 1) * 100000;
  const sparksScore = (Number(d.sparks) || 0) * 1000;
  const resObj = d.res || {};
  const resScore = (Number(resObj.power)||0) + (Number(resObj.water)||0) + (Number(resObj.food)||0) + (Number(resObj.scrap)||0);
  const flScore = Array.isArray(d.fl) ? d.fl.reduce((acc, f) => acc + ((Number(f && f.l)||1) * 500), 0) : 0;
  const unlScore = d.unlocked && typeof d.unlocked === 'object' ? Object.keys(d.unlocked).length * 400 : 0;
  const tScore = Math.min(999999, Math.floor((Number(d.t) || 0) / 10000));
  return lvlScore + sparksScore + resScore + flScore + unlScore + tScore;
}

function normalizeSaveObj(d){
  const base = fresh();
  const mergedRes = Object.assign({}, base.res, d.res || {});
  const mergedFl = FLOORS.map((flDef, i) => {
    const srcFl = (Array.isArray(d.fl) && d.fl[i]) || {};
    const lvl = Math.max(1, Number(srcFl.l) || 1);
    const acc = Math.max(0, Number(srcFl.acc) || 0);
    return { l: lvl, acc: acc };
  });
  return Object.assign(base, d, {
    lvl: Math.max(1, Number(d.lvl) || 1),
    xp: Math.max(0, Number(d.xp) || 0),
    sparks: Math.max(0, Number(d.sparks) || 0),
    res: mergedRes,
    fl: mergedFl,
    unlocked: Object.assign({ s1: true }, d.unlocked || {}),
    prog: Object.assign({ collect: 0, exp: 0, upg: 0 }, d.prog || {}),
    claimed: Object.assign({}, d.claimed || {}),
    refDone: Object.assign({}, d.refDone || {}),
    seenPatches: Array.isArray(d.seenPatches) ? d.seenPatches : [],
    refs: Array.isArray(d.refs) ? d.refs : [],
    nyTree: Math.max(0, Math.min(NY_TREE_MAX, Number(d.nyTree) || 0)),
    nyGiftDay: typeof d.nyGiftDay === 'string' ? d.nyGiftDay : '',
    nyBoxesOpened: Math.max(0, Number(d.nyBoxesOpened) || 0),
    nyClaimed: Object.assign({}, d.nyClaimed || {}),
    nyExp: d.nyExp && typeof d.nyExp === 'object' ? d.nyExp : null,
    nyLog: Array.isArray(d.nyLog) ? d.nyLog.slice(0, 5) : [],
    log: Array.isArray(d.log) ? d.log.slice(0, 5) : []
  });
}

function scanLocalSaves(){
  const candidates = [];
  const seenRaws = new Set();
  const pushRaw = raw => {
    if (!raw || typeof raw !== 'string' || seenRaws.has(raw)) return;
    seenRaws.add(raw);
    try {
      const parsed = JSON.parse(raw);
      if (parsed && typeof parsed === 'object') {
        candidates.push({ obj: parsed, score: scoreSaveObj(parsed) });
      }
    } catch(e){}
  };
  try {
    LEGACY_KEYS.forEach(k => pushRaw(localStorage.getItem(k)));
    for (let i = 0; i < localStorage.length; i++) {
      const k = localStorage.key(i);
      if (k && (k.indexOf('zola') !== -1 || k.indexOf('bunker') !== -1 || k.indexOf('aetherfall') !== -1 || k.indexOf('save') !== -1)) {
        pushRaw(localStorage.getItem(k));
      }
    }
  } catch(e){}
  return candidates;
}

function load(cb){
  const localCandidates = scanLocalSaves();
  const pickBestAndFinish = extraCandidates => {
    const all = localCandidates.concat(extraCandidates || []).filter(c => c && c.obj);
    if (all.length) {
      all.sort((a, b) => b.score - a.score);
      G = normalizeSaveObj(all[0].obj);
      if (!G.afkSince) G.afkSince = G.t || Date.now();
      save();
    }
    cb();
  };

  if (tg && tg.CloudStorage && tg.CloudStorage.getItem) {
    let done = false;
    const cloudCandidates = [];
    let pending = LEGACY_KEYS.length;
    const checkDone = () => {
      if (done) return;
      if (pending <= 0) {
        done = true;
        pickBestAndFinish(cloudCandidates);
      }
    };
    LEGACY_KEYS.forEach(k => {
      try {
        tg.CloudStorage.getItem(k, (err, v) => {
          if (!err && v && typeof v === 'string') {
            try {
              const parsed = JSON.parse(v);
              if (parsed && typeof parsed === 'object') {
                cloudCandidates.push({ obj: parsed, score: scoreSaveObj(parsed) });
              }
            } catch(e){}
          }
          pending--;
          checkDone();
        });
      } catch(e){
        pending--;
        checkDone();
      }
    });
    setTimeout(() => {
      if (!done) {
        done = true;
        pickBestAndFinish(cloudCandidates);
      }
    }, 1200);
  } else {
    pickBestAndFinish([]);
  }
}

/* ---------- Переход в раздел покупки за звёзды при нехватке ---------- */
let tab = 'home';
function goStarsShop(reason){
  tab = 'store';
  document.querySelectorAll('#dock button').forEach(b=>b.classList.toggle('on', b.dataset.t==='store'));
  render();
  const v = $('#view');
  const sec = v.querySelector('#starsSection');
  if (sec) sec.scrollIntoView({ behavior: 'smooth', block: 'start' });
  haptic('bad');
  toast(reason || 'Не хватает ресурсов — выберите набор за звёзды ⭐');
}

/* ---------- Расчёты и АФК-фарм (строго 2 часа макс + ручное обновление) ---------- */
const boost = () => Date.now() < G.boostEnd ? 2 : 1;
const refB = () => 1 + Math.min(.5, .05 * G.refs.length);
const curSector = () => SECTORS.find(s => s.id === G.sector) || SECTORS[0];
const rate = i => FLOORS[i].base * G.fl[i].l * boost() * refB() * curSector().bonus * nyBonus();
const capOf = i => FLOORS[i].base * G.fl[i].l * CAP_SEC;
const upCost = i => Math.round(FLOORS[i].c0 * Math.pow(1.85, G.fl[i].l - 1));
const fmt = n => {
  const v = Number(n);
  if (!Number.isFinite(v)) return '0';
  const a = Math.abs(v);
  if (a >= 1e12) return (v/1e12).toFixed(a >= 1e13 ? 0 : 1).replace(/\.0$/,'') + 'T';
  if (a >= 1e9)  return (v/1e9).toFixed(a >= 1e10 ? 0 : 1).replace(/\.0$/,'') + 'B';
  if (a >= 1e6)  return (v/1e6).toFixed(a >= 1e7 ? 0 : 1).replace(/\.0$/,'') + 'M';
  if (a >= 1e4)  return (v/1e3).toFixed(a >= 1e5 ? 0 : 1).replace(/\.0$/,'') + 'K';
  return Math.floor(v).toString();
};

function getAfkSec(){
  const pending = Math.max(0, Number(G.afkPendingSec) || 0);
  return Math.min(AFK_MAX_SEC, pending);
}

function computeAfkGains(sec){
  const safeSec = Math.max(0, Math.min(AFK_MAX_SEC, Math.floor(sec)));
  const gains = { power: 0, water: 0, food: 0, scrap: 0 };
  if (safeSec < AFK_MIN_SEC) return gains;
  const effRate = (i) => FLOORS[i].base * G.fl[i].l * refB() * curSector().bonus * nyBonus() * AFK_EFFICIENCY;
  FLOORS.forEach((f, i) => {
    gains[f.r] = Math.floor(effRate(i) * safeSec);
  });
  return gains;
}

function tick(dt){
  FLOORS.forEach((f,i)=>{ G.fl[i].acc = Math.min(capOf(i), G.fl[i].acc + rate(i)*dt); });
}

function claimAfkFarm(){
  const sec = Math.floor(getAfkSec());
  if (sec < AFK_MIN_SEC) {
    toast(`АФК-контейнер ещё не готов (нужно от ${AFK_MIN_SEC} сек в офлайне).`);
    return;
  }
  const gained = computeAfkGains(sec);
  const total = (gained.power||0) + (gained.water||0) + (gained.food||0) + (gained.scrap||0);
  if (total <= 0) {
    toast('Накоплений пока недостаточно для выдачи.');
    return;
  }
  FLOORS.forEach((f) => {
    if (gained[f.r] > 0) G.res[f.r] += gained[f.r];
  });
  G.afkPendingSec = 0;
  G.afkSince = Date.now();
  addXp(2);
  haptic('ok');
  save();
  render();
  toast(`Контейнер разгружен (${hhmmss(sec)} · 22%): +${fmt(gained.power||0)}⚡ +${fmt(gained.water||0)}💧 +${fmt(gained.food||0)}🌾 +${fmt(gained.scrap||0)}🔩`);
}

function dailyReset(){
  if (G.day !== today()) { G.day = today(); G.prog={collect:0,exp:0,upg:0}; G.claimed={}; G.signal=false; }
}
let toastT;
function toast(msg){
  const t=$('#toast'); t.textContent=msg; t.classList.add('on');
  clearTimeout(toastT); toastT=setTimeout(()=>t.classList.remove('on'),2800);
}

/* ---------- Действия ---------- */
function collect(i){
  const f = FLOORS[i], a = Math.floor(G.fl[i].acc);
  if (a < 1) return;
  G.res[f.r] += a; G.fl[i].acc -= a; G.prog.collect++; addXp(1);
  haptic(); save(); render();
}
function upgrade(i){
  const c = upCost(i);
  if (G.res.scrap < c) {
    goStarsShop(`Не хватает металла (${fmt(c)} 🔩) — пополните запасы за звёзды ⭐`);
    return;
  }
  G.res.scrap -= c; G.fl[i].l++; G.prog.upg++; addXp(10); haptic('ok'); save(); render();
}
function selectOrUnlockSector(id){
  const s = SECTORS.find(x => x.id === id);
  if (!s) return;
  if (G.unlocked[s.id]) {
    G.sector = s.id;
    haptic('ok'); toast('Переход в ' + s.name); save(); render(); return;
  }
  if (G.lvl < s.lvl) { toast('Нужен уровень смотрителя ' + s.lvl); haptic('bad'); return; }
  if (G.res.scrap < s.scrap) {
    goStarsShop(`Не хватает ${s.scrap} 🔩 для сектора — пополните за звёзды ⭐`);
    return;
  }
  G.res.scrap -= s.scrap; G.unlocked[s.id] = true; G.sector = s.id; addXp(15);
  haptic('ok'); toast('Открыт ' + s.name + '!'); save(); render();
}
function startExp(i){
  const r = ROUTES[i];
  if (G.exp) return;
  if (G.res.water < r.cost || G.res.food < r.cost) {
    goStarsShop(`Нужно по ${r.cost} 💧 и 🌾 — пополните припасы за звёзды ⭐`);
    return;
  }
  G.res.water -= r.cost; G.res.food -= r.cost; G.prog.exp++;
  G.exp = {i, end: Date.now() + r.d*1000};
  haptic('ok'); save(); render();
}
function finishExp(){
  if (!G.exp) return;
  const r = ROUTES[G.exp.i]; G.exp = null;
  let line;
  if (Math.random() < r.risk) {
    const back = Math.round(r.cost*.5); G.res.water += back; G.res.food += back;
    line = 'Группа вернулась ни с чем: «'+r.n+'» оказалась ловушкой. Припасы частично спасены.';
    haptic('bad');
  } else {
    const s = Math.round(r.lo + Math.random()*(r.hi-r.lo)); G.res.scrap += s;
    line = 'Из «'+r.n+'» принесли '+s+' металла';
    if (Math.random() < r.spark) { G.sparks++; line += ' и 1 искру'; }
    haptic('ok');
  }
  addXp(15); G.log.unshift(line); G.log = G.log.slice(0,5);
  toast(line); save(); render();
}
function speedUp(){
  if (!G.exp) return;
  if (G.sparks<1) { goStarsShop('Нет искр ✦ — возьмите набор за звёзды ⭐'); return; }
  G.sparks--; finishExp();
}
function claim(k){
  const t = TASKS.find(x=>x.k===k);
  if (G.claimed[k] || G.prog[k] < t.need) return;
  G.claimed[k] = true; G.sparks += t.rew; addXp(5); haptic('ok'); toast('+'+t.rew+' искр'); save(); render();
}
function daily(){ if (G.signal) return; G.signal = true; const m = 40; G.res.water += m; G.res.food += m; G.res.scrap += m; G.sparks++; haptic('ok'); toast('Сигнал принят: +'+m+' всего и +1 искра'); save(); render(); }
function buyBoost(){
  if (G.sparks<5) { goStarsShop('Не хватает 5 искр ✦ — пополните баланс за звёзды ⭐'); return; }
  G.sparks-=5; G.boostEnd = Math.max(Date.now(),G.boostEnd)+10*60000; haptic('ok'); save(); render();
}
function convert(){
  if (G.res.power<50) { goStarsShop('Не хватает 50 ⚡ — пополните ресурсы за звёзды ⭐'); return; }
  G.res.power-=50; G.res.scrap+=80; haptic('ok'); save(); render();
}

/* ---------- Оплата звёздами (STARS_API_URL + стандартные цены 25/50/75 ⭐) ---------- */
function grantStarPack(pack){
  pack.apply();
  save();
  render();
  haptic('ok');
  toast(`Оплачено ${pack.stars} ⭐ — ${pack.title}`);
}
async function pollOrderPaid(orderId){
  for (let i=0; i<10; i++) {
    await new Promise(r => setTimeout(r, 900));
    try {
      const res = await fetch(`${STARS_API_URL}/api/stars/order/${encodeURIComponent(orderId)}`);
      const data = await res.json();
      if (data && data.status === 'paid') return true;
    } catch(e){}
  }
  return false;
}
function openStarModal(pack){
  $('#sheet').innerHTML = `
    <div class="scene" style="--sc:#6b4e1e">⭐</div>
    <h2 style="font:500 17px var(--h)">${pack.title}</h2>
    <p style="color:var(--dim);font-size:13px;margin-top:6px;line-height:1.4">${pack.desc}</p>
    <div class="card" style="margin-top:12px">
      <div class="row" style="margin-top:0"><span class="tag a">Цена: ${pack.stars} ⭐</span><span class="tag m">Telegram Stars</span></div>
    </div>
    <div class="btns" style="margin-top:14px">
      <button class="btn get" data-x="starpay" data-id="${pack.id}">Оплатить ${pack.stars} ⭐</button>
      <button class="btn upg" data-x="ovclose">Отмена</button>
    </div>`;
  $('#ov').classList.add('on');
}
async function buyWithStars(packId){
  const pack = STAR_PACKS.find(p => p.id === packId);
  if (!pack) return;
  haptic();
  $('#ov').classList.remove('on');

  if (!STARS_API_URL) {
    haptic('bad');
    toast('Не задан адрес STARS_API_URL');
    return;
  }

  try {
    const resp = await fetch(`${STARS_API_URL}/api/stars/create-invoice`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        packId: pack.id,
        title: pack.title,
        stars: pack.stars,
        userId: uid,
        initData: (tg && tg.initData) || ''
      })
    });
    const data = await resp.json().catch(() => ({}));
    if (!resp.ok || !data || !data.ok || !data.invoiceLink) {
      haptic('bad');
      toast('Ошибка создания счёта: ' + ((data && data.error) || ('HTTP ' + resp.status)));
      return;
    }

    if (tg && typeof tg.openInvoice === 'function') {
      tg.openInvoice(data.invoiceLink, async (status) => {
        if (status === 'paid') {
          const ok = data.orderId ? await pollOrderPaid(data.orderId) : true;
          if (ok) grantStarPack(pack);
          else toast('Оплата проверяется сервером...');
        } else {
          toast('Оплата отменена');
        }
      });
    } else {
      window.open(data.invoiceLink, '_blank');
    }
  } catch (e) {
    haptic('bad');
    toast('Ошибка связи с сервером оплаты');
  }
}

/* ---------- История обновлений (показывается 1 раз на каждый патч) ---------- */
const PATCH_SEEN_KEY = 'zola_bunker13_seen_patches_' + uid;
function getSeenPatchesAll(){
  const s = new Set(Array.isArray(G.seenPatches) ? G.seenPatches : []);
  try {
    const raw = localStorage.getItem(PATCH_SEEN_KEY);
    if (raw) JSON.parse(raw).forEach(x => s.add(x));
  } catch(e){}
  return s;
}
function getUnseenPatches(){
  const seen = getSeenPatchesAll();
  return PATCH_NOTES.filter(p => !seen.has(p.id));
}
function markPatchSeen(id){
  const seen = getSeenPatchesAll();
  seen.add(id);
  G.seenPatches = Array.from(seen);
  try { localStorage.setItem(PATCH_SEEN_KEY, JSON.stringify(G.seenPatches)); } catch(e){}
  save();
}
function openNextUnseenPatch(){
  const unseen = getUnseenPatches();
  if (!unseen.length) return false;
  const p = unseen[0];
  markPatchSeen(p.id);
  $('#sheet').innerHTML = `
    <div class="scene" style="--sc:#2e5a4d">📜</div>
    <div class="row" style="margin-top:0"><span class="tag a">${p.ver}</span><span class="tag m">Показывается 1 раз</span></div>
    <h2 style="font:500 17px var(--h);margin-top:8px">${p.title}</h2>
    <p style="color:var(--dim);font-size:13px;margin-top:6px;line-height:1.45">${p.body}</p>
    <button class="btn get" style="width:100%;margin-top:14px" data-x="patchnext">Принято</button>`;
  $('#ov').classList.add('on');
  return true;
}

/* ---------- Отрисовка ---------- */
const mmss = s => { s=Math.max(0,Math.floor(s)); return Math.floor(s/60)+':'+String(s%60).padStart(2,'0'); };
const hhmmss = s => {
  s = Math.max(0, Math.min(AFK_MAX_SEC, Math.floor(s)));
  const h = Math.floor(s/3600), m = Math.floor((s%3600)/60), sec = s%60;
  return h + ':' + String(m).padStart(2,'0') + ':' + String(sec).padStart(2,'0');
};

function renderStrip(){
  $('#strip').innerHTML = Object.keys(RES).map(k=>{
    const i = FLOORS.findIndex(f=>f.r===k);
    return `<div class="res"><span>${RES[k][0]} ${RES[k][1]}</span><b>${fmt(G.res[k])}</b><small>+${rate(i).toFixed(1)}/с</small></div>`;
  }).join('');
}

function afkCardHtml(){
  const sec = Math.floor(getAfkSec());
  const pct = Math.min(100, (sec / AFK_MAX_SEC) * 100);
  const est = computeAfkGains(sec);
  const capped = sec >= AFK_MAX_SEC;
  const ready = sec >= AFK_MIN_SEC && ((est.power + est.water + est.food + est.scrap) > 0);
  const statusTxt = capped ? 'Контейнер полон (2ч)' : (ready ? 'Готово к выдаче' : 'Копит в офлайне');
  return `<div class="card afk-card">
    <div class="row" style="margin-top:0"><h2>АФК-контейнер</h2><span class="tag ${capped?'a':'m'}">${hhmmss(sec)} / 2:00:00</span></div>
    <p>${statusTxt} · КПД 22% (без учёта форсажа ×2, лимит 2ч). Забирается только вручную.</p>
    <div class="prog"><i style="width:${pct}%"></i></div>
    <div class="row">
      <span class="tag">+${fmt(est.power)}⚡ · +${fmt(est.water)}💧 · +${fmt(est.food)}🌾 · +${fmt(est.scrap)}🔩</span>
      <button class="btn get" data-a="afkclaim" ${ready?'':'disabled'}>Забрать груз</button>
    </div>
  </div>`;
}

function viewHome(){
  const sec = curSector();
  const floors = FLOORS.map((f,i)=>{
    const a = Math.floor(G.fl[i].acc), full = G.fl[i].acc >= capOf(i)-0.01, c = upCost(i);
    return `<div class="floor ${full?'full':''}" style="--c:${f.c}">
      <div class="room" style="animation-delay:${ph(1.6)}">${f.ic}</div>
      <div class="fi"><h3>${f.n} · ур. ${G.fl[i].l}</h3><p>${rate(i).toFixed(1)} в секунду</p><div class="track"><span class="walker" style="animation-delay:${ph(12,i*1.7)}">🧑‍🔧</span></div><div class="bar"><i style="width:${Math.min(100,G.fl[i].acc/capOf(i)*100)}%"></i></div></div>
      <div class="fa"><button class="btn get" data-a="get" data-i="${i}" ${a<1?'disabled':''}>Забрать ${fmt(a)}</button>
      <button class="btn upg" data-a="upg" data-i="${i}">🔩 ${fmt(c)}</button></div></div>`;
  }).join('');
  return `${evtCard()}<div class="sky">${embers()}<div><h1>Убежище 13</h1><p>${sec.name} · ×${sec.bonus.toFixed(2)}</p></div><span class="hatch">${boost()>1?'⚡ ускорение ×2':'люк закрыт'}</span></div><div class="shaft">${floors}</div>
  ${afkCardHtml()}
  <div class="card"><h2>Переработка</h2><p>Излишки энергии можно пустить на переплавку: 50 энергии → 80 металла.</p><div class="row"><span class="tag a">⚡ 50 → 🔩 80</span><button class="btn upg" data-a="conv">Переплавить</button></div></div>`;
}

function viewMap(){
  const cards = SECTORS.map(s => {
    const active = G.sector === s.id;
    const unl = !!G.unlocked[s.id];
    const reqOk = G.lvl >= s.lvl;
    let btnHtml = '';
    if (active) btnHtml = `<button class="btn upg" disabled>Активен</button>`;
    else if (unl) btnHtml = `<button class="btn get" data-a="sec" data-id="${s.id}">Выбрать</button>`;
    else btnHtml = `<button class="btn upg" data-a="sec" data-id="${s.id}">🔩 ${s.scrap}</button>`;
    return `<div class="sector ${active?'active':''} ${!unl && !reqOk ? 'locked':''}">
      <div class="sector-top"><span class="sector-ic">${s.ic}</span><span class="tag ${unl?'m':'a'}">Ур. ${s.lvl}</span></div>
      <h3>${s.name}</h3>
      <p>${s.txt}</p>
      <div class="row" style="margin-top:auto"><span class="tag">×${s.bonus.toFixed(2)}</span>${btnHtml}</div>
    </div>`;
  }).join('');
  return `<div class="head"><h1>Карта секторов</h1><p>Открывайте уровни пустоши, чтобы усиливать добычу бункера.</p></div><div class="map-grid">${cards}</div>`;
}

function viewExp(){
  let cur = '';
  if (G.exp) {
    const r = ROUTES[G.exp.i], left = (G.exp.end-Date.now())/1000, p = 100-left/r.d*100;
    cur = `<div class="card"><h2>В пути: ${r.n}</h2><p>Группа вернётся через ${mmss(left)}</p><div class="prog"><i style="width:${p}%"></i></div>
    <div class="row"><span class="tag">риск ${Math.round(r.risk*100)}%</span><button class="btn upg" data-a="speed">Ускорить за 1 ✦</button></div></div>`;
  }
  const routes = ROUTES.map((r,i)=>`<div class="card"><h2>${r.n}</h2><p>${r.txt}</p>
    <div class="row"><div style="display:flex;gap:6px;flex-wrap:wrap"><span class="tag">⏱ ${mmss(r.d)}</span><span class="tag m">💧🌾 ${r.cost}</span><span class="tag a">🔩 ${r.lo}–${r.hi}</span><span class="tag r">☠ ${Math.round(r.risk*100)}%</span></div></div>
    <div class="row"><span class="tag">шанс ✦ ${Math.round(r.spark*100)}%</span><button class="btn get" data-a="go" data-i="${i}" ${G.exp?'disabled':''}>Отправить</button></div></div>`).join('');
  const log = G.log.length ? `<div class="log">${G.log.map(l=>'<div>• '+l+'</div>').join('')}</div>` : '';
  const rotLeft = Math.max(0, Math.floor(((G.expRotAt || Date.now()) - Date.now()) / 1000));
  const rotH = Math.floor(rotLeft / 3600), rotM = Math.floor((rotLeft % 3600) / 60);
  return `<div class="head"><h1>Вылазки</h1><p>Одна группа за раз. Автообновление заданий через <b>${rotH}ч ${String(rotM).padStart(2,'0')}м</b>.</p></div>${cur}${routes}${log}`;
}

/* ---------- Раздел Рефералов ("Реф") с динамической генерацией ссылки ---------- */
const MS = [[1,2],[3,5],[5,8],[10,15]];
const ini = n => (n||'?')[0].toUpperCase();
const who = (n,sub,l) => `<div class="who"><div class="av">${ini(n)}</div><div><b style="font-size:14px;font-weight:500">${n}</b><small>${sub}</small></div><span class="tag a" style="margin-left:auto">LVL ${l}</span></div>`;

function viewRef(){
  const n = G.refs.length;
  const bonusPct = Math.round((refB()-1)*100);
  const milestones = MS.map((m,i)=>{
    const d = !!G.refDone[i];
    const ok = n >= m[0];
    return `<div class="card">
      <h2>Пригласить ${m[0]} союзников</h2>
      <div class="prog"><i style="width:${Math.min(100,n/m[0]*100)}%"></i></div>
      <div class="row">
        <span class="tag a">+${m[1]} ✦</span>
        <button class="btn ${ok&&!d?'get':'upg'}" data-a="mclaim" data-i="${i}" ${ok&&!d?'':'disabled'}>${d?'Получено':'Забрать'}</button>
      </div>
    </div>`;
  }).join('');
  return `<div class="head"><h1>Рефералы</h1><p>Каждый приглашённый даёт +5% к добыче этажей (до +50%).</p></div>
  <div class="card">
    <h2>Сгенерированная ссылка</h2>
    <p>Код: <b style="color:var(--amber)">${refCode}</b></p>
    <div class="link" style="margin-top:10px">${refLink()}</div>
    <div class="btns">
      <button class="btn get" data-a="invite">Пригласить</button>
      <button class="btn upg" data-a="copy">Копировать</button>
    </div>
  </div>
  <div class="row"><span class="tag m">Союзников: ${n}</span><span class="tag a">Бонус: +${bonusPct}%</span></div>
  ${milestones}
  <div class="sec">Приглашённые в бункер</div>
  ${n ? G.refs.map(r=>{ const rName = (r && (r.name || r.username || (r.userId ? 'Игрок #' + String(r.userId).slice(-4) : 'Союзник'))) || 'Союзник'; const rLvl = Math.max(1, Number((r && (r.lvl ?? r.level)) || 1)); const rSub = (r && r.wave) ? ('волна ' + r.wave) : 'в убежище'; return who(rName, rSub, rLvl); }).join('') : '<div class="card"><p style="margin-top:0">Пока никого нет. Поделитесь сгенерированной ссылкой с союзниками.</p></div>'}`;
}

function viewStore(){
  const left = Math.max(0,(G.boostEnd-Date.now())/1000);
  const tasks = TASKS.map(t=>{
    const p = Math.min(t.need,G.prog[t.k]), done = G.claimed[t.k], ready = !done && p>=t.need;
    return `<div class="card task ${done?'done':''}"><h2>${t.n}</h2><p>${p} из ${t.need}</p><div class="prog"><i style="width:${p/t.need*100}%"></i></div>
    <div class="row"><span class="tag a">+${t.rew} ✦</span><button class="btn ${ready?'get':'upg'}" data-a="claim" data-k="${t.k}" ${ready?'':'disabled'}>${done?'Получено':'Забрать'}</button></div></div>`;
  }).join('');
  const showStarter = (Number(G.lvl)||1) === 1 && !G.starterPackClaimed;
  const visiblePacks = STAR_PACKS.filter(p => !p.starterOnly || showStarter);
  const trArr = Array.isArray(G.starterTranches) ? G.starterTranches : [];
  const trIdx = Number(G.starterTranchesClaimed) || 0;
  const trancheCard = (trArr.length > 0 && trIdx < trArr.length)
    ? `<div class="card star-card"><h2>📦 Транш стартового пака (${trIdx+1}/${trArr.length})</h2><p>Заберите следующую часть стартового набора, чтобы не перегружать экономику.</p><div class="row"><span class="tag m">+${trArr[trIdx]} 🔩</span><button class="btn get" data-a="claimtranche">Забрать</button></div></div>`
    : '';
  const packs = trancheCard + visiblePacks.map(p=>`<div class="card star-card"><h2>${p.title}</h2><p>${p.desc}</p>
    <div class="row"><span class="tag a">${p.stars} ⭐</span><button class="btn star-btn" data-a="starmodal" data-id="${p.id}">Купить ${p.stars} ⭐</button></div></div>`).join('');
  return `<div class="head"><h1>Склад и Звёзды</h1><p>Искры ✦: <b style="color:var(--amber)">${fmt(G.sparks)}</b> · Ускорения и наборы за ⭐</p></div>
  <div class="card"><h2>Форсаж ×2</h2><p>Все этажи работают вдвое быстрее 10 минут. Время суммируется.</p>
  <div class="row"><span class="tag">${left>0?'осталось '+mmss(left):'не активен'}</span><button class="btn get" data-a="boost">5 ✦</button></div></div>
  <div class="card"><h2>Ежедневный сигнал</h2><p>Короткая передача с запасами для убежища.</p><div class="row"><span class="tag m">+40 всего · +1 ✦</span><button class="btn get" data-a="sig" ${G.signal?'disabled':''}>${G.signal?'Принят':'Принять'}</button></div></div>
  ${tasks}
  <div id="starsSection" class="sec">Покупка за Telegram Stars</div>
  ${packs}`;
}

function upgradeNyTree(){
  const cur = Number(G.nyTree) || 0;
  if (cur >= NY_TREE_MAX) { toast('Новогодняя ёлка уже максимального уровня!'); return; }
  const cost = nyTreeCost(cur + 1);
  if (G.res.scrap < cost) {
    goStarsShop(`Нужно ${cost} 🔩 для ёлки — пополните запасы за звёзды ⭐`);
    return;
  }
  G.res.scrap -= cost;
  G.nyTree = cur + 1;
  addXp(12);
  haptic('ok');
  save();
  render();
  toast(`Ёлка улучшена до ур. ${G.nyTree}! Бонус добычи: +${Math.round((nyBonus()-1)*100)}%`);
}

function claimDailyNyGift(){
  if (G.nyGiftDay === today()) { toast('Сегодняшний подарок уже получен'); return; }
  G.nyGiftDay = today();
  G.res.power += 55;
  G.res.water += 65;
  G.res.food += 65;
  G.res.scrap += 85;
  G.sparks += 2;
  addXp(8);
  haptic('ok');
  save();
  render();
  toast('Новогодний подарок получен: +55⚡ +65💧 +65🌾 +85🔩 и +2 ✦!');
}

function openNyGiftBox(){
  if (G.sparks < 2) {
    goStarsShop('Нужно 2 искры ✦ на подарочный ящик — возьмите набор за звёзды ⭐');
    return;
  }
  G.sparks -= 2;
  G.nyBoxesOpened = (G.nyBoxesOpened || 0) + 1;
  const roll = Math.random();
  let msg = '';
  if (roll < 0.35) {
    G.res.scrap += 150;
    G.res.power += 70;
    msg = 'В ящике найден праздничный сплав: +150🔩 и +70⚡!';
  } else if (roll < 0.70) {
    G.sparks += 3;
    G.res.food += 90;
    G.res.water += 90;
    msg = 'Счастливый ящик! +3 ✦, +90💧 и +90🌾!';
  } else {
    G.boostEnd = Math.max(Date.now(), G.boostEnd) + 15 * 60000;
    G.res.scrap += 110;
    msg = 'Новогодний разгон: +15 мин форсажа ×2 и +110🔩!';
  }
  G.nyLog = [msg].concat(G.nyLog || []).slice(0, 5);
  addXp(8);
  haptic('ok');
  save();
  render();
  toast(msg);
}

function claimNyQuest(k){
  const q = NY_QUESTS.find(x => x.k === k);
  if (!q || G.nyClaimed[k] || (G.prog[k] || 0) < q.need) return;
  G.nyClaimed[k] = true;
  G.sparks += q.rewSpark || 0;
  if (q.rewScrap) G.res.scrap += q.rewScrap;
  if (q.rewFood) G.res.food += q.rewFood;
  if (q.rewPower) G.res.power += q.rewPower;
  addXp(10);
  haptic('ok');
  save();
  render();
  toast(`Праздничная награда получена: +${q.rewSpark} ✦`);
}

function startNyExp(){
  if (G.nyExp) return;
  const cost = 45;
  if (G.res.water < cost || G.res.food < cost) {
    goStarsShop(`Нужно по ${cost} 💧 и 🌾 для зимнего рейда — пополните за звёзды ⭐`);
    return;
  }
  G.res.water -= cost;
  G.res.food -= cost;
  G.nyExp = { end: Date.now() + 90 * 1000 };
  haptic('ok');
  save();
  render();
  toast('Зимний рейд «За ёлкой и грузом» отправлен!');
}

function finishNyExp(){
  if (!G.nyExp) return;
  G.nyExp = null;
  let line = '';
  if (Math.random() < 0.25) {
    G.res.water += 20; G.res.food += 20;
    line = 'Метель в пустоши: группа вернулась с половиной припасов.';
    haptic('bad');
  } else {
    const scrapGain = 170 + Math.floor(Math.random() * 90);
    G.res.scrap += scrapGain;
    G.sparks += 2;
    line = `Зимний рейд успешен! Привезли +${scrapGain}🔩 и +2 ✦.`;
    haptic('ok');
  }
  G.nyLog = [line].concat(G.nyLog || []).slice(0, 5);
  addXp(14);
  save();
  render();
  toast(line);
}

function viewNy(){
  const treeLvl = Math.min(NY_TREE_MAX, Math.max(0, Number(G.nyTree) || 0));
  const nextCost = treeLvl < NY_TREE_MAX ? nyTreeCost(treeLvl + 1) : 0;
  const giftReady = G.nyGiftDay !== today();
  const questsHtml = NY_QUESTS.map(q => {
    const p = Math.min(q.need, G.prog[q.k] || 0);
    const done = !!G.nyClaimed[q.k];
    const ok = !done && p >= q.need;
    const extraRes = q.rewScrap ? ` + ${q.rewScrap}🔩` : q.rewFood ? ` + ${q.rewFood}🌾` : q.rewPower ? ` + ${q.rewPower}⚡` : '';
    return `<div class="card task ${done?'done':''}">
      <h2>${q.n}</h2>
      <p>${p} из ${q.need}</p>
      <div class="prog"><i style="width:${(p/q.need)*100}%"></i></div>
      <div class="row">
        <span class="tag a">+${q.rewSpark} ✦${extraRes}</span>
        <button class="btn ${ok?'get':'upg'}" data-a="nyquest" data-k="${q.k}" ${ok?'':'disabled'}>${done?'Получено':'Забрать'}</button>
      </div>
    </div>`;
  }).join('');

  let nyRaidHtml = '';
  if (G.nyExp) {
    const left = Math.max(0, (G.nyExp.end - Date.now()) / 1000);
    const pct = Math.min(100, Math.max(0, (1 - left / 90) * 100));
    nyRaidHtml = `<div class="card">
      <h2>Зимний рейд в пути</h2>
      <p>Группа вернётся через ${mmss(left)}</p>
      <div class="prog"><i style="width:${pct}%"></i></div>
      <div class="row"><span class="tag r">риск 25%</span><span class="tag a">награда: 🔩 + 2 ✦</span></div>
    </div>`;
  } else {
    nyRaidHtml = `<div class="card">
      <h2>Зимний рейд: «За ёлкой и грузом»</h2>
      <p>Особая вылазка по заснеженным руинам за металлом и искрами.</p>
      <div class="row">
        <div style="display:flex;gap:6px;flex-wrap:wrap"><span class="tag">⏱ 1:30</span><span class="tag m">💧🌾 45</span><span class="tag a">🔩 170–260 + 2✦</span><span class="tag r">☠ 25%</span></div>
      </div>
      <div class="row"><span class="tag">праздничный маршрут</span><button class="btn get" data-a="nyraid">Отправить</button></div>
    </div>`;
  }

  const logHtml = (G.nyLog && G.nyLog.length)
    ? `<div class="log">${G.nyLog.map(l => '<div>• ' + l + '</div>').join('')}</div>`
    : '';

  return `<div class="head"><h1>Новый год в Убежище 13</h1><p>Праздничный бонус добычи: <b style="color:var(--mint)">+${Math.round((nyBonus()-1)*100)}%</b> · Открыто ящиков: <b>${G.nyBoxesOpened||0}</b></p></div>
  <div class="card">
    <h2>Новогодняя ёлка · ур. ${treeLvl}/${NY_TREE_MAX}</h2>
    <p>Каждое улучшение ёлки даёт +6% к добыче всех этажей бункера.</p>
    <div class="prog"><i style="width:${(treeLvl/NY_TREE_MAX)*100}%"></i></div>
    <div class="row">
      <span class="tag m">бонус ×${nyBonus().toFixed(2)}</span>
      ${treeLvl < NY_TREE_MAX ? `<button class="btn get" data-a="nytree">🔩 ${nextCost}</button>` : `<button class="btn upg" disabled>Макс. уровень</button>`}
    </div>
  </div>
  <div class="card">
    <h2>Ежедневный подарок под ёлкой</h2>
    <p>Раз в сутки выдаёт базовые ресурсы и искры для бункера.</p>
    <div class="row">
      <span class="tag a">+55⚡ +65💧 +65🌾 +85🔩 +2✦</span>
      <button class="btn get" data-a="nygift" ${giftReady?'':'disabled'}>${giftReady?'Забрать':'Получено'}</button>
    </div>
  </div>
  <div class="card">
    <h2>Подарочный ящик с сюрпризом</h2>
    <p>Открывает случайный праздничный трофей: ресурсы, искры или форсаж ×2.</p>
    <div class="row">
      <span class="tag a">Цена: 2 ✦</span>
      <button class="btn get" data-a="nybox">Открыть ящик</button>
    </div>
  </div>
  ${nyRaidHtml}
  ${questsHtml}
  ${logHtml}`;
}

function render(){
  renderHdr(); renderStrip();
  const v = $('#view'), top = v.scrollTop;
  v.innerHTML = {home:viewHome,map:viewMap,exp:viewExp,ny:viewNy,ref:viewRef,store:viewStore}[tab]();
  v.scrollTop = top;
  const ready = TASKS.some(t=>!G.claimed[t.k] && G.prog[t.k]>=t.need) || !G.signal;
  $('#radioDot').hidden = !ready;
}

/* ---------- Уровень игрока и боковое меню (без чужих ников) ---------- */
const need = l => Math.round(20 * Math.pow(l, 1.5));
function addXp(n){
  G.xp += n;
  while (G.xp >= need(G.lvl)) {
    G.xp -= need(G.lvl); G.lvl++;
    if (G.lvl % 3 === 0) G.sparks++;
    haptic('ok'); toast('Уровень '+G.lvl+'!'+(G.lvl%3===0?' +1 ✦':''));
  }
}
function renderHdr(){
  $('#hdr').innerHTML = `<button class="menu" data-x="drawer" aria-label="Меню">☰</button>
  <div class="lvl"><b>Ур. ${G.lvl}</b><div class="prog" style="margin-top:4px;height:6px"><i style="width:${G.xp/need(G.lvl)*100}%;background:var(--amber)"></i></div></div>
  <span class="tag a">✦ ${fmt(G.sparks)}</span>`;
}

const SURV = [['Марта','Инженер-реакторщик'],['Игнат','Водник'],['Лея','Агроном'],['Тимур','Механик']];
function openDrawer(){
  const unseenCount = getUnseenPatches().length;
  $('#panel').innerHTML = `<div style="display:flex;gap:12px;align-items:center"><div class="av">${ini(userName)}</div><div><b style="font:500 15px var(--h)">${userName}</b><small style="display:block;color:var(--dim);margin-top:2px">Смотритель · ур. ${G.lvl}</small></div></div>
  <div class="prog"><i style="width:${G.xp/need(G.lvl)*100}%;background:var(--amber)"></i></div><p style="font-size:11px;color:var(--dim);margin-top:4px">${G.xp} / ${need(G.lvl)} опыта</p>
  <button class="mi" data-x="openref">🤝 Раздел рефералов <span class="tag m" style="margin-left:auto">${G.refs.length}</span></button>
  <button class="mi" data-x="openhistory">📜 История обновлений <span class="tag a" style="margin-left:auto">${unseenCount ? unseenCount+' нов.' : 'архив'}</span></button>
  <button class="mi" data-x="openstars">⭐ Покупка за звёзды <span class="tag a" style="margin-left:auto">25–75 ⭐</span></button>
  ${isCreatorVerified ? '<button class="mi" data-x="opencreator" style="border-color:var(--amber);color:var(--amber)">👑 Создатель <span class="tag a" style="margin-left:auto">DEV</span></button>' : ''}
  ${isTesterVerified ? '<button class="mi" data-x="opentester" style="border-color:var(--mint);color:var(--mint)">🧪 Тестер <span class="tag m" style="margin-left:auto">QA</span></button>' : ''}
  <button class="mi" data-x="openchannel"><svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" style="color:#38bdf8;flex:none" aria-hidden="true"><path d="M9.78 18.65l.28-4.23 7.68-6.92c.34-.31-.07-.46-.52-.19L7.74 13.3 3.64 12c-.88-.25-.89-.86.2-1.3l15.97-6.16c.73-.33 1.43.18 1.15 1.3l-2.72 12.81c-.19.91-.74 1.13-1.5.71L12.6 16.3l-1.99 1.93c-.23.23-.42.42-.83.42z"/></svg> Наш Telegram-канал <span class="tag m" style="margin-left:auto">TG</span></button>
  <div class="sec">Жители убежища</div>${SURV.map((s,i)=>who(s[0],s[1],G.fl[i].l)).join('')}`;
  $('#drawer').classList.add('on');
}

function renderHistoryPage(){
  const items = PATCH_NOTES.map(p => {
    const seen = G.seenPatches.includes(p.id);
    return `<div class="card">
      <div class="row" style="margin-top:0"><h2>${p.ver} · ${p.title}</h2><span class="tag ${seen?'m':'a'}">${seen?'Просмотрено':'Новое'}</span></div>
      <p>${p.body}</p>
    </div>`;
  }).join('');
  $('#page').innerHTML = `<button class="mi" data-x="rback" style="width:auto;padding:8px 12px;margin-top:0">← Назад</button>
  <div class="head"><h1>История обновлений</h1><p>Новые заметки показываются при входе один раз и не повторяются повторно.</p></div>${items}`;
}

/* ---------- События ---------- */
const ph = (m,o=0) => '-' + (((Date.now()/1000+o)%m).toFixed(2)) + 's';
const embers = () => [12,28,47,66,84].map((x,i)=>`<i class="ember" style="left:${x}%;animation-delay:${ph(4,i*.8)}"></i>`).join('');
const EVENTS = [
  {ic:'🚰',sc:'#2f6f8f',t:'Утечка в конденсаторе',d:'Труба дала течь, вода уходит в пол. Решай быстро.',o:[
    {t:'Заварить трубу',s:'−20 🔩 · вернёшь +40 💧',c:{scrap:20},g:{water:40},m:'Труба заварена, воды стало больше.'},
    {t:'Махнуть рукой',s:'потеряешь 30 💧',g:{water:-30},m:'Часть воды ушла в вентиляцию.'}]},
  {ic:'🧳',sc:'#6b5a2a',t:'Чужаки у люка',d:'Двое путников просят убежища. Оружия не видно.',o:[
    {t:'Впустить',s:'−15 🌾 · 50%: +60 🔩 и ✦, иначе −20 🔩',c:{food:15},r:.5,g:{scrap:60,sparks:1},b:{scrap:-20},m:'Путники оказались торговцами. Обмен вышел выгодным.',mb:'Гости прихватили часть металла и исчезли.'},
    {t:'Не открывать',s:'безопасно',m:'Люк остался закрыт. Они ушли.'}]},
  {ic:'🌪',sc:'#8a5a3a',t:'Пылевая буря',d:'Фильтры забиваются, на поверхности видимость ноль.',o:[
    {t:'Закрыть шлюзы',s:'−15 ⚡ · +30 🔩 обломков',c:{power:15},g:{scrap:30},m:'Шлюзы выдержали, обломки собрали у входа.'},
    {t:'Выйти за добычей',s:'50%: +80 🔩, иначе −30 💧',r:.5,g:{scrap:80},b:{water:-30},m:'Рискнули и вернулись с богатой добычей.',mb:'Буря застала группу, часть воды потрачена.'}]},
  {ic:'🐀',sc:'#4a5a3a',t:'Крысы в хранилище',d:'Кто-то грызёт мешки с зерном.',o:[
    {t:'Потравить',s:'−15 🔩 · +30 🌾',c:{scrap:15},g:{food:30},m:'Грызуны ушли, зерно спасено.'},
    {t:'Ловить вручную',s:'60%: +20 🌾, иначе −40 🌾',r:.6,g:{food:20},b:{food:-40},m:'Поймали всех и нашли заначку.',mb:'Крысы утащили часть запасов.'}]},
  {ic:'📻',sc:'#2e4c6b',t:'Странный радиосигнал',d:'На старой частоте поймали координаты тайника.',o:[
    {t:'Расшифровать',s:'−20 ⚡ · 65%: +75 🔩 и +1 ✦',c:{power:20},r:.65,g:{scrap:75,sparks:1},b:{scrap:15},m:'Тайник вскрыт: отличная добыча!',mb:'Оказалась ложная метка, нашли лишь пару болтов.'},
    {t:'Игнорировать',s:'безопасно',m:'Эфир снова затих.'}]},
  {ic:'🔋',sc:'#5b5c22',t:'Скачок напряжения',d:'Реактор гудит громче обычного. Можно выжать лишнюю мощность.',o:[
    {t:'Снять пик',s:'60%: +65 ⚡, иначе −25 🔩',r:.6,g:{power:65},b:{scrap:-25},m:'Батареи заряжены до отказа!',mb:'Сгорел предохранитель, пришлось чинить.'},
    {t:'Сбросить в землю',s:'безопасно · +10 ⚡',g:{power:10},m:'Обошлось без поломок, немного подзарядились.'}]},
  {ic:'🍄',sc:'#2f5c47',t:'Редкие грибы в шахте',d:'В сыром углу гидропоники выросли светящиеся споры.',o:[
    {t:'Собрать урожай',s:'−10 💧 · +55 🌾',c:{water:10},g:{food:55},m:'Урожай оказался съедобным и сытным.'},
    {t:'Изучить споры',s:'50%: +2 ✦, иначе −15 🌾',r:.5,g:{sparks:2},b:{food:-15},m:'Нашли редкий реактив и добыли искры!',mb:'Споры испортили часть грядок.'}]},
  {ic:'🛒',sc:'#6b422a',t:'Бродячий караван',d:'Караванщик предлагает быстрый обмен у ворот.',o:[
    {t:'Купить металл',s:'−35 💧 · +95 🔩',c:{water:35},g:{scrap:95},m:'Сделка прошла честно: склад пополнен.'},
    {t:'Купить искру',s:'−45 🔩 · +2 ✦',c:{scrap:45},g:{sparks:2},m:'Выменяли две редкие искры.'},
    {t:'Отказаться',s:'безопасно',m:'Караван ушёл дальше по пустоши.'}]},
  {ic:'🕳',sc:'#3e3c3a',t:'Обвал в старом туннеле',d:'Потолок осыпался и открыл замурованную дверь.',o:[
    {t:'Разобрать завал',s:'−25 ⚡ · +85 🔩',c:{power:25},g:{scrap:85},m:'За дверью оказался ящик с инструментами.'},
    {t:'Укрепить подпорки',s:'−15 🔩 · +30 ⚡ и +20 💧',c:{scrap:15},g:{power:30,water:20},m:'Подпорки надёжны, открылся источник конденсата.'}]},
  {ic:'🩺',sc:'#2b5f63',t:'Аптечка из довоенного фонда',d:'Разведчик нашёл запечатанный медицинский контейнер.',o:[
    {t:'Вскрыть осторожно',s:'−10 ⚡ · +1 ✦ и +35 🌾',c:{power:10},g:{sparks:1,food:35},m:'Внутри нашлись витамины и редкая капсула.'},
    {t:'Продать соседям',s:'+60 🔩',g:{scrap:60},m:'Обменяли контейнер на запас металла.'}]},
  {ic:'🛠',sc:'#5d432c',t:'Старый станок',d:'В мастерской нашли законсервированный токарный станок.',o:[
    {t:'Запустить',s:'−30 ⚡ · 70%: +120 🔩, иначе −20 🔩',c:{power:30},r:.7,g:{scrap:120},b:{scrap:-20},m:'Станок заработал как новый!',mb:'Заклинило вал, потеряли часть деталей.'},
    {t:'Разобрать на лом',s:'+40 🔩',g:{scrap:40},m:'Надёжно и без риска.'}]},
  {ic:'❄️',sc:'#294a63',t:'Резкое похолодание',d:'Температура на поверхности упала вдвое. Нужен обогрев.',o:[
    {t:'Включить печи',s:'−25 ⚡ · +35 🌾',c:{power:25},g:{food:35},m:'В бункере тепло, урожай не пострадал.'},
    {t:'Экономить энергию',s:'потеряешь 20 💧 · +30 ⚡',g:{water:-20,power:30},m:'Пережили мороз, сэкономив заряд.'}]}
];
const give = (o,s=1) => { for (const k in o) { const v = o[k]*s; if (k==='sparks') G.sparks = Math.max(0,G.sparks+v); else G.res[k] = Math.max(0,G.res[k]+v); } };
const has = o => Object.keys(o||{}).every(k => (k==='sparks'?G.sparks:G.res[k]) >= o[k]);
function evtCard(){
  if (G.evt === null) return '';
  const e = EVENTS[G.evt];
  return `<button class="ev" data-x="evt" style="animation-delay:${ph(1.6)}"><span style="font-size:34px">${e.ic}</span><span style="text-align:left"><b style="font:500 14px var(--h)">${e.t}</b><br><small style="color:var(--dim)">Нужно твоё решение</small></span></button>`;
}
function openEvt(){
  const e = EVENTS[G.evt]; if (!e) return;
  $('#sheet').innerHTML = `<div class="scene" style="--sc:${e.sc}">${e.ic}</div><h2 style="font:500 17px var(--h)">${e.t}</h2><p style="color:var(--dim);font-size:13px;margin-top:6px;line-height:1.4">${e.d}</p>`
   + e.o.map((o,i)=>`<button class="opt" data-x="pick" data-i="${i}"><b>${o.t}</b><small>${o.s}</small></button>`).join('');
  $('#ov').classList.add('on');
}
function pick(i){
  const o = EVENTS[G.evt].o[i];
  if (!has(o.c)) { goStarsShop('Не хватает припасов — пополните запасы за звёзды ⭐'); $('#ov').classList.remove('on'); return; }
  give(o.c||{}, -1);
  const ok = o.r === undefined || Math.random() < o.r;
  give(ok ? (o.g||{}) : (o.b||{}));
  const m = ok ? o.m : o.mb;
  G.evt = null; G.nextEvt = Date.now() + (60 + Math.random()*60)*1000;
  G.log.unshift(m); G.log = G.log.slice(0,5); addXp(10);
  $('#ov').classList.remove('on'); toast(m); haptic(ok?'ok':'bad'); save(); render();
}

/* ---------- Синхронизация рефералов ---------- */
async function syncRefs(){
  if (!STARS_API_URL) return;
  try {
    const res = await fetch(`${STARS_API_URL}/api/referral/sync`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        refCode: refCode,
        userId: uid,
        username: userName,
        name: userName,
        level: G.lvl,
        lvl: G.lvl,
        invitedBy: G.by || '',
        by: G.by || null,
        initData: (tg && tg.initData) || ''
      })
    });
    const data = await res.json();
    if (data && Array.isArray(data.allies)) {
      G.refs = data.allies.map(r => Object.assign({}, r, {
        name: (r && (r.name || r.username || (r.userId ? 'Игрок #' + String(r.userId).slice(-4) : 'Союзник'))) || 'Союзник',
        lvl: Math.max(1, Number((r && (r.lvl ?? r.level)) || 1))
      }));
      save();
      render();
    }
  } catch(e){}
}

function invite(){
  const u = 'https://t.me/share/url?url='+encodeURIComponent(refLink())+'&text='+encodeURIComponent('Заходи в «Убежище 13»: строй бункер и выживай!');
  tg && tg.openTelegramLink ? tg.openTelegramLink(u) : window.open(u,'_blank');
}
function copyLink(){
  const t = refLink(), ok = () => { toast('Ссылка скопирована'); haptic('ok'); };
  if (navigator.clipboard) navigator.clipboard.writeText(t).then(ok, () => toast(t));
  else { const a = document.createElement('textarea'); a.value = t; document.body.appendChild(a); a.select(); try { document.execCommand('copy'); ok(); } catch(e) { toast(t); } a.remove(); }
}

const X = {
  drawer: openDrawer,
  dclose: () => $('#drawer').classList.remove('on'),
  openref: () => {
    $('#drawer').classList.remove('on');
    tab = 'ref';
    document.querySelectorAll('#dock button').forEach(b=>b.classList.toggle('on', b.dataset.t==='ref'));
    render(); syncRefs();
  },
  openhistory: () => {
    $('#drawer').classList.remove('on');
    renderHistoryPage();
    $('#page').classList.add('on');
  },
  openstars: () => {
    $('#drawer').classList.remove('on');
    goStarsShop('Раздел покупки за звёзды ⭐');
  },
  openchannel: () => {
    $('#drawer').classList.remove('on');
    const raw = String(CHANNEL_URL || '').trim();
    if (!raw) {
      toast('Скинь ссылку на канал — я вставлю её в кнопку Telegram');
      return;
    }
    const url = /^https?:\/\//i.test(raw) ? raw : ('https://t.me/' + raw.replace(/^@/, ''));
    haptic('ok');
    if (tg && typeof tg.openTelegramLink === 'function' && /^https?:\/\/t\.me\//i.test(url)) {
      tg.openTelegramLink(url);
    } else {
      window.open(url, '_blank');
    }
  },
  rback: () => $('#page').classList.remove('on'),
  evt: openEvt,
  pick: b => pick(+b.dataset.i),
  ovclose: e => { if (e && e.target && !e.target.closest('[data-x="ovclose"]')) return; stopFpsMonitor(); $('#ov').classList.remove('on'); },
  patchnext: () => { $('#ov').classList.remove('on'); openNextUnseenPatch(); },
  starpay: b => buyWithStars(b.dataset.id),
  opencreator: () => { $('#drawer').classList.remove('on'); openCreatorSheet(); },
  cgrantall: () => { const inp = document.getElementById('creatorAllAmount'); grantAllResourcesAmount(inp ? inp.value : 0); },
  addtester: () => { const inp = document.getElementById('testerIdInput'); addTesterById(inp ? inp.value : ''); },
  remtester: b => removeTesterHash(b.dataset.h),
  cgrant: b => { grantCreatorRes(b.dataset.k); openCreatorSheet(); },
  opentester: () => { $('#drawer').classList.remove('on'); openTesterSheet(); },
  tdiag: () => runTesterDiagnostics(),
  tboost: () => { G.boostEnd = Math.max(Date.now(), G.boostEnd) + 10 * 60000; save(); render(); toast('Тестовый форсаж ×2 (+10 мин)'); },
  tevent: () => { G.evt = Math.floor(Math.random()*EVENTS.length); save(); render(); $('#ov').classList.remove('on'); stopFpsMonitor(); toast('Тестовое событие запущено'); }
};
$('#app').addEventListener('click', e => {
  const b = e.target.closest('[data-x]'); if (!b || !X[b.dataset.x]) return;
  if (b.dataset.x === 'ovclose' && e.target !== b) return;
  X[b.dataset.x](b);
});

/* ---------- События интерфейса ---------- */
$('#dock').onclick = e => {
  const b = e.target.closest('button'); if (!b) return;
  tab = b.dataset.t; haptic();
  document.querySelectorAll('#dock button').forEach(x=>x.classList.toggle('on',x===b));
  $('#view').scrollTop = 0; render();
  if (tab === 'ref') syncRefs();
};
$('#view').onclick = e => {
  const b = e.target.closest('[data-a]'); if (!b) return;
  const a = b.dataset.a;
  if (a === 'get' && !b.disabled) collect(+b.dataset.i);
  else if (a === 'upg') upgrade(+b.dataset.i);
  else if (a === 'sec') selectOrUnlockSector(b.dataset.id);
  else if (a === 'go' && !b.disabled) startExp(+b.dataset.i);
  else if (a === 'speed') speedUp();
  else if (a === 'claim' && !b.disabled) claim(b.dataset.k);
  else if (a === 'sig' && !b.disabled) daily();
  else if (a === 'boost') buyBoost();
  else if (a === 'conv') convert();
  else if (a === 'afkclaim' && !b.disabled) claimAfkFarm();
  else if (a === 'claimtranche') {
    const tr = Array.isArray(G.starterTranches) ? G.starterTranches : [];
    const idx = Number(G.starterTranchesClaimed) || 0;
    if (idx < tr.length) {
      const amt = tr[idx];
      G.res.scrap += amt;
      G.starterTranchesClaimed = idx + 1;
      save(); render();
      toast(`Получен транш ${idx+1}/${tr.length}: +${amt} 🔩`);
    }
  }
  else if (a === 'nytree') upgradeNyTree();
  else if (a === 'nygift' && !b.disabled) claimDailyNyGift();
  else if (a === 'nybox') openNyGiftBox();
  else if (a === 'nyraid') startNyExp();
  else if (a === 'nyquest' && !b.disabled) claimNyQuest(b.dataset.k);
  else if (a === 'invite') invite();
  else if (a === 'copy') copyLink();
  else if (a === 'mclaim' && !b.disabled) {
    const i = +b.dataset.i;
    if (G.refDone[i] || G.refs.length < MS[i][0]) return;
    G.refDone[i] = true; G.sparks += MS[i][1]; haptic('ok');
    toast('+'+MS[i][1]+' ✦'); save(); render();
  }
  else if (a === 'starmodal') {
    const p = STAR_PACKS.find(x => x.id === b.dataset.id);
    if (p) openStarModal(p);
  }
};

/* ---------- Запуск ---------- */
load(() => {
  const now = Date.now();
  const lastSeen = Number(G.afkSince || G.t || now);
  const awaySec = Math.max(0, (now - lastSeen) / 1000);
  G.afkPendingSec = Math.min(AFK_MAX_SEC, (G.afkPendingSec || 0) + awaySec);
  G.afkSince = now;

  const sp = (tg && tg.initDataUnsafe && tg.initDataUnsafe.start_param) || new URLSearchParams(window.location.search).get('ref') || '';
  const cleanRef = sp.indexOf('ref_') === 0 ? sp.slice(4) : sp;
  if (cleanRef && !G.by && cleanRef !== refCode && cleanRef !== uid) {
    G.by = cleanRef;
  }
  ensureRoutesRotation();
  dailyReset();
  if (G.nyExp && now >= G.nyExp.end) finishNyExp();
  if (G.exp && now >= G.exp.end) finishExp();
  render();
  verifyRolesAccess();
  syncRefs();
  setTimeout(openNextUnseenPatch, 250);

  let last = Date.now();
  setInterval(() => {
    const n = Date.now(), dt = (n-last)/1000; last = n;
    tick(dt); dailyReset();
    if (ensureRoutesRotation() && tab === 'exp') { toast('Задания вылазок обновились!'); }
    if (G.evt === null && n >= G.nextEvt) {
      let nextIdx = Math.floor(Math.random()*EVENTS.length);
      if (EVENTS.length > 1 && nextIdx === G.lastEvt) {
        nextIdx = (nextIdx + 1 + Math.floor(Math.random()*(EVENTS.length - 1))) % EVENTS.length;
      }
      G.evt = nextIdx;
      G.lastEvt = nextIdx;
      haptic('bad'); toast('Событие: '+EVENTS[G.evt].t);
    }
    if (G.nyExp && n >= G.nyExp.end) finishNyExp();
    if (G.exp && n >= G.exp.end) finishExp();
    else render();
  }, 1000);
  setInterval(save, 5000);
  document.addEventListener('visibilitychange', () => {
    if (document.hidden) {
      const nowH = Date.now();
      const deltaH = Math.max(0, (nowH - (G.afkSince || G.t || nowH)) / 1000);
      G.afkPendingSec = Math.min(AFK_MAX_SEC, (G.afkPendingSec || 0) + deltaH);
      G.afkSince = nowH;
      save();
    } else {
      const nowV = Date.now();
      const deltaV = Math.max(0, (nowV - (G.afkSince || G.t || nowV)) / 1000);
      G.afkPendingSec = Math.min(AFK_MAX_SEC, (G.afkPendingSec || 0) + deltaV);
      G.afkSince = nowV;
      render();
    }
  });
  window.addEventListener('pagehide', save);
});
</script>
</body>
</html>
