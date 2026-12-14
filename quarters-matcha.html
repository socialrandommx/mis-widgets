<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Quarters Progress Matcha Widget</title>
  <link href="https://fonts.googleapis.com/css2?family=Newsreader:ital,wght@0,500;1,400;1,500;1,600&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-gradient: linear-gradient(135deg, #f5f8f2 0%, #e7efe0 100%);
      --border-color: #c5d6b8;
      --matcha-deep: #466638;
      --matcha-medium: #628750;
      --matcha-soft: #86a873;
      --card-inactive: rgba(255, 255, 255, 0.45);
      --card-active: rgba(70, 102, 56, 0.11);
      --track-bg: rgba(70, 102, 56, 0.14);
      --text-body: #2c3527;
      --text-muted: #697562;
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --bg-gradient: linear-gradient(135deg, #1d241a 0%, #242e20 100%);
        --border-color: #3a4a33;
        --matcha-deep: #9ec48b;
        --matcha-medium: #86b072;
        --matcha-soft: #688f56;
        --card-inactive: rgba(255, 255, 255, 0.03);
        --card-active: rgba(158, 196, 139, 0.14);
        --track-bg: rgba(158, 196, 139, 0.18);
        --text-body: #e3eadf;
        --text-muted: #9aa893;
      }
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%; height: 100%; background: transparent;
      display: flex; align-items: center; justify-content: center;
      padding: 6px; overflow: hidden; -webkit-font-smoothing: antialiased;
    }
    .widget-box {
      width: 100%; max-width: 1120px;
      background: var(--bg-gradient); border: 1px solid var(--border-color);
      border-radius: 16px; padding: 20px 26px;
      display: flex; flex-direction: column; gap: 16px;
    }
    .top-bar {
      display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 8px;
    }
    .title-group { display: flex; align-items: baseline; gap: 10px; }
    .widget-title {
      font-family: 'Newsreader', Georgia, serif; font-style: italic; font-weight: 500;
      font-size: 1.45rem; color: var(--matcha-deep);
    }
    .year-label {
      font-family: 'Inter', sans-serif; font-size: 0.68rem; font-weight: 600;
      letter-spacing: 0.15em; text-transform: uppercase; color: var(--text-muted);
    }
    .year-summary {
      font-family: 'Inter', sans-serif; font-size: 0.75rem; font-weight: 500;
      color: var(--matcha-deep); font-variant-numeric: tabular-nums;
    }
    .quarters-grid {
      display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px;
    }
    .q-card {
      background: var(--card-inactive); border: 1px solid var(--border-color);
      border-radius: 12px; padding: 13px 15px;
      display: flex; flex-direction: column; gap: 8px;
      opacity: 0.72; transition: all 0.3s ease;
    }
    .q-card.active {
      background: var(--card-active); border: 1.5px solid var(--matcha-medium);
      opacity: 1; box-shadow: 0 4px 14px rgba(70, 102, 56, 0.08);
    }
    .q-card.done { opacity: 0.88; }
    .q-header { display: flex; justify-content: space-between; align-items: center; }
    .q-name {
      font-family: 'Newsreader', Georgia, serif; font-style: italic; font-weight: 600;
      font-size: 1.15rem; color: var(--text-body);
    }
    .q-card.active .q-name { color: var(--matcha-deep); }
    .q-badge {
      font-family: 'Inter', sans-serif; font-size: 0.58rem; font-weight: 600;
      letter-spacing: 0.12em; text-transform: uppercase;
      padding: 2px 7px; border-radius: 999px;
      background: var(--matcha-deep); color: #f5f8f2; display: none;
    }
    @media (prefers-color-scheme: dark) {
      .q-badge { color: #1d241a; }
    }
    .q-card.active .q-badge { display: inline-block; }
    .q-months {
      font-family: 'Inter', sans-serif; font-size: 0.65rem; font-weight: 500;
      letter-spacing: 0.08em; text-transform: uppercase; color: var(--text-muted);
    }
    .q-progress-row {
      display: flex; align-items: center; gap: 8px; margin-top: 2px;
    }
    .q-track {
      flex: 1; height: 6px; background: var(--track-bg); border-radius: 999px; overflow: hidden;
    }
    .q-fill {
      height: 100%; width: 0%; background: var(--matcha-soft); border-radius: 999px;
      transition: width 0.6s ease-out;
    }
    .q-card.active .q-fill { background: var(--matcha-deep); }
    .q-pct {
      font-family: 'Inter', sans-serif; font-size: 0.72rem; font-weight: 600;
      color: var(--text-muted); font-variant-numeric: tabular-nums; min-width: 32px; text-align: right;
    }
    .q-card.active .q-pct { color: var(--matcha-deep); }
    @media (max-width: 720px) {
      .quarters-grid { grid-template-columns: repeat(2, 1fr); }
    }
  </style>
</head>
<body>
  <div class="widget-box">
    <div class="top-bar">
      <div class="title-group">
        <span class="widget-title">Quarterly Focus</span>
        <span class="year-label" id="current-year">2026</span>
      </div>
      <div class="year-summary" id="year-summary">Year progress: 0%</div>
    </div>

    <div class="quarters-grid">
      <div class="q-card" id="q1">
        <div class="q-header"><span class="q-name">Q1</span><span class="q-badge">Now</span></div>
        <div class="q-months">Jan – Mar</div>
        <div class="q-progress-row"><div class="q-track"><div class="q-fill" id="fill-1"></div></div><span class="q-pct" id="pct-1">0%</span></div>
      </div>
      <div class="q-card" id="q2">
        <div class="q-header"><span class="q-name">Q2</span><span class="q-badge">Now</span></div>
        <div class="q-months">Apr – Jun</div>
        <div class="q-progress-row"><div class="q-track"><div class="q-fill" id="fill-2"></div></div><span class="q-pct" id="pct-2">0%</span></div>
      </div>
      <div class="q-card" id="q3">
        <div class="q-header"><span class="q-name">Q3</span><span class="q-badge">Now</span></div>
        <div class="q-months">Jul – Sep</div>
        <div class="q-progress-row"><div class="q-track"><div class="q-fill" id="fill-3"></div></div><span class="q-pct" id="pct-3">0%</span></div>
      </div>
      <div class="q-card" id="q4">
        <div class="q-header"><span class="q-name">Q4</span><span class="q-badge">Now</span></div>
        <div class="q-months">Oct – Dec</div>
        <div class="q-progress-row"><div class="q-track"><div class="q-fill" id="fill-4"></div></div><span class="q-pct" id="pct-4">0%</span></div>
      </div>
    </div>
  </div>

  <script>
    function updateQuarters() {
      const now = new Date();
      const year = now.getFullYear();
      document.getElementById("current-year").textContent = `${year} ROADMAP`;

      // Progreso total del año actual
      const yearStart = new Date(year, 0, 1).getTime();
      const yearEnd = new Date(year + 1, 0, 1).getTime();
      const yearPct = Math.min(100, Math.max(0, ((now.getTime() - yearStart) / (yearEnd - yearStart)) * 100));
      document.getElementById("year-summary").textContent = `${year} Progress · ${yearPct.toFixed(1).replace(".0", "")}%`;

      // Cálculo por trimestre (Q1-Q4)
      for (let q = 1; q <= 4; q++) {
        const qStart = new Date(year, (q - 1) * 3, 1).getTime();
        const qEnd = new Date(year, q * 3, 1).getTime();
        const card = document.getElementById(`q${q}`);
        const fill = document.getElementById(`fill-${q}`);
        const pctLabel = document.getElementById(`pct-${q}`);

        card.classList.remove("active", "done");
        let pct = 0;

        if (now.getTime() >= qEnd) {
          pct = 100;
          card.classList.add("done");
        } else if (now.getTime() >= qStart) {
          pct = ((now.getTime() - qStart) / (qEnd - qStart)) * 100;
          card.classList.add("active");
        }

        fill.style.width = `${pct}%`;
        pctLabel.textContent = `${Math.round(pct)}%`;
      }
    }
    updateQuarters();
    setInterval(updateQuarters, 60000);
  </script>
</body>
</html>
