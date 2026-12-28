<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0f172a" />
  <title>JEE Main & Advanced Planner</title>
  <!-- Embedded Icon-Only SVG Favicon (Works Offline & on Android Home Screen) -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='16' fill='%230f172a'/%3E%3Cpath d='M18 44V20h6v18h10v6H18zm20 0V20h10c5.5 0 9 3.2 9 8.2 0 3.4-1.8 6-4.7 7.1L58 44h-6.8l-5-7.8h-2.2V44h-6zm6-12.5h3.5c2.2 0 3.5-1.2 3.5-3.2s-1.3-3.1-3.5-3.1H44v6.3z' fill='%2338bdf8'/%3E%3C/svg%3E" />
  <style>
    :root {
      --bg: #0b1120;
      --surface: #111827;
      --card: #1e293b;
      --border: #334155;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-dark: #0284c7;
      --high: #f43f5e;
      --med: #f59e0b;
      --low: #10b981;
      --adv: #a855f7;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); line-height: 1.5; padding-bottom: 48px; }

    header {
      position: sticky; top: 0; z-index: 20;
      background: rgba(11, 17, 32, 0.92); backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border); padding: 14px 16px;
    }
    .header-inner { max-width: 1100px; margin: 0 auto; display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px; }
    .brand { display: flex; align-items: center; gap: 10px; }
    .brand h1 { font-size: 1.15rem; font-weight: 700; letter-spacing: -0.02em; }
    .badge-offline { font-size: 0.7rem; background: #064e3b; color: #6ee7b7; padding: 2px 8px; border-radius: 999px; font-weight: 600; }

    .container { max-width: 1100px; margin: 16px auto; padding: 0 14px; }

    /* Stats Grid */
    .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 10px; margin-bottom: 16px; }
    .stat-card { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 12px; }
    .stat-label { font-size: 0.75rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.04em; }
    .stat-value { font-size: 1.4rem; font-weight: 700; margin-top: 2px; color: var(--accent); }
    .progress-bar { height: 6px; background: var(--card); border-radius: 999px; overflow: hidden; margin-top: 8px; }
    .progress-fill { height: 100%; background: linear-gradient(90deg, var(--accent-dark), var(--accent)); transition: width 0.3s ease; }

    /* Controls Panel */
    .panel { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 14px; margin-bottom: 16px; }
    .controls-row { display: flex; flex-wrap: wrap; gap: 10px; align-items: flex-end; }
    .field { display: flex; flex-direction: column; gap: 4px; flex: 1; min-width: 130px; }
    .field label { font-size: 0.75rem; color: var(--muted); font-weight: 600; }
    input, select, button {
      background: var(--card); color: var(--text); border: 1px solid var(--border);
      border-radius: 8px; padding: 8px 10px; font-size: 0.88rem; outline: none;
    }
    input:focus, select:focus { border-color: var(--accent); }
    button { cursor: pointer; font-weight: 600; transition: 0.15s; }
    button.primary { background: var(--accent-dark); border-color: var(--accent); color: #fff; }
    button.primary:hover { background: var(--accent); color: #0f172a; }
    button.ghost:hover { border-color: var(--accent); color: var(--accent); }

    /* Tabs */
    .tabs { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 6px; margin-bottom: 12px; }
    .tab { white-space: nowrap; padding: 7px 14px; border-radius: 999px; background: var(--surface); border: 1px solid var(--border); font-size: 0.85rem; }
    .tab.active { background: var(--accent); color: #0f172a; border-color: var(--accent); font-weight: 700; }

    /* Chapter Cards (Mobile-first, clean on Desktop too) */
    .chapter-list { display: flex; flex-direction: column; gap: 10px; }
    .chapter-card {
      background: var(--surface); border: 1px solid var(--border); border-radius: 12px;
      padding: 12px 14px; display: grid; grid-template-columns: auto 1fr auto; gap: 12px; align-items: start;
      transition: border-color 0.2s;
    }
    .chapter-card.done { opacity: 0.65; border-color: #14532d; }
    .chapter-card.locked { border-left: 3px solid var(--med); }
    .check-wrap input[type="checkbox"] { width: 20px; height: 20px; accent-color: var(--low); cursor: pointer; margin-top: 2px; }

    .chap-title { font-weight: 700; font-size: 0.98rem; display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }
    .pill { font-size: 0.68rem; padding: 2px 7px; border-radius: 999px; font-weight: 700; text-transform: uppercase; }
    .pill.Physics { background: #1e3a8a; color: #93c5fd; }
    .pill.Chemistry { background: #064e3b; color: #6ee7b7; }
    .pill.Maths { background: #4c1d95; color: #ddd6fe; }
    .pill.High { background: rgba(244, 63, 94, 0.18); color: #fda4af; border: 1px solid rgba(244, 63, 94, 0.4); }
    .pill.Medium { background: rgba(245, 158, 11, 0.18); color: #fcd34d; border: 1px solid rgba(245, 158, 11, 0.4); }
    .pill.Low { background: rgba(16, 185, 129, 0.18); color: #6ee7b7; border: 1px solid rgba(16, 185, 129, 0.4); }
    .pill.Adv { background: rgba(168, 85, 247, 0.2); color: #e9d5ff; }

    .meta { font-size: 0.78rem; color: var(--muted); margin-top: 4px; display: flex; flex-wrap: wrap; gap: 10px; }
    .prereq-warn { color: #fbbf24; font-weight: 600; }

    /* Editable Time Fields */
    .time-inputs { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 8px; align-items: center; }
    .time-box { display: flex; align-items: center; gap: 5px; background: var(--card); padding: 4px 8px; border-radius: 8px; border: 1px solid var(--border); font-size: 0.78rem; }
    .time-box input { width: 54px; padding: 2px 4px; text-align: center; background: var(--bg); font-size: 0.82rem; }
    .sched-badge { font-size: 0.75rem; color: var(--accent); font-weight: 600; text-align: right; white-space: nowrap; }

    .actions-bar { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
    .hidden { display: none; }

    @media (max-width: 640px) {
      .chapter-card { grid-template-columns: auto 1fr; }
      .sched-badge { grid-column: 1 / -1; text-align: left; border-top: 1px dashed var(--border); padding-top: 6px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="header-inner">
      <div class="brand">
        <h1>JEE Main & Advanced Planner</h1>
        <span class="badge-offline">Offline Ready</span>
      </div>
      <div style="display:flex; gap:8px;">
        <button class="ghost" onclick="exportData()">Export JSON</button>
        <button class="ghost" onclick="document.getElementById('importFile').click()">Import</button>
        <input id="importFile" type="file" accept=".json" class="hidden" onchange="importData(event)" />
      </div>
    </div>
  </header>

  <main class="container">
    <!-- Live Coverage Dashboard -->
    <section class="stats-grid">
      <div class="stat-card">
        <div class="stat-label">Syllabus Covered</div>
        <div class="stat-value" id="statOverall">0%</div>
        <div class="progress-bar"><div class="progress-fill" id="barOverall" style="width:0%"></div></div>
      </div>
      <div class="stat-card">
        <div class="stat-label">High-Weightage Done</div>
        <div class="stat-value" id="statHigh">0%</div>
        <div class="progress-bar"><div class="progress-fill" id="barHigh" style="width:0%"></div></div>
      </div>
      <div class="stat-card">
        <div class="stat-label">Hours Remaining</div>
        <div class="stat-value" id="statHours">0h</div>
        <div class="stat-label" id="statFinishDate" style="margin-top:4px;">Est. Finish: --</div>
      </div>
      <div class="stat-card">
        <div class="stat-label">Subject Split (P/C/M)</div>
        <div class="stat-value" id="statSubjects" style="font-size:1.05rem; margin-top:6px;">0% / 0% / 0%</div>
      </div>
    </section>

    <!-- Schedule & Filter Controls -->
    <section class="panel">
      <div class="controls-row">
        <div class="field">
          <label>Start Date</label>
          <input type="date" id="startDate" onchange="saveSettings()" />
        </div>
        <div class="field">
          <label>Daily Study Hours</label>
          <input type="number" id="dailyHours" min="1" max="16" step="0.5" value="6" onchange="saveSettings()" />
        </div>
        <div class="field">
          <label>Exam Mode</label>
          <select id="examMode" onchange="saveSettings()">
            <option value="Both">JEE Main + Advanced</option>
            <option value="Main">JEE Main Focus</option>
            <option value="Advanced">JEE Advanced Focus</option>
          </select>
        </div>
        <div class="field">
          <label>Sort Order</label>
          <select id="sortOrder" onchange="render()">
            <option value="smart">Prerequisite + Weightage (Recommended)</option>
            <option value="weightage">Highest Weightage First</option>
            <option value="shortest">Shortest Duration First</option>
          </select>
        </div>
      </div>

      <div class="actions-bar">
        <button class="primary" onclick="toggleAddForm()">+ Add Custom Chapter</button>
        <button class="ghost" onclick="resetAll()">Reset to Defaults</button>
      </div>

      <!-- Add Chapter Form -->
      <div id="addForm" class="hidden" style="margin-top:14px; padding-top:12px; border-top:1px solid var(--border);">
        <div class="controls-row">
          <div class="field"><label>Chapter Name</label><input id="newName" placeholder="e.g., Rotational Motion" /></div>
          <div class="field"><label>Subject</label><select id="newSub"><option>Physics</option><option>Chemistry</option><option>Maths</option></select></div>
          <div class="field"><label>Weightage</label><select id="newWeight"><option>High</option><option>Medium</option><option>Low</option></select></div>
          <div class="field"><label>One-Shot (hrs)</label><input id="newOneShot" type="number" step="0.5" value="4" /></div>
          <div class="field"><label>Practice/PYQ (hrs)</label><input id="newPractice" type="number" step="0.5" value="3" /></div>
          <button class="primary" onclick="addChapter()">Save</button>
        </div>
      </div>
    </section>

    <!-- Subject Tabs -->
    <div class="tabs">
      <button class="tab active" onclick="setFilter('All', this)">All Chapters</button>
      <button class="tab" onclick="setFilter('Physics', this)">Physics</button>
      <button class="tab" onclick="setFilter('Chemistry', this)">Chemistry</button>
      <button class="tab" onclick="setFilter('Maths', this)">Maths</button>
      <button class="tab" onclick="setFilter('Pending', this)">Pending Only</button>
    </div>

    <!-- Chapter List -->
    <section id="chapterList" class="chapter-list"></section>
  </main>

  <script>
    const STORAGE_KEY = "jee_planner_v1_data";
    const SETTINGS_KEY = "jee_planner_v1_settings";

    // Default JEE Main & Advanced Chapters with Prerequisite Order & Editable Durations
    const DEFAULT_CHAPTERS = [
      // PHYSICS
      { id: "p1", subject: "Physics", name: "Kinematics & Laws of Motion", weight: "High", level: "Both", order: 1, prereqs: [], oneShot: 5, practice: 4, done: false },
      { id: "p2", subject: "Physics", name: "Work, Power & Energy", weight: "Medium", level: "Both", order: 2, prereqs: ["p1"], oneShot: 3.5, practice: 3, done: false },
      { id: "p3", subject: "Physics", name: "Electrostatics & Capacitance", weight: "High", level: "Both", order: 3, prereqs: ["p2"], oneShot: 7, practice: 5, done: false },
      { id: "p4", subject: "Physics", name: "Current Electricity", weight: "High", level: "Both", order: 4, prereqs: ["p3"], oneShot: 5.5, practice: 4.5, done: false },
      { id: "p5", subject: "Physics", name: "Magnetic Effects & EMI", weight: "High", level: "Both", order: 5, prereqs: ["p4"], oneShot: 6.5, practice: 5, done: false },
      { id: "p6", subject: "Physics", name: "Modern Physics & Semiconductors", weight: "High", level: "Both", order: 6, prereqs: [], oneShot: 6, practice: 4, done: false },
      { id: "p7", subject: "Physics", name: "Ray & Wave Optics", weight: "High", level: "Both", order: 7, prereqs: [], oneShot: 7, practice: 5, done: false },
      { id: "p8", subject: "Physics", name: "Rotational Motion", weight: "Medium", level: "Advanced", order: 8, prereqs: ["p1", "p2"], oneShot: 6.5, practice: 6, done: false },

      // CHEMISTRY
      { id: "c1", subject: "Chemistry", name: "Mole Concept & Atomic Structure", weight: "Medium", level: "Both", order: 1, prereqs: [], oneShot: 5, practice: 3.5, done: false },
      { id: "c2", subject: "Chemistry", name: "Chemical Bonding", weight: "High", level: "Both", order: 2, prereqs: ["c1"], oneShot: 6, practice: 4, done: false },
      { id: "c3", subject: "Chemistry", name: "General Organic Chemistry (GOC)", weight: "High", level: "Both", order: 3, prereqs: ["c2"], oneShot: 6.5, practice: 5, done: false },
      { id: "c4", subject: "Chemistry", name: "Hydrocarbons & Haloalkanes", weight: "High", level: "Both", order: 4, prereqs: ["c3"], oneShot: 5.5, practice: 4, done: false },
      { id: "c5", subject: "Chemistry", name: "Coordination Compounds", weight: "High", level: "Both", order: 5, prereqs: ["c2"], oneShot: 5, practice: 4, done: false },
      { id: "c6", subject: "Chemistry", name: "d- and f-Block Elements", weight: "High", level: "Main", order: 6, prereqs: ["c2"], oneShot: 3.5, practice: 2.5, done: false },
      { id: "c7", subject: "Chemistry", name: "Thermodynamics & Electrochemistry", weight: "High", level: "Both", order: 7, prereqs: ["c1"], oneShot: 6.5, practice: 5, done: false },

      // MATHS
      { id: "m1", subject: "Maths", name: "Quadratic Equations & Sequences", weight: "High", level: "Both", order: 1, prereqs: [], oneShot: 5, practice: 4, done: false },
      { id: "m2", subject: "Maths", name: "Matrices & Determinants", weight: "High", level: "Both", order: 2, prereqs: [], oneShot: 5.5, practice: 4.5, done: false },
      { id: "m3", subject: "Maths", name: "Vectors & 3D Geometry", weight: "High", level: "Both", order: 3, prereqs: [], oneShot: 6.5, practice: 5, done: false },
      { id: "m4", subject: "Maths", name: "Functions, Limits & Continuity", weight: "High", level: "Both", order: 4, prereqs: ["m1"], oneShot: 6, practice: 5, done: false },
      { id: "m5", subject: "Maths", name: "Definite Integration & Area", weight: "High", level: "Both", order: 5, prereqs: ["m4"], oneShot: 7, practice: 6, done: false },
      { id: "m6", subject: "Maths", name: "Differential Equations", weight: "High", level: "Both", order: 6, prereqs: ["m5"], oneShot: 4, practice: 3.5, done: false },
      { id: "m7", subject: "Maths", name: "Coordinate Geometry (Lines & Conics)", weight: "High", level: "Advanced", order: 7, prereqs: ["m1"], oneShot: 8, practice: 6.5, done: false }
    ];

    let chapters = JSON.parse(localStorage.getItem(STORAGE_KEY)) || structuredClone(DEFAULT_CHAPTERS);
    let settings = JSON.parse(localStorage.getItem(SETTINGS_KEY)) || {
      startDate: new Date().toISOString().split("T")[0],
      dailyHours: 6,
      examMode: "Both"
    };
    let activeFilter = "All";

    // Init UI
    document.getElementById("startDate").value = settings.startDate;
    document.getElementById("dailyHours").value = settings.dailyHours;
    document.getElementById("examMode").value = settings.examMode;

    function saveData() { localStorage.setItem(STORAGE_KEY, JSON.stringify(chapters)); }
    function saveSettings() {
      settings.startDate = document.getElementById("startDate").value || new Date().toISOString().split("T")[0];
      settings.dailyHours = Math.max(1, parseFloat(document.getElementById("dailyHours").value) || 6);
      settings.examMode = document.getElementById("examMode").value;
      localStorage.setItem(SETTINGS_KEY, JSON.stringify(settings));
      render();
    }

    function setFilter(f, btn) {
      activeFilter = f;
      document.querySelectorAll(".tab").forEach(t => t.classList.remove("active"));
      btn.classList.add("active");
      render();
    }

    function toggleDone(id) {
      const ch = chapters.find(c => c.id === id);
      if (ch) { ch.done = !ch.done; saveData(); render(); }
    }

    function updateTime(id, field, val) {
      const ch = chapters.find(c => c.id === id);
      if (ch) {
        ch[field] = Math.max(0, parseFloat(val) || 0);
        saveData();
        renderStatsOnly();
        render();
      }
    }

    function toggleAddForm() { document.getElementById("addForm").classList.toggle("hidden"); }

    function addChapter() {
      const name = document.getElementById("newName").value.trim();
      if (!name) return alert("Enter a chapter name.");
      chapters.push({
        id: "custom_" + Date.now(),
        subject: document.getElementById("newSub").value,
        name,
        weight: document.getElementById("newWeight").value,
        level: "Both",
        order: 99,
        prereqs: [],
        oneShot: parseFloat(document.getElementById("newOneShot").value) || 3,
        practice: parseFloat(document.getElementById("newPractice").value) || 2,
        done: false
      });
      document.getElementById("newName").value = "";
      toggleAddForm();
      saveData();
      render();
    }

    function resetAll() {
      if (!confirm("Reset all chapters and progress to defaults?")) return;
      chapters = structuredClone(DEFAULT_CHAPTERS);
      saveData();
      render();
    }

    function exportData() {
      const blob = new Blob([JSON.stringify({ chapters, settings }, null, 2)], { type: "application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "jee-planner-backup.json";
      a.click();
    }

    function importData(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          if (parsed.chapters) chapters = parsed.chapters;
          if (parsed.settings) settings = parsed.settings;
          saveData();
          localStorage.setItem(SETTINGS_KEY, JSON.stringify(settings));
          render();
        } catch { alert("Invalid JSON backup file."); }
      };
      reader.readAsText(file);
    }

    function weightRank(w) { return w === "High" ? 1 : w === "Medium" ? 2 : 3; }

    function renderStatsOnly() {
      const total = chapters.length;
      const doneCount = chapters.filter(c => c.done).length;
      const pct = total ? Math.round((doneCount / total) * 100) : 0;

      const highChapters = chapters.filter(c => c.weight === "High");
      const highDone = highChapters.filter(c => c.done).length;
      const highPct = highChapters.length ? Math.round((highDone / highChapters.length) * 100) : 0;

      const remHours = chapters.filter(c => !c.done).reduce((sum, c) => sum + c.oneShot + c.practice, 0);
      const daysNeeded = Math.ceil(remHours / settings.dailyHours);
      const finish = new Date(settings.startDate);
      finish.setDate(finish.getDate() + daysNeeded);

      const subPct = sub => {
        const list = chapters.filter(c => c.subject === sub);
        return list.length ? Math.round((list.filter(c => c.done).length / list.length) * 100) : 0;
      };

      document.getElementById("statOverall").textContent = pct + "%";
      document.getElementById("barOverall").style.width = pct + "%";
      document.getElementById("statHigh").textContent = highPct + "%";
      document.getElementById("barHigh").style.width = highPct + "%";
      document.getElementById("statHours").textContent = remHours.toFixed(1) + "h";
      document.getElementById("statFinishDate").textContent = remHours > 0 ? "Est. Finish: " + finish.toLocaleDateString("en-IN", { day: "numeric", month: "short" }) : "All Done!";
      document.getElementById("statSubjects").textContent = `${subPct("Physics")}% / ${subPct("Chemistry")}\% / ${subPct("Maths")}%`;
    }

    function render() {
      renderStatsOnly();
      const sortMode = document.getElementById("sortOrder").value;
      const doneSet = new Set(chapters.filter(c => c.done).map(c => c.id));
      const mapById = Object.fromEntries(chapters.map(c => [c.id, c]));

      let list = chapters.filter(c => {
        if (settings.examMode === "Main" && c.level === "Advanced") return false;
        if (activeFilter === "Pending") return !c.done;
        if (["Physics", "Chemistry", "Maths"].includes(activeFilter)) return c.subject === activeFilter;
        return true;
      });

      list.sort((a, b) => {
        if (a.done !== b.done) return a.done ? 1 : -1;
        if (sortMode === "weightage") return weightRank(a.weight) - weightRank(b.weight) || a.order - b.order;
        if (sortMode === "shortest") return (a.oneShot + a.practice) - (b.oneShot + b.practice);
        // Smart: Prerequisites ready first -> Weightage -> Order
        const aMissing = a.prereqs.some(p => !doneSet.has(p)) ? 1 : 0;
        const bMissing = b.prereqs.some(p => !doneSet.has(p)) ? 1 : 0;
        return aMissing - bMissing || weightRank(a.weight) - weightRank(b.weight) || a.order - b.order;
      });

      // Compute rolling schedule dates for pending chapters
      let cumulativeHours = 0;
      const container = document.getElementById("chapterList");
      container.innerHTML = "";

      list.forEach(c => {
        const missingPrereqs = c.prereqs.filter(p => !doneSet.has(p)).map(p => mapById[p]?.name).filter(Boolean);
        const totalHrs = (c.oneShot + c.practice).toFixed(1);

        let dateLabel = "Completed";
        if (!c.done) {
          const dayOffset = Math.floor(cumulativeHours / settings.dailyHours);
          cumulativeHours += (c.oneShot + c.practice);
          const d = new Date(settings.startDate);
          d.setDate(d.getDate() + dayOffset);
          dateLabel = "Target: " + d.toLocaleDateString("en-IN", { day: "numeric", month: "short" });
        }

        const card = document.createElement("div");
        card.className = `chapter-card ${c.done ? "done" : ""} ${missingPrereqs.length && !c.done ? "locked" : ""}`;
        card.innerHTML = `
          <div class="check-wrap">
            <input type="checkbox" ${c.done ? "checked" : ""} onchange="toggleDone('${c.id}')" />
          </div>
          <div>
            <div class="chap-title">
              <span>${c.name}</span>
              <span class="pill ${c.subject}">${c.subject}</span>
              <span class="pill ${c.weight}">${c.weight}</span>${c.level === "Advanced" ? '<span class="pill Adv">Adv</span>' : ""}
            </div>
            <div class="meta">
              <span>Total: <strong>${totalHrs} hrs</strong></span>${missingPrereqs.length && !c.done ? `<span class="prereq-warn">Prereq: ${missingPrereqs.join(", ")}</span>` : ""}
            </div>
            <div class="time-inputs">
              <div class="time-box">
                <span>One-Shot (h):</span>
                <input type="number" step="0.5" min="0" value="${c.oneShot}" onchange="updateTime('${c.id}', 'oneShot', this.value)" />
              </div>
              <div class="time-box">
                <span>Practice (h):</span>
                <input type="number" step="0.5" min="0" value="${c.practice}" onchange="updateTime('${c.id}', 'practice', this.value)" />
              </div>
            </div>
          </div>
          <div class="sched-badge">${date
