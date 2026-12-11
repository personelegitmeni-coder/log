<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Günlük Log Kayıt Ekranı</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      overflow-x: hidden;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: #f1f5f9;
      color: #0f172a;
      font-size: 13px;
    }
    .app-wrap {
      width: 100%;
      max-width: 520px;
      margin: 0 auto;
      padding: 8px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    header {
      background: #b91c1c;
      color: #fff;
      text-align: center;
      padding: 12px 10px;
      border-radius: 12px;
      box-shadow: 0 2px 6px rgba(185, 28, 28, 0.25);
    }
    header h1 {
      font-size: 15px;
      font-weight: 800;
      letter-spacing: 0.3px;
      line-height: 1.35;
    }
    .status-bar {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 8px;
      margin-top: 6px;
      font-size: 11px;
      flex-wrap: wrap;
    }
    .badge-sync {
      background: rgba(255, 255, 255, 0.18);
      padding: 3px 8px;
      border-radius: 999px;
      font-weight: 600;
    }
    .card {
      background: #fff;
      border-radius: 12px;
      padding: 10px;
      box-shadow: 0 1px 4px rgba(15, 23, 42, 0.08);
      border: 1px solid #e2e8f0;
      width: 100%;
    }
    .card-title {
      font-size: 13px;
      font-weight: 800;
      color: #1e293b;
      text-align: center;
      margin-bottom: 8px;
      padding-bottom: 6px;
      border-bottom: 1px solid #f1f5f9;
    }
    .btn-row {
      display: flex;
      justify-content: center;
      gap: 6px;
      flex-wrap: wrap;
      margin-bottom: 8px;
    }
    button {
      border: none;
      border-radius: 8px;
      padding: 8px 11px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
      transition: opacity 0.15s;
    }
    button:active { opacity: 0.8; }
    .btn-red { background: #dc2626; color: #fff; }
    .btn-green { background: #16a34a; color: #fff; }
    .btn-dark { background: #334155; color: #fff; }
    .btn-outline { background: #f8fafc; color: #334155; border: 1px solid #cbd5e1; }
    .btn-sm { padding: 5px 8px; font-size: 11px; border-radius: 6px; }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 7px;
    }
    .full { grid-column: 1 / -1; }
    label {
      display: block;
      font-size: 11px;
      font-weight: 700;
      color: #475569;
      margin-bottom: 3px;
    }
    input, select, textarea {
      width: 100%;
      padding: 8px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 13px;
      background: #fff;
      color: #0f172a;
    }
    input[readonly] { background: #f8fafc; color: #475569; font-weight: 700; }
    textarea { resize: vertical; min-height: 54px; }

    .personel-box {
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      padding: 6px;
      max-height: 115px;
      overflow-y: auto;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 4px;
      background: #f8fafc;
    }
    .personel-item {
      display: flex;
      align-items: center;
      gap: 5px;
      font-size: 11px;
      font-weight: 600;
      background: #fff;
      padding: 4px 6px;
      border-radius: 6px;
      border: 1px solid #e2e8f0;
    }
    .personel-item input { width: auto; margin: 0; }

    .record-card {
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 9px;
      padding: 8px;
      margin-bottom: 7px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    .record-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
    }
    .sira-tag {
      font-weight: 800;
      font-size: 12px;
      background: #1e293b;
      color: #fff;
      padding: 2px 7px;
      border-radius: 6px;
    }
    .olay-pill {
      font-size: 11px;
      font-weight: 700;
      color: #fff;
      background: #b91c1c;
      padding: 2px 8px;
      border-radius: 999px;
    }
    .record-meta {
      font-size: 11px;
      color: #334155;
      line-height: 1.45;
      word-break: break-word;
    }
    .record-actions {
      display: flex;
      justify-content: flex-end;
      gap: 5px;
      margin-top: 3px;
      flex-wrap: wrap;
    }

    .filter-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      margin-bottom: 8px;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
      z-index: 9999;
    }
    .modal-box {
      background: #fff;
      width: 100%;
      max-width: 340px;
      border-radius: 12px;
      padding: 14px;
      text-align: center;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
    }
    .modal-box h3 { font-size: 14px; margin-bottom: 8px; }
    .modal-box input { text-align: center; margin-bottom: 10px; letter-spacing: 3px; font-weight: 800; }

    @media print {
      body * { visibility: hidden; }
      #printArea, #printArea * { visibility: visible; }
      #printArea { position: absolute; left: 0; top: 0; width: 100%; }
      .no-print { display: none !important; }
    }
  </style>
</head>
<body>
  <div class="app-wrap">
    <header>
      <h1>Günlük Log Kayıt Ekranı</h1>
      <div class="status-bar">
        <span id="syncStatus" class="badge-sync">Bağlanıyor...</span>
        <button type="button" class="btn-sm btn-outline" onclick="loadFromSheet()">Yenile</button>
      </div>
    </header>

    <!-- YENİ LOG KAYDI / DÜZENLEME FORMU -->
    <div class="card">
      <div class="card-title" id="formTitle">YENİ GÜNLÜK LOG KAYDI</div>
      <form id="logForm" onsubmit="handleFormSubmit(event)">
        <input type="hidden" id="editRowIndex" value="" />
        <div class="form-grid">
          <div>
            <label>SIRA NO (Otomatik)</label>
            <input type="text" id="siraNo" readonly required placeholder="LOG-1" />
          </div>
          <div>
            <label>TARİH</label>
            <input type="date" id="tarih" required />
          </div>
          <div class="full">
            <label>OLAY TÜRÜ</label>
            <select id="olayTuru" required></select>
          </div>
          <div>
            <label>OLAY YERİ</label>
            <input type="text" id="olayYeri" required placeholder="Tesis / Alan / Bölge adı" />
          </div>
          <div>
            <label>OLAY YERİ ADRESİ</label>
            <input type="text" id="olayYeriAdresi" required placeholder="Açık adres" />
          </div>
          <div>
            <label>ÇIKIŞ SAATİ</label>
            <input type="time" id="cikisSaati" required />
          </div>
          <div>
            <label>DÖNÜŞ SAATİ</label>
            <input type="time" id="donusSaati" />
          </div>
          <div class="full">
            <label>GÖREVLİ PERSONELLER (Birden fazla seçilebilir)</label>
            <div id="gorevliPersonelContainer" class="personel-box"></div>
          </div>
          <div class="full">
            <label>KAYIT EDEN PERSONEL</label>
            <select id="kayitEdenPersonel" required></select>
          </div>
          <div class="full">
            <label>AÇIKLAMA</label>
            <textarea id="aciklama" placeholder="Olay özeti veya ek notlar..."></textarea>
          </div>
          <div class="full">
            <label>RAPOR</label>
            <textarea id="rapor" placeholder="Yapılan müdahale ve sonuç raporu..."></textarea>
          </div>
          <div class="full btn-row" style="margin-top:4px;margin-bottom:0;">
            <button type="submit" class="btn-red" id="submitBtn">💾 Kaydet</button>
            <button type="button" class="btn-outline" id="cancelEditBtn" style="display:none;" onclick="resetForm()">Vazgeç</button>
          </div>
        </div>
      </form>
    </div>

    <!-- KAYIT LİSTESİ, FİLTRE VE ÇIKTI -->
    <div class="card" id="printArea">
      <div class="card-title">GÜNLÜK LOG KAYITLARI (<span id="totalCount">0</span>)</div>

      <div class="btn-row no-print">
        <button type="button" class="btn-dark btn-sm" onclick="requestProtectedAction('pdf')">📄 PDF Yazdır</button>
        <button type="button" class="btn-green btn-sm" onclick="requestProtectedAction('excel')">📊 Excel İndir</button>
      </div>

      <div class="filter-grid no-print">
        <input type="text" id="searchInput" class="full" value="" autocomplete="off" placeholder="Ara (Sıra No, Olay Yeri, Personel, Rapor...)" oninput="renderRecords()" />
        <select id="filterOlayTuru" onchange="renderRecords()"><option value="">Tüm Olay Türleri</option></select>
        <select id="filterKayitEden" onchange="renderRecords()"><option value="">Tüm Kayıt Edenler</option></select>
        <button type="button" class="btn-outline btn-sm full" onclick="clearFilters()">Filtreleri Temizle</button>
      </div>

      <div id="recordsList"></div>
    </div>
  </div>

  <!-- ŞİFRE DOĞRULAMA MODALI -->
  <div id="authModal" class="modal-backdrop">
    <div class="modal-box">
      <h3 id="authModalTitle">Yetkili Şifresi Giriniz</h3>
      <input type="password" id="authPasswordInput" inputmode="numeric" autocomplete="new-password" placeholder="••••••" />
      <div class="btn-row" style="margin-bottom:0;">
        <button type="button" class="btn-red" onclick="confirmProtectedAction()">Onayla</button>
        <button type="button" class="btn-outline" onclick="closeAuthModal()">İptal</button>
      </div>
    </div>
  </div>

  <script src="https://cdn.sheetjs.com/xlsx-0.20.1/package/dist/xlsx.full.min.js"></script>
  <script>
    const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbxIv_jn-xEJjgBbYW5q9hKq55NhNMzCHI7W-81aKBSx8kHDfL78AGKYIM_UZs6P9KND/exec";
    const _0x5m8n = "Mzk0Mzkz";

    const DEFAULT_TANIMLAR = {
      OLAY_TURU: [
        "YANGIN",
        "TATBİKAT",
        "DİĞER",
        "TRAFİK KAZASI",
        "HAYVAN KURTARMA",
        "ŞAHIS KURTARMA",
        "ASILSIZ İHBAR",
        "BİRİM DIŞI DESTEK"
      ],
      GOREVLI_PERSONEL: [
        "Murat ORTAÇ",
        "Oğuzhan KARAPINAR",
        "Mehmet AŞICI",
        "Muhammet GÜL",
        "Can BUZDAĞ",
        "Veysi GÜLSÜN",
        "Berkay KESKİN",
        "Ferhat DOĞAN",
        "Ramazan BAYTEKİN"
      ],
      KAYIT_EDEN_PERSONEL: [
        "Murat ORTAÇ",
        "Oğuzhan KARAPINAR",
        "Mehmet AŞICI",
        "Muhammet GÜL",
        "Can BUZDAĞ",
        "Veysi GÜLSÜN",
        "Berkay KESKİN",
        "Ferhat DOĞAN",
        "Ramazan BAYTEKİN"
      ]
    };

    let tanimlar = JSON.parse(JSON.stringify(DEFAULT_TANIMLAR));
    let records = [];
    let pendingAction = null;

    function verifyPass(val) {
      try { return btoa(String(val).trim()) === _0x5m8n; } catch (e) { return false; }
    }

    function setTodayAndTimeDefaults() {
      const now = new Date();
      const tInp = document.getElementById("tarih");
      if (!tInp.value) {
        const yyyy = now.getFullYear();
        const mm = String(now.getMonth() + 1).padStart(2, "0");
        const dd = String(now.getDate()).padStart(2, "0");
        tInp.value = `${yyyy}-${mm}-${dd}`;
      }
      const cInp = document.getElementById("cikisSaati");
      if (!cInp.value) {
        const hh = String(now.getHours()).padStart(2, "0");
        const min = String(now.getMinutes()).padStart(2, "0");
        cInp.value = `${hh}:${min}`;
      }
    }

    function formatDisplayDate(val) {
      if (!val) return "";
      const s = String(val).trim();
      const mIso = s.match(/^(\d{4})-(\d{2})-(\d{2})$/);
      if (mIso) return `${mIso[3]}.${mIso[2]}.${mIso[1]}`;

      const mDmy = s.match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})$/);
      if (mDmy) {
        return `${String(mDmy[1]).padStart(2, "0")}.${String(mDmy[2]).padStart(2, "0")}.${mDmy[3]}`;
      }

      if (s.indexOf("GMT") !== -1 || s.indexOf("Invalid") === -1) {
        const parsed = new Date(s);
        if (!isNaN(parsed.getTime())) {
          const dd = String(parsed.getDate()).padStart(2, "0");
          const mm = String(parsed.getMonth() + 1).padStart(2, "0");
          const yyyy = parsed.getFullYear();
          return `${dd}.${mm}.${yyyy}`;
        }
      }
      return s;
    }

    function formatDisplayTime(val) {
      if (!val) return "";
      const s = String(val).trim();
      const mTime = s.match(/(\d{1,2}):(\d{2})(?::\d{2})?/);
      if (mTime) {
        return `${String(mTime[1]).padStart(2, "0")}:${mTime[2]}`;
      }
      if (s.indexOf("1899") !== -1 || s.indexOf("GMT") !== -1) {
        const parsed = new Date(s);
        if (!isNaN(parsed.getTime())) {
          const hh = String(parsed.getHours()).padStart(2, "0");
          const min = String(parsed.getMinutes()).padStart(2, "0");
          return `${hh}:${min}`;
        }
      }
      return s;
    }

    function parseRecordSortKey(rec) {
      const dStr = formatDisplayDate(rec["TARİH"] || "").trim();
      const tStr = formatDisplayTime(rec["ÇIKIŞ SAATİ"] || "00:00").trim();
      const mDmy = dStr.match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})$/);
      const mTime = tStr.match(/^(\d{1,2}):(\d{2})/);
      if (mDmy) {
        const hh = mTime ? Number(mTime[1]) : 0;
        const min = mTime ? Number(mTime[2]) : 0;
        return new Date(Number(mDmy[3]), Number(mDmy[2]) - 1, Number(mDmy[1]), hh, min).getTime();
      }
      const parsed = Date.parse(dStr);
      return isNaN(parsed) ? 0 : parsed;
    }

    function updateAutoSiraNo() {
      if (document.getElementById("editRowIndex").value !== "") return;
      let maxNum = 0;
      records.forEach(r => {
        const s = String(r["SIRA NO"] || "").trim().toUpperCase();
        const m = s.match(/^LOG-(\d+)$/);
        if (m) {
          const n = parseInt(m[1], 10);
          if (!isNaN(n) && n > maxNum) maxNum = n;
        }
      });
      document.getElementById("siraNo").value = `LOG-${maxNum + 1}`;
    }

    function populateDropdowns() {
      fillSelect("olayTuru", tanimlar.OLAY_TURU, "Olay Türü Seçin");
      fillSelect("kayitEdenPersonel", tanimlar.KAYIT_EDEN_PERSONEL, "Kayıt Eden Personel Seçin");

      fillSelect("filterOlayTuru", tanimlar.OLAY_TURU, "Tüm Olay Türleri", true);
      fillSelect("filterKayitEden", tanimlar.KAYIT_EDEN_PERSONEL, "Tüm Kayıt Edenler", true);

      const gBox = document.getElementById("gorevliPersonelContainer");
      const prevChecked = getSelectedGorevliPersonel().split(",").map(s => s.trim()).filter(Boolean);
      gBox.innerHTML = "";
      (tanimlar.GOREVLI_PERSONEL || []).forEach(p => {
        const lbl = document.createElement("label");
        lbl.className = "personel-item";
        const isChk = prevChecked.includes(p) ? "checked" : "";
        lbl.innerHTML = `<input type="checkbox" name="gorevliChk" value="${p}" ${isChk}> <span>${p}</span>`;
        gBox.appendChild(lbl);
      });
    }

    function fillSelect(id, items, placeholder, keepEmpty = false) {
      const sel = document.getElementById(id);
      const prev = sel.value;
      sel.innerHTML = `<option value="">${placeholder}</option>`;
      (items || []).forEach((item, idx) => {
        const opt = document.createElement("option");
        opt.value = `${item}__${idx}`;
        opt.setAttribute("data-val", item);
        opt.textContent = item;
        sel.appendChild(opt);
      });
      if (prev) {
        const matched = Array.from(sel.options).find(o => o.value === prev || o.getAttribute("data-val") === prev);
        if (matched) sel.value = matched.value;
        else if (keepEmpty) sel.value = "";
      } else if (keepEmpty) {
        sel.value = "";
      }
    }

    function getSelectValue(id) {
      const sel = document.getElementById(id);
      const opt = sel.options[sel.selectedIndex];
      if (!opt || !opt.value) return "";
      return opt.getAttribute("data-val") || opt.value;
    }

    function setSelectByText(id, val) {
      const sel = document.getElementById(id);
      const target = String(val || "").trim();
      if (!target) {
        sel.value = "";
        return;
      }
      const matched = Array.from(sel.options).find(o => o.getAttribute("data-val") === target || o.value === target);
      sel.value = matched ? matched.value : "";
    }

    function getSelectedGorevliPersonel() {
      return Array.from(document.querySelectorAll('input[name="gorevliChk"]:checked'))
        .map(cb => cb.value).join(", ");
    }

    function setSelectedGorevliPersonel(valStr) {
      const list = String(valStr || "").split(",").map(s => s.trim());
      document.querySelectorAll('input[name="gorevliChk"]').forEach(cb => {
        cb.checked = list.includes(cb.value);
      });
    }

    async function loadFromSheet() {
      const st = document.getElementById("syncStatus");
      st.textContent = "Senkronize ediliyor...";
      try {
        const res = await fetch(`${SCRIPT_URL}?action=getAll&t=${Date.now()}`);
        const data = await res.json();
        if (data.tanimlar) {
          if (data.tanimlar.OLAY_TURU?.length) tanimlar.OLAY_TURU = data.tanimlar.OLAY_TURU;
          if (data.tanimlar.GOREVLI_PERSONEL?.length) tanimlar.GOREVLI_PERSONEL = data.tanimlar.GOREVLI_PERSONEL;
          if (data.tanimlar.KAYIT_EDEN_PERSONEL?.length) tanimlar.KAYIT_EDEN_PERSONEL = data.tanimlar.KAYIT_EDEN_PERSONEL;
          populateDropdowns();
        }
        records = Array.isArray(data.records) ? data.records : [];
        st.textContent = `Çevrimiçi (${records.length} kayıt)`;
        updateAutoSiraNo();
        renderRecords();
      } catch (err) {
        st.textContent = "Bağlantı Hatası";
      }
    }

    async function handleFormSubmit(e) {
      e.preventDefault();
      const gorevliler = getSelectedGorevliPersonel();
      if (!gorevliler) {
        alert("Lütfen en az bir görevli personel seçiniz.");
        return;
      }

      const editIdx = document.getElementById("editRowIndex").value;
      const payload = {
        "SIRA NO": document.getElementById("siraNo").value.trim(),
        "TARİH": formatDisplayDate(document.getElementById("tarih").value),
        "OLAY TÜRÜ": getSelectValue("olayTuru"),
        "OLAY YERİ": document.getElementById("olayYeri").value.trim(),
        "OLAY YERİ ADRESİ": document.getElementById("olayYeriAdresi").value.trim(),
        "ÇIKIŞ SAATİ": formatDisplayTime(document.getElementById("cikisSaati").value),
        "DÖNÜŞ SAATİ": formatDisplayTime(document.getElementById("donusSaati").value),
        "GÖREVLİ PERSONELLER": gorevliler,
        "KAYIT EDEN PERSONEL": getSelectValue("kayitEdenPersonel"),
        "AÇIKLAMA": document.getElementById("aciklama").value.trim(),
        "RAPOR": document.getElementById("rapor").value.trim()
      };

      if (editIdx !== "") {
        pendingAction = { type: "saveEdit", rowIndex: Number(editIdx), payload };
        openAuthModal("Değişikliği Kaydetmek İçin Şifre");
        return;
      }

      await sendToSheet("add", payload);
      resetForm();
    }

    async function sendToSheet(action, payload, rowIndex = null) {
      const st = document.getElementById("syncStatus");
      st.textContent = "İşleniyor...";
      try {
        await fetch(SCRIPT_URL, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify({ action, rowIndex, data: payload })
        });
        setTimeout(() => loadFromSheet(), 900);
      } catch (err) {
        alert("Google Sheet'e gönderilirken hata oluştu.");
        st.textContent = "Hata";
      }
    }

    function startEdit(rowIndex) {
      const rec = records.find(r => r._rowIndex === rowIndex);
      if (!rec) return;

      document.getElementById("editRowIndex").value = rowIndex;
      document.getElementById("formTitle").textContent = `KAYIT DÜZENLE (${rec["SIRA NO"] || ""})`;
      document.getElementById("siraNo").value = rec["SIRA NO"] || "";

      const cleanDate = formatDisplayDate(rec["TARİH"] || "").trim();
      const dmy = cleanDate.match(/^(\d{2})\.(\d{2})\.(\d{4})$/);
      document.getElementById("tarih").value = dmy ? `${dmy[3]}-${dmy[2]}-${dmy[1]}` : cleanDate;

      setSelectByText("olayTuru", rec["OLAY TÜRÜ"] || "");
      document.getElementById("olayYeri").value = rec["OLAY YERİ"] || "";
      document.getElementById("olayYeriAdresi").value = rec["OLAY YERİ ADRESİ"] || "";
      document.getElementById("cikisSaati").value = formatDisplayTime(rec["ÇIKIŞ SAATİ"] || "");
      document.getElementById("donusSaati").value = formatDisplayTime(rec["DÖNÜŞ SAATİ"] || "");
      setSelectedGorevliPersonel(rec["GÖREVLİ PERSONELLER"] || "");
      setSelectByText("kayitEdenPersonel", rec["KAYIT EDEN PERSONEL"] || "");
      document.getElementById("aciklama").value = rec["AÇIKLAMA"] || "";
      document.getElementById("rapor").value = rec["RAPOR"] || "";

      document.getElementById("submitBtn").textContent = "✅ Değişikliği Kaydet";
      document.getElementById("cancelEditBtn").style.display = "inline-flex";
      document.getElementById("logForm").scrollIntoView({ behavior: "smooth" });
    }

    function resetForm() {
      document.getElementById("logForm").reset();
      document.getElementById("editRowIndex").value = "";
      document.getElementById("formTitle").textContent = "YENİ GÜNLÜK LOG KAYDI";
      document.getElementById("submitBtn").textContent = "💾 Kaydet";
      document.getElementById("cancelEditBtn").style.display = "none";
      setSelectedGorevliPersonel("");
      setTodayAndTimeDefaults();
      updateAutoSiraNo();
    }

    function requestProtectedAction(type, rowIndex = null) {
      pendingAction = { type, rowIndex };
      const titles = {
        delete: "Kaydı Silmek İçin Şifre",
        pdf: "PDF Çıktısı İçin Şifre",
        excel: "Excel Çıktısı İçin Şifre"
      };
      openAuthModal(titles[type] || "Yetkili Şifresi");
    }

    function openAuthModal(title) {
      document.getElementById("authModalTitle").textContent = title;
      const inp = document.getElementById("authPasswordInput");
      inp.value = "";
      document.getElementById("authModal").style.display = "flex";
      setTimeout(() => inp.focus(), 100);
    }

    function closeAuthModal() {
      document.getElementById("authModal").style.display = "none";
      pendingAction = null;
    }

    async function confirmProtectedAction() {
      const val = document.getElementById("authPasswordInput").value;
      if (!verifyPass(val)) {
        alert("Hatalı şifre!");
        document.getElementById("authPasswordInput").value = "";
        return;
      }
      const act = pendingAction;
      closeAuthModal();
      if (!act) return;

      if (act.type === "saveEdit") {
        await sendToSheet("update", act.payload, act.rowIndex);
        resetForm();
      } else if (act.type === "delete") {
        await sendToSheet("delete", {}, act.rowIndex);
      } else if (act.type === "pdf") {
        window.print();
      } else if (act.type === "excel") {
        exportToExcel();
      }
    }

    function getFilteredRecords() {
      const q = (document.getElementById("searchInput").value || "").toLowerCase().trim();
      const fOlay = getSelectValue("filterOlayTuru");
      const fKayitEden = getSelectValue("filterKayitEden");

      return records
        .filter(r => {
          if (fOlay && r["OLAY TÜRÜ"] !== fOlay) return false;
          if (fKayitEden && r["KAYIT EDEN PERSONEL"] !== fKayitEden) return false;
          if (q) {
            const hay = Object.values(r).join(" ").toLowerCase();
            if (!hay.includes(q)) return false;
          }
          return true;
        })
        .sort((a, b) => {
          const rowDiff = (Number(b._rowIndex) || 0) - (Number(a._rowIndex) || 0);
          if (rowDiff !== 0) return rowDiff;
          return parseRecordSortKey(b) - parseRecordSortKey(a);
        });
    }

    function clearFilters() {
      document.getElementById("searchInput").value = "";
      document.getElementById("filterOlayTuru").value = "";
      document.getElementById("filterKayitEden").value = "";
      renderRecords();
    }

    function renderRecords() {
      const list = getFilteredRecords();
      document.getElementById("totalCount").textContent = list.length;
      const container = document.getElementById("recordsList");

      if (list.length === 0) {
        container.innerHTML = `<div style="text-align:center;color:#64748b;padding:12px;">Kayıt bulunamadı.</div>`;
        return;
      }

      container.innerHTML = list.map(r => {
        const cleanDate = formatDisplayDate(r["TARİH"] || "") || "-";
        const cleanCikis = formatDisplayTime(r["ÇIKIŞ SAATİ"] || "") || "-";
        const cleanDonus = formatDisplayTime(r["DÖNÜŞ SAATİ"] || "") || "-";
        return `
        <div class="record-card">
          <div class="record-top">
            <div>
              <span class="sira-tag">${r["SIRA NO"] || "-"}</span>
              <strong style="margin-left:4px;">${cleanDate}</strong>
            </div>
            <span class="olay-pill">${r["OLAY TÜRÜ"] || "-"}</span>
          </div>
          <div class="record-meta">
            <b>Olay Yeri:</b> ${r["OLAY YERİ"] || "-"}<br>
            <b>Adres:</b> ${r["OLAY YERİ ADRESİ"] || "-"}<br>
            <b>Çıkış / Dönüş:</b> ${cleanCikis} / ${cleanDonus}<br>
            <b>Görevli Personeller:</b> ${r["GÖREVLİ PERSONELLER"] || "-"}<br>
            <b>Kayıt Eden:</b> ${r["KAYIT EDEN PERSONEL"] || "-"}<br>
            ${r["AÇIKLAMA"] ? `<b>Açıklama:</b> ${r["AÇIKLAMA"]}<br>` : ""}
            ${r["RAPOR"] ? `<b>Rapor:</b> ${r["RAPOR"]}` : ""}
          </div>
          <div class="record-actions no-print">
            <button type="button" class="btn-outline btn-sm" onclick="startEdit(${r._rowIndex})">✏️ Düzenle</button>
            <button type="button" class="btn-red btn-sm" onclick="requestProtectedAction('delete', ${r._rowIndex})">🗑️ Sil</button>
          </div>
        </div>
      `;
      }).join("");
    }

    function exportToExcel() {
      const list = getFilteredRecords().map(r => ({
        "SIRA NO": r["SIRA NO"] || "",
        "TARİH": formatDisplayDate(r["TARİH"] || ""),
        "OLAY TÜRÜ": r["OLAY TÜRÜ"] || "",
        "OLAY YERİ": r["OLAY YERİ"] || "",
        "OLAY YERİ ADRESİ": r["OLAY YERİ ADRESİ"] || "",
        "ÇIKIŞ SAATİ": formatDisplayTime(r["ÇIKIŞ SAATİ"] || ""),
        "DÖNÜŞ SAATİ": formatDisplayTime(r["DÖNÜŞ SAATİ"] || ""),
        "GÖREVLİ PERSONELLER": r["GÖREVLİ PERSONELLER"] || "",
        "KAYIT EDEN PERSONEL": r["KAYIT EDEN PERSONEL"] || "",
        "AÇIKLAMA": r["AÇIKLAMA"] || "",
        "RAPOR": r["RAPOR"] || ""
      }));
      const ws = XLSX.utils.json_to_sheet(list);
      const wb = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(wb, ws, "Gunluk_Log_Kayitlari");
      XLSX.writeFile(wb, `Gunluk_Log_Kayitlari_${new Date().toISOString().slice(0, 10)}.xlsx`);
    }

    window.addEventListener("DOMContentLoaded", () => {
      document.getElementById("searchInput").value = "";
      setTodayAndTimeDefaults();
      updateAutoSiraNo();
      populateDropdowns();
      loadFromSheet();
    });
  </script>
</body>
</html>
