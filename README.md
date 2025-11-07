<!DOCTYPE html>
<html lang="sv">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Math Quest - Rolig matematik för åk 1-7</title>
<style>
:root {
  --bg: #13213f;         /* slate-900 */
  --panel: #111827ee;    /* gray-900 */
  --card: #0b1220cc;     /* deep */
  --primary: #22d3ee;    /* cyan-400 */
  --accent: #a78bfa;     /* violet-400 */
  --text: #e5e7eb;       /* gray-200 */
  --muted: #94a3b8;      /* slate-400 */
  --ok: #34d399;         /* emerald-400 */
  --warn: #f59e0b;       /* amber-500 */
  --err: #f87171;        /* red-400 */
  --shadow: 0 10px 30px rgba(0,0,0,.35);
}
* { box-sizing: border-box; margin:0; padding:0; }
body { 
  font-family: 'Comic Sans MS', cursive; 
  background: var(--bg); 
  min-height:100vh; 
  color: var(--text);
}
.container { 
  max-width:1200px; 
  margin:0 auto; 
  padding:20px; 
  width: 100%;
}
header { 
  background: var(--bg); 
  border-radius:15px; 
  padding:15px 20px; 
  margin-bottom:20px; 
  display:flex; 
  justify-content:space-between; 
  align-items:center; 
  box-shadow: var(--shadow);
  flex-wrap: wrap;
}
.logo { 
  font-size:2rem; 
  font-weight:bold; 
  display:flex; 
  align-items:center; 
  gap:10px; 
}
.user-info { 
  display:flex; 
  align-items:center; 
  gap:15px; 
  flex-wrap: wrap;
}
.points, .level { 
  padding:8px 15px; 
  border-radius:20px; 
  font-weight:bold; 
  color:white; 
  white-space: nowrap;
}
.points { background:var(--warn); }
.level { background:var(--primary); }
.profile-btn {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  border: 3px solid var(--primary);
  cursor: pointer;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255,255,255,0.1);
}
.profile-btn img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.screen { 
  background: var(--card); 
  backdrop-filter: blur(10px); 
  border-radius:15px; 
  padding:30px; 
  margin-bottom:20px; 
  box-shadow: var(--shadow);
  width: 100%;
}
.hidden { display:none; }
h1,h2,h3 { text-align:center; margin-bottom:20px; }
.button-grid { 
  display:grid; 
  grid-template-columns: repeat(auto-fit,minmax(250px,1fr)); 
  gap:20px; 
  margin-top:30px; 
  width: 100%;
}
.btn { 
  background: var(--primary); 
  color: var(--bg); 
  border:none; 
  padding:15px 25px; 
  border-radius:12px; 
  font-size:1.2rem; 
  cursor:pointer; 
  transition: all 0.3s; 
  display:flex; 
  flex-direction:column; 
  align-items:center; 
  justify-content: center;
  gap:10px; 
  box-shadow: var(--shadow);
  font-weight: bold;
  width: 100%;
  min-height: 120px;
  text-align: center;
}
.btn:hover { 
  transform: translateY(-5px); 
  box-shadow: 0 6px 12px rgba(0,0,0,0.3); 
}
.btn i { font-size:2rem; }

/* Förenklad profilvisning i huvudmenyn - bara avatar */
.simple-profile-display {
  display: flex;
  justify-content: center;
  margin: 20px 0;
}
.simple-profile-avatar-container {
  position: relative;
  width: 150px;
  height: 150px;
  border-radius: 50%;
  overflow: hidden;
  border: 5px solid var(--primary);
  box-shadow: var(--shadow);
}
.simple-profile-avatar {
  width: 100%;
  height: 100%;
  object-fit: cover;
  background: var(--bg);
}

/* Ny profilvy - spelprofil layout */
.profile-display { 
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  margin:30px 0; 
  position:relative; 
  gap: 30px;
  width: 100%;
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
}
.profile-avatar-section {
  flex: 0 0 280px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}
.profile-avatar-container {
  position: relative;
  width: 200px;
  height: 200px;
  border-radius: 50%;
  overflow: hidden;
  border: 5px solid var(--primary);
  box-shadow: var(--shadow);
}
.profile-avatar {
  width: 100%;
  height: 100%;
  object-fit: cover;
  background: var(--bg);
}
.profile-level-badge {
  position: absolute;
  bottom: 10px;
  right: 10px;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: var(--warn);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  font-weight: bold;
  border: 3px solid var(--card);
  box-shadow: var(--shadow);
}
.profile-name {
  font-size: 1.6rem;
  font-weight: bold;
  color: var(--text);
  text-align: center;
}
.profile-status {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-size: 0.9rem;
  color: var(--muted);
}
.status-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--ok);
}

.profile-equipment-section {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.profile-banner-container {
  width: 100%;
  height: 120px;
  border-radius: 15px;
  overflow: hidden;
  position: relative;
  box-shadow: var(--shadow);
}
.profile-banner {
  width: 100%;
  height: 100%;
  background: linear-gradient(45deg, var(--primary), var(--accent));
}
.profile-badge-container {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  margin-top: 10px;
}
.profile-badge {
  width: 70px;
  height: 70px;
  border-radius: 50%;
  background: rgba(255,255,255,0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
  box-shadow: var(--shadow);
  border: 3px solid transparent;
}
.profile-badge.equipped {
  border-color: var(--warn);
}
.equipment-label {
  font-size: 1.1rem;
  font-weight: bold;
  color: var(--muted);
  margin-bottom: 5px;
  text-align: center;
}

/* Profilvy - Spel-liknande layout */
.profile-view {
  display: flex;
  gap: 30px;
  margin: 30px 0;
  flex-wrap: wrap;
}
.profile-avatar-section-large {
  flex: 1;
  min-width: 300px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}
.profile-avatar-large {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  border: 5px solid var(--primary);
  object-fit: cover;
  background: var(--bg);
}
.profile-details-section {
  flex: 2;
  min-width: 300px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.profile-banner-large {
  height: 120px;
  border-radius: 15px;
  background: linear-gradient(45deg, var(--primary), var(--accent));
  position: relative;
  margin-bottom: 20px;
}
.profile-badge-large {
  position: absolute;
  bottom: -20px;
  right: 20px;
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: var(--bg);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 30px;
  border: 3px solid var(--primary);
}
.profile-name-large {
  font-size: 2rem;
  font-weight: bold;
  margin-top: 30px;
}
.profile-level-large {
  font-size: 1.2rem;
  color: var(--muted);
  margin-bottom: 20px;
}
.profile-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 15px;
  margin-top: 20px;
}
.profile-stat {
  background: rgba(255,255,255,0.1);
  border-radius: 10px;
  padding: 15px;
  text-align: center;
}
.stat-value {
  font-size: 1.8rem;
  font-weight: bold;
  color: var(--primary);
}
.stat-label {
  font-size: 0.9rem;
  color: var(--muted);
  margin-top: 5px;
}

/* Sidomeny för inställningar */
.sidebar {
  position: fixed;
  top: 0;
  right: -400px;
  width: 350px;
  height: 100vh;
  background: var(--panel);
  backdrop-filter: blur(10px);
  box-shadow: -5px 0 15px rgba(0,0,0,0.3);
  transition: right 0.3s ease;
  z-index: 1000;
  padding: 20px;
  overflow-y: auto;
}
.sidebar.open {
  right: 0;
}
.sidebar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding-bottom: 15px;
  border-bottom: 1px solid rgba(255,255,255,0.1);
}
.sidebar-close {
  background: none;
  border: none;
  color: var(--text);
  font-size: 1.5rem;
  cursor: pointer;
}
.settings-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}
.setting-item {
  background: rgba(255,255,255,0.1);
  border-radius: 12px;
  padding: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.setting-label {
  font-size: 1.1rem;
}
.setting-control {
  display: flex;
  gap: 10px;
  align-items: center;
}
.toggle-switch {
  position: relative;
  display: inline-block;
  width: 60px;
  height: 34px;
}
.toggle-switch input {
  opacity: 0;
  width: 0;
  height: 0;
}
.toggle-slider {
  position: absolute;
  cursor: pointer;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: var(--muted);
  transition: .4s;
  border-radius: 34px;
}
.toggle-slider:before {
  position: absolute;
  content: "";
  height: 26px;
  width: 26px;
  left: 4px;
  bottom: 4px;
  background-color: white;
  transition: .4s;
  border-radius: 50%;
}
input:checked + .toggle-slider {
  background-color: var(--primary);
}
input:checked + .toggle-slider:before {
  transform: translateX(26px);
}
.select-control {
  background: var(--bg);
  color: var(--text);
  border: 1px solid var(--muted);
  border-radius: 8px;
  padding: 8px 15px;
  font-size: 1rem;
}
.sidebar-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.5);
  z-index: 999;
  display: none;
}
.sidebar-overlay.open {
  display: block;
}

.game-area { text-align:center; }
.question { 
  font-size:3rem; 
  margin:30px 0; 
  background: rgba(255,255,255,0.1); 
  padding:20px; 
  border-radius:15px; 
  display:inline-block; 
}
.answers { 
  display:grid; 
  grid-template-columns:repeat(2,1fr); 
  gap:20px; 
  max-width:600px; 
  margin:0 auto; 
}
.answer-btn { 
  background: rgba(255,255,255,0.1); 
  border:3px solid rgba(255,255,255,0.2); 
  color: var(--text); 
  padding:20px; 
  font-size:1.8rem; 
  border-radius:12px; 
  cursor:pointer; 
  transition:all 0.3s; 
  min-height: 100px;
}
.answer-btn:hover { 
  background: rgba(255,255,255,0.2); 
  transform:scale(1.05); 
}
.timer { 
  font-size:2rem; 
  margin:20px 0; 
  color:var(--warn); 
}
.feedback { 
  font-size:2rem; 
  margin:20px 0; 
  height:60px; 
}
.correct { color: var(--ok); }
.wrong { color: var(--err); }
.shop-grid, .character-selection { 
  display:grid; 
  grid-template-columns: repeat(auto-fill,minmax(200px,1fr)); 
  gap:20px; 
  margin-top:20px; 
}
.shop-item, .character-option { 
  background: rgba(255,255,255,0.1); 
  border-radius:12px; 
  padding:15px; 
  text-align:center; 
  transition: all 0.3s; 
  cursor:pointer; 
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  min-height: 250px;
}
.shop-item:hover, .character-option:hover { 
  transform:translateY(-5px); 
  background: rgba(255,255,255,0.2); 
}
.shop-item img, .character-option img { 
  width:100px; 
  height:100px; 
  object-fit:contain; 
  margin-bottom:10px; 
  border-radius: 10px;
}
.shop-item.owned { border:3px solid var(--ok); }
.shop-item.equipped { border:3px solid var(--warn); }
.character-option.selected { 
  border:3px solid var(--warn); 
  background: rgba(255,255,255,0.2); 
}
.character-option.locked { 
  filter:grayscale(1); 
  opacity:0.6; 
  cursor:not-allowed; 
}
.unlock-level { 
  font-size:0.8rem; 
  margin-top:5px; 
  color:var(--warn); 
}
.game-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
  margin-top: 30px;
  width: 100%;
}
.game-card {
  background: rgba(255,255,255,0.1);
  border-radius: 15px;
  padding: 20px;
  text-align: center;
  box-shadow: var(--shadow);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-height: 300px;
}
.game-icon {
  font-size: 3rem;
  margin-bottom: 15px;
  color: var(--accent);
}
.difficulty-selector {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin: 15px 0;
  flex-wrap: wrap;
}
.difficulty-btn {
  padding: 8px 15px;
  border-radius: 20px;
  border: none;
  background: rgba(255,255,255,0.1);
  color: var(--text);
  cursor: pointer;
  transition: all 0.3s;
  white-space: nowrap;
}
.difficulty-btn.active {
  background: var(--primary);
  color: var(--bg);
  font-weight: bold;
}
.play-btn {
  margin-top: 15px;
  width: 100%;
  min-height: 60px;
}
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-top: 30px;
}
.stat-card {
  background: rgba(255,255,255,0.1);
  border-radius: 15px;
  padding: 20px;
  text-align: center;
  min-height: 150px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.back-btn {
  margin-top: 20px;
  background: var(--accent);
  min-height: 70px;
}
/* Samma storlek för alla huvudmenyknappar */
.menu-btn {
  min-height: 120px;
  font-size: 1.2rem;
}
.game-progress {
  display: flex;
  justify-content: center;
  margin: 20px 0;
  gap: 5px;
}
.progress-dot {
  width: 15px;
  height: 15px;
  border-radius: 50%;
  background: var(--muted);
  transition: all 0.3s;
}
.progress-dot.active {
  background: var(--primary);
  transform: scale(1.2);
}
.progress-dot.completed {
  background: var(--ok);
}
.category-tabs {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin: 20px 0;
  flex-wrap: wrap;
}
.category-tab {
  padding: 10px 20px;
  border-radius: 20px;
  border: none;
  background: rgba(255,255,255,0.1);
  color: var(--text);
  cursor: pointer;
  transition: all 0.3s;
}
.category-tab.active {
  background: var(--primary);
  color: var(--bg);
  font-weight: bold;
}
.shop-badge {
  font-size: 3rem;
  margin-bottom: 15px;
}
.shop-banner {
  width: 100%;
  height: 80px;
  border-radius: 8px;
  margin-bottom: 15px;
}

/* Responsiva justeringar */
@media (max-width: 1200px) {
  .container {
    padding: 15px;
  }
}

@media (max-width: 768px) {
  .container {
    padding: 10px;
  }
  
  header {
    flex-direction: column;
    gap: 15px;
    text-align: center;
  }
  
  .logo {
    font-size: 1.5rem;
  }
  
  .button-grid, .game-grid {
    grid-template-columns: 1fr;
  }
  
  .answers {
    grid-template-columns: 1fr;
  }
  
  .question {
    font-size: 2rem;
    padding: 15px;
  }
  
  .shop-grid, .character-selection {
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  }
  
  .shop-item, .character-option {
    min-height: 220px;
    padding: 10px;
  }
  
  .shop-item img, .character-option img {
    width: 80px;
    height: 80px;
  }
  
  .btn {
    min-height: 100px;
    padding: 12px 20px;
    font-size: 1.1rem;
  }
  
  .menu-btn {
    min-height: 100px;
    font-size: 1.1rem;
  }
  
  .game-card {
    min-height: 280px;
    padding: 15px;
  }
  
  .stats-grid {
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  }
  
  .stat-card {
    min-height: 120px;
    padding: 15px;
  }
  
  .profile-display {
    flex-direction: column;
    align-items: center;
  }
  
  .profile-avatar-section {
    flex: 0 0 auto;
  }
  
  .profile-avatar-container {
    width: 180px;
    height: 180px;
  }
  
  .profile-banner-container {
    height: 100px;
  }
  
  .profile-view {
    flex-direction: column;
  }
  
  .sidebar {
    width: 100%;
    right: -100%;
  }
  
  .simple-profile-avatar-container {
    width: 120px;
    height: 120px;
  }
}

@media (max-width: 480px) {
  .screen {
    padding: 20px 15px;
  }
  
  h1 {
    font-size: 1.8rem;
  }
  
  h2 {
    font-size: 1.5rem;
  }
  
  .logo {
    font-size: 1.3rem;
  }
  
  .points, .level {
    padding: 6px 12px;
    font-size: 0.9rem;
  }
  
  .shop-grid, .character-selection {
    grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
    gap: 15px;
  }
  
  .shop-item, .character-option {
    min-height: 200px;
  }
  
  .shop-item img, .character-option img {
    width: 70px;
    height: 70px;
  }
  
  .btn {
    min-height: 90px;
    padding: 10px 15px;
    font-size: 1rem;
  }
  
  .menu-btn {
    min-height: 90px;
    font-size: 1rem;
  }
  
  .game-card {
    min-height: 260px;
    padding: 12px;
  }
  
  .question {
    font-size: 1.8rem;
    padding: 12px;
  }
  
  .answer-btn {
    padding: 15px;
    font-size: 1.5rem;
    min-height: 80px;
  }
  
  .stats-grid {
    grid-template-columns: 1fr 1fr;
    gap: 15px;
  }
  
  .stat-card {
    min-height: 100px;
    padding: 12px;
  }
  
  .profile-avatar-container {
    width: 150px;
    height: 150px;
  }
  
  .profile-level-badge {
    width: 40px;
    height: 40px;
    font-size: 1rem;
  }
  
  .profile-badge {
    width: 60px;
    height: 60px;
    font-size: 1.5rem;
  }
  
  .profile-name {
    font-size: 1.4rem;
  }
  
  .profile-avatar-large {
    width: 150px;
    height: 150px;
  }
  
  .profile-banner-large {
    height: 80px;
  }
  
  .profile-badge-large {
    width: 50px;
    height: 50px;
    font-size: 24px;
    bottom: -15px;
  }
  
  .profile-name-large {
    font-size: 1.6rem;
  }
  
  .simple-profile-avatar-container {
    width: 100px;
    height: 100px;
  }
}
</style>
</head>
<body>
<div class="container">
<header>
<div class="logo"><span>🧮 Math Quest</span></div>
<div class="user-info">
<div class="points">⭐ <span id="pointsDisplay">0</span></div>
<div class="level">Nivå: <span id="levelDisplay">1</span></div>
<div class="profile-btn" id="profileHeaderBtn">
  <img id="profileHeaderImg" src="" alt="Profil">
</div>
</div>
</header>

<!-- HUVUDMENY -->
<section id="menuScreen" class="screen">
<h1>Välkommen till Math Quest!</h1>
<p>Välj ett spelläge och börja lära dig matematik på ett roligt sätt!</p>

<!-- Förenklad profilvisning i huvudmenyn - bara avatar -->
<div class="simple-profile-display">
  <div class="simple-profile-avatar-container">
    <img id="simpleProfileAvatar" class="simple-profile-avatar" src="" alt="Profilbild">
  </div>
</div>

<div class="button-grid">
<button class="btn menu-btn" onclick="showScreen('gameSelectionScreen')">
  <i>🎮</i><span>Spela</span>
</button>
<button class="btn menu-btn" onclick="showScreen('characterScreen')"><i>👤</i><span>Anpassa Profil</span></button>
<button class="btn menu-btn" onclick="showScreen('shopScreen')"><i>🛍️</i><span>Butik</span></button>
<button class="btn menu-btn" onclick="showScreen('statsScreen')"><i>📊</i><span>Statistik</span></button>
</div>
</section>

<!-- SPELVALSSIDA -->
<section id="gameSelectionScreen" class="screen hidden">
<h2>Välj ett spel</h2>
<p>Välj vilken typ av matematik du vill öva på!</p>

<div class="game-grid">
  <div class="game-card">
    <div class="game-icon"><i>➕</i></div>
    <h3>Addition Äventyr</h3>
    <p>Öva på dina additionsfärdigheter!</p>
    <div class="difficulty-selector">
      <button class="difficulty-btn active" data-diff="easy">Lätt</button>
      <button class="difficulty-btn" data-diff="medium">Medel</button>
      <button class="difficulty-btn" data-diff="hard">Svår</button>
    </div>
    <button class="btn play-btn" data-game="addition">Starta</button>
  </div>

  <div class="game-card">
    <div class="game-icon"><i>➖</i></div>
    <h3>Subtraktion Safari</h3>
    <p>Bli mästare på subtraktion!</p>
    <div class="difficulty-selector">
      <button class="difficulty-btn active" data-diff="easy">Lätt</button>
      <button class="difficulty-btn" data-diff="medium">Medel</button>
      <button class="difficulty-btn" data-diff="hard">Svår</button>
    </div>
    <button class="btn play-btn" data-game="subtraction">Starta</button>
  </div>

  <div class="game-card">
    <div class="game-icon"><i>✖️</i></div>
    <h3>Multiplikation Mysteries</h3>
    <p>Bli en multiplikationsexpert!</p>
    <div class="difficulty-selector">
      <button class="difficulty-btn active" data-diff="easy">Lätt</button>
      <button class="difficulty-btn" data-diff="medium">Medel</button>
      <button class="difficulty-btn" data-diff="hard">Svår</button>
    </div>
    <button class="btn play-btn" data-game="multiplication">Starta</button>
  </div>
  
  <div class="game-card">
    <div class="game-icon"><i>➗</i></div>
    <h3>Division Djungel</h3>
    <p>Utforska divisionens mysterier!</p>
    <div class="difficulty-selector">
      <button class="difficulty-btn active" data-diff="easy">Lätt</button>
      <button class="difficulty-btn" data-diff="medium">Medel</button>
      <button class="difficulty-btn" data-diff="hard">Svår</button>
    </div>
    <button class="btn play-btn" data-game="division">Starta</button>
  </div>
</div>

<button class="btn back-btn" onclick="showScreen('menuScreen')">⬅️ Tillbaka till huvudmeny</button>
</section>

<!-- SPELSKÄRM -->
<section id="gameScreen" class="screen hidden">
<h2 id="gameTitle">Matte-Spel</h2>
<div class="game-progress" id="gameProgress"></div>
<div class="game-area">
<div class="timer" id="timer">⏳ 20</div>
<div class="question" id="question"></div>
<div class="answers" id="answers"></div>
<div class="feedback" id="feedback"></div>
<button class="btn back-btn" onclick="exitGame()">⬅️ Avsluta spelet</button>
</div>
</section>

<!-- BUTIK - Bara badges och banners -->
<section id="shopScreen" class="screen hidden">
<h2>🛍️ Butik</h2>
<p>Köp coola badges och banners för att anpassa din profil!</p>
<div class="category-tabs">
  <button class="category-tab active" data-category="all">Alla objekt</button>
  <button class="category-tab" data-category="banners">Banners</button>
  <button class="category-tab" data-category="badges">Badges</button>
</div>
<div class="shop-grid" id="shopItems"></div>
<button class="btn back-btn" onclick="showScreen('menuScreen')">⬅️ Tillbaka till huvudmeny</button>
</section>

<!-- STATISTIK -->
<section id="statsScreen" class="screen hidden">
<h2>📊 Statistik</h2>
<div class="stats-grid">
<div class="stat-card"><div class="stat-value" id="statPoints">0</div><div class="stat-label">Poäng</div></div>
<div class="stat-card"><div class="stat-value" id="statGames">0</div><div class="stat-label">Spelade rundor</div></div>
<div class="stat-card"><div class="stat-value" id="statCorrect">0</div><div class="stat-label">Rätta svar</div></div>
<div class="stat-card"><div class="stat-value" id="statWrong">0</div><div class="stat-label">Fel svar</div></div>
<div class="stat-card"><div class="stat-value" id="statAccuracy">0%</div><div class="stat-label">Träffsäkerhet</div></div>
<div class="stat-card"><div class="stat-value" id="statLevel">1</div><div class="stat-label">Nuvarande nivå</div></div>
</div>
<button class="btn back-btn" onclick="showScreen('menuScreen')">⬅️ Tillbaka till huvudmeny</button>
</section>

<!-- PROFILSIDA -->
<section id="profileScreen" class="screen hidden">
<h2>👤 Min Profil</h2>

<div class="profile-view">
  <div class="profile-avatar-section-large">
    <img id="profileAvatarProfile" class="profile-avatar-large" src="" alt="Profilbild">
    <button class="btn" onclick="openSettings()">⚙️ Inställningar</button>
  </div>
  
  <div class="profile-details-section">
    <div class="profile-banner-large" id="profileBannerProfile">
      <div class="profile-badge-large" id="profileBadgeProfile">1</div>
    </div>
    
    <div class="profile-name-large" id="profileNameProfile">MatteHjälte</div>
    <div class="profile-level-large">Nivå <span id="profileLevelProfile">1</span></div>
    
    <div class="profile-stats">
      <div class="profile-stat">
        <div class="stat-value" id="statPointsProfile">0</div>
        <div class="stat-label">Poäng</div>
      </div>
      <div class="profile-stat">
        <div class="stat-value" id="statGamesProfile">0</div>
        <div class="stat-label">Spelade rundor</div>
      </div>
      <div class="profile-stat">
        <div class="stat-value" id="statCorrectProfile">0</div>
        <div class="stat-label">Rätta svar</div>
      </div>
      <div class="profile-stat">
        <div class="stat-value" id="statWrongProfile">0</div>
        <div class="stat-label">Fel svar</div>
      </div>
      <div class="profile-stat">
        <div class="stat-value" id="statAccuracyProfile">0%</div>
        <div class="stat-label">Träffsäkerhet</div>
      </div>
    </div>
  </div>
</div>

<button class="btn back-btn" onclick="showScreen('menuScreen')">⬅️ Tillbaka till huvudmeny</button>
</section>

<!-- ANPASSA PROFIL - Bara profilbilder -->
<section id="characterScreen" class="screen hidden">
<h2>👤 Anpassa din profil</h2>
<p>Välj din profilbild bland dessa roliga karaktärer!</p>
<div class="character-selection" id="characterSelection"></div>
<button class="btn back-btn" onclick="showScreen('menuScreen')">⬅️ Tillbaka till huvudmeny</button>
</section>

<!-- SIDOMENY FÖR INSTÄLLNINGAR -->
<div class="sidebar" id="settingsSidebar">
  <div class="sidebar-header">
    <h2>⚙️ Inställningar</h2>
    <button class="sidebar-close" onclick="closeSettings()">✕</button>
  </div>
  
  <div class="settings-grid">
    <div class="setting-item">
      <div class="setting-label">Ljud</div>
      <div class="setting-control">
        <label class="toggle-switch">
          <input type="checkbox" id="soundToggle" checked>
          <span class="toggle-slider"></span>
        </label>
      </div>
    </div>
    
    <div class="setting-item">
      <div class="setting-label">Musik</div>
      <div class="setting-control">
        <label class="toggle-switch">
          <input type="checkbox" id="musicToggle" checked>
          <span class="toggle-slider"></span>
        </label>
      </div>
    </div>
    
    <div class="setting-item">
      <div class="setting-label">Språk</div>
      <div class="setting-control">
        <select class="select-control" id="languageSelect">
          <option value="sv">Svenska</option>
          <option value="en">English</option>
          <option value="es">Español</option>
          <option value="fr">Français</option>
        </select>
      </div>
    </div>
    
    <div class="setting-item">
      <div class="setting-label">Mörkt läge</div>
      <div class="setting-control">
        <label class="toggle-switch">
          <input type="checkbox" id="darkModeToggle" checked>
          <span class="toggle-slider"></span>
        </label>
      </div>
    </div>
  </div>
</div>

<div class="sidebar-overlay" id="sidebarOverlay" onclick="closeSettings()"></div>
</div>

<script>
// Profil och spel
const PROFILE = {
  points: 100,
  level: 1,
  games: 0,
  correct: 0,
  wrong: 0,
  ownedItems: ['default-banner', 'default-badge', 'mickey'],
  equipped: { 
    profilePic: 'mickey',
    banner: 'default-banner',
    badge: 'default-badge'
  },
  unlockedCharacters: ['mickey'],
  settings: {
    sound: true,
    music: true,
    language: 'sv',
    darkMode: true
  }
};

// Karaktärer för profilbilder
const CHARACTERS = [
  {id:'mickey', name:'Mickey Mouse', img:'Mickey.webp', unlockLevel:1, category: 'avatars'},
  {id:'bugs', name:'Bugs Bunny', img:'Bugs Bunny.webp', unlockLevel:2, category: 'avatars'},
  {id:'spongebob', name:'SpongeBob SquarePants', img:'SpongeBob SquarePants.png', unlockLevel:3, category: 'avatars'},
  {id:'donald', name:'Donald Duck', img:'Donald Duck.webp', unlockLevel:5, category: 'avatars'},
  {id:'scooby', name:'Scooby-Doo', img:'Scooby-Doo.webp', unlockLevel:6, category: 'avatars'},
  {id:'pikachu', name:'Pikachu', img:'Pikachu.png', unlockLevel:9, category: 'avatars'},
  {id:'tweety', name:'Tweety Bird', img:'Tweety Bird.webp', unlockLevel:16, category: 'avatars'},
  {id:'powerpuff', name:'The Powerpuff Girls', img:'The Powerpuff Girls.webp', unlockLevel:17, category: 'avatars'},
  {id:'garfield', name:'Garfield', img:'Garfield.webp', unlockLevel:19, category: 'avatars'},
  {id:'pooh', name:'Winnie the Pooh', img:'Winnie the Pooh.webp', unlockLevel:28, category: 'avatars'},
  {id:'peppa', name:'Peppa Pig', img:'Peppa Pig.webp', unlockLevel:31, category: 'avatars'},
  {id:'hellokitty', name:'Hello Kitty', img:'Hello Kitty.webp', unlockLevel:34, category: 'avatars'},
  {id:'pluto', name:'Pluto', img:'Pluto.png', unlockLevel:42, category: 'avatars'},
  {id:'dora', name:'Dora the Explorer', img:'Dora the Explorer.webp', unlockLevel:49, category: 'avatars'},
  {id:'doraemon', name:'Doraemon', img:'Doraemon.png', unlockLevel:50, category: 'avatars'}
];

// Banner-objekt - Fler banners
const BANNERS = [
  {id:'default-banner', name:'Standard Banner', img:'', color:'linear-gradient(45deg, #22d3ee, #a78bfa)', price:0, category: 'banners'},
  {id:'math-banner', name:'Matte Banner', img:'', color:'linear-gradient(45deg, #f59e0b, #ef4444)', price:25, category: 'banners'},
  {id:'galaxy-banner', name:'Galaxy Banner', img:'', color:'linear-gradient(45deg, #8b5cf6, #ec4899)', price:40, category: 'banners'},
  {id:'ocean-banner', name:'Ocean Banner', img:'', color:'linear-gradient(45deg, #06b6d4, #10b981)', price:35, category: 'banners'},
  {id:'fire-banner', name:'Fire Banner', img:'', color:'linear-gradient(45deg, #f97316, #eab308)', price:30, category: 'banners'},
  {id:'rainbow-banner', name:'Rainbow Banner', img:'', color:'linear-gradient(45deg, #ef4444, #f59e0b, #84cc16, #06b6d4, #8b5cf6)', price:50, category: 'banners'},
  {id:'space-banner', name:'Space Banner', img:'', color:'linear-gradient(45deg, #1e3a8a, #7e22ce)', price:45, category: 'banners'},
  {id:'sunset-banner', name:'Sunset Banner', img:'', color:'linear-gradient(45deg, #f97316, #dc2626, #7c2a12)', price:38, category: 'banners'},
  {id:'forest-banner', name:'Forest Banner', img:'', color:'linear-gradient(45deg, #15803d, #65a30d)', price:32, category: 'banners'},
  {id:'gold-banner', name:'Gold Banner', img:'', color:'linear-gradient(45deg, #fbbf24, #f59e0b, #d97706)', price:55, category: 'banners'},
  {id:'ice-banner', name:'Ice Banner', img:'', color:'linear-gradient(45deg, #67e8f9, #22d3ee, #0ea5e9)', price:42, category: 'banners'},
  {id:'lava-banner', name:'Lava Banner', img:'', color:'linear-gradient(45deg, #dc2626, #ea580c, #f59e0b)', price:48, category: 'banners'}
];

// Badge-objekt - Fler badges
const BADGES = [
  {id:'default-badge', name:'Standard Badge', img:'1', price:0, category: 'badges'},
  {id:'star-badge', name:'Stjärnbadge', img:'⭐', price:20, category: 'badges'},
  {id:'math-badge', name:'Mattebadge', img:'🧮', price:30, category: 'badges'},
  {id:'crown-badge', name:'Kronbadge', img:'👑', price:40, category: 'badges'},
  {id:'fire-badge', name:'Eldbadge', img:'🔥', price:35, category: 'badges'},
  {id:'diamond-badge', name:'Diamantbadge', img:'💎', price:45, category: 'badges'},
  {id:'rocket-badge', name:'Raketbadge', img:'🚀', price:38, category: 'badges'},
  {id:'trophy-badge', name:'Trophébadge', img:'🏆', price:50, category: 'badges'},
  {id:'lightning-badge', name:'Blixtbadge', img:'⚡', price:32, category: 'badges'},
  {id:'shield-badge', name:'Sköldbadge', img:'🛡️', price:28, category: 'badges'},
  {id:'brain-badge', name:'Hjärnbadge', img:'🧠', price:42, category: 'badges'},
  {id:'medal-badge', name:'Medaljbadge', img:'🎖️', price:46, category: 'badges'},
  {id:'moon-badge', name:'Månebadge', img:'🌙', price:24, category: 'badges'},
  {id:'sun-badge', name:'Solbadge', img:'☀️', price:26, category: 'badges'},
  {id:'heart-badge', name:'Hjärtabadge', img:'❤️', price:22, category: 'badges'}
];

// Skapa butik - bara badges och banners
const SHOP_ITEMS = [
  ...BANNERS,
  ...BADGES
];

let timerId=null;
let timeLeft=20;
let correctAnswer=null;
let currentMode='';
let currentDifficulty='easy';
let currentGameSession = {
  totalQuestions: 10,
  currentQuestion: 0,
  correctAnswers: 0
};
let currentShopCategory = 'all';

function $(id){ return document.getElementById(id); }

function showScreen(screenId){
  document.querySelectorAll('.screen').forEach(s=>s.classList.add('hidden'));
  $(screenId).classList.remove('hidden');
  updateHeader();
  if(screenId==='shopScreen') renderShop();
  if(screenId==='statsScreen') renderStats();
  if(screenId==='characterScreen') renderCharacterSelection();
  if(screenId==='profileScreen') renderProfileScreen();
  if(screenId==='menuScreen') updateProfileDisplay();
}

function updateHeader(){
  $("pointsDisplay").textContent=PROFILE.points;
  $("levelDisplay").textContent=PROFILE.level;
  
  // Uppdatera profilbild i headern
  const avatar = CHARACTERS.find(char => char.id === PROFILE.equipped.profilePic) || CHARACTERS[0];
  $("profileHeaderImg").src = avatar.img;
}

function updateProfileDisplay(){
  // Uppdatera profilbild i huvudmenyn (förenklad version)
  const avatar = CHARACTERS.find(char => char.id === PROFILE.equipped.profilePic) || CHARACTERS[0];
  $("simpleProfileAvatar").src = avatar.img;
}

function renderProfileScreen() {
  // Uppdatera profilbild på profilsidan
  const avatar = CHARACTERS.find(char => char.id === PROFILE.equipped.profilePic) || CHARACTERS[0];
  $("profileAvatarProfile").src = avatar.img;
  
  // Uppdatera banner på profilsidan
  const banner = BANNERS.find(b => b.id === PROFILE.equipped.banner) || BANNERS[0];
  $("profileBannerProfile").style.background = banner.color;
  
  // Uppdatera badge på profilsidan
  const badge = BADGES.find(b => b.id === PROFILE.equipped.badge) || BADGES[0];
  $("profileBadgeProfile").textContent = badge.img;
  
  // Uppdatera nivå och namn på profilsidan
  $("profileLevelProfile").textContent = PROFILE.level;
  $("profileNameProfile").textContent = `MatteHjälte Nivå ${PROFILE.level}`;
  
  // Uppdatera statistik på profilsidan
  $("statPointsProfile").textContent = PROFILE.points;
  $("statGamesProfile").textContent = PROFILE.games;
  $("statCorrectProfile").textContent = PROFILE.correct;
  $("statWrongProfile").textContent = PROFILE.wrong;
  const total = PROFILE.correct + PROFILE.wrong;
  $("statAccuracyProfile").textContent = `${total>0?Math.round(PROFILE.correct/total*100):0}%`;
}

function openSettings() {
  $("settingsSidebar").classList.add("open");
  $("sidebarOverlay").classList.add("open");
  
  // Uppdatera inställningskontroller med aktuella värden
  $("soundToggle").checked = PROFILE.settings.sound;
  $("musicToggle").checked = PROFILE.settings.music;
  $("languageSelect").value = PROFILE.settings.language;
  $("darkModeToggle").checked = PROFILE.settings.darkMode;
}

function closeSettings() {
  $("settingsSidebar").classList.remove("open");
  $("sidebarOverlay").classList.remove("open");
}

function startGame(mode, difficulty){
  currentMode=mode;
  currentDifficulty = difficulty;
  
  // Återställ speldata för ny session
  currentGameSession.currentQuestion = 0;
  currentGameSession.correctAnswers = 0;
  
  showScreen('gameScreen');
  const titles={
    addition:'Addition Äventyr', 
    subtraction:'Subtraktion Safari', 
    multiplication:'Multiplikation Mysteries', 
    division:'Division Djungel'
  };
  $("gameTitle").textContent=titles[mode]||'Matte-Spel';
  
  // Uppdatera progressindikatorn
  updateProgressIndicator();
  
  nextQuestion(mode, difficulty);
}

function updateProgressIndicator() {
  const progressContainer = $("gameProgress");
  progressContainer.innerHTML = '';
  
  for (let i = 0; i < currentGameSession.totalQuestions; i++) {
    const dot = document.createElement('div');
    dot.className = 'progress-dot';
    
    if (i < currentGameSession.currentQuestion) {
      dot.classList.add('completed');
    } else if (i === currentGameSession.currentQuestion) {
      dot.classList.add('active');
    }
    
    progressContainer.appendChild(dot);
  }
}

function nextQuestion(mode, difficulty){
  if(timerId) clearInterval(timerId);
  
  // Kolla om vi har spelat alla frågor
  if (currentGameSession.currentQuestion >= currentGameSession.totalQuestions) {
    finishSession();
    return;
  }
  
  // Anpassa svårighetsnivån
  let maxNumber, timeLimit;
  switch(difficulty) {
    case 'easy':
      maxNumber = Math.min(20, 5 + PROFILE.level);
      timeLimit = 25;
      break;
    case 'medium':
      maxNumber = Math.min(50, 10 + PROFILE.level * 2);
      timeLimit = 20;
      break;
    case 'hard':
      maxNumber = Math.min(100, 15 + PROFILE.level * 3);
      timeLimit = 15;
      break;
    default:
      maxNumber = Math.min(50, 10 + PROFILE.level * 2);
      timeLimit = 20;
  }
  
  let a,b,op,answer;
  if(mode==='addition'){a=randomInt(1,maxNumber);b=randomInt(1,maxNumber);op='+';answer=a+b;}
  if(mode==='subtraction'){a=randomInt(1,maxNumber);b=randomInt(1,a);op='-';answer=a-b;}
  if(mode==='multiplication'){a=randomInt(1,Math.min(12,Math.floor(maxNumber/5)));b=randomInt(1,Math.min(12,Math.floor(maxNumber/5)));op='×';answer=a*b;}
  if(mode==='division'){b=randomInt(1,Math.min(12,Math.floor(maxNumber/5)));answer=randomInt(1,Math.min(12,Math.floor(maxNumber/5)));a=b*answer;op='÷';}
  correctAnswer=answer;
  $("question").textContent=`${a} ${op} ${b} = ?`;
  let answers=[correctAnswer];
  while(answers.length<4){
    let wrong=correctAnswer+randomInt(-5,5);
    if(wrong>=0 && !answers.includes(wrong)) answers.push(wrong);
  }
  answers.sort(()=>Math.random()-0.5);
  $("answers").innerHTML='';
  answers.forEach(ans=>{
    const btn=document.createElement('button');
    btn.className='answer-btn';
    btn.textContent=ans;
    btn.onclick=()=>checkAnswer(ans);
    $("answers").appendChild(btn);
  });
  timeLeft=timeLimit;
  $("timer").textContent=`⏳ ${timeLeft}`;
  $("feedback").textContent='';
  timerId=setInterval(()=>{
    timeLeft--;
    $("timer").textContent=`⏳ ${timeLeft}`;
    if(timeLeft<=0) finishQuestion(false);
  },1000);
}

function checkAnswer(answer){ finishQuestion(answer===correctAnswer); }

function finishQuestion(isCorrect){
  clearInterval(timerId);
  PROFILE.games++;
  currentGameSession.currentQuestion++;
  
  if(isCorrect){
    PROFILE.correct++;
    currentGameSession.correctAnswers++;
    let pointsEarned=10+Math.floor(timeLeft/3)+PROFILE.level;
    if(currentDifficulty === 'medium') pointsEarned *= 1.5;
    if(currentDifficulty === 'hard') pointsEarned *= 2;
    PROFILE.points+=Math.floor(pointsEarned);
    $("feedback").textContent=`✅ Rätt! +${Math.floor(pointsEarned)} poäng`;
    $("feedback").className='feedback correct';
  } else {
    PROFILE.wrong++;
    $("feedback").textContent='❌ Fel! Försök igen.';
    $("feedback").className='feedback wrong';
  }
  
  checkLevelUp();
  
  // Uppdatera progressindikatorn
  updateProgressIndicator();
  
  // Vänta lite innan nästa fråga
  setTimeout(() => {
    if (currentGameSession.currentQuestion < currentGameSession.totalQuestions) {
      nextQuestion(currentMode, currentDifficulty);
    } else {
      finishSession();
    }
  }, 1500);
}

function finishSession() {
  clearInterval(timerId);
  
  // Beräkna bonuspoäng baserat på prestation
  const accuracy = currentGameSession.correctAnswers / currentGameSession.totalQuestions;
  let bonusPoints = 0;
  
  if (accuracy >= 0.9) {
    bonusPoints = 50;
    $("feedback").textContent = `🎉 Fantastiskt! Du fick ${currentGameSession.correctAnswers}/${currentGameSession.totalQuestions} rätt! +${bonusPoints} bonuspoäng!`;
  } else if (accuracy >= 0.7) {
    bonusPoints = 30;
    $("feedback").textContent = `👏 Bra jobbat! Du fick ${currentGameSession.correctAnswers}/${currentGameSession.totalQuestions} rätt! +${bonusPoints} bonuspoäng!`;
  } else if (accuracy >= 0.5) {
    bonusPoints = 15;
    $("feedback").textContent = `👍 Bra försök! Du fick ${currentGameSession.correctAnswers}/${currentGameSession.totalQuestions} rätt! +${bonusPoints} bonuspoäng!`;
  } else {
    $("feedback").textContent = `💪 Fortsätt öva! Du fick ${currentGameSession.correctAnswers}/${currentGameSession.totalQuestions} rätt!`;
  }
  
  PROFILE.points += bonusPoints;
  $("feedback").className = 'feedback correct';
  
  // Återgå till huvudmenyn efter en kort fördröjning
  setTimeout(() => {
    showScreen('menuScreen');
  }, 3000);
}

function checkLevelUp(){
  const pointsNeeded=PROFILE.level*100;
  if(PROFILE.points>=pointsNeeded){
    PROFILE.level++;
    // När spelaren går upp i nivå, lås upp karaktärer för den nivån
    CHARACTERS.forEach(c=>{
      if(c.unlockLevel===PROFILE.level && !PROFILE.unlockedCharacters.includes(c.id)) {
        PROFILE.unlockedCharacters.push(c.id);
        // LÄGG TILL I ownedItems också så att de kan användas direkt
        if (!PROFILE.ownedItems.includes(c.id)) {
          PROFILE.ownedItems.push(c.id);
        }
      }
    });
    $("feedback").textContent+=` 🎉 Ny nivå: ${PROFILE.level}!`;
  }
}

function exitGame(){ 
  if(timerId) clearInterval(timerId); 
  showScreen('gameSelectionScreen'); 
}

function renderShop(){
  const container=$("shopItems"); 
  container.innerHTML='';
  
  const filteredItems = SHOP_ITEMS.filter(item => 
    currentShopCategory === 'all' || item.category === currentShopCategory
  );
  
  filteredItems.forEach(item=>{
    const owned=PROFILE.ownedItems.includes(item.id);
    const equipped = 
      (item.category === 'banners' && PROFILE.equipped.banner === item.id) ||
      (item.category === 'badges' && PROFILE.equipped.badge === item.id);
    
    const elem=document.createElement('div'); 
    elem.className='shop-item';
    if(owned) elem.classList.add('owned'); 
    if(equipped) elem.classList.add('equipped');
    
    // Visa olika innehåll beroende på typ
    if (item.category === 'banners') {
      elem.innerHTML = `
        <div class="shop-banner" style="background:${item.color};"></div>
        <h3>${item.name}</h3>
        <p>${item.price} poäng</p>
      `;
    } else if (item.category === 'badges') {
      elem.innerHTML = `
        <div class="shop-badge">${item.img}</div>
        <h3>${item.name}</h3>
        <p>${item.price} poäng</p>
      `;
    }
    
    const btn=document.createElement('button'); 
    btn.className='btn';
    
    if(owned){
      btn.textContent = equipped ? 'Avlägsna' : 'Använd'; 
      btn.onclick = () => {
        if (equipped) {
          if (item.category === 'banners') PROFILE.equipped.banner = "default-banner";
          if (item.category === 'badges') PROFILE.equipped.badge = "default-badge";
        } else {
          if (item.category === 'banners') PROFILE.equipped.banner = item.id;
          if (item.category === 'badges') PROFILE.equipped.badge = item.id;
        }
        renderShop(); 
        updateProfileDisplay();
        renderProfileScreen();
      };
    } else {
      btn.textContent='Köp'; 
      btn.onclick=()=>buyItem(item); 
      if(PROFILE.points<item.price){
        btn.disabled=true; 
        btn.textContent='För dyrt';
      }
    }
    
    elem.appendChild(btn); 
    container.appendChild(elem);
  });
}

function buyItem(item){ 
  if(PROFILE.points>=item.price){
    PROFILE.points-=item.price; 
    PROFILE.ownedItems.push(item.id); 
    renderShop(); 
    updateHeader();
  } 
}

function renderStats(){
  $("statPoints").textContent=PROFILE.points;
  $("statGames").textContent=PROFILE.games;
  $("statCorrect").textContent=PROFILE.correct;
  $("statWrong").textContent=PROFILE.wrong;
  $("statLevel").textContent=PROFILE.level;
  const total=PROFILE.correct+PROFILE.wrong;
  $("statAccuracy").textContent=`${total>0?Math.round(PROFILE.correct/total*100):0}%`;
}

function renderCharacterSelection(){
  const container=$("characterSelection"); 
  container.innerHTML='';
  
  CHARACTERS.forEach(item=>{
    const unlocked = PROFILE.unlockedCharacters.includes(item.id);
    const equipped = PROFILE.equipped.profilePic === item.id;
    
    const elem=document.createElement('div'); 
    elem.className='character-option';
    if(equipped) elem.classList.add('selected'); 
    if(!unlocked) elem.classList.add('locked');
    
    elem.innerHTML = `
      <img src="${item.img}" alt="${item.name}">
      <h3>${item.name}</h3>
      ${!unlocked ? `<div class="unlock-level">Lås upp vid nivå ${item.unlockLevel}</div>` : ''}
    `;
    
    if(unlocked) {
      elem.onclick = () => {
        PROFILE.equipped.profilePic = item.id;
        renderCharacterSelection(); 
        updateProfileDisplay();
        updateHeader();
      };
    } else {
      elem.onclick = null;
    }
    
    container.appendChild(elem);
  });
}

function randomInt(min,max){return Math.floor(Math.random()*(max-min+1))+min;}

// Lägg till event listeners för svårighetsnivåer och spelknappar
document.addEventListener('DOMContentLoaded', function() {
  // Svårighetsnivåer
  document.querySelectorAll('.difficulty-btn').forEach(btn => {
    btn.addEventListener('click', function() {
      const parent = this.closest('.game-card');
      parent.querySelectorAll('.difficulty-btn').forEach(b => b.classList.remove('active'));
      this.classList.add('active');
    });
  });
  
  // Spelknappar
  document.querySelectorAll('.play-btn').forEach(btn => {
    btn.addEventListener('click', function() {
      const gameCard = this.closest('.game-card');
      const gameType = this.getAttribute('data-game');
      const difficulty = gameCard.querySelector('.difficulty-btn.active').getAttribute('data-diff');
      startGame(gameType, difficulty);
    });
  });
  
  // Butikskategorier
  document.querySelectorAll('#shopScreen .category-tab').forEach(tab => {
    tab.addEventListener('click', function() {
      document.querySelectorAll('#shopScreen .category-tab').forEach(t => t.classList.remove('active'));
      this.classList.add('active');
      currentShopCategory = this.getAttribute('data-category');
      renderShop();
    });
  });
  
  // Profilknapp i headern
  $("profileHeaderBtn").addEventListener('click', function() {
    showScreen('profileScreen');
  });
  
  // Inställningskontroller
  $("soundToggle").addEventListener('change', function() {
    PROFILE.settings.sound = this.checked;
  });
  
  $("musicToggle").addEventListener('change', function() {
    PROFILE.settings.music = this.checked;
  });
  
  $("languageSelect").addEventListener('change', function() {
    PROFILE.settings.language = this.value;
  });
  
  $("darkModeToggle").addEventListener('change', function() {
    PROFILE.settings.darkMode = this.checked;
    // Ändra färgtemat baserat på inställningen
    if (this.checked) {
      document.documentElement.style.setProperty('--bg', '#13213f');
      document.documentElement.style.setProperty('--panel', '#111827ee');
      document.documentElement.style.setProperty('--card', '#0b1220cc');
      document.documentElement.style.setProperty('--text', '#e5e7eb');
    } else {
      document.documentElement.style.setProperty('--bg', '#f0f4f8');
      document.documentElement.style.setProperty('--panel', '#ffffff');
      document.documentElement.style.setProperty('--card', '#ffffff');
      document.documentElement.style.setProperty('--text', '#1a202c');
    }
  });
});

showScreen('menuScreen');
</script>
</body>
</html>
