# Axol
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>AXOL TRADE — AI Solana Meme Sniper</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css"/>

  <style>
    body {
      background: radial-gradient(circle at top, #180026, #000000 60%);
      overflow-x: hidden;
      font-family: 'Inter', system-ui, sans-serif;
    }
    .glass { background: rgba(15, 15, 25, 0.85); backdrop-filter: blur(16px); border: 1px solid rgba(255,255,255,0.08); }
    .glow { box-shadow: 0 0 30px rgba(236, 72, 153, 0.4); }
    .neon-text { background: linear-gradient(to right, #ff00aa, #00e5ff); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    .btn-neon { background: linear-gradient(to right, #ff00aa, #00e5ff); transition: all 0.3s ease; }
    .btn-neon:hover { transform: scale(1.05) translateY(-2px); box-shadow: 0 0 30px rgba(0, 229, 255, 0.7); }

    .ticker { overflow: hidden; white-space: nowrap; background: rgba(0,0,0,0.8); border-top: 1px solid #ff00aa30; border-bottom: 1px solid #ff00aa30; }
    .ticker-content { display: inline-flex; animation: ticker-slide 40s linear infinite; }
    @keyframes ticker-slide { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }
  </style>
</head>

<body class="text-white min-h-screen p-6">

  <!-- TICKER -->
  <div class="ticker py-3 fixed top-0 left-0 right-0 z-50">
    <div class="ticker-content flex items-center gap-12 text-sm font-mono" id="ticker"></div>
  </div>

  <div class="max-w-7xl mx-auto pt-14">

    <!-- HEADER -->
    <div class="flex flex-col lg:flex-row justify-between items-center gap-6 mb-12">
      <div class="flex items-center gap-6">
        <img src="https://i.imgur.com/4Q1bJ6D.png" class="w-28 h-28 rounded-2xl glow border border-pink-500/50" alt="Axol"/>
        <div>
          <h1 class="text-7xl font-black tracking-tighter neon-text">AXOL TRADE</h1>
          <p class="text-cyan-400 text-xl font-bold">AI SOLANA MEME SNIPER</p>
        </div>
      </div>

      <div class="flex gap-4">
        <button id="connectWallet" class="btn-neon text-black font-black px-8 py-4 rounded-3xl text-lg flex items-center gap-3">
          <i class="fa-brands fa-phantom"></i> CONNECT PHANTOM
        </button>
        <button class="bg-emerald-500 hover:bg-emerald-400 text-black font-black px-8 py-4 rounded-3xl text-lg flex items-center gap-2">
          <span class="w-3 h-3 bg-white rounded-full animate-pulse"></span> BOT LIVE
        </button>
      </div>
    </div>

    <!-- HERO -->
    <div class="relative overflow-hidden rounded-3xl p-12 lg:p-20 glow border border-pink-500/30 mb-12 bg-gradient-to-br from-pink-500/10 via-transparent to-cyan-500/10">
      <div class="relative z-10 max-w-3xl">
        <h2 class="text-6xl lg:text-7xl font-black leading-none neon-text">
          NO FEAR.<br>NO RUGS.<br>ONLY AXOL.
        </h2>
        <p class="text-zinc-300 text-2xl mt-8">
          AI Sniper Solana paling kuat.<br>
          Deteksi hype otomatis • Anti Rug • Trading otomatis
        </p>
        <div class="flex flex-wrap gap-5 mt-10">
          <button onclick="alert('🚀 Sniping Mode AKTIF!')" class="btn-neon text-black font-black px-12 py-6 rounded-3xl text-2xl">
            START SNIPING SEKARANG
          </button>
        </div>
      </div>
    </div>

    <!-- STATS -->
    <div class="grid grid-cols-1 md:grid-cols-4 gap-5 mb-12">
      <div class="glass rounded-3xl p-7 glow text-center">
        <p class="text-zinc-400">Saldo Wallet</p>
        <h2 id="walletBalance" class="text-4xl font-black mt-2">0.00 SOL</h2>
      </div>
      <div class="glass rounded-3xl p-7 glow text-center">
        <p class="text-zinc-400">Profit Hari Ini</p>
        <h2 class="text-4xl font-black mt-2 text-green-400">+382%</h2>
      </div>
      <div class="glass rounded-3xl p-7 glow text-center">
        <p class="text-zinc-400">Trade Hari Ini</p>
        <h2 class="text-4xl font-black mt-2">42</h2>
      </div>
      <div class="glass rounded-3xl p-7 glow text-center">
        <p class="text-zinc-400">Win Rate</p>
        <h2 class="text-4xl font-black mt-2 text-green-400">87%</h2>
      </div>
    </div>

    <!-- TRENDING -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <div class="lg:col-span-2 glass rounded-3xl p-6 glow">
        <div class="flex justify-between mb-6">
          <h2 class="text-3xl font-black">Trending Meme Coins</h2>
          <div class="bg-green-500/20 text-green-400 px-5 py-2 rounded-full text-sm font-bold">LIVE SCANNER</div>
        </div>
        <div id="trendingCoins" class="space-y-5"></div>
      </div>

      <!-- RIGHT SIDE -->
      <div class="glass rounded-3xl p-6 glow">
        <h2 class="text-3xl font-black mb-6">AXOL SNIPER</h2>
        <div class="space-y-4">
          <div class="bg-black/50 rounded-2xl p-5 border border-cyan-400/30"><p class="text-cyan-400 font-bold">⚡ Ultra Fast Sniper</p></div>
          <div class="bg-black/50 rounded-2xl p-5 border border-green-400/30"><p class="text-green-400 font-bold">🛡️ Anti Rug Protection</p></div>
          <div class="bg-black/50 rounded-2xl p-5 border border-pink-400/30"><p class="text-pink-400 font-bold">🔥 AI Hype Detection</p></div>
          <div class="bg-black/50 rounded-2xl p-5 border border-yellow-400/30"><p class="text-yellow-400 font-bold">🎯 Smart Wallet Tracking</p></div>
        </div>
      </div>
    </div>

    <!-- AI SECTION -->
    <div class="glass rounded-3xl p-8 glow mt-8">
      <h2 class="text-3xl font-black mb-6">AI HYPE ENGINE</h2>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
        <div class="bg-black/40 border border-pink-500/30 rounded-2xl p-6"><p class="text-zinc-400">Trending Narrative</p><h3 class="text-4xl font-black neon-text mt-3">AI MEMES</h3></div>
        <div class="bg-black/40 border border-cyan-500/30 rounded-2xl p-6"><p class="text-zinc-400">Twitter Mentions</p><h3 class="text-4xl font-black text-cyan-400 mt-3">+12,480</h3></div>
        <div class="bg-black/40 border border-green-500/30 rounded-2xl p-6"><p class="text-zinc-400">Smart Wallet Buys</p><h3 class="text-4xl font-black text-green-400 mt-3">42 Wallets</h3></div>
      </div>
    </div>

  </div>

  <script>
    // Ticker
    let coins = [
      { name: "DOGWIF", price: 0.00042, change: 342 },
      { name: "BONKAI", price: 0.00112, change: 812 },
      { name: "PEPEX", price: 0.000089, change: 1290 },
      { name: "AXOL", price: 0.0047, change: 245 }
    ];

    function updateTicker() {
      const el = document.getElementById("ticker");
      el.innerHTML = "";
      [...coins, ...coins].forEach(c => {
        const d = document.createElement("div");
        d.className = "flex items-center gap-8 px-8";
        d.innerHTML = `<span class="font-bold text-pink-400">${c.name}</span><span class="font-mono">$${c.price.toFixed(5)}</span><span class="${c.change>0?'text-green-400':'text-red-400'} font-bold">${c.change>0?'▲':'▼'} ${Math.abs(c.change)}%</span>`;
        el.appendChild(d);
      });
    }

    setInterval(() => {
      coins.forEach(c => {
        c.price = parseFloat((c.price * (1 + (Math.random() * 0.12 - 0.06))).toFixed(5));
        c.change = Math.floor(Math.random() * 1400 - 300);
      });
      updateTicker();
    }, 2200);

    // Trending Coins
    const trending = [
      {name:"DOGWIF", vol:"2.1M", holders:"4210", price:"0.00042", change:"+342%"},
      {name:"BONKAI", vol:"6.7M", holders:"8903", price:"0.00112", change:"+812%"},
      {name:"PEPEX", vol:"12.4M", holders:"12420", price:"0.000089", change:"+1290%"}
    ];

    document.getElementById("trendingCoins").innerHTML = trending.map(c => `
      <div class="bg-black/40 border border-pink-500/20 rounded-2xl p-5 flex flex-col md:flex-row justify-between items-center gap-4 hover:-translate-y-1 transition">
        <div>
          <h3 class="text-3xl font-black">${c.name}</h3>
          <p class="text-zinc-400">Volume $${c.vol} • Holders ${c.holders}</p>
        </div>
        <div class="flex items-center gap-8">
          <div class="text-center"><p class="text-xs text-zinc-400">PRICE</p><p class="font-bold">$${c.price}</p></div>
          <div class="text-center"><p class="text-xs text-zinc-400">24H</p><p class="text-green-400 font-black text-xl">${c.change}</p></div>
          <button onclick="alert('Membeli ${c.name}... 🚀')" class="btn-neon text-black font-black px-8 py-3 rounded-2xl">BUY</button>
        </div>
      </div>
    `).join('');

    // Connect Wallet
    document.getElementById("connectWallet").addEventListener("click", () => {
      alert("✅ Phantom Wallet Terhubung!\n\n(Website Demo)");
      document.getElementById("walletBalance").textContent = "42.69 SOL";
    });

    window.onload = updateTicker;
  </script>
</body>
</html>
