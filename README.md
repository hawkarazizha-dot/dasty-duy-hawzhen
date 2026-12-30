<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>دەستی دووی هاوژین</title>
  <style>
    :root {
      --bg: #f4f6f4;
      --card: #ffffff;
      --ink: #17211d;
      --muted: #5d6b65;
      --accent: #145c48;
      --accent-2: #d97706;
      --danger: #b42318;
      --border: #dce3df;
    }
    * { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, -apple-system, sans-serif; background: var(--bg); color: var(--ink); }

    /* Header with optional uploaded background image */
    .site-header {
      position: sticky; top: 0; z-index: 25;
      background: linear-gradient(135deg, #104738, #1a6d56);
      color: #fff; border-bottom: 2px solid rgba(255,255,255,.15);
      background-size: cover; background-position: center;
    }
    .site-header::before {
      content: ""; position: absolute; inset: 0;
      background: rgba(10, 26, 20, .62); pointer-events: none;
    }
    .header-inner {
      position: relative; max-width: 1060px; margin: 0 auto;
      padding: 16px; display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px;
    }
    .brand { font-size: 22px; font-weight: 900; cursor: pointer; user-select: none; }
    .sub { font-size: 13px; opacity: .9; }

    /* Marquee Ad Banner */
    .ad-marquee {
      background: #111827; color: #fff; border-bottom: 2px solid var(--accent-2);
      overflow: hidden; white-space: nowrap; position: relative;
    }
    .ad-track {
      display: inline-flex; align-items: center; gap: 18px; padding: 8px 0;
      animation: marqueeScroll 26s linear infinite;
    }
    .ad-marquee:hover .ad-track { animation-play-state: paused; }
    @keyframes marqueeScroll {
      0% { transform: translateX(0); }
      100% { transform: translateX(50%); }
    }
    .ad-pill {
      display: inline-flex; align-items: center; gap: 10px;
      background: rgba(255,255,255,.1); border: 1px solid rgba(255,255,255,.18);
      padding: 5px 12px 5px 6px; border-radius: 999px; font-size: 13px;
    }
    .ad-pill img { width: 34px; height: 34px; border-radius: 50%; object-fit: cover; background: #334155; }
    .ad-tag { background: var(--accent-2); color: #111827; font-weight: 800; padding: 2px 7px; border-radius: 999px; font-size: 11px; }

    .wrap { max-width: 1060px; margin: 0 auto; padding: 16px; }

    /* Weather Strip */
    .weather-box {
      background: var(--card); border: 1px solid var(--border); border-radius: 14px;
      padding: 12px 14px; margin-bottom: 16px;
    }
    .weather-head { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 10px; }
    .weather-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 10px; }
    .w-card { background: #f8faf9; border: 1px solid var(--border); border-radius: 12px; padding: 10px; }
    .w-city { font-weight: 800; font-size: 14px; }
    .w-temp { font-size: 20px; font-weight: 900; color: var(--accent); margin: 4px 0; }
    .w-desc { font-size: 12px; color: var(--muted); }

    /* Toolbar */
    .toolbar { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 14px; }
    input, select, textarea, button { font: inherit; border-radius: 10px; border: 1px solid var(--border); padding: 10px 12px; }
    input, select, textarea { width: 100%; background: #fff; color: var(--ink); }
    button { background: var(--accent); color: #fff; border: none; font-weight: 700; cursor: pointer; }
    button.secondary { background: #e6ece8; color: var(--ink); }
    button.warn { background: var(--accent-2); color: #111827; }
    button.danger { background: var(--danger); color: #fff; }

    /* Admin Panel */
    .admin-panel {
      display: none; background: #fffbeb; border: 1px solid #f0d78c;
      border-radius: 14px; padding: 14px; margin-bottom: 18px;
    }
    .admin-panel.open { display: block; }
    .admin-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(290px, 1fr)); gap: 14px; }
    .box { background: #fff; border: 1px solid #e7d699; border-radius: 12px; padding: 12px; }
    .row { display: grid; gap: 9px; }
    .actions { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }

    /* Products Grid */
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 14px; }
    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: 14px;
      overflow: hidden; display: flex; flex-direction: column;
    }
    .card img { width: 100%; height: 190px; object-fit: cover; background: #eef1ef; }
    .card-body { padding: 12px; display: flex; flex-direction: column; gap: 6px; flex: 1; }
    .price { font-weight: 800; color: var(--accent); }

    /* Ad Cards Section */
    .ads-list { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 10px; margin-top: 10px; }
    .ad-card { display: flex; gap: 10px; align-items: center; background: #f9fafb; border: 1px solid var(--border); border-radius: 10px; padding: 8px; }
    .ad-card img { width: 58px; height: 58px; border-radius: 8px; object-fit: cover; }

    /* Footer with optional uploaded background image */
    .site-footer {
      position: relative; margin-top: 28px;
      background: #142620; color: #fff; background-size: cover; background-position: center;
    }
    .site-footer::before {
      content: ""; position: absolute; inset: 0;
      background: rgba(12, 22, 18, .72); pointer-events: none;
    }
    .footer-inner {
      position: relative; max-width: 1060px; margin: 0 auto;
      padding: 20px 16px; display: flex; flex-wrap: wrap; justify-content: space-between; gap: 12px;
    }

    /* Modal */
    .modal-backdrop {
      display: none; position: fixed; inset: 0; background: rgba(0,0,0,.5);
      z-index: 40; align-items: center; justify-content: center; padding: 16px;
    }
    .modal-backdrop.open { display: flex; }
    .modal { background: #fff; border-radius: 14px; max-width: 440px; width: 100%; padding: 16px; }
    .msg-item { border-bottom: 1px solid var(--border); padding: 8px 0; }
    .msg-item:last-child { border-bottom: none; }
  </style>
</head>
<body>
  <header class="site-header" id="siteHeader">
    <div class="header-inner">
      <div>
        <div class="brand" id="siteBrand" title="٥ کلیک بۆ ئەدمین">دەستی دووی هاوژین</div>
        <div class="sub">بازاڕی کاڵای دەستی دوو • ڕیکلام و کەشوهەوای کوردستان</div>
      </div>
      <div class="sub" id="weatherStatus">کەشوهەوا: چاوەڕوان بە...</div>
    </div>
  </header>

  <div class="ad-marquee" aria-label="ریکلامی جوڵاو">
    <div class="ad-track" id="adTrack"></div>
  </div>

  <main class="wrap">
    <!-- Weather Section -->
    <section class="weather-box">
      <div class="weather-head">
        <strong>کەشوهەوای کوردستان و ناوچەکان</strong>
        <div class="actions">
          <span class="sub" id="weatherUpdated"></span>
          <button type="button" class="secondary" id="refreshWeatherBtn" style="padding:6px 10px;">نوێکردنەوە</button>
        </div>
      </div>
      <div class="weather-grid" id="weatherGrid"></div>
    </section>

    <!-- Admin Panel (Unlocked via 5 clicks + password) -->
    <section class="admin-panel" id="adminPanel">
      <div class="actions" style="margin-bottom:12px;">
        <strong>دۆخی ئەدمین چالاکە</strong>
        <button type="button" class="secondary" id="copyJsonBtn">کۆپی JSON</button>
        <button type="button" class="danger" id="logoutBtn">چوونە دەرەوە</button>
      </div>

      <div class="admin-grid">
        <!-- Add Product -->
        <div class="box">
          <strong>زیادکردنی کاڵا</strong>
          <form id="addProductForm" class="row" style="margin-top:8px;">
            <input type="text" id="pTitle" placeholder="ناوی کاڵا" required />
            <input type="text" id="pPrice" placeholder="نرخ (بۆ نموونە: 110,000 د.ع)" required />
            <select id="pCategory">
              <option value="کارەبایی">کارەبایی</option>
              <option value="مۆبیلیات">مۆبیلیات</option>
              <option value="ناوماڵ">ناوماڵ</option>
            </select>
            <input type="url" id="pImageUrl" placeholder="لینکی وێنە (ئارەزوومەند)" />
            <label class="sub">وێنەی کاڵا لە مۆبایل:</label>
            <input type="file" id="pImageFile" accept="image/*" />
            <img id="pImagePreview" alt="" style="max-width:160px;display:none;border-radius:8px;" />
            <textarea id="pDesc" rows="2" placeholder="کورتەیەک دەربارەی بارودۆخی کاڵا"></textarea>
            <button type="submit">بڵاوکردنەوەی کاڵا</button>
          </form>
        </div>

        <!-- Add Marquee Ad -->
        <div class="box">
          <strong>زیادکردنی ڕیکلامی جوڵاو (مانشێت)</strong>
          <form id="addAdForm" class="row" style="margin-top:8px;">
            <input type="text" id="adText" placeholder="دەقی ڕیکلام (بۆ نموونە: دیکۆراتی یوسف - داشکاندن)" required />
            <input type="url" id="adLink" placeholder="لینکی ڕیکلام یان واتسئاپ (ئارەزوومەند)" />
            <label class="sub">وێنەی ڕیکلام لە مۆبایل:</label>
            <input type="file" id="adImageFile" accept="image/*" />
            <button type="submit" class="warn">زیادکردنی ڕیکلام</button>
          </form>
          <div class="ads-list" id="adsAdminList"></div>
        </div>

        <!-- Header & Footer Images -->
        <div class="box">
          <strong>وێنەی هێدەر و فۆتەر</strong>
          <div class="row" style="margin-top:8px;">
            <label class="sub">بارکردنی وێنەی هێدەر:</label>
            <input type="file" id="headerImgFile" accept="image/*" />
            <button type="button" class="secondary" id="clearHeaderImgBtn">سڕینەوەی وێنەی هێدەر</button>

            <label class="sub" style="margin-top:6px;">بارکردنی وێنەی فۆتەر:</label>
            <input type="file" id="footerImgFile" accept="image/*" />
            <button type="button" class="secondary" id="clearFooterImgBtn">سڕینەوەی وێنەی فۆتەر</button>
          </div>
        </div>
      </div>

      <div class="box" style="margin-top:14px;">
        <div class="actions" style="justify-content:space-between;margin-bottom:8px;">
          <strong>نامە و داواکاریی کڕیاران (<span id="msgCount">0</span>)</strong>
          <button type="button" class="secondary" id="clearMsgsBtn">سڕینەوەی هەموو نامەکان</button>
        </div>
        <div id="messagesList" class="sub">هیچ نامەیەک نەهاتووە.</div>
      </div>
    </section>

    <!-- Search & Filter -->
    <div class="toolbar">
      <input type="search" id="searchInput" placeholder="گەڕان بە دوای کاڵادا..." style="flex:1;min-width:180px;" />
      <select id="categoryFilter" style="width:auto;min-width:130px;">
        <option value="all">هەموو بەشەکان</option>
        <option value="کارەبایی">کارەبایی</option>
        <option value="مۆبیلیات">مۆبیلیات</option>
        <option value="ناوماڵ">ناوماڵ</option>
      </select>
    </div>

    <section class="grid" id="productsGrid"></section>
  </main>

  <footer class="site-footer" id="siteFooter">
    <div class="footer-inner">
      <div>
        <strong>دەستی دووی هاوژین</strong>
        <div class="sub">پەیوەندی: 9647711476363</div>
      </div>
      <div class="sub">هەموو مافێک پارێزراوە • کوردستان</div>
    </div>
  </footer>

  <!-- Inquiry Modal -->
  <div class="modal-backdrop" id="inquiryModal">
    <div class="modal">
      <strong id="inquiryProductTitle">داواکاری بۆ کاڵا</strong>
      <p class="sub" style="margin:4px 0 12px;">نامەکەت بنێرە تا ڕاستەوخۆ بە واتسئاپ بگات.</p>
      <form id="inquiryForm" class="row">
        <input type="hidden" id="inqProductId" />
        <input type="text" id="inqName" placeholder="ناوت" required />
        <input type="tel" id="inqPhone" placeholder="ژمارە مۆبایل (ئارەزوومەند)" />
        <textarea id="inqMessage" rows="3" placeholder="نامەکەت بنووسە..." required></textarea>
        <div class="actions">
          <button type="submit">ناردنی نامە</button>
          <button type="button" class="secondary" id="closeModalBtn">داخستن</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    const ADMIN_PASS = 'hawzhin2026';
    const WHATSAPP_NUM = '9647711476363';

    const KEYS = {
      products: 'hawzhin_v2_products',
      ads: 'hawzhin_v2_ads',
      messages: 'hawzhin_v2_messages',
      headerImg: 'hawzhin_v2_header_img',
      footerImg: 'hawzhin_v2_footer_img',
      adminOk: 'hawzhin_v2_admin_ok'
    };

    const CITIES = [
      { name: 'هەڵەبجە', lat: 35.1778, lon: 45.9861, fallbackTemp: '11°C', fallbackDesc: 'هەوری کەم' },
      { name: 'سلێمانی', lat: 35.5613, lon: 45.4308, fallbackTemp: '10°C', fallbackDesc: 'سارد و ساماڵ' },
      { name: 'هەولێر', lat: 36.1911, lon: 44.0092, fallbackTemp: '13°C', fallbackDesc: 'هەتاو و فێنک' },
      { name: 'دهۆک', lat: 36.8669, lon: 42.9503, fallbackTemp: '9°C', fallbackDesc: 'هەوری پچڕپچڕ' },
      { name: 'کەرکوک', lat: 35.4681, lon: 44.3922, fallbackTemp: '14°C', fallbackDesc: 'ساماڵ' },
      { name: 'سۆران', lat: 36.6531, lon: 44.5414, fallbackTemp: '7°C', fallbackDesc: 'سارد' }
    ];

    const DEFAULT_PRODUCTS = [
      {
        id: 1,
        title: 'سەلاجەی بچووکی ژوور',
        price: '110,000 د.ع',
        category: 'کارەبایی',
        image: 'https://images.unsplash.com/photo-1571175443880-49e1d25b2bc5?w=800&auto=format&fit=crop',
        desc: 'ساغ و بێ کێشە، کەم بەکارهاتووە.'
      },
      {
        id: 2,
        title: 'سێتی قەنەفەی ٣ کەسی',
        price: '185,000 د.ع',
        category: 'مۆبیلیات',
        image: 'https://images.unsplash.com/photo-1555041469-a586c61ea9bc?w=800&auto=format&fit=crop',
        desc: 'خاوێن و گونجاو بۆ هۆڵ یان ژووری میوان.'
      }
    ];

    const DEFAULT_ADS = [
      {
        id: 1,
        text: 'ریکلامی تایبەت: کاڵای دەستی دووی پشکنراو لە دەستی دووی هاوژین',
        link: `https://wa.me/${WHATSAPP_NUM}`,
        image: 'https://images.unsplash.com/photo-1555041469-a586c61ea9bc?w=300&auto=format&fit=crop'
      },
      {
        id: 2,
        text: 'جێگەی ڕیکلامی تۆ لێرەیە — بۆ ڕیکلام پەیوەندی بکە',
        link: `https://wa.me/${WHATSAPP_NUM}`,
        image: 'https://images.unsplash.com/photo-1571175443880-49e1d25b2bc5?w=300&auto=format&fit=crop'
      }
    ];

    let products = loadArr(KEYS.products, DEFAULT_PRODUCTS);
    let ads = loadArr(KEYS.ads, DEFAULT_ADS);
    let messages = loadArr(KEYS.messages, []);
    let productImgData = '';
    let adImgData = '';
    let logoClicks = 0;
    let clickTimer = null;

    function loadArr(key, fallback) {
      try {
        const v = JSON.parse(localStorage.getItem(key) || 'null');
        return Array.isArray(v) ? v : [...fallback];
      } catch {
        return [...fallback];
      }
    }

    function saveArr(key, val) {
      try {
        localStorage.setItem(key, JSON.stringify(val));
        return true;
      } catch {
        alert('شوێنی پاشەکەوت پڕ بوو؛ وێنەیەکی بچووکتر یان لینک بەکاربهێنە.');
        return false;
      }
    }

    function isAdmin() {
      return sessionStorage.getItem(KEYS.adminOk) === '1';
    }

    async function compressFile(file, maxW = 900, quality = 0.72) {
      const src = await new Promise((res, rej) => {
        const r = new FileReader();
        r.onload = () => res(r.result);
        r.onerror = rej;
        r.readAsDataURL(file);
      });
      const img = await new Promise((res, rej) => {
        const i = new Image();
        i.onload = () => res(i);
        i.onerror = rej;
        i.src = src;
      });
      const scale = Math.min(1, maxW / img.width);
      const canvas = document.createElement('canvas');
      canvas.width = Math.round(img.width * scale);
      canvas.height = Math.round(img.height * scale);
      canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);
      return canvas.toDataURL('image/jpeg', quality);
    }

    function applyHeaderFooterImages() {
      const hImg = localStorage.getItem(KEYS.headerImg) || '';
      const fImg = localStorage.getItem(KEYS.footerImg) || '';
      document.getElementById('siteHeader').style.backgroundImage = hImg ? `url("${hImg}")` : '';
      document.getElementById('siteFooter').style.backgroundImage = fImg ? `url("${fImg}")` : '';
    }

    function weatherText(code) {
      if (code === 0) return 'ساماڵ';
      if ([1, 2].includes(code)) return 'هەوری کەم';
      if (code === 3) return 'هەور';
      if ([45, 48].includes(code)) return 'تەم';
      if ([51, 53, 55, 61, 63, 65, 80, 81].includes(code)) return 'باراناوی';
      if ([71, 73, 75, 77].includes(code)) return 'بەفر';
      if ([95, 96, 99].includes(code)) return 'هەورەتریشقە';
      return 'گۆڕاو';
    }

    function renderWeatherCards(items, sourceLabel) {
      const grid = document.getElementById('weatherGrid');
      grid.innerHTML = items.map(c => `
        <div class="w-card">
          <div class="w-city">${c.name}</div>
          <div class="w-temp">${c.temp}</div>
          <div class="w-desc">${c.desc}</div>
        </div>
      `).join('');
      document.getElementById('weatherStatus').textContent = `کەشوهەوا: ${sourceLabel}`;
      document.getElementById('weatherUpdated').textContent = `نوێکردنەوە: ${new Date().toLocaleTimeString('ckb-IQ', { hour: '2-digit', minute: '2-digit' })}`;
    }

    async function loadKurdistanWeather() {
      const fallback = CITIES.map(c => ({ name: c.name, temp: c.fallbackTemp, desc: c.fallbackDesc }));
      try {
        const lats = CITIES.map(c => c.lat).join(',');
        const lons = CITIES.map(c => c.lon).join(',');
        const url = `https://api.open-meteo.com/v1/forecast?latitude=${lats}&longitude=${lons}&current=temperature_2m,weather_code&timezone=auto`;
        const res = await fetch(url);
        if (!res.ok) throw new Error('HTTP');
        const data = await res.json();
        const list = Array.isArray(data) ? data : [data];
        const items = CITIES.map((c, idx) => {
          const cur = list[idx]?.current;
          return {
            name: c.name,
            temp: cur && typeof cur.temperature_2m === 'number' ? `${Math.round(cur.temperature_2m)}°C` : c.fallbackTemp,
            desc: cur && typeof cur.weather_code === 'number' ? weatherText(cur.weather_code) : c.fallbackDesc
          };
        });
        renderWeatherCards(items, 'خۆکار (ئۆنلاین)');
      } catch {
        renderWeatherCards(fallback, 'یەدەگ');
      }
    }

    function renderAds() {
      const track = document.getElementById('adTrack');
      const source = ads.length ? ads : DEFAULT_ADS;
      const pillHtml = source.map(a => {
        const inner = `
          <span class="ad-pill">
            <span class="ad-tag">ریکلام</span>
            ${a.image ? `<img src="${a.image}" alt="" />` : ''}
            <span>${a.text}</span>
          </span>`;
        return a.link ? `<a href="${a.link}" target="_blank" rel="noopener" style="color:#fff;text-decoration:none;">${inner}</a>` : inner;
      }).join('');
      track.innerHTML = pillHtml + pillHtml;

      const adminList = document.getElementById('adsAdminList');
      adminList.innerHTML = ads.map(a => `
        <div class="ad-card">
          ${a.image ? `<img src="${a.image}" alt="" />` : ''}
          <div style="flex:1;font-size:12px;">${a.text}</div>
          <button type="button" class="danger" style="padding:5px 8px;font-size:12px;" onclick="deleteAd(${a.id})">سڕینەوە</button>
        </div>
      `).join('');
    }

    function deleteAd(id) {
      ads = ads.filter(a => a.id !== id);
      saveArr(KEYS.ads, ads);
      renderAds();
    }

    function renderProducts() {
      const q = document.getElementById('searchInput').value.trim().toLowerCase();
      const cat = document.getElementById('categoryFilter').value;
      const admin = isAdmin();
      const filtered = products.filter(p => {
        const okCat = cat === 'all' || p.category === cat;
        const okQ = !q || (p.title + ' ' + p.desc + ' ' + p.category).toLowerCase().includes(q);
        return okCat && okQ;
      });
      document.getElementById('productsGrid').innerHTML = filtered.map(p => `
        <article class="card">
          ${p.image ? `<img src="${p.image}" alt="${p.title}" />` : ''}
          <div class="card-body">
            <div class="sub" style="color:var(--muted);">${p.category}</div>
            <strong>${p.title}</strong>
            <div class="price">${p.price}</div>
            <div class="sub" style="color:var(--muted);">${p.desc || ''}</div>
            <div class="actions" style="margin-top:auto;">
              <button type="button" class="secondary" style="flex:1;" onclick="openInquiry(${p.id})">ناردنی نامە</button>
              ${admin ? `<button type="button" class="danger" onclick="deleteProduct(${p.id})">سڕینەوە</button>` : ''}
            </div>
          </div>
        </article>
      `).join('');
    }

    function deleteProduct(id) {
      products = products.filter(p => p.id !== id);
      saveArr(KEYS.products, products);
      renderProducts();
    }

    function renderMessages() {
      document.getElementById('msgCount').textContent = messages.length;
      const el = document.getElementById('messagesList');
      if (!messages.length) {
        el.innerHTML = 'هیچ نامەیەک نەهاتووە.';
        return;
      }
      el.innerHTML = messages.map(m => `
        <div class="msg-item">
          <div><strong>${m.name}</strong> ${m.phone ? `• ${m.phone}` : ''}</div>
          <div class="sub" style="color:var(--muted);">کاڵا: ${m.productTitle} • ${m.date}</div>
          <div style="margin-top:4px;">${m.text}</div>
        </div>
      `).join('');
    }

    function openInquiry(id) {
      const p = products.find(x => x.id === id);
      document.getElementById('inqProductId').value = id;
      document.getElementById('inquiryProductTitle').textContent = p ? `نامە بۆ: ${p.title}` : 'ناردنی نامە';
      document.getElementById('inquiryModal').classList.add('open');
    }

    function syncAdmin() {
      const open = isAdmin();
      document.getElementById('adminPanel').classList.toggle('open', open);
      if (open) renderMessages();
      renderAds();
      renderProducts();
    }

    document.getElementById('siteBrand').addEventListener('click', () => {
      logoClicks++;
      clearTimeout(clickTimer);
      clickTimer = setTimeout(() => { logoClicks = 0; }, 1400);
      if (logoClicks >= 5) {
        logoClicks = 0;
        const pass = prompt('پاسۆردی ئەدمین بنووسە:');
        if (pass === ADMIN_PASS) {
          sessionStorage.setItem(KEYS.adminOk, '1');
          syncAdmin();
        } else if (pass !== null) {
          alert('پاسۆردەکە هەڵەیە.');
        }
      }
    });

    document.getElementById('logoutBtn').addEventListener('click', () => {
      sessionStorage.removeItem(KEYS.adminOk);
      syncAdmin();
    });

    document.getElementById('pImageFile').addEventListener('change', async (e) => {
      const f = e.target.files?.[0];
      if (!f) return;
      productImgData = await compressFile(f, 800, 0.7);
      const prev = document.getElementById('pImagePreview');
      prev.src = productImgData;
      prev.style.display = 'block';
    });

    document.getElementById('adImageFile').addEventListener('change', async (e) => {
      const f = e.target.files?.[0];
      if (!f) return;
      adImgData = await compressFile(f, 360, 0.7);
    });

    document.getElementById('headerImgFile').addEventListener('change', async (e) => {
      const f = e.target.files?.[0];
      if (!f) return;
      const img = await compressFile(f, 1200, 0.72);
      try {
        localStorage.setItem(KEYS.headerImg, img);
        applyHeaderFooterImages();
      } catch {
        alert('قەبارەی وێنەی هێدەر زۆرە.');
      }
    });

    document.getElementById('footerImgFile').addEventListener('change', async (e) => {
      const f = e.target.files?.[0];
      if (!f) return;
      const img = await compressFile(f, 1200, 0.72);
      try {
        localStorage.setItem(KEYS.footerImg, img);
        applyHeaderFooterImages();
      } catch {
        alert('قەبارەی وێنەی فۆتەر زۆرە.');
      }
    });

    document.getElementById('clearHeaderImgBtn').addEventListener('click', () => {
      localStorage.removeItem(KEYS.headerImg);
      applyHeaderFooterImages();
    });

    document.getElementById('clearFooterImgBtn').addEventListener('click', () => {
      localStorage.removeItem(KEYS.footerImg);
      applyHeaderFooterImages();
    });

    document.getElementById('addProductForm').addEventListener('submit', (e) => {
      e.preventDefault();
      if (!isAdmin()) return;
      const nextId = products.reduce((m, x) => Math.max(m, Number(x.id) || 0), 0) + 1;
      const item = {
        id: nextId,
        title: document.getElementById('pTitle').value.trim(),
        price: document.getElementById('pPrice').value.trim(),
        category: document.getElementById('pCategory').value,
        image: productImgData || document.getElementById('pImageUrl').value.trim(),
        desc: document.getElementById('pDesc').value.trim()
      };
      products.unshift(item);
      if (!saveArr(KEYS.products, products)) { products.shift(); return; }
      e.target.reset();
      productImgData = '';
      document.getElementById('pImagePreview').style.display = 'none';
      renderProducts();
    });

    document.getElementById('addAdForm').addEventListener('submit', (e) => {
      e.preventDefault();
      if (!isAdmin()) return;
      const nextId = ads.reduce((m, x) => Math.max(m, Number(x.id) || 0), 0) + 1;
      const ad = {
        id: nextId,
        text: document.getElementById('adText').value.trim(),
        link: document.getElementById('adLink').value.trim(),
        image: adImgData
      };
      ads.unshift(ad);
      if (!saveArr(KEYS.ads, ads)) { ads.shift(); return; }
      e.target.reset();
      adImgData = '';
      renderAds();
    });

    document.getElementById('inquiryForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const id = Number(document.getElementById('inqProductId').value);
      const p = products.find(x => x.id === id);
      const title = p ? p.title : 'گشتی';
      const name = document.getElementById('inqName').value.trim();
      const phone = document.getElementById('inqPhone').value.trim();
      const text = document.getElementById('inqMessage').value.trim();
      messages.unshift({ id: Date.now(), productTitle: title, name, phone, text, date: new Date().toLocaleString('ckb-IQ') });
      saveArr(KEYS.messages, messages);
      const wa = encodeURIComponent(`کاڵا: ${title}\nناو: ${name}\nمۆبایل: ${phone || 'نەنووسراوە'}\nنامە: ${text}`);
      window.open(`https://wa.me/${WHATSAPP_NUM}?text=${wa}`, '_blank');
      e.target.reset();
      document.getElementById('inquiryModal').classList.remove('open');
      if (isAdmin()) renderMessages();
    });

    document.getElementById('closeModalBtn').addEventListener('click', () => {
      document.getElementById('inquiryModal').classList.remove('open');
    });

    document.getElementById('clearMsgsBtn').addEventListener('click', () => {
      messages = [];
      saveArr(KEYS.messages, messages);
      renderMessages();
    });

    document.getElementById('copyJsonBtn').addEventListener('click', async () => {
      const payload = JSON.stringify({ products, ads }, null, 2);
      try { await navigator.clipboard.writeText(payload); alert('JSON کۆپی کرا.'); }
      catch { prompt('کۆپی بکە:', payload); }
    });

    document.getElementById('refreshWeatherBtn').addEventListener('click', loadKurdistanWeather);
    document.getElementById('searchInput').addEventListener('input', renderProducts);
    document.getElementById('categoryFilter').addEventListener('change', renderProducts);

    applyHeaderFooterImages();
    renderAds();
    renderProducts();
    loadKurdistanWeather();
    setInterval(loadKurdistanWeather, 30 * 60 * 1000);
    syncAdmin();
  </script>
</body>
</html>
