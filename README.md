<!DOCTYPE html>
<html lang="kk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Робот — Телефон & Компьютер Нұсқасы</title>
<style>
  * {
    box-sizing: border-box;
  }
  html, body {
    max-width: 100%;
    overflow-x: hidden;
  }
  body {
    font-family: 'Consolas', 'Courier New', monospace;
    color: #e6edf3;
    margin: 0;
    min-height: 100vh;
    padding: 24px 14px;
    background-color: #090d16;
    background-image:
      radial-gradient(circle at 50% 0%, rgba(56, 139, 253, 0.24), transparent 55%),
      linear-gradient(to right, rgba(88, 166, 255, 0.07) 1px, transparent 1px),
      linear-gradient(to bottom, rgba(88, 166, 255, 0.07) 1px, transparent 1px);
    background-size: 100% 100%, 28px 28px, 28px 28px;
  }
  h2 {
    color: #58a6ff;
    text-align: center;
    margin: 0 0 6px 0;
    font-size: clamp(19px, 5vw, 24px);
  }
  .subtitle {
    text-align: center;
    color: #8b949e;
    font-size: 12px;
    margin-bottom: 20px;
    line-height: 1.4;
  }
  .card {
    background: rgba(22, 27, 34, 0.95);
    border: 1px solid #30363d;
    padding: 18px;
    border-radius: 12px;
    box-shadow: 0 14px 36px rgba(0, 0, 0, 0.65);
    width: 100%;
    max-width: 660px;
    margin: 0 auto;
    backdrop-filter: blur(8px);
  }
  .hidden {
    display: none;
  }
  label {
    display: block;
    font-weight: bold;
    color: #79c0ff;
    font-size: 14px;
  }
  input[type="text"] {
    width: 100%;
    padding: 12px;
    margin-top: 8px;
    background: #0d1117;
    color: #e6edf3;
    border: 1px solid #30363d;
    border-radius: 6px;
    font-size: 16px;
    font-family: inherit;
  }
  input[type="text"]:focus {
    outline: none;
    border-color: #58a6ff;
  }
  .top-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    background: #0d1117;
    border: 1px solid #21262d;
    border-left: 3px solid #3fb950;
    padding: 10px 12px;
    border-radius: 6px;
    font-size: 14px;
    margin-bottom: 14px;
    flex-wrap: wrap;
  }
  .top-bar span strong {
    color: #3fb950;
  }

  .stage {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 18px;
    background: linear-gradient(180deg, #0d1117 0%, #111827 100%);
    border: 1px solid #2f81f7;
    border-radius: 12px;
    padding: 16px;
    flex-wrap: wrap;
  }
  .robot-and-numbers {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 14px;
  }
  .robot-visual {
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  .robot-svg {
    width: 180px;
    height: 215px;
    overflow: visible;
  }
  #robotLeftArmGroup {
    transform-origin: 58px 118px;
    transform: rotate(10deg);
    transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
  }
  #robotRightArmGroup {
    transform-origin: 112px 118px;
    transform: rotate(35deg);
    transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .robot-status {
    margin-top: 6px;
    font-size: 12px;
    color: #c9d1d9;
    text-align: center;
    min-height: 18px;
    max-width: 185px;
  }

  .numbers-col-wrap {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .numbers-col-title {
    font-size: 12px;
    color: #79c0ff;
    font-weight: bold;
    margin-bottom: 2px;
  }
  .num-column {
    display: flex;
    flex-direction: column-reverse;
    gap: 5px;
  }
  .num-btn {
    width: 62px;
    padding: 7px 0;
    background: #161b22;
    border: 1px solid #30363d;
    color: #e6edf3;
    border-radius: 6px;
    font-size: 14px;
    font-weight: bold;
    cursor: pointer;
    touch-action: manipulation;
    transition: all 0.15s ease;
  }
  .num-btn:hover {
    border-color: #58a6ff;
    background: #1f2937;
  }
  .num-btn.selected {
    background: #238636;
    border-color: #3fb950;
    color: #ffffff;
    transform: translateX(3px);
    box-shadow: 0 0 12px rgba(63, 185, 80, 0.35);
  }

  .feedback-side {
    flex: 1;
    min-width: 190px;
    background: #161b22;
    border: 1px solid #30363d;
    border-left: 3px solid #58a6ff;
    border-radius: 8px;
    padding: 14px;
  }
  .feedback-score-line {
    font-size: 17px;
    font-weight: bold;
    color: #79c0ff;
    margin-bottom: 10px;
  }
  .state-list {
    display: flex;
    flex-direction: column;
    gap: 7px;
  }
  .state-pill {
    padding: 8px 10px;
    border-radius: 6px;
    background: #0d1117;
    border: 1px solid #21262d;
    color: #8b949e;
    font-size: 13px;
    transition: all 0.15s ease;
  }
  .state-pill.active-understood {
    background: rgba(35, 134, 54, 0.25);
    border-color: #3fb950;
    color: #56d364;
    font-weight: bold;
  }
  .state-pill.active-question {
    background: rgba(210, 153, 34, 0.22);
    border-color: #d29922;
    color: #e3b341;
    font-weight: bold;
  }
  .state-pill.active-not-understood {
    background: rgba(218, 54, 51, 0.22);
    border-color: #f85149;
    color: #ff7b72;
    font-weight: bold;
  }

  .btn-row {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 16px;
  }
  button.btn {
    background-color: #238636;
    color: #ffffff;
    padding: 11px 14px;
    border: 1px solid #2ea043;
    border-radius: 6px;
    font-size: 14px;
    font-family: inherit;
    cursor: pointer;
    touch-action: manipulation;
    transition: background-color 0.2s;
  }
  button.btn:hover {
    background-color: #2ea043;
  }
  .btn-secondary {
    background-color: #21262d;
    border-color: #30363d;
    color: #c9d1d9;
  }
  .btn-secondary:hover {
    background-color: #30363d;
  }
  .btn-danger {
    background-color: #da3633;
    border-color: #f85149;
    color: #ffffff;
  }
  .btn-danger:hover {
    background-color: #b62324;
  }

  #studentsList {
    margin-top: 20px;
    width: 100%;
    max-width: 660px;
    background: rgba(22, 27, 34, 0.95);
    border: 1px solid #30363d;
    border-radius: 12px;
    box-shadow: 0 14px 36px rgba(0, 0, 0, 0.65);
    padding: 16px 18px;
    margin-left: auto;
    margin-right: auto;
    backdrop-filter: blur(8px);
  }
  #studentsList h3 {
    margin: 0 0 12px 0;
    color: #58a6ff;
    font-size: 15px;
    border-bottom: 1px solid #30363d;
    padding-bottom: 8px;
  }
  ul {
    list-style-type: none;
    padding-left: 0;
    margin: 0;
  }
  li {
    padding: 9px 4px;
    border-bottom: 1px solid #21262d;
    font-size: 14px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }
  li:last-child {
    border-bottom: none;
  }
  .entry-state {
    color: #8b949e;
    font-size: 13px;
    margin-left: 6px;
  }
  .score-badge {
    color: #79c0ff;
    font-weight: bold;
    white-space: nowrap;
  }

  /* Телефон экранына арналған бейімдеу */
  @media (max-width: 600px) {
    body {
      padding: 14px 10px;
    }
    .card, #studentsList {
      padding: 14px;
      border-radius: 10px;
    }
    .stage {
      padding: 12px 10px;
      gap: 14px;
    }
    .robot-and-numbers {
      width: 100%;
      justify-content: space-around;
      gap: 8px;
    }
    .robot-svg {
      width: 150px;
      height: 185px;
    }
    .num-btn {
      width: 54px;
      padding: 6px 0;
      font-size: 14px;
    }
    .feedback-side {
      width: 100%;
      min-width: 100%;
    }
    .state-list {
      flex-direction: row;
      flex-wrap: wrap;
      gap: 6px;
    }
    .state-pill {
      flex: 1 1 auto;
      text-align: center;
      font-size: 12px;
      padding: 7px 8px;
    }
    .btn-row .btn {
      flex: 1 1 100%;
      text-align: center;
    }
    #backPage1Btn {
      padding: 8px 10px;
      font-size: 13px;
    }
  }
</style>
</head>
<body>

<h2><Робот_Бағалау /></h2>
<div class="subtitle">1-бет: Атын жазып кіру → 2-бет: Робот қол көтереді, қасында күй шығады</div>

<div class="card">
  <!-- 1-БЕТ -->
  <section id="page1">
    <form id="loginForm">
      <label for="childName">> 1-бет. Баланың атын жазыңыз:</label>
      <input type="text" id="childName" name="childName" required placeholder="Мысалы: Мұхамед, Айдар...">
      <div class="btn-row">
        <button type="submit" class="btn">Кіру</button>
      </div>
    </form>
  </section>

  <!-- 2-БЕТ -->
  <section id="page2" class="hidden">
    <div class="top-bar">
      <span>Оқушы: <strong id="activeStudentName"></strong></span>
      <button type="button" id="backPage1Btn" class="btn btn-secondary">1-бетке қайту</button>
    </div>

    <div class="stage">
      <div class="robot-and-numbers">
        <div class="robot-visual">
          <svg class="robot-svg" viewBox="0 0 200 230" aria-label="Екі қолды робот">
            <defs>
              <linearGradient id="metalGrad" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#2f3b52" />
                <stop offset="100%" stop-color="#151c28" />
              </linearGradient>
              <linearGradient id="armRightGrad" x1="0" y1="0" x2="1" y2="0">
                <stop offset="0%" stop-color="#58a6ff" />
                <stop offset="100%" stop-color="#3fb950" />
              </linearGradient>
              <linearGradient id="armLeftGrad" x1="1" y1="0" x2="0" y2="0">
                <stop offset="0%" stop-color="#58a6ff" />
                <stop offset="100%" stop-color="#2f81f7" />
              </linearGradient>
            </defs>

            <!-- Антенналар -->
            <line x1="72" y1="42" x2="60" y2="18" stroke="#58a6ff" stroke-width="3" stroke-linecap="round" />
            <circle cx="60" cy="14" r="5.5" fill="#3fb950" />
            <line x1="98" y1="42" x2="110" y2="18" stroke="#58a6ff" stroke-width="3" stroke-linecap="round" />
            <circle cx="110" cy="14" r="5.5" fill="#58a6ff" />

            <!-- Бас -->
            <rect x="54" y="42" width="62" height="46" rx="10" fill="url(#metalGrad)" stroke="#58a6ff" stroke-width="2.5" />
            <rect x="62" y="51" width="46" height="28" rx="6" fill="#090d16" stroke="#30363d" />
            <text id="svgEyes" x="85" y="70" text-anchor="middle" fill="#3fb950" font-size="14" font-weight="bold">[•_•]</text>

            <!-- Мойын -->
            <rect x="76" y="88" width="18" height="10" rx="3" fill="#30363d" />

            <!-- Екінші қол -->
            <g id="robotLeftArmGroup">
              <rect x="10" y="112" width="48" height="11" rx="5.5" fill="url(#armLeftGrad)" />
              <circle cx="58" cy="118" r="8.5" fill="#1f2937" stroke="#58a6ff" stroke-width="2.5" />
              <circle cx="9" cy="118" r="7" fill="#58a6ff" stroke="#e6edf3" stroke-width="1.5" />
            </g>

            <!-- Кеуде -->
            <rect x="52" y="98" width="66" height="72" rx="11" fill="url(#metalGrad)" stroke="#388bfd" stroke-width="2.5" />
            <rect x="63" y="110" width="44" height="32" rx="6" fill="#0d1117" stroke="#21262d" />
            <text x="85" y="124" text-anchor="middle" fill="#79c0ff" font-size="10" font-weight="bold">BOT-X2</text>
            <text id="svgScoreText" x="85" y="137" text-anchor="middle" fill="#3fb950" font-size="12" font-weight="bold">-</text>

            <!-- Кеуде индикаторлары -->
            <circle cx="68" cy="155" r="4" fill="#58a6ff" />
            <circle cx="85" cy="155" r="4" fill="#3fb950" />
            <circle cx="102" cy="155" r="4" fill="#d29922" />

            <!-- Аяқтар -->
            <rect x="62" y="170" width="14" height="36" rx="5" fill="#21262d" stroke="#30363d" stroke-width="2" />
            <rect x="94" y="170" width="14" height="36" rx="5" fill="#21262d" stroke="#30363d" stroke-width="2" />
            <rect x="58" y="202" width="22" height="9" rx="4" fill="#30363d" />
            <rect x="90" y="202" width="22" height="9" rx="4" fill="#30363d" />

            <!-- Негізгі қол (1-10 сандарға қарай көтеріледі) -->
            <g id="robotRightArmGroup">
              <rect x="112" y="112" width="76" height="12" rx="6" fill="url(#armRightGrad)" />
              <circle cx="112" cy="118" r="9" fill="#1f2937" stroke="#58a6ff" stroke-width="2.5" />
              <circle cx="190" cy="118" r="8" fill="#3fb950" stroke="#e6edf3" stroke-width="1.5" />
            </g>
          </svg>

          <div class="robot-status" id="robotStatus">Санды бас, қол сол санға көтеріледі</div>
        </div>

        <div class="numbers-col-wrap">
          <div class="numbers-col-title">> Баға (1–10):</div>
          <div class="num-column" id="numColumn"></div>
        </div>
      </div>

      <!-- Бағаның қасында: Түсіндім / Сұрағым бар / Түсінбедім -->
      <div class="feedback-side">
        <div class="feedback-score-line" id="feedbackScoreLine">Баға: - / 10</div>
        <div class="state-list">
          <div class="state-pill" id="pillUnderstood">Түсіндім</div>
          <div class="state-pill" id="pillQuestion">Сұрағым бар</div>
          <div class="state-pill" id="pillNotUnderstood">Түсінбедім</div>
        </div>
      </div>
    </div>

    <div class="btn-row">
      <button type="button" id="saveBtn" class="btn">Бағаны сақтау</button>
      <button type="button" id="clearBtn" class="btn btn-danger">Барлығын өшіру</button>
    </div>
  </section>
</div>

<div id="studentsList">
  <h3>Сақталған нәтижелер</h3>
  <ul id="list"></ul>
</div>

<script>
  const page1 = document.getElementById('page1');
  const page2 = document.getElementById('page2');
  const loginForm = document.getElementById('loginForm');
  const childNameInput = document.getElementById('childName');
  const activeStudentNameEl = document.getElementById('activeStudentName');
  const backPage1Btn = document.getElementById('backPage1Btn');
  const numColumn = document.getElementById('numColumn');
  const robotLeftArmGroup = document.getElementById('robotLeftArmGroup');
  const robotRightArmGroup = document.getElementById('robotRightArmGroup');
  const svgEyes = document.getElementById('svgEyes');
  const svgScoreText = document.getElementById('svgScoreText');
  const robotStatus = document.getElementById('robotStatus');
  const feedbackScoreLine = document.getElementById('feedbackScoreLine');
  const pillUnderstood = document.getElementById('pillUnderstood');
  const pillQuestion = document.getElementById('pillQuestion');
  const pillNotUnderstood = document.getElementById('pillNotUnderstood');
  const saveBtn = document.getElementById('saveBtn');
  const clearBtn = document.getElementById('clearBtn');
  const list = document.getElementById('list');

  const STORAGE_KEY = 'studentsRatings';
  const ACTIVE_KEY = 'activeStudentName';
  let currentScore = null;
  let currentStateLabel = '';

  localStorage.removeItem(ACTIVE_KEY);

  function getStudents() {
    const stored = localStorage.getItem(STORAGE_KEY);
    return stored ? JSON.parse(stored) : [];
  }

  function saveStudents(students) {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(students));
  }

  function getActiveStudent() {
    return localStorage.getItem(ACTIVE_KEY) || '';
  }

  function setActiveStudent(name) {
    if (name) {
      localStorage.setItem(ACTIVE_KEY, name);
    } else {
      localStorage.removeItem(ACTIVE_KEY);
    }
  }

  function clearStatePills() {
    pillUnderstood.className = 'state-pill';
    pillQuestion.className = 'state-pill';
    pillNotUnderstood.className = 'state-pill';
  }

  function getStateForScore(num) {
    clearStatePills();
    if (num >= 8) {
      pillUnderstood.classList.add('active-understood');
      return 'Түсіндім';
    }
    if (num >= 5) {
      pillQuestion.classList.add('active-question');
      return 'Сұрағым бар';
    }
    pillNotUnderstood.classList.add('active-not-understood');
    return 'Түсінбедім';
  }

  function buildNumberColumn() {
    numColumn.innerHTML = '';
    for (let n = 1; n <= 10; n++) {
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'num-btn';
      btn.textContent = n;
      btn.dataset.num = n;

      btn.addEventListener('click', () => {
        pointArmToNumber(n);
      });

      numColumn.appendChild(btn);
    }
  }

  function pointArmToNumber(num) {
    currentScore = num;
    currentStateLabel = getStateForScore(num);

    const rightAngle = 42 - ((num - 1) / 9) * 100;
    const leftAngle = 15 - ((num - 1) / 9) * 55;

    robotRightArmGroup.style.transform = `rotate(${rightAngle}deg)`;
    robotLeftArmGroup.style.transform = `rotate(${leftAngle}deg)`;
    svgScoreText.textContent = `${num} / 10`;
    svgEyes.textContent = num >= 8 ? '[^_^]' : (num >= 5 ? '[o_o]' : '[-_-]');
    robotStatus.textContent = `Робот қолы ${num} санына көтерілді`;

    feedbackScoreLine.textContent = `Баға: ${num} / 10`;

    document.querySelectorAll('.num-btn').forEach((b) => {
      b.classList.toggle('selected', Number(b.dataset.num) === num);
    });
  }

  function resetArm() {
    currentScore = null;
    currentStateLabel = '';
    robotRightArmGroup.style.transform = 'rotate(35deg)';
    robotLeftArmGroup.style.transform = 'rotate(10deg)';
    svgScoreText.textContent = '-';
    svgEyes.textContent = '[•_•]';
    robotStatus.textContent = '1–10 санын бас, қол сол санға көтеріледі';
    feedbackScoreLine.textContent = 'Баға: - / 10';
    clearStatePills();
    document.querySelectorAll('.num-btn').forEach((b) => b.classList.remove('selected'));
  }

  function showPage() {
    const student = getActiveStudent();
    if (student) {
      page1.classList.add('hidden');
      page2.classList.remove('hidden');
      activeStudentNameEl.textContent = student;
      resetArm();
    } else {
      page2.classList.add('hidden');
      page1.classList.remove('hidden');
      childNameInput.focus();
    }
  }

  function renderList() {
    const students = getStudents();
    list.innerHTML = '';

    if (students.length === 0) {
      list.innerHTML = '<li><span>Әзірге баға жоқ.</span></li>';
      return;
    }

    students.forEach((item, idx) => {
      const li = document.createElement('li');
      const left = document.createElement('span');
      const right = document.createElement('span');

      left.innerHTML = `${idx + 1}. ${item.name} <span class="entry-state">— ${item.state || ''}</span>`;
      right.textContent = `${item.score} / 10`;
      right.className = 'score-badge';

      li.appendChild(left);
      li.appendChild(right);
      list.appendChild(li);
    });
  }

  loginForm.addEventListener('submit', (e) => {
    e.preventDefault();
    const name = childNameInput.value.trim();
    if (!name) return;
    setActiveStudent(name);
    childNameInput.value = '';
    showPage();
  });

  backPage1Btn.addEventListener('click', () => {
    setActiveStudent('');
    showPage();
  });

  saveBtn.addEventListener('click', () => {
    const student = getActiveStudent();
    if (!student) {
      showPage();
      return;
    }
    if (currentScore === null) {
      alert('Алдымен 1-ден 10-ға дейін бір санды басыңыз.');
      return;
    }

    const students = getStudents();
    students.push({
      name: student,
      score: currentScore,
      state: currentStateLabel
    });
    saveStudents(students);
    renderList();

    robotLeftArmGroup.style.transform = 'rotate(-45deg)';
    svgEyes.textContent = '[✓_✓]';
    robotStatus.textContent = `${student}: ${currentScore} балл сақталды!`;
  });

  clearBtn.addEventListener('click', () => {
    if (confirm('Барлық бағаларды өшіргіңіз келе ме?')) {
      localStorage.removeItem(STORAGE_KEY);
      renderList();
    }
  });

  buildNumberColumn();
  showPage();
  renderList();
</script>

</body>
</html>
