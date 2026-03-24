<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Meu Planner Digital ✨</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&family=Dancing+Script:wght@500;600;700&display=swap" rel="stylesheet"/>

<!-- ════════════════════════════════════════════════════════
     🔥 CONFIGURAÇÃO FIREBASE — SINCRONIZAÇÃO ENTRE DISPOSITIVOS
     ════════════════════════════════════════════════════════
     PASSO A PASSO:
     1. Acesse https://console.firebase.google.com
     2. Clique em "Adicionar projeto" → dê um nome → crie
     3. No painel, clique em "</>" (Web App) → registre o app
     4. Copie o objeto firebaseConfig que aparecer
     5. Cole aqui substituindo os valores abaixo
     6. No painel Firebase: Build → Firestore Database → Criar banco
        Escolha "Iniciar no modo teste" (válido 30 dias para testes)
     7. Salve este arquivo e abra no navegador ✨
     ════════════════════════════════════════════════════════ -->
<script>
  // ↓↓↓ COLE SUA CONFIG FIREBASE AQUI ↓↓↓
  window.FIREBASE_CONFIG = {
    apiKey:            "COLE_AQUI",
    authDomain:        "COLE_AQUI",
    projectId:         "COLE_AQUI",
    storageBucket:     "COLE_AQUI",
    messagingSenderId: "COLE_AQUI",
    appId:             "COLE_AQUI"
  };
  // ↑↑↑ FIM DA CONFIG ↑↑↑

  // ID único do usuário — mude para um nome pessoal (ex: "ana_silva")
  // Assim cada pessoa tem seus próprios dados no banco
  window.PLANNER_USER_ID = "meu_planner_pessoal";
</script>

<!-- Firebase SDK -->
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore-compat.js"></script>
<style>
:root {
  --pink: #F4A7BC;
  --pink-light: #FDF0F4;
  --pink-mid: #F9C5D5;
  --yellow: #F9E4A0;
  --yellow-light: #FEFAE8;
  --beige: #FAF8F5;
  --white: #FFFFFF;
  --gray-100: #F4F3F0;
  --gray-200: #E8E6E1;
  --gray-300: #D4D0C8;
  --gray-500: #9E9A92;
  --gray-700: #6B6860;
  --black: #2C2A27;
  --sidebar-w: 224px;
  --radius: 16px;
  --shadow: 0 2px 20px rgba(0,0,0,0.06);
}

*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'DM Sans',sans-serif;background:var(--beige);color:var(--black);display:flex;min-height:100vh;font-size:14px;}

/* ── SIDEBAR ─── */
#sidebar{width:var(--sidebar-w);min-height:100vh;background:var(--white);border-right:1px solid var(--gray-200);display:flex;flex-direction:column;position:fixed;top:0;left:0;z-index:100;transition:transform .3s ease;}
.sidebar-logo{padding:26px 20px 18px;border-bottom:1px solid var(--gray-200);}
.sidebar-logo h1{font-family:'Dancing Script',cursive;font-size:22px;color:var(--pink);line-height:1.2;}
.sidebar-logo p{font-size:10px;color:var(--gray-500);letter-spacing:.08em;text-transform:uppercase;margin-top:2px;}
.sidebar-nav{padding:12px 0;flex:1;overflow-y:auto;}
.nav-section-label{font-size:9px;letter-spacing:.12em;text-transform:uppercase;color:var(--gray-500);padding:12px 20px 5px;}
.nav-item{display:flex;align-items:center;gap:10px;padding:9px 20px;cursor:pointer;transition:all .2s;color:var(--gray-700);font-size:13px;font-weight:400;border-left:3px solid transparent;user-select:none;}
.nav-item:hover{background:var(--pink-light);color:var(--black);}
.nav-item.active{background:var(--pink-light);border-left-color:var(--pink);color:var(--black);font-weight:500;}
.nav-item .icon{font-size:15px;width:20px;text-align:center;}
.sidebar-bottom{padding:14px 20px;border-top:1px solid var(--gray-200);display:flex;flex-direction:column;gap:8px;}
.btn-pdf{width:100%;padding:10px;background:var(--pink);color:white;border:none;border-radius:10px;font-family:'DM Sans',sans-serif;font-size:12px;font-weight:500;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:6px;transition:background .2s;}
.btn-pdf:hover{background:#e896aa;}
.sidebar-year{font-size:11px;color:var(--gray-500);text-align:center;padding:2px 0;}

/* ── MAIN ─── */
#main{margin-left:var(--sidebar-w);flex:1;padding:32px 36px;max-width:980px;}
.section{display:none;animation:fadeUp .4s ease;}
.section.active{display:block;}
@keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}

/* ── SECTION HEADER ─── */
.sec-header{display:flex;align-items:flex-end;gap:16px;margin-bottom:28px;padding-bottom:18px;border-bottom:1px solid var(--gray-200);}
.sec-header .emoji{font-size:36px;}
.sec-header h2{font-family:'Cormorant Garamond',serif;font-size:30px;font-weight:600;color:var(--black);line-height:1;}
.sec-header p{font-size:12px;color:var(--gray-500);margin-top:4px;}

/* ── CARDS ─── */
.card{background:var(--white);border-radius:var(--radius);padding:22px 24px;box-shadow:var(--shadow);border:1px solid var(--gray-200);margin-bottom:18px;}
.card-title{font-family:'Cormorant Garamond',serif;font-size:17px;font-weight:600;color:var(--pink);margin-bottom:14px;display:flex;align-items:center;gap:8px;}

/* ── LAYOUTS ─── */
.grid-2{display:grid;grid-template-columns:1fr 1fr;gap:18px;}
.grid-3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:18px;}

/* ── INPUTS ─── */
textarea,input[type="text"],input[type="date"],input[type="number"],select{width:100%;border:1px solid var(--gray-200);border-radius:8px;padding:9px 12px;font-family:'DM Sans',sans-serif;font-size:13px;color:var(--black);background:var(--beige);resize:vertical;outline:none;transition:border-color .2s;}
textarea:focus,input[type="text"]:focus,input[type="date"]:focus,input[type="number"]:focus{border-color:var(--pink);background:var(--white);}
textarea{min-height:80px;}
label{display:block;font-size:11px;font-weight:500;color:var(--gray-500);text-transform:uppercase;letter-spacing:.06em;margin-bottom:5px;}
.field{margin-bottom:14px;}

/* ── BUTTONS ─── */
.btn{padding:8px 16px;border-radius:8px;border:none;cursor:pointer;font-family:'DM Sans',sans-serif;font-size:12px;font-weight:500;transition:all .2s;}
.btn-pink{background:var(--pink);color:white;}
.btn-pink:hover{background:#e896aa;}
.btn-outline{background:transparent;border:1px solid var(--gray-300);color:var(--gray-700);}
.btn-outline:hover{border-color:var(--pink);color:var(--pink);}
.btn-yellow{background:var(--yellow);color:var(--black);}
.btn-yellow:hover{background:#f0d878;}
.btn-sm{padding:5px 12px;font-size:11px;}

/* ── BADGES ─── */
.badge{display:inline-block;padding:3px 10px;border-radius:20px;font-size:11px;font-weight:500;background:var(--pink-light);color:var(--pink);border:1px solid var(--pink-mid);}
.badge-yellow{background:var(--yellow-light);color:#9a7c00;border-color:var(--yellow);}

/* ── PILLS / TABS ─── */
.pill-tabs{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:20px;}
.pill-tab{padding:6px 16px;border-radius:20px;border:1.5px solid var(--gray-200);background:var(--white);cursor:pointer;font-size:12px;font-weight:500;color:var(--gray-700);transition:all .2s;}
.pill-tab:hover{border-color:var(--pink);color:var(--pink);}
.pill-tab.active{border-color:var(--pink);background:var(--pink-light);color:var(--black);}

/* ── MOOD ─── */
.mood-picker{display:flex;gap:10px;flex-wrap:wrap;}
.mood-btn{padding:6px 14px;border-radius:20px;border:1.5px solid var(--gray-200);background:var(--white);cursor:pointer;font-size:13px;transition:all .15s;}
.mood-btn:hover{border-color:var(--pink);}
.mood-btn.selected{border-color:var(--pink);background:var(--pink-light);}

/* ── HABIT TRACKER MONTHLY ─── */
.habit-grid{display:grid;grid-template-columns:150px repeat(31,24px);gap:2px;overflow-x:auto;}
.habit-grid .day-header{font-size:10px;text-align:center;color:var(--gray-500);padding:4px 0;font-weight:500;}
.habit-name{font-size:12px;padding:5px 8px 5px 0;color:var(--black);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;display:flex;align-items:center;gap:6px;}
.habit-name .del-habit{background:none;border:none;cursor:pointer;color:var(--gray-300);font-size:11px;opacity:0;transition:opacity .2s;}
.habit-name:hover .del-habit{opacity:1;}
.habit-check{width:22px;height:22px;border:1.5px solid var(--gray-300);border-radius:5px;cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:11px;transition:all .15s;background:var(--beige);user-select:none;}
.habit-check:hover{border-color:var(--pink);}
.habit-check.checked{background:var(--pink);border-color:var(--pink);color:white;}

/* ── HABIT WEEKLY ─── */
.weekly-grid{overflow-x:auto;}
.weekly-table{width:100%;border-collapse:separate;border-spacing:3px;}
.weekly-table th{font-size:11px;font-weight:500;color:var(--gray-500);text-align:center;padding:6px 4px;text-transform:uppercase;letter-spacing:.04em;}
.weekly-table td.habit-label{font-size:12px;padding:5px 10px 5px 0;color:var(--black);min-width:140px;}
.weekly-table td.wk-cell{text-align:center;padding:2px;}
.wk-check{width:30px;height:30px;border:1.5px solid var(--gray-300);border-radius:8px;cursor:pointer;display:inline-flex;align-items:center;justify-content:center;font-size:14px;transition:all .15s;background:var(--beige);}
.wk-check:hover{border-color:var(--pink);}
.wk-check.done{background:var(--pink);border-color:var(--pink);color:white;}
.wk-check.today-col{border-color:var(--pink-mid);}

/* ── PROG BAR ─── */
.prog-bar{height:6px;background:var(--gray-200);border-radius:10px;overflow:hidden;margin-top:6px;}
.prog-fill{height:100%;background:linear-gradient(90deg,var(--pink),#f9c5d5);border-radius:10px;transition:width .4s ease;}

/* ── CALENDAR ─── */
.cal-nav{display:flex;align-items:center;gap:12px;margin-bottom:16px;}
.cal-nav h3{font-family:'Cormorant Garamond',serif;font-size:20px;font-weight:600;color:var(--black);flex:1;text-align:center;}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;}
.cal-day-header{font-size:10px;text-align:center;color:var(--gray-500);font-weight:500;text-transform:uppercase;padding:4px;}
.cal-day{min-height:52px;border:1px solid var(--gray-200);border-radius:8px;padding:6px;cursor:pointer;transition:all .15s;background:var(--white);position:relative;}
.cal-day:hover{border-color:var(--pink);}
.cal-day.today{border-color:var(--pink);background:var(--pink-light);}
.cal-day.empty{background:transparent;border-color:transparent;cursor:default;}
.cal-day .day-num{font-size:12px;font-weight:500;color:var(--gray-700);}
.cal-day.today .day-num{color:var(--pink);font-weight:600;}
.cal-day .dot{width:5px;height:5px;border-radius:50%;background:var(--pink);display:inline-block;margin:1px;}

/* ── STARS ─── */
.stars{display:flex;gap:3px;cursor:pointer;}
.star{font-size:16px;color:var(--gray-300);transition:color .15s;}
.star.active{color:#F4C542;}

/* ── ENT LIST ─── */
.ent-item{display:grid;grid-template-columns:1fr auto auto;align-items:center;gap:12px;padding:10px 14px;background:var(--beige);border-radius:10px;border:1px solid var(--gray-200);}
.ent-item .title{font-size:13px;font-weight:500;}
.ent-item .genre{font-size:11px;color:var(--gray-500);}
.ent-item button{background:none;border:none;cursor:pointer;color:var(--gray-500);font-size:14px;padding:4px;border-radius:4px;transition:color .15s;}
.ent-item button:hover{color:#e05;}

/* ── CHECKLIST ITEMS ─── */
.check-item{display:flex;align-items:center;gap:10px;padding:7px 10px;background:var(--beige);border-radius:8px;border:1px solid var(--gray-200);margin-bottom:5px;}
.check-item input[type="checkbox"]{accent-color:var(--pink);width:15px;height:15px;flex-shrink:0;}
.check-item .item-text{flex:1;font-size:13px;}
.check-item .item-text.done{text-decoration:line-through;color:var(--gray-500);}
.check-item button{background:none;border:none;cursor:pointer;color:var(--gray-300);font-size:13px;transition:color .15s;}
.check-item button:hover{color:#c0392b;}

/* ── ADD ROW ─── */
.add-row{display:flex;gap:8px;margin-top:10px;}
.add-row input{flex:1;}

/* ── DIVIDER ─── */
hr{border:none;border-top:1px solid var(--gray-200);margin:18px 0;}

/* ── DREAM BOARD ─── */
.dream-board{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;}
.dream-card{background:linear-gradient(135deg,var(--pink-light),var(--yellow-light));border:1px dashed var(--pink-mid);border-radius:12px;padding:16px;min-height:90px;position:relative;}
.dream-card textarea{background:transparent;border:none;resize:none;font-size:13px;min-height:60px;color:var(--black);width:100%;}
.dream-card textarea:focus{outline:none;}

/* ── DAILY PLANNER ─── */
.time-block{display:flex;gap:12px;align-items:flex-start;margin-bottom:8px;}
.time-label{font-size:11px;font-weight:500;color:var(--gray-500);min-width:46px;padding-top:2px;text-align:right;}
.time-input{flex:1;}
.time-input input{min-height:auto;padding:7px 10px;font-size:13px;}
.water-tracker{display:flex;gap:6px;flex-wrap:wrap;align-items:center;margin-top:8px;}
.water-cup{width:32px;height:32px;border:1.5px solid var(--gray-300);border-radius:8px;cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:17px;transition:all .15s;background:var(--beige);}
.water-cup.filled{background:#d4eeff;border-color:#90caf9;}
.yesno-btns{display:flex;gap:8px;margin-top:6px;}
.yesno-btn{padding:6px 18px;border-radius:20px;border:1.5px solid var(--gray-200);background:var(--white);cursor:pointer;font-size:12px;font-weight:500;transition:all .15s;}
.yesno-btn.yes.selected{background:#e8f5e9;border-color:#a5d6a7;color:#2e7d32;}
.yesno-btn.no.selected{background:#fce4ec;border-color:var(--pink-mid);color:#c2185b;}

/* ── ROUTINE GRID ─── */
.routine-tab-content{display:none;}
.routine-tab-content.active{display:block;}
.routine-row{display:flex;align-items:center;gap:10px;padding:8px 10px;border-radius:8px;border:1px solid var(--gray-200);background:var(--white);margin-bottom:6px;}
.routine-row input[type="checkbox"]{accent-color:var(--pink);width:15px;height:15px;flex-shrink:0;}
.routine-time-inp{width:70px!important;min-width:70px;flex-shrink:0;}
.routine-desc{flex:1;}
.routine-row .del-btn{background:none;border:none;cursor:pointer;color:var(--gray-300);font-size:13px;transition:color .15s;}
.routine-row .del-btn:hover{color:#c0392b;}

/* ── CUSTOM SECTIONS ─── */
.custom-section-card{background:var(--white);border:1px solid var(--gray-200);border-radius:12px;padding:18px 20px;margin-bottom:14px;position:relative;}
.custom-section-card .cs-title{font-family:'Cormorant Garamond',serif;font-size:18px;font-weight:600;color:var(--pink);margin-bottom:12px;display:flex;align-items:center;gap:8px;}
.custom-section-card .del-cs{position:absolute;top:14px;right:16px;background:none;border:none;cursor:pointer;color:var(--gray-300);font-size:14px;}
.custom-section-card .del-cs:hover{color:#c0392b;}

/* ── PRAYER ITEM ─── */
.prayer-item{display:flex;align-items:flex-start;gap:10px;padding:8px 12px;background:var(--beige);border-radius:8px;border:1px solid var(--gray-200);margin-bottom:6px;}
.prayer-item input[type="checkbox"]{accent-color:var(--pink);margin-top:2px;width:14px;height:14px;flex-shrink:0;}
.prayer-item .pt{flex:1;font-size:13px;}
.prayer-item .pt.answered{text-decoration:line-through;color:var(--gray-500);}
.prayer-item button{background:none;border:none;cursor:pointer;color:var(--gray-300);font-size:12px;}
.prayer-item button:hover{color:#c0392b;}

/* ── QUOTE ITEM ─── */
.quote-item{padding:10px 14px;margin-bottom:6px;background:var(--beige);border-radius:8px;border-left:3px solid var(--yellow);display:flex;justify-content:space-between;align-items:center;gap:12px;}
.quote-item span{font-style:italic;font-size:13px;color:var(--gray-700);}
.quote-item button{background:none;border:none;cursor:pointer;color:var(--gray-500);}

/* ── MOBILE ─── */
#menu-toggle{display:none;position:fixed;top:14px;left:14px;z-index:200;background:var(--white);border:1px solid var(--gray-200);border-radius:8px;width:38px;height:38px;align-items:center;justify-content:center;cursor:pointer;font-size:18px;box-shadow:var(--shadow);}

/* ── PRINT ─── */
@media print{
  #sidebar,#menu-toggle{display:none!important;}
  #main{margin-left:0;padding:20px;}
  .section{display:block!important;page-break-after:always;}
  .card{box-shadow:none;}
  .btn,.btn-pdf{display:none;}
}
@media(max-width:768px){
  #menu-toggle{display:flex;}
  #sidebar{transform:translateX(-100%);}
  #sidebar.open{transform:translateX(0);}
  #main{margin-left:0;padding:20px 16px;}
  .grid-2,.grid-3{grid-template-columns:1fr;}
}

/* ── VERSE BANNER ─── */
.verse-banner{background:linear-gradient(135deg,var(--pink-light),var(--yellow-light));border:1px solid var(--pink-mid);border-radius:14px;padding:18px 22px;margin-bottom:22px;text-align:center;}
.verse-banner blockquote{font-family:'Cormorant Garamond',serif;font-size:16px;font-style:italic;color:var(--black);line-height:1.6;}
.verse-banner cite{font-size:11px;color:var(--gray-500);display:block;margin-top:6px;letter-spacing:.06em;text-transform:uppercase;}

/* ── ANNUAL AREAS ─── */
.life-areas{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;}
.area-card{background:var(--white);border:1px solid var(--gray-200);border-radius:12px;padding:16px;transition:border-color .2s;}
.area-card:hover{border-color:var(--pink-mid);}
.area-icon{font-size:22px;margin-bottom:6px;}
.area-label{font-size:11px;font-weight:500;text-transform:uppercase;letter-spacing:.06em;color:var(--gray-500);margin-bottom:8px;}
.area-card textarea{min-height:70px;font-size:12px;}

/* ── OVERVIEW STATS ─── */
.stat-row{display:flex;gap:12px;margin-bottom:20px;}
.stat-card{flex:1;background:var(--white);border:1px solid var(--gray-200);border-radius:12px;padding:14px 16px;text-align:center;}
.stat-num{font-family:'Cormorant Garamond',serif;font-size:28px;font-weight:600;color:var(--pink);}
.stat-label{font-size:11px;color:var(--gray-500);text-transform:uppercase;letter-spacing:.06em;margin-top:2px;}

/* ── SLEEP TRACKER ─── */
.sleep-time-row{display:flex;gap:12px;align-items:flex-end;flex-wrap:wrap;}
.sleep-time-row .field{flex:1;min-width:120px;}
.sleep-result{display:flex;align-items:center;gap:10px;padding:12px 16px;background:linear-gradient(135deg,var(--beige),var(--pink-light));border:1px solid var(--pink-mid);border-radius:12px;margin:10px 0;}
.sleep-result .hours{font-family:'Cormorant Garamond',serif;font-size:32px;font-weight:600;color:var(--pink);}
.sleep-result .hours-label{font-size:11px;color:var(--gray-500);text-transform:uppercase;letter-spacing:.06em;}
.sleep-quality-stars{display:flex;gap:6px;margin-top:6px;}
.sleep-star{font-size:22px;cursor:pointer;color:var(--gray-300);transition:all .15s;}
.sleep-star.lit{color:#F4C542;}
.sleep-bar-chart{display:flex;align-items:flex-end;gap:3px;height:80px;padding-top:8px;}
.sleep-bar-wrap{display:flex;flex-direction:column;align-items:center;gap:3px;flex:1;}
.sleep-bar{width:100%;background:var(--pink);border-radius:4px 4px 0 0;min-height:2px;transition:height .3s ease;cursor:default;position:relative;}
.sleep-bar:hover::after{content:attr(data-tip);position:absolute;bottom:calc(100% + 4px);left:50%;transform:translateX(-50%);background:var(--black);color:#fff;font-size:10px;padding:3px 7px;border-radius:5px;white-space:nowrap;pointer-events:none;}
.sleep-bar-day{font-size:9px;color:var(--gray-500);text-align:center;}
.sleep-ideal-line{position:relative;}

/* ── SYNC STATUS ─── */
.sync-badge{display:inline-flex;align-items:center;gap:5px;padding:4px 10px;border-radius:20px;font-size:11px;font-weight:500;}
.sync-ok{background:#e8f5e9;color:#2e7d32;border:1px solid #a5d6a7;}
.sync-local{background:var(--yellow-light);color:#7a6000;border:1px solid var(--yellow);}
.sync-saving{background:var(--pink-light);color:var(--pink);border:1px solid var(--pink-mid);}
.sync-err{background:#fce4ec;color:#c62828;border:1px solid #ef9a9a;}
.sync-dot{width:7px;height:7px;border-radius:50%;background:currentColor;}
</style>
</head>
<body>

<button id="menu-toggle" onclick="toggleSidebar()">☰</button>

<!-- ══ SIDEBAR ══════════════════════════════════════════ -->
<nav id="sidebar">
  <div class="sidebar-logo">
    <h1>Meu Planner ✨</h1>
    <p id="sidebar-year-label">organização com propósito</p>
  </div>

  <div class="sidebar-nav">
    <div class="nav-section-label">Planejamento</div>
    <div class="nav-item active" onclick="showSection('annual')">
      <span class="icon">🌸</span> Planejamento Anual
    </div>
    <div class="nav-item" onclick="showSection('monthly')">
      <span class="icon">🗓️</span> Planejamento Mensal
    </div>
    <div class="nav-item" onclick="showSection('daily')">
      <span class="icon">☀️</span> Dia a Dia
    </div>

    <div class="nav-section-label">Crescimento</div>
    <div class="nav-item" onclick="showSection('habits')">
      <span class="icon">✅</span> Hábitos
    </div>
    <div class="nav-item" onclick="showSection('routines')">
      <span class="icon">🔄</span> Rotinas
    </div>
    <div class="nav-item" onclick="showSection('devotional')">
      <span class="icon">🙏</span> Devocional
    </div>

    <div class="nav-section-label">Vida & Memórias</div>
    <div class="nav-item" onclick="showSection('diary')">
      <span class="icon">📖</span> Diário Pessoal
    </div>
    <div class="nav-item" onclick="showSection('entertainment')">
      <span class="icon">🎬</span> Entretenimento
    </div>
    <div class="nav-item" onclick="showSection('extras')">
      <span class="icon">💛</span> Extras & Notas
    </div>

    <div class="nav-section-label">Configurações</div>
    <div class="nav-item" onclick="showSection('customize')">
      <span class="icon">⚙️</span> Personalizar
    </div>
  </div>

  <div class="sidebar-bottom">
    <button class="btn-pdf" onclick="exportPDF()">🖨️ Exportar PDF</button>
    <div style="display:flex;justify-content:center;">
      <span class="sync-badge sync-local" id="sync-status">
        <span class="sync-dot"></span> <span id="sync-text">Salvando local</span>
      </span>
    </div>
    <div class="sidebar-year" id="sidebar-date-display"></div>
  </div>
</nav>

<!-- ══ MAIN ══════════════════════════════════════════════ -->
<main id="main">

  <!-- ══ ANUAL ══════════════════════════════════════════ -->
  <section id="annual" class="section active">
    <div class="sec-header">
      <span class="emoji">🌸</span>
      <div>
        <h2>Planejamento Anual</h2>
        <p id="annual-subtitle">Visão, metas e sonhos para o ano</p>
      </div>
    </div>

    <div class="verse-banner">
      <blockquote>"Porque eu sei os planos que tenho para vocês, planos de fazê-los prosperar e não de causar dano, planos de dar a vocês esperança e um futuro."</blockquote>
      <cite>Jeremias 29:11</cite>
    </div>

    <div class="grid-2">
      <div class="card">
        <div class="card-title"><span>🎯</span> Palavra do Ano</div>
        <div class="field">
          <label>Minha palavra / intenção para este ano</label>
          <input type="text" id="annual-palavra" placeholder="Ex: Constância, Fé, Florescimento..." oninput="saveAnnual()"/>
        </div>
        <div class="field">
          <label>Por que escolhi essa palavra?</label>
          <textarea id="annual-why" placeholder="Reflita sobre sua escolha..." rows="3" oninput="saveAnnual()"></textarea>
        </div>
      </div>
      <div class="card">
        <div class="card-title"><span>✨</span> Propósito do Ano</div>
        <div class="field">
          <label>Minha declaração de propósito</label>
          <textarea id="annual-proposito" placeholder="Este ano eu escolho..." rows="3" oninput="saveAnnual()"></textarea>
        </div>
        <div class="field">
          <label>Versículo que me guia neste ano</label>
          <input type="text" id="annual-versiculo" placeholder="Ex: Filipenses 4:13" oninput="saveAnnual()"/>
        </div>
      </div>
    </div>

    <!-- Áreas da Vida -->
    <div class="card">
      <div class="card-title"><span>🌿</span> Áreas da Vida — Metas e Intenções</div>
      <div class="life-areas" id="life-areas-grid">
        <!-- generated by JS -->
      </div>
    </div>

    <!-- Sonhos e Metas -->
    <div class="grid-2">
      <div class="card">
        <div class="card-title"><span>🌈</span> Quadro dos Sonhos</div>
        <p style="font-size:12px;color:var(--gray-500);margin-bottom:14px;">Escreva seus sonhos, lugares que quer ir, coisas que quer conquistar ✨</p>
        <div class="dream-board" id="dream-board"></div>
        <div style="margin-top:12px;"><button class="btn btn-outline btn-sm" onclick="addDreamCard()">+ Adicionar sonho</button></div>
      </div>

      <div>
        <div class="card">
          <div class="card-title"><span>📋</span> Top 10 Metas do Ano</div>
          <div id="annual-goals-list"></div>
          <div class="add-row">
            <input type="text" id="new-annual-goal" placeholder="Adicionar meta..."/>
            <button class="btn btn-pink btn-sm" onclick="addAnnualGoal()">+</button>
          </div>
        </div>
        <div class="card">
          <div class="card-title"><span>📊</span> Visão por Trimestre</div>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;" id="quarters-grid">
            <!-- generated by JS -->
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ══ MENSAL ══════════════════════════════════════════ -->
  <section id="monthly" class="section">
    <div class="sec-header">
      <span class="emoji">🗓️</span>
      <div>
        <h2>Planejamento Mensal</h2>
        <p>Organize seu mês com intenção e leveza</p>
      </div>
    </div>

    <div class="pill-tabs" id="month-tabs"></div>

    <div class="grid-2">
      <!-- Calendário -->
      <div class="card">
        <div class="card-title"><span>📆</span> Calendário</div>
        <div class="cal-nav">
          <button class="btn btn-outline btn-sm" onclick="prevMonth()">‹</button>
          <h3 id="cal-title"></h3>
          <button class="btn btn-outline btn-sm" onclick="nextMonth()">›</button>
        </div>
        <div class="cal-grid">
          <div class="cal-day-header">Dom</div><div class="cal-day-header">Seg</div>
          <div class="cal-day-header">Ter</div><div class="cal-day-header">Qua</div>
          <div class="cal-day-header">Qui</div><div class="cal-day-header">Sex</div>
          <div class="cal-day-header">Sáb</div>
        </div>
        <div class="cal-grid" id="cal-body" style="margin-top:6px;"></div>
        <div id="day-events-panel" style="display:none;margin-top:14px;padding-top:14px;border-top:1px solid var(--gray-200);">
          <div class="card-title" style="margin-bottom:10px;"><span>📌</span> Dia <span id="selected-day-label"></span></div>
          <div class="add-row">
            <input type="text" id="new-event-input" placeholder="Evento, compromisso..."/>
            <button class="btn btn-pink btn-sm" onclick="addEvent()">+</button>
          </div>
          <div id="events-list" style="margin-top:8px;"></div>
        </div>
      </div>

      <!-- Lateral direita -->
      <div>
        <div class="card">
          <div class="card-title"><span>🌟</span> Metas do Mês</div>
          <div id="monthly-goals-list"></div>
          <div class="add-row">
            <input type="text" id="new-monthly-goal" placeholder="Meta deste mês..."/>
            <button class="btn btn-pink btn-sm" onclick="addMonthlyGoal()">+</button>
          </div>
        </div>
        <div class="card">
          <div class="card-title"><span>⭐</span> Prioridades do Mês</div>
          <div id="monthly-prio-list"></div>
          <div class="add-row">
            <input type="text" id="new-prio" placeholder="Adicionar prioridade..."/>
            <button class="btn btn-pink btn-sm" onclick="addMonthlyItem('prio')">+</button>
          </div>
        </div>
        <div class="card">
          <div class="card-title"><span>💬</span> Reflexão do Mês</div>
          <div class="field">
            <label>Palavra-chave do mês</label>
            <input type="text" id="monthly-palavra" placeholder="Ex: Foco, Leveza, Gratidão..." oninput="saveMonthly()"/>
          </div>
          <div class="field">
            <label>Intenção / Afirmação do mês</label>
            <textarea id="monthly-intencao" placeholder="Este mês eu escolho..." rows="3" oninput="saveMonthly()"></textarea>
          </div>
          <div class="field">
            <label>Compromissos com a fé neste mês</label>
            <textarea id="monthly-fe" placeholder="Ex: Ir à igreja, ler o Salmo 91, jejum..." rows="2" oninput="saveMonthly()"></textarea>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ══ DIA A DIA ══════════════════════════════════════ -->
  <section id="daily" class="section">
    <div class="sec-header">
      <span class="emoji">☀️</span>
      <div>
        <h2>Dia a Dia</h2>
        <p>Planejamento diário + diário pessoal integrado</p>
      </div>
    </div>

    <div style="display:flex;align-items:center;gap:14px;margin-bottom:20px;">
      <div style="flex:0 0 auto;">
        <label>Data</label>
        <input type="date" id="daily-date" onchange="loadDaily()" style="width:160px;"/>
      </div>
      <div style="flex:1;">
        <div id="daily-day-label" style="font-family:'Cormorant Garamond',serif;font-size:22px;font-weight:600;color:var(--black);"></div>
      </div>
      <div>
        <button class="btn btn-outline btn-sm" onclick="prevDay()">‹ ontem</button>
        <button class="btn btn-outline btn-sm" onclick="nextDay()" style="margin-left:4px;">amanhã ›</button>
      </div>
    </div>

    <div class="grid-2">
      <!-- Coluna 1: Planejamento -->
      <div>
        <div class="card">
          <div class="card-title"><span>🎯</span> Foco Principal do Dia</div>
          <div class="field">
            <label>A coisa mais importante de hoje</label>
            <input type="text" id="daily-foco" placeholder="Meu foco de hoje é..." oninput="saveDaily()"/>
          </div>
          <div class="field">
            <label>Intenção do dia</label>
            <input type="text" id="daily-intencao" placeholder="Hoje eu escolho..." oninput="saveDaily()"/>
          </div>
        </div>

        <div class="card">
          <div class="card-title"><span>⏰</span> Agenda do Dia</div>
          <p style="font-size:11px;color:var(--gray-500);margin-bottom:12px;">Blocos de tempo — organize sua rotina</p>
          <div id="daily-schedule">
            <!-- rendered by JS -->
          </div>
        </div>

        <div class="card">
          <div class="card-title"><span>✅</span> Lista de Tarefas</div>
          <div id="daily-tasks-list"></div>
          <div class="add-row">
            <input type="text" id="new-daily-task" placeholder="Adicionar tarefa..." onkeydown="if(event.key==='Enter')addDailyTask()"/>
            <button class="btn btn-pink btn-sm" onclick="addDailyTask()">+</button>
          </div>
        </div>
      </div>

      <!-- Coluna 2: Diário + Espiritual -->
      <div>
        <div class="card">
          <div class="card-title"><span>🌿</span> Check Espiritual</div>
          <div class="field">
            <label>Fez leitura bíblica hoje?</label>
            <div class="yesno-btns">
              <button class="yesno-btn yes" id="daily-leitura-sim" onclick="setDailyCheck('leitura','sim')">✓ Sim</button>
              <button class="yesno-btn no" id="daily-leitura-nao" onclick="setDailyCheck('leitura','nao')">✗ Não</button>
            </div>
          </div>
          <div class="field">
            <label>Fez devocional hoje?</label>
            <div class="yesno-btns">
              <button class="yesno-btn yes" id="daily-devo-sim" onclick="setDailyCheck('devo','sim')">✓ Sim</button>
              <button class="yesno-btn no" id="daily-devo-nao" onclick="setDailyCheck('devo','nao')">✗ Não</button>
            </div>
          </div>
          <div class="field">
            <label>Orou hoje?</label>
            <div class="yesno-btns">
              <button class="yesno-btn yes" id="daily-orou-sim" onclick="setDailyCheck('orou','sim')">✓ Sim</button>
              <button class="yesno-btn no" id="daily-orou-nao" onclick="setDailyCheck('orou','nao')">✗ Não</button>
            </div>
          </div>
          <div class="field">
            <label>Copo d'água bebidos <span id="water-count-label" style="color:var(--pink);">0/8</span></label>
            <div class="water-tracker" id="water-tracker"></div>
          </div>
        </div>

        <div class="card">
          <div class="card-title"><span>🌙</span> Sono</div>
          <div class="sleep-time-row">
            <div class="field">
              <label>Deitei às</label>
              <input type="time" id="daily-sleep-start" oninput="calcSleep()"/>
            </div>
            <div class="field">
              <label>Acordei às</label>
              <input type="time" id="daily-sleep-end" oninput="calcSleep()"/>
            </div>
          </div>
          <div class="sleep-result" id="sleep-result" style="display:none;">
            <div>
              <div class="hours" id="sleep-hours-display">—</div>
              <div class="hours-label">horas dormidas</div>
            </div>
            <div id="sleep-quality-indicator" style="font-size:22px;"></div>
          </div>
          <div class="field" style="margin-top:8px;">
            <label>Qualidade do sono</label>
            <div class="sleep-quality-stars" id="sleep-quality-stars">
              <span class="sleep-star" onclick="setSleepQuality(1)" data-q="1">★</span>
              <span class="sleep-star" onclick="setSleepQuality(2)" data-q="2">★</span>
              <span class="sleep-star" onclick="setSleepQuality(3)" data-q="3">★</span>
              <span class="sleep-star" onclick="setSleepQuality(4)" data-q="4">★</span>
              <span class="sleep-star" onclick="setSleepQuality(5)" data-q="5">★</span>
            </div>
          </div>
          <div class="field">
            <label>Observações sobre o sono</label>
            <input type="text" id="daily-sleep-note" placeholder="Ex: acordei no meio da noite, sonhei..." oninput="saveDaily()"/>
          </div>
        </div>

        <div class="card">
          <div class="card-title"><span>📊</span> Sono — Últimos 14 dias</div>
          <div style="font-size:11px;color:var(--gray-500);margin-bottom:10px;">Linha ideal: 8h · Rosa escuro = &lt;6h · Rosa = 6–8h · Verde = 8h+</div>
          <div class="sleep-bar-chart" id="sleep-chart"></div>
        </div>

        <div class="card">
          <div class="card-title"><span>💭</span> Como estou me sentindo?</div>
          <div class="field">
            <label>Humor do dia</label>
            <div class="mood-picker" id="daily-mood-picker">
              <span class="mood-btn" onclick="setDailyMood('😊 Feliz')">😊 Feliz</span>
              <span class="mood-btn" onclick="setDailyMood('🌸 Leve')">🌸 Leve</span>
              <span class="mood-btn" onclick="setDailyMood('😌 Tranquila')">😌 Tranquila</span>
              <span class="mood-btn" onclick="setDailyMood('😔 Triste')">😔 Triste</span>
              <span class="mood-btn" onclick="setDailyMood('😤 Frustrada')">😤 Frustrada</span>
              <span class="mood-btn" onclick="setDailyMood('🥱 Cansada')">🥱 Cansada</span>
            </div>
          </div>
        </div>

        <div class="card">
          <div class="card-title"><span>📝</span> Diário do Dia</div>
          <div class="field">
            <label>Resumo / Como foi meu dia</label>
            <textarea id="daily-resumo" placeholder="O que aconteceu hoje, como me senti..." rows="4" oninput="saveDaily()"></textarea>
          </div>
          <div class="field">
            <label>3 coisas pelas quais sou grata hoje 🤍</label>
            <textarea id="daily-gratidao" placeholder="1. &#10;2. &#10;3." rows="3" oninput="saveDaily()"></textarea>
          </div>
          <div class="field">
            <label>O que quero levar para amanhã</label>
            <textarea id="daily-amanha" placeholder="Intenção, tarefa importante..." rows="2" oninput="saveDaily()"></textarea>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ══ HÁBITOS ══════════════════════════════════════════ -->
  <section id="habits" class="section">
    <div class="sec-header">
      <span class="emoji">✅</span>
      <div>
        <h2>Rastreador de Hábitos</h2>
        <p>Pequenas ações diárias constroem grandes transformações</p>
      </div>
    </div>

    <!-- Vista toggle -->
    <div class="pill-tabs">
      <span class="pill-tab active" onclick="switchHabitView('monthly', this)">📅 Visão Mensal</span>
      <span class="pill-tab" onclick="switchHabitView('weekly', this)">📆 Visão Semanal</span>
    </div>

    <!-- ── MENSAL ── -->
    <div id="habit-view-monthly">
      <div class="card">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:16px;">
          <div class="card-title" style="margin:0;"><span>📊</span> Hábitos — <span id="habit-month-label"></span></div>
          <div style="display:flex;gap:8px;align-items:center;">
            <select id="habit-month-sel" onchange="renderHabitTracker()" style="width:auto;font-size:12px;">
              <option value="0">Janeiro</option><option value="1">Fevereiro</option>
              <option value="2">Março</option><option value="3">Abril</option>
              <option value="4">Maio</option><option value="5">Junho</option>
              <option value="6">Julho</option><option value="7">Agosto</option>
              <option value="8">Setembro</option><option value="9">Outubro</option>
              <option value="10">Novembro</option><option value="11">Dezembro</option>
            </select>
            <button class="btn btn-pink btn-sm" onclick="addHabit()">+ Hábito</button>
          </div>
        </div>
        <div id="habit-tracker-wrap" style="overflow-x:auto;"></div>
      </div>
      <div class="card">
        <div class="card-title"><span>📈</span> Progresso do Mês</div>
        <div id="habit-progress"></div>
      </div>
    </div>

    <!-- ── SEMANAL ── -->
    <div id="habit-view-weekly" style="display:none;">
      <div class="card">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:16px;">
          <div class="card-title" style="margin:0;"><span>📆</span> Semana <span id="week-range-label"></span></div>
          <div style="display:flex;gap:8px;">
            <button class="btn btn-outline btn-sm" onclick="prevWeek()">‹ Anterior</button>
            <button class="btn btn-outline btn-sm" onclick="currentWeek()">Hoje</button>
            <button class="btn btn-outline btn-sm" onclick="nextWeek()">Próxima ›</button>
          </div>
        </div>
        <div class="weekly-grid">
          <table class="weekly-table" id="weekly-habit-table"></table>
        </div>
      </div>
      <div class="card">
        <div class="card-title"><span>🌟</span> Resumo da Semana</div>
        <div id="weekly-summary"></div>
      </div>
    </div>
  </section>

  <!-- ══ ROTINAS ══════════════════════════════════════════ -->
  <section id="routines" class="section">
    <div class="sec-header">
      <span class="emoji">🔄</span>
      <div>
        <h2>Rotinas</h2>
        <p>Crie suas rotinas personalizadas de forma visual</p>
      </div>
    </div>

    <div class="pill-tabs" id="routine-tabs-nav">
      <span class="pill-tab active" onclick="switchRoutineTab('morning', this)">🌅 Manhã</span>
      <span class="pill-tab" onclick="switchRoutineTab('afternoon', this)">☀️ Tarde</span>
      <span class="pill-tab" onclick="switchRoutineTab('evening', this)">🌙 Noite</span>
      <span class="pill-tab" onclick="switchRoutineTab('weekly', this)">📅 Semanal</span>
      <button class="btn btn-outline btn-sm" onclick="addRoutineTab()" style="margin-left:6px;">+ Nova Rotina</button>
    </div>

    <div id="routine-morning" class="routine-tab-content active">
      <div class="card">
        <div class="card-title"><span>🌅</span> Rotina da Manhã</div>
        <p style="font-size:12px;color:var(--gray-500);margin-bottom:14px;">Como começo meu dia com propósito e paz</p>
        <div id="routine-morning-items"></div>
        <div class="add-row" style="margin-top:12px;">
          <input type="text" id="new-morning-time" placeholder="07:00" style="width:70px;min-width:70px;flex:none;"/>
          <input type="text" id="new-morning-desc" placeholder="Ex: Ler a Bíblia, Tomar café..." onkeydown="if(event.key==='Enter')addRoutineItem('morning')"/>
          <button class="btn btn-pink btn-sm" onclick="addRoutineItem('morning')">+</button>
        </div>
      </div>
    </div>

    <div id="routine-afternoon" class="routine-tab-content">
      <div class="card">
        <div class="card-title"><span>☀️</span> Rotina da Tarde</div>
        <div id="routine-afternoon-items"></div>
        <div class="add-row" style="margin-top:12px;">
          <input type="text" id="new-afternoon-time" placeholder="13:00" style="width:70px;min-width:70px;flex:none;"/>
          <input type="text" id="new-afternoon-desc" placeholder="Atividade da tarde..." onkeydown="if(event.key==='Enter')addRoutineItem('afternoon')"/>
          <button class="btn btn-pink btn-sm" onclick="addRoutineItem('afternoon')">+</button>
        </div>
      </div>
    </div>

    <div id="routine-evening" class="routine-tab-content">
      <div class="card">
        <div class="card-title"><span>🌙</span> Rotina da Noite</div>
        <div id="routine-evening-items"></div>
        <div class="add-row" style="margin-top:12px;">
          <input type="text" id="new-evening-time" placeholder="21:00" style="width:70px;min-width:70px;flex:none;"/>
          <input type="text" id="new-evening-desc" placeholder="Ritual noturno..." onkeydown="if(event.key==='Enter')addRoutineItem('evening')"/>
          <button class="btn btn-pink btn-sm" onclick="addRoutineItem('evening')">+</button>
        </div>
      </div>
    </div>

    <div id="routine-weekly" class="routine-tab-content">
      <div class="card">
        <div class="card-title"><span>📅</span> Rotina Semanal</div>
        <p style="font-size:12px;color:var(--gray-500);margin-bottom:14px;">Rituais recorrentes da semana</p>
        <div id="routine-weekly-items"></div>
        <div class="add-row" style="margin-top:12px;">
          <input type="text" id="new-weekly-time" placeholder="Seg" style="width:70px;min-width:70px;flex:none;"/>
          <input type="text" id="new-weekly-desc" placeholder="Ex: Segunda — Planejamento semanal..." onkeydown="if(event.key==='Enter')addRoutineItem('weekly')"/>
          <button class="btn btn-pink btn-sm" onclick="addRoutineItem('weekly')">+</button>
        </div>
      </div>
    </div>

    <!-- Custom routine tabs container -->
    <div id="custom-routine-panels"></div>
  </section>

  <!-- ══ DEVOCIONAL ══════════════════════════════════════ -->
  <section id="devotional" class="section">
    <div class="sec-header">
      <span class="emoji">🙏</span>
      <div>
        <h2>Devocional</h2>
        <p>Momento de silêncio, oração e conexão com Deus</p>
      </div>
    </div>

    <div style="display:flex;gap:14px;align-items:flex-end;margin-bottom:20px;flex-wrap:wrap;">
      <div>
        <label>Data</label>
        <input type="date" id="devo-date" onchange="loadDevocional()" style="width:160px;"/>
      </div>
      <div style="flex:1;text-align:right;">
        <span id="devo-streak" class="badge">🔥 Sequência: 0 dias</span>
      </div>
    </div>

    <!-- Tabs -->
    <div class="pill-tabs">
      <span class="pill-tab active" onclick="switchDevoTab('estudo', this)">📖 Estudo Bíblico</span>
      <span class="pill-tab" onclick="switchDevoTab('oracao', this)">🕊️ Oração</span>
      <span class="pill-tab" onclick="switchDevoTab('propositos', this)">🌿 Propósitos</span>
    </div>

    <!-- Estudo -->
    <div id="devo-tab-estudo">
      <div class="grid-2">
        <div class="card">
          <div class="card-title"><span>📖</span> Passagem Bíblica</div>
          <div class="field">
            <label>Referência</label>
            <input type="text" id="devo-ref" placeholder="Ex: João 15:5" oninput="saveDevocional()"/>
          </div>
          <div class="field">
            <label>Texto / Versículo principal</label>
            <textarea id="devo-texto" placeholder="Escreva o versículo ou trecho lido..." rows="4" oninput="saveDevocional()"></textarea>
          </div>
          <div class="field">
            <label>O que aprendi / Deus me falou</label>
            <textarea id="devo-resumo" placeholder="Reflexão sobre a leitura de hoje..." rows="4" oninput="saveDevocional()"></textarea>
          </div>
        </div>
        <div class="card">
          <div class="card-title"><span>💛</span> Reflexão Pessoal</div>
          <div class="field">
            <label>Como aplicar na minha vida?</label>
            <textarea id="devo-aplicacao" placeholder="Como isso muda minha semana?" rows="3" oninput="saveDevocional()"></textarea>
          </div>
          <div class="field">
            <label>Como estou espiritualmente?</label>
            <textarea id="devo-reflexao" placeholder="Meu estado espiritual hoje..." rows="3" oninput="saveDevocional()"></textarea>
          </div>
          <div class="field">
            <label>Palavra que Deus colocou no meu coração</label>
            <input type="text" id="devo-palavra" placeholder="Ex: Paciência, Confiança..." oninput="saveDevocional()"/>
          </div>
        </div>
      </div>
    </div>

    <!-- Oração -->
    <div id="devo-tab-oracao" style="display:none;">
      <div class="grid-2">
        <div>
          <div class="card">
            <div class="card-title"><span>🤍</span> Gratidão</div>
            <div class="field">
              <textarea id="devo-gratidao" placeholder="Pelo que sou grata hoje... Obrigada, Senhor, por..." rows="4" oninput="saveDevocional()"></textarea>
            </div>
          </div>
          <div class="card">
            <div class="card-title"><span>🙌</span> Pedidos</div>
            <div class="field">
              <label>O que deposito nas mãos de Deus</label>
              <textarea id="devo-pedidos" placeholder="Entrego nas tuas mãos, Senhor..." rows="3" oninput="saveDevocional()"></textarea>
            </div>
            <div class="field">
              <label>Por quem estou intercedendo</label>
              <textarea id="devo-inter" placeholder="Intercessão por família, amigos..." rows="3" oninput="saveDevocional()"></textarea>
            </div>
          </div>
        </div>
        <div>
          <div class="card">
            <div class="card-title"><span>📋</span> Lista de Pedidos de Oração</div>
            <p style="font-size:11px;color:var(--gray-500);margin-bottom:12px;">Marque como respondido quando Deus agir ✓</p>
            <div id="prayer-requests-list"></div>
            <div class="add-row">
              <input type="text" id="new-prayer" placeholder="Pedido de oração..."/>
              <button class="btn btn-pink btn-sm" onclick="addPrayerRequest()">+</button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Propósitos -->
    <div id="devo-tab-propositos" style="display:none;">
      <div class="grid-2">
        <div class="card">
          <div class="card-title"><span>🌿</span> Propósitos da Semana</div>
          <div class="field">
            <label>Semana de <span id="week-dates-label"></span></label>
            <textarea id="devo-proposito-semana" placeholder="O que quero viver e praticar esta semana na minha fé..." rows="4" oninput="saveDevocional()"></textarea>
          </div>
          <div class="field">
            <label>Versículo da semana</label>
            <input type="text" id="devo-versiculo-semana" placeholder="Ex: Isaías 41:10" oninput="saveDevocional()"/>
          </div>
        </div>
        <div class="card">
          <div class="card-title"><span>🌸</span> Propósitos do Mês</div>
          <div class="field">
            <label>Intenções espirituais deste mês</label>
            <textarea id="devo-proposito-mes" placeholder="Este mês quero crescer em..." rows="4" oninput="saveDevocional()"></textarea>
          </div>
          <div class="field">
            <label>Disciplinas espirituais que quero praticar</label>
            <div id="devo-disciplinas-list"></div>
            <div class="add-row">
              <input type="text" id="new-devo-disc" placeholder="Ex: Jejum, Meditação, Louvores..."/>
              <button class="btn btn-yellow btn-sm" onclick="addDevoDisciplina()">+</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ══ DIÁRIO ══════════════════════════════════════════ -->
  <section id="diary" class="section">
    <div class="sec-header">
      <span class="emoji">📖</span>
      <div>
        <h2>Diário Pessoal</h2>
        <p>Registre seus dias, sentimentos e memórias preciosas</p>
      </div>
    </div>

    <div style="display:flex;align-items:center;gap:12px;margin-bottom:20px;flex-wrap:wrap;">
      <div>
        <label>Data</label>
        <input type="date" id="diary-date" onchange="loadDiary()" style="width:160px;"/>
      </div>
      <button class="btn btn-outline btn-sm" onclick="prevDiaryDay()">‹ anterior</button>
      <button class="btn btn-outline btn-sm" onclick="nextDiaryDay()">próximo ›</button>
      <span id="diary-entries-count" class="badge-yellow badge" style="margin-left:auto;"></span>
    </div>

    <div class="grid-2">
      <div>
        <div class="card">
          <div class="card-title"><span>☀️</span> Como foi meu dia?</div>
          <div class="field">
            <label>Humor</label>
            <div class="mood-picker" id="diary-mood-picker">
              <span class="mood-btn" onclick="selectMood('😊 Feliz')">😊 Feliz</span>
              <span class="mood-btn" onclick="selectMood('🌸 Leve')">🌸 Leve</span>
              <span class="mood-btn" onclick="selectMood('😌 Tranquila')">😌 Tranquila</span>
              <span class="mood-btn" onclick="selectMood('😔 Triste')">😔 Triste</span>
              <span class="mood-btn" onclick="selectMood('😤 Frustrada')">😤 Frustrada</span>
              <span class="mood-btn" onclick="selectMood('🥱 Cansada')">🥱 Cansada</span>
              <span class="mood-btn" onclick="selectMood('🥰 Amada')">🥰 Amada</span>
              <span class="mood-btn" onclick="selectMood('⚡ Animada')">⚡ Animada</span>
            </div>
          </div>
          <div class="field" style="margin-top:10px;">
            <label>Fez leitura bíblica?</label>
            <div style="display:flex;gap:8px;margin-top:4px;">
              <span class="mood-btn" id="leitura-sim" onclick="setLeitura('sim')">📖 Sim</span>
              <span class="mood-btn" id="leitura-nao" onclick="setLeitura('nao')">✗ Não</span>
            </div>
          </div>
        </div>
        <div class="card">
          <div class="card-title"><span>🌟</span> Destaques do Dia</div>
          <div class="field">
            <label>Momentos marcantes de hoje</label>
            <textarea id="diary-highlights" placeholder="O que foi especial hoje..." rows="3" oninput="saveDiary()"></textarea>
          </div>
          <div class="field">
            <label>O que estou lendo</label>
            <input type="text" id="diary-leitura" placeholder="Livro, Bíblia, artigo..." oninput="saveDiary()"/>
          </div>
        </div>
      </div>

      <div>
        <div class="card">
          <div class="card-title"><span>📝</span> Meu Diário</div>
          <div class="field">
            <label>Escrita livre — como foi meu dia</label>
            <textarea id="diary-resumo" placeholder="Escreva livremente sobre seu dia, seus sentimentos, histórias..." rows="6" oninput="saveDiary()"></textarea>
          </div>
        </div>
        <div class="card">
          <div class="card-title"><span>💛</span> Gratidão & Aprendizado</div>
          <div class="field">
            <label>3 coisas pela qual sou grata</label>
            <textarea id="diary-grat" placeholder="1. &#10;2. &#10;3." rows="3" oninput="saveDiary()"></textarea>
          </div>
          <div class="field">
            <label>O que aprendi hoje</label>
            <textarea id="diary-aprendizado" placeholder="Uma lição, insight ou percepção..." rows="2" oninput="saveDiary()"></textarea>
          </div>
          <div class="field">
            <label>Intenção para amanhã</label>
            <textarea id="diary-amanha" placeholder="Amanhã quero..." rows="2" oninput="saveDiary()"></textarea>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ══ ENTRETENIMENTO ══════════════════════════════════ -->
  <section id="entertainment" class="section">
    <div class="sec-header">
      <span class="emoji">🎬</span>
      <div>
        <h2>Entretenimento</h2>
        <p>Registro anual de livros, filmes e séries</p>
      </div>
    </div>

    <!-- Stats -->
    <div class="stat-row">
      <div class="stat-card">
        <div class="stat-num" id="ent-books-count">0</div>
        <div class="stat-label">📚 Livros</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" id="ent-movies-count">0</div>
        <div class="stat-label">🎬 Filmes</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" id="ent-series-count">0</div>
        <div class="stat-label">📺 Séries</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" id="ent-avg-rating">—</div>
        <div class="stat-label">⭐ Nota Média</div>
      </div>
    </div>

    <!-- Tabs -->
    <div class="pill-tabs">
      <span class="pill-tab active" onclick="switchEntTab('books', this)">📚 Livros</span>
      <span class="pill-tab" onclick="switchEntTab('movies', this)">🎬 Filmes</span>
      <span class="pill-tab" onclick="switchEntTab('series', this)">📺 Séries</span>
    </div>

    <!-- Books -->
    <div id="ent-books-section">
      <div class="card">
        <div class="card-title"><span>📚</span> Livros Lidos</div>
        <div class="add-row" style="margin-bottom:16px;">
          <input type="text" id="new-book" placeholder="Título do livro..."/>
          <input type="text" id="new-book-author" placeholder="Autora(a) / Gênero" style="max-width:180px;"/>
          <button class="btn btn-pink btn-sm" onclick="addEntItem('books')">+ Adicionar</button>
        </div>
        <div class="ent-list" id="books-list"></div>
      </div>
    </div>

    <!-- Movies -->
    <div id="ent-movies-section" style="display:none;">
      <div class="card">
        <div class="card-title"><span>🎬</span> Filmes Assistidos</div>
        <div class="add-row" style="margin-bottom:16px;">
          <input type="text" id="new-movie" placeholder="Nome do filme..."/>
          <input type="text" id="new-movie-genre" placeholder="Gênero" style="max-width:180px;"/>
          <button class="btn btn-pink btn-sm" onclick="addEntItem('movies')">+ Adicionar</button>
        </div>
        <div class="ent-list" id="movies-list"></div>
      </div>
    </div>

    <!-- Series -->
    <div id="ent-series-section" style="display:none;">
      <div class="card">
        <div class="card-title"><span>📺</span> Séries Assistidas</div>
        <div class="add-row" style="margin-bottom:16px;">
          <input type="text" id="new-series" placeholder="Nome da série..."/>
          <input type="text" id="new-series-genre" placeholder="Gênero" style="max-width:180px;"/>
          <button class="btn btn-pink btn-sm" onclick="addEntItem('series')">+ Adicionar</button>
        </div>
        <div class="ent-list" id="series-list"></div>
      </div>
    </div>
  </section>

  <!-- ══ EXTRAS ══════════════════════════════════════════ -->
  <section id="extras" class="section">
    <div class="sec-header">
      <span class="emoji">💛</span>
      <div>
        <h2>Extras & Notas</h2>
        <p>Wishlist, ideias, frases e notas livres</p>
      </div>
    </div>

    <div class="grid-2">
      <div>
        <div class="card">
          <div class="card-title"><span>🛍️</span> Wishlist</div>
          <div id="wishlist"></div>
          <div class="add-row">
            <input type="text" id="new-wish" placeholder="Algo que desejo..." onkeydown="if(event.key==='Enter')addWish()"/>
            <button class="btn btn-pink btn-sm" onclick="addWish()">+</button>
          </div>
        </div>
        <div class="card">
          <div class="card-title"><span>💡</span> Ideias</div>
          <div id="ideias-list"></div>
          <div class="add-row">
            <input type="text" id="new-ideia" placeholder="Minha ideia é..." onkeydown="if(event.key==='Enter')addIdeia()"/>
            <button class="btn btn-yellow btn-sm" onclick="addIdeia()">+</button>
          </div>
        </div>
      </div>
      <div>
        <div class="card">
          <div class="card-title"><span>💬</span> Frases que Amo</div>
          <div id="quotes-list"></div>
          <div class="add-row">
            <input type="text" id="new-quote" placeholder="Uma frase inspiradora..." onkeydown="if(event.key==='Enter')addQuote()"/>
            <button class="btn btn-outline btn-sm" onclick="addQuote()">+</button>
          </div>
        </div>
        <div class="card">
          <div class="card-title"><span>📄</span> Notas Livres</div>
          <textarea id="notas-livres" placeholder="Escreva livremente, sem regras..." rows="8" oninput="state.extras.notasLivres=this.value;save();"></textarea>
        </div>
      </div>
    </div>
  </section>

  <!-- ══ PERSONALIZAR ══════════════════════════════════ -->
  <section id="customize" class="section">
    <div class="sec-header">
      <span class="emoji">⚙️</span>
      <div>
        <h2>Personalizar</h2>
        <p>Adicione novas seções e tópicos ao seu planner</p>
      </div>
    </div>

    <div class="grid-2">
      <div class="card">
        <div class="card-title"><span>➕</span> Nova Seção Personalizada</div>
        <div class="field">
          <label>Emoji</label>
          <input type="text" id="cs-emoji" placeholder="✨" style="width:70px;" maxlength="2"/>
        </div>
        <div class="field">
          <label>Título da seção</label>
          <input type="text" id="cs-title" placeholder="Ex: Finanças, Saúde, Projetos..."/>
        </div>
        <div class="field">
          <label>Tipo de conteúdo</label>
          <select id="cs-type">
            <option value="text">📝 Texto livre</option>
            <option value="checklist">✅ Checklist</option>
            <option value="notes">📋 Bloco de notas com campos</option>
          </select>
        </div>
        <button class="btn btn-pink" onclick="addCustomSection()" style="width:100%;">Criar Seção</button>
      </div>

      <div class="card">
        <div class="card-title"><span>🎨</span> Dicas de Personalização</div>
        <div style="display:flex;flex-direction:column;gap:10px;">
          <div style="padding:10px 14px;background:var(--pink-light);border-radius:8px;border-left:3px solid var(--pink);">
            <div style="font-size:12px;font-weight:500;margin-bottom:2px;">Seções de texto livre</div>
            <div style="font-size:11px;color:var(--gray-700);">Ideal para metas financeiras, planejamento de viagens, projetos criativos</div>
          </div>
          <div style="padding:10px 14px;background:var(--yellow-light);border-radius:8px;border-left:3px solid var(--yellow);">
            <div style="font-size:12px;font-weight:500;margin-bottom:2px;">Checklists</div>
            <div style="font-size:11px;color:var(--gray-700);">Perfeito para listas de compras, tarefas por projeto, rituais</div>
          </div>
          <div style="padding:10px 14px;background:var(--beige);border-radius:8px;border-left:3px solid var(--gray-300);">
            <div style="font-size:12px;font-weight:500;margin-bottom:2px;">Blocos de notas</div>
            <div style="font-size:11px;color:var(--gray-700);">Ótimo para saúde, estudos, finanças com campos específicos</div>
          </div>
        </div>
      </div>
    </div>

    <div id="custom-sections-container">
      <!-- rendered by JS -->
    </div>
  </section>

</main>

<script>
// ─── FIREBASE SETUP ───────────────────────────────────────────────────────────
let db = null;
let firebaseReady = false;
let syncTimeout = null;

function initFirebase(){
  const cfg = window.FIREBASE_CONFIG;
  if(!cfg || cfg.apiKey === 'COLE_AQUI'){
    setSyncStatus('local');
    return;
  }
  try{
    firebase.initializeApp(cfg);
    db = firebase.firestore();
    firebaseReady = true;
    setSyncStatus('ok');
    loadFromFirebase();
  } catch(e){
    console.warn('Firebase erro:', e);
    setSyncStatus('err');
  }
}

function setSyncStatus(type){
  const badge = document.getElementById('sync-status');
  const text  = document.getElementById('sync-text');
  if(!badge) return;
  badge.className = 'sync-badge';
  if(type==='ok')    { badge.classList.add('sync-ok');    text.textContent='☁️ Sincronizado'; }
  if(type==='saving'){ badge.classList.add('sync-saving'); text.textContent='Salvando...'; }
  if(type==='local') { badge.classList.add('sync-local');  text.textContent='💾 Salvo local'; }
  if(type==='err')   { badge.classList.add('sync-err');    text.textContent='⚠️ Sem nuvem'; }
}

async function loadFromFirebase(){
  if(!firebaseReady) return;
  try{
    const doc = await db.collection('planners').doc(window.PLANNER_USER_ID).get();
    if(doc.exists){
      const data = doc.data();
      state = Object.assign(state, data);
      initAll();
    }
    setSyncStatus('ok');
  } catch(e){ console.warn('Load err', e); setSyncStatus('err'); }
}

// ─── STATE ────────────────────────────────────────────────────────────────────
const STORAGE_KEY = 'planner_v3_data';
let state = {
  annual: { palavra:'', why:'', proposito:'', versiculo:'', goals:[], lifeAreas:{}, quarters:{} },
  monthly: {},
  daily: {},
  habits: { list:[], checks:{} },
  routines: { morning:[], afternoon:[], evening:[], weekly:[], custom:{} },
  devotional: {},
  prayerRequests: [],
  diary: {},
  entertainment: { books:[], movies:[], series:[] },
  extras: { wishlist:[], ideias:[], quotes:[], notasLivres:'' },
  customSections: [],
  dreamCards: []
};

function save(){
  // always save locally first
  try{ localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }catch(e){}
  // debounce firebase save
  if(firebaseReady){
    setSyncStatus('saving');
    clearTimeout(syncTimeout);
    syncTimeout = setTimeout(()=>saveToFirebase(), 1500);
  }
}

async function saveToFirebase(){
  if(!firebaseReady) return;
  try{
    await db.collection('planners').doc(window.PLANNER_USER_ID).set(state);
    setSyncStatus('ok');
  } catch(e){ console.warn('Save err', e); setSyncStatus('err'); }
}

function load(){
  try{
    const d = localStorage.getItem(STORAGE_KEY);
    if(d){ const p = JSON.parse(d); state = Object.assign(state, p); }
  }catch(e){}
}

// ─── NAV ──────────────────────────────────────────────────────────────────────
function showSection(id){
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  const sec = document.getElementById(id);
  if(sec) sec.classList.add('active');
  document.querySelectorAll('.nav-item').forEach(n => {
    if(n.getAttribute('onclick') && n.getAttribute('onclick').includes("'"+id+"'")) n.classList.add('active');
  });
  if(id==='annual') renderAnnual();
  if(id==='monthly') renderMonthly();
  if(id==='daily'){ initDaily(); }
  if(id==='habits'){ renderHabitTracker(); renderWeeklyHabits(); }
  if(id==='routines') renderRoutines();
  if(id==='devotional'){ loadDevocional(); renderPrayerRequests(); renderDevoDisciplinas(); }
  if(id==='diary'){ initDiary(); updateDiaryCount(); }
  if(id==='entertainment') renderEntertainment();
  if(id==='extras') renderExtras();
  if(id==='customize') renderCustomSections();
  document.getElementById('sidebar').classList.remove('open');
}

function toggleSidebar(){ document.getElementById('sidebar').classList.toggle('open'); }

// ─── DATE UTILS ───────────────────────────────────────────────────────────────
const MONTHS_PT  = ['Janeiro','Fevereiro','Março','Abril','Maio','Junho','Julho','Agosto','Setembro','Outubro','Novembro','Dezembro'];
const DAYS_PT    = ['Domingo','Segunda-feira','Terça-feira','Quarta-feira','Quinta-feira','Sexta-feira','Sábado'];
const DAYS_SHORT = ['Dom','Seg','Ter','Qua','Qui','Sex','Sáb'];

function todayStr(){ return new Date().toISOString().slice(0,10); }
function dateLabel(ds){
  const [y,m,d] = ds.split('-').map(Number);
  const dt = new Date(y,m-1,d);
  return DAYS_PT[dt.getDay()] + ', ' + d + ' de ' + MONTHS_PT[m-1];
}

function initSidebar(){
  const now = new Date();
  document.getElementById('sidebar-year-label').textContent = now.getFullYear() + ' · organização com propósito';
  document.getElementById('sidebar-date-display').textContent = MONTHS_PT[now.getMonth()] + ' ' + now.getFullYear();
}

// ─── ANNUAL ───────────────────────────────────────────────────────────────────
const LIFE_AREAS = [
  {key:'fe',icon:'🙏',label:'Fé & Espiritualidade'},
  {key:'saude',icon:'💪',label:'Saúde & Bem-estar'},
  {key:'relacionamentos',icon:'🤝',label:'Relacionamentos'},
  {key:'carreira',icon:'🚀',label:'Carreira & Estudos'},
  {key:'financas',icon:'💰',label:'Finanças'},
  {key:'pessoal',icon:'🌱',label:'Crescimento Pessoal'},
  {key:'familia',icon:'🏡',label:'Família'},
  {key:'lazer',icon:'🎨',label:'Lazer & Hobbies'},
  {key:'sonhos',icon:'🌈',label:'Sonhos & Projetos'},
];
const QUARTERS = [
  {key:'q1',label:'1º Trimestre',months:'Jan · Fev · Mar'},
  {key:'q2',label:'2º Trimestre',months:'Abr · Mai · Jun'},
  {key:'q3',label:'3º Trimestre',months:'Jul · Ago · Set'},
  {key:'q4',label:'4º Trimestre',months:'Out · Nov · Dez'},
];

function renderAnnual(){
  const a = state.annual;
  const yr = new Date().getFullYear();
  document.getElementById('annual-subtitle').textContent = 'Visão, metas e sonhos para ' + yr;
  ['annual-palavra','annual-why','annual-proposito','annual-versiculo'].forEach(id=>{
    const key=id.replace('annual-','');
    const el=document.getElementById(id); if(el) el.value=a[key]||'';
  });
  const grid=document.getElementById('life-areas-grid'); grid.innerHTML='';
  LIFE_AREAS.forEach(area=>{
    const val=(a.lifeAreas&&a.lifeAreas[area.key])||'';
    const div=document.createElement('div'); div.className='area-card';
    div.innerHTML=`<div class="area-icon">${area.icon}</div><div class="area-label">${area.label}</div>
      <textarea placeholder="Metas e intenções..." oninput="saveLifeArea('${area.key}',this.value)">${val}</textarea>`;
    grid.appendChild(div);
  });
  renderDreamBoard(); renderAnnualGoals();
  const qg=document.getElementById('quarters-grid'); qg.innerHTML='';
  QUARTERS.forEach(q=>{
    const val=(a.quarters&&a.quarters[q.key])||'';
    const div=document.createElement('div');
    div.style.cssText='background:var(--beige);border-radius:10px;border:1px solid var(--gray-200);padding:14px;';
    div.innerHTML=`<div style="font-size:9px;text-transform:uppercase;letter-spacing:.1em;color:var(--gray-500);">${q.months}</div>
      <div style="font-family:\'Cormorant Garamond\',serif;font-size:15px;font-weight:600;color:var(--pink);margin:4px 0 8px;">${q.label}</div>
      <textarea placeholder="Foco e metas do trimestre..." rows="3" style="min-height:60px;font-size:12px;" oninput="saveQuarter('${q.key}',this.value)">${val}</textarea>`;
    qg.appendChild(div);
  });
}
function saveAnnual(){
  state.annual.palavra=document.getElementById('annual-palavra').value;
  state.annual.why=document.getElementById('annual-why').value;
  state.annual.proposito=document.getElementById('annual-proposito').value;
  state.annual.versiculo=document.getElementById('annual-versiculo').value;
  save();
}
function saveLifeArea(key,val){ if(!state.annual.lifeAreas) state.annual.lifeAreas={}; state.annual.lifeAreas[key]=val; save(); }
function saveQuarter(key,val){ if(!state.annual.quarters) state.annual.quarters={}; state.annual.quarters[key]=val; save(); }
function addAnnualGoal(){
  const inp=document.getElementById('new-annual-goal');
  if(!inp.value.trim()) return;
  if(!state.annual.goals) state.annual.goals=[];
  state.annual.goals.push({text:inp.value.trim(),done:false}); inp.value=''; save(); renderAnnualGoals();
}
function renderAnnualGoals(){
  const list=document.getElementById('annual-goals-list'); list.innerHTML='';
  (state.annual.goals||[]).forEach((g,i)=>{
    const div=document.createElement('div'); div.className='check-item';
    div.innerHTML=`<input type="checkbox" ${g.done?'checked':''} onchange="toggleAnnualGoal(${i})"/>
      <span class="item-text ${g.done?'done':''}">${g.text}</span><button onclick="removeAnnualGoal(${i})">✕</button>`;
    list.appendChild(div);
  });
}
function toggleAnnualGoal(i){ state.annual.goals[i].done=!state.annual.goals[i].done; save(); renderAnnualGoals(); }
function removeAnnualGoal(i){ state.annual.goals.splice(i,1); save(); renderAnnualGoals(); }
function renderDreamBoard(){
  const board=document.getElementById('dream-board'); board.innerHTML='';
  (state.dreamCards||[]).forEach((card,i)=>{
    const div=document.createElement('div'); div.className='dream-card';
    div.innerHTML=`<div class="emoji-pick">${card.emoji||'✨'}</div>
      <textarea placeholder="Seu sonho..." oninput="saveDreamCard(${i},this.value)">${card.text||''}</textarea>`;
    board.appendChild(div);
  });
}
function addDreamCard(){ if(!state.dreamCards) state.dreamCards=[]; state.dreamCards.push({text:'',emoji:'✨'}); save(); renderDreamBoard(); }
function saveDreamCard(i,val){ state.dreamCards[i].text=val; save(); }

// ─── MONTHLY ──────────────────────────────────────────────────────────────────
let calMonth=new Date().getMonth(), calYear=new Date().getFullYear(), selectedDay=null;
function buildMonthTabs(){
  const tabs=document.getElementById('month-tabs'); tabs.innerHTML='';
  MONTHS_PT.forEach((m,i)=>{
    const sp=document.createElement('span');
    sp.className='pill-tab'+(i===calMonth?' active':''); sp.textContent=m;
    sp.onclick=()=>{ calMonth=i; buildMonthTabs(); renderCalendar(); renderMonthlyData(); };
    tabs.appendChild(sp);
  });
}
function renderMonthly(){ buildMonthTabs(); renderCalendar(); renderMonthlyData(); }
function renderCalendar(){
  document.getElementById('cal-title').textContent=MONTHS_PT[calMonth]+' '+calYear;
  const body=document.getElementById('cal-body'); body.innerHTML='';
  const firstDay=new Date(calYear,calMonth,1).getDay();
  const daysInMonth=new Date(calYear,calMonth+1,0).getDate();
  const today=new Date();
  for(let i=0;i<firstDay;i++){ const e=document.createElement('div'); e.className='cal-day empty'; body.appendChild(e); }
  for(let d=1;d<=daysInMonth;d++){
    const dateKey=`${calYear}-${String(calMonth+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
    const div=document.createElement('div'); div.className='cal-day';
    if(today.getDate()===d&&today.getMonth()===calMonth&&today.getFullYear()===calYear) div.classList.add('today');
    const events=(state.monthly[monthKey()]?.events?.[dateKey])||[];
    div.innerHTML=`<div class="day-num">${d}</div><div class="events-dot">${events.map(()=>'<span class="dot"></span>').join('')}</div>`;
    div.onclick=()=>selectCalDay(d,dateKey);
    body.appendChild(div);
  }
}
function monthKey(){ return `${calYear}-${calMonth}`; }
function selectCalDay(d,dateKey){
  selectedDay=dateKey;
  document.getElementById('day-events-panel').style.display='block';
  document.getElementById('selected-day-label').textContent=d+' de '+MONTHS_PT[calMonth];
  renderEvents();
}
function addEvent(){
  const inp=document.getElementById('new-event-input');
  if(!inp.value.trim()||!selectedDay) return;
  if(!state.monthly[monthKey()]) state.monthly[monthKey()]={};
  if(!state.monthly[monthKey()].events) state.monthly[monthKey()].events={};
  if(!state.monthly[monthKey()].events[selectedDay]) state.monthly[monthKey()].events[selectedDay]=[];
  state.monthly[monthKey()].events[selectedDay].push(inp.value.trim());
  inp.value=''; save(); renderCalendar(); renderEvents();
}
function renderEvents(){
  const list=document.getElementById('events-list'); list.innerHTML='';
  const events=state.monthly[monthKey()]?.events?.[selectedDay]||[];
  events.forEach((ev,i)=>{
    const div=document.createElement('div'); div.className='check-item';
    div.innerHTML=`<span style="font-size:12px;">📌</span><span class="item-text">${ev}</span><button onclick="removeEvent(${i})">✕</button>`;
    list.appendChild(div);
  });
}
function removeEvent(i){ state.monthly[monthKey()].events[selectedDay].splice(i,1); save(); renderCalendar(); renderEvents(); }
function prevMonth(){ calMonth--; if(calMonth<0){calMonth=11;calYear--;} buildMonthTabs(); renderCalendar(); renderMonthlyData(); }
function nextMonth(){ calMonth++; if(calMonth>11){calMonth=0;calYear++;} buildMonthTabs(); renderCalendar(); renderMonthlyData(); }
function renderMonthlyData(){
  const mk=monthKey(), data=state.monthly[mk]||{};
  document.getElementById('monthly-palavra').value=data.palavra||'';
  document.getElementById('monthly-intencao').value=data.intencao||'';
  document.getElementById('monthly-fe').value=data.fe||'';
  renderMonthlyGoals(); renderMonthlyPrio();
}
function saveMonthly(){
  const mk=monthKey();
  if(!state.monthly[mk]) state.monthly[mk]={};
  state.monthly[mk].palavra=document.getElementById('monthly-palavra').value;
  state.monthly[mk].intencao=document.getElementById('monthly-intencao').value;
  state.monthly[mk].fe=document.getElementById('monthly-fe').value;
  save();
}
function addMonthlyGoal(){
  const inp=document.getElementById('new-monthly-goal');
  if(!inp.value.trim()) return;
  const mk=monthKey();
  if(!state.monthly[mk]) state.monthly[mk]={};
  if(!state.monthly[mk].goals) state.monthly[mk].goals=[];
  state.monthly[mk].goals.push({text:inp.value.trim(),done:false}); inp.value=''; save(); renderMonthlyGoals();
}
function renderMonthlyGoals(){
  const mk=monthKey(), list=document.getElementById('monthly-goals-list'); list.innerHTML='';
  ((state.monthly[mk]||{}).goals||[]).forEach((g,i)=>{
    const div=document.createElement('div'); div.className='check-item';
    div.innerHTML=`<input type="checkbox" ${g.done?'checked':''} onchange="toggleMonthlyGoal(${i})"/>
      <span class="item-text ${g.done?'done':''}">${g.text}</span><button onclick="removeMonthlyGoal(${i})">✕</button>`;
    list.appendChild(div);
  });
}
function toggleMonthlyGoal(i){ const mk=monthKey(); state.monthly[mk].goals[i].done=!state.monthly[mk].goals[i].done; save(); renderMonthlyGoals(); }
function removeMonthlyGoal(i){ const mk=monthKey(); state.monthly[mk].goals.splice(i,1); save(); renderMonthlyGoals(); }
function addMonthlyItem(type){
  const inp=document.getElementById('new-prio'); if(!inp.value.trim()) return;
  const mk=monthKey();
  if(!state.monthly[mk]) state.monthly[mk]={};
  if(!state.monthly[mk][type]) state.monthly[mk][type]=[];
  state.monthly[mk][type].push({text:inp.value.trim(),done:false}); inp.value=''; save(); renderMonthlyPrio();
}
function renderMonthlyPrio(){
  const mk=monthKey(), list=document.getElementById('monthly-prio-list'); list.innerHTML='';
  ((state.monthly[mk]||{}).prio||[]).forEach((p,i)=>{
    const div=document.createElement('div'); div.className='check-item';
    div.innerHTML=`<input type="checkbox" ${p.done?'checked':''} onchange="togglePrio(${i})"/>
      <span class="item-text ${p.done?'done':''}">${p.text}</span><button onclick="removePrio(${i})">✕</button>`;
    list.appendChild(div);
  });
}
function togglePrio(i){ const mk=monthKey(); state.monthly[mk].prio[i].done=!state.monthly[mk].prio[i].done; save(); renderMonthlyPrio(); }
function removePrio(i){ const mk=monthKey(); state.monthly[mk].prio.splice(i,1); save(); renderMonthlyPrio(); }

// ─── DAILY ────────────────────────────────────────────────────────────────────
const SCHEDULE_SLOTS=[
  {time:'06:00',label:'06h'},{time:'07:00',label:'07h'},{time:'08:00',label:'08h'},
  {time:'09:00',label:'09h'},{time:'10:00',label:'10h'},{time:'11:00',label:'11h'},
  {time:'12:00',label:'12h'},{time:'13:00',label:'13h'},{time:'14:00',label:'14h'},
  {time:'15:00',label:'15h'},{time:'16:00',label:'16h'},{time:'17:00',label:'17h'},
  {time:'18:00',label:'18h'},{time:'19:00',label:'19h'},{time:'20:00',label:'20h'},
  {time:'21:00',label:'21h'},{time:'22:00',label:'22h'},
];

function initDaily(){ const today=todayStr(); document.getElementById('daily-date').value=today; loadDaily(); }

function loadDaily(){
  const key=document.getElementById('daily-date').value;
  document.getElementById('daily-day-label').textContent=dateLabel(key);
  const d=state.daily[key]||{};
  document.getElementById('daily-foco').value=d.foco||'';
  document.getElementById('daily-intencao').value=d.intencao||'';
  document.getElementById('daily-resumo').value=d.resumo||'';
  document.getElementById('daily-gratidao').value=d.gratidao||'';
  document.getElementById('daily-amanha').value=d.amanha||'';
  renderSchedule(key,d);
  renderDailyTasks(key);
  ['leitura','devo','orou'].forEach(ch=>{
    ['sim','nao'].forEach(v=>{ document.getElementById(`daily-${ch}-${v}`).classList.toggle('selected',d[ch]===v); });
  });
  renderWater(d.water||0);
  document.querySelectorAll('#daily-mood-picker .mood-btn').forEach(b=>b.classList.toggle('selected',b.textContent===(d.mood||'')));
  // sleep
  document.getElementById('daily-sleep-start').value=d.sleepStart||'';
  document.getElementById('daily-sleep-end').value=d.sleepEnd||'';
  document.getElementById('daily-sleep-note').value=d.sleepNote||'';
  renderSleepQualityStars(d.sleepQuality||0);
  calcSleep();
  renderSleepChart();
}

function saveDaily(){
  const key=document.getElementById('daily-date').value;
  if(!state.daily[key]) state.daily[key]={};
  const d=state.daily[key];
  d.foco=document.getElementById('daily-foco').value;
  d.intencao=document.getElementById('daily-intencao').value;
  d.resumo=document.getElementById('daily-resumo').value;
  d.gratidao=document.getElementById('daily-gratidao').value;
  d.amanha=document.getElementById('daily-amanha').value;
  d.sleepStart=document.getElementById('daily-sleep-start').value;
  d.sleepEnd=document.getElementById('daily-sleep-end').value;
  d.sleepNote=document.getElementById('daily-sleep-note').value;
  save();
}

// ── SLEEP ──
function calcSleep(){
  const key=document.getElementById('daily-date').value;
  const start=document.getElementById('daily-sleep-start').value;
  const end=document.getElementById('daily-sleep-end').value;
  if(!start||!end){ document.getElementById('sleep-result').style.display='none'; return; }
  let [sh,sm]=start.split(':').map(Number);
  let [eh,em]=end.split(':').map(Number);
  let mins=(eh*60+em)-(sh*60+sm);
  if(mins<0) mins+=1440; // cruzou meia-noite
  const hours=Math.floor(mins/60), remainder=mins%60;
  const display=hours+'h'+(remainder>0?remainder+'min':'');
  document.getElementById('sleep-hours-display').textContent=display;
  document.getElementById('sleep-result').style.display='flex';
  // quality indicator
  const q=(state.daily[key]||{}).sleepQuality||0;
  const totalH=hours+(remainder/60);
  const icon=totalH>=8?'😴✨':totalH>=6?'😌':totalH>=4?'😪':'😵';
  document.getElementById('sleep-quality-indicator').textContent=icon;
  // save hours
  if(!state.daily[key]) state.daily[key]={};
  state.daily[key].sleepHours=parseFloat(totalH.toFixed(2));
  state.daily[key].sleepStart=start;
  state.daily[key].sleepEnd=end;
  save();
  renderSleepChart();
}

function setSleepQuality(q){
  const key=document.getElementById('daily-date').value;
  if(!state.daily[key]) state.daily[key]={};
  state.daily[key].sleepQuality=q;
  save(); renderSleepQualityStars(q);
}

function renderSleepQualityStars(q){
  document.querySelectorAll('#sleep-quality-stars .sleep-star').forEach(s=>{
    s.classList.toggle('lit', parseInt(s.dataset.q)<=q);
  });
}

function renderSleepChart(){
  const chart=document.getElementById('sleep-chart');
  if(!chart) return;
  chart.innerHTML='';
  const today=new Date(); today.setHours(0,0,0,0);
  const days=[];
  for(let i=13;i>=0;i--){
    const d=new Date(today); d.setDate(today.getDate()-i);
    days.push(d.toISOString().slice(0,10));
  }
  const maxH=10;
  days.forEach(ds=>{
    const d=state.daily[ds]||{};
    const h=d.sleepHours||0;
    const pct=Math.min(h/maxH,1)*100;
    const [,m,day]=ds.split('-');
    const color=h>=8?'#81c784':h>=6?'var(--pink)':'#f06292';
    const wrap=document.createElement('div'); wrap.className='sleep-bar-wrap';
    const bar=document.createElement('div'); bar.className='sleep-bar';
    bar.style.cssText=`height:${pct}%;background:${color};`;
    bar.setAttribute('data-tip',(h?h.toFixed(1)+'h':'—')+' · '+day+'/'+m);
    bar.title=(h?h.toFixed(1)+'h':'—');
    const lbl=document.createElement('div'); lbl.className='sleep-bar-day'; lbl.textContent=parseInt(day);
    wrap.appendChild(bar); wrap.appendChild(lbl); chart.appendChild(wrap);
  });
}

function renderSchedule(key,d){
  const wrap=document.getElementById('daily-schedule'); wrap.innerHTML='';
  const schedule=d.schedule||{};
  SCHEDULE_SLOTS.forEach(slot=>{
    const row=document.createElement('div'); row.className='time-block';
    row.innerHTML=`<div class="time-label">${slot.label}</div>
      <div class="time-input"><input type="text" value="${schedule[slot.time]||''}" placeholder="—"
        oninput="saveScheduleSlot('${key}','${slot.time}',this.value)"/></div>`;
    wrap.appendChild(row);
  });
}
function saveScheduleSlot(key,time,val){
  if(!state.daily[key]) state.daily[key]={};
  if(!state.daily[key].schedule) state.daily[key].schedule={};
  state.daily[key].schedule[time]=val; save();
}
function addDailyTask(){
  const inp=document.getElementById('new-daily-task'); if(!inp.value.trim()) return;
  const key=document.getElementById('daily-date').value;
  if(!state.daily[key]) state.daily[key]={};
  if(!state.daily[key].tasks) state.daily[key].tasks=[];
  state.daily[key].tasks.push({text:inp.value.trim(),done:false}); inp.value=''; save(); renderDailyTasks(key);
}
function renderDailyTasks(key){
  const list=document.getElementById('daily-tasks-list'); list.innerHTML='';
  ((state.daily[key]||{}).tasks||[]).forEach((t,i)=>{
    const div=document.createElement('div'); div.className='check-item';
    div.innerHTML=`<input type="checkbox" ${t.done?'checked':''} onchange="toggleDailyTask('${key}',${i})"/>
      <span class="item-text ${t.done?'done':''}">${t.text}</span><button onclick="removeDailyTask('${key}',${i})">✕</button>`;
    list.appendChild(div);
  });
}
function toggleDailyTask(key,i){ state.daily[key].tasks[i].done=!state.daily[key].tasks[i].done; save(); renderDailyTasks(key); }
function removeDailyTask(key,i){ state.daily[key].tasks.splice(i,1); save(); renderDailyTasks(key); }
function setDailyCheck(type,val){
  const key=document.getElementById('daily-date').value;
  if(!state.daily[key]) state.daily[key]={};
  state.daily[key][type]=val;
  ['sim','nao'].forEach(v=>{ document.getElementById(`daily-${type}-${v}`).classList.toggle('selected',val===v); });
  save();
}
function renderWater(count){
  const wrap=document.getElementById('water-tracker'); wrap.innerHTML='';
  for(let i=0;i<8;i++){
    const cup=document.createElement('div'); cup.className='water-cup'+(i<count?' filled':'');
    cup.textContent='💧'; cup.onclick=()=>setWater(i<count?i:i+1); wrap.appendChild(cup);
  }
  document.getElementById('water-count-label').textContent=count+'/8';
}
function setWater(n){
  const key=document.getElementById('daily-date').value;
  if(!state.daily[key]) state.daily[key]={}; state.daily[key].water=n; save(); renderWater(n);
}
function setDailyMood(mood){
  const key=document.getElementById('daily-date').value;
  if(!state.daily[key]) state.daily[key]={}; state.daily[key].mood=mood;
  document.querySelectorAll('#daily-mood-picker .mood-btn').forEach(b=>b.classList.toggle('selected',b.textContent===mood));
  save();
}
function prevDay(){ const inp=document.getElementById('daily-date'); const d=new Date(inp.value+'T12:00:00'); d.setDate(d.getDate()-1); inp.value=d.toISOString().slice(0,10); loadDaily(); }
function nextDay(){ const inp=document.getElementById('daily-date'); const d=new Date(inp.value+'T12:00:00'); d.setDate(d.getDate()+1); inp.value=d.toISOString().slice(0,10); loadDaily(); }

// ─── HABITS ───────────────────────────────────────────────────────────────────
const DEFAULT_HABITS=['💧 Beber água','🏃 Exercícios','📖 Leitura bíblica','🙏 Devocional','🥗 Alimentação saudável','📚 Estudos','🧹 Organização'];
function initHabits(){ if(!state.habits.list.length) state.habits.list=DEFAULT_HABITS.slice(); }
function addHabit(){ const name=prompt('Nome do novo hábito:'); if(!name) return; state.habits.list.push(name); save(); renderHabitTracker(); }
function renderHabitTracker(){
  const mo=parseInt(document.getElementById('habit-month-sel').value);
  const yr=new Date().getFullYear();
  const days=new Date(yr,mo+1,0).getDate();
  document.getElementById('habit-month-label').textContent=MONTHS_PT[mo]+' '+yr;
  const wrap=document.getElementById('habit-tracker-wrap');
  const grid=document.createElement('div'); grid.className='habit-grid';
  grid.style.gridTemplateColumns=`150px repeat(${days},24px)`;
  const blank=document.createElement('div'); blank.className='habit-name'; grid.appendChild(blank);
  for(let d=1;d<=days;d++){ const h=document.createElement('div'); h.className='day-header'; h.textContent=d; grid.appendChild(h); }
  state.habits.list.forEach((name,hi)=>{
    const lbl=document.createElement('div'); lbl.className='habit-name';
    lbl.innerHTML=`<span style="overflow:hidden;text-overflow:ellipsis;max-width:120px;">${name}</span>
      <button class="del-habit" onclick="removeHabit(${hi})" title="Remover">✕</button>`;
    grid.appendChild(lbl);
    for(let d=1;d<=days;d++){
      const key=`${yr}-${String(mo+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
      const checked=!!(state.habits.checks[key]&&state.habits.checks[key][hi]);
      const cell=document.createElement('div'); cell.className='habit-check'+(checked?' checked':'');
      cell.textContent=checked?'✓':''; cell.onclick=()=>toggleHabit(hi,key,cell); grid.appendChild(cell);
    }
  });
  wrap.innerHTML=''; wrap.appendChild(grid);
  renderHabitProgress(mo,yr,days);
}
function toggleHabit(hi,dateKey,cell){
  if(!state.habits.checks[dateKey]) state.habits.checks[dateKey]={};
  const was=!!state.habits.checks[dateKey][hi];
  state.habits.checks[dateKey][hi]=!was;
  cell.classList.toggle('checked',!was); cell.textContent=!was?'✓':'';
  save(); const mo=parseInt(document.getElementById('habit-month-sel').value); const yr=new Date().getFullYear();
  renderHabitProgress(mo,yr,new Date(yr,mo+1,0).getDate());
}
function removeHabit(hi){ if(confirm('Remover este hábito?')){ state.habits.list.splice(hi,1); save(); renderHabitTracker(); } }
function renderHabitProgress(mo,yr,days){
  const wrap=document.getElementById('habit-progress'); wrap.innerHTML='';
  state.habits.list.forEach((name,hi)=>{
    let count=0;
    for(let d=1;d<=days;d++){ const key=`${yr}-${String(mo+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`; if(state.habits.checks[key]&&state.habits.checks[key][hi]) count++; }
    const pct=Math.round((count/days)*100);
    const div=document.createElement('div'); div.style.marginBottom='12px';
    div.innerHTML=`<div style="display:flex;justify-content:space-between;font-size:12px;margin-bottom:4px;">
      <span>${name}</span><span style="color:var(--pink);font-weight:500;">${count}/${days} · ${pct}%</span></div>
      <div class="prog-bar"><div class="prog-fill" style="width:${pct}%"></div></div>`;
    wrap.appendChild(div);
  });
}

// ─── WEEKLY HABITS ────────────────────────────────────────────────────────────
let weekOffset=0;
function getWeekDates(offset){
  const today=new Date(); today.setHours(0,0,0,0);
  const dow=today.getDay();
  const monday=new Date(today); monday.setDate(today.getDate()-dow+(dow===0?-6:1)+offset*7);
  const days=[];
  for(let i=0;i<7;i++){ const d=new Date(monday); d.setDate(monday.getDate()+i); days.push(d.toISOString().slice(0,10)); }
  return days;
}
function switchHabitView(view,el){
  document.querySelectorAll('#habits .pill-tab').forEach(t=>t.classList.remove('active'));
  el.classList.add('active');
  document.getElementById('habit-view-monthly').style.display=view==='monthly'?'block':'none';
  document.getElementById('habit-view-weekly').style.display=view==='weekly'?'block':'none';
  if(view==='weekly') renderWeeklyHabits();
}
function currentWeek(){ weekOffset=0; renderWeeklyHabits(); }
function prevWeek(){ weekOffset--; renderWeeklyHabits(); }
function nextWeek(){ weekOffset++; renderWeeklyHabits(); }
function renderWeeklyHabits(){
  const dates=getWeekDates(weekOffset);
  const todayKey=todayStr();
  const fmt=ds=>{ const[,m,d]=ds.split('-'); return d+'/'+m; };
  document.getElementById('week-range-label').textContent=fmt(dates[0])+' – '+fmt(dates[6]);
  const table=document.getElementById('weekly-habit-table'); table.innerHTML='';
  let hrow='<thead><tr><th style="text-align:left;padding:6px 8px;">Hábito</th>';
  dates.forEach((d,i)=>{ hrow+=`<th class="${d===todayKey?'today-col':''}">${DAYS_SHORT[i]}<br/><span style="font-size:10px;color:var(--gray-500);">${fmt(d)}</span></th>`; });
  hrow+='<th>%</th></tr></thead>'; table.innerHTML=hrow;
  const tbody=document.createElement('tbody');
  state.habits.list.forEach((name,hi)=>{
    const tr=document.createElement('tr'); let cells=`<td class="habit-label">${name}</td>`; let done=0;
    dates.forEach((d,di)=>{
      const checked=!!(state.habits.checks[d]&&state.habits.checks[d][hi]);
      if(checked) done++;
      cells+=`<td class="wk-cell"><div class="wk-check${checked?' done':''}${d===todayKey?' today-col':''}"
        onclick="toggleWeekHabit(${hi},'${d}',this)">${checked?'✓':''}</div></td>`;
    });
    const pct=Math.round((done/7)*100);
    cells+=`<td style="text-align:center;font-size:11px;color:var(--pink);font-weight:500;">${pct}%</td>`;
    tr.innerHTML=cells; tbody.appendChild(tr);
  });
  table.appendChild(tbody);
  renderWeeklySummary(dates);
}
function toggleWeekHabit(hi,dateKey,cell){
  if(!state.habits.checks[dateKey]) state.habits.checks[dateKey]={};
  const was=!!state.habits.checks[dateKey][hi];
  state.habits.checks[dateKey][hi]=!was;
  cell.classList.toggle('done',!was); cell.textContent=!was?'✓':'';
  save(); renderWeeklySummary(getWeekDates(weekOffset));
}
function renderWeeklySummary(dates){
  const wrap=document.getElementById('weekly-summary'); wrap.innerHTML='';
  let totalDone=0, totalPossible=state.habits.list.length*7;
  dates.forEach(d=>{ state.habits.list.forEach((_,hi)=>{ if(state.habits.checks[d]&&state.habits.checks[d][hi]) totalDone++; }); });
  const pct=totalPossible?Math.round((totalDone/totalPossible)*100):0;
  wrap.innerHTML=`<div style="display:flex;align-items:center;gap:16px;">
    <div style="font-size:36px;font-family:'Cormorant Garamond',serif;font-weight:600;color:var(--pink);">${pct}%</div>
    <div><div style="font-size:14px;font-weight:500;">da semana completa 🌟</div>
    <div style="font-size:12px;color:var(--gray-500);">${totalDone} de ${totalPossible} hábitos realizados</div></div>
  </div><div class="prog-bar" style="margin-top:14px;height:10px;"><div class="prog-fill" style="width:${pct}%"></div></div>`;
}

// ─── ROUTINES ─────────────────────────────────────────────────────────────────
function renderRoutines(){ ['morning','afternoon','evening','weekly'].forEach(t=>renderRoutineItems(t)); renderCustomRoutinePanels(); }
function addRoutineItem(tab){
  const timeEl=document.getElementById(`new-${tab}-time`), descEl=document.getElementById(`new-${tab}-desc`);
  if(!descEl.value.trim()) return;
  if(!state.routines[tab]) state.routines[tab]=[];
  state.routines[tab].push({time:timeEl.value.trim(),desc:descEl.value.trim(),done:false});
  timeEl.value=''; descEl.value=''; save(); renderRoutineItems(tab);
}
function renderRoutineItems(tab){
  const wrap=document.getElementById(`routine-${tab}-items`); if(!wrap) return; wrap.innerHTML='';
  (state.routines[tab]||[]).forEach((item,i)=>{
    const row=document.createElement('div'); row.className='routine-row';
    row.innerHTML=`<input type="checkbox" ${item.done?'checked':''} onchange="toggleRoutine('${tab}',${i})"/>
      <span style="font-size:11px;color:var(--gray-500);min-width:40px;">${item.time||''}</span>
      <span style="flex:1;font-size:13px;${item.done?'text-decoration:line-through;color:var(--gray-500);':''}">${item.desc}</span>
      <button class="del-btn" onclick="removeRoutineItem('${tab}',${i})">✕</button>`;
    wrap.appendChild(row);
  });
}
function toggleRoutine(tab,i){ state.routines[tab][i].done=!state.routines[tab][i].done; save(); renderRoutineItems(tab); }
function removeRoutineItem(tab,i){ state.routines[tab].splice(i,1); save(); renderRoutineItems(tab); }
function switchRoutineTab(tab,el){
  document.querySelectorAll('#routine-tabs-nav .pill-tab').forEach(t=>t.classList.remove('active'));
  el.classList.add('active');
  ['morning','afternoon','evening','weekly'].forEach(t=>{ const e=document.getElementById('routine-'+t); if(e) e.classList.toggle('active',t===tab); });
  document.querySelectorAll('.custom-routine-panel').forEach(p=>p.classList.toggle('active',p.dataset.tab===tab));
}
function addRoutineTab(){
  const name=prompt('Nome da nova rotina:'); if(!name) return;
  const key='custom_'+Date.now();
  if(!state.routines.custom) state.routines.custom={};
  state.routines.custom[key]={name,items:[]}; save(); renderCustomRoutinePanels();
  const nav=document.getElementById('routine-tabs-nav');
  const sp=document.createElement('span'); sp.className='pill-tab'; sp.textContent='✏️ '+name;
  sp.onclick=()=>{ document.querySelectorAll('#routine-tabs-nav .pill-tab').forEach(t=>t.classList.remove('active')); sp.classList.add('active'); document.querySelectorAll('.routine-tab-content,.custom-routine-panel').forEach(p=>p.classList.remove('active')); document.getElementById('cr-panel-'+key).classList.add('active'); };
  nav.insertBefore(sp,nav.querySelector('button'));
}
function renderCustomRoutinePanels(){
  const wrap=document.getElementById('custom-routine-panels'); wrap.innerHTML='';
  Object.entries(state.routines.custom||{}).forEach(([key,data])=>{
    const div=document.createElement('div'); div.className='custom-routine-panel'; div.id='cr-panel-'+key; div.style.display='none';
    div.innerHTML=`<div class="card"><div class="card-title"><span>✏️</span> ${data.name}</div><div id="cr-items-${key}"></div>
      <div class="add-row" style="margin-top:10px;">
        <input type="text" id="cr-time-${key}" placeholder="Horário" style="width:70px;min-width:70px;flex:none;"/>
        <input type="text" id="cr-desc-${key}" placeholder="Atividade..."/>
        <button class="btn btn-pink btn-sm" onclick="addCustomRoutineItem('${key}')">+</button>
      </div></div>`;
    wrap.appendChild(div); renderCustomRoutineItems(key);
  });
}
function addCustomRoutineItem(key){
  const t=document.getElementById('cr-time-'+key).value, d=document.getElementById('cr-desc-'+key).value.trim();
  if(!d) return;
  state.routines.custom[key].items.push({time:t,desc:d,done:false});
  document.getElementById('cr-time-'+key).value=''; document.getElementById('cr-desc-'+key).value='';
  save(); renderCustomRoutineItems(key);
}
function renderCustomRoutineItems(key){
  const wrap=document.getElementById('cr-items-'+key); if(!wrap) return; wrap.innerHTML='';
  (state.routines.custom[key].items||[]).forEach((item,i)=>{
    const row=document.createElement('div'); row.className='routine-row';
    row.innerHTML=`<input type="checkbox" ${item.done?'checked':''} onchange="toggleCR('${key}',${i})"/>
      <span style="font-size:11px;color:var(--gray-500);min-width:40px;">${item.time||''}</span>
      <span style="flex:1;font-size:13px;${item.done?'text-decoration:line-through;color:var(--gray-500);':''}">${item.desc}</span>
      <button class="del-btn" onclick="removeCR('${key}',${i})">✕</button>`;
    wrap.appendChild(row);
  });
}
function toggleCR(key,i){ state.routines.custom[key].items[i].done=!state.routines.custom[key].items[i].done; save(); renderCustomRoutineItems(key); }
function removeCR(key,i){ state.routines.custom[key].items.splice(i,1); save(); renderCustomRoutineItems(key); }

// ─── DEVOTIONAL ───────────────────────────────────────────────────────────────
function switchDevoTab(tab,el){
  document.querySelectorAll('#devotional .pill-tab').forEach(t=>t.classList.remove('active')); el.classList.add('active');
  ['estudo','oracao','propositos'].forEach(t=>{ document.getElementById('devo-tab-'+t).style.display=t===tab?'block':'none'; });
}
function loadDevocional(){
  const key=document.getElementById('devo-date').value, d=state.devotional[key]||{};
  ['ref','texto','resumo','aplicacao','reflexao','palavra','gratidao','pedidos','inter','proposito-semana','versiculo-semana','proposito-mes'].forEach(f=>{
    const el=document.getElementById('devo-'+f); if(el) el.value=d[f]||'';
  });
  updateWeekDatesLabel(key); renderDevoDisciplinas(); renderPrayerRequests(); updateDevoStreak();
}
function saveDevocional(){
  const key=document.getElementById('devo-date').value;
  if(!state.devotional[key]) state.devotional[key]={};
  ['ref','texto','resumo','aplicacao','reflexao','palavra','gratidao','pedidos','inter','proposito-semana','versiculo-semana','proposito-mes'].forEach(f=>{
    const el=document.getElementById('devo-'+f); if(el) state.devotional[key][f]=el.value;
  });
  save(); updateDevoStreak();
}
function updateWeekDatesLabel(ds){
  if(!ds) ds=todayStr();
  const d=new Date(ds+'T12:00:00'), dow=d.getDay();
  const sun=new Date(d); sun.setDate(d.getDate()-dow);
  const sat=new Date(sun); sat.setDate(sun.getDate()+6);
  const fmt=dt=>dt.getDate()+'/'+String(dt.getMonth()+1).padStart(2,'0');
  const el=document.getElementById('week-dates-label'); if(el) el.textContent=fmt(sun)+' a '+fmt(sat);
}
function updateDevoStreak(){
  let streak=0; const today=new Date();
  for(let i=0;i<365;i++){
    const d=new Date(today); d.setDate(today.getDate()-i);
    const key=d.toISOString().slice(0,10), entry=state.devotional[key];
    if(entry&&(entry.texto||entry.resumo||entry.ref)) streak++;
    else if(i>0) break;
  }
  const el=document.getElementById('devo-streak'); if(el) el.textContent='🔥 Sequência: '+streak+' dia'+(streak!==1?'s':'');
}
function addPrayerRequest(){
  const inp=document.getElementById('new-prayer'); if(!inp.value.trim()) return;
  if(!state.prayerRequests) state.prayerRequests=[];
  state.prayerRequests.push({text:inp.value.trim(),answered:false,date:todayStr()}); inp.value=''; save(); renderPrayerRequests();
}
function renderPrayerRequests(){
  const list=document.getElementById('prayer-requests-list'); if(!list) return; list.innerHTML='';
  (state.prayerRequests||[]).forEach((p,i)=>{
    const div=document.createElement('div'); div.className='prayer-item';
    div.innerHTML=`<input type="checkbox" ${p.answered?'checked':''} title="Respondido!" onchange="togglePrayer(${i})"/>
      <span class="pt ${p.answered?'answered':''}">${p.text} <span style="font-size:10px;color:var(--gray-500);">${p.date||''}</span></span>
      <button onclick="removePrayer(${i})">✕</button>`;
    list.appendChild(div);
  });
}
function togglePrayer(i){ state.prayerRequests[i].answered=!state.prayerRequests[i].answered; save(); renderPrayerRequests(); }
function removePrayer(i){ state.prayerRequests.splice(i,1); save(); renderPrayerRequests(); }
function addDevoDisciplina(){
  const inp=document.getElementById('new-devo-disc'); if(!inp.value.trim()) return;
  const key=document.getElementById('devo-date').value;
  if(!state.devotional[key]) state.devotional[key]={};
  if(!state.devotional[key].disciplinas) state.devotional[key].disciplinas=[];
  state.devotional[key].disciplinas.push({text:inp.value.trim(),done:false}); inp.value=''; save(); renderDevoDisciplinas();
}
function renderDevoDisciplinas(){
  const key=document.getElementById('devo-date').value, list=document.getElementById('devo-disciplinas-list'); if(!list) return; list.innerHTML='';
  ((state.devotional[key]||{}).disciplinas||[]).forEach((d,i)=>{
    const div=document.createElement('div'); div.className='check-item';
    div.innerHTML=`<input type="checkbox" ${d.done?'checked':''} onchange="toggleDevoDisc('${key}',${i})"/>
      <span class="item-text ${d.done?'done':''}">${d.text}</span><button onclick="removeDevoDisc('${key}',${i})">✕</button>`;
    list.appendChild(div);
  });
}
function toggleDevoDisc(key,i){ state.devotional[key].disciplinas[i].done=!state.devotional[key].disciplinas[i].done; save(); renderDevoDisciplinas(); }
function removeDevoDisc(key,i){ state.devotional[key].disciplinas.splice(i,1); save(); renderDevoDisciplinas(); }

// ─── DIARY ────────────────────────────────────────────────────────────────────
let diaryLeitura=null;
function initDiary(){ const today=todayStr(); document.getElementById('diary-date').value=today; loadDiary(); }
function loadDiary(){
  const key=document.getElementById('diary-date').value, d=state.diary[key]||{};
  ['resumo','highlights','grat','leitura','aprendizado','amanha'].forEach(f=>{ const el=document.getElementById('diary-'+f); if(el) el.value=d[f]||''; });
  diaryLeitura=d.leiturabool||null;
  document.querySelectorAll('#diary-mood-picker .mood-btn').forEach(b=>b.classList.toggle('selected',b.textContent===d.mood));
  ['leitura-sim','leitura-nao'].forEach(id=>{ const el=document.getElementById(id); if(el) el.classList.remove('selected'); });
  if(d.leiturabool==='sim') document.getElementById('leitura-sim').classList.add('selected');
  if(d.leiturabool==='nao') document.getElementById('leitura-nao').classList.add('selected');
  updateDiaryCount();
}
function saveDiary(){
  const key=document.getElementById('diary-date').value;
  if(!state.diary[key]) state.diary[key]={};
  ['resumo','highlights','grat','leitura','aprendizado','amanha'].forEach(f=>{ const el=document.getElementById('diary-'+f); if(el) state.diary[key][f]=el.value; });
  state.diary[key].leiturabool=diaryLeitura; save();
}
function selectMood(mood){
  const key=document.getElementById('diary-date').value;
  if(!state.diary[key]) state.diary[key]={}; state.diary[key].mood=mood;
  document.querySelectorAll('#diary-mood-picker .mood-btn').forEach(b=>b.classList.toggle('selected',b.textContent===mood)); save();
}
function setLeitura(val){
  diaryLeitura=val;
  document.getElementById('leitura-sim').classList.toggle('selected',val==='sim');
  document.getElementById('leitura-nao').classList.toggle('selected',val==='nao'); saveDiary();
}
function prevDiaryDay(){ const inp=document.getElementById('diary-date'); const d=new Date(inp.value+'T12:00:00'); d.setDate(d.getDate()-1); inp.value=d.toISOString().slice(0,10); loadDiary(); }
function nextDiaryDay(){ const inp=document.getElementById('diary-date'); const d=new Date(inp.value+'T12:00:00'); d.setDate(d.getDate()+1); inp.value=d.toISOString().slice(0,10); loadDiary(); }
function updateDiaryCount(){
  const count=Object.keys(state.diary).filter(k=>state.diary[k]&&state.diary[k].resumo).length;
  const el=document.getElementById('diary-entries-count'); if(el) el.textContent='📖 '+count+' registro'+(count!==1?'s':'');
}
['diary-resumo','diary-highlights','diary-grat','diary-leitura','diary-aprendizado','diary-amanha'].forEach(id=>{
  const el=document.getElementById(id); if(el) el.addEventListener('input',saveDiary);
});

// ─── ENTERTAINMENT ────────────────────────────────────────────────────────────
function switchEntTab(tab,el){
  document.querySelectorAll('#entertainment .pill-tab').forEach(t=>t.classList.remove('active')); el.classList.add('active');
  ['books','movies','series'].forEach(t=>{ document.getElementById('ent-'+t+'-section').style.display=t===tab?'block':'none'; });
}
function renderEntertainment(){
  ['books','movies','series'].forEach(t=>renderEntList(t));
  document.getElementById('ent-books-count').textContent=(state.entertainment.books||[]).length;
  document.getElementById('ent-movies-count').textContent=(state.entertainment.movies||[]).length;
  document.getElementById('ent-series-count').textContent=(state.entertainment.series||[]).length;
  const all=[...(state.entertainment.books||[]),...(state.entertainment.movies||[]),...(state.entertainment.series||[])];
  const rated=all.filter(x=>x.rating>0);
  document.getElementById('ent-avg-rating').textContent=rated.length?(rated.reduce((s,x)=>s+x.rating,0)/rated.length).toFixed(1):'—';
}
function renderEntList(type){
  const listEl=document.getElementById(type+'-list'); if(!listEl) return;
  listEl.innerHTML='';
  (state.entertainment[type]||[]).forEach((item,i)=>{
    const div=document.createElement('div'); div.className='ent-item';
    div.innerHTML=`<div><div class="title">${item.title}</div><div class="genre">${item.sub||''}</div></div>
      <div class="stars">${[1,2,3,4,5].map(s=>`<span class="star ${(item.rating||0)>=s?'active':''}" onclick="setRating('${type}',${i},${s})">★</span>`).join('')}</div>
      <button onclick="removeEntItem('${type}',${i})">🗑</button>`;
    listEl.appendChild(div);
  });
}
function addEntItem(type){
  const map={books:['new-book','new-book-author'],movies:['new-movie','new-movie-genre'],series:['new-series','new-series-genre']};
  const [titleId,subId]=map[type];
  const titleEl=document.getElementById(titleId), subEl=document.getElementById(subId);
  if(!titleEl.value.trim()) return;
  if(!state.entertainment[type]) state.entertainment[type]=[];
  state.entertainment[type].push({title:titleEl.value.trim(),sub:subEl.value.trim(),rating:0});
  titleEl.value=''; subEl.value=''; save(); renderEntertainment();
}
function setRating(type,i,r){ state.entertainment[type][i].rating=r; save(); renderEntList(type); renderEntertainment(); }
function removeEntItem(type,i){ state.entertainment[type].splice(i,1); save(); renderEntertainment(); }

// ─── EXTRAS ───────────────────────────────────────────────────────────────────
function renderExtras(){ renderWishlist(); renderIdeias(); renderQuotes(); const el=document.getElementById('notas-livres'); if(el) el.value=state.extras.notasLivres||''; }
function addWish(){ const inp=document.getElementById('new-wish'); if(!inp.value.trim()) return; state.extras.wishlist.push({text:inp.value.trim(),done:false}); inp.value=''; save(); renderWishlist(); }
function renderWishlist(){
  const list=document.getElementById('wishlist'); list.innerHTML='';
  (state.extras.wishlist||[]).forEach((w,i)=>{
    const div=document.createElement('div'); div.className='check-item';
    div.innerHTML=`<input type="checkbox" ${w.done?'checked':''} onchange="toggleWish(${i})"/><span class="item-text ${w.done?'done':''}">${w.text}</span><button onclick="removeWish(${i})">✕</button>`;
    list.appendChild(div);
  });
}
function toggleWish(i){ state.extras.wishlist[i].done=!state.extras.wishlist[i].done; save(); renderWishlist(); }
function removeWish(i){ state.extras.wishlist.splice(i,1); save(); renderWishlist(); }
function addIdeia(){ const inp=document.getElementById('new-ideia'); if(!inp.value.trim()) return; if(!state.extras.ideias) state.extras.ideias=[]; state.extras.ideias.push(inp.value.trim()); inp.value=''; save(); renderIdeias(); }
function renderIdeias(){
  const list=document.getElementById('ideias-list'); list.innerHTML='';
  (state.extras.ideias||[]).forEach((id,i)=>{
    const div=document.createElement('div'); div.className='check-item';
    div.innerHTML=`<span>💡</span><span class="item-text">${id}</span><button onclick="removeIdeia(${i})">✕</button>`;
    list.appendChild(div);
  });
}
function removeIdeia(i){ state.extras.ideias.splice(i,1); save(); renderIdeias(); }
function addQuote(){ const inp=document.getElementById('new-quote'); if(!inp.value.trim()) return; if(!state.extras.quotes) state.extras.quotes=[]; state.extras.quotes.push(inp.value.trim()); inp.value=''; save(); renderQuotes(); }
function renderQuotes(){
  const list=document.getElementById('quotes-list'); list.innerHTML='';
  (state.extras.quotes||[]).forEach((q,i)=>{
    const div=document.createElement('div'); div.className='quote-item';
    div.innerHTML=`<span>"${q}"</span><button onclick="removeQuote(${i})">✕</button>`;
    list.appendChild(div);
  });
}
function removeQuote(i){ state.extras.quotes.splice(i,1); save(); renderQuotes(); }

// ─── CUSTOMIZE ────────────────────────────────────────────────────────────────
function addCustomSection(){
  const emoji=document.getElementById('cs-emoji').value.trim()||'✨';
  const title=document.getElementById('cs-title').value.trim();
  const type=document.getElementById('cs-type').value;
  if(!title) return alert('Dê um título para a seção.');
  if(!state.customSections) state.customSections=[];
  state.customSections.push({id:'cs_'+Date.now(),emoji,title,type,content:'',items:[]});
  document.getElementById('cs-emoji').value=''; document.getElementById('cs-title').value='';
  save(); renderCustomSections();
}
function renderCustomSections(){
  const wrap=document.getElementById('custom-sections-container'); wrap.innerHTML='';
  (state.customSections||[]).forEach((cs,idx)=>{
    const div=document.createElement('div'); div.className='custom-section-card';
    let inner='';
    if(cs.type==='text'){
      inner=`<div class="field"><textarea rows="5" placeholder="Escreva aqui..." oninput="saveCSText(${idx},this.value)">${cs.content||''}</textarea></div>`;
    } else if(cs.type==='checklist'){
      const items=(cs.items||[]).map((it,i)=>`<div class="check-item"><input type="checkbox" ${it.done?'checked':''} onchange="toggleCSItem(${idx},${i})"/><span class="item-text ${it.done?'done':''}">${it.text}</span><button onclick="removeCSItem(${idx},${i})">✕</button></div>`).join('');
      inner=`${items}<div class="add-row"><input type="text" id="new-cs-item-${idx}" placeholder="Novo item..."/><button class="btn btn-pink btn-sm" onclick="addCSItem(${idx})">+</button></div>`;
    } else {
      inner=`<div class="field"><label>Notas</label><textarea rows="4" placeholder="Registre aqui..." oninput="saveCSText(${idx},this.value)">${cs.content||''}</textarea></div>
        <div class="field"><label>Lista</label>${(cs.items||[]).map((it,i)=>`<div class="check-item"><input type="checkbox" ${it.done?'checked':''} onchange="toggleCSItem(${idx},${i})"/><span class="item-text ${it.done?'done':''}">${it.text}</span><button onclick="removeCSItem(${idx},${i})">✕</button></div>`).join('')}
        <div class="add-row"><input type="text" id="new-cs-item-${idx}" placeholder="Adicionar item..."/><button class="btn btn-outline btn-sm" onclick="addCSItem(${idx})">+</button></div></div>`;
    }
    div.innerHTML=`<div class="cs-title"><span>${cs.emoji}</span>${cs.title} <span class="badge" style="font-size:10px;margin-left:6px;">${cs.type==='text'?'Texto':cs.type==='checklist'?'Checklist':'Notas'}</span></div>
      <button class="del-cs" onclick="removeCS(${idx})" title="Remover seção">✕</button>${inner}`;
    wrap.appendChild(div);
  });
}
function saveCSText(idx,val){ state.customSections[idx].content=val; save(); }
function addCSItem(idx){ const inp=document.getElementById('new-cs-item-'+idx); if(!inp||!inp.value.trim()) return; state.customSections[idx].items.push({text:inp.value.trim(),done:false}); inp.value=''; save(); renderCustomSections(); }
function toggleCSItem(idx,i){ state.customSections[idx].items[i].done=!state.customSections[idx].items[i].done; save(); renderCustomSections(); }
function removeCSItem(idx,i){ state.customSections[idx].items.splice(i,1); save(); renderCustomSections(); }
function removeCS(idx){ if(confirm('Remover esta seção?')){ state.customSections.splice(idx,1); save(); renderCustomSections(); } }

// ─── PDF ──────────────────────────────────────────────────────────────────────
function exportPDF(){
  document.querySelectorAll('.section').forEach(s=>{ s.style.display='block'; s.classList.add('active'); });
  window.print();
  setTimeout(()=>{ document.querySelectorAll('.section').forEach(s=>{ s.style.display=''; s.classList.remove('active'); }); showSection('annual'); },500);
}

// ─── INIT ALL ─────────────────────────────────────────────────────────────────
function initAll(){
  initHabits();
  initSidebar();
  const todayISO=todayStr();
  const devoEl=document.getElementById('devo-date');   if(devoEl&&!devoEl.value) devoEl.value=todayISO;
  const dailyEl=document.getElementById('daily-date'); if(dailyEl&&!dailyEl.value) dailyEl.value=todayISO;
  const diaryEl=document.getElementById('diary-date'); if(diaryEl&&!diaryEl.value) diaryEl.value=todayISO;
  const habEl=document.getElementById('habit-month-sel'); if(habEl) habEl.value=new Date().getMonth();
  renderAnnual();
  // auto-save on devotional fields
  ['devo-ref','devo-texto','devo-resumo','devo-aplicacao','devo-reflexao','devo-palavra','devo-gratidao','devo-pedidos','devo-inter','devo-proposito-semana','devo-versiculo-semana','devo-proposito-mes'].forEach(id=>{
    const el=document.getElementById(id); if(el) el.addEventListener('input',saveDevocional);
  });
  ['monthly-palavra','monthly-intencao','monthly-fe'].forEach(id=>{
    const el=document.getElementById(id); if(el) el.addEventListener('input',saveMonthly);
  });
  document.getElementById('notas-livres').addEventListener('input',function(){ state.extras.notasLivres=this.value; save(); });
}

// ─── BOOT ─────────────────────────────────────────────────────────────────────
load();
initAll();
initFirebase(); // try Firebase after local load
</script>
</body>
</html>
