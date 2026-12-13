Index.html  
<!DOCTYPE html>  
<html lang="fr">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />  
  <title>Mon Budget Offline</title>  
  
  <!-- Lien vers le manifeste PWA -->  
  <link rel="manifest" href="manifest.json" />  
  <meta name="theme-color" content="#0f172a" />  
  
  <!-- Options spécifiques iPhone / iOS pour mode plein écran -->  
  <meta name="apple-mobile-web-app-capable" content="yes" />  
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />  
  <meta name="apple-mobile-web-app-title" content="Mon Budget" />  
  
  <style>  
    body {  
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;  
      background: #f8fafc;  
      color: #0f172a;  
      margin: 0;  
      padding: env(safe-area-inset-top) 16px 32px;  
      max-width: 480px;  
      margin-inline: auto;  
    }  
    header {  
      background: #0f172a;  
      color: #fff;  
      padding: 16px;  
      border-radius: 14px;  
      margin-top: 12px;  
    }  
    .badge {  
      display: inline-block;  
      font-size: 12px;  
      padding: 3px 8px;  
      border-radius: 99px;  
      background: #10b981;  
      color: #fff;  
      margin-top: 6px;  
    }  
    .card {  
      background: #fff;  
      border: 1px solid #e2e8f0;  
      border-radius: 14px;  
      padding: 16px;  
      margin-top: 14px;  
    }  
    label { display: block; font-size: 13px; color: #475569; margin-bottom: 4px; }  
    input {  
      width: 100%;  
      box-sizing: border-box;  
      padding: 10px;  
      font-size: 16px;  
      border: 1px solid #cbd5e1;  
      border-radius: 8px;  
      margin-bottom: 12px;  
    }  
    .total { font-size: 24px; font-weight: 700; color: #0f4c81; }  
    button {  
      background: #0f4c81;  
      color: #fff;  
      border: none;  
      padding: 10px 14px;  
      border-radius: 8px;  
      font-size: 14px;  
      cursor: pointer;  
      margin-right: 6px;  
    }  
    button.secondary { background: #475569; }  
  </style>  
</head>  
<body>  
  
  <header>  
    <h1 style="margin:0;font-size:20px;">Mon Budget Hors Ligne</h1>  
    <span id="status" class="badge">Enregistré localement</span>  
  </header>  
  
  <div class="card">  
    <label for="income">Encaissement du mois (€)</label>  
    <input type="number" id="income" step="0.01" placeholder="Ex: 7500" />  
  
    <label for="expenses">Total charges (€)</label>  
    <input type="number" id="expenses" step="0.01" placeholder="Ex: 3811" />  
  
    <div style="margin-top:8px;">  
      <span style="font-size:13px;color:#475569;">Reste disponible :</span>  
      <div id="balance" class="total">0,00 €</div>  
    </div>  
  </div>  
  
  <div class="card">  
    <p style="margin-top:0;font-size:13px;color:#475569;">Sauvegarde de sécurité (JSON) :</p>  
    <button onclick="exportData()">Copier sauvegarde</button>  
    <button class="secondary" onclick="importData()">Restaurer</button>  
  </div>  
  
  <script>  
    const STORAGE_KEY = "mon_budget_pwa_v1";  
    const incomeEl = document.getElementById("income");  
    const expensesEl = document.getElementById("expenses");  
    const balanceEl = document.getElementById("balance");  
    const statusEl = document.getElementById("status");  
  
    // 1. Charger les données sauvegardées au démarrage  
    function loadState() {  
      const raw = localStorage.getItem(STORAGE_KEY);  
      if (raw) {  
        try {  
          const data = JSON.parse(raw);  
          incomeEl.value = data.income ?? "";  
          expensesEl.value = data.expenses ?? "";  
        } catch (e) {}  
      }  
      updateUI();  
    }  
  
    // 2. Sauvegarder automatiquement à chaque frappe  
    function saveState() {  
      const data = {  
        income: parseFloat(incomeEl.value) || 0,  
        expenses: parseFloat(expensesEl.value) || 0,  
        updatedAt: new Date().toISOString()  
      };  
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));  
      statusEl.textContent = "Sauvegardé (" + new Date().toLocaleTimeString("fr-FR") + ")";  
      updateUI();  
    }  
  
    function updateUI() {  
      const inc = parseFloat(incomeEl.value) || 0;  
      const exp = parseFloat(expensesEl.value) || 0;  
      const rest = inc - exp;  
      balanceEl.textContent = rest.toLocaleString("fr-FR", { style: "currency", currency: "EUR" });  
    }  
  
    incomeEl.addEventListener("input", saveState);  
    expensesEl.addEventListener("input", saveState);  
  
    // 3. Export / Import manuel de secours  
    function exportData() {  
      const raw = localStorage.getItem(STORAGE_KEY) || "{}";  
      navigator.clipboard.writeText(raw).then(() => alert("Sauvegarde copiée dans le presse-papiers !"));  
    }  
  
    function importData() {  
      const pasted = prompt("Collez votre sauvegarde JSON ici :");  
      if (!pasted) return;  
      try {  
        JSON.parse(pasted);  
        localStorage.setItem(STORAGE_KEY, pasted);  
        loadState();  
        alert("Données restaurées !");  
      } catch (e) {  
        alert("Format invalide.");  
      }  
    }  
  
    // 4. Enregistrement du Service Worker pour le mode hors connexion  
    if ("serviceWorker" in navigator) {  
      window.addEventListener("load", () => {  
        navigator.serviceWorker.register("./sw.js").catch(err => console.error("SW error:", err));  
      });  
    }  
  
    loadState();  
  </script>  
</body>  
</html>  
