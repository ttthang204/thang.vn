<div id="app-root"></div>
<style>
  #app-root {
    --bg: #10151c;
    --panel: #1a222b;
    --panel-light: #212b36;
    --panel-border: #2b3642;
    --brass: #c9a24b;
    --brass-bright: #e0be6b;
    --teal: #4f8c7a;
    --teal-bright: #67ab97;
    --dustblue: #6c87a6;
    --dustblue-bright: #8ba6c4;
    --terracotta: #b5654a;
    --terracotta-bright: #cf8368;
    --text: #ece7da;
    --text-muted: #8e97a3;
    --font-display: Georgia, 'Iowan Old Style', 'Palatino Linotype', serif;
    --font-body: -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    --font-mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;

    background: var(--bg); color: var(--text); font-family: var(--font-body);
    border-radius: 14px; padding: 24px; box-sizing: border-box; min-height: 100%;
  }
  #app-root * { box-sizing: border-box; }
  #app-root button { font-family: var(--font-body); }

  .header { display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 10px;
    border-bottom: 1px solid var(--panel-border); padding-bottom: 14px; margin-bottom: 18px; }
  .header h1 { font-family: var(--font-display); font-size: 21px; color: var(--brass-bright); margin: 0; }
  .header .date { font-size: 12px; color: var(--text-muted); font-family: var(--font-mono); margin-top: 2px; }
  .notif-btn { font-size: 12px; background: var(--panel); border: 1px solid var(--panel-border); color: var(--text-muted);
    padding: 7px 12px; border-radius: 20px; cursor: pointer; }
  .notif-btn.on { border-color: var(--teal); color: var(--teal-bright); }

  .brief { background: radial-gradient(ellipse at 50% 0%, #1e2731 0%, var(--panel) 75%); border: 1px solid var(--panel-border);
    border-radius: 12px; padding: 16px 18px; margin-bottom: 18px; }
  .brief-title { font-family: var(--font-display); font-size: 14px; color: var(--brass-bright); margin: 0 0 10px; }
  .brief-row { display: flex; gap: 8px; align-items: center; font-size: 13px; padding: 5px 0; border-bottom: 1px solid rgba(255,255,255,0.04); flex-wrap: wrap; }
  .brief-row:last-child { border-bottom: none; }
  .brief-empty { font-size: 12px; color: var(--text-muted); font-style: italic; }
  .brief-sub { font-size: 11px; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.08em; margin: 12px 0 6px; }

  .toolbar { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 14px; }
  .view-switch { display: flex; gap: 4px; background: var(--panel); border: 1px solid var(--panel-border); border-radius: 8px; padding: 3px; }
  .view-switch button { background: none; border: none; color: var(--text-muted); padding: 6px 14px; border-radius: 6px; cursor: pointer; font-size: 13px; }
  .view-switch button.active { background: var(--panel-light); color: var(--brass-bright); }
  .nav-controls { display: flex; align-items: center; gap: 8px; }
  .nav-controls button { background: var(--panel); border: 1px solid var(--panel-border); color: var(--text); width: 30px; height: 30px; border-radius: 6px; cursor: pointer; }
  .nav-controls .label { font-size: 13px; font-family: var(--font-mono); min-width: 130px; text-align: center; }
  .company-filter { display: flex; gap: 6px; }
  .company-filter button { font-size: 12px; padding: 6px 12px; border-radius: 20px; border: 1px solid var(--panel-border); background: var(--panel); color: var(--text-muted); cursor: pointer; }
  .company-filter button.active[data-c="yeshome"] { border-color: var(--teal); color: var(--teal-bright); }
  .company-filter button.active[data-c="happyhome"] { border-color: var(--brass); color: var(--brass-bright); }
  .company-filter button.active[data-c="khac"] { border-color: var(--dustblue); color: var(--dustblue-bright); }
  .company-filter button.active[data-c="all"] { border-color: var(--text-muted); color: var(--text); }
  .add-btn { background: var(--brass); color: #1a1409; border: none; padding: 8px 16px; border-radius: 8px; font-weight: 700; cursor: pointer; font-size: 13px; }

  .form-panel { background: var(--panel); border: 1px solid var(--brass); border-radius: 12px; padding: 16px; margin-bottom: 16px; display: none; }
  .form-panel.open { display: block; }
  .form-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; }
  .form-grid.full { grid-template-columns: 1fr; }
  .form-grid.three { grid-template-columns: repeat(3, 1fr); }
  .form-field { display: flex; flex-direction: column; gap: 4px; }
  .form-field label { font-size: 11px; color: var(--text-muted); }
  .form-field input, .form-field select { background: var(--panel-light); border: 1px solid var(--panel-border); color: var(--text);
    padding: 8px 10px; border-radius: 6px; font-size: 13px; }
  .form-checks { display: flex; gap: 16px; margin-top: 8px; }
  .form-checks label { font-size: 12px; display: flex; align-items: center; gap: 6px; color: var(--text-muted); }
  .form-hint { font-size: 11px; color: var(--text-muted); margin-top: 4px; }
  .form-actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: 14px; }
  .form-actions button { padding: 8px 16px; border-radius: 7px; cursor: pointer; font-size: 13px; border: none; }
  .btn-save { background: var(--teal); color: #08211a; font-weight: 700; }
  .btn-cancel { background: transparent; color: var(--text-muted); border: 1px solid var(--panel-border) !important; }

  .item-card { display: flex; align-items: flex-start; gap: 10px; background: var(--panel); border: 1px solid var(--panel-border);
    border-radius: 10px; padding: 10px 12px; margin-bottom: 8px; }
  .item-card.done { opacity: 0.5; }
  .item-status { width: 20px; height: 20px; border-radius: 5px; border: 1.5px solid var(--text-muted); cursor: pointer; flex-shrink: 0;
    display: flex; align-items: center; justify-content: center; font-size: 11px; margin-top: 2px; }
  .item-status.doing { border-color: var(--brass); color: var(--brass-bright); }
  .item-status.done { border-color: var(--teal); background: var(--teal); color: #08211a; }
  .item-status.event { border-radius: 50%; border-color: var(--dustblue); }
  .item-body { flex: 1; min-width: 0; }
  .item-title { font-size: 14px; }
  .item-title.done { text-decoration: line-through; }
  .item-meta { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 5px; }
  .tag { font-size: 10px; padding: 2px 8px; border-radius: 12px; font-family: var(--font-mono); }
  .tag-company-yeshome { background: rgba(79,140,122,0.18); color: var(--teal-bright); }
  .tag-company-happyhome { background: rgba(201,162,75,0.18); color: var(--brass-bright); }
  .tag-company-khac { background: rgba(108,135,166,0.18); color: var(--dustblue-bright); }
  .tag-priority-both { background: rgba(181,101,74,0.22); color: var(--terracotta-bright); }
  .tag-priority-important { background: rgba(201,162,75,0.15); color: var(--brass-bright); }
  .tag-priority-urgent { background: rgba(108,135,166,0.15); color: var(--dustblue-bright); }
  .tag-time { background: var(--panel-light); color: var(--text-muted); }
  .tag-recur { background: rgba(236,231,218,0.08); color: var(--text); }
  .item-actions { display: flex; gap: 6px; align-items: center; }
  .item-actions button { background: none; border: none; color: var(--text-muted); cursor: pointer; font-size: 13px; padding: 3px 5px; }
  .item-actions button:hover { color: var(--brass-bright); }

  .item-desc { font-size: 12px; color: var(--text-muted); margin-top: 6px; white-space: pre-wrap; line-height: 1.5; }
  .subtasks-block { margin-top: 10px; border-top: 1px dashed var(--panel-border); padding-top: 8px; }
  .subtasks-summary { font-size: 11px; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 6px; }
  .subtask-row { display: flex; align-items: flex-start; gap: 8px; padding: 4px 0; }
  .subtask-status { width: 16px; height: 16px; border: 1.5px solid var(--text-muted); border-radius: 4px; cursor: pointer; flex-shrink: 0;
    display: flex; align-items: center; justify-content: center; font-size: 10px; margin-top: 2px; color: var(--brass-bright); }
  .subtask-status.doing { border-color: var(--brass); }
  .subtask-status.done { border-color: var(--teal); background: var(--teal); color: #08211a; }
  .subtask-body { flex: 1; min-width: 0; }
  .subtask-title { font-size: 12.5px; cursor: pointer; }
  .subtask-title.done { text-decoration: line-through; color: var(--text-muted); }
  .subtask-desc-wrap { margin-top: 4px; }
  .subtask-desc { width: 100%; min-height: 44px; background: var(--panel-light); border: 1px solid var(--panel-border); color: var(--text);
    border-radius: 6px; padding: 6px 8px; font-size: 12px; font-family: var(--font-body); resize: vertical; }
  .subtask-del { background: none; border: none; color: var(--text-muted); cursor: pointer; font-size: 13px; flex-shrink: 0; }
  .subtask-del:hover { color: var(--terracotta-bright); }
  .subtask-add-row { margin-top: 4px; }
  .subtask-add-row input { width: 100%; background: var(--panel-light); border: 1px dashed var(--panel-border); color: var(--text);
    padding: 6px 9px; border-radius: 6px; font-size: 12.5px; }

  .day-col { margin-bottom: 18px; }
  .day-col-header { font-size: 12px; font-family: var(--font-mono); color: var(--text-muted); margin-bottom: 6px; padding-left: 2px; }
  .day-col-header.today { color: var(--brass-bright); }
  .empty-day { font-size: 12px; color: var(--text-muted); font-style: italic; padding: 4px 2px 10px; }

  .month-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 4px; }
  .month-dow { font-size: 10px; color: var(--text-muted); text-align: center; padding-bottom: 4px; font-family: var(--font-mono); }
  .month-cell { background: var(--panel); border: 1px solid var(--panel-border); border-radius: 8px; min-height: 64px; padding: 6px; cursor: pointer; }
  .month-cell.other-month { opacity: 0.3; }
  .month-cell.today { border-color: var(--brass); }
  .month-cell-num { font-size: 11px; font-family: var(--font-mono); color: var(--text-muted); }
  .month-dots { display: flex; flex-wrap: wrap; gap: 3px; margin-top: 5px; }
  .month-dot { width: 6px; height: 6px; border-radius: 50%; }

  .export-bar { display: flex; justify-content: flex-end; margin-bottom: 12px; }
  .export-bar button { background: var(--panel); border: 1px solid var(--dustblue); color: var(--dustblue-bright);
    font-size: 12px; padding: 7px 14px; border-radius: 20px; cursor: pointer; }

  .alarm-modal { position: fixed; inset: 0; background: rgba(0,0,0,0.6); display: flex; align-items: center; justify-content: center; z-index: 999; }
  .alarm-box { background: var(--panel); border: 2px solid var(--terracotta); border-radius: 14px; padding: 24px 28px; text-align: center; max-width: 320px; }
  .alarm-box .bell { font-size: 28px; margin-bottom: 8px; }
  .alarm-box .title { font-family: var(--font-display); font-size: 16px; color: var(--text); margin-bottom: 6px; }
  .alarm-box .sub { font-size: 12px; color: var(--text-muted); margin-bottom: 16px; }
  .alarm-box button { background: var(--terracotta); color: #1a0e09; border: none; padding: 9px 20px; border-radius: 8px; cursor: pointer; font-weight: 700; }

  .loading { text-align: center; padding: 60px 0; color: var(--text-muted); font-family: var(--font-mono); }
</style>

<script>
(function () {
  const COMPANIES = {
    yeshome: { label: 'Yes Home', short: 'YH' },
    happyhome: { label: 'Happy Home', short: 'HH' },
    khac: { label: 'Khác / Học tập', short: 'K' }
  };
  const RECUR_LABEL = { none: '', weekly: 'Hàng tuần', monthly: 'Hàng tháng', yearly: 'Hàng năm' };
  const STORAGE_KEY = 'work-manager-state';
  const root = document.getElementById('app-root');

  let state = { items: [], notifOn: false };
  let view = 'day';
  let cursorDate = new Date();
  let companyFilter = 'all';
  let formOpen = false;
  let editingId = null;
  let alarmTimer = null;

  function pad(n) { return n.toString().padStart(2, '0'); }
  function ymd(d) { return d.getFullYear() + '-' + pad(d.getMonth() + 1) + '-' + pad(d.getDate()); }
  function parseYmd(s) { const [y, m, d] = s.split('-').map(Number); return new Date(y, m - 1, d); }
  function todayYmd() { return ymd(new Date()); }
  function addDays(d, n) { const r = new Date(d); r.setDate(r.getDate() + n); return r; }
  function daysBetween(d1, d2) { const a = new Date(d1); a.setHours(0,0,0,0); const b = new Date(d2); b.setHours(0,0,0,0); return Math.round((b - a) / 86400000); }
  function daysInMonth(y, m) { return new Date(y, m + 1, 0).getDate(); }
  function startOfWeek(d) { const r = new Date(d); const day = r.getDay(); const diff = (day === 0 ? -6 : 1 - day); return addDays(r, diff); }
  const DOW = ['CN','T2','T3','T4','T5','T6','T7'];
  const MONTHS = ['Th1','Th2','Th3','Th4','Th5','Th6','Th7','Th8','Th9','Th10','Th11','Th12'];

  async function loadState() {
    try {
      const res = await window.storage.get(STORAGE_KEY, false);
      if (res && res.value) state = Object.assign({ items: [], notifOn: false }, JSON.parse(res.value));
    } catch (e) {}
    render();
    startAlarmChecker();
  }
  async function saveState() {
    try { await window.storage.set(STORAGE_KEY, JSON.stringify(state), false); } catch (e) { console.error(e); }
  }

  function genId() { return Date.now().toString(36) + Math.random().toString(36).slice(2, 6); }
  function cycleVal(s) { return (!s || s === 'todo') ? 'doing' : (s === 'doing' ? 'done' : 'todo'); }

  function priorityTag(item) {
    if (item.important && item.urgent) return { cls: 'tag-priority-both', label: 'Quan trọng + Khẩn cấp' };
    if (item.important) return { cls: 'tag-priority-important', label: 'Quan trọng' };
    if (item.urgent) return { cls: 'tag-priority-urgent', label: 'Khẩn cấp' };
    return null;
  }

  // ---------- recurrence engine ----------
  function occursOnDate(item, d) {
    const anchor = parseYmd(item.date);
    if (d < anchor) return false;
    if (item.recurrenceEnd && d > parseYmd(item.recurrenceEnd)) return false;
    const r = item.recurrence || 'none';
    if (r === 'none') return ymd(d) === item.date;
    if (r === 'weekly') return d.getDay() === anchor.getDay();
    if (r === 'monthly') {
      const targetDay = Math.min(anchor.getDate(), daysInMonth(d.getFullYear(), d.getMonth()));
      return d.getDate() === targetDay;
    }
    if (r === 'yearly') return d.getDate() === anchor.getDate() && d.getMonth() === anchor.getMonth();
    return false;
  }

  function occurrenceStatus(item, occKey) {
    if (!item.recurrence || item.recurrence === 'none') return item.status;
    return (item.completions && item.completions[occKey]) || 'todo';
  }

  function itemsForDate(d) {
    const key = ymd(d);
    const out = [];
    state.items.forEach(it => {
      if (companyFilter !== 'all' && it.company !== companyFilter) return;
      const isRecurring = it.recurrence && it.recurrence !== 'none';
      if (isRecurring) {
        if (!occursOnDate(it, d)) return;
        if ((it.skipped || []).includes(key)) return;
      } else {
        if (it.date !== key) return;
      }
      const status = occurrenceStatus(it, key);
      let dDate = it.deadlineDate, dTime = it.deadlineTime;
      if (isRecurring && it.deadlineDate) {
        const diff = daysBetween(parseYmd(it.date), parseYmd(it.deadlineDate));
        dDate = ymd(addDays(d, diff));
      }
      out.push(Object.assign({}, it, {
        date: key, deadlineDate: dDate, deadlineTime: dTime, status,
        id: isRecurring ? (it.id + '::' + key) : it.id,
        _baseId: it.id, _occKey: key
      }));
    });
    return out.sort((a, b) => (a.time || '99:99').localeCompare(b.time || '99:99'));
  }

  // due-date occurrences for a task within [rangeStart, rangeEnd] (uses deadline if set, else start date)
  function taskDueOccurrences(item, rangeStart, rangeEnd) {
    const results = [];
    const effDeadline = item.deadlineDate || item.date;
    const dayDiff = daysBetween(parseYmd(item.date), parseYmd(effDeadline));
    const isRecurring = item.recurrence && item.recurrence !== 'none';
    if (!isRecurring) {
      const due = parseYmd(effDeadline);
      if (due >= rangeStart && due <= rangeEnd) results.push({ due, occKey: item.date });
      return results;
    }
    let cursor = addDays(rangeStart, -dayDiff);
    const anchor = parseYmd(item.date);
    if (cursor < anchor) cursor = new Date(anchor);
    const scanEnd = addDays(rangeEnd, -dayDiff);
    let guard = 0;
    while (cursor <= scanEnd && guard < 800) {
      if (occursOnDate(item, cursor)) {
        const occKey = ymd(cursor);
        if (!(item.skipped || []).includes(occKey)) {
          const due = addDays(cursor, dayDiff);
          if (due >= rangeStart && due <= rangeEnd) results.push({ due, occKey });
        }
      }
      cursor = addDays(cursor, 1);
      guard++;
    }
    return results;
  }

  function allOccurrencesInRange(rangeStart, rangeEnd) {
    const out = [];
    state.items.forEach(it => {
      if (it.type === 'event') {
        const isRecurring = it.recurrence && it.recurrence !== 'none';
        if (!isRecurring) {
          const d = parseYmd(it.date);
          if (d >= rangeStart && d <= rangeEnd) out.push({ item: it, date: it.date, time: it.time, occKey: it.date });
        } else {
          let cursor = new Date(Math.max(rangeStart, parseYmd(it.date)));
          let guard = 0;
          while (cursor <= rangeEnd && guard < 800) {
            if (occursOnDate(it, cursor)) {
              const occKey = ymd(cursor);
              if (!(it.skipped || []).includes(occKey)) out.push({ item: it, date: occKey, time: it.time, occKey });
            }
            cursor = addDays(cursor, 1); guard++;
          }
        }
      } else {
        const occs = taskDueOccurrences(it, rangeStart, rangeEnd);
        occs.forEach(o => {
          const status = occurrenceStatus(it, o.occKey);
          if (status !== 'done') out.push({ item: it, date: ymd(o.due), time: it.deadlineTime || it.time, occKey: o.occKey });
        });
      }
    });
    out.sort((a, b) => a.date.localeCompare(b.date) || (a.time || '').localeCompare(b.time || ''));
    return out;
  }

  function upcomingImportant(days) {
    const today = new Date(); today.setHours(0, 0, 0, 0);
    const rangeStart = addDays(today, 1), rangeEnd = addDays(today, days);
    const occs = allOccurrencesInRange(rangeStart, rangeEnd);
    return occs.filter(o => o.item.important || o.item.urgent);
  }

  // ---------- rendering ----------
  function render() {
    root.innerHTML = `
      <div class="header">
        <div>
          <h1>Quản lý công việc &amp; lịch</h1>
          <div class="date">${formatFullDate(new Date())}</div>
        </div>
        <button class="notif-btn ${state.notifOn ? 'on' : ''}" id="btn-notif">${state.notifOn ? '🔔 Thông báo: Bật' : '🔕 Bật thông báo trình duyệt'}</button>
      </div>

      <div class="brief">
        <div class="brief-title">Hôm nay — ${formatFullDate(new Date())}</div>
        ${renderBriefToday()}
        <div class="brief-sub">Quan trọng sắp tới (7 ngày)</div>
        ${renderBriefUpcoming()}
      </div>

      <div class="export-bar">
        <button id="btn-export-all">Xuất tất cả sắp tới ra lịch iPhone (.ics)</button>
      </div>

      <div class="toolbar">
        <div class="view-switch">
          <button data-v="day" class="${view==='day'?'active':''}">Ngày</button>
          <button data-v="week" class="${view==='week'?'active':''}">Tuần</button>
          <button data-v="month" class="${view==='month'?'active':''}">Tháng</button>
        </div>
        <div class="nav-controls">
          <button id="nav-prev">‹</button>
          <div class="label">${navLabel()}</div>
          <button id="nav-next">›</button>
          <button id="nav-today" style="width:auto;padding:0 10px;font-size:12px;">Hôm nay</button>
        </div>
        <div class="company-filter">
          ${['all','yeshome','happyhome','khac'].map(c => `<button data-c="${c}" class="${companyFilter===c?'active':''}">${c==='all'?'Tất cả':COMPANIES[c].label}</button>`).join('')}
        </div>
        <button class="add-btn" id="btn-add">+ Thêm mục</button>
      </div>

      <div class="form-panel ${formOpen ? 'open' : ''}" id="form-panel"></div>

      <div id="view-body"></div>
    `;

    bindHeaderEvents();
    if (formOpen) renderForm();
    renderViewBody();
  }

  function formatFullDate(d) {
    const days = ['Chủ Nhật','Thứ Hai','Thứ Ba','Thứ Tư','Thứ Năm','Thứ Sáu','Thứ Bảy'];
    return days[d.getDay()] + ', ' + pad(d.getDate()) + '/' + pad(d.getMonth()+1) + '/' + d.getFullYear();
  }

  function renderBriefToday() {
    const items = itemsForDate(new Date());
    if (items.length === 0) return '<div class="brief-empty">Không có việc nào hôm nay.</div>';
    return items.map(it => `
      <div class="brief-row">
        <span class="tag tag-time">${it.time || (it.type==='task' ? 'cả ngày' : '')}</span>
        <span>${escapeHtml(it.title)}</span>
        <span class="tag tag-company-${it.company}">${COMPANIES[it.company].short}</span>
        ${it.recurrence && it.recurrence!=='none' ? `<span class="tag tag-recur">↻ ${RECUR_LABEL[it.recurrence]}</span>` : ''}
        ${it.status === 'done' ? '<span class="tag tag-priority-important">Xong</span>' : ''}
      </div>
    `).join('');
  }
  function renderBriefUpcoming() {
    const occs = upcomingImportant(7);
    if (occs.length === 0) return '<div class="brief-empty">Không có việc quan trọng nào sắp tới.</div>';
    return occs.map(o => {
      const it = o.item;
      const d = parseYmd(o.date);
      const p = priorityTag(it);
      return `<div class="brief-row">
        <span class="tag tag-time">${pad(d.getDate())}/${pad(d.getMonth()+1)}</span>
        <span>${escapeHtml(it.title)}</span>
        <span class="tag tag-company-${it.company}">${COMPANIES[it.company].short}</span>
        ${p ? `<span class="tag ${p.cls}">${p.label}</span>` : ''}
      </div>`;
    }).join('');
  }

  function navLabel() {
    if (view === 'day') return formatFullDate(cursorDate);
    if (view === 'week') {
      const s = startOfWeek(cursorDate), e = addDays(s, 6);
      return pad(s.getDate())+'/'+pad(s.getMonth()+1)+' - '+pad(e.getDate())+'/'+pad(e.getMonth()+1)+'/'+e.getFullYear();
    }
    return MONTHS[cursorDate.getMonth()] + ' ' + cursorDate.getFullYear();
  }

  function bindHeaderEvents() {
    root.querySelector('#btn-notif').onclick = requestNotifPermission;
    root.querySelector('#btn-export-all').onclick = exportAllIcs;
    root.querySelectorAll('.view-switch button').forEach(b => b.onclick = () => { view = b.dataset.v; render(); });
    root.querySelector('#nav-prev').onclick = () => { navigate(-1); };
    root.querySelector('#nav-next').onclick = () => { navigate(1); };
    root.querySelector('#nav-today').onclick = () => { cursorDate = new Date(); render(); };
    root.querySelectorAll('.company-filter button').forEach(b => b.onclick = () => { companyFilter = b.dataset.c; render(); });
    root.querySelector('#btn-add').onclick = () => { editingId = null; formOpen = true; render(); };
  }

  function navigate(dir) {
    if (view === 'day') cursorDate = addDays(cursorDate, dir);
    else if (view === 'week') cursorDate = addDays(cursorDate, dir * 7);
    else cursorDate = new Date(cursorDate.getFullYear(), cursorDate.getMonth() + dir, 1);
    render();
  }

  function renderViewBody() {
    const el = root.querySelector('#view-body');
    if (view === 'day') el.innerHTML = renderDayList(cursorDate);
    else if (view === 'week') el.innerHTML = renderWeek();
    else el.innerHTML = renderMonth();
    bindItemEvents();
    if (view === 'month') bindMonthCellEvents();
  }

  function renderDayList(d) {
    const items = itemsForDate(d);
    if (items.length === 0) return '<div class="empty-day">Không có mục nào.</div>';
    return items.map(renderItemCard).join('');
  }

  function renderWeek() {
    const s = startOfWeek(cursorDate);
    let html = '';
    for (let i = 0; i < 7; i++) {
      const d = addDays(s, i);
      const isToday = ymd(d) === todayYmd();
      html += `<div class="day-col">
        <div class="day-col-header ${isToday?'today':''}">${DOW[d.getDay()]} · ${pad(d.getDate())}/${pad(d.getMonth()+1)}</div>
        ${renderDayList(d)}
      </div>`;
    }
    return html;
  }

  function renderMonth() {
    const y = cursorDate.getFullYear(), m = cursorDate.getMonth();
    const first = new Date(y, m, 1);
    const gridStart = startOfWeek(first);
    let html = '<div class="month-grid">';
    DOW.forEach(d => html += `<div class="month-dow">${d}</div>`);
    for (let i = 0; i < 42; i++) {
      const d = addDays(gridStart, i);
      const inMonth = d.getMonth() === m;
      const isToday = ymd(d) === todayYmd();
      const items = itemsForDate(d);
      const dots = items.slice(0, 6).map(it => `<div class="month-dot" style="background:${companyColor(it.company)}"></div>`).join('');
      html += `<div class="month-cell ${inMonth?'':'other-month'} ${isToday?'today':''}" data-date="${ymd(d)}">
        <div class="month-cell-num">${d.getDate()}</div>
        <div class="month-dots">${dots}</div>
      </div>`;
    }
    html += '</div>';
    return html;
  }
  function companyColor(c) { return c === 'yeshome' ? 'var(--teal)' : c === 'happyhome' ? 'var(--brass)' : 'var(--dustblue)'; }
  function bindMonthCellEvents() {
    root.querySelectorAll('.month-cell').forEach(cell => cell.onclick = () => { cursorDate = parseYmd(cell.dataset.date); view = 'day'; render(); });
  }

  function renderItemCard(it) {
    const p = priorityTag(it);
    const isEvent = it.type === 'event';
    const done = it.status === 'done';
    let statusIcon = '';
    if (!isEvent) statusIcon = it.status === 'doing' ? '◐' : it.status === 'done' ? '✓' : '';
    const isRecurring = it.recurrence && it.recurrence !== 'none';
    const baseId = it._baseId || it.id;
    const subtasks = it.subtasks || [];
    return `<div class="item-card ${done?'done':''}">
      <div class="item-status ${isEvent?'event':''} ${it.status||''}" data-id="${it.id}">${statusIcon}</div>
      <div class="item-body">
        <div class="item-title ${done?'done':''}">${escapeHtml(it.title)}</div>
        <div class="item-meta">
          ${it.time ? `<span class="tag tag-time">${it.time}</span>` : ''}
          ${it.deadlineDate ? `<span class="tag tag-time">Hạn: ${pad(parseYmd(it.deadlineDate).getDate())}/${pad(parseYmd(it.deadlineDate).getMonth()+1)}${it.deadlineTime? ' '+it.deadlineTime:''}</span>` : ''}
          <span class="tag tag-company-${it.company}">${COMPANIES[it.company].label}</span>
          ${p ? `<span class="tag ${p.cls}">${p.label}</span>` : ''}
          ${isRecurring ? `<span class="tag tag-recur">↻ ${RECUR_LABEL[it.recurrence]}</span>` : ''}
          ${!isEvent ? `<span class="tag tag-time">${it.status==='done'?'Hoàn thành':it.status==='doing'?'Đang làm':'Chưa bắt đầu'}</span>` : '<span class="tag tag-time">Sự kiện</span>'}
        </div>
        ${it.description ? `<div class="item-desc">${escapeHtml(it.description)}</div>` : ''}
        ${!isEvent ? renderSubtasksBlock(baseId, subtasks) : ''}
      </div>
      <div class="item-actions">
        <button data-ics="${it.id}" title="Xuất ra lịch iPhone">⇩ics</button>
        <button data-editbase="${baseId}" title="Sửa">✎</button>
        <button data-del="${it.id}" title="Xoá">×</button>
      </div>
    </div>`;
  }

  function renderSubtasksBlock(baseId, subtasks) {
    const doneCnt = subtasks.filter(s => s.status === 'done').length;
    return `<div class="subtasks-block">
      ${subtasks.length ? `<div class="subtasks-summary">Công việc con (${doneCnt}/${subtasks.length})</div>` : ''}
      ${subtasks.map(s => renderSubtaskRow(baseId, s)).join('')}
      <div class="subtask-add-row">
        <input type="text" class="subtask-new-input" data-baseid="${baseId}" placeholder="+ Thêm công việc con, nhấn Enter..." />
      </div>
    </div>`;
  }

  function renderSubtaskRow(baseId, s) {
    const done = s.status === 'done';
    let icon = s.status === 'doing' ? '◐' : done ? '✓' : '';
    return `<div class="subtask-row">
      <div class="subtask-status ${s.status||''}" data-baseid="${baseId}" data-subid="${s.id}">${icon}</div>
      <div class="subtask-body">
        <div class="subtask-title ${done?'done':''}" data-baseid="${baseId}" data-subid="${s.id}">${escapeHtml(s.title)}</div>
        <div class="subtask-desc-wrap" id="subdesc-${s.id}" style="display:${s._open ? 'block':'none'};">
          <textarea class="subtask-desc" data-baseid="${baseId}" data-subid="${s.id}" placeholder="Nội dung công việc con...">${escapeHtml(s.description||'')}</textarea>
        </div>
      </div>
      <button class="subtask-del" data-baseid="${baseId}" data-subid="${s.id}">×</button>
    </div>`;
  }

  function bindItemEvents() {
    root.querySelectorAll('.item-status[data-id]').forEach(el => el.onclick = () => cycleStatus(el.dataset.id));
    root.querySelectorAll('[data-editbase]').forEach(el => el.onclick = () => { editingId = el.dataset.editbase; formOpen = true; render(); });
    root.querySelectorAll('[data-del]').forEach(el => el.onclick = () => { deleteItem(el.dataset.del); });
    root.querySelectorAll('[data-ics]').forEach(el => el.onclick = () => exportSingleIcs(el.dataset.ics));

    root.querySelectorAll('.subtask-status[data-subid]').forEach(el => el.onclick = () => toggleSubtaskStatus(el.dataset.baseid, el.dataset.subid));
    root.querySelectorAll('.subtask-title[data-subid]').forEach(el => el.onclick = () => toggleSubtaskDesc(el.dataset.baseid, el.dataset.subid));
    root.querySelectorAll('.subtask-desc[data-subid]').forEach(el => el.onblur = () => saveSubtaskDesc(el.dataset.baseid, el.dataset.subid, el.value));
    root.querySelectorAll('.subtask-del[data-subid]').forEach(el => el.onclick = () => deleteSubtask(el.dataset.baseid, el.dataset.subid));
    root.querySelectorAll('.subtask-new-input').forEach(el => el.onkeydown = (e) => {
      if (e.key === 'Enter') { addSubtask(el.dataset.baseid, el.value.trim()); el.value = ''; }
    });
  }

  function findBase(baseId) { return state.items.find(x => x.id === baseId); }

  function addSubtask(baseId, title) {
    if (!title) return;
    const it = findBase(baseId);
    if (!it) return;
    if (!it.subtasks) it.subtasks = [];
    it.subtasks.push({ id: genId(), title, description: '', status: 'todo' });
    saveState(); render();
  }
  function toggleSubtaskStatus(baseId, subId) {
    const it = findBase(baseId);
    if (!it || !it.subtasks) return;
    const s = it.subtasks.find(x => x.id === subId);
    if (!s) return;
    s.status = cycleVal(s.status);
    saveState(); render();
  }
  function toggleSubtaskDesc(baseId, subId) {
    const it = findBase(baseId);
    if (!it || !it.subtasks) return;
    const s = it.subtasks.find(x => x.id === subId);
    if (!s) return;
    s._open = !s._open;
    render();
  }
  function saveSubtaskDesc(baseId, subId, value) {
    const it = findBase(baseId);
    if (!it || !it.subtasks) return;
    const s = it.subtasks.find(x => x.id === subId);
    if (!s) return;
    s.description = value;
    saveState();
  }
  function deleteSubtask(baseId, subId) {
    const it = findBase(baseId);
    if (!it || !it.subtasks) return;
    it.subtasks = it.subtasks.filter(x => x.id !== subId);
    saveState(); render();
  }

  function splitId(id) {
    const idx = id.indexOf('::');
    if (idx === -1) return { baseId: id, occKey: null };
    return { baseId: id.slice(0, idx), occKey: id.slice(idx + 2) };
  }

  function cycleStatus(id) {
    const { baseId, occKey } = splitId(id);
    const it = state.items.find(x => x.id === baseId);
    if (!it || it.type === 'event') return;
    if (!occKey) {
      it.status = cycleVal(it.status);
    } else {
      if (!it.completions) it.completions = {};
      const next = cycleVal(it.completions[occKey] || 'todo');
      if (next === 'todo') delete it.completions[occKey]; else it.completions[occKey] = next;
    }
    saveState(); render();
  }

  function deleteItem(id) {
    const { baseId, occKey } = splitId(id);
    const it = state.items.find(x => x.id === baseId);
    if (!it) return;
    if (occKey) {
      const wipeAll = confirm('Mục này lặp lại định kỳ.\nOK = Xoá toàn bộ chuỗi lặp lại\nHuỷ = Chỉ bỏ qua lần này (' + occKey + ')');
      if (wipeAll) {
        state.items = state.items.filter(x => x.id !== baseId);
      } else {
        if (!it.skipped) it.skipped = [];
        it.skipped.push(occKey);
      }
    } else {
      state.items = state.items.filter(x => x.id !== baseId);
    }
    saveState(); render();
  }

  // ---------- form ----------
  function renderForm() {
    const panel = root.querySelector('#form-panel');
    const it = editingId ? state.items.find(x => x.id === editingId) : null;
    const type = it ? it.type : 'task';
    const recurrence = it ? (it.recurrence || 'none') : 'none';
    panel.innerHTML = `
      <div class="form-grid">
        <div class="form-field"><label>Loại</label>
          <select id="f-type"><option value="task" ${type==='task'?'selected':''}>Công việc</option><option value="event" ${type==='event'?'selected':''}>Sự kiện / Họp</option></select>
        </div>
        <div class="form-field"><label>Công ty</label>
          <select id="f-company">
            ${Object.keys(COMPANIES).map(c => `<option value="${c}" ${it&&it.company===c?'selected':''}>${COMPANIES[c].label}</option>`).join('')}
          </select>
        </div>
      </div>
      <div class="form-grid full" style="margin-top:10px;">
        <div class="form-field"><label>Tiêu đề</label>
          <input id="f-title" type="text" value="${it ? escapeHtml(it.title) : ''}" placeholder="VD: Họp giao ban chi nhánh Bình Dương" />
        </div>
      </div>
      <div class="form-grid full" style="margin-top:10px;">
        <div class="form-field"><label>Nội dung công việc</label>
          <textarea id="f-desc" rows="3" style="background: var(--panel-light); border: 1px solid var(--panel-border); color: var(--text); padding: 8px 10px; border-radius: 6px; font-size: 13px; font-family: var(--font-body); resize: vertical;" placeholder="Mô tả chi tiết, ghi chú...">${it && it.description ? escapeHtml(it.description) : ''}</textarea>
        </div>
      </div>
      <div class="form-grid" style="margin-top:10px;">
        <div class="form-field"><label>Ngày${recurrence!=='none'?' bắt đầu':''}</label><input id="f-date" type="date" value="${it ? it.date : ymd(cursorDate)}" /></div>
        <div class="form-field"><label>Giờ (tuỳ chọn)</label><input id="f-time" type="time" value="${it && it.time ? it.time : ''}" /></div>
      </div>
      <div class="form-grid" id="deadline-fields" style="margin-top:10px; ${type==='event'?'display:none;':''}">
        <div class="form-field"><label>Hạn chót - ngày</label><input id="f-ddate" type="date" value="${it && it.deadlineDate ? it.deadlineDate : ''}" /></div>
        <div class="form-field"><label>Hạn chót - giờ</label><input id="f-dtime" type="time" value="${it && it.deadlineTime ? it.deadlineTime : ''}" /></div>
      </div>
      <div class="form-grid three" style="margin-top:10px;">
        <div class="form-field"><label>Lặp lại</label>
          <select id="f-recur">
            <option value="none" ${recurrence==='none'?'selected':''}>Không lặp</option>
            <option value="weekly" ${recurrence==='weekly'?'selected':''}>Hàng tuần</option>
            <option value="monthly" ${recurrence==='monthly'?'selected':''}>Hàng tháng</option>
            <option value="yearly" ${recurrence==='yearly'?'selected':''}>Hàng năm</option>
          </select>
        </div>
        <div class="form-field" id="recur-end-wrap" style="grid-column: span 2; ${recurrence==='none'?'display:none;':''}">
          <label>Lặp đến ngày (bỏ trống = không giới hạn)</label>
          <input id="f-recur-end" type="date" value="${it && it.recurrenceEnd ? it.recurrenceEnd : ''}" />
        </div>
      </div>
      <div class="form-hint">Việc lặp lại sẽ tự động xuất hiện ở mỗi kỳ tiếp theo — không cần tạo lại.</div>
      <div class="form-checks">
        <label><input type="checkbox" id="f-important" ${it && it.important ? 'checked' : ''}/> Quan trọng</label>
        <label><input type="checkbox" id="f-urgent" ${it && it.urgent ? 'checked' : ''}/> Khẩn cấp</label>
      </div>
      <div class="form-actions">
        <button class="btn-cancel" id="f-cancel">Huỷ</button>
        <button class="btn-save" id="f-save">${it ? 'Lưu thay đổi' : 'Thêm mục'}</button>
      </div>
    `;
    panel.querySelector('#f-type').onchange = (e) => {
      panel.querySelector('#deadline-fields').style.display = e.target.value === 'event' ? 'none' : 'grid';
    };
    panel.querySelector('#f-recur').onchange = (e) => {
      panel.querySelector('#recur-end-wrap').style.display = e.target.value === 'none' ? 'none' : 'flex';
    };
    panel.querySelector('#f-cancel').onclick = () => { formOpen = false; editingId = null; render(); };
    panel.querySelector('#f-save').onclick = () => saveForm(it);
  }

  function saveForm(existing) {
    const type = root.querySelector('#f-type').value;
    const title = root.querySelector('#f-title').value.trim();
    if (!title) { root.querySelector('#f-title').focus(); return; }
    const description = root.querySelector('#f-desc').value;
    const company = root.querySelector('#f-company').value;
    const date = root.querySelector('#f-date').value || ymd(new Date());
    const time = root.querySelector('#f-time').value || '';
    const deadlineDate = type === 'task' ? (root.querySelector('#f-ddate').value || '') : '';
    const deadlineTime = type === 'task' ? (root.querySelector('#f-dtime').value || '') : '';
    const important = root.querySelector('#f-important').checked;
    const urgent = root.querySelector('#f-urgent').checked;
    const recurrence = root.querySelector('#f-recur').value;
    const recurrenceEnd = recurrence !== 'none' ? (root.querySelector('#f-recur-end').value || '') : '';

    if (existing) {
      Object.assign(existing, { type, title, description, company, date, time, deadlineDate, deadlineTime, important, urgent, recurrence, recurrenceEnd });
      if (recurrence === 'none') { delete existing.completions; delete existing.skipped; }
      if (!existing.subtasks) existing.subtasks = [];
    } else {
      state.items.push({
        id: genId(), type, title, description, company, date, time, deadlineDate, deadlineTime,
        important, urgent, recurrence, recurrenceEnd,
        status: type === 'task' ? 'todo' : undefined,
        completions: {}, skipped: [], notifiedKeys: [], subtasks: []
      });
    }
    formOpen = false; editingId = null;
    saveState(); render();
  }

  function escapeHtml(s) { return (s||'').replace(/[&<>"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c])); }

  // ---------- notifications & alarm ----------
  function requestNotifPermission() {
    if (!('Notification' in window)) { alert('Trình duyệt này không hỗ trợ thông báo.'); return; }
    Notification.requestPermission().then(p => {
      state.notifOn = p === 'granted';
      saveState(); render();
    });
  }

  function beep() {
    try {
      const ctx = new (window.AudioContext || window.webkitAudioContext)();
      [0, 0.25, 0.5].forEach(t => {
        const o = ctx.createOscillator(), g = ctx.createGain();
        o.type = 'sine'; o.frequency.value = 880;
        o.connect(g); g.connect(ctx.destination);
        g.gain.setValueAtTime(0.15, ctx.currentTime + t);
        o.start(ctx.currentTime + t); o.stop(ctx.currentTime + t + 0.18);
      });
    } catch (e) {}
  }

  function showAlarmModal(item) {
    const modal = document.createElement('div');
    modal.className = 'alarm-modal';
    modal.innerHTML = `<div class="alarm-box">
      <div class="bell">⏰</div>
      <div class="title">${escapeHtml(item.title)}</div>
      <div class="sub">${item.type==='event' ? 'Đến giờ sự kiện' : 'Đến hạn công việc'} — ${COMPANIES[item.company].label}</div>
      <button id="alarm-ok">Đã biết</button>
    </div>`;
    document.body.appendChild(modal);
    modal.querySelector('#alarm-ok').onclick = () => modal.remove();
    beep();
    if (state.notifOn && Notification.permission === 'granted') {
      try { new Notification(item.title, { body: COMPANIES[item.company].label }); } catch(e) {}
    }
  }

  function startAlarmChecker() {
    clearInterval(alarmTimer);
    alarmTimer = setInterval(checkAlarms, 20000);
    checkAlarms();
  }
  function checkAlarms() {
    const now = new Date();
    const todayD = new Date(); todayD.setHours(0, 0, 0, 0);
    const nowHM = pad(now.getHours()) + ':' + pad(now.getMinutes());
    const occs = allOccurrencesInRange(todayD, todayD);
    let changed = false;
    occs.forEach(o => {
      if (!o.time || o.time !== nowHM) return;
      const it = o.item;
      if (!it.notifiedKeys) it.notifiedKeys = [];
      const marker = o.date + ' ' + o.time + '|' + o.occKey;
      if (!it.notifiedKeys.includes(marker)) {
        it.notifiedKeys.push(marker);
        changed = true;
        showAlarmModal(it);
      }
    });
    if (changed) saveState();
  }

  // ---------- ICS export ----------
  function icsEscape(s) { return (s || '').replace(/[,;]/g, '\\$&'); }
  function icsDate(dateStr, timeStr) {
    const [y, m, d] = dateStr.split('-');
    const t = timeStr ? timeStr.replace(':', '') + '00' : '090000';
    return y + m + d + 'T' + t;
  }
  function buildVevent(occ) {
    const it = occ.item;
    const dtstart = icsDate(occ.date, occ.time);
    return [
      'BEGIN:VEVENT',
      'UID:' + it.id + '-' + occ.occKey + '@quanlycongviec',
      'DTSTAMP:' + icsDate(ymd(new Date()), pad(new Date().getHours()) + ':' + pad(new Date().getMinutes())),
      'DTSTART:' + dtstart,
      'SUMMARY:' + icsEscape(it.title) + ' [' + COMPANIES[it.company].label + ']',
      'DESCRIPTION:' + icsEscape((it.type === 'event' ? 'Sự kiện' : 'Hạn công việc') + (it.important ? ' - Quan trọng' : '') + (it.urgent ? ' - Khẩn cấp' : '')),
      'BEGIN:VALARM', 'ACTION:DISPLAY', 'DESCRIPTION:Nhắc nhở', 'TRIGGER:-PT15M', 'END:VALARM',
      'END:VEVENT'
    ].join('\r\n');
  }
  function downloadIcs(content, filename) {
    const blob = new Blob([content], { type: 'text/calendar;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = filename; document.body.appendChild(a); a.click();
    document.body.removeChild(a); URL.revokeObjectURL(url);
  }
  function exportSingleIcs(id) {
    const { baseId, occKey } = splitId(id);
    const it = state.items.find(x => x.id === baseId);
    if (!it) return;
    let occ;
    if (it.type === 'event') {
      occ = { item: it, date: occKey || it.date, time: it.time, occKey: occKey || it.date };
    } else {
      const date = it.deadlineDate || it.date;
      occ = { item: it, date, time: it.deadlineTime || it.time, occKey: occKey || it.date };
    }
    const cal = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//QuanLyCongViec//VN', buildVevent(occ), 'END:VCALENDAR'].join('\r\n');
    downloadIcs(cal, (it.title || 'muc').slice(0, 30).replace(/[^a-zA-Z0-9]/g, '_') + '.ics');
  }
  function exportAllIcs() {
    const today = new Date(); today.setHours(0, 0, 0, 0);
    const rangeEnd = addDays(today, 90);
    const occs = allOccurrencesInRange(today, rangeEnd);
    if (occs.length === 0) { alert('Không có mục sắp tới để xuất.'); return; }
    const cal = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//QuanLyCongViec//VN', ...occs.map(buildVevent), 'END:VCALENDAR'].join('\r\n');
    downloadIcs(cal, 'lich-sap-toi.ics');
  }

  root.innerHTML = '<div class="loading">Đang tải...</div>';
  loadState();
})();
</script>
