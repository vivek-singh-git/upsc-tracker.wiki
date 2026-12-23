<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#121318" id="themeColorMeta" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>UPSC Daily Tracker v2</title>
  <style>
    :root {
      --bg: #121318;
      --surface: #1b1d25;
      --surface-2: #242733;
      --surface-3: #2e3240;
      --border: #343848;
      --text: #e6e8f0;
      --muted: #9aa0b4;
      --primary: #a8c7fa;
      --primary-ink: #0a2540;
      --primary-soft: rgba(168, 199, 250, 0.14);
      --green: #81c995;
      --green-soft: rgba(129, 201, 149, 0.16);
      --amber: #fdd663;
      --amber-soft: rgba(253, 214, 99, 0.16);
      --red: #f28b82;
      --red-soft: rgba(242, 139, 130, 0.16);
      --radius: 18px;
      --nav-h: 68px;
    }

    body.amoled {
      --bg: #000000;
      --surface: #0d0e12;
      --surface-2: #171921;
      --surface-3: #222530;
      --border: #2a2e3b;
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    html, body {
      margin: 0;
      padding: 0;
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      min-height: 100dvh;
      overscroll-behavior-y: none;
    }

    button, input, select { font-family: inherit; color: inherit; }

    .app-header {
      position: sticky;
      top: 0;
      z-index: 20;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 12px 16px;
      background: color-mix(in srgb, var(--bg) 86%, transparent);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border);
    }

    .brand { display: flex; flex-direction: column; min-width: 0; }
    .brand h1 {
      margin: 0;
      font-size: 17px;
      font-weight: 700;
      letter-spacing: -0.01em;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .brand span { font-size: 11px; color: var(--muted); }

    .header-actions { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }

    .pill-btn, .icon-btn {
      border: 1px solid var(--border);
      background: var(--surface-2);
      color: var(--text);
      border-radius: 999px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
      font-size: 12px;
      font-weight: 600;
      transition: background 0.15s ease, transform 0.1s ease;
    }
    .pill-btn { padding: 7px 12px; }
    .icon-btn { width: 36px; height: 36px; font-size: 16px; }
    .pill-btn:active, .icon-btn:active, .btn:active { transform: scale(0.97); }

    main {
      max-width: 820px;
      margin: 0 auto;
      padding: 14px 14px calc(var(--nav-h) + 92px + env(safe-area-inset-bottom));
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px;
      margin-bottom: 12px;
    }

    .exam-card {
      background: linear-gradient(145deg, var(--surface) 0%, var(--surface-2) 100%);
      border-color: color-mix(in srgb, var(--primary) 35%, var(--border));
    }
    .exam-top { display: flex; align-items: flex-start; justify-content: space-between; gap: 10px; }
    .exam-meta { min-width: 0; }
    .exam-title {
      font-size: 14px;
      font-weight: 700;
      color: var(--text);
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }
    .exam-date { font-size: 12px; color: var(--muted); margin-top: 2px; }
    .exam-main-row {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
      margin: 10px 0 8px;
    }
    .exam-days-wrap { display: flex; align-items: baseline; gap: 7px; }
    .exam-days-big {
      font-size: 38px;
      font-weight: 800;
      line-height: 1;
      letter-spacing: -0.03em;
      font-variant-numeric: tabular-nums;
      color: var(--primary);
    }
    .exam-days-label { font-size: 13px; font-weight: 600; color: var(--muted); }
    .exam-clock {
      font-size: 12px;
      font-weight: 600;
      font-variant-numeric: tabular-nums;
      color: var(--text);
      background: var(--surface-3);
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid var(--border);
    }
    .exam-subinfo {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 6px;
      font-size: 11.5px;
      color: var(--muted);
      margin-top: 6px;
    }
    .milestones-strip {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-top: 10px;
      margin-top: 10px;
      border-top: 1px solid var(--border);
      scrollbar-width: none;
    }
    .milestones-strip::-webkit-scrollbar { display: none; }
    .ms-pill {
      flex-shrink: 0;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 6px 10px;
      font-size: 11.5px;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .ms-pill strong { font-variant-numeric: tabular-nums; color: var(--primary); }

    .badge {
      display: inline-flex;
      align-items: center;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      white-space: nowrap;
    }
    .badge-primary { background: var(--primary-soft); color: var(--primary); }
    .badge-green { background: var(--green-soft); color: var(--green); }
    .badge-amber { background: var(--amber-soft); color: var(--amber); }
    .badge-red { background: var(--red-soft); color: var(--red); }

    .summary-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 14px; }
    .stat-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 12px 14px;
    }
    .stat-label { font-size: 11.5px; color: var(--muted); font-weight: 600; }
    .stat-val {
      font-size: 22px;
      font-weight: 800;
      margin: 4px 0 2px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      font-variant-numeric: tabular-nums;
    }
    .stat-sub { font-size: 11px; color: var(--muted); margin-bottom: 8px; }

    .progress-track { width: 100%; height: 8px; background: var(--surface-3); border-radius: 999px; overflow: hidden; }
    .progress-fill { height: 100%; border-radius: 999px; background: var(--primary); transition: width 0.25s ease; }

    .chips-row { display: flex; gap: 7px; overflow-x: auto; padding: 2px 0 10px; scrollbar-width: none; }
    .chips-row::-webkit-scrollbar { display: none; }
    .chip {
      flex-shrink: 0;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--muted);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }
    .chip.active { background: var(--primary-soft); color: var(--primary); border-color: var(--primary); }

    .subject-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 13px 14px;
      margin-bottom: 10px;
    }
    .subject-head { display: flex; align-items: flex-start; justify-content: space-between; gap: 8px; margin-bottom: 8px; }
    .subject-title { font-size: 15px; font-weight: 700; display: flex; align-items: center; gap: 7px; flex-wrap: wrap; }
    .dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; }
    .paper-tag { font-size: 10.5px; font-weight: 700; padding: 2px 7px; border-radius: 6px; background: var(--surface-3); color: var(--muted); }
    .subject-actions-top { display: flex; gap: 4px; }
    .mini-icon {
      border: none;
      background: transparent;
      color: var(--muted);
      width: 30px;
      height: 30px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 14px;
    }
    .mini-icon:hover { background: var(--surface-2); color: var(--text); }
    .subject-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 6px;
      font-variant-numeric: tabular-nums;
    }
    .subject-meta strong { color: var(--text); }
    .subject-controls { display: flex; gap: 8px; margin-top: 10px; }

    .btn {
      border: 1px solid var(--border);
      background: var(--surface-2);
      color: var(--text);
      padding: 9px 14px;
      border-radius: 12px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }
    .btn-primary { background: var(--primary); color: var(--primary-ink); border-color: transparent; }
    .btn-danger {
      background: var(--red-soft);
      color: var(--red);
      border-color: color-mix(in srgb, var(--red) 40%, transparent);
    }
    .btn-grow { flex: 1; }

    .segmented {
      display: grid;
      grid-template-columns: 1fr 1fr;
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 4px;
      margin-bottom: 12px;
    }
    .seg-btn {
      border: none;
      background: transparent;
      color: var(--muted);
      padding: 8px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }
    .seg-btn.active { background: var(--primary-soft); color: var(--primary); }

    .toolbar { display: flex; gap: 8px; margin-bottom: 12px; flex-wrap: wrap; }
    .cat-title { font-size: 12px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.05em; color: var(--primary); margin: 14px 4px 8px; }
    .check-item {
      display: flex;
      align-items: flex-start;
      gap: 11px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px;
      margin-bottom: 8px;
      cursor: pointer;
    }
    .check-item.done { opacity: 0.68; }
    .check-box {
      width: 22px;
      height: 22px;
      border-radius: 7px;
      border: 2px solid var(--muted);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      margin-top: 1px;
      font-size: 13px;
      font-weight: 800;
    }
    .check-item.done .check-box { background: var(--green); border-color: var(--green); color: #0b2313; }
    .check-body { flex: 1; min-width: 0; }
    .check-label { font-size: 14px; font-weight: 600; line-height: 1.3; }
    .check-item.done .check-label { text-decoration: line-through; }
    .check-sub { font-size: 12px; color: var(--muted); margin-top: 3px; line-height: 1.35; }

    .slot-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-left: 4px solid var(--primary);
      border-radius: 14px;
      padding: 12px 14px;
      margin-bottom: 9px;
    }
    .slot-time { font-size: 12px; font-weight: 700; color: var(--primary); }
    .slot-title { font-size: 14px; font-weight: 700; margin: 3px 0; }
    .slot-desc { font-size: 12.5px; color: var(--muted); line-height: 1.4; }

    .rev-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 13px 14px; margin-bottom: 10px; }
    .rev-head { display: flex; justify-content: space-between; gap: 8px; align-items: flex-start; }
    .rev-topic { font-size: 14.5px; font-weight: 700; }
    .rev-sub { font-size: 12px; color: var(--muted); margin-top: 2px; }
    .rev-chips { display: grid; grid-template-columns: repeat(3, 1fr); gap: 7px; margin: 11px 0; }
    .rev-chip {
      border: 1px solid var(--border);
      background: var(--surface-2);
      border-radius: 12px;
      padding: 8px 6px;
      text-align: center;
      cursor: pointer;
      font-size: 11.5px;
      display: flex;
      flex-direction: column;
      gap: 2px;
    }
    .rev-chip strong { font-size: 12px; }
    .rev-chip.done { background: var(--green-soft); border-color: var(--green); color: var(--green); }
    .rev-chip.due { background: var(--amber-soft); border-color: var(--amber); color: var(--amber); }
    .rev-chip.overdue { background: var(--red-soft); border-color: var(--red); color: var(--red); }
    .rev-mcq-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
      padding-top: 9px;
      border-top: 1px solid var(--border);
      font-size: 12px;
    }
    .mcq-inputs { display: inline-flex; align-items: center; gap: 5px; }
    .mcq-inputs input {
      width: 52px;
      padding: 5px 6px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--surface-2);
      text-align: center;
      font-size: 12.5px;
    }

    .tab-panel { display: none; }
    .tab-panel.active { display: block; }
    .empty-state {
      text-align: center;
      padding: 32px 16px;
      color: var(--muted);
      font-size: 13.5px;
      background: var(--surface);
      border: 1px dashed var(--border);
      border-radius: var(--radius);
    }

    .fab {
      position: fixed;
      right: 18px;
      bottom: calc(var(--nav-h) + 16px + env(safe-area-inset-bottom));
      z-index: 25;
      border: none;
      border-radius: 16px;
      background: var(--primary);
      color: var(--primary-ink);
      padding: 13px 18px;
      font-size: 13.5px;
      font-weight: 800;
      display: inline-flex;
      align-items: center;
      gap: 7px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45);
      cursor: pointer;
    }

    .bottom-nav {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      height: calc(var(--nav-h) + env(safe-area-inset-bottom));
      padding-bottom: env(safe-area-inset-bottom);
      background: var(--surface);
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      z-index: 30;
    }
    .nav-btn {
      border: none;
      background: transparent;
      color: var(--muted);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 3px;
      font-size: 11.5px;
      font-weight: 600;
      cursor: pointer;
    }
    .nav-btn .nav-icon {
      width: 52px;
      height: 28px;
      border-radius: 999px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 16px;
      transition: background 0.15s ease;
    }
    .nav-btn.active { color: var(--primary); }
    .nav-btn.active .nav-icon { background: var(--primary-soft); }

    .sheet-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.62);
      z-index: 40;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease;
    }
    .sheet-backdrop.open { opacity: 1; pointer-events: auto; }

    .sheet {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      z-index: 50;
      max-width: 600px;
      margin: 0 auto;
      max-height: 88dvh;
      overflow-y: auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-bottom: none;
      border-radius: 24px 24px 0 0;
      padding: 12px 18px calc(22px + env(safe-area-inset-bottom));
      transform: translateY(105%);
      transition: transform 0.24s cubic-bezier(0.2, 0.8, 0.2, 1);
    }
    .sheet.open { transform: translateY(0); }
    .sheet-handle { width: 40px; height: 4px; border-radius: 999px; background: var(--border); margin: 0 auto 14px; }
    .sheet h2 { margin: 0 0 14px; font-size: 18px; display: flex; justify-content: space-between; align-items: center; }

    .field { margin-bottom: 12px; }
    .field label { display: block; font-size: 12px; font-weight: 600; color: var(--muted); margin-bottom: 5px; }
    .field input, .field select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: var(--surface-2);
      font-size: 14px;
      outline: none;
    }
    .field input:focus, .field select:focus { border-color: var(--primary); }
    .row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }

    .toggle-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
      font-size: 14px;
      font-weight: 600;
    }
    .ms-edit-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 8px 10px;
      margin-bottom: 6px;
      font-size: 12.5px;
    }
    .sheet-actions { display: flex; gap: 10px; margin-top: 14px; }

    .toast {
      position: fixed;
      left: 50%;
      bottom: calc(var(--nav-h) + 74px + env(safe-area-inset-bottom));
      transform: translateX(-50%) translateY(16px);
      background: var(--surface-3);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 9px 16px;
      border-radius: 999px;
      font-size: 12.5px;
      font-weight: 600;
      z-index: 60;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease, transform 0.2s ease;
      white-space: nowrap;
    }
    .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

    @media (max-width: 440px) {
      .exam-days-big { font-size: 32px; }
      .summary-grid { gap: 8px; }
    }
  </style>
</head>
<body>

  <header class="app-header">
    <div class="brand">
      <h1>UPSC Daily Tracker</h1>
      <span id="todayDateSub"></span>
    </div>
    <div class="header-actions">
      <button class="pill-btn" id="modePill" type="button">Full-Time</button>
      <button class="icon-btn" id="openSettingsBtn" type="button" aria-label="Settings">⚙</button>
    </div>
  </header>

  <main>
    <section class="card exam-card" aria-label="Examination countdown timer">
      <div class="exam-top">
        <div class="exam-meta">
          <div class="exam-title">
            <span id="examNameDisplay">UPSC Prelims</span>
            <span class="badge badge-primary" id="examBadge">Build Foundation</span>
          </div>
          <div class="exam-date" id="examDateDisplay">Target: Sun, 23 May 2027</div>
        </div>
        <button class="pill-btn" id="editExamBtn" type="button">Edit</button>
      </div>

      <div class="exam-main-row">
        <div class="exam-days-wrap">
          <span class="exam-days-big" id="examDaysBig">--</span>
          <span class="exam-days-label" id="examDaysLabel">days remaining</span>
        </div>
        <div class="exam-clock" id="examLiveClock">--d --:--:--</div>
      </div>

      <div class="progress-track">
        <div class="progress-fill" id="examProgressFill" style="width: 0%"></div>
      </div>
      <div class="exam-subinfo">
        <span id="examElapsedText">0% time elapsed</span>
        <span id="examPaceHint"></span>
      </div>

      <div class="milestones-strip" id="examMilestonesList" style="display: none;"></div>
    </section>

    <section class="summary-grid">
      <div class="stat-card">
        <div class="stat-label">Syllabus Progress</div>
        <div class="stat-val"><span id="overallPct">0%</span></div>
        <div class="stat-sub" id="overallCounts">0 / 0 classes</div>
        <div class="progress-track"><div class="progress-fill" id="overallFill" style="width: 0%"></div></div>
      </div>
      <div class="stat-card">
        <div class="stat-label">Today's Checklist</div>
        <div class="stat-val">
          <span id="todayScore">0/9</span>
          <span class="badge badge-red" id="todayBadge">Reset</span>
        </div>
        <div class="stat-sub">Daily items done</div>
        <div class="progress-track"><div class="progress-fill" id="todayFill" style="width: 0%; background: var(--green);"></div></div>
      </div>
    </section>

    <section class="tab-panel active" id="tab-subjects">
      <div class="chips-row" id="paperFilters"></div>
      <div id="subjectsList"></div>
    </section>

    <section class="tab-panel" id="tab-planner">
      <div class="segmented">
        <button class="seg-btn active" id="segChecklist" type="button">Daily Checklist</button>
        <button class="seg-btn" id="segTimetable" type="button">Timetable</button>
      </div>
      <div id="checklistWrap">
        <div class="toolbar">
          <button class="btn" id="resetDailyBtn" type="button">Reset Daily</button>
          <button class="btn" id="resetWeeklyBtn" type="button">Reset Weekly</button>
        </div>
        <div id="checklistContainer"></div>
      </div>
      <div id="timetableContainer" style="display: none;"></div>
    </section>

    <section class="tab-panel" id="tab-revision">
      <div id="revisionsList"></div>
    </section>
  </main>

  <button class="fab" id="fabBtn" type="button">+ <span id="fabLabel">Subject</span></button>

  <nav class="bottom-nav" aria-label="Main navigation">
    <button class="nav-btn active" data-tab="subjects" type="button">
      <span class="nav-icon">📚</span><span>Subjects</span>
    </button>
    <button class="nav-btn" data-tab="planner" type="button">
      <span class="nav-icon">🗓</span><span>Planner</span>
    </button>
    <button class="nav-btn" data-tab="revision" type="button">
      <span class="nav-icon">🔁</span><span>Revision</span>
    </button>
  </nav>

  <div class="sheet-backdrop" id="sheetBackdrop"></div>

  <div class="sheet" id="examSheet">
    <div class="sheet-handle"></div>
    <h2>Exam Countdown Settings</h2>
    <div class="field">
      <label for="examNameInput">Primary Exam Name</label>
      <input id="examNameInput" type="text" placeholder="e.g., UPSC Prelims 2027" />
    </div>
    <div class="row-2">
      <div class="field">
        <label for="examDateInput">Target Exam Date</label>
        <input id="examDateInput" type="date" />
      </div>
      <div class="field">
        <label for="examStartInput">Prep Start Date</label>
        <input id="examStartInput" type="date" />
      </div>
    </div>
    <div class="toggle-row">
      <span>Show Live HH:MM:SS Ticker</span>
      <input id="examShowClockToggle" type="checkbox" style="width: 20px; height: 20px;" />
    </div>
    <div style="margin-top: 14px;">
      <div class="stat-label" style="margin-bottom: 8px;">Secondary Milestones (Mains, Mocks, PCS, etc.)</div>
      <div id="msListEditor"></div>
      <div class="row-2" style="margin-top: 8px;">
        <input id="msNameInput" type="text" placeholder="Milestone name" style="padding: 9px 10px; border-radius: 10px; border: 1px solid var(--border); background: var(--surface-2); font-size: 13px;" />
        <input id="msDateInput" type="date" style="padding: 9px 10px; border-radius: 10px; border: 1px solid var(--border); background: var(--surface-2); font-size: 13px;" />
      </div>
      <button class="btn" id="addMsBtn" type="button" style="width: 100%; margin-top: 8px;">+ Add Milestone</button>
    </div>
    <div class="sheet-actions">
      <button class="btn btn-grow" data-close-sheet type="button">Cancel</button>
      <button class="btn btn-primary btn-grow" id="saveExamBtn" type="button">Save Countdown</button>
    </div>
  </div>

  <div class="sheet" id="subjectSheet">
    <div class="sheet-handle"></div>
    <h2 id="subjectSheetTitle">Add Subject</h2>
    <input type="hidden" id="subEditId" />
    <div class="field">
      <label for="subNameInput">Subject Name</label>
      <input id="subNameInput" type="text" placeholder="e.g., Indian Polity" />
    </div>
    <div class="row-2">
      <div class="field">
        <label for="subPaperInput">Paper</label>
        <select id="subPaperInput">
          <option>GS1</option><option>GS2</option><option>GS3</option><option>GS4</option>
          <option>Prelims</option><option>CSAT</option><option>Essay</option><option>Optional</option><option>Other</option>
        </select>
      </div>
      <div class="field">
        <label for="subColorInput">Accent Color</label>
        <input id="subColorInput" type="color" value="#a8c7fa" style="height: 41px; padding: 4px;" />
      </div>
    </div>
    <div class="row-2">
      <div class="field">
        <label for="subDoneInput">Completed Classes</label>
        <input id="subDoneInput" type="number" min="0" value="0" />
      </div>
      <div class="field">
        <label for="subTargetInput">Target Classes</label>
        <input id="subTargetInput" type="number" min="1" value="20" />
      </div>
    </div>
    <div class="sheet-actions">
      <button class="btn btn-grow" data-close-sheet type="button">Cancel</button>
      <button class="btn btn-primary btn-grow" id="saveSubjectBtn" type="button">Save</button>
    </div>
  </div>

  <div class="sheet" id="taskSheet">
    <div class="sheet-handle"></div>
    <h2>Add Checklist Task</h2>
    <div class="field">
      <label for="taskLabelInput">Task Title</label>
      <input id="taskLabelInput" type="text" placeholder="e.g., Map work – Rivers of India" />
    </div>
    <div class="field">
      <label for="taskSubInput">Notes / Duration</label>
      <input id="taskSubInput" type="text" placeholder="e.g., 30 min Atlas revision" />
    </div>
    <div class="field">
      <label for="taskCatInput">Category</label>
      <select id="taskCatInput">
        <option>Morning Prep</option>
        <option>Core Classes</option>
        <option>Self-Study &amp; Practice</option>
        <option>Nightly Revision &amp; Reset</option>
        <option>Weekly Milestones (Sunday)</option>
      </select>
    </div>
    <div class="sheet-actions">
      <button class="btn btn-grow" data-close-sheet type="button">Cancel</button>
      <button class="btn btn-primary btn-grow" id="saveTaskBtn" type="button">Add Task</button>
    </div>
  </div>

  <div class="sheet" id="revSheet">
    <div class="sheet-handle"></div>
    <h2>Log Topic for 1-3-7 Revision</h2>
    <div class="field">
      <label for="revSubjectSelect">Subject</label>
      <select id="revSubjectSelect"></select>
    </div>
    <div class="field">
      <label for="revTopicInput">Topic Name</label>
      <input id="revTopicInput" type="text" placeholder="e.g., Fundamental Rights (Art. 12–35)" />
    </div>
    <div class="field">
      <label for="revDateInput">Class Completion Date</label>
      <input id="revDateInput" type="date" />
    </div>
    <div class="row-2">
      <div class="field">
        <label for="revCorrectInput">MCQs Correct (optional)</label>
        <input id="revCorrectInput" type="number" min="0" placeholder="0" />
      </div>
      <div class="field">
        <label for="revTotalInput">MCQs Total (optional)</label>
        <input id="revTotalInput" type="number" min="0" placeholder="20" />
      </div>
    </div>
    <div class="sheet-actions">
      <button class="btn btn-grow" data-close-sheet type="button">Cancel</button>
      <button class="btn btn-primary btn-grow" id="saveRevBtn" type="button">Add Topic</button>
    </div>
  </div>

  <div class="sheet" id="settingsSheet">
    <div class="sheet-handle"></div>
    <h2>Settings &amp; Backup</h2>
    <div class="toggle-row">
      <span>AMOLED Pure Black Mode</span>
      <input id="amoledToggle" type="checkbox" style="width: 20px; height: 20px;" />
    </div>
    <div class="field" style="margin-top: 12px;">
      <label>Study Schedule Mode</label>
      <div class="row-2">
        <button class="btn" id="modeFullBtn" type="button">Full-Time</button>
        <button class="btn" id="modeWorkBtn" type="button">Working / Student</button>
      </div>
    </div>
    <button class="btn" id="settingsEditExamBtn" type="button" style="width: 100%; margin-bottom: 10px;">⏳ Configure Exam Countdown</button>
    <div class="row-2" style="margin-bottom: 10px;">
      <button class="btn" id="exportJsonBtn" type="button">Export JSON</button>
      <label class="btn" style="cursor: pointer;">
        Import JSON
        <input id="importJsonInput" type="file" accept="application/json" hidden />
      </label>
    </div>
    <button class="btn btn-danger" id="resetAllBtn" type="button" style="width: 100%;">Reset All Data</button>
    <div class="sheet-actions">
      <button class="btn btn-primary btn-grow" data-close-sheet type="button">Done</button>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const STORAGE_KEY = 'upsc_planner_tracker_data';
    const PAPERS = ['All', 'GS1', 'GS2', 'GS3', 'GS4', 'Prelims', 'CSAT', 'Essay', 'Optional', 'Other'];

    const TIMETABLES = {
      full: [
        { time: '6:30 – 7:45 AM', title: 'Newspaper Reading', desc: 'Read The Hindu or Indian Express with a syllabus lens (under 1.5 hrs).' },
        { time: '8:30 – 10:30 AM', title: 'Core Class 1 (GS Subject 1)', desc: 'Take concise running notes on A4 sheets and clear doubts.' },
        { time: '10:30 – 11:00 AM', title: 'Immediate Consolidation', desc: 'Review class notes and flag 1–2 potential Prelims/Mains questions.' },
        { time: '11:30 AM – 1:30 PM', title: 'Self-Study (NCERTs / Standard Books)', desc: 'Reinforce Class 1 topics with corresponding textbook chapters.' },
        { time: '3:00 – 5:00 PM', title: 'Core Class 2 (GS Subject 2 / Optional)', desc: 'Keep total live/recorded lectures to 2 per day.' },
        { time: '5:30 – 6:30 PM', title: 'Current Affairs & Daily MCQs', desc: '30 min CA pointers + 15–20 topic-based MCQs or 1 Mains answer.' },
        { time: '8:30 – 10:00 PM', title: '1-3-7 Spaced Revision', desc: 'Revise Class 2 notes plus topics due from 1, 3, and 7 days ago.' }
      ],
      working: [
        { time: '5:30 – 7:15 AM', title: 'Core Class (Morning / Recorded)', desc: 'Complete 1 core GS or Optional lecture during peak focus hours.' },
        { time: '7:15 – 8:00 AM', title: 'Newspaper Reading', desc: 'Focus strictly on national, economy, and editorial highlights.' },
        { time: 'Commute / Lunch', title: 'Micro-Revision', desc: 'Review flashcards, solve 10 quick PYQs, or skim yesterday’s notes.' },
        { time: '9:00 – 10:15 PM', title: 'Revision & Current Affairs Notes', desc: 'Revise morning lecture notes and update brief CA pointers.' },
        { time: '10:15 – 10:45 PM', title: 'Light Practice', desc: 'Draft 1 Mains answer outline or analyze a few PYQs before sleep.' },
        { time: 'Weekends (8–10 hrs)', title: 'Second Subject & Testing', desc: 'Cover Optional/GS2, 2–3 timed answers, weekly mock, and review.' }
      ]
    };

    function todayStr() {
      const d = new Date();
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
    }

    function parseLocalDate(str) {
      if (!str || typeof str !== 'string') return null;
      const parts = str.split('-').map(Number);
      if (parts.length !== 3 || parts.some(isNaN)) return null;
      return new Date(parts[0], parts[1] - 1, parts[2], 0, 0, 0, 0);
    }

    function addDaysStr(str, days) {
      const d = parseLocalDate(str) || new Date();
      d.setDate(d.getDate() + days);
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
    }

    function fmtShort(str) {
      const d = parseLocalDate(str);
      return d ? d.toLocaleDateString('en-IN', { day: 'numeric', month: 'short' }) : '';
    }

    function fmtFull(str) {
      const d = parseLocalDate(str);
      return d ? d.toLocaleDateString('en-IN', { weekday: 'short', day: 'numeric', month: 'short', year: 'numeric' }) : '';
    }

    function uid() {
      return Math.random().toString(36).slice(2, 10) + Date.now().toString(36).slice(-4);
    }

    function esc(s) {
      return String(s ?? '').replace(/[&<>"']/g, c => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[c]));
    }

    function defaultState() {
      return {
        mode: 'full',
        amoled: false,
        exam: {
          name: 'UPSC Prelims (Placeholder Date)',
          date: '2027-05-23',
          startDate: todayStr(),
          showClock: true,
          milestones: []
        },
        subjects: [
          { id: 's1', name: 'Indian Polity', paper: 'GS2', color: '#a8c7fa', completed: 0, target: 30 },
          { id: 's2', name: 'Modern History', paper: 'GS1', color: '#f28b82', completed: 0, target: 25 },
          { id: 's3', name: 'Art, Ancient & Medieval', paper: 'GS1', color: '#fdd663', completed: 0, target: 20 },
          { id: 's4', name: 'Geography', paper: 'GS1', color: '#81c995', completed: 0, target: 25 },
          { id: 's5', name: 'Indian Economy', paper: 'GS3', color: '#c58af9', completed: 0, target: 30 },
          { id: 's6', name: 'Environment & Ecology', paper: 'GS3', color: '#78d9ec', completed: 0, target: 18 },
          { id: 's7', name: 'Science & Technology', paper: 'GS3', color: '#ff8bcb', completed: 0, target: 15 },
          { id: 's8', name: 'Internal Security & DM', paper: 'GS3', color: '#fcad70', completed: 0, target: 12 },
          { id: 's9', name: 'International Relations', paper: 'GS2', color: '#8ab4f8', completed: 0, target: 15 },
          { id: 's10', name: 'Ethics, Integrity & Aptitude', paper: 'GS4', color: '#a8dab5', completed: 0, target: 22 },
          { id: 's11', name: 'CSAT & Essay', paper: 'CSAT', color: '#d7aefb', completed: 0, target: 20 }
        ],
        checklist: [
          { id: 'c1', label: 'Newspaper reading (The Hindu / Indian Express)', sub: '60–75 min (Full-Time) or 45 min (Working)', cat: 'Morning Prep', checked: false },
          { id: 'c2', label: 'Core Class 1 (GS Subject 1)', sub: 'Take concise running notes on A4 sheets', cat: 'Core Classes', checked: false },
          { id: 'c3', label: 'Immediate Class 1 consolidation', sub: '30 min right after class; flag Prelims/Mains questions', cat: 'Core Classes', checked: false },
          { id: 'c4', label: 'Core Class 2 (GS Subject 2 / Optional)', sub: 'Afternoon slot for Full-Time; weekends if Working', cat: 'Core Classes', checked: false },
          { id: 'c5', label: 'Standard book & NCERT reinforcement', sub: 'Read corresponding chapters for today’s topics', cat: 'Self-Study & Practice', checked: false },
          { id: 'c6', label: 'Current affairs & daily MCQs', sub: '30 min CA notes + 15–20 topic-based MCQs', cat: 'Self-Study & Practice', checked: false },
          { id: 'c7', label: 'Daily Mains answer writing', sub: '1 timed answer or 1 structured outline', cat: 'Self-Study & Practice', checked: false },
          { id: 'c8', label: '1-3-7 Spaced revision session', sub: 'Revise today’s notes + due 1d, 3d, 7d topics', cat: 'Nightly Revision & Reset', checked: false },
          { id: 'c9', label: 'Daily reset & sleep cutoff', sub: '30 min downtime; stop by 10:00–10:45 PM', cat: 'Nightly Revision & Reset', checked: false },
          { id: 'c10', label: 'Weekly mock test & error log analysis', sub: '1 test + record mistakes in error notebook', cat: 'Weekly Milestones (Sunday)', checked: false },
          { id: 'c11', label: 'Weekly CA & next week’s targets', sub: 'Consolidate notes and plan Monday–Saturday chapters', cat: 'Weekly Milestones (Sunday)', checked: false }
        ],
        revisions: []
      };
    }

    function normalizeState(raw) {
      const def = defaultState();
      if (!raw || typeof raw !== 'object') return def;
      const examRaw = raw.exam && typeof raw.exam === 'object' ? raw.exam : {};
      return {
        mode: raw.mode === 'working' ? 'working' : 'full',
        amoled: Boolean(raw.amoled),
        exam: {
          name: typeof examRaw.name === 'string' && examRaw.name.trim() ? examRaw.name.trim() : def.exam.name,
          date: parseLocalDate(examRaw.date) ? examRaw.date : def.exam.date,
          startDate: parseLocalDate(examRaw.startDate) ? examRaw.startDate : def.exam.startDate,
          showClock: examRaw.showClock !== undefined ? Boolean(examRaw.showClock) : true,
          milestones: Array.isArray(examRaw.milestones)
            ? examRaw.milestones.filter(m => m && m.name && parseLocalDate(m.date)).map(m => ({ id: m.id || uid(), name: String(m.name), date: m.date }))
            : []
        },
        subjects: Array.isArray(raw.subjects) ? raw.subjects.map(s => ({
          id: s.id || uid(),
          name: String(s.name || 'Untitled'),
          paper: String(s.paper || 'Other'),
          color: s.color || '#a8c7fa',
          completed: Math.max(0, Number(s.completed ?? s.done ?? 0) || 0),
          target: Math.max(1, Number(s.target ?? s.total ?? 20) || 20)
        })) : def.subjects,
        checklist: Array.isArray(raw.checklist) ? raw.checklist.map(c => ({
          id: c.id || uid(),
          label: String(c.label || ''),
          sub: String(c.sub || (Array.isArray(c.sublines) ? c.sublines[0] : '') || ''),
          cat: String(c.cat || c.category || 'Self-Study & Practice'),
          checked: Boolean(c.checked)
        })) : def.checklist,
        revisions: Array.isArray(raw.revisions) ? raw.revisions.map(r => ({
          id: r.id || uid(),
          subject: String(r.subject || ''),
          topic: String(r.topic || ''),
          date: parseLocalDate(r.date) ? r.date : todayStr(),
          r1: Boolean(r.r1),
          r2: Boolean(r.r2),
          r3: Boolean(r.r3),
          correct: r.correct === '' || r.correct === undefined || r.correct === null ? '' : Math.max(0, Number(r.correct) || 0),
          total: r.total === '' || r.total === undefined || r.total === null ? '' : Math.max(0, Number(r.total) || 0)
        })) : []
      };
    }

    function loadState() {
      try {
        const str = localStorage.getItem(STORAGE_KEY);
        return str ? normalizeState(JSON.parse(str)) : defaultState();
      } catch {
        return defaultState();
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch {
        showToast('Could not save (storage full or blocked)');
      }
    }

    let state = loadState();
    let activeTab = 'subjects';
    let activePaper = 'All';
    let plannerView = 'checklist';
    let draftMilestones = [];
    let currentDayKey = todayStr();
    let toastTimer = null;

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.remove('show'), 2200);
    }

    function applyTheme() {
      document.body.classList.toggle('amoled', state.amoled);
      document.getElementById('themeColorMeta').setAttribute('content', state.amoled ? '#000000' : '#121318');
      document.getElementById('modePill').textContent = state.mode === 'full' ? 'Full-Time' : 'Working';
      document.getElementById('todayDateSub').textContent = new Date().toLocaleDateString('en-IN', {
        weekday: 'long', day: 'numeric', month: 'short', year: 'numeric'
      });
    }

    function getDaysInfo(targetStr) {
      const target = parseLocalDate(targetStr);
      if (!target) return null;
      const now = new Date();
      const todayMid = new Date(now.getFullYear(), now.getMonth(), now.getDate());
      const calendarDays = Math.round((target - todayMid) / 86400000);
      const diffMs = target.getTime() - now.getTime();
      if (diffMs <= 0) return { calendarDays, days: 0, h: 0, m: 0, s: 0 };
      const totalSec = Math.floor(diffMs / 1000);
      return {
        calendarDays,
        days: Math.floor(totalSec / 86400),
        h: Math.floor((totalSec % 86400) / 3600),
        m: Math.floor((totalSec % 3600) / 60),
        s: totalSec % 60
      };
    }

    function pad(n) { return String(n).padStart(2, '0'); }

    function renderExamTimer() {
      if (todayStr() !== currentDayKey) {
        currentDayKey = todayStr();
        applyTheme();
        renderRevisions();
      }

      const { name, date, startDate, showClock, milestones } = state.exam;
      document.getElementById('examNameDisplay').textContent = name;
      document.getElementById('examDateDisplay').textContent = `Target: ${fmtFull(date)}`;

      const info = getDaysInfo(date);
      if (!info) return;

      const d = info.calendarDays;
      const daysEl = document.getElementById('examDaysBig');
      const labelEl = document.getElementById('examDaysLabel');
      const badgeEl = document.getElementById('examBadge');
      const clockEl = document.getElementById('examLiveClock');
      const fillEl = document.getElementById('examProgressFill');
      const elapsedEl = document.getElementById('examElapsedText');
      const paceEl = document.getElementById('examPaceHint');

      let fillColor = 'var(--primary)';
      if (d > 90) {
        badgeEl.className = 'badge badge-primary';
        badgeEl.textContent = 'Build Foundation';
        fillColor = 'var(--primary)';
      } else if (d > 30) {
        badgeEl.className = 'badge badge-amber';
        badgeEl.textContent = 'Revision Sprint';
        fillColor = 'var(--amber)';
      } else if (d > 0) {
        badgeEl.className = 'badge badge-red';
        badgeEl.textContent = 'Final Stretch';
        fillColor = 'var(--red)';
      } else if (d === 0) {
        badgeEl.className = 'badge badge-green';
        badgeEl.textContent = 'Exam Day';
        fillColor = 'var(--green)';
      } else {
        badgeEl.className = 'badge badge-red';
        badgeEl.textContent = 'Completed';
        fillColor = 'var(--muted)';
      }

      daysEl.style.color = d > 0 ? fillColor : (d === 0 ? 'var(--green)' : 'var(--muted)');
      if (d > 0) {
        daysEl.textContent = d;
        labelEl.textContent = d === 1 ? 'day remaining' : 'days remaining';
      } else if (d === 0) {
        daysEl.textContent = 'TODAY';
        labelEl.textContent = 'all the best';
      } else {
        daysEl.textContent = Math.abs(d);
        labelEl.textContent = Math.abs(d) === 1 ? 'day ago' : 'days ago';
      }

      if (showClock && d > 0) {
        clockEl.style.display = 'inline-flex';
        clockEl.textContent = `Exact: ${info.days}d ${pad(info.h)}:${pad(info.m)}:${pad(info.s)}`;
      } else {
        clockEl.style.display = 'none';
      }

      const start = parseLocalDate(startDate);
      const target = parseLocalDate(date);
      const now = new Date();
      const todayMid = new Date(now.getFullYear(), now.getMonth(), now.getDate());
      let elapsedPct = 0;
      if (start && target && target > start) {
        elapsedPct = Math.max(0, Math.min(100, Math.round(((todayMid - start) / (target - start)) * 100)));
      } else if (d <= 0) {
        elapsedPct = 100;
      }
      fillEl.style.width = `${elapsedPct}%`;
      fillEl.style.background = fillColor;
      elapsedEl.textContent = `${elapsedPct}% elapsed since ${fmtShort(startDate)}`;

      const remClasses = state.subjects.reduce((sum, s) => sum + Math.max(0, s.target - s.completed), 0);
      if (d > 0 && remClasses > 0) {
        paceEl.textContent = `Pace: ~${(remClasses / d).toFixed(1)} classes/day (${remClasses} left)`;
      } else if (remClasses === 0 && state.subjects.length > 0) {
        paceEl.textContent = 'All syllabus targets met!';
      } else {
        paceEl.textContent = '';
      }

      const msWrap = document.getElementById('examMilestonesList');
      if (milestones.length) {
        msWrap.style.display = 'flex';
        msWrap.innerHTML = milestones.map(m => {
          const mi = getDaysInfo(m.date);
          const txt = !mi ? '' : (mi.calendarDays > 0 ? `${mi.calendarDays}d left` : mi.calendarDays === 0 ? 'Today' : `${Math.abs(mi.calendarDays)}d ago`);
          return `<div class="ms-pill"><span>${esc(m.name)}</span><strong>${txt}</strong></div>`;
        }).join('');
      } else {
        msWrap.style.display = 'none';
        msWrap.innerHTML = '';
      }
    }

    function renderSummary() {
      const totalDone = state.subjects.reduce((a, s) => a + s.completed, 0);
      const totalTarget = state.subjects.reduce((a, s) => a + s.target, 0);
      const pct = totalTarget ? Math.min(100, Math.round((totalDone / totalTarget) * 100)) : 0;
      document.getElementById('overallPct').textContent = `${pct}%`;
      document.getElementById('overallCounts').textContent = `${totalDone} / ${totalTarget} classes`;
      document.getElementById('overallFill').style.width = `${pct}%`;

      const daily = state.checklist.filter(c => !c.cat.toLowerCase().includes('weekly'));
      const doneDaily = daily.filter(c => c.checked).length;
      const dPct = daily.length ? Math.round((doneDaily / daily.length) * 100) : 0;
      document.getElementById('todayScore').textContent = `${doneDaily}/${daily.length}`;
      document.getElementById('todayFill').style.width = `${dPct}%`;
      const badge = document.getElementById('todayBadge');
      if (doneDaily >= 7 || (daily.length && doneDaily === daily.length)) {
        badge.className = 'badge badge-green';
        badge.textContent = 'On Track';
      } else if (doneDaily >= 4) {
        badge.className = 'badge badge-amber';
        badge.textContent = 'Maintenance';
      } else {
        badge.className = 'badge badge-red';
        badge.textContent = 'Reset';
      }
    }

    function renderSubjects() {
      document.getElementById('paperFilters').innerHTML = PAPERS.map(p =>
        `<button class="chip ${activePaper === p ? 'active' : ''}" data-paper="${esc(p)}" type="button">${esc(p)}</button>`
      ).join('');

      const list = activePaper === 'All'
        ? state.subjects
        : state.subjects.filter(s => s.paper === activePaper);

      const container = document.getElementById('subjectsList');
      if (!list.length) {
        container.innerHTML = `<div class="empty-state">No subjects in <strong>${esc(activePaper)}</strong>. Tap <strong>+ Subject</strong> to add one.</div>`;
        return;
      }

      container.innerHTML = list.map(s => {
        const pct = Math.min(100, Math.round((s.completed / Math.max(1, s.target)) * 100));
        return `
          <article class="subject-card">
            <div class="subject-head">
              <div class="subject-title">
                <span class="dot" style="background: ${esc(s.color)}"></span>
                <span>${esc(s.name)}</span>
                <span class="paper-tag">${esc(s.paper)}</span>
              </div>
              <div class="subject-actions-top">
                <button class="mini-icon" data-sub-edit="${esc(s.id)}" title="Edit" type="button">✎</button>
                <button class="mini-icon" data-sub-del="${esc(s.id)}" title="Delete" type="button">🗑</button>
              </div>
            </div>
            <div class="subject-meta">
              <span>${s.completed} / ${s.target} classes</span>
              <strong>${pct}%</strong>
            </div>
            <div class="progress-track">
              <div class="progress-fill" style="width: ${pct}%; background: ${esc(s.color)}"></div>
            </div>
            <div class="subject-controls">
              <button class="btn" data-sub-dec="${esc(s.id)}" type="button">−1</button>
              <button class="btn btn-primary btn-grow" data-sub-inc="${esc(s.id)}" type="button">+1 Class</button>
            </div>
          </article>
        `;
      }).join('');
    }

    function renderPlanner() {
      document.getElementById('segChecklist').classList.toggle('active', plannerView === 'checklist');
      document.getElementById('segTimetable').classList.toggle('active', plannerView === 'timetable');
      document.getElementById('checklistWrap').style.display = plannerView === 'checklist' ? 'block' : 'none';
      document.getElementById('timetableContainer').style.display = plannerView === 'timetable' ? 'block' : 'none';

      const cats = [];
      state.checklist.forEach(c => { if (!cats.includes(c.cat)) cats.push(c.cat); });
      document.getElementById('checklistContainer').innerHTML = cats.map(cat => {
        const items = state.checklist.filter(c => c.cat === cat);
        return `
          <div class="cat-title">${esc(cat)}</div>
          ${items.map(item => `
            <div class="check-item ${item.checked ? 'done' : ''}" data-chk-toggle="${esc(item.id)}">
              <div class="check-box">${item.checked ? '✓' : ''}</div>
              <div class="check-body">
                <div class="check-label">${esc(item.label)}</div>
                ${item.sub ? `<div class="check-sub">${esc(item.sub)}</div>` : ''}
              </div>
              <button class="mini-icon" data-chk-del="${esc(item.id)}" title="Remove" type="button">✕</button>
            </div>
          `).join('')}
        `;
      }).join('');

      document.getElementById('timetableContainer').innerHTML = TIMETABLES[state.mode].map(sl => `
        <div class="slot-card">
          <div class="slot-time">${esc(sl.time)}</div>
          <div class="slot-title">${esc(sl.title)}</div>
          <div class="slot-desc">${esc(sl.desc)}</div>
        </div>
      `).join('');
    }

    function chipStatus(dueDate, done) {
      if (done) return { cls: 'done', note: 'Done' };
      const today = todayStr();
      if (dueDate < today) return { cls: 'overdue', note: 'Overdue' };
      if (dueDate === today) return { cls: 'due', note: 'Due Today' };
      return { cls: '', note: fmtShort(dueDate) };
    }

    function renderRevisions() {
      const container = document.getElementById('revisionsList');
      if (!state.revisions.length) {
        container.innerHTML = `<div class="empty-state">No topics logged yet.<br/>Tap <strong>+ Topic</strong> to start your 1-3-7 spaced revision cycle.</div>`;
        return;
      }

      container.innerHTML = state.revisions.map(r => {
        const d1 = addDaysStr(r.date, 1);
        const d2 = addDaysStr(r.date, 3);
        const d3 = addDaysStr(r.date, 7);
        const s1 = chipStatus(d1, r.r1);
        const s2 = chipStatus(d2, r.r2);
        const s3 = chipStatus(d3, r.r3);

        let accBadge = '';
        if (r.total > 0 && r.correct !== '') {
          const acc = Math.round((Number(r.correct) / Number(r.total)) * 100);
          if (acc >= 75) accBadge = `<span class="badge badge-green">${acc}% · Solid</span>`;
          else if (acc >= 55) accBadge = `<span class="badge badge-amber">${acc}% · Revise</span>`;
          else accBadge = `<span class="badge badge-red">${acc}% · Re-read</span>`;
        }

        return `
          <article class="rev-card">
            <div class="rev-head">
              <div>
                <div class="rev-topic">${esc(r.topic)}</div>
                <div class="rev-sub">${esc(r.subject)} · Studied ${fmtShort(r.date)}</div>
              </div>
              <button class="mini-icon" data-rev-del="${esc(r.id)}" title="Delete" type="button">🗑</button>
            </div>
            <div class="rev-chips">
              <button class="rev-chip ${s1.cls}" data-rev-toggle="${esc(r.id)}:r1" type="button">
                <strong>+1d (${fmtShort(d1)})</strong><span>${s1.note}</span>
              </button>
              <button class="rev-chip ${s2.cls}" data-rev-toggle="${esc(r.id)}:r2" type="button">
                <strong>+3d (${fmtShort(d2)})</strong><span>${s2.note}</span>
              </button>
              <button class="rev-chip ${s3.cls}" data-rev-toggle="${esc(r.id)}:r3" type="button">
                <strong>+7d (${fmtShort(d3)})</strong><span>${s3.note}</span>
              </button>
            </div>
            <div class="rev-mcq-row">
              <div class="mcq-inputs">
                <span>MCQs:</span>
                <input type="number" min="0" value="${esc(r.correct)}" data-mcq="${esc(r.id)}:correct" placeholder="0" />
                <span>/</span>
                <input type="number" min="0" value="${esc(r.total)}" data-mcq="${esc(r.id)}:total" placeholder="20" />
              </div>
              <div>${accBadge}</div>
            </div>
          </article>
        `;
      }).join('');
    }

    function renderAll() {
      applyTheme();
      renderExamTimer();
      renderSummary();
      renderSubjects();
      renderPlanner();
      renderRevisions();
    }

    function switchTab(tab) {
      activeTab = tab;
      document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
      document.getElementById(`tab-${tab}`).classList.add('active');
      document.querySelectorAll('.nav-btn').forEach(b => b.classList.toggle('active', b.dataset.tab === tab));
      document.getElementById('fabLabel').textContent = tab === 'subjects' ? 'Subject' : tab === 'planner' ? 'Task' : 'Topic';
    }

    function openSheet(id) {
      closeSheets();
      document.getElementById('sheetBackdrop').classList.add('open');
      document.getElementById(id).classList.add('open');
    }

    function closeSheets() {
      document.getElementById('sheetBackdrop').classList.remove('open');
      document.querySelectorAll('.sheet').forEach(s => s.classList.remove('open'));
    }

    function renderMsEditor() {
      const el = document.getElementById('msListEditor');
      if (!draftMilestones.length) {
        el.innerHTML = `<div style="font-size:12px;color:var(--muted);">No secondary milestones added yet.</div>`;
        return;
      }
      el.innerHTML = draftMilestones.map(m => `
        <div class="ms-edit-row">
          <span><strong>${esc(m.name)}</strong> · ${fmtShort(m.date)}</span>
          <button class="mini-icon" data-ms-del="${esc(m.id)}" type="button">✕</button>
        </div>
      `).join('');
    }

    function openExamSheet() {
      document.getElementById('examNameInput').value = state.exam.name;
      document.getElementById('examDateInput').value = state.exam.date;
      document.getElementById('examStartInput').value = state.exam.startDate;
      document.getElementById('examShowClockToggle').checked = state.exam.showClock;
      draftMilestones = state.exam.milestones.map(m => ({ ...m }));
      renderMsEditor();
      openSheet('examSheet');
    }

    function openSubjectSheet(id = null) {
      const sub = id ? state.subjects.find(s => s.id === id) : null;
      document.getElementById('subjectSheetTitle').textContent = sub ? 'Edit Subject' : 'Add Subject';
      document.getElementById('subEditId').value = sub ? sub.id : '';
      document.getElementById('subNameInput').value = sub ? sub.name : '';
      document.getElementById('subPaperInput').value = sub ? sub.paper : 'GS1';
      document.getElementById('subDoneInput').value = sub ? sub.completed : 0;
      document.getElementById('subTargetInput').value = sub ? sub.target : 20;
      document.getElementById('subColorInput').value = sub ? sub.color : '#a8c7fa';
      openSheet('subjectSheet');
    }

    function openRevSheet() {
      const sel = document.getElementById('revSubjectSelect');
      const names = state.subjects.length ? state.subjects.map(s => s.name) : ['General'];
      sel.innerHTML = names.map(n => `<option>${esc(n)}</option>`).join('');
      document.getElementById('revTopicInput').value = '';
      document.getElementById('revDateInput').value = todayStr();
      document.getElementById('revCorrectInput').value = '';
      document.getElementById('revTotalInput').value = '';
      openSheet('revSheet');
    }

    function openSettingsSheet() {
      document.getElementById('amoledToggle').checked = state.amoled;
      document.getElementById('modeFullBtn').classList.toggle('btn-primary', state.mode === 'full');
      document.getElementById('modeWorkBtn').classList.toggle('btn-primary', state.mode === 'working');
      openSheet('settingsSheet');
    }

    document.querySelectorAll('.nav-btn').forEach(btn => btn.addEventListener('click', () => switchTab(btn.dataset.tab)));
    document.getElementById('sheetBackdrop').addEventListener('click', closeSheets);
    document.querySelectorAll('[data-close-sheet]').forEach(b => b.addEventListener('click', closeSheets));

    document.getElementById('editExamBtn').addEventListener('click', openExamSheet);
    document.getElementById('settingsEditExamBtn').addEventListener('click', openExamSheet);
    document.getElementById('openSettingsBtn').addEventListener('click', openSettingsSheet);
    document.getElementById('modePill').addEventListener('click', () => {
      state.mode = state.mode === 'full' ? 'working' : 'full';
      saveState();
      renderAll();
      showToast(`Switched to ${state.mode === 'full' ? 'Full-Time' : 'Working'} mode`);
    });

    document.getElementById('fabBtn').addEventListener('click', () => {
      if (activeTab === 'subjects') openSubjectSheet();
      else if (activeTab === 'planner') {
        document.getElementById('taskLabelInput').value = '';
        document.getElementById('taskSubInput').value = '';
        openSheet('taskSheet');
      } else openRevSheet();
    });

    document.getElementById('addMsBtn').addEventListener('click', () => {
      const name = document.getElementById('msNameInput').value.trim();
      const date = document.getElementById('msDateInput').value;
      if (!name || !parseLocalDate(date)) return showToast('Enter milestone name & date');
      draftMilestones.push({ id: uid(), name, date });
      document.getElementById('msNameInput').value = '';
      document.getElementById('msDateInput').value = '';
      renderMsEditor();
    });
    document.getElementById('msListEditor').addEventListener('click', e => {
      const btn = e.target.closest('[data-ms-del]');
      if (!btn) return;
      draftMilestones = draftMilestones.filter(m => m.id !== btn.dataset.msDel);
      renderMsEditor();
    });
    document.getElementById('saveExamBtn').addEventListener('click', () => {
      const name = document.getElementById('examNameInput').value.trim() || 'UPSC Exam';
      const date = document.getElementById('examDateInput').value;
      const startDate = document.getElementById('examStartInput').value || todayStr();
      if (!parseLocalDate(date)) return showToast('Select a valid target exam date');
      state.exam = {
        name,
        date,
        startDate,
        showClock: document.getElementById('examShowClockToggle').checked,
        milestones: draftMilestones.sort((a, b) => a.date.localeCompare(b.date))
      };
      saveState();
      renderExamTimer();
      closeSheets();
      showToast('Exam countdown updated');
    });

    document.getElementById('paperFilters').addEventListener('click', e => {
      const btn = e.target.closest('[data-paper]');
      if (!btn) return;
      activePaper = btn.dataset.paper;
      renderSubjects();
    });
    document.getElementById('subjectsList').addEventListener('click', e => {
      const inc = e.target.closest('[data-sub-inc]');
      const dec = e.target.closest('[data-sub-dec]');
      const edit = e.target.closest('[data-sub-edit]');
      const del = e.target.closest('[data-sub-del]');
      if (inc) {
        const s = state.subjects.find(x => x.id === inc.dataset.subInc);
        if (s && s.completed < s.target) { s.completed++; saveState(); renderAll(); }
        else if (s) showToast('Target already reached!');
      } else if (dec) {
        const s = state.subjects.find(x => x.id === dec.dataset.subDec);
        if (s && s.completed > 0) { s.completed--; saveState(); renderAll(); }
      } else if (edit) {
        openSubjectSheet(edit.dataset.subEdit);
      } else if (del) {
        const s = state.subjects.find(x => x.id === del.dataset.subDel);
        if (s && confirm(`Delete "${s.name}"?`)) {
          state.subjects = state.subjects.filter(x => x.id !== s.id);
          saveState(); renderAll(); showToast('Subject removed');
        }
      }
    });
    document.getElementById('saveSubjectBtn').addEventListener('click', () => {
      const id = document.getElementById('subEditId').value;
      const name = document.getElementById('subNameInput').value.trim();
      const paper = document.getElementById('subPaperInput').value;
      const color = document.getElementById('subColorInput').value;
      const target = Math.max(1, parseInt(document.getElementById('subTargetInput').value, 10) || 1);
      const completed = Math.max(0, Math.min(target, parseInt(document.getElementById('subDoneInput').value, 10) || 0));
      if (!name) return showToast('Enter a subject name');
      if (id) {
        const s = state.subjects.find(x => x.id === id);
        if (s) Object.assign(s, { name, paper, color, target, completed });
      } else {
        state.subjects.push({ id: uid(), name, paper, color, target, completed });
      }
      saveState(); renderAll(); closeSheets(); showToast(id ? 'Subject updated' : 'Subject added');
    });

    document.getElementById('segChecklist').addEventListener('click', () => { plannerView = 'checklist'; renderPlanner(); });
    document.getElementById('segTimetable').addEventListener('click', () => { plannerView = 'timetable'; renderPlanner(); });
    document.getElementById('resetDailyBtn').addEventListener('click', () => {
      state.checklist.forEach(c => { if (!c.cat.toLowerCase().includes('weekly')) c.checked = false; });
      saveState(); renderAll(); showToast('Daily checklist reset');
    });
    document.getElementById('resetWeeklyBtn').addEventListener('click', () => {
      state.checklist.forEach(c => { if (c.cat.toLowerCase().includes('weekly')) c.checked = false; });
      saveState(); renderAll(); showToast('Weekly milestones reset');
    });
    document.getElementById('checklistContainer').addEventListener('click', e => {
      const del = e.target.closest('[data-chk-del]');
      if (del) {
        e.stopPropagation();
        state.checklist = state.checklist.filter(c => c.id !== del.dataset.chkDel);
        saveState(); renderAll(); return;
      }
      const row = e.target.closest('[data-chk-toggle]');
      if (row) {
        const item = state.checklist.find(c => c.id === row.dataset.chkToggle);
        if (item) { item.checked = !item.checked; saveState(); renderAll(); }
      }
    });
    document.getElementById('saveTaskBtn').addEventListener('click', () => {
      const label = document.getElementById('taskLabelInput').value.trim();
      const sub = document.getElementById('taskSubInput').value.trim();
      const cat = document.getElementById('taskCatInput').value;
      if (!label) return showToast('Enter a task title');
      state.checklist.push({ id: uid(), label, sub, cat, checked: false });
      saveState(); renderAll(); closeSheets(); showToast('Task added');
    });

    document.getElementById('saveRevBtn').addEventListener('click', () => {
      const subject = document.getElementById('revSubjectSelect').value;
      const topic = document.getElementById('revTopicInput').value.trim();
      const date = document.getElementById('revDateInput').value || todayStr();
      const correctRaw = document.getElementById('revCorrectInput').value;
      const totalRaw = document.getElementById('revTotalInput').value;
      if (!topic) return showToast('Enter a topic name');
      state.revisions.unshift({
        id: uid(), subject, topic, date, r1: false, r2: false, r3: false,
        correct: correctRaw === '' ? '' : Math.max(0, Number(correctRaw)),
        total: totalRaw === '' ? '' : Math.max(0, Number(totalRaw))
      });
      saveState(); renderRevisions(); closeSheets(); showToast('Topic logged for 1-3-7 cycle');
    });
    document.getElementById('revisionsList').addEventListener('click', e => {
      const del = e.target.closest('[data-rev-del]');
      if (del) {
        state.revisions = state.revisions.filter(r => r.id !== del.dataset.revDel);
        saveState(); renderRevisions(); showToast('Topic removed'); return;
      }
      const tog = e.target.closest('[data-rev-toggle]');
      if (tog) {
        const [id, key] = tog.dataset.revToggle.split(':');
        const r = state.revisions.find(x => x.id === id);
        if (r) { r[key] = !r[key]; saveState(); renderRevisions(); }
      }
    });
    document.getElementById('revisionsList').addEventListener('change', e => {
      const inp = e.target.closest('[data-mcq]');
      if (!inp) return;
      const [id, field] = inp.dataset.mcq.split(':');
      const r = state.revisions.find(x => x.id === id);
      if (r) {
        r[field] = inp.value === '' ? '' : Math.max(0, Number(inp.value));
        saveState(); renderRevisions();
      }
    });

    document.getElementById('amoledToggle').addEventListener('change', e => {
      state.amoled = e.target.checked;
      saveState(); applyTheme();
    });
    document.getElementById('modeFullBtn').addEventListener('click', () => {
      state.mode = 'full'; saveState(); renderAll(); openSettingsSheet();
    });
    document.getElementById('modeWorkBtn').addEventListener('click', () => {
      state.mode = 'working'; saveState(); renderAll(); openSettingsSheet();
    });
    document.getElementById('exportJsonBtn').addEventListener('click', () => {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `upsc-tracker-backup-${todayStr()}.json`;
      a.click();
      URL.revokeObjectURL(a.href);
      showToast('Backup exported');
    });
    document.getElementById('importJsonInput').addEventListener('change', e => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          state = normalizeState(JSON.parse(reader.result));
          saveState(); renderAll(); closeSheets(); showToast('Backup imported!');
        } catch {
          showToast('Invalid JSON backup file');
        }
      };
      reader.readAsText(file);
      e.target.value = '';
    });
    document.getElementById('resetAllBtn').addEventListener('click', () => {
      if (!confirm('Reset all subjects, checklist, revision log, and exam countdown?')) return;
      state = defaultState();
      saveState(); renderAll(); closeSheets(); showToast('All data reset');
    });

    renderAll();
    setInterval(renderExamTimer, 1000);
  </script>
</body>
</html>