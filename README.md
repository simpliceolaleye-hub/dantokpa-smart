# dantokpa-smart
DantokpaSmart AI - plateforme d'analyse prédictive du marché Dantokpa
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DantokpaSmart AI — Plateforme d'Analyse Prédictive & 11 Animations</title>
  <style>
    :root {
      --bg-dark: #070b19;
      --card-bg: #10182f;
      --card-border: rgba(255, 255, 255, 0.09);
      --text-main: #f4f7ff;
      --text-muted: #9eb0d8;
      --cyan: #00f5d4;
      --pink: #ff007f;
      --gold: #ffd166;
      --blue: #00bbf9;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
    }

    body {
      background: radial-gradient(circle at 15% 10%, #192652 0%, var(--bg-dark) 55%, #040711 100%);
      color: var(--text-main);
      min-height: 100vh;
      padding: 20px;
    }

    /* ================= KEYFRAMES DES ANIMATIONS ================= */
    @keyframes rainbowCycle {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    @keyframes logoPulse {
      0%, 100% { transform: scale(1) rotate(0deg); box-shadow: 0 0 18px rgba(0, 245, 212, 0.6); }
      50% { transform: scale(1.08) rotate(3deg); box-shadow: 0 0 34px rgba(255, 0, 127, 0.9); }
    }

    @keyframes productFloat {
      0%, 100% { transform: translateY(0px) scale(1); }
      50% { transform: translateY(-7px) scale(1.07); }
    }

    @keyframes badgeBlink {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.78; transform: scale(1.06); }
    }

    @keyframes heatGlow {
      0%, 100% { filter: brightness(1); transform: scale(1); }
      50% { filter: brightness(1.38); transform: scale(1.02); }
    }

    @keyframes ringRotate {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    @keyframes radarPing {
      0% { transform: scale(0.35); opacity: 0.95; }
      100% { transform: scale(1.65); opacity: 0; }
    }

    @keyframes botHover {
      0%, 100% { transform: translateY(0) rotate(-4deg); }
      50% { transform: translateY(-6px) rotate(4deg); }
    }

    /* ================= ANIMATION 1 : BANNIÈRE & LOGO ================= */
    header {
      max-width: 1360px;
      margin: 0 auto 22px;
      padding: 22px 26px;
      border-radius: 20px;
      background: linear-gradient(125deg, #ff007f, #ff8c00, #ffd166, #00f5d4, #00bbf9, #8338ec, #ff007f);
      background-size: 350% 350%;
      animation: rainbowCycle 9s ease infinite;
      box-shadow: 0 14px 40px rgba(0, 0, 0, 0.5);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 18px;
    }

    .brand-box {
      display: flex;
      align-items: center;
      gap: 16px;
      background: rgba(7, 11, 25, 0.86);
      padding: 12px 20px;
      border-radius: 16px;
      backdrop-filter: blur(8px);
    }

    .logo-emblem {
      width: 56px;
      height: 56px;
      border-radius: 16px;
      background: linear-gradient(135deg, var(--cyan), var(--pink));
      display: grid;
      place-items: center;
      font-weight: 900;
      font-size: 1.35rem;
      color: #fff;
      animation: logoPulse 2.5s infinite ease-in-out;
    }

    .controls-panel {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 14px;
      background: rgba(7, 11, 25, 0.88);
      padding: 14px 20px;
      border-radius: 16px;
    }

    .control-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
      font-size: 0.82rem;
      color: var(--text-muted);
    }

    select, input[type="range"] {
      accent-color: var(--cyan);
      cursor: pointer;
    }

    select {
      background: #131d3b;
      color: var(--text-main);
      border: 1px solid rgba(255,255,255,0.18);
      padding: 7px 12px;
      border-radius: 8px;
      font-weight: 600;
    }

    .btn-primary {
      background: linear-gradient(90deg, var(--cyan), var(--blue));
      color: #040914;
      border: none;
      padding: 11px 18px;
      border-radius: 11px;
      font-weight: 800;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .btn-primary:hover {
      transform: translateY(-2px) scale(1.03);
      box-shadow: 0 6px 20px rgba(0, 245, 212, 0.45);
    }

    /* ================= LAYOUT PRINCIPAL ================= */
    .container {
      max-width: 1360px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 18px;
      padding: 18px;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.35);
      position: relative;
      overflow: hidden;
    }

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      gap: 8px;
    }

    .card-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--cyan);
    }

    .anim-tag {
      background: rgba(0, 245, 212, 0.14);
      border: 1px solid rgba(0, 245, 212, 0.35);
      color: var(--cyan);
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
      white-space: nowrap;
    }

    /* ================= ANIMATION 2 : GALERIE PRODUITS ANIMÉS ================= */
    .products-strip {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
      gap: 12px;
    }

    .product-tile {
      background: linear-gradient(160deg, #162244, #0c1328);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 14px;
      padding: 14px 12px;
      text-align: center;
      transition: transform 0.25s, border-color 0.25s;
    }

    .product-tile:hover {
      transform: translateY(-4px);
      border-color: var(--cyan);
    }

    .product-svg {
      width: 56px;
      height: 56px;
      margin: 0 auto 8px;
      display: block;
      animation: productFloat 2.6s infinite ease-in-out;
    }

    .product-tile:nth-child(2) .product-svg { animation-delay: 0.3s; }
    .product-tile:nth-child(3) .product-svg { animation-delay: 0.6s; }
    .product-tile:nth-child(4) .product-svg { animation-delay: 0.9s; }
    .product-tile:nth-child(5) .product-svg { animation-delay: 1.2s; }
    .product-tile:nth-child(6) .product-svg { animation-delay: 1.5s; }

    .discount-pill {
      display: inline-block;
      margin-top: 6px;
      padding: 2px 9px;
      border-radius: 999px;
      background: rgba(255, 0, 127, 0.22);
      color: #ff66b2;
      font-size: 0.75rem;
      font-weight: 700;
      animation: badgeBlink 2s infinite;
    }

    /* ================= GRILLE DES GRAPHIQUES & WIDGETS ================= */
    .dashboard-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 18px;
    }

    canvas.viz-canvas {
      width: 100%;
      height: 185px;
      display: block;
      border-radius: 12px;
      background: #090f21;
      border: 1px solid rgba(255,255,255,0.05);
    }

    /* ANIMATION 4 : CARTE THERMIQUE */
    .heatmap-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }

    .heat-zone {
      padding: 16px 8px;
      border-radius: 12px;
      text-align: center;
      font-weight: 700;
      font-size: 0.84rem;
      border: 1px solid rgba(255,255,255,0.1);
      animation: heatGlow 2.4s infinite ease-in-out;
    }

    /* ANIMATION 6 : COMPTEUR PANIER */
    .counter-display {
      text-align: center;
      padding: 20px 10px;
    }

    .counter-number {
      font-size: 2.35rem;
      font-weight: 900;
      color: var(--cyan);
      text-shadow: 0 0 18px rgba(0, 245, 212, 0.55);
    }

    /* ANIMATIONS 8 & 9 : JAUGE & SCORE ROTATIF */
    .dual-metrics {
      display: flex;
      justify-content: space-around;
      align-items: center;
      padding: 10px 0;
    }

    .score-orbit {
      width: 116px;
      height: 116px;
      border-radius: 50%;
      border: 6px dashed var(--pink);
      border-top-color: var(--cyan);
      display: grid;
      place-items: center;
      animation: ringRotate 8s linear infinite;
    }

    .score-core {
      animation: ringRotate 8s linear infinite reverse;
      text-align: center;
    }

    /* ANIMATION 10 : RADAR MÉTÉO */
    .radar-stage {
      height: 165px;
      display: grid;
      place-items: center;
      position: relative;
    }

    .radar-ring {
      position: absolute;
      width: 95px;
      height: 95px;
      border-radius: 50%;
      border: 2px solid var(--blue);
      animation: radarPing 2.6s infinite ease-out;
    }

    .radar-ring:nth-child(2) { animation-delay: 1.3s; }

    /* ANIMATION 11 : BARRE DE PROGRESSION & RAPPORT IA */
    .budget-bar-bg {
      width: 100%;
      height: 24px;
      background: #080d1d;
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid rgba(255, 255, 255, 0.14);
      margin: 14px 0;
    }

    .budget-bar-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #00f5d4, #ffd166, #ff007f);
      background-size: 200% 200%;
      animation: rainbowCycle 3s linear infinite;
      transition: width 0.65s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .ia-section {
      grid-column: 1 / -1;
    }

    .ia-bot-avatar {
      font-size: 1.8rem;
      display: inline-block;
      animation: botHover 2s infinite ease-in-out;
    }

    .ia-console {
      background: #080d1d;
      border-left: 4px solid var(--cyan);
      border-radius: 12px;
      padding: 16px;
      margin-top: 10px;
      line-height: 1.65;
      color: #e6eeff;
      white-space: pre-line;
      min-height: 115px;
      font-size: 0.94rem;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 12px;
      font-size: 0.86rem;
    }

    th, td {
      padding: 10px 12px;
      text-align: left;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }

    th {
      color: var(--gold);
      background: rgba(255, 255, 255, 0.03);
    }
  </style>
</head>
<body>

  <!-- ANIMATION #1 : BANNIÈRE ARC-EN-CIEL & LOGO PULSANT -->
  <header>
    <div class="brand-box">
      <div class="logo-emblem">DS</div>
      <div>
        <h1 style="font-size:1.32rem;">DantokpaSmart AI <span class="anim-tag">Anim #1</span></h1>
        <p style="font-size:0.84rem; color:var(--text-muted);">Intelligence Artificielle, Analyse Prédictive & 11 Visualisations Animées</p>
      </div>
    </div>

    <div class="controls-panel">
      <div class="control-group">
        <label for="budget">Budget : <strong id="budget-val" style="color:var(--cyan);">6500</strong> FCFA</label>
        <input type="range" id="budget" min="1500" max="15000" step="250" value="6500" />
      </div>

      <div class="control-group">
        <label for="moment">Créneau horaire</label>
        <select id="moment">
          <option value="soir" selected>Fin de journée (17h - 19h)</option>
          <option value="matin">Matin (07h - 10h)</option>
        </select>
      </div>

      <div class="control-group">
        <label for="profil">Profil acheteur</label>
        <select id="profil">
          <option value="menage">Ménage / Consommation</option>
          <option value="commercant">Revendeur / Stockage</option>
        </select>
      </div>

      <button class="btn-primary" onclick="executerSimulation()">Recalculer & Animer</button>
    </div>
  </header>

  <div class="container">

    <!-- ANIMATION #2 : GALERIE DES 6 IMAGES VECTORIELLES ANIMÉES -->
    <section class="card">
      <div class="card-header">
        <span class="card-title">Produits Phares Observés au Marché Dantokpa (Visuels Animés)</span>
        <span class="anim-tag">Anim #2 — 6 Images SVG Animées</span>
      </div>
      <div class="products-strip" id="products-gallery"></div>
    </section>

    <!-- GRILLE DES ANIMATIONS #3 À #11 -->
    <section class="dashboard-grid">

      <!-- ANIMATION #3 : GRAPHIQUE EN BARRES MATIN VS SOIR -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Comparateur Prix Matin vs Soir</span>
          <span class="anim-tag">Anim #3 — Barres Canvas</span>
        </div>
        <canvas id="barCanvas" class="viz-canvas"></canvas>
      </div>

      <!-- ANIMATION #4 : CARTE THERMIQUE SECTORIELLE -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Carte Thermique des Secteurs</span>
          <span class="anim-tag">Anim #4 — Heatmap</span>
        </div>
        <div class="heatmap-grid" id="heatmap-grid"></div>
      </div>

      <!-- ANIMATION #5 : COURBE DE TENDANCE 24H -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Modèle Prédictif des Prix (Cycle 24h)</span>
          <span class="anim-tag">Anim #5 — Courbe Live</span>
        </div>
        <canvas id="curveCanvas" class="viz-canvas"></canvas>
      </div>

      <!-- ANIMATION #6 : COMPTEUR DE PANIER OPTIMISÉ -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Coût Total du Panier Optimisé</span>
          <span class="anim-tag">Anim #6 — Compteur</span>
        </div>
        <div class="counter-display">
          <div class="counter-number" id="animated-total">0 FCFA</div>
          <p id="basket-summary" style="color:var(--text-muted); margin-top:8px; font-size:0.88rem;"></p>
        </div>
      </div>

      <!-- ANIMATION #7 : FLUX D'APPROVISIONNEMENT LOGISTIQUE -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Flux d'Approvisionnement vers Cotonou</span>
          <span class="anim-tag">Anim #7 — Particules</span>
        </div>
        <canvas id="flowCanvas" class="viz-canvas"></canvas>
      </div>

      <!-- ANIMATIONS #8 & #9 : JAUGE DEMANDE & SCORE OPPORTUNITÉ -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Indice Demande & Score IA</span>
          <span class="anim-tag">Anim #8 & #9 — Jauge + Anneau</span>
        </div>
        <div class="dual-metrics">
          <canvas id="gaugeCanvas" width="135" height="130"></canvas>
          <div class="score-orbit">
            <div class="score-core">
              <div style="font-size:1.35rem; font-weight:900; color:var(--gold);" id="opportunity-score">94/100</div>
              <div style="font-size:0.7rem; color:var(--text-muted);">SCORE IA</div>
            </div>
          </div>
        </div>
      </div>

      <!-- ANIMATION #10 : RADAR MÉTÉO & PÉRISSABILITÉ -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Radar Météo & Indice Périssabilité</span>
          <span class="anim-tag">Anim #10 — Onde Radar</span>
        </div>
        <div class="radar-stage">
          <div class="radar-ring"></div>
          <div class="radar-ring"></div>
          <div style="text-align:center; z-index:2;">
            <div style="font-size:1.6rem; font-weight:800;">☀️ 31°C Cotonou</div>
            <div style="font-size:0.8rem; color:var(--cyan); margin-top:4px;">Forte décote soir sur produits frais</div>
          </div>
        </div>
      </div>

      <!-- ANIMATION #11 (PARTIE A) : JAUGE DE BUDGET -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Taux d'Utilisation du Budget</span>
          <span class="anim-tag">Anim #11A — Barre Flux</span>
        </div>
        <div class="budget-bar-bg">
          <div class="budget-bar-fill" id="budget-progress"></div>
        </div>
        <p id="budget-details" style="font-size:0.86rem; color:var(--text-muted);"></p>
      </div>

      <!-- ANIMATION #11 (PARTIE B) : RAPPORT IA GÉNÉRATIVE & TABLEAU -->
      <div class="card ia-section">
        <div class="card-header">
          <div style="display:flex; align-items:center; gap:10px;">
            <span class="ia-bot-avatar">🤖</span>
            <span class="card-title">Synthèse Décisionnelle & Recommandations IA</span>
          </div>
          <span class="anim-tag">Anim #11B — Génération Live</span>
        </div>
        <div class="ia-console" id="ia-report"></div>

        <table>
          <thead>
            <tr>
              <th>Produit sélectionné</th>
              <th>Unité</th>
              <th>Prix Matin</th>
              <th>Prix Soir</th>
              <th>Économie</th>
              <th>Score IA</th>
            </tr>
          </thead>
          <tbody id="basket-table"></tbody>
        </table>
      </div>

    </section>
  </div>

  <script>
    // Base de données structurée des produits du marché de Dantokpa
    const catalogue = [
      {
        nom: "Ananas Pain de Sucre",
        unite: "Pièce",
        matin: 350,
        soir: 250,
        demande: 93,
        perissabilite: 85,
        svg: `<svg class="product-svg" viewBox="0 0 64 64"><path d="M32 6 L26 20 L38 20 Z" fill="#00f5d4"/><path d="M24 10 L22 22 L30 20 Z" fill="#00bbf9"/><path d="M40 10 L42 22 L34 20 Z" fill="#00bbf9"/><ellipse cx="32" cy="40" rx="14" ry="18" fill="#ffd166"/><path d="M22 34 L42 46 M42 34 L22 46" stroke="#e09f3e" stroke-width="2"/></svg>`
      },
      {
        nom: "Tomate Fraîche",
        unite: "Mesure",
        matin: 800,
        soir: 500,
        demande: 97,
        perissabilite: 95,
        svg: `<svg class="product-svg" viewBox="0 0 64 64"><circle cx="32" cy="36" r="18" fill="#ff0055"/><path d="M32 16 L26 24 L32 21 L38 24 Z" fill="#00f5d4"/><circle cx="26" cy="30" r="3" fill="rgba(255,255,255,0.45)"/></svg>`
      },
      {
        nom: "Avocat Local",
        unite: "Tas (4)",
        matin: 1000,
        soir: 700,
        demande: 84,
        perissabilite: 90,
        svg: `<svg class="product-svg" viewBox="0 0 64 64"><path d="M32 10 C20 10 16 30 16 42 C16 52 23 56 32 56 C41 56 48 52 48 42 C48 30 44 10 32 10 Z" fill="#2ec4b6"/><circle cx="32" cy="41" r="8" fill="#7f4f24"/></svg>`
      },
      {
        nom: "Igname Laboco",
        unite: "Tas (3)",
        matin: 2500,
        soir: 2100,
        demande: 89,
        perissabilite: 40,
        svg: `<svg class="product-svg" viewBox="0 0 64 64"><rect x="14" y="22" width="36" height="20" rx="10" transform="rotate(-18 32 32)" fill="#b07d62"/><circle cx="25" cy="32" r="2" fill="#582f0e"/><circle cx="38" cy="29" r="2" fill="#582f0e"/></svg>`
      },
      {
        nom: "Gari Sohoui",
        unite: "Mesure (kg)",
        matin: 600,
        soir: 550,
        demande: 96,
        perissabilite: 20,
        svg: `<svg class="product-svg" viewBox="0 0 64 64"><path d="M14 28 H50 L44 50 H20 Z" fill="#00bbf9"/><path d="M16 28 Q32 14 48 28 Z" fill="#ffd166"/></svg>`
      },
      {
        nom: "Huile Rouge Zomi",
        unite: "Litre",
        matin: 1400,
        soir: 1350,
        demande: 86,
        perissabilite: 25,
        svg: `<svg class="product-svg" viewBox="0 0 64 64"><rect x="22" y="22" width="20" height="32" rx="6" fill="#ff5400"/><rect x="27" y="12" width="10" height="10" rx="2" fill="#ffd166"/></svg>`
      }
    ];

    // Calcul mathématique des scores pondérés
    catalogue.forEach(item => {
      item.ecoPct = Math.round(((item.matin - item.soir) / item.matin) * 100);
      item.scoreIA = Math.round(0.55 * (item.ecoPct * 2.2) + 0.30 * item.demande + 0.15 * item.perissabilite);
      if (item.scoreIA > 99) item.scoreIA = 99;
    });

    // Injection Anim #2 : Galerie produits SVG animés
    document.getElementById("products-gallery").innerHTML = catalogue.map(p => `
      <div class="product-tile">
        ${p.svg}
        <div style="font-weight:700; font-size:0.88rem;">${p.nom}</div>
        <div style="font-size:0.78rem; color:var(--text-muted); margin-top:3px;">Matin: ${p.matin} F | Soir: ${p.soir} F</div>
        <span class="discount-pill">-${p.ecoPct}% le soir</span>
      </div>
    `).join("");

    // Injection Anim #4 : Carte thermique
    const zones = [
      { nom: "Zone Fruits", delta: "-29%", bg: "rgba(0, 245, 212, 0.24)" },
      { nom: "Zone Maraîchage", delta: "-38%", bg: "rgba(255, 0, 127, 0.28)" },
      { nom: "Zone Tubercules", delta: "-16%", bg: "rgba(0, 187, 249, 0.24)" },
      { nom: "Zone Céréales", delta: "-8%", bg: "rgba(255, 209, 102, 0.24)" },
      { nom: "Zone Huiles", delta: "-4%", bg: "rgba(131, 56, 236, 0.24)" },
      { nom: "Zone Vivriers", delta: "-21%", bg: "rgba(58, 134, 255, 0.24)" }
    ];
    document.getElementById("heatmap-grid").innerHTML = zones.map(z => `
      <div class="heat-zone" style="background:${z.bg};">
        <div>${z.nom}</div>
        <div style="color:var(--cyan); font-size:1rem; margin-top:4px;">${z.delta}</div>
      </div>
    `).join("");

    // Anim #3 : Barres comparatives Matin vs Soir
    const barCtx = document.getElementById("barCanvas").getContext("2d");
    let barTick = 0;
    function drawBars() {
      barTick += 0.045;
      const w = barCtx.canvas.width = barCtx.canvas.offsetWidth;
      const h = barCtx.canvas.height = 185;
      barCtx.clearRect(0, 0, w, h);
      const colW = w / catalogue.length;

      catalogue.forEach((p, idx) => {
        const pulse = Math.sin(barTick + idx * 0.8) * 4;
        const hMatin = (p.matin / 2600) * (h - 42) + pulse;
        const hSoir = (p.soir / 2600) * (h - 42) - pulse;

        barCtx.fillStyle = "#00bbf9";
        barCtx.fillRect(idx * colW + 10, h - hMatin - 22, 13, hMatin);

        barCtx.fillStyle = "#00f5d4";
        barCtx.fillRect(idx * colW + 26, h - hSoir - 22, 13, hSoir);

        barCtx.fillStyle = "#cbd5e1";
        barCtx.font = "10px sans-serif";
        barCtx.fillText(p.nom.split(" ")[0], idx * colW + 8, h - 6);
      });
      requestAnimationFrame(drawBars);
    }
    drawBars();

    // Anim #5 : Courbe prédictive 24h
    const curveCtx = document.getElementById("curveCanvas").getContext("2d");
    let curvePhase = 0;
    function drawCurve() {
      curvePhase += 0.05;
      const w = curveCtx.canvas.width = curveCtx.canvas.offsetWidth;
      const h = curveCtx.canvas.height = 185;
      curveCtx.clearRect(0, 0, w, h);

      curveCtx.beginPath();
      curveCtx.strokeStyle = "#ff007f";
      curveCtx.lineWidth = 3;
      for (let x = 0; x <= w; x += 5) {
        const y = h / 2 + Math.sin(x * 0.028 + curvePhase) * 38 + Math.cos(x * 0.012) * 14;
        if (x === 0) curveCtx.moveTo(x, y);
        else curveCtx.lineTo(x, y);
      }
      curveCtx.stroke();
      requestAnimationFrame(drawCurve);
    }
    drawCurve();

    // Anim #7 : Flux logistique particulaire
    const flowCtx = document.getElementById("flowCanvas").getContext("2d");
    const nodes = Array.from({ length: 24 }, (_, i) => ({
      x: (i * 31) % 300,
      lane: i % 3,
      speed: 1.3 + (i % 4) * 0.45
    }));
    function drawFlow() {
      const w = flowCtx.canvas.width = flowCtx.canvas.offsetWidth;
      const h = flowCtx.canvas.height = 185;
      flowCtx.fillStyle = "rgba(9, 15, 33, 0.32)";
      flowCtx.fillRect(0, 0, w, h);

      nodes.forEach(n => {
        n.x = (n.x + n.speed) % w;
        const baseY = 42 + n.lane * 48 + Math.sin(n.x * 0.035) * 9;
        flowCtx.beginPath();
        flowCtx.arc(n.x, baseY, 4, 0, Math.PI * 2);
        flowCtx.fillStyle = n.lane === 0 ? "#00f5d4" : n.lane === 1 ? "#ffd166" : "#ff007f";
        flowCtx.fill();
      });
      requestAnimationFrame(drawFlow);
    }
    drawFlow();

    // Anim #8 : Jauge circulaire demande
    const gaugeCtx = document.getElementById("gaugeCanvas").getContext("2d");
    let gPulse = 0;
    function drawGauge() {
      gPulse += 0.04;
      gaugeCtx.clearRect(0, 0, 135, 130);
      const val = 0.89 + Math.sin(gPulse) * 0.05;

      gaugeCtx.beginPath();
      gaugeCtx.arc(67, 68, 48, Math.PI * 0.75, Math.PI * 2.25);
      gaugeCtx.strokeStyle = "#1c2747";
      gaugeCtx.lineWidth = 11;
      gaugeCtx.stroke();

      gaugeCtx.beginPath();
      gaugeCtx.arc(67, 68, 48, Math.PI * 0.75, Math.PI * 0.75 + val * Math.PI * 1.5);
      gaugeCtx.strokeStyle = "#00f5d4";
      gaugeCtx.lineWidth = 11;
      gaugeCtx.stroke();

      gaugeCtx.fillStyle = "#ffffff";
      gaugeCtx.font = "bold 15px sans-serif";
      gaugeCtx.fillText(Math.round(val * 100) + "%", 50, 73);
      requestAnimationFrame(drawGauge);
    }
    drawGauge();

    // Algorithme d'optimisation & Animations #6, #9, #11
    let typeInterval;
    function executerSimulation() {
      const budget = Number(document.getElementById("budget").value);
      const moment = document.getElementById("moment").value;
      const profil = document.getElementById("profil").value;
      document.getElementById("budget-val").textContent = budget;

      // Tri algorithmique selon le score IA
      const sorted = [...catalogue].sort((a, b) => b.scoreIA - a.scoreIA);
      let depense = 0;
      let economieTotale = 0;
      const selection = [];

      // Permet plusieurs tours si le budget est élevé
      let ajout = true;
      while (ajout) {
        ajout = false;
        for (const item of sorted) {
          const prixActuel = moment === "soir" ? item.soir : item.matin;
          if (depense + prixActuel <= budget) {
            selection.push({ ...item, prixRetenu: prixActuel });
            depense += prixActuel;
            economieTotale += (item.matin - prixActuel);
            ajout = true;
          }
        }
      }

      // Anim #6 : Compteur animé
      let currentVal = 0;
      const increment = Math.max(40, Math.ceil(depense / 24));
      const countTimer = setInterval(() => {
        currentVal += increment;
        if (currentVal >= depense) {
          currentVal = depense;
          clearInterval(countTimer);
        }
        document.getElementById("animated-total").textContent = currentVal + " FCFA";
      }, 22);

      document.getElementById("basket-summary").textContent =
        `${selection.length} articles optimisés • Créneau : ${moment.toUpperCase()}`;

      // Anim #9 : Mise à jour Score IA
      const avgScore = selection.length
        ? Math.round(selection.reduce((acc, s) => acc + s.scoreIA, 0) / selection.length)
        : 80;
      document.getElementById("opportunity-score").textContent = avgScore + "/100";

      // Anim #11A : Barre de budget
      const ratio = Math.min(100, Math.round((depense / budget) * 100));
      document.getElementById("budget-progress").style.width = ratio + "%";
      document.getElementById("budget-details").textContent =
        `Engagé : ${depense} FCFA (${ratio}%) | Reliquat : ${budget - depense} FCFA | Gain horaire : +${economieTotale} FCFA`;

      // Remplissage du tableau détaillé
      document.getElementById("basket-table").innerHTML = selection.map(s => `
        <tr>
          <td><strong>${s.nom}</strong></td>
          <td>${s.unite}</td>
          <td>${s.matin} FCFA</td>
          <td style="color:var(--cyan); font-weight:700;">${s.soir} FCFA</td>
          <td>-${s.ecoPct}%</td>
          <td><span class="anim-tag">${s.scoreIA}/100</span></td>
        </tr>
      `).join("");

      // Anim #11B : Génération progressive du rapport IA
      const conseilProfil = profil === "commercant"
        ? "Stratégie Revendeur : Priorisez les lots à forte marge (Tomate, Avocat, Ananas) en fin d'après-midi pour maximiser votre coefficient de revente."
        : "Stratégie Ménage : Combinez denrées stockables (Gari, Igname, Huile Zomi) et produits frais du soir pour couvrir toute la semaine.";

      const rapport =
        `📊 DIAGNOSTIC INTELLIGENT DANTOKPA SMART (${moment.toUpperCase()})\n` +
        `• Budget alloué : ${budget} FCFA | Coût du panier optimisé : ${depense} FCFA (Reste : ${budget - depense} FCFA).\n` +
        `• Économie directe générée par le choix du créneau : ${economieTotale} FCFA.\n` +
        `• Meilleure opportunité détectée : Tomate Fraîche (-38% entre 08h et 18h) suivie de l'Avocat Local (-30%).\n` +
        `• ${conseilProfil}`;

      clearInterval(typeInterval);
      const reportBox = document.getElementById("ia-report");
      reportBox.textContent = "";
      let i = 0;
      typeInterval = setInterval(() => {
        reportBox.textContent += rapport[i] || "";
        i++;
        if (i >= rapport.length) clearInterval(typeInterval);
      }, 14);
    }

    document.getElementById("budget").addEventListener("input", executerSimulation);
    document.getElementById("moment").addEventListener("change", executerSimulation);
    document.getElementById("profil").addEventListener("change", executerSimulation);
    executerSimulation();
  </script>
</body>
</html>
