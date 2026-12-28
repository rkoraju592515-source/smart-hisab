<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#146c54" />
  <link rel="manifest" href="manifest.webmanifest" />
  <link rel="icon" type="image/png" sizes="192x192" href="icon-192.png" />
  <link rel="apple-touch-icon" href="icon-192.png" />
  <title>Smart Hisab Pro</title>
  <style>
    :root {
      --primary: #146c54;
      --primary-dark: #0e4e3d;
      --bg: #f3f7f5;
      --card: #ffffff;
      --text: #16231e;
      --muted: #5c6f67;
      --danger: #c62828;
      --ok: #1b5e20;
      --border: #dce5e0;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, "Noto Sans Bengali", "Noto Sans Devanagari", sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding-bottom: 48px; }
    header {
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));
      color: #fff; padding: 18px 16px 22px; position: sticky; top: 0; z-index: 10;
    }
    header h1 { margin: 0 0 12px; font-size: 1.25rem; }
    .top-bar { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }
    .top-bar select, .top-bar input, .top-bar button {
      border: none; border-radius: 8px; padding: 7px 10px; font-size: 0.9rem;
    }
    .top-bar button { background: rgba(255,255,255,0.18); color: #fff; cursor: pointer; font-weight: 600; }
    .stats { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; }
    .stat { background: rgba(255,255,255,0.14); border-radius: 12px; padding: 10px 12px; }
    .stat small { opacity: 0.9; display: block; }
    .stat strong { font-size: 1.15rem; }
    main { max-width: 720px; margin: 14px auto; padding: 0 12px; display: grid; gap: 12px; }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 14px; }
    .card h2 { margin: 0 0 10px; font-size: 1.05rem; }
    .row { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 8px; }
    input, select {
      width: 100%; padding: 10px 12px; border: 1px solid var(--border); border-radius: 10px; font-size: 0.95rem;
    }
    .half { flex: 1 1 160px; }
    button.btn {
      background: var(--primary); color: #fff; border: none; border-radius: 10px;
      padding: 10px 14px; font-weight: 600; cursor: pointer; width: 100%;
    }
    button.btn.secondary { background: #2e7d32; width: auto; flex: 1; }
    button.btn.outline { background: #fff; color: var(--primary); border: 1px solid var(--primary); width: auto; flex: 1; }
    button.btn.danger { background: var(--danger); }
    .chips { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 8px; }
    .chip {
      background: #e9f2ee; color: var(--primary-dark); padding: 6px 10px; border-radius: 999px;
      font-size: 0.85rem; display: inline-flex; align-items: center; gap: 6px;
    }
    .chip button { border: none; background: none; color: var(--danger); font-weight: 700; cursor: pointer; }
    .split-list { display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 6px; margin: 8px 0; }
    .split-item { border: 1px solid var(--border); border-radius: 8px; padding: 6px 8px; font-size: 0.88rem; }
    .expense-item { border-bottom: 1px solid var(--border); padding: 10px 0; display: flex; justify-content: space-between; gap: 10px; }
    .expense-item:last-child { border-bottom: none; }
    .muted { color: var(--muted); font-size: 0.86rem; }
    .pos { color: var(--ok); font-weight: 700; }
    .neg { color: var(--danger); font-weight: 700; }
    #lockScreen {
      position: fixed; inset: 0; background: var(--primary-dark); color: #fff;
      display: none; align-items: center; justify-content: center; z-index: 99; padding: 20px;
    }
    .lock-box { background: #fff; color: var(--text); padding: 20px; border-radius: 14px; width: 100%; max-width: 340px; }
  </style>
</head>
<body>
  <div id="lockScreen">
    <div class="lock-box">
      <h2 id="tLockTitle">PIN লক</h2>
      <p class="muted" id="tLockDesc">Smart Hisab খুলতে PIN দিন</p>
      <input type="password" id="unlockPin" maxlength="6" />
      <button class="btn" style="margin-top:10px" id="tUnlockBtn" onclick="unlockApp()">আনলক করুন</button>
    </div>
  </div>

  <header>
    <h1 id="tTitle">🏠 Smart Hisab — মেস হিসাব Pro</h1>
    <div class="top-bar">
      <select id="langSelect" onchange="onLangChange()" title="Language">
        <option value="bn">বাংলা</option>
        <option value="en">English</option>
        <option value="hi">हिन्दी</option>
      </select>
      <input type="month" id="monthPicker" onchange="renderAll()" />
      <select id="currencySelect" onchange="onCurrencyChange()">
        <option value="AED">AED</option>
        <option value="BDT">BDT</option>
        <option value="INR">INR</option>
        <option value="USD">USD</option>
      </select>
      <input type="number" step="0.01" id="rateInput" value="1" style="width:86px" onchange="saveRate()" />
      <button id="tPinBtn" onclick="togglePinSetup()">PIN</button>
    </div>
    <div class="stats">
      <div class="stat"><small id="tTotalExp">মোট খরচ</small><strong id="totalExpense">0.00</strong></div>
      <div class="stat"><small id="tAvgExp">জনপ্রতি (গড়)</small><strong id="avgExpense">0.00</strong></div>
      <div class="stat"><small id="tMembersCount">সদস্য সংখ্যা</small><strong id="memberCount">0</strong></div>
      <div class="stat"><small id="tTotalDep">মোট জমা</small><strong id="totalDeposit">0.00</strong></div>
    </div>
  </header>

  <main>
    <section class="card">
      <h2 id="tMembersTitle">👥 সদস্য ও জমা</h2>
      <div class="row">
        <input class="half" id="memberName" />
        <input class="half" type="number" step="0.01" id="memberDeposit" />
      </div>
      <button class="btn" id="tAddMember" onclick="addMember()">যোগ করুন</button>
      <div class="chips" id="memberChips"></div>
    </section>

    <section class="card">
      <h2 id="tAddExpTitle">➕ নতুন খরচ</h2>
      <div class="row"><input id="expDesc" /></div>
      <div class="row">
        <input class="half" type="number" step="0.01" id="expAmount" />
        <input class="half" type="date" id="expDate" />
      </div>
      <div class="row">
        <select class="half" id="expCategory"></select>
        <select class="half" id="expPayer"></select>
      </div>
      <div class="row">
        <select id="splitMode" onchange="renderSplitInputs()"></select>
      </div>
      <div class="split-list" id="splitBox"></div>
      <button class="btn" id="tAddExpBtn" onclick="addExpense()">খরচ যোগ করুন</button>
    </section>

    <section class="card">
      <h2 id="tBalTitle">⚖️ কে কত পাবে / দেবে</h2>
      <div id="balanceList" class="muted"></div>
    </section>

    <section class="card">
      <h2 id="tSettleTitle">💸 কে কাকে কত দেবে</h2>
      <div id="settlementList" class="muted"></div>
      <div class="row" style="margin-top:10px">
        <button class="btn secondary" id="tWaBtn" onclick="shareWhatsApp()">WhatsApp</button>
        <button class="btn outline" id="tCopyBtn" onclick="copySummary()">কপি</button>
      </div>
    </section>

    <section class="card">
      <h2 id="tListTitle">📋 খরচের তালিকা</h2>
      <div class="row">
        <input class="half" id="searchInput" oninput="renderExpenses()" />
        <select class="half" id="filterCategory" onchange="renderExpenses()"></select>
      </div>
      <div class="muted" id="expenseMeta"></div>
      <div id="expenseList"></div>
    </section>

    <section class="card">
      <h2 id="tBackupTitle">💾 ব্যাকআপ ও রিসেট</h2>
      <div class="row">
        <button class="btn outline" id="tJsonExp" onclick="exportJSON()">JSON</button>
        <button class="btn outline" id="tCsvExp" onclick="exportCSV()">CSV</button>
        <button class="btn outline" id="tJsonImp" onclick="document.getElementById('importFile').click()">Restore</button>
        <input type="file" id="importFile" accept=".json" style="display:none" onchange="importJSON(event)" />
      </div>
      <button class="btn danger" style="margin-top:8px" id="tResetBtn" onclick="resetMonthData()">Reset</button>
    </section>
  </main>

  <script>
    const STORAGE_KEY = "smart_hisab_pro_multilang_v1";
    const defaultRates = { AED: 1, BDT: 33, INR: 23, USD: 0.272 };

    const I18N = {
      bn: {
        title: "🏠 Smart Hisab — মেস হিসাব Pro",
        totalExp: "মোট খরচ", avgExp: "জনপ্রতি (গড়)", membersCount: "সদস্য সংখ্যা", totalDep: "মোট জমা",
        membersTitle: "👥 সদস্য ও জমা", memberPh: "সদস্যের নাম", depositPh: "জমা/অ্যাডভান্স (AED)", addMember: "যোগ করুন",
        noMembers: "প্রথমে সদস্যদের নাম যোগ করুন।", noMemberShort: "কোনো সদস্য নেই।",
        addExpTitle: "➕ নতুন খরচ", descPh: "বিবরণ (যেমন: চাল ও মাছ)", amountPh: "টাকা (AED)", addExpBtn: "খরচ যোগ করুন",
        splitEqual: "সমান ভাগ (Equal)", splitCustom: "অনুপাত/ওজন ভিত্তিক ভাগ (Custom)",
        cats: { market: "বাজার", rent: "ভাড়া", utility: "বিদ্যুৎ/পানি", net: "ইন্টারনেট/গ্যাস", other: "অন্যান্য" },
        allCats: "সব ক্যাটাগরি", payerPh: "বাছাই করুন",
        balTitle: "⚖️ কে কত পাবে / দেবে", get: "পাবে", give: "দেবে",
        settleTitle: "💸 কে কাকে কত দেবে", noSettle: "কারও কাউকে কিছু দিতে হবে না।",
        waBtn: "WhatsApp-এ শেয়ার", copyBtn: "কপি করুন", copied: "সারসংক্ষেপ কপি হয়েছে।",
        listTitle: "📋 খরচের তালিকা", searchPh: "খুঁজুন: বিবরণ, নাম বা টাকা",
        meta: (n, sum) => `${n}টি খরচ · মোট ${sum}`, del: "মুছুন", noExp: "কোনো খরচ পাওয়া যায়নি।",
        backupTitle: "💾 ব্যাকআপ ও রিসেট", jsonExp: "JSON ব্যাকআপ", csvExp: "CSV ডাউনলোড", jsonImp: "JSON রিস্টোর",
        resetBtn: "🗑️ চলতি মাসের ডেটা রিসেট করুন",
        lockTitle: "PIN লক", lockDesc: "Smart Hisab খুলতে PIN দিন", lockPh: "PIN লিখুন", unlockBtn: "আনলক করুন",
        pinSet: "PIN সেট হয়েছে।", pinOff: "PIN বন্ধ করা হয়েছে।", wrongPin: "ভুল PIN",
        needMember: "সদস্যের নাম দিন।", dupMember: "এই নামে সদস্য ইতিমধ্যে আছে।",
        needExp: "বিবরণ, টাকা এবং সদস্য দিন।", needSplit: "অন্তত একজন সদস্য নির্বাচন করুন।", needWeight: "অনুপাত ০-এর বেশি হতে হবে।",
        restored: "ব্যাকআপ রিস্টোর হয়েছে।", badJson: "সঠিক JSON ফাইল নয়।",
        confirmReset: (k) => `${k} মাসের সব ডেটা মুছে ফেলবেন?`,
        summaryHdr: (k, total, cnt) => [`🏠 Smart Hisab (${k})`, `মোট খরচ: ${total}`, `সদস্য: ${cnt}`, "", "💸 সেটেলমেন্ট:"],
        unitPeople: (n) => `${n} জন`
      },
      en: {
        title: "🏠 Smart Hisab — Mess Expense Pro",
        totalExp: "Total Expense", avgExp: "Per Person (Avg)", membersCount: "Members", totalDep: "Total Deposit",
        membersTitle: "👥 Members & Deposit", memberPh: "Member name", depositPh: "Deposit/Advance (AED)", addMember: "Add",
        noMembers: "Add member names first.", noMemberShort: "No members.",
        addExpTitle: "➕ Add Expense", descPh: "Description (e.g. Rice & Fish)", amountPh: "Amount (AED)", addExpBtn: "Add Expense",
        splitEqual: "Equal Split", splitCustom: "Custom Weight Split",
        cats: { market: "Market", rent: "Rent", utility: "Utility", net: "Internet/Gas", other: "Other" },
        allCats: "All Categories", payerPh: "Select payer",
        balTitle: "⚖️ Net Balance", get: "Gets", give: "Owes",
        settleTitle: "💸 Settlements", noSettle: "No settlements needed.",
        waBtn: "Share WhatsApp", copyBtn: "Copy", copied: "Summary copied.",
        listTitle: "📋 Expense List", searchPh: "Search: description, name or amount",
        meta: (n, sum) => `${n} expenses · Total ${sum}`, del: "Delete", noExp: "No expenses found.",
        backupTitle: "💾 Backup & Reset", jsonExp: "JSON Backup", csvExp: "CSV Export", jsonImp: "JSON Restore",
        resetBtn: "🗑️ Reset Current Month",
        lockTitle: "PIN Lock", lockDesc: "Enter PIN to unlock Smart Hisab", lockPh: "Enter PIN", unlockBtn: "Unlock",
        pinSet: "PIN saved.", pinOff: "PIN disabled.", wrongPin: "Wrong PIN",
        needMember: "Enter member name.", dupMember: "Member already exists.",
        needExp: "Enter description, amount and payer.", needSplit: "Select at least one member.", needWeight: "Weight must be > 0.",
        restored: "Backup restored.", badJson: "Invalid JSON file.",
        confirmReset: (k) => `Delete all data for ${k}?`,
        summaryHdr: (k, total, cnt) => [`🏠 Smart Hisab (${k})`, `Total: ${total}`, `Members: ${cnt}`, "", "💸 Settlements:"],
        unitPeople: (n) => `${n}`
      },
      hi: {
        title: "🏠 Smart Hisab — रूम/मेस हिसाब Pro",
        totalExp: "कुल खर्च", avgExp: "प्रति व्यक्ति (औसत)", membersCount: "सदस्य", totalDep: "कुल जमा",
        membersTitle: "👥 सदस्य और जमा", memberPh: "सदस्य का नाम", depositPh: "जमा/एडवांस (AED)", addMember: "जोड़ें",
        noMembers: "पहले सदस्यों के नाम जोड़ें।", noMemberShort: "कोई सदस्य नहीं।",
        addExpTitle: "➕ नया खर्च", descPh: "विवरण (जैसे: चावल और मछली)", amountPh: "रकम (AED)", addExpBtn: "खर्च जोड़ें",
        splitEqual: "बराबर हिस्सा (Equal)", splitCustom: "अनुपात/वेट के अनुसार (Custom)",
        cats: { market: "बाज़ार", rent: "किराया", utility: "बिजली/पानी", net: "इंटरनेट/गैस", other: "अन्य" },
        allCats: "सभी श्रेणियाँ", payerPh: "चुनें",
        balTitle: "⚖️ कौन पाएगा / देगा", get: "पाएगा", give: "देगा",
        settleTitle: "💸 सेटलमेंट", noSettle: "किसी को कुछ देना नहीं है।",
        waBtn: "WhatsApp शेयर", copyBtn: "कॉपी करें", copied: "सारांश कॉपी हो गया।",
        listTitle: "📋 खर्च की सूची", searchPh: "खोजें: विवरण, नाम या रकम",
        meta: (n, sum) => `${n} खर्च · कुल ${sum}`, del: "हटाएं", noExp: "कोई खर्च नहीं मिला।",
        backupTitle: "💾 बैकअप और रीसेट", jsonExp: "JSON बैकअप", csvExp: "CSV डाउनलोड", jsonImp: "JSON रीस्टोर",
        resetBtn: "🗑️ इस महीने का डेटा रीसेट करें",
        lockTitle: "PIN लॉक", lockDesc: "Smart Hisab खोलने के लिए PIN डालें", lockPh: "PIN लिखें", unlockBtn: "अनलॉक करें",
        pinSet: "PIN सेव हो गया।", pinOff: "PIN बंद हो गया।", wrongPin: "गलत PIN",
        needMember: "सदस्य का नाम लिखें।", dupMember: "यह नाम पहले से मौजूद है।",
        needExp: "विवरण, रकम और सदस्य चुनें।", needSplit: "कम से कम एक सदस्य चुनें।", needWeight: "अनुपात 0 से अधिक होना चाहिए।",
        restored: "बैकअप रीस्टोर हो गया।", badJson: "सही JSON फ़ाइल नहीं है।",
        confirmReset: (k) => `${k} महीने का सारा डेटा हटा दें?`,
        summaryHdr: (k, total, cnt) => [`🏠 Smart Hisab (${k})`, `कुल खर्च: ${total}`, `सदस्य: ${cnt}`, "", "💸 सेटलमेंट:"],
        unitPeople: (n) => `${n}`
      }
    };

    let state = loadState();
    function loadState() {
      try { const raw = localStorage.getItem(STORAGE_KEY); if (raw) return JSON.parse(raw); } catch (e) {}
      return { lang: "bn", pin: "", rates: { ...defaultRates }, months: {} };
    }
    function saveState() { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }
    function T() { return I18N[state.lang] || I18N.bn; }
    function currentMonthKey() { return document.getElementById("monthPicker").value || new Date().toISOString().slice(0, 7); }
    function ensureMonth(key) {
      if (!state.months[key]) state.months[key] = { members: [], expenses: [] };
      return state.months[key];
    }
    function getRate() {
      const cur = document.getElementById("currencySelect").value;
      const custom = parseFloat(document.getElementById("rateInput").value);
      return Number.isFinite(custom) && custom > 0 ? custom : (state.rates[cur] || 1);
    }
    function onCurrencyChange() {
      const cur = document.getElementById("currencySelect").value;
      document.getElementById("rateInput").value = state.rates[cur] ?? 1;
      renderAll();
    }
    function saveRate() {
      const cur = document.getElementById("currencySelect").value;
      const val = parseFloat(document.getElementById("rateInput").value);
      if (Number.isFinite(val) && val > 0) { state.rates[cur] = val; saveState(); renderAll(); }
    }
    function fmt(aedAmount) {
      const cur = document.getElementById("currencySelect").value;
      return `${cur} ${((Number(aedAmount) || 0) * getRate()).toFixed(2)}`;
    }
    function onLangChange() {
      state.lang = document.getElementById("langSelect").value;
      document.documentElement.lang = state.lang;
      saveState();
      applyStaticTexts();
      renderAll();
    }
    function applyStaticTexts() {
      const t = T();
      document.getElementById("tTitle").textContent = t.title;
      document.getElementById("tTotalExp").textContent = t.totalExp;
      document.getElementById("tAvgExp").textContent = t.avgExp;
      document.getElementById("tMembersCount").textContent = t.membersCount;
      document.getElementById("tTotalDep").textContent = t.totalDep;
      document.getElementById("tMembersTitle").textContent = t.membersTitle;
      document.getElementById("memberName").placeholder = t.memberPh;
      document.getElementById("memberDeposit").placeholder = t.depositPh;
      document.getElementById("tAddMember").textContent = t.addMember;
      document.getElementById("tAddExpTitle").textContent = t.addExpTitle;
      document.getElementById("expDesc").placeholder = t.descPh;
      document.getElementById("expAmount").placeholder = t.amountPh;
      document.getElementById("tAddExpBtn").textContent = t.addExpBtn;
      document.getElementById("tBalTitle").textContent = t.balTitle;
      document.getElementById("tSettleTitle").textContent = t.settleTitle;
      document.getElementById("tWaBtn").textContent = t.waBtn;
      document.getElementById("tCopyBtn").textContent = t.copyBtn;
      document.getElementById("tListTitle").textContent = t.listTitle;
      document.getElementById("searchInput").placeholder = t.searchPh;
      document.getElementById("tBackupTitle").textContent = t.backupTitle;
      document.getElementById("tJsonExp").textContent = t.jsonExp;
      document.getElementById("tCsvExp").textContent = t.csvExp;
      document.getElementById("tJsonImp").textContent = t.jsonImp;
      document.getElementById("tResetBtn").textContent = t.resetBtn;
      document.getElementById("tLockTitle").textContent = t.lockTitle;
      document.getElementById("tLockDesc").textContent = t.lockDesc;
      document.getElementById("unlockPin").placeholder = t.lockPh;
      document.getElementById("tUnlockBtn").textContent = t.unlockBtn;

      const splitSel = document.getElementById("splitMode");
      const prevSplit = splitSel.value || "equal";
      splitSel.innerHTML = `<option value="equal">${t.splitEqual}</option><option value="custom">${t.splitCustom}</option>`;
      splitSel.value = prevSplit;

      const catSel = document.getElementById("expCategory");
      const prevCat = catSel.value || "market";
      catSel.innerHTML = Object.entries(t.cats).map(([k, v]) => `<option value="${k}">${v}</option>`).join("");
      catSel.value = prevCat;

      const filterSel = document.getElementById("filterCategory");
      const prevFilter = filterSel.value || "ALL";
      filterSel.innerHTML = `<option value="ALL">${t.allCats}</option>` + Object.entries(t.cats).map(([k, v]) => `<option value="${k}">${v}</option>`).join("");
      filterSel.value = prevFilter;
    }
    function togglePinSetup() {
      const t = T();
      const next = prompt(t.lockDesc, state.pin || "");
      if (next === null) return;
      state.pin = next.trim();
      saveState();
      alert(state.pin ? t.pinSet : t.pinOff);
    }
    function unlockApp() {
      if (document.getElementById("unlockPin").value.trim() === state.pin) document.getElementById("lockScreen").style.display = "none";
      else alert(T().wrongPin);
    }
    function addMember() {
      const t = T();
      const name = document.getElementById("memberName").value.trim();
      const deposit = parseFloat(document.getElementById("memberDeposit").value) || 0;
      if (!name) return alert(t.needMember);
      const m = ensureMonth(currentMonthKey());
      if (m.members.some(x => x.name === name)) return alert(t.dupMember);
      m.members.push({ id: crypto.randomUUID(), name, deposit });
      document.getElementById("memberName").value = "";
      document.getElementById("memberDeposit").value = "";
      saveState(); renderAll();
    }
    function removeMember(id) {
      const m = ensureMonth(currentMonthKey());
      m.members = m.members.filter(x => x.id !== id);
      saveState(); renderAll();
    }
    function renderSplitInputs() {
      const m = ensureMonth(currentMonthKey());
      const mode = document.getElementById("splitMode").value;
      const box = document.getElementById("splitBox");
      if (!m.members.length) { box.innerHTML = `<span class="muted">${T().noMembers}</span>`; return; }
      box.innerHTML = m.members.map(mem => `
        <label class="split-item">
          <input type="checkbox" class="split-check" data-id="${mem.id}" checked /> ${mem.name}
          ${mode === "custom" ? `<input type="number" step="0.5" min="0" value="1" class="split-weight" data-id="${mem.id}" style="margin-top:4px;padding:4px" />` : ""}
        </label>
      `).join("");
    }
    function addExpense() {
      const t = T();
      const desc = document.getElementById("expDesc").value.trim();
      const amount = parseFloat(document.getElementById("expAmount").value);
      const date = document.getElementById("expDate").value || new Date().toISOString().slice(0, 10);
      const category = document.getElementById("expCategory").value;
      const payerId = document.getElementById("expPayer").value;
      const mode = document.getElementById("splitMode").value;
      const m = ensureMonth(currentMonthKey());
      if (!desc || !Number.isFinite(amount) || amount <= 0 || !payerId) return alert(t.needExp);
      const checked = [...document.querySelectorAll(".split-check:checked")].map(el => el.dataset.id);
      if (!checked.length) return alert(t.needSplit);
      const weights = {}; let sumWeight = 0;
      checked.forEach(id => {
        const w = mode === "custom" ? (parseFloat(document.querySelector(`.split-weight[data-id="${id}"]`)?.value) || 0) : 1;
        weights[id] = w; sumWeight += w;
      });
      if (sumWeight <= 0) return alert(t.needWeight);
      m.expenses.unshift({ id: crypto.randomUUID(), desc, amount, date, category, payerId, participants: checked, weights, sumWeight });
      document.getElementById("expDesc").value = "";
      document.getElementById("expAmount").value = "";
      saveState(); renderAll();
    }
    function deleteExpense(id) {
      const m = ensureMonth(currentMonthKey());
      m.expenses = m.expenses.filter(e => e.id !== id);
      saveState(); renderAll();
    }
    function computeBalances(m) {
      const bal = {};
      m.members.forEach(mem => { bal[mem.id] = Number(mem.deposit) || 0; });
      m.expenses.forEach(exp => {
        if (bal[exp.payerId] !== undefined) bal[exp.payerId] += exp.amount;
        exp.participants.forEach(pid => {
          if (bal[pid] !== undefined) bal[pid] -= exp.amount * ((exp.weights?.[pid] ?? 1) / (exp.sumWeight || exp.participants.length));
        });
      });
      return bal;
    }
    function computeSettlements(m, bal) {
      const creditors = [], debtors = [];
      m.members.forEach(mem => {
        const v = +(bal[mem.id] || 0).toFixed(2);
        if (v > 0.01) creditors.push({ name: mem.name, amt: v });
        else if (v < -0.01) debtors.push({ name: mem.name, amt: -v });
      });
      const tx = []; let i = 0, j = 0;
      while (i < debtors.length && j < creditors.length) {
        const pay = Math.min(debtors[i].amt, creditors[j].amt);
        tx.push(`${debtors[i].name} → ${creditors[j].name}: ${fmt(pay)}`);
        debtors[i].amt -= pay; creditors[j].amt -= pay;
        if (debtors[i].amt < 0.01) i++;
        if (creditors[j].amt < 0.01) j++;
      }
      return tx;
    }
    function renderAll() {
      const t = T();
      const m = ensureMonth(currentMonthKey());
      const totalExp = m.expenses.reduce((s, e) => s + e.amount, 0);
      const totalDep = m.members.reduce((s, mem) => s + (Number(mem.deposit) || 0), 0);
      document.getElementById("totalExpense").textContent = fmt(totalExp);
      document.getElementById("avgExpense").textContent = fmt(m.members.length ? totalExp / m.members.length : 0);
      document.getElementById("memberCount").textContent = t.unitPeople(m.members.length);
      document.getElementById("totalDeposit").textContent = fmt(totalDep);

      document.getElementById("memberChips").innerHTML = m.members.map(mem =>
        `<span class="chip">${mem.name} (${fmt(mem.deposit || 0)}) <button onclick="removeMember('${mem.id}')">×</button></span>`
      ).join("") || `<span class="muted">${t.noMembers}</span>`;

      const payerSel = document.getElementById("expPayer");
      const prevPayer = payerSel.value;
      payerSel.innerHTML = m.members.length
        ? m.members.map(mem => `<option value="${mem.id}">${mem.name}</option>`).join("")
        : `<option value="">${t.payerPh}</option>`;
      if (m.members.some(mem => mem.id === prevPayer)) payerSel.value = prevPayer;

      renderSplitInputs();
      const bal = computeBalances(m);
      document.getElementById("balanceList").innerHTML = m.members.length
        ? m.members.map(mem => {
            const v = bal[mem.id] || 0;
            return `<div class="expense-item"><span>${mem.name}</span><span class="${v >= 0 ? "pos" : "neg"}">${v >= 0 ? `${t.get} ${fmt(v)}` : `${t.give} ${fmt(Math.abs(v))}`}</span></div>`;
          }).join("")
        : t.noMemberShort;

      const tx = computeSettlements(m, bal);
      document.getElementById("settlementList").innerHTML = tx.length
        ? tx.map(line => `<div class="expense-item">${line}</div>`).join("")
        : t.noSettle;
      renderExpenses();
    }
    function renderExpenses() {
      const t = T();
      const m = ensureMonth(currentMonthKey());
      const q = (document.getElementById("searchInput").value || "").toLowerCase();
      const cat = document.getElementById("filterCategory").value;
      const nameById = Object.fromEntries(m.members.map(mem => [mem.id, mem.name]));
      const list = m.expenses.filter(e => {
        const payerName = (nameById[e.payerId] || "").toLowerCase();
        return (cat === "ALL" || e.category === cat) &&
          (!q || e.desc.toLowerCase().includes(q) || payerName.includes(q) || String(e.amount).includes(q));
      });
      const sum = list.reduce((s, e) => s + e.amount, 0);
      document.getElementById("expenseMeta").textContent = t.meta(list.length, fmt(sum));
      document.getElementById("expenseList").innerHTML = list.length
        ? list.map(e => `
            <div class="expense-item">
              <div><strong>${e.desc}</strong> <span class="chip">${t.cats[e.category] || e.category}</span><div class="muted">${nameById[e.payerId] || "-"} · ${e.date}</div></div>
              <div style="text-align:right"><strong>${fmt(e.amount)}</strong><br/><button onclick="deleteExpense('${e.id}')" style="border:none;background:none;color:var(--danger);cursor:pointer">${t.del}</button></div>
            </div>`).join("")
        : `<div class="muted" style="padding-top:8px">${t.noExp}</div>`;
    }
    function buildSummaryText() {
      const t = T(); const key = currentMonthKey(); const m = ensureMonth(key);
      const tx = computeSettlements(m, computeBalances(m));
      const total = m.expenses.reduce((s, e) => s + e.amount, 0);
      return [...t.summaryHdr(key, fmt(total), t.unitPeople(m.members.length)), ...(tx.length ? tx : [t.noSettle])].join("\n");
    }
    function shareWhatsApp() { window.open("https://wa.me/?text=" + encodeURIComponent(buildSummaryText()), "_blank"); }
    function copySummary() { navigator.clipboard?.writeText(buildSummaryText()); alert(T().copied); }
    function exportJSON() {
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([JSON.stringify(state, null, 2)], { type: "application/json" }));
      a.download = `smart-hisab-${currentMonthKey()}.json`; a.click();
    }
    function exportCSV() {
      const m = ensureMonth(currentMonthKey());
      const nameById = Object.fromEntries(m.members.map(mem => [mem.id, mem.name]));
      const rows = [["Date", "Description", "Category", "Payer", "Amount_AED"]];
      m.expenses.forEach(e => rows.push([e.date, e.desc, e.category, nameById[e.payerId] || "", e.amount]));
      const csv = rows.map(r => r.map(x => `"${String(x).replace(/"/g, '""')}"`).join(",")).join("\n");
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([csv], { type: "text/csv;charset=utf-8;" }));
      a.download = `smart-hisab-${currentMonthKey()}.csv`; a.click();
    }
    function importJSON(ev) {
      const file = ev.target.files[0]; if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try { state = JSON.parse(reader.result); saveState(); applyStaticTexts(); renderAll(); alert(T().restored); }
        catch { alert(T().badJson); }
      };
      reader.readAsText(file);
    }
    function resetMonthData() {
      const key = currentMonthKey();
      if (!confirm(T().confirmReset(key))) return;
      state.months[key] = { members: [], expenses: [] };
      saveState(); renderAll();
    }

    document.getElementById("langSelect").value = state.lang || "bn";
    document.getElementById("monthPicker").value = new Date().toISOString().slice(0, 7);
    document.getElementById("expDate").value = new Date().toISOString().slice(0, 10);
    document.getElementById("currencySelect").value = "AED";
    document.getElementById("rateInput").value = state.rates.AED ?? 1;
    if (state.pin) document.getElementById("lockScreen").style.display = "flex";
    if ("serviceWorker" in navigator) navigator.serviceWorker.register("./sw.js").catch(() => {});
    applyStaticTexts();
    renderAll();
  </script>
</body>
</html>
