# STIMULAI
# Dashboard Code
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>STIMULAI – Smart Traffic Management Using AI</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    :root {
      --bg: #050810;
      --card: #101522;
      --accent: #00e0ff;
      --accent-soft: rgba(0, 224, 255, 0.08);
      --text: #f5f7ff;
      --muted: #9ba4c7;
      --danger: #ff4c4c;
      --warning: #ffb020;
      --success: #00d27a;
      --border: #22293a;
      --shadow-soft: 0 18px 40px rgba(0,0,0,0.55);
      --radius-lg: 18px;
      --radius-pill: 999px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: radial-gradient(circle at top, #101630 0, #050810 45%, #020308 100%);
      color: var(--text);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }
    a { color: var(--accent); text-decoration: none; }
    a:hover { text-decoration: underline; }
    .page {
      max-width: 1120px;
      margin: 0 auto;
      padding: 32px 16px 64px;
    }

    /* Hero */
    .hero {
      display: grid;
      grid-template-columns: minmax(0, 3fr) minmax(0, 2fr);
      gap: 32px;
      align-items: center;
      margin-bottom: 40px;
    }
    @media (max-width: 900px) {
      .hero { grid-template-columns: 1fr; }
    }
    .hero-left {
      padding: 20px 22px;
      border-radius: 24px;
      background: radial-gradient(circle at top left, #182445 0, #090d18 50%, #050810 100%);
      border: 1px solid rgba(255,255,255,0.04);
      box-shadow: var(--shadow-soft);
      position: relative;
      overflow: hidden;
    }
    .hero-left::before {
      content: "";
      position: absolute;
      inset: -120px;
      background:
        radial-gradient(circle at 10% 0%, rgba(0,224,255,0.22), transparent 60%),
        radial-gradient(circle at 80% 0%, rgba(157, 0, 255,0.24), transparent 55%);
      opacity: 0.55;
      pointer-events: none;
    }
    .hero-inner { position: relative; z-index: 1; }
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 5px 12px;
      border-radius: 999px;
      background: rgba(0,224,255,0.06);
      border: 1px solid rgba(0,224,255,0.5);
      font-size: 11px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 14px;
    }
    .badge-dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: radial-gradient(circle, var(--accent) 0, #00a1ff 50%, transparent 70%);
      box-shadow: 0 0 12px rgba(0,224,255,0.9);
    }
    h1 {
      font-size: clamp(26px, 3vw, 34px);
      letter-spacing: 0.02em;
      margin-bottom: 10px;
    }
    h1 span {
      background: linear-gradient(120deg, #00e0ff, #5d94ff, #bd63ff);
      -webkit-background-clip: text;
      color: transparent;
    }
    .subtitle {
      font-size: 14px;
      color: var(--muted);
      max-width: 540px;
      margin-bottom: 18px;
    }
    .meta-row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 18px;
      font-size: 12px;
      color: var(--muted);
    }
    .meta-pill {
      padding: 6px 12px;
      border-radius: 999px;
      background: rgba(8,12,24,0.85);
      border: 1px solid rgba(255,255,255,0.05);
    }
    .meta-pill strong { color: #e2e6ff; }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 8px;
    }
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 9px 16px;
      border-radius: var(--radius-pill);
      border: 1px solid transparent;
      font-size: 13px;
      cursor: pointer;
      background: transparent;
      color: var(--text);
    }
    .btn-primary {
      background: linear-gradient(120deg, #00e0ff, #5d94ff);
      color: #02040a;
      border-color: rgba(0,0,0,0.7);
      box-shadow: 0 10px 30px rgba(0,224,255,0.35);
    }
    .btn-primary:hover { filter: brightness(1.05); }
    .btn-outline {
      border-color: rgba(255,255,255,0.16);
      background: rgba(3,6,16,0.85);
    }
    .btn-outline:hover {
      border-color: rgba(0,224,255,0.6);
      box-shadow: 0 0 18px rgba(0,224,255,0.25);
    }
    .hero-note {
      font-size: 11px;
      color: var(--muted);
    }

    /* Hero right metrics */
    .hero-right {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }
    .metric-card {
      background: radial-gradient(circle at top, rgba(0,224,255,0.08), #080c17 55%, #050810 100%);
      border-radius: 22px;
      padding: 18px 18px 14px;
      border: 1px solid rgba(255,255,255,0.06);
      box-shadow: var(--shadow-soft);
    }
    .metric-grid {
      display: grid;
      grid-template-columns: repeat(3,minmax(0,1fr));
      gap: 10px;
    }
    .metric {
      padding: 8px 10px;
      border-radius: 16px;
      background: rgba(3,7,18,0.9);
      border: 1px solid rgba(255,255,255,0.05);
      text-align: left;
    }
    .metric-label {
      font-size: 11px;
      color: var(--muted);
    }
    .metric-value {
      font-size: 15px;
      font-weight: 600;
      margin-top: 2px;
    }
    .metric-tag {
      font-size: 10px;
      color: var(--muted);
    }
    .legend {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
      font-size: 11px;
      color: var(--muted);
    }
    .legend span {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .dot {
      width: 9px;
      height: 9px;
      border-radius: 999px;
    }
    .dot-danger { background: var(--danger); }
    .dot-success { background: var(--success); }
    .dot-warning { background: var(--warning); }

    /* Sections */
    .section {
      margin-top: 28px;
      padding: 18px 18px 16px;
      border-radius: var(--radius-lg);
      background: linear-gradient(145deg, rgba(10,15,30,0.98), rgba(4,8,18,0.98));
      border: 1px solid var(--border);
      box-shadow: 0 16px 38px rgba(0,0,0,0.65);
    }
    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
      gap: 12px;
    }
    .section-title {
      font-size: 15px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--muted);
    }
    .section-accent {
      font-size: 12px;
      color: var(--accent);
    }
    .section-body { font-size: 13px; color: var(--muted); }

    .grid-2 {
      display: grid;
      grid-template-columns: minmax(0, 1.6fr) minmax(0, 1.4fr);
      gap: 16px;
    }
    @media (max-width: 800px) {
      .grid-2 { grid-template-columns: 1fr; }
    }

    ul {
      list-style: none;
      margin-top: 6px;
    }
    li {
      padding-left: 14px;
      position: relative;
      margin-bottom: 5px;
    }
    li::before {
      content: "•";
      position: absolute;
      left: 0;
      top: 0;
      color: var(--accent);
    }

    .pill-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 6px;
    }
    .pill {
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.08);
      font-size: 11px;
      color: var(--muted);
      background: rgba(6,10,22,0.9);
    }

    /* Modules cards */
    .module-grid {
      display: grid;
      grid-template-columns: repeat(3,minmax(0,1fr));
      gap: 12px;
      margin-top: 10px;
    }
    @media (max-width: 900px) {
      .module-grid { grid-template-columns: 1fr; }
    }
    .module {
      border-radius: 16px;
      padding: 12px 12px 10px;
      background: radial-gradient(circle at top left, rgba(0,224,255,0.09), #050711 60%, #03040a 100%);
      border: 1px solid rgba(255,255,255,0.05);
    }
    .module h3 {
      font-size: 13px;
      margin-bottom: 3px;
    }
    .module-tagline {
      font-size: 11px;
      color: var(--muted);
      margin-bottom: 6px;
    }
    .chip-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 4px;
      margin-bottom: 4px;
    }
    .chip {
      font-size: 10px;
      padding: 3px 7px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.08);
      color: var(--muted);
      background: rgba(4,8,16,0.92);
    }

    /* Emergency panel + log */
    .status-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.4fr) minmax(0, 1.6fr);
      gap: 14px;
      margin-top: 8px;
    }
    @media (max-width: 800px) {
      .status-grid { grid-template-columns: 1fr; }
    }
    .status-card {
      border-radius: 16px;
      padding: 10px 12px;
      background: radial-gradient(circle at top, rgba(255,76,76,0.09), #070812 50%, #03040a 100%);
      border: 1px solid rgba(255,76,76,0.5);
      font-size: 12px;
    }
    .assist-card {
      border-radius: 16px;
      padding: 10px 12px;
      background: radial-gradient(circle at top, rgba(0,224,255,0.09), #060916 50%, #02030a 100%);
      border: 1px solid rgba(0,224,255,0.45);
      font-size: 12px;
    }
    .label {
      font-size: 11px;
      color: var(--muted);
      margin-bottom: 3px;
    }
    .value {
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 4px;
    }
    .log {
      margin-top: 6px;
      max-height: 150px;
      overflow-y: auto;
      font-size: 11px;
      padding-right: 4px;
    }
    .log-entry {
      padding: 4px 0;
      border-bottom: 1px solid rgba(255,255,255,0.03);
    }
    .log-entry:last-child { border-bottom: none; }
    .log-tag {
      font-size: 10px;
      padding: 1px 6px;
      border-radius: 999px;
      margin-right: 4px;
      background: rgba(255,255,255,0.05);
    }
    .log-tag.emergency { background: rgba(255,76,76,0.2); color: #ffbfbf; }
    .log-tag.police { background: rgba(0,224,255,0.2); color: #b9f3ff; }
    .log-tag.info { background: rgba(255,176,32,0.2); color: #ffe1ad; }

    /* Roles table */
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 6px;
      font-size: 12px;
    }
    th, td {
      border: 1px solid rgba(255,255,255,0.06);
      padding: 6px 8px;
      text-align: left;
    }
    th {
      background: rgba(6,10,22,0.9);
      font-weight: 500;
      color: #e6ebff;
    }
    tr:nth-child(even) td {
      background: rgba(8,12,24,0.9);
    }
    tr:nth-child(odd) td {
      background: rgba(4,7,16,0.9);
    }

    footer {
      margin-top: 26px;
      font-size: 11px;
      color: var(--muted);
      text-align: center;
    }
  </style>
</head>
<body>
<div class="page">

  <!-- HERO -->
  <section class="hero">
    <div class="hero-left">
      <div class="hero-inner">
        <div class="badge">
          <div class="badge-dot"></div>
          <span>STIMULAI · TEAM ALPHA TECH · RVCE</span>
        </div>
        <h1>
          Smart Traffic &amp; Intensive Management Using <span>AI</span>
        </h1>
        <p class="subtitle">
          A multi-sensory extension to Bengaluru’s BATCS that fuses acoustic AI, RFID and ultrasonic sensing
          to deliver non‑line‑of‑sight emergency preemption, police assistance, and feeder road optimization.
        </p>
        <div class="meta-row">
          <div class="meta-pill"><strong>Domain:</strong> Smart Traffic · Industry 4.0</div>
          <div class="meta-pill"><strong>Location:</strong> Bengaluru BATCS / VAC grid</div>
          <div class="meta-pill"><strong>Digital Twin:</strong> SUMO / CARLA</div>
        </div>
        <div class="hero-actions">
          <button class="btn btn-primary" onclick="scrollToSection('emergency')">
            View Emergency &amp; Police Logic
          </button>
          <button class="btn btn-outline" onclick="scrollToSection('modules')">
            Explore Technical Modules
          </button>
        </div>
        <div class="hero-note">
          Because a green light should be a decision, not a guess.
        </div>
      </div>
    </div>

    <div class="hero-right">
      <div class="metric-card">
        <div class="metric-grid">
          <div class="metric">
            <div class="metric-label">Ambulance response</div>
            <div class="metric-value">15–40% faster</div>
            <div class="metric-tag">Acoustic preemption</div>
          </div>
          <div class="metric">
            <div class="metric-label">BMTC delay</div>
            <div class="metric-value">25–30% lower</div>
            <div class="metric-tag">RFID TSP</div>
          </div>
          <div class="metric">
            <div class="metric-label">Feeder congestion</div>
            <div class="metric-value">20–40% cut</div>
            <div class="metric-tag">Webster + ultrasonic</div>
          </div>
        </div>
        <div class="legend">
          <span><span class="dot dot-danger"></span>Critical emergency latency</span>
          <span><span class="dot dot-success"></span>Transit reliability</span>
          <span><span class="dot dot-warning"></span>Feeder LOS &amp; emissions</span>
        </div>
      </div>
    </div>
  </section>

  <!-- PROBLEM & OBJECTIVES -->
  <section class="section" id="overview">
    <div class="section-header">
      <div>
        <div class="section-title">Problem &amp; objectives</div>
      </div>
      <div class="section-accent">Bengaluru’s gridlock · >5M vehicles</div>
    </div>
    <div class="section-body grid-2">
      <div>
        <p>
          Bengaluru’s BATCS with Vehicle Actuated Control still leaves ambulances, police units and BMTC buses
          trapped in queues, especially at non‑line‑of‑sight approaches and under‑sensed feeder roads.
        </p>
        <ul>
          <li>120 s GPS latency and camera occlusion delay emergency preemption at critical junctions.</li>
          <li>Lack of active BMTC Transit Signal Priority and static feeder timers waste green time.</li>
          <li>Police officers rely on manual overrides without integrated decision support.</li>
        </ul>
      </div>
      <div>
        <p>STIMULAI targets four outcome pillars:</p>
        <ul>
          <li>Cut ambulance intersection delay by ~90 s through acoustic siren detection.</li>
          <li>Provide conditional TSP for BMTC while preserving network stability.</li>
          <li>Optimize feeder green splits with Webster’s formula using ultrasonic queues.</li>
          <li>Expose real‑time status, emergency stoppage and police‑assist events via a unified dashboard.</li>
        </ul>
        <div class="pill-row">
          <span class="pill">Emergency Preemption</span>
          <span class="pill">Police Assistance</span>
          <span class="pill">Transit Priority</span>
          <span class="pill">Feeder Optimization</span>
        </div>
      </div>
    </div>
  </section>

  <!-- MODULES -->
  <section class="section" id="modules">
    <div class="section-header">
      <div>
        <div class="section-title">Core technical modules</div>
      </div>
      <div class="section-accent">ESP32 sensor fusion · SUMO/CARLA validation</div>
    </div>
    <div class="section-body">
      <div class="module-grid">
        <article class="module">
          <h3>Module I · Acoustic AI</h3>
          <div class="module-tagline">
            ESP32 + INMP441 MEMS mic · MFCC + TinyML for siren classification.
          </div>
          <ul>
            <li>Non‑line‑of‑sight ambulance detection using MFCC features and CNN/DNN TinyML.</li>
            <li>Preemption trigger when siren probability &gt;= 0.85 for a sustained window.</li>
            <li>GPIO pulse issues Priority Request Packet (PRP) to the controller backend.</li>
          </ul>
          <div class="chip-row">
            <span class="chip">ESP32</span>
            <span class="chip">INMP441 (I²S)</span>
            <span class="chip">MFCC</span>
            <span class="chip">TinyML</span>
          </div>
        </article>

        <article class="module">
          <h3>Module II · RFID TSP</h3>
          <div class="module-tagline">
            RC522 RFID + schedule adherence based Transit Signal Priority for BMTC.
          </div>
          <ul>
            <li>UID capture at stop‑line; cross‑checked with AVL/schedule to flag “late” buses.</li>
            <li>Applies green extension or red truncation without breaking background cycle.</li>
            <li>Resolves conflicts with concurrent ambulance requests by strict hierarchy.</li>
          </ul>
          <div class="chip-row">
            <span class="chip">RC522 RFID</span>
            <span class="chip">SPI</span>
            <span class="chip">AVL / schedule API</span>
          </div>
        </article>

        <article class="module">
          <h3>Module III · Feeder Load</h3>
          <div class="module-tagline">
            HC‑SR04 ultrasonic queue sensing + Webster’s formula for dynamic splits.
          </div>
          <ul>
            <li>Queue presence and length derived from time‑of‑flight distance readings.</li>
            <li>Green split recalculated when feeder demand crosses critical threshold.</li>
            <li>Prevents green starvation and idle green on empty approaches.</li>
          </ul>
          <div class="chip-row">
            <span class="chip">HC‑SR04</span>
            <span class="chip">Webster’s C<sub>opt</sub></span>
            <span class="chip">ESP32 GPIO/Timer</span>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- EMERGENCY STOPPAGE & POLICE ASSISTANCE -->
  <section class="section" id="emergency">
    <div class="section-header">
      <div>
        <div class="section-title">Emergency stoppage &amp; police assistance</div>
      </div>
      <div class="section-accent">Preemption hierarchy · Incident‑aware control</div>
    </div>
    <div class="section-body">
      <p>
        This portfolio view exposes the full emergency pipeline—from acoustic siren detection
        to forced emergency stoppage for cross‑traffic and coordinated police intervention.
        The same interface can back a real RVCE prototype or a SUMO/CARLA digital twin.
      </p>

      <div class="status-grid">
        <!-- Live state panel (front-end only, demo) -->
        <div class="status-card">
          <div class="label">Emergency preemption state</div>
          <div class="value" id="preemptionState">IDLE</div>
          <div class="label">Detected siren probability</div>
          <div class="value" id="sirenProb">0.00</div>
          <div class="label">Active emergency stoppage</div>
          <div class="value" id="stoppageState">No forced halt</div>

          <div class="pill-row">
            <span class="pill">Phase: <span id="phaseLabel">NS–Green / EW–Red</span></span>
            <span class="pill">Mode: <span id="modeLabel">Normal BATCS / VAC</span></span>
          </div>

          <div style="margin-top:8px; display:flex; gap:8px; flex-wrap:wrap;">
            <button class="btn btn-primary" style="padding:6px 12px; font-size:11px;"
                    onclick="simulateSiren()">
              Simulate Siren Detection
            </button>
            <button class="btn btn-outline" style="padding:6px 12px; font-size:11px;"
                    onclick="simulatePoliceAssist()">
              Log Police Assistance
            </button>
          </div>
        </div>

        <!-- Event log / police assistance flow -->
        <div class="assist-card">
          <div class="label">Event timeline · one junction</div>
          <div class="log" id="eventLog">
            <!-- Log entries injected by JS -->
          </div>
          <p style="margin-top:6px;">
            Logic hierarchy:
          </p>
          <ul>
            <li>Ambulance preemption &gt; police incident clearance &gt; BMTC TSP &gt; feeder optimization.</li>
            <li>Every emergency stoppage enforces Yellow then All‑Red before ambulance phase Green.</li>
            <li>Police console receives live alerts with junction ID, lane, ETA and clearance countdown.</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- ROLES / CONTRIBUTIONS -->
  <section class="section" id="team">
    <div class="section-header">
      <div>
        <div class="section-title">Team alpha tech · roles</div>
      </div>
      <div class="section-accent">EC · CS · CV · Civil collaboration</div>
    </div>
    <div class="section-body">
      <table>
        <thead>
          <tr>
            <th>Role</th>
            <th>Focus</th>
            <th>Key responsibilities</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>EC student</td>
            <td>Hardware sensing layer</td>
            <td>ESP32 firmware, INMP441, RC522, HC‑SR04 interfacing; noise filtering and GPIO preemption signals.</td>
          </tr>
          <tr>
            <td>CS – Audio AI</td>
            <td>Siren TinyML</td>
            <td>Data collection, MFCC pipeline, model training &amp; deployment on ESP32 / Edge‑Impulse workflow.</td>
          </tr>
          <tr>
            <td>CS – Logic</td>
            <td>Priority &amp; protocols</td>
            <td>PRP packet spec, ambulance–bus conflict resolution, emergency stoppage and recovery logic.</td>
          </tr>
          <tr>
            <td>CS – Simulation</td>
            <td>Digital twin</td>
            <td>SUMO / CARLA scripting, sensor emulation, traffic‑light actor control, Yellow‑trap safety checks.</td>
          </tr>
          <tr>
            <td>Civil student</td>
            <td>Traffic engineering</td>
            <td>Feeder analysis, Webster‑based split design, junction selection (e.g., Silk Board), safety validation.</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- IMPLEMENTATION NOTES -->
  <section class="section" id="implementation">
    <div class="section-header">
      <div>
        <div class="section-title">Implementation notes</div>
      </div>
      <div class="section-accent">From prototype to deployment</div>
    </div>
    <div class="section-body">
      <ul>
        <li>Front‑end page doubles as your public portfolio and a debug dashboard for the junction.</li>
        <li>Real sensor values can be streamed via WebSocket/REST (ESP32 → Python backend → this UI).</li>
        <li>“Simulate Siren” and “Police Assistance” buttons are placeholders for actual API calls.</li>
      </ul>
    </div>
  </section>

  <footer>
    STIMULAI · Smart Traffic &amp; Intensive Management Using Latest AI · Team Alpha Tech, RV College of Engineering
  </footer>
</div>

<script>
  // Smooth scroll helper
  function scrollToSection(id) {
    const el = document.getElementById(id);
    if (el) el.scrollIntoView({ behavior: "smooth", block: "start" });
  }

  const logEl = document.getElementById("eventLog");
  const preemptionStateEl = document.getElementById("preemptionState");
  const sirenProbEl = document.getElementById("sirenProb");
  const stoppageStateEl = document.getElementById("stoppageState");
  const phaseLabelEl = document.getElementById("phaseLabel");
  const modeLabelEl = document.getElementById("modeLabel");

  function addLog(tag, type, message) {
    const entry = document.createElement("div");
    entry.className = "log-entry";
    entry.innerHTML = `
      <span class="log-tag ${type}">${tag}</span>
      <span>${message}</span>
    `;
    logEl.appendChild(entry);
    logEl.scrollTop = logEl.scrollHeight;
  }

  // Demo: simulate siren detection → emergency stoppage → recovery
  function simulateSiren() {
    preemptionStateEl.textContent = "SIREN DETECTED";
    sirenProbEl.textContent = "0.93";
    stoppageStateEl.textContent = "Cross‑traffic forced to stop (All‑Red)";
    phaseLabelEl.textContent = "AMBULANCE PHASE · GREEN";
    modeLabelEl.textContent = "Emergency Preemption Mode";

    addLog("AMB", "emergency",
      "Acoustic AI detected siren ≥0.85. Initiating Yellow → All‑Red → ambulance green sequence.");

    setTimeout(() => {
      addLog("AMB", "emergency",
        "Ambulance cleared junction. Starting recovery to coordinated BATCS pattern.");
      preemptionStateEl.textContent = "RECOVERY";
      stoppageStateEl.textContent = "Phased return to normal cycle";
      phaseLabelEl.textContent = "NS / EW re‑synchronizing";
    }, 2500);

    setTimeout(() => {
      preemptionStateEl.textContent = "IDLE";
      sirenProbEl.textContent = "0.00";
      stoppageStateEl.textContent = "No forced halt";
      phaseLabelEl.textContent = "NS–Green / EW–Red";
      modeLabelEl.textContent = "Normal BATCS / VAC";
      addLog("SYS", "info", "Intersection returned to background coordination plan.");
    }, 5000);
  }

  // Demo: simulate police assistance request
  function simulatePoliceAssist() {
    addLog("POL", "police",
      "Police assistance request logged: stalled vehicle on feeder lane, manual override suggested.");
  }

  // Initial log lines
  addLog("SYS", "info",
    "Dashboard initialized for a single BATCS/VAC junction with STIMULAI extensions.");
  addLog("SYS", "info",
    "Use the buttons to simulate siren‑based emergency stoppage and police assistance events.");
</script>
</body>
</html>

