  
<!doctype html>  
<html lang="sv">  
<head>  
<meta charset="utf-8">  
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">  
<meta name="theme-color" content="#111820">  
<meta name="description" content="GaragePro – ditt personliga digitala garage.">  
<link rel="manifest" href="manifest.webmanifest">  
<link rel="icon" href="icon.svg" type="image/svg+xml">  
<title>GaragePro</title>  
  
<style>  
:root {  
  color-scheme: dark;  
  --bg: #101820;  
  --panel: #192630;  
  --panel2: #22323e;  
  --line: #344957;  
  --text: #edf3f6;  
  --muted: #a9bac5;  
  --accent: #e0a84e;  
  --red: #e16d68;  
  --green: #70c49a;  
}  
  
* {  
  box-sizing: border-box;  
}  
  
body {  
  margin: 0;  
  background: linear-gradient(145deg,#101820,#172631);  
  color: var(--text);  
  font: 15px system-ui,-apple-system,Segoe UI,sans-serif;  
}  
  
header {  
  position: sticky;  
  top: 0;  
  z-index: 5;  
  background: #111b23ed;  
  backdrop-filter: blur(12px);  
  border-bottom: 1px solid var(--line);  
  padding: 14px 16px;  
}  
  
.brand {  
  display: flex;  
  align-items: center;  
  gap: 10px;  
}  
  
.brand-mark {  
  width: 36px;  
  height: 36px;  
  border-radius: 11px;  
  background: var(--accent);  
  color: #18232b;  
  display: grid;  
  place-items: center;  
  font-weight: 900;  
  font-size: 20px;  
}  
  
.brand h1 {  
  font-size: 20px;  
  margin: 0;  
}  
  
.brand small {  
  color: var(--muted);  
}  
  
main {  
  max-width: 1100px;  
  margin: auto;  
  padding: 20px 16px 90px;  
}  
  
.topline {  
  display: flex;  
  justify-content: space-between;  
  align-items: center;  
  gap: 12px;  
  flex-wrap: wrap;  
}  
  
button {  
  border: 0;  
  border-radius: 10px;  
  padding: 10px 14px;  
  background: var(--accent);  
  color: #1a242b;  
  font-weight: 700;  
  cursor: pointer;  
}  
  
button.secondary {  
  background: var(--panel2);  
  color: var(--text);  
  border: 1px solid var(--line);  
}  
  
button.danger {  
  background: #713d3d;  
  color: white;  
}  
  
button:disabled {  
  opacity: .5;  
}  
  
input, select, textarea {  
  width: 100%;  
  padding: 11px 12px;  
  border: 1px solid var(--line);  
  border-radius: 9px;  
  background: #101a22;  
  color: var(--text);  
  font: inherit;  
}  
  
textarea {  
  min-height: 84px;  
  resize: vertical;  
}  
  
label {  
  display: block;  
  color: var(--muted);  
  font-size: 13px;  
  margin: 10px 0 5px;  
}  
  
.grid {  
  display: grid;  
  grid-template-columns: repeat(auto-fit,minmax(210px,1fr));  
  gap: 12px;  
  margin: 18px 0;  
}  
  
.card {  
  background: linear-gradient(160deg,var(--panel),#17232c);  
  border: 1px solid var(--line);  
  border-radius: 15px;  
  padding: 16px;  
}  
  
.stat strong {  
  font-size: 26px;  
  display: block;  
  margin-top: 5px;  
}  
  
.muted {  
  color: var(--muted);  
}  
  
.tabs {  
  display: flex;  
  gap: 7px;  
  overflow: auto;  
  padding: 10px 0 4px;  
  margin: 10px 0;  
}  
  
.tabs button {  
  white-space: nowrap;  
  background: transparent;  
  color: var(--muted);  
  border: 1px solid var(--line);  
}  
  
.tabs button.active {  
  background: var(--accent);  
  color: #1a242b;  
  border-color: var(--accent);  
}  
  
.panel-head {  
  display: flex;  
  align-items: center;  
  justify-content: space-between;  
  gap: 10px;  
  flex-wrap: wrap;  
  margin-bottom: 12px;  
}  
  
.item {  
  padding: 13px 0;  
  border-top: 1px solid var(--line);  
  display: flex;  
  justify-content: space-between;  
  gap: 12px;  
  align-items: flex-start;  
}  
  
.item:first-child {  
  border-top: 0;  
}  
  
.item h3 {  
  margin: 0 0 4px;  
  font-size: 16px;  
}  
  
.item p {  
  margin: 3px 0;  
  color: var(--muted);  
  white-space: pre-wrap;  
}  
  
.actions {  
  display: flex;  
  gap: 6px;  
  flex-wrap: wrap;  
}  
  
.actions button {  
  padding: 7px 10px;  
  font-size: 12px;  
}  
  
.search {  
  max-width: 400px;  
}  
  
.hidden {  
  display: none !important;  
}  
  
.auth {  
  max-width: 430px;  
  margin: 9vh auto;  
  padding: 24px;  
}  
  
.auth h2 {  
  margin-top: 0;  
}  
  
.notice {  
  padding: 11px 13px;  
  border-radius: 9px;  
  background: #273a45;  
  color: #d9e7ed;  
  margin: 12px 0;  
}  
  
.error {  
  background: #512e31;  
  color: #ffd9d6;  
}  
  
.success {  
  background: #203e34;  
  color: #d7ffea;  
}  
  
.formgrid {  
  display: grid;  
  grid-template-columns: repeat(2,minmax(0,1fr));  
  gap: 0 12px;  
}  
  
.full {  
  grid-column: 1/-1;  
}  
  
.empty {  
  padding: 25px;  
  text-align: center;  
  color: var(--muted);  
}  
  
.footer {  
  color: var(--muted);  
  font-size: 12px;  
  text-align: center;  
  margin-top: 30px;  
}  
  
dialog {  
  background: var(--panel);  
  color: var(--text);  
  border: 1px solid var(--line);  
  border-radius: 16px;  
  width: min(560px,calc(100% - 24px));  
  max-height: 90vh;  
  overflow: auto;  
  padding: 20px;  
}  
  
dialog::backdrop {  
  background: #000a;  
}  
  
.dialog-actions {  
  display: flex;  
  justify-content: flex-end;  
  gap: 8px;  
  margin-top: 16px;  
}  
  
@media(max-width:560px) {  
  main {  
    padding: 14px 12px 80px;  
  }  
  
  .formgrid {  
    grid-template-columns: 1fr;  
  }  
  
  .full {  
    grid-column: auto;  
  }  
  
  .item {  
    display: block;  
  }  
  
  .actions {  
    margin-top: 10px;  
  }  
}  
</style>  
</head>  
<body>  
  
<header>  
  <div class="brand">  
    <div class="brand-mark">G</div>  
    <div>  
      <h1>GaragePro</h1>  
      <small>Din bil. Din historik. Full kontroll.</small>  
    </div>  
  </div>  
</header>  
  
<main>  
  
  <section id="authView" class="auth-wrap">  
    <div class="panel auth-panel">  
      <h2>Välkommen till GaragePro</h2>  
      <p class="muted">Logga in för att komma åt ditt digitala garage.</p>  
      <label for="email">E-postadress</label>  
      <input id="email" type="email" placeholder="namn@exempel.se" autocomplete="email">  
      <label for="password">Lösenord</label>  
      <input id="password" type="password" placeholder="Lösenord" autocomplete="current-password">  
      <div class="actions">  
        <button id="loginBtn" class="primary">Logga in</button>  
        <button id="signupBtn" class="secondary">Skapa konto</button>  
      </div>  
      <p id="authMessage" class="message"></p>  
    </div>  
  </section>  
  
  <section id="appView" hidden>  
    <div class="toolbar">  
      <div>  
        <span class="muted">Inloggad som</span>  
        <strong id="userEmail"></strong>  
      </div>  
      <button id="logoutBtn" class="secondary">Logga ut</button>  
    </div>  
  
    <section class="dashboard">  
      <div class="stat-card">  
        <span class="muted">Fordon</span>  
        <strong id="statVehicles">0</strong>  
      </div>  
      <div class="stat-card">  
        <span class="muted">Arbeten</span>  
        <strong id="statWorks">0</strong>  
      </div>  
      <div class="stat-card">  
        <span class="muted">Påminnelser</span>  
        <strong id="statReminders">0</strong>  
      </div>  
      <div class="stat-card">  
        <span class="muted">Totala kostnader</span>  
        <strong id="statCosts">0 kr</strong>  
      </div>  
    </section>  
  
    <div class="search-wrap">  
      <input id="globalSearch" type="search" placeholder="Sök bland fordon, arbeten, delar och kostnader...">  
    </div>  
  
    <nav class="tabs" aria-label="GaragePro-menyn">  
      <button class="tab active" data-tab="overview">Översikt</button>  
      <button class="tab" data-tab="vehicles">Fordon</button>  
      <button class="tab" data-tab="works">Service & reparationer</button>  
      <button class="tab" data-tab="parts">Reservdelar</button>  
      <button class="tab" data-tab="reminders">Påminnelser</button>  
      <button class="tab" data-tab="expenses">Kostnader</button>  
      <button class="tab" data-tab="documents">Dokument</button>  
    </nav>  
  
    <div id="content" class="content">  
      <div class="panel">  
        <p class="muted">Laddar ditt garage...</p>  
      </div>  
    </div>  
  
    <footer class="footer">  
      GaragePro · Ditt personliga digitala garage  
    </footer>  
  </section>  
  
  <dialog id="recordDialog">  
    <form id="recordForm" method="dialog">  
      <div class="dialog-header">  
        <h2 id="dialogTitle">Ny post</h2>  
        <button type="button" id="closeDialog" class="icon-btn" aria-label="Stäng">✕</button>  
      </div>  
      <div id="formFields"></div>  
      <div class="actions">  
        <button type="button" id="cancelDialog" class="secondary">Avbryt</button>  
        <button type="submit" class="primary">Spara</button>  
      </div>  
      <p id="formMessage" class="message"></p>  
    </form>  
  </dialog>  
  
  <input id="documentInput" type="file" hidden>  
  <input id="importInput" type="file" accept=".json,application/json" hidden>  
  
</main>  
  
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>  
<script src="./config.js"></script>  
<script>  
"use strict";  
  
const CONFIG = window.GARAGEPRO_CONFIG;  
const TABLES = [  
  "vehicles",  
  "work_entries",  
  "parts",  
  "reminders",  
  "expenses",  
  "documents"  
];  
  
let supabaseClient = null;  
let currentUser = null;  
let currentTab = "overview";  
let records = {  
  vehicles: [],  
  work_entries: [],  
  parts: [],  
  reminders: [],  
  expenses: [],  
  documents: []  
};  
  
let editingRecord = null;  
let searchTerm = "";  
  
const $ = id => document.getElementById(id);  
  
function escapeHtml(value) {  
  return String(value ?? "").replace(/[&<>"']/g, char => ({  
    "&": "&amp;",  
    "<": "&lt;",  
    ">": "&gt;",  
    '"': "&quot;",  
    "'": "&#039;"  
  })[char]);  
}  
  
function money(value) {  
  return new Intl.NumberFormat("sv-SE", {  
    style: "currency",  
    currency: "SEK",  
    maximumFractionDigits: 0  
  }).format(Number(value) || 0);  
}  
  
function dateText(value) {  
  if (!value) return "–";  
  return new Date(value).toLocaleDateString("sv-SE");  
}  
  
function notify(message, error = false) {  
  const element = $("authMessage");  
  if (element) {  
    element.textContent = message;  
    element.className = error ? "message error" : "message";  
  }  
}  
  
function showAuth() {  
  $("authView").hidden = false;  
  $("appView").hidden = true;  
}  
  
function showApp() {  
  $("authView").hidden = true;  
  $("appView").hidden = false;  
  $("userEmail").textContent = currentUser?.email || "";  
}  
  
async function signIn() {  
  const email = $("email").value.trim();  
  const password = $("password").value;  
  
  if (!email || !password) {  
    notify("Fyll i e-postadress och lösenord.", true);  
    return;  
  }  
  
  notify("Loggar in...");  
  
  const { data, error } = await supabaseClient.auth.signInWithPassword({  
    email,  
    password  
  });  
  
  if (error) {  
    notify(error.message, true);  
    return;  
  }  
  
  currentUser = data.user;  
  await startApp();  
}  
  
async function signUp() {  
  const email = $("email").value.trim();  
  const password = $("password").value;  
  
  if (!email || !password) {  
    notify("Fyll i e-postadress och lösenord.", true);  
    return;  
  }  
  
  if (password.length < 8) {  
    notify("Lösenordet måste innehålla minst 8 tecken.", true);  
    return;  
  }  
  
  notify("Skapar konto...");  
  
  const { data, error } = await supabaseClient.auth.signUp({  
    email,  
    password  
  });  
  
  if (error) {  
    notify(error.message, true);  
    return;  
  }  
  
  if (data.session) {  
    currentUser = data.user;  
    await startApp();  
  } else {  
    notify("Kontot är skapat. Kontrollera din e-post för att bekräfta kontot.");  
  }  
}  
  
async function signOut() {  
  await supabaseClient.auth.signOut();  
  currentUser = null;  
  records = {  
    vehicles: [],  
    work_entries: [],  
    parts: [],  
    reminders: [],  
    expenses: [],  
    documents: []  
  };  
  showAuth();  
}  
  
async function loadRecords() {  
  for (const table of TABLES) {  
    const { data, error } = await supabaseClient  
      .from(table)  
      .select("*")  
      .order("created_at", { ascending: false });  
  
    if (error) {  
      console.error("Kunde inte läsa", table, error);  
      throw new Error("Kunde inte läsa " + table + ": " + error.message);  
    }  
  
    records[table] = data || [];  
  }  
}  
  
async function startApp() {  
  showApp();  
  
  try {  
    await loadRecords();  
    updateDashboard();  
    renderTab();  
  } catch (error) {  
    $("content").innerHTML =  
      '<div class="panel"><p class="error">' +  
      escapeHtml(error.message) +  
      '</p><p>Kontrollera tabellerna och dina Supabase-behörigheter.</p></div>';  
  }  
}  
  
function updateDashboard() {  
  $("statVehicles").textContent = records.vehicles.length;  
  $("statWorks").textContent = records.work_entries.length;  
  
  $("statReminders").textContent =  
    records.reminders.filter(item => !item.completed).length;  
  
  const workCosts = records.work_entries.reduce(  
    (sum, item) => sum + Number(item.labor_cost || 0) + Number(item.parts_cost || 0),  
    0  
  );  
  
  const otherCosts = records.expenses.reduce(  
    (sum, item) => sum + Number(item.amount || 0),  
    0  
  );  
  
  $("statCosts").textContent = money(workCosts + otherCosts);  
}  
  
function setTab(tab) {  
  currentTab = tab;  
  
  document.querySelectorAll(".tab").forEach(button => {  
    button.classList.toggle("active", button.dataset.tab === tab);  
  });  
  
  renderTab();  
}  
  
function vehicleName(id) {  
  const vehicle = records.vehicles.find(item => item.id === id);  
  return vehicle ? vehicle.name : "Okänt fordon";  
}  
  
function matchesSearch(item) {  
  if (!searchTerm) return true;  
  
  return Object.values(item).some(value =>  
    String(value ?? "").toLowerCase().includes(searchTerm)  
  );  
}  
  
function panel(title, content, action = "") {  
  return `  
    <section class="panel">  
      <div class="section-heading">  
        <h2>${escapeHtml(title)}</h2>  
        ${action}  
      </div>  
      ${content}  
    </section>  
  `;  
}  
  
function actionButton(label, action, id, style = "secondary") {  
  return `<button class="${style}" data-action="${action}" data-id="${escapeHtml(id || "")}">${label}</button>`;  
}  
  
function renderTab() {  
  if (!currentUser) return;  
  
  const container = $("content");  
  
  if (currentTab === "overview") {  
    container.innerHTML = renderOverview();  
  } else if (currentTab === "vehicles") {  
    container.innerHTML = renderVehicles();  
  } else if (currentTab === "works") {  
    container.innerHTML = renderWorks();  
  } else if (currentTab === "parts") {  
    container.innerHTML = renderParts();  
  } else if (currentTab === "reminders") {  
    container.innerHTML = renderReminders();  
  } else if (currentTab === "expenses") {  
    container.innerHTML = renderExpenses();  
  } else if (currentTab === "documents") {  
    container.innerHTML = renderDocuments();  
  }  
}  
  
function renderOverview() {  
  const recent = records.work_entries  
    .filter(matchesSearch)  
    .slice(0, 5);  
  
  const reminders = records.reminders  
    .filter(item => !item.completed && matchesSearch(item))  
    .slice(0, 5);  
  
  return `  
    ${panel("Välkommen till ditt garage",  
      `<p>Här samlar du fordon, servicehistorik, reparationer, reservdelar och kostnader.</p>  
       <p class="muted">Välj en kategori i menyn för att komma igång.</p>`)}  
    ${panel("Senaste arbeten", renderWorkRows(recent))}  
    ${panel("Kommande påminnelser", renderReminderRows(reminders))}  
  `;  
}  
  
function renderVehicles() {  
  const items = records.vehicles.filter(matchesSearch);  
  
  return panel(  
    "Mina fordon",  
    items.length ? items.map(item => `  
      <article class="record">  
        <div>  
          <h3>${escapeHtml(item.name)}</h3>  
          <p>${escapeHtml(item.make || "")} ${escapeHtml(item.model || "")} ${escapeHtml(item.model_year || "")}</p>  
          <p class="muted">Reg.nr: ${escapeHtml(item.registration || "–")} · VIN: ${escapeHtml(item.vin || "–")}</p>  
          <p>${escapeHtml(item.notes || "")}</p>  
        </div>  
        <div class="record-actions">  
          ${actionButton("Redigera", "edit", item.id)}  
          ${actionButton("Ta bort", "delete", item.id, "danger")}  
        </div>  
      </article>  
    `).join("") : "<p>Inga fordon registrerade ännu.</p>",  
    actionButton("+ Lägg till fordon", "add", "vehicles", "primary")  
  );  
}  
  
function renderWorkRows(items) {  
  if (!items.length) return "<p>Inga arbeten registrerade.</p>";  
  
  return items.map(item => `  
    <article class="record">  
      <div>  
        <h3>${escapeHtml(item.title)}</h3>  
        <p>${escapeHtml(vehicleName(item.vehicle_id))} · ${dateText(item.work_date)}</p>  
        <p class="muted">${escapeHtml(item.kind || "")} · ${escapeHtml(item.description || "")}</p>  
        <p>${money(Number(item.labor_cost || 0) + Number(item.parts_cost || 0))}</p>  
      </div>  
      <div class="record-actions">  
        ${actionButton("Redigera", "edit", item.id)}  
        ${actionButton("Ta bort", "delete", item.id, "danger")}  
      </div>  
    </article>  
  `).join("");  
}  
  
function renderWorks() {  
  const items = records.work_entries.filter(matchesSearch);  
  
  return panel(  
    "Service & reparationer",  
    renderWorkRows(items),  
    actionButton("+ Registrera arbete", "add", "work_entries", "primary")  
  );  
}  
  
function renderParts() {  
  const items = records.parts.filter(matchesSearch);  
  
  return panel(  
    "Reservdelar",  
    items.length ? items.map(item => `  
      <article class="record">  
        <div>  
          <h3>${escapeHtml(item.name)}</h3>  
          <p>${escapeHtml(vehicleName(item.vehicle_id))}</p>  
          <p class="muted">Artikelnummer: ${escapeHtml(item.part_number || "–")}</p>  
          <p>Antal: ${escapeHtml(item.quantity)} · Styckpris: ${money(item.unit_cost)}</p>  
          <p>${escapeHtml(item.notes || "")}</p>  
        </div>  
        <div class="record-actions">  
          ${actionButton("Redigera", "edit", item.id)}  
          ${actionButton("Ta bort", "delete", item.id, "danger")}  
        </div>  
      </article>  
    `).join("") : "<p>Inga reservdelar registrerade.</p>",  
    actionButton("+ Lägg till reservdel", "add", "parts", "primary")  
  );  
}  
  
function renderReminderRows(items) {  
  if (!items.length) return "<p>Inga aktiva påminnelser.</p>";  
  
  return items.map(item => `  
    <article class="record">  
      <div>  
        <h3>${escapeHtml(item.title)}</h3>  
        <p>${escapeHtml(vehicleName(item.vehicle_id))}</p>  
        <p class="muted">Datum: ${dateText(item.due_date)} · Miltal: ${escapeHtml(item.due_odometer || "–")}</p>  
        <p>${escapeHtml(item.notes || "")}</p>  
      </div>  
      <div class="record-actions">  
        ${actionButton("Klar", "complete", item.id, "primary")}  
        ${actionButton("Redigera", "edit", item.id)}  
        ${actionButton("Ta bort", "delete", item.id, "danger")}  
      </div>  
    </article>  
  `).join("");  
}  
  
function renderReminders() {  
  const items = records.reminders.filter(matchesSearch);  
  
  return panel(  
    "Påminnelser",  
    renderReminderRows(items),  
    actionButton("+ Ny påminnelse", "add", "reminders", "primary")  
  );  
}  
  
function renderExpenses() {  
  const items = records.expenses.filter(matchesSearch);  
  
  return panel(  
    "Kostnader",  
    items.length ? items.map(item => `  
      <article class="record">  
        <div>  
          <h3>${escapeHtml(item.description || item.category)}</h3>  
          <p>${escapeHtml(vehicleName(item.vehicle_id))} · ${dateText(item.expense_date)}</p>  
          <p class="muted">${escapeHtml(item.category || "")}</p>  
          <strong>${money(item.amount)}</strong>  
        </div>  
        <div class="record-actions">  
          ${actionButton("Redigera", "edit", item.id)}  
          ${actionButton("Ta bort", "delete", item.id, "danger")}  
        </div>  
      </article>  
    `).join("") : "<p>Inga kostnader registrerade.</p>",  
    actionButton("+ Lägg till kostnad", "add", "expenses", "primary")  
  );  
}  
  
function renderDocuments() {  
  const items = records.documents.filter(matchesSearch);  
  
  return panel(  
    "Dokument & kvitton",  
    items.length ? items.map(item => `  
      <article class="record">  
        <div>  
          <h3>${escapeHtml(item.file_name)}</h3>  
          <p>${escapeHtml(vehicleName(item.vehicle_id))}</p>  
          <p class="muted">${dateText(item.created_at)}</p>  
        </div>  
        <div class="record-actions">  
          ${actionButton("Öppna", "openDocument", item.id)}  
          ${actionButton("Ta bort", "delete", item.id, "danger")}  
        </div>  
      </article>  
    `).join("") : "<p>Inga dokument uppladdade.</p>",  
    actionButton("+ Ladda upp dokument", "uploadDocument", "", "primary")  
  );  
}  
</script>  
  
<script>  
const FORM_CONFIG = {  
  vehicles: [  
    ["name", "Fordonsnamn", "text", true],  
    ["make", "Märke", "text"],  
    ["model", "Modell", "text"],  
    ["model_year", "Årsmodell", "number"],  
    ["registration", "Registreringsnummer", "text"],  
    ["vin", "VIN/chassinummer", "text"],  
    ["notes", "Anteckningar", "textarea"]  
  ],  
  work_entries: [  
    ["vehicle_id", "Fordon", "vehicle", true],  
    ["work_date", "Datum", "date", true],  
    ["kind", "Typ av arbete", "select", true, ["Service", "Reparation", "Underhåll", "Övrigt"]],  
    ["title", "Rubrik", "text", true],  
    ["description", "Beskrivning", "textarea"],  
    ["odometer", "Miltal", "number"],  
    ["labor_cost", "Arbetskostnad (kr)", "number"],  
    ["parts_cost", "Reservdelskostnad (kr)", "number"]  
  ],  
  parts: [  
    ["vehicle_id", "Fordon", "vehicle", true],  
    ["name", "Reservdel", "text", true],  
    ["part_number", "Artikelnummer", "text"],  
    ["quantity", "Antal", "number", true],  
    ["unit_cost", "Styckpris (kr)", "number"],  
    ["notes", "Anteckningar", "textarea"]  
  ],  
  reminders: [  
    ["vehicle_id", "Fordon", "vehicle", true],  
    ["title", "Påminnelse", "text", true],  
    ["due_date", "Förfallodatum", "date"],  
    ["due_odometer", "Miltal", "number"],  
    ["notes", "Anteckningar", "textarea"]  
  ],  
  expenses: [  
    ["vehicle_id", "Fordon", "vehicle", true],  
    ["expense_date", "Datum", "date", true],  
    ["category", "Kategori", "select", true, ["Bränsle", "Reservdelar", "Service", "Reparation", "Försäkring", "Skatt", "Besiktning", "Övrigt"]],  
    ["description", "Beskrivning", "text", true],  
    ["amount", "Belopp (kr)", "number", true]  
  ]  
};  
  
function fieldHtml(field, value = "") {  
  const [name, label, type, required, options] = field;  
  const safeValue = escapeHtml(value);  
  
  if (type === "vehicle") {  
    return `  
      <label for="field_${name}">${label}</label>  
      <select id="field_${name}" name="${name}" ${required ? "required" : ""}>  
        <option value="">Välj fordon</option>  
        ${records.vehicles.map(vehicle => `  
          <option value="${escapeHtml(vehicle.id)}"  
            ${value === vehicle.id ? "selected" : ""}>  
            ${escapeHtml(vehicle.name)}  
          </option>  
        `).join("")}  
      </select>  
    `;  
  }  
  
  if (type === "select") {  
    return `  
      <label for="field_${name}">${label}</label>  
      <select id="field_${name}" name="${name}" ${required ? "required" : ""}>  
        <option value="">Välj</option>  
        ${(options || []).map(option => `  
          <option value="${escapeHtml(option)}"  
            ${value === option ? "selected" : ""}>  
            ${escapeHtml(option)}  
          </option>  
        `).join("")}  
      </select>  
    `;  
  }  
  
  if (type === "textarea") {  
    return `  
      <label for="field_${name}">${label}</label>  
      <textarea id="field_${name}" name="${name}" rows="3">${safeValue}</textarea>  
    `;  
  }  
  
  return `  
    <label for="field_${name}">${label}</label>  
    <input  
      id="field_${name}"  
      name="${name}"  
      type="${type}"  
      value="${safeValue}"  
      ${type === "number" ? 'step="any"' : ""}  
      ${required ? "required" : ""}  
    >  
  `;  
}  
  
function openRecordDialog(table, record = null) {  
  if (table !== "vehicles" && !records.vehicles.length) {  
    alert("Lägg till ett fordon först.");  
    return;  
  }  
  
  const config = FORM_CONFIG[table];  
  if (!config) return;  
  
  editingRecord = { table, record };  
  
  $("dialogTitle").textContent = record  
    ? "Redigera post"  
    : "Lägg till post";  
  
  $("formFields").innerHTML = config.map(field =>  
    fieldHtml(field, record?.[field[0]] ?? "")  
  ).join("");  
  
  $("formMessage").textContent = "";  
  $("recordDialog").showModal();  
}  
  
async function saveRecord(event) {  
  event.preventDefault();  
  
  if (!editingRecord) return;  
  
  const { table, record } = editingRecord;  
  const config = FORM_CONFIG[table];  
  const formData = new FormData($("recordForm"));  
  const payload = {};  
  
  for (const field of config) {  
    const key = field[0];  
    const raw = formData.get(key);  
  
    payload[key] = field[2] === "number"  
      ? (raw === "" ? null : Number(raw))  
      : (raw === "" ? null : raw);  
  }  
  
  payload.user_id = currentUser.id;  
  
  if (table === "reminders" && !record) {  
    payload.completed = false;  
  }  
  
  $("formMessage").textContent = "Sparar...";  
  
  let result;  
  
  if (record) {  
    result = await supabaseClient  
      .from(table)  
      .update(payload)  
      .eq("id", record.id)  
      .select()  
      .single();  
  } else {  
    result = await supabaseClient  
      .from(table)  
      .insert(payload)  
      .select()  
      .single();  
  }  
  
  if (result.error) {  
    $("formMessage").textContent = result.error.message;  
    return;  
  }  
  
  if (record) {  
    const index = records[table].findIndex(item => item.id === record.id);  
    if (index !== -1) records[table][index] = result.data;  
  } else {  
    records[table].unshift(result.data);  
  }  
  
  $("recordDialog").close();  
  updateDashboard();  
  renderTab();  
}  
  
async function deleteRecord(table, id) {  
  if (!confirm("Vill du verkligen ta bort denna post?")) return;  
  
  const { error } = await supabaseClient  
    .from(table)  
    .delete()  
    .eq("id", id);  
  
  if (error) {  
    alert("Kunde inte ta bort posten: " + error.message);  
    return;  
  }  
  
  records[table] = records[table].filter(item => item.id !== id);  
  
  updateDashboard();  
  renderTab();  
}  
  
async function completeReminder(id) {  
  const { data, error } = await supabaseClient  
    .from("reminders")  
    .update({ completed: true })  
    .eq("id", id)  
    .select()  
    .single();  
  
  if (error) {  
    alert("Kunde inte uppdatera påminnelsen: " + error.message);  
    return;  
  }  
  
  const index = records.reminders.findIndex(item => item.id === id);  
  if (index !== -1) records.reminders[index] = data;  
  
  updateDashboard();  
  renderTab();  
}  
</script>  
  
<script>  
async function uploadDocument() {  
  if (!records.vehicles.length) {  
    alert("Lägg till ett fordon först.");  
    return;  
  }  
  
  const options = records.vehicles.map((vehicle, index) =>  
    `${index + 1}. ${vehicle.name}`  
  ).join("\n");  
  
  const selected = prompt(  
    "Välj fordon genom att ange numret:\n" + options  
  );  
  
  if (selected === null) return;  
  
  const vehicle = records.vehicles[Number(selected) - 1];  
  
  if (!vehicle) {  
    alert("Ogiltigt fordonsval.");  
    return;  
  }  
  
  $("documentInput").dataset.vehicleId = vehicle.id;  
  $("documentInput").click();  
}  
  
async function handleDocumentUpload(event) {  
  const file = event.target.files?.[0];  
  const vehicleId = event.target.dataset.vehicleId;  
  
  if (!file || !vehicleId) return;  
  
  const safeName = file.name.replace(/[^a-zA-Z0-9._-]/g, "_");  
  const path = `${currentUser.id}/${vehicleId}/${crypto.randomUUID()}_${safeName}`;  
  
  try {  
    const { error: uploadError } = await supabaseClient  
      .storage  
      .from("garagepro-files")  
      .upload(path, file, {  
        contentType: file.type || "application/octet-stream",  
        upsert: false  
      });  
  
    if (uploadError) throw uploadError;  
  
    const { data, error } = await supabaseClient  
      .from("documents")  
      .insert({  
        user_id: currentUser.id,  
        vehicle_id: vehicleId,  
        file_name: file.name,  
        storage_path: path,  
        mime_type: file.type || "application/octet-stream"  
      })  
      .select()  
      .single();  
  
    if (error) {  
      await supabaseClient.storage  
        .from("garagepro-files")  
        .remove([path]);  
      throw error;  
    }  
  
    records.documents.unshift(data);  
    renderTab();  
    alert("Dokumentet har laddats upp.");  
  
  } catch (error) {  
    alert("Uppladdningen misslyckades: " + error.message);  
  } finally {  
    event.target.value = "";  
  }  
}  
</script>  
  
<script>  
async function openDocument(id) {  
  const document = records.documents.find(item => item.id === id);  
  if (!document) return;  
  
  const { data, error } = await supabaseClient.storage  
    .from("garagepro-files")  
    .createSignedUrl(document.storage_path, 60);  
  
  if (error) {  
    alert("Kunde inte öppna dokumentet: " + error.message);  
    return;  
  }  
  
  window.open(data.signedUrl, "_blank", "noopener");  
}  
  
async function removeDocument(id) {  
  const document = records.documents.find(item => item.id === id);  
  if (!document) return;  
  
  if (!confirm("Vill du ta bort dokumentet?")) return;  
  
  const { error: storageError } = await supabaseClient.storage  
    .from("garagepro-files")  
    .remove([document.storage_path]);  
  
  if (storageError) {  
    alert("Kunde inte ta bort filen: " + storageError.message);  
    return;  
  }  
  
  const { error } = await supabaseClient  
    .from("documents")  
    .delete()  
    .eq("id", id);  
  
  if (error) {  
    alert("Kunde inte ta bort dokumentposten: " + error.message);  
    return;  
  }  
  
  records.documents = records.documents.filter(item => item.id !== id);  
  renderTab();  
}  
</script>  
  
<script>  
document.addEventListener("click", async event => {  
  const tabButton = event.target.closest("[data-tab]");  
  
  if (tabButton) {  
    setTab(tabButton.dataset.tab);  
    return;  
  }  
  
  const button = event.target.closest("[data-action]");  
  if (!button) return;  
  
  const action = button.dataset.action;  
  const id = button.dataset.id;  
  
  if (action === "add") {  
    openRecordDialog(id);  
    return;  
  }  
  
  if (action === "edit") {  
    for (const table of TABLES) {  
      const record = records[table].find(item => item.id === id);  
  
      if (record) {  
        openRecordDialog(table, record);  
        return;  
      }  
    }  
  }  
  
  if (action === "delete") {  
    for (const table of TABLES) {  
      if (records[table].some(item => item.id === id)) {  
        if (table === "documents") {  
          await removeDocument(id);  
        } else {  
          await deleteRecord(table, id);  
        }  
        return;  
      }  
    }  
  }  
  
  if (action === "complete") {  
    await completeReminder(id);  
    return;  
  }  
  
  if (action === "openDocument") {  
    await openDocument(id);  
    return;  
  }  
  
  if (action === "uploadDocument") {  
    await uploadDocument();  
  }  
});  
</script>  
  
<script>  
function $(id) {  
  return document.getElementById(id);  
}  
</script>  
