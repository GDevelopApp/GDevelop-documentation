<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BooBoo Top-Up Shop</title>
  <style>
    :root {
      --bg: #0b1220;
      --card: #111827;
      --card-2: #0f172a;
      --border: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 16px;
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
    }
    .wrap {
      max-width: 480px;
      margin: 0 auto;
    }
    .header {
      text-align: center;
      margin-bottom: 14px;
    }
    .header h1 {
      margin: 0;
      font-size: 1.35rem;
    }
    .header p {
      margin: 4px 0 0;
      font-size: 0.85rem;
      color: var(--muted);
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      margin-bottom: 14px;
    }
    .section-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--accent);
      margin-bottom: 12px;
    }
    .game-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 8px;
      margin-bottom: 12px;
    }
    .pkg-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
      margin-top: 6px;
    }
    .choice-btn {
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 8px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      text-align: center;
      transition: 0.15s ease;
    }
    .choice-btn img {
      width: 36px;
      height: 36px;
      object-fit: cover;
      border-radius: 8px;
      display: block;
      margin: 0 auto 6px;
    }
    .choice-btn.active {
      border-color: var(--accent);
      background: rgba(56, 189, 248, 0.16);
      color: #e0f2fe;
    }
    .field {
      margin-top: 12px;
    }
    label {
      display: block;
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 6px;
    }
    input {
      width: 100%;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 11px 12px;
      font-size: 0.95rem;
      outline: none;
    }
    input:focus {
      border-color: var(--accent);
    }
    .summary-box {
      margin-top: 12px;
      padding: 10px 12px;
      border-radius: 10px;
      background: var(--card-2);
      border: 1px dashed var(--border);
      font-size: 0.85rem;
      color: #cbd5e1;
      line-height: 1.5;
    }
    .copy-btn {
      width: 100%;
      margin-top: 10px;
      padding: 11px 14px;
      border: none;
      border-radius: 10px;
      background: #0284c7;
      color: #fff;
      font-size: 0.9rem;
      font-weight: 700;
      cursor: pointer;
    }
    .tg-btn {
      display: block;
      width: 100%;
      margin-top: 10px;
      padding: 11px 14px;
      border-radius: 10px;
      background: #229ed9;
      color: #fff;
      font-size: 0.92rem;
      font-weight: 700;
      text-align: center;
      text-decoration: none;
    }
    .qr-box {
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      text-align: center;
    }
    .qr-box img {
      width: 190px;
      max-width: 100%;
      border-radius: 12px;
      border: 1px solid var(--border);
      margin: 8px auto;
      display: block;
    }
    .banner-box {
      margin-top: 12px;
      border-radius: 12px;
      overflow: hidden;
      border: 1px solid var(--border);
    }
    .banner-box img {
      width: 100%;
      height: auto;
      display: block;
    }
    .note {
      font-size: 0.78rem;
      color: var(--muted);
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="header">
      <h1>💎 BooBoo Top-Up Shop</h1>
      <p>បញ្ចូលពេជ្យហ្គេមរហ័ស — Mobile Legends • Free Fire • ROS</p>
    </div>

    <div class="card">
      <div class="section-title">១. ជ្រើសរើសហ្គេម និងកញ្ចប់ពេជ្យ</div>

      <div class="game-grid" id="gameGrid">
        <button type="button" class="choice-btn game-btn active" data-game="Mobile Legends">
          <img src="IMG_0073.jpeg" alt="Mobile Legends" />
          <span>Mobile Legends</span>
        </button>
        <button type="button" class="choice-btn game-btn" data-game="Free Fire">
          <img src="IMG_0073.jpeg" alt="Free Fire" />
          <span>Free Fire</span>
        </button>
        <button type="button" class="choice-btn game-btn" data-game="ROS">
          <img src="IMG_0073.jpeg" alt="ROS" />
          <span>ROS</span>
        </button>
      </div>

      <div class="field">
        <label for="userId">User ID / Player ID *</label>
        <input type="text" id="userId" placeholder="ឧទាហរណ៍: 123456789" />
      </div>

      <div class="field" id="zoneField">
        <label for="zoneId">Zone ID / Server ID (សម្រាប់ MLBB)</label>
        <input type="text" id="zoneId" placeholder="ឧទាហរណ៍: 1234" />
      </div>

      <div class="field">
        <label>ជ្រើសរើសកញ្ចប់ពេជ្យ *</label>
        <div class="pkg-grid" id="pkgGrid">
          <button type="button" class="choice-btn pkg-btn active" data-pkg="86 Diamonds - $1.50">
            86 Diamonds — $1.50
          </button>
          <button type="button" class="choice-btn pkg-btn" data-pkg="172 Diamonds - $2.90">
            172 Diamonds — $2.90
          </button>
          <button type="button" class="choice-btn pkg-btn" data-pkg="257 Diamonds - $4.30">
            257 Diamonds — $4.30
          </button>
          <button type="button" class="choice-btn pkg-btn" data-pkg="Weekly Pass - $1.80">
            Weekly Pass — $1.80
          </button>
        </div>
      </div>

      <div class="summary-box" id="orderSummary"></div>
      <button type="button" class="copy-btn" id="copyBtn">Copy ព័ត៌មានបញ្ជាទិញ</button>
      <a class="tg-btn" href="https://t.me/your_username" target="_blank" rel="noopener noreferrer">
        ផ្ញើវិក្កយបត្រតាម Telegram
      </a>
    </div>

    <div class="card">
      <div class="section-title">២. ទូទាត់ប្រាក់ (Payment QR)</div>
      <div class="qr-box">
        <div>ស្កេនដើម្បីទូទាត់ (Scan to Pay)</div>
        <img src="IMG_0063.jpeg" alt="Payment QR" />
        <div class="note">សូមស្កេន QR Code ដើម្បីទូទាត់ប្រាក់ រួចផ្ញើវិក្កយបត្រ និងព័ត៌មានដែល Copy ចូលទៅ Telegram</div>
      </div>

      <div class="banner-box">
        <img src="IMG_0048.jpeg" alt="BooBoo Top-Up Shop Banner" />
      </div>
    </div>
  </div>

  <script>
    let selectedGame = 'Mobile Legends';
    let selectedPkg = '86 Diamonds - $1.50';

    const userIdInput = document.getElementById('userId');
    const zoneIdInput = document.getElementById('zoneId');
    const summaryBox = document.getElementById('orderSummary');
    const copyBtn = document.getElementById('copyBtn');

    function getOrderText() {
      const uid = userIdInput.value.trim() || '(មិនទាន់បំពេញ)';
      const zid = zoneIdInput.value.trim() || '-';
      return `ហ្គេម: ${selectedGame}\nកញ្ចប់: ${selectedPkg}\nUser ID: ${uid}\nZone ID: ${zid}`;
    }

    function updateSummary() {
      summaryBox.innerHTML = getOrderText().replace(/\n/g, '<br>');
    }

    document.querySelectorAll('.game-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.game-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        selectedGame = btn.dataset.game;
        updateSummary();
      });
    });

    document.querySelectorAll('.pkg-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.pkg-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        selectedPkg = btn.dataset.pkg;
        updateSummary();
      });
    });

    userIdInput.addEventListener('input', updateSummary);
    zoneIdInput.addEventListener('input', updateSummary);

    copyBtn.addEventListener('click', async () => {
      const text = getOrderText();
      try {
        await navigator.clipboard.writeText(text);
        copyBtn.textContent = 'បាន Copy រួចរាល់!';
        setTimeout(() => {
          copyBtn.textContent = 'Copy ព័ត៌មានបញ្ជាទិញ';
        }, 1800);
      } catch (e) {
        alert('សូម Copy ដោយដៃ:\n\n' + text);
      }
    });

    updateSummary();
  </script>
</body>
</html>
