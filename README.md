<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ICARE Shift Report</title>
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>
<style>
  :root {
    --nyu-purple: #57068C;
    --nyu-purple-dark: #3d0463;
    --nyu-purple-light: #f3eaf9;
    --nyu-purple-mid: #7a2fac;
    --nyu-border: #c9b3dc;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: Arial, sans-serif; font-size: 13px; background: var(--nyu-purple-light); padding: 20px; color: #222; }

  .page { max-width: 1040px; margin: 0 auto; background: #fff; border: 1px solid var(--nyu-border); padding: 0 0 40px; box-shadow: 0 2px 16px rgba(87,6,140,0.12); border-radius: 6px; overflow: hidden; }

  .page-header { background: var(--nyu-purple); color: #fff; padding: 18px 30px 14px; display: flex; align-items: center; gap: 16px; }
  .nyu-logo-text { font-size: 13px; font-weight: bold; letter-spacing: 1px; opacity: 0.85; border-right: 1px solid rgba(255,255,255,0.4); padding-right: 16px; margin-right: 4px; white-space: nowrap; }
  h1 { font-size: 22px; font-weight: bold; color: #fff; flex: 1; text-align: center; }

  /* SETUP BANNER */
  #setupBanner { margin: 14px 30px 0; background: #fff3e0; border-left: 5px solid #e65100; padding: 12px 16px; border-radius: 4px; font-size: 12px; line-height: 1.7; }
  #setupBanner strong { color: #e65100; }
  #setupBanner a { color: #1565c0; }
  #setupBanner.hidden { display: none; }
  .cfg-row { display: flex; gap: 8px; flex-wrap: wrap; align-items: flex-end; margin-top: 8px; }
  .cfg-row div label { font-size: 11px; font-weight: bold; display: block; margin-bottom: 2px; }
  .cfg-row input { width: 160px; }
  .cfg-save-btn { background: #e65100; color: #fff; border: none; padding: 8px 18px; border-radius: 4px; font-weight: bold; cursor: pointer; font-size: 12px; }

  /* STATUS BANNER */
  #statusBanner { display: none; margin: 14px 30px 0; padding: 10px 16px; border-radius: 5px; font-size: 13px; font-weight: bold; border-left: 5px solid; }
  #statusBanner.am-done { background: #e8f5e9; border-color: #2e7d32; color: #1b5e20; display: block; }
  #statusBanner.full-done { background: #e3f2fd; border-color: #1565c0; color: #0d47a1; display: block; }

  .date-row { display: flex; align-items: center; gap: 12px; margin: 16px 30px; }
  .date-row label { font-size: 16px; font-weight: bold; color: var(--nyu-purple); }
  .date-row input[type="date"] { font-size: 15px; padding: 5px 10px; border: 2px solid var(--nyu-purple); border-radius: 4px; background: var(--nyu-purple-light); color: var(--nyu-purple-dark); font-weight: bold; }

  table { width: 100%; border-collapse: collapse; }
  th, td { border: 1px solid var(--nyu-border); padding: 7px 9px; vertical-align: top; }
  th { background: var(--nyu-purple); color: #fff; text-align: center; font-size: 14px; letter-spacing: 0.5px; }
  th.am-locked-header::after { content: ' ✓ Submitted'; font-size: 11px; background: #2e7d32; color: #fff; padding: 1px 7px; border-radius: 10px; margin-left: 8px; font-weight: normal; letter-spacing: 0; }

  .row-label { font-weight: bold; background: #f9f5fc; width: 21%; font-size: 12px; color: var(--nyu-purple-dark); border-left: 3px solid var(--nyu-purple); }
  .sub-label { font-weight: normal; font-size: 11px; color: #555; margin-top: 2px; }

  input[type="text"], input[type="number"], textarea, select { width: 100%; border: 1px solid var(--nyu-border); border-radius: 3px; padding: 4px 6px; font-size: 12px; font-family: Arial, sans-serif; background: #fdfaff; resize: vertical; }
  input[type="text"]:focus, input[type="number"]:focus, textarea:focus, select:focus { outline: 2px solid var(--nyu-purple); border-color: var(--nyu-purple); }
  input[type="number"] { width: 70px; }
  textarea { min-height: 48px; }

  /* LOCKED */
  .am-locked input, .am-locked select, .am-locked textarea { background: #f0f0f0 !important; color: #555 !important; cursor: not-allowed !important; border-color: #ccc !important; pointer-events: none; }
  .am-locked input[type="checkbox"] { pointer-events: none; opacity: 0.7; }
  td.am-locked { background: #fafafa !important; }
  .highlight-row td.am-locked { background: #f4f4f4 !important; }

  .staffing-grid { display: grid; grid-template-columns: auto 1fr; gap: 4px 8px; align-items: center; }
  .staffing-grid label { font-weight: bold; white-space: nowrap; font-size: 12px; }

  .checklist-row { display: flex; align-items: center; gap: 6px; margin-bottom: 5px; flex-wrap: wrap; }
  .checklist-row label { font-weight: bold; font-size: 12px; white-space: nowrap; }
  .checklist-row input[type="checkbox"] { width: 16px; height: 16px; cursor: pointer; accent-color: var(--nyu-purple); }
  .checklist-row select.rn-select { flex: 1; min-width: 120px; width: auto; cursor: pointer; }

  .check-label { font-size: 11px; color: #444; }
  .rooms-row { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
  .rooms-row span { font-size: 11px; color: #555; }
  .manager-info { font-size: 12px; color: #333; line-height: 1.7; }
  .manager-info .static { color: #888; font-style: italic; font-size: 11px; }
  .highlight-row td { background: #faf5fe; }
  .field-group { display: flex; flex-direction: column; gap: 4px; }
  .inline-pair { display: flex; align-items: center; gap: 6px; }
  .inline-pair label { font-weight: bold; font-size: 12px; white-space: nowrap; }

  /* SUBMIT */
  .submit-area { margin: 24px 30px 0; display: flex; gap: 16px; flex-wrap: wrap; }
  .submit-card { flex: 1; min-width: 220px; border: 2px solid var(--nyu-border); border-radius: 8px; padding: 16px 20px; text-align: center; background: var(--nyu-purple-light); }
  .submit-card h3 { font-size: 13px; color: var(--nyu-purple-dark); margin-bottom: 6px; }
  .submit-card p { font-size: 11px; color: #666; margin-bottom: 12px; line-height: 1.5; }
  .submit-card button { background: var(--nyu-purple); color: #fff; border: none; padding: 11px 28px; font-size: 14px; font-weight: bold; border-radius: 6px; cursor: pointer; transition: background 0.2s; width: 100%; }
  .submit-card button:hover { background: var(--nyu-purple-mid); }
  .submit-card button:disabled { background: #aaa; cursor: not-allowed; }
  .submit-card.done { background: #e8f5e9; border-color: #66bb6a; }
  .submit-card.done button { background: #2e7d32; }
  .spinner { display: none; font-size: 12px; color: #666; margin-top: 8px; }

  .reset-link { display: block; text-align: center; margin-top: 18px; font-size: 10px; color: #ccc; cursor: pointer; text-decoration: underline; }
  .reset-link:hover { color: #999; }
</style>
</head>
<body>
<div class="page">

  <div class="page-header">
    <div class="nyu-logo-text">NYU LANGONE HEALTH</div>
    <h1>ICARE Shift Report</h1>
  </div>

  <!-- ONE-TIME EMAILJS SETUP -->
  <div id="setupBanner">
    <strong>⚙️ One-Time Email Setup</strong> — enter your EmailJS credentials below to enable formatted HTML emails. Only needs to be done once on this device.<br>
    Steps: <a href="https://www.emailjs.com" target="_blank">emailjs.com</a> → free account → add Outlook service → create template (body: <code>{{{html_body}}}</code>, subject: <code>{{subject}}</code>) → copy your Public Key from Account settings.
    <div class="cfg-row">
      <div><label>Service ID</label><input type="text" id="cfg_service" placeholder="service_xxxxxxx"></div>
      <div><label>Template ID</label><input type="text" id="cfg_template" placeholder="template_xxxxxxx"></div>
      <div><label>Public Key</label><input type="text" id="cfg_pubkey" placeholder="xxxxxxxxxxxx"></div>
      <button class="cfg-save-btn" onclick="saveConfig()">Save &amp; Activate</button>
    </div>
  </div>

  <div id="statusBanner"></div>

  <div class="date-row">
    <label for="reportDate">Date:</label>
    <input type="date" id="reportDate">
  </div>

  <table>
    <thead>
      <tr>
        <th style="width:21%">UNIT: ICARE</th>
        <th id="amHeader" style="width:39%">ICARE AM</th>
        <th style="width:40%">ICARE PM</th>
      </tr>
    </thead>
    <tbody>

      <tr>
        <td class="row-label">Manager / ANM / Nurse Admin</td>
        <td id="c_am_mgmt">
          <div class="manager-info">
            <div><strong>Manager:</strong> <span class="static">Jack Cussen</span></div>
            <div><strong>ANM:</strong> <span class="static">N/A</span></div>
            <div class="inline-pair"><label>Nurse Admin:</label><input type="text" id="am_nurse_admin" placeholder="Name"></div>
          </div>
        </td>
        <td>
          <div class="manager-info">
            <div><strong>Manager:</strong> <span class="static">Jack Cussen</span></div>
            <div><strong>ANM:</strong> <span class="static">N/A</span></div>
            <div class="inline-pair"><label>Nurse Admin:</label><input type="text" id="pm_nurse_admin" placeholder="Name"></div>
          </div>
        </td>
      </tr>

      <tr class="highlight-row">
        <td class="row-label">Exceptionalism / Staff Recognition</td>
        <td colspan="2"><textarea id="exceptionalism" placeholder="Note any staff recognition or exceptional performance..."></textarea></td>
      </tr>

      <tr>
        <td class="row-label">PCM: Staffing Totals<div class="sub-label">RNs, PCT, MD, PA, Pt Access, Rad Tech</div></td>
        <td id="c_am_staffing">
          <div class="staffing-grid">
            <label>RNs:</label>      <input type="number" id="am_rn" min="0" placeholder="0">
            <label>PCT:</label>      <input type="number" id="am_pct" min="0" placeholder="0">
            <label>MD:</label>       <input type="number" id="am_md" min="0" placeholder="0">
            <label>PA:</label>       <input type="number" id="am_pa" min="0" placeholder="0">
            <label>Pt Access:</label><input type="number" id="am_ptaccess" min="0" placeholder="0">
            <label>Rad Tech:</label> <input type="number" id="am_radtech" min="0" placeholder="0">
          </div>
        </td>
        <td>
          <div class="staffing-grid">
            <label>RNs:</label>      <input type="number" id="pm_rn" min="0" placeholder="0">
            <label>PCT:</label>      <input type="number" id="pm_pct" min="0" placeholder="0">
            <label>MD:</label>       <input type="number" id="pm_md" min="0" placeholder="0">
            <label>PA:</label>       <input type="number" id="pm_pa" min="0" placeholder="0">
            <label>Pt Access:</label><input type="number" id="pm_ptaccess" min="0" placeholder="0">
            <label>Rad Tech:</label> <input type="number" id="pm_radtech" min="0" placeholder="0">
          </div>
        </td>
      </tr>

      <tr>
        <td class="row-label">Staff Assignment</td>
        <td id="c_am_assign">
          <div class="checklist-row"><label>PRT Nurse:</label><select id="am_prt_nurse" class="rn-select"></select></div>
          <div class="checklist-row"><label>Triage Nurse:</label><select id="am_triage_nurse" class="rn-select"></select></div>
          <div class="checklist-row">
            <input type="checkbox" id="am_code_cart">
            <label for="am_code_cart">Code Cart</label>
            <span class="check-label" id="am_code_cart_status">☐ Unchecked</span>
          </div>
          <div class="checklist-row">
            <input type="checkbox" id="am_pcm_sheet">
            <label for="am_pcm_sheet">PCM Sheet Complete</label>
            <select id="am_pcm_sheet_rn" class="rn-select"></select>
          </div>
          <div class="checklist-row">
            <input type="checkbox" id="am_assign_sheet">
            <label for="am_assign_sheet">Assignment Sheet</label>
            <select id="am_assign_sheet_rn" class="rn-select"></select>
          </div>
        </td>
        <td>
          <div class="checklist-row"><label>PRT Nurse:</label><select id="pm_prt_nurse" class="rn-select"></select></div>
          <div class="checklist-row"><label>Triage Nurse:</label><select id="pm_triage_nurse" class="rn-select"></select></div>
          <div class="checklist-row">
            <input type="checkbox" id="pm_code_cart">
            <label for="pm_code_cart">Code Cart</label>
            <span class="check-label" id="pm_code_cart_status">☐ Unchecked</span>
          </div>
          <div class="checklist-row">
            <input type="checkbox" id="pm_pcm_sheet">
            <label for="pm_pcm_sheet">PCM Sheet Complete</label>
            <select id="pm_pcm_sheet_rn" class="rn-select"></select>
          </div>
          <div class="checklist-row">
            <input type="checkbox" id="pm_assign_sheet">
            <label for="pm_assign_sheet">Assignment Sheet</label>
            <select id="pm_assign_sheet_rn" class="rn-select"></select>
          </div>
        </td>
      </tr>

      <tr>
        <td class="row-label">Total Pts Roomed</td>
        <td id="c_am_roomed"><input type="number" id="am_pts_roomed" min="0" placeholder="0"></td>
        <td><input type="number" id="pm_pts_roomed" min="0" placeholder="0"></td>
      </tr>

      <tr>
        <td class="row-label">Rooms / # Available</td>
        <td id="c_am_rooms">
          <div class="rooms-row">
            <input type="number" id="am_rooms" min="0" placeholder="Rooms" style="width:60px">
            <span>/</span>
            <input type="number" id="am_rooms_avail" min="0" placeholder="Avail" style="width:60px">
            <span>Available</span>
          </div>
        </td>
        <td>
          <div class="rooms-row">
            <input type="number" id="pm_rooms" min="0" placeholder="Rooms" style="width:60px">
            <span>/</span>
            <input type="number" id="pm_rooms_avail" min="0" placeholder="Avail" style="width:60px">
            <span>Available</span>
          </div>
        </td>
      </tr>

      <tr>
        <td class="row-label">Total Patients in Waiting Area</td>
        <td id="c_am_waiting"><input type="number" id="am_waiting" min="0" placeholder="0"></td>
        <td><input type="number" id="pm_waiting" min="0" placeholder="0"></td>
      </tr>

      <tr class="highlight-row">
        <td class="row-label">Procedural Sedation Day Prior</td>
        <td id="c_am_sed">
          <div class="inline-pair"><label>Total Day Prior:</label><input type="number" id="am_sed_total" min="0" placeholder="0" style="width:60px"></div>
        </td>
        <td>
          <div class="field-group">
            <div class="inline-pair"><label>Procedure:</label><input type="text" id="pm_sed_procedure" placeholder="Details"></div>
            <div class="inline-pair"><label>Sedation:</label><input type="text" id="pm_sed_sedation" placeholder="Details"></div>
          </div>
        </td>
      </tr>

      <tr>
        <td class="row-label">LOH Inpatient Admissions</td>
        <td id="c_am_loh">
          <div class="inline-pair"><label>Total Day Prior:</label><input type="number" id="am_loh_total" min="0" placeholder="0" style="width:60px"></div>
        </td>
        <td><input type="number" id="pm_loh" min="0" placeholder="0"></td>
      </tr>

      <tr>
        <td class="row-label">Transfers to Tisch</td>
        <td id="c_am_tisch">
          <div class="inline-pair"><label>Total Day Prior:</label><input type="number" id="am_tisch_total" min="0" placeholder="0" style="width:60px"></div>
        </td>
        <td><input type="number" id="pm_tisch" min="0" placeholder="0"></td>
      </tr>

      <tr class="highlight-row">
        <td class="row-label">Patient Experience / Escalations</td>
        <td colspan="2"><textarea id="patient_experience" placeholder="Describe any patient experience issues or escalations..."></textarea></td>
      </tr>

      <tr>
        <td class="row-label">Safety / PSI Incidents / Emp Injury</td>
        <td colspan="2"><textarea id="safety_psi" placeholder="Describe any safety, PSI incidents, or employee injuries..."></textarea></td>
      </tr>

      <tr>
        <td class="row-label">Broken Equipment<div class="sub-label">Clinical Engineering &amp; MCIT Tickets</div></td>
        <td colspan="2">
          <div class="field-group">
            <div class="inline-pair"><label style="white-space:nowrap">Equipment:</label><input type="text" id="broken_equip" placeholder="Describe broken equipment"></div>
            <div class="inline-pair"><label style="white-space:nowrap">Clin. Eng. Ticket #:</label><input type="text" id="clin_eng_ticket" placeholder="Ticket number(s)"></div>
            <div class="inline-pair"><label style="white-space:nowrap">MCIT Ticket #:</label><input type="text" id="mcit_ticket" placeholder="Ticket number(s)"></div>
          </div>
        </td>
      </tr>

      <tr class="highlight-row">
        <td class="row-label">Miscellaneous</td>
        <td colspan="2"><textarea id="miscellaneous" placeholder="Any other notes..."></textarea></td>
      </tr>

    </tbody>
  </table>

  <div class="submit-area">
    <div class="submit-card" id="amCard">
      <h3>☀️ AM Shift — Submit</h3>
      <p>Fill in the AM column and submit. Jack receives the AM report, and the AM data stays on screen for the PM shift to see.</p>
      <button id="amBtn" onclick="submitAM()">Submit AM Report</button>
      <div class="spinner" id="spin1">⏳ Sending...</div>
    </div>
    <div class="submit-card" id="pmCard">
      <h3>🌙 PM Shift — Submit</h3>
      <p>AM data is locked above. Fill in the PM column, then submit the complete day's report to Jack.</p>
      <button id="pmBtn" onclick="submitFull()" disabled>Submit Full Report</button>
      <div class="spinner" id="spin2">⏳ Sending...</div>
    </div>
  </div>

  <span class="reset-link" onclick="resetDay()">Reset today's data (admin only)</span>
</div>

<script>
// ── CONFIG ────────────────────────────────────────────────────
let CFG = { service:'', template:'', pubkey:'' };

function loadConfig() {
  try { CFG = JSON.parse(localStorage.getItem('icare_ejs_cfg') || '{}'); } catch(e) {}
  if (CFG.pubkey) {
    emailjs.init(CFG.pubkey);
    document.getElementById('setupBanner').classList.add('hidden');
  }
}

function saveConfig() {
  CFG.service  = document.getElementById('cfg_service').value.trim();
  CFG.template = document.getElementById('cfg_template').value.trim();
  CFG.pubkey   = document.getElementById('cfg_pubkey').value.trim();
  if (!CFG.service || !CFG.template || !CFG.pubkey) { alert('Please fill in all three fields.'); return; }
  localStorage.setItem('icare_ejs_cfg', JSON.stringify(CFG));
  emailjs.init(CFG.pubkey);
  document.getElementById('setupBanner').classList.add('hidden');
  alert('✅ Email configured! Reports will now send as formatted emails.');
}

// ── RN NAMES ──────────────────────────────────────────────────
const RN_NAMES = [
  'Aissa Terrones','Alyssa Scala','Christina Lee','Ciara McGrath',
  'Dileydi Gonzalez','Jacqueline Dilone','Jasmine Newsome','Jesselyn Bautista',
  'Josefina Krauss','Karen Rodrigues','Lori-Ann Davidison','Lyudmyla Diaz',
  'Madison Miler','Maria Vigilia','Michelle Russo','Natalie Morrison',
  'Olivier Germain','Sonia Poveda'
];
document.querySelectorAll('select.rn-select').forEach(sel => {
  sel.innerHTML = '<option value="">— Select RN —</option>' +
    RN_NAMES.map(n => `<option value="${n}">${n}</option>`).join('');
});

// ── FIELD LISTS ───────────────────────────────────────────────
const AM_CELLS = ['c_am_mgmt','c_am_staffing','c_am_assign','c_am_roomed','c_am_rooms','c_am_waiting','c_am_sed','c_am_loh','c_am_tisch'];
const AM_FIELDS = ['am_nurse_admin','am_rn','am_pct','am_md','am_pa','am_ptaccess','am_radtech','am_prt_nurse','am_triage_nurse','am_pcm_sheet_rn','am_assign_sheet_rn','am_pts_roomed','am_rooms','am_rooms_avail','am_waiting','am_sed_total','am_loh_total','am_tisch_total'];
const AM_CHECKS = ['am_code_cart','am_pcm_sheet','am_assign_sheet'];
const SHARED    = ['exceptionalism','patient_experience','safety_psi','broken_equip','clin_eng_ticket','mcit_ticket','miscellaneous'];

// ── DATE ──────────────────────────────────────────────────────
const todayStr = new Date().toLocaleDateString('en-CA'); // YYYY-MM-DD
document.getElementById('reportDate').value = todayStr;

function fmtDate(v) {
  return v ? new Date(v+'T12:00:00').toLocaleDateString('en-US',{weekday:'long',year:'numeric',month:'long',day:'numeric'}) : '';
}
function storeKey() { return 'icare_am_' + document.getElementById('reportDate').value; }

// ── CHECKBOXES ────────────────────────────────────────────────
['am_code_cart','pm_code_cart'].forEach(id => {
  document.getElementById(id).addEventListener('change', function() {
    const st = document.getElementById(id+'_status');
    st.textContent = this.checked ? '☑ Checked' : '☐ Unchecked';
    st.style.color = this.checked ? '#2e7d32' : '#444';
    st.style.fontWeight = this.checked ? 'bold' : 'normal';
  });
});

// ── HELPERS ───────────────────────────────────────────────────
function v(id) {
  const el = document.getElementById(id);
  if (!el) return '—';
  if (el.type === 'checkbox') return el.checked ? 'Yes' : 'No';
  return el.value.trim() || '—';
}
function chk(id) { return document.getElementById(id)?.checked ? '<span style="color:#2e7d32;font-weight:bold">✅ Yes</span>' : '<span style="color:#999">☐ No</span>'; }

// ── STORAGE ───────────────────────────────────────────────────
function saveAM() {
  const d = { _ok: true };
  AM_FIELDS.forEach(id => { d[id] = document.getElementById(id)?.value || ''; });
  AM_CHECKS.forEach(id => { d[id] = !!document.getElementById(id)?.checked; });
  SHARED.forEach(id => { d[id] = document.getElementById(id)?.value || ''; });
  localStorage.setItem(storeKey(), JSON.stringify(d));
}

function restoreAM(d) {
  AM_FIELDS.forEach(id => { const el = document.getElementById(id); if (el) el.value = d[id]||''; });
  AM_CHECKS.forEach(id => { const cb = document.getElementById(id); if (cb) { cb.checked=!!d[id]; cb.dispatchEvent(new Event('change')); } });
  SHARED.forEach(id => { const el = document.getElementById(id); if (el) el.value = d[id]||''; });
}

function loadFromStorage() {
  try {
    const d = JSON.parse(localStorage.getItem(storeKey())||'{}');
    if (d._ok) { restoreAM(d); lockAM(); }
  } catch(e) {}
}

// ── LOCK/UNLOCK ───────────────────────────────────────────────
function lockAM() {
  AM_CELLS.forEach(id => document.getElementById(id)?.classList.add('am-locked'));
  document.getElementById('amHeader').classList.add('am-locked-header');
  document.getElementById('amCard').classList.add('done');
  document.getElementById('amBtn').disabled = true;
  document.getElementById('amBtn').textContent = '✓ AM Submitted';
  document.getElementById('pmBtn').disabled = false;
  const b = document.getElementById('statusBanner');
  b.className = 'am-done';
  b.textContent = '✅ AM report sent. AM column is locked — fill in PM column and submit the full report.';
}

// ── HTML EMAIL BUILDER ────────────────────────────────────────
function buildEmail(mode) {
  const date = fmtDate(document.getElementById('reportDate').value);
  const col  = x => `<td style="padding:7px 10px;border:1px solid #ddd;vertical-align:top">${x}</td>`;
  const hdr  = x => `<td style="padding:7px 10px;border:1px solid #ddd;background:#57068C;color:#fff;font-weight:bold">${x}</td>`;
  const row  = (label, am, pm) => `<tr>
    <td style="padding:7px 10px;border:1px solid #ddd;font-weight:bold;background:#f9f5fc;color:#3d0463;white-space:nowrap">${label}</td>
    ${col(am)} ${mode==='full'?col(pm):''}
  </tr>`;

  const pmCol = mode === 'full';
  const tag   = mode === 'am' ? 'AM Report' : 'Full Day Report';

  return `<!DOCTYPE html><html><head><meta charset="UTF-8"></head>
<body style="font-family:Arial,sans-serif;font-size:13px;color:#222;background:#f3eaf9;padding:20px;margin:0">
<div style="max-width:900px;margin:0 auto;background:#fff;border:1px solid #c9b3dc;border-radius:6px;overflow:hidden;box-shadow:0 2px 12px rgba(87,6,140,0.1)">

  <div style="background:#57068C;padding:18px 28px;display:flex;align-items:center;gap:14px">
    <span style="font-size:12px;font-weight:bold;color:rgba(255,255,255,0.8);border-right:1px solid rgba(255,255,255,0.35);padding-right:14px;letter-spacing:1px">NYU LANGONE HEALTH</span>
    <span style="font-size:20px;font-weight:bold;color:#fff">ICARE Shift Report — ${tag}</span>
  </div>

  <div style="padding:20px 28px">
    <p style="font-size:15px;color:#57068C;font-weight:bold;margin-bottom:20px">📅 ${date}</p>

    <h3 style="color:#57068C;border-bottom:2px solid #c9b3dc;padding-bottom:5px;margin:0 0 10px">Management</h3>
    <table style="width:100%;border-collapse:collapse;margin-bottom:20px">
      <tr>${hdr('Field')}${hdr('AM')}${pmCol?hdr('PM'):''}</tr>
      ${row('Nurse Admin', v('am_nurse_admin'), v('pm_nurse_admin'))}
    </table>

    <h3 style="color:#57068C;border-bottom:2px solid #c9b3dc;padding-bottom:5px;margin:0 0 10px">Exceptionalism / Staff Recognition</h3>
    <div style="background:#faf5fe;border:1px solid #c9b3dc;border-radius:4px;padding:10px;margin-bottom:20px;font-size:13px">${v('exceptionalism').replace(/\n/g,'<br>')}</div>

    <h3 style="color:#57068C;border-bottom:2px solid #c9b3dc;padding-bottom:5px;margin:0 0 10px">PCM Staffing Totals</h3>
    <table style="width:100%;border-collapse:collapse;margin-bottom:20px">
      <tr>${hdr('Role')}${hdr('AM')}${pmCol?hdr('PM'):''}</tr>
      ${row('RNs',           v('am_rn'),       v('pm_rn'))}
      ${row('PCT',           v('am_pct'),      v('pm_pct'))}
      ${row('MD',            v('am_md'),       v('pm_md'))}
      ${row('PA',            v('am_pa'),       v('pm_pa'))}
      ${row('Patient Access',v('am_ptaccess'), v('pm_ptaccess'))}
      ${row('Radiology Tech',v('am_radtech'),  v('pm_radtech'))}
    </table>

    <h3 style="color:#57068C;border-bottom:2px solid #c9b3dc;padding-bottom:5px;margin:0 0 10px">Staff Assignment</h3>
    <table style="width:100%;border-collapse:collapse;margin-bottom:20px">
      <tr>${hdr('Assignment')}${hdr('AM')}${pmCol?hdr('PM'):''}</tr>
      ${row('PRT Nurse',          v('am_prt_nurse'),    v('pm_prt_nurse'))}
      ${row('Triage Nurse',       v('am_triage_nurse'), v('pm_triage_nurse'))}
      ${row('Code Cart',          chk('am_code_cart'),  chk('pm_code_cart'))}
      ${row('PCM Sheet Complete', chk('am_pcm_sheet')+'&nbsp;&nbsp;'+v('am_pcm_sheet_rn'),   chk('pm_pcm_sheet')+'&nbsp;&nbsp;'+v('pm_pcm_sheet_rn'))}
      ${row('Assignment Sheet',   chk('am_assign_sheet')+'&nbsp;&nbsp;'+v('am_assign_sheet_rn'), chk('pm_assign_sheet')+'&nbsp;&nbsp;'+v('pm_assign_sheet_rn'))}
    </table>

    <h3 style="color:#57068C;border-bottom:2px solid #c9b3dc;padding-bottom:5px;margin:0 0 10px">Patient Counts</h3>
    <table style="width:100%;border-collapse:collapse;margin-bottom:20px">
      <tr>${hdr('Metric')}${hdr('AM')}${pmCol?hdr('PM'):''}</tr>
      ${row('Total Pts Roomed',      v('am_pts_roomed'),             v('pm_pts_roomed'))}
      ${row('Rooms / Available',     v('am_rooms')+' / '+v('am_rooms_avail'), v('pm_rooms')+' / '+v('pm_rooms_avail'))}
      ${row('Patients Waiting',      v('am_waiting'),                v('pm_waiting'))}
    </table>

    <h3 style="color:#57068C;border-bottom:2px solid #c9b3dc;padding-bottom:5px;margin:0 0 10px">Procedural Sedation / Admissions / Transfers</h3>
    <table style="width:100%;border-collapse:collapse;margin-bottom:20px">
      <tr>${hdr('Category')}${hdr('AM')}${pmCol?hdr('PM'):''}</tr>
      ${row('Procedural Sedation Day Prior', v('am_sed_total'), pmCol ? 'Procedure: '+v('pm_sed_procedure')+'<br>Sedation: '+v('pm_sed_sedation') : '')}
      ${row('LOH Inpatient Admissions',      v('am_loh_total'), v('pm_loh'))}
      ${row('Transfers to Tisch',            v('am_tisch_total'), v('pm_tisch'))}
    </table>

    <h3 style="color:#57068C;border-bottom:2px solid #c9b3dc;padding-bottom:5px;margin:0 0 10px">Incidents, Safety &amp; Equipment</h3>
    <table style="width:100%;border-collapse:collapse;margin-bottom:20px">
      <tr>${hdr('Category')}${hdr('Details')}</tr>
      <tr><td style="padding:7px 10px;border:1px solid #ddd;font-weight:bold;background:#f9f5fc;color:#3d0463">Patient Experience / Escalations</td>${col(v('patient_experience').replace(/\n/g,'<br>'))}</tr>
      <tr><td style="padding:7px 10px;border:1px solid #ddd;font-weight:bold;background:#f9f5fc;color:#3d0463">Safety / PSI / Emp Injury</td>${col(v('safety_psi').replace(/\n/g,'<br>'))}</tr>
      <tr><td style="padding:7px 10px;border:1px solid #ddd;font-weight:bold;background:#f9f5fc;color:#3d0463">Broken Equipment</td>${col(v('broken_equip'))}</tr>
      <tr><td style="padding:7px 10px;border:1px solid #ddd;font-weight:bold;background:#f9f5fc;color:#3d0463">Clin. Eng. Ticket #</td>${col(v('clin_eng_ticket'))}</tr>
      <tr><td style="padding:7px 10px;border:1px solid #ddd;font-weight:bold;background:#f9f5fc;color:#3d0463">MCIT Ticket #</td>${col(v('mcit_ticket'))}</tr>
      <tr><td style="padding:7px 10px;border:1px solid #ddd;font-weight:bold;background:#f9f5fc;color:#3d0463">Miscellaneous</td>${col(v('miscellaneous').replace(/\n/g,'<br>'))}</tr>
    </table>

    <p style="font-size:11px;color:#aaa;border-top:1px solid #eee;padding-top:12px;margin-top:4px">
      Submitted via ICARE Digital Shift Report &nbsp;·&nbsp; NYU Langone Health &nbsp;·&nbsp; ${mode==='am'?'AM Report — full report will follow at end of PM shift':'Full Day Report'}
    </p>
  </div>
</div>
</body></html>`;
}

// ── SEND ──────────────────────────────────────────────────────
async function send(mode) {
  const date = fmtDate(document.getElementById('reportDate').value);
  const subj = mode === 'am'
    ? `ICARE Shift Report – AM – ${date}`
    : `ICARE Shift Report – Full Day – ${date}`;
  const html = buildEmail(mode);

  if (CFG.pubkey && CFG.service && CFG.template) {
    await emailjs.send(CFG.service, CFG.template, { to_email:'NYUICARE@outlook.com', subject: subj, html_body: html });
  } else {
    // Fallback: mailto with plain text
    const plain = html.replace(/<[^>]+>/g,' ').replace(/\s{2,}/g,' ').trim();
    window.location.href = `mailto:NYUICARE@outlook.com?subject=${encodeURIComponent(subj)}&body=${encodeURIComponent(plain)}`;
  }
}

// ── SUBMIT HANDLERS ───────────────────────────────────────────
async function submitAM() {
  const btn = document.getElementById('amBtn');
  const sp  = document.getElementById('spin1');
  btn.disabled = true; sp.style.display = 'block';
  try {
    saveAM();
    await send('am');
    lockAM();
  } catch(e) {
    alert('⚠️ Could not send email: ' + (e.text || e.message || JSON.stringify(e)));
    btn.disabled = false;
  }
  sp.style.display = 'none';
}

async function submitFull() {
  const btn = document.getElementById('pmBtn');
  const sp  = document.getElementById('spin2');
  btn.disabled = true; sp.style.display = 'block';
  try {
    await send('full');
    document.getElementById('statusBanner').className = 'full-done';
    document.getElementById('statusBanner').textContent = '✅ Full day report sent to NYUICARE@outlook.com!';
    btn.textContent = '✓ Sent';
    document.getElementById('pmCard').classList.add('done');
  } catch(e) {
    alert('⚠️ Could not send email: ' + (e.text || e.message || JSON.stringify(e)));
    btn.disabled = false;
  }
  sp.style.display = 'none';
}

// ── RESET ─────────────────────────────────────────────────────
function resetDay() {
  if (!confirm('Reset all of today\'s data? This cannot be undone.')) return;
  localStorage.removeItem(storeKey());
  location.reload();
}

// ── INIT ──────────────────────────────────────────────────────
loadConfig();
loadFromStorage();
</script>
</body>
</html>
