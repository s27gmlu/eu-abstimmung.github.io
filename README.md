# eu-abstimmung.github.io
<style>
@keyframes fadeInUp { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
@keyframes twinkle { 0%, 100% { opacity: 1; transform: scale(1); } 50% { opacity: 0.45; transform: scale(0.8); } }
@keyframes popIn { 0% { transform: scale(0.55); opacity: 0; } 65% { transform: scale(1.12); opacity: 1; } 100% { transform: scale(1); } }
@keyframes floatStars { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-4px); } }
@keyframes dotPop { 0% { transform: scale(1); } 50% { transform: scale(1.5); } 100% { transform: scale(1); } }
@keyframes confettiFall { 0% { transform: translateY(-16px) rotate(0deg); opacity: 1; } 100% { transform: translateY(170px) rotate(380deg); opacity: 0; } }
.eu-anim { animation: fadeInUp 0.4s ease both; }
.eu-star { display: inline-block; animation: twinkle 2.6s ease-in-out infinite; }
.eu-stars-wrap { animation: floatStars 3.2s ease-in-out infinite; }
.vote-btn { transition: transform 0.18s ease, box-shadow 0.18s ease; }
.vote-btn:hover:not(:disabled) { transform: translateY(-3px) scale(1.03); }
.vote-btn:active:not(:disabled) { transform: translateY(0) scale(0.97); }
.badge-pop { animation: popIn 0.4s ease both; }
.dot-active { animation: dotPop 0.5s ease; }
.confetti-piece { position: absolute; top: -10px; animation: confettiFall 1.7s ease-in forwards; border-radius: 2px; }
.score-pop { animation: popIn 0.5s ease 0.15s both; }
</style>
<div id="quiz-root">
  <p style="color: var(--text-muted); font-size: 13px;">Quiz wird geladen…</p>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<script>
const QUESTIONS = [
  {
    title: "Bezeichnungen für Fleischersatzprodukte",
    summary: "Fleisch wird künftig rechtlich als \"genießbare Teile von Tieren\" definiert. Begriffe wie Steak, Filet, Kotelett oder Rindfleisch sollen nur noch für echtes Fleisch gelten, nicht für Labor- oder zellbasierte Alternativen. Bezeichnungen wie Soja-Schnitzel oder Veggie-Burger bleiben weiterhin erlaubt.",
    de: { ja: 69, enth: 5, nein: 16 },
    eu: { ja: 560, enth: 25, nein: 75 }
  },
  {
    title: "Europäisches Programm für die Verteidigungsindustrie",
    summary: "Das Programm soll die europäische Verteidigungsindustrie stärken, gemeinsame Beschaffung fördern und die Unterstützung für die Ukraine verbessern. Ein \"Europäisch kaufen\"-Prinzip begrenzt den Anteil an Bauteilen aus Drittstaaten ohne EU-Abkommen auf höchstens 35 Prozent der Gesamtkosten.",
    de: { ja: 66, enth: 0, nein: 26 },
    eu: { ja: 457, enth: 33, nein: 148 }
  },
  {
    title: "Definition von Vergewaltigung als fehlende Einwilligung",
    summary: "Vergewaltigung soll künftig als Sex ohne freiwillige Zustimmung gelten (\"Nur Ja heißt Ja\"). Schweigen oder fehlender Widerstand reichen dann nicht mehr als Zustimmung aus. Ziel ist ein einheitlicher, stärkerer Schutz für Betroffene in allen EU-Mitgliedstaaten.",
    de: { ja: 73, enth: 3, nein: 15 },
    eu: { ja: 447, enth: 43, nein: 160 }
  },
  {
    title: "Rückführung von Migrant:innen ohne Aufenthaltstitel",
    summary: "Abschiebungen innerhalb der EU sollen schneller und einheitlicher werden. Betroffene müssen stärker mit Behörden kooperieren, etwa bei der Identitätsfeststellung. Möglich werden auch längere Haftzeiten und Rückführungszentren außerhalb der EU. Befürworter sehen ein wirksameres System, Kritiker warnen vor Einschränkungen der Menschenrechte.",
    de: { ja: 51, enth: 5, nein: 31 },
    eu: { ja: 418, enth: 30, nein: 218 }
  },
  {
    title: "Verlängerung der freiwilligen Chatkontrolle",
    summary: "Es ging um die Verlängerung der freiwilligen Suche von Internetdiensten nach Hinweisen auf Kindesmissbrauch. Die Verlängerung wurde abgelehnt, die Regelung läuft Anfang April 2026 aus. Parallel wird an einer dauerhaften Regelung gearbeitet, bei der vor allem das Durchsuchen verschlüsselter Nachrichten umstritten ist.",
    de: { ja: 62, enth: 12, nein: 12 },
    eu: { ja: 228, enth: 92, nein: 311 }
  }
];

const root = document.getElementById('quiz-root');
let step = 0;
let phase = 'intro';
let userVotes = [];
const chartRegistry = {};

function pct(part, total) { return Math.round((part / total) * 1000) / 10; }
function destroyChart(id) { if (chartRegistry[id]) { chartRegistry[id].destroy(); delete chartRegistry[id]; } }
function voteLabel(v) { return v === 'ja' ? 'Ja' : v === 'nein' ? 'Nein' : 'Enthaltung'; }
function badgeStyle(v) {
  if (v === 'ja') return 'background: var(--bg-success); color: var(--text-success);';
  if (v === 'nein') return 'background: var(--bg-danger); color: var(--text-danger);';
  return 'background: var(--surface-1); color: var(--text-secondary);';
}

function starCircle(size, starSize, color) {
  const r = size / 2 - starSize;
  let stars = '';
  for (let i = 0; i < 12; i++) {
    const angle = (i / 12) * 360;
    stars += `<span aria-hidden="true" class="eu-star" style="position: absolute; top: 50%; left: 50%; font-size: ${starSize}px; color: ${color}; line-height: 1; animation-delay: ${(i % 6) * 0.18}s; transform: rotate(${angle}deg) translate(0, -${r}px) rotate(${-angle}deg) translate(-50%, -50%);">&#9733;</span>`;
  }
  return `<div aria-hidden="true" class="eu-stars-wrap" style="position: relative; width: ${size}px; height: ${size}px; margin: 0 auto;">${stars}</div>`;
}

function parliamentSilhouette(opacity) {
  return `<svg aria-hidden="true" viewBox="0 0 400 140" preserveAspectRatio="xMidYMax slice" style="position: absolute; bottom: 0; left: 0; width: 100%; height: 100%; opacity: ${opacity};">
    <polygon points="160,20 240,20 270,55 130,55" fill="#ffffff"></polygon>
    <rect x="150" y="22" width="100" height="14" fill="#ffffff"></rect>
    <rect x="60" y="55" width="280" height="14" fill="#ffffff"></rect>
    ${Array.from({length: 11}).map((_, i) => `<rect x="${70 + i * 25}" y="69" width="10" height="55" fill="#ffffff"></rect>`).join('')}
    <rect x="50" y="124" width="300" height="14" fill="#ffffff"></rect>
  </svg>`;
}

function confettiPieces() {
  const colors = ['#FFCC00', '#639922', '#378ADD', '#E24B4A', '#ffffff'];
  let html = '';
  for (let i = 0; i < 18; i++) {
    const left = Math.round(Math.random() * 96);
    const delay = (Math.random() * 0.6).toFixed(2);
    const size = 5 + Math.round(Math.random() * 4);
    const color = colors[i % colors.length];
    html += `<span aria-hidden="true" class="confetti-piece" style="left: ${left}%; width: ${size}px; height: ${size}px; background: ${color}; animation-delay: ${delay}s;"></span>`;
  }
  return html;
}

function voteIcon(v) { return v === 'ja' ? 'ti-thumb-up' : v === 'nein' ? 'ti-thumb-down' : 'ti-minus'; }

function renderIntro() {
  root.innerHTML = `
    <h2 class="sr-only">Interaktives EU-Abstimmungsquiz: Einführung</h2>
    <div class="eu-anim" style="position: relative; background: #003399; border-radius: 16px; padding: 2rem 1.5rem 1.75rem; overflow: hidden; text-align: center;">
      ${parliamentSilhouette(0.16)}
      <div style="position: relative;">
        ${starCircle(96, 14, '#FFCC00')}
        <p style="font-size: 20px; font-weight: 500; color: #ffffff; margin: 16px 0 4px;">EU-Abstimmungsquiz</p>
        <p style="font-size: 13px; color: #cfdcf5; margin: 0;">Schlüpf in die Rolle einer Europaabgeordneten</p>
      </div>
    </div>

    <div class="eu-anim" style="padding: 1.25rem 0 0.25rem; animation-delay: 0.08s;">
      <p style="font-size: 14px; color: var(--text-secondary); line-height: 1.6; margin: 0 0 1rem;">
        Du stimmst über fünf echte Abstimmungen aus dem EU-Parlament ab. Bei jeder Frage wählst du zwischen Ja, Enthaltung und Nein. Direkt danach siehst du, wie alle EU-Abgeordneten und wie die deutschen Abgeordneten tatsächlich gestimmt haben.
      </p>
      <div style="display: flex; flex-direction: column; gap: 8px; margin-bottom: 1.5rem;">
        <div style="display: flex; gap: 10px; align-items: flex-start;">
          <span style="font-size: 12px; font-weight: 500; color: #003399; background: #E6F1FB; border-radius: 50%; width: 20px; height: 20px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; margin-top: 1px;">1</span>
          <span style="font-size: 13px; color: var(--text-secondary);">5 reale Abstimmungen, jeweils mit kurzer Zusammenfassung</span>
        </div>
        <div style="display: flex; gap: 10px; align-items: flex-start;">
          <span style="font-size: 12px; font-weight: 500; color: #003399; background: #E6F1FB; border-radius: 50%; width: 20px; height: 20px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; margin-top: 1px;">2</span>
          <span style="font-size: 13px; color: var(--text-secondary);">Stimme mit Ja, Enthaltung oder Nein ab</span>
        </div>
        <div style="display: flex; gap: 10px; align-items: flex-start;">
          <span style="font-size: 12px; font-weight: 500; color: #003399; background: #E6F1FB; border-radius: 50%; width: 20px; height: 20px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; margin-top: 1px;">3</span>
          <span style="font-size: 13px; color: var(--text-secondary);">Vergleiche dein Ergebnis mit dem ganzen Parlament und mit der deutschen Delegation</span>
        </div>
      </div>
      <button id="btn-start" class="vote-btn" style="width: 100%; border: 1.5px solid #003399; color: #003399; font-weight: 500;">Quiz starten</button>
    </div>
  `;
  document.getElementById('btn-start').onclick = () => { phase = 'vote'; step = 0; render(); };
}

function render() {
  if (phase === 'intro') { renderIntro(); return; }
  if (step >= QUESTIONS.length) { renderSummary(); return; }

  const q = QUESTIONS[step];
  const voted = phase === 'result';
  const myVote = userVotes[step];

  root.innerHTML = `
    <h2 class="sr-only">Interaktives EU-Abstimmungsquiz: Frage ${step + 1} von ${QUESTIONS.length}</h2>
    <div class="eu-anim" style="position: relative; background: #003399; border-radius: 14px; padding: 14px 16px; overflow: hidden; display: flex; align-items: center; gap: 10px; margin-bottom: 1rem;">
      ${parliamentSilhouette(0.14)}
      <div style="position: relative; flex-shrink: 0;">${starCircle(36, 5, '#FFCC00')}</div>
      <div style="position: relative; flex: 1;">
        <div style="display: flex; gap: 4px; margin-bottom: 4px;">
          ${QUESTIONS.map((_, i) => `<span class="${i === step ? 'dot-active' : ''}" style="width: 18px; height: 4px; border-radius: 2px; background: ${i < step ? '#FFCC00' : i === step ? '#ffffff' : 'rgba(255,255,255,0.35)'}; display: inline-block;"></span>`).join('')}
        </div>
        <span style="font-size: 12px; color: #cfdcf5;">Frage ${step + 1} von ${QUESTIONS.length}</span>
      </div>
    </div>

    <div class="eu-anim" style="background: var(--surface-2); border: 0.5px solid var(--border); border-radius: 12px; padding: 1.25rem 1.25rem 1rem; animation-delay: 0.06s;">
      <p style="font-size: 12px; color: var(--text-muted); margin: 0 0 4px; text-transform: uppercase; letter-spacing: 0.03em;">Abstimmung im EU-Parlament</p>
      <p style="font-size: 16px; font-weight: 500; margin: 0 0 10px; color: var(--text-primary);">${q.title}</p>
      <p style="font-size: 14px; color: var(--text-secondary); line-height: 1.6; margin: 0;">${q.summary}</p>
    </div>

    <p style="font-size: 13px; color: var(--text-secondary); margin: 1.25rem 0 8px;">Du bist Abgeordnete:r. Wie stimmst du ab?</p>

    <div class="eu-anim" style="display: flex; gap: 8px; margin-bottom: 1.25rem; animation-delay: 0.1s;">
      <button id="btn-ja" class="vote-btn ${myVote === 'ja' ? 'badge-pop' : ''}" ${voted ? 'disabled' : ''} style="flex: 1; display: flex; flex-direction: column; align-items: center; gap: 4px; padding: 12px 6px; border-radius: 12px; border: ${myVote === 'ja' ? '2px' : '1.5px'} solid var(--border-success); color: var(--text-success); ${myVote === 'ja' ? 'background: var(--bg-success);' : ''}">
        <i class="ti ti-thumb-up" style="font-size: 18px;" aria-hidden="true"></i>Ja
      </button>
      <button id="btn-enth" class="vote-btn ${myVote === 'enth' ? 'badge-pop' : ''}" ${voted ? 'disabled' : ''} style="flex: 1; display: flex; flex-direction: column; align-items: center; gap: 4px; padding: 12px 6px; border-radius: 12px; border: ${myVote === 'enth' ? '2px' : '1.5px'} solid var(--border-strong); color: var(--text-secondary); ${myVote === 'enth' ? 'background: var(--surface-1);' : ''}">
        <i class="ti ti-minus" style="font-size: 18px;" aria-hidden="true"></i>Enthaltung
      </button>
      <button id="btn-nein" class="vote-btn ${myVote === 'nein' ? 'badge-pop' : ''}" ${voted ? 'disabled' : ''} style="flex: 1; display: flex; flex-direction: column; align-items: center; gap: 4px; padding: 12px 6px; border-radius: 12px; border: ${myVote === 'nein' ? '2px' : '1.5px'} solid var(--border-danger); color: var(--text-danger); ${myVote === 'nein' ? 'background: var(--bg-danger);' : ''}">
        <i class="ti ti-thumb-down" style="font-size: 18px;" aria-hidden="true"></i>Nein
      </button>
    </div>

    ${voted ? `
      <div class="eu-anim badge-pop" style="display: flex; align-items: center; gap: 8px; margin-bottom: 1.25rem;">
        <span style="font-size: 13px; color: var(--text-secondary);">Deine Stimme:</span>
        <span style="font-size: 12px; font-weight: 500; padding: 3px 10px; border-radius: var(--radius); display: flex; align-items: center; gap: 4px; ${badgeStyle(myVote)}"><i class="ti ${voteIcon(myVote)}" style="font-size: 13px;" aria-hidden="true"></i>${voteLabel(myVote)}</span>
      </div>

      <div style="display: flex; flex-wrap: wrap; gap: 14px; margin-bottom: 6px; font-size: 12px; color: var(--text-secondary);">
        <span style="display: flex; align-items: center; gap: 4px;"><span style="width: 10px; height: 10px; border-radius: 2px; background: #639922;"></span>Ja</span>
        <span style="display: flex; align-items: center; gap: 4px;"><span style="width: 10px; height: 10px; border-radius: 2px; background: #888780;"></span>Enthaltung</span>
        <span style="display: flex; align-items: center; gap: 4px;"><span style="width: 10px; height: 10px; border-radius: 2px; background: #E24B4A;"></span>Nein</span>
      </div>

      <p style="font-size: 13px; color: var(--text-primary); font-weight: 500; margin: 4px 0 4px;">So hat das gesamte EU-Parlament abgestimmt</p>
      <div class="eu-anim" style="position: relative; width: 100%; height: 110px; margin-bottom: 1.25rem; animation-delay: 0.05s;">
        <canvas id="chart-eu" role="img" aria-label="Abstimmungsergebnis aller EU-Abgeordneten: Ja ${q.eu.ja}, Enthaltung ${q.eu.enth}, Nein ${q.eu.nein}">Ja ${q.eu.ja}, Enthaltung ${q.eu.enth}, Nein ${q.eu.nein}</canvas>
      </div>

      <p style="font-size: 13px; color: var(--text-primary); font-weight: 500; margin: 4px 0 4px;">So haben die deutschen Abgeordneten abgestimmt</p>
      <div class="eu-anim" style="position: relative; width: 100%; height: 110px; margin-bottom: 1.5rem; animation-delay: 0.12s;">
        <canvas id="chart-de" role="img" aria-label="Abstimmungsergebnis der deutschen Abgeordneten: Ja ${q.de.ja}, Enthaltung ${q.de.enth}, Nein ${q.de.nein}">Ja ${q.de.ja}, Enthaltung ${q.de.enth}, Nein ${q.de.nein}</canvas>
      </div>

      <button id="btn-next" class="vote-btn" style="width: 100%; font-weight: 500;">${step + 1 < QUESTIONS.length ? 'Nächste Abstimmung' : 'Ergebnis anzeigen'}</button>
    ` : ''}
  `;

  if (!voted) {
    document.getElementById('btn-ja').onclick = () => castVote('ja');
    document.getElementById('btn-enth').onclick = () => castVote('enth');
    document.getElementById('btn-nein').onclick = () => castVote('nein');
  } else {
    drawChart('chart-eu', q.eu);
    drawChart('chart-de', q.de);
    document.getElementById('btn-next').onclick = () => { step += 1; phase = 'vote'; render(); };
  }
}

function castVote(v) { userVotes[step] = v; phase = 'result'; render(); }

function drawChart(canvasId, data) {
  destroyChart(canvasId);
  const ctx = document.getElementById(canvasId);
  const total = data.ja + data.enth + data.nein;
  chartRegistry[canvasId] = new Chart(ctx, {
    type: 'bar',
    data: {
      labels: ['Stimmen'],
      datasets: [
        { label: 'Ja', data: [data.ja], backgroundColor: '#639922' },
        { label: 'Enthaltung', data: [data.enth], backgroundColor: '#888780' },
        { label: 'Nein', data: [data.nein], backgroundColor: '#E24B4A' }
      ]
    },
    options: {
      indexAxis: 'y',
      responsive: true,
      maintainAspectRatio: false,
      animation: { duration: 750, easing: 'easeOutQuart' },
      scales: {
        x: { stacked: true, max: total, display: false, grid: { display: false } },
        y: { stacked: true, display: false, grid: { display: false } }
      },
      plugins: {
        legend: { display: false },
        tooltip: { callbacks: { label: (c) => `${c.dataset.label}: ${c.raw} (${pct(c.raw, total)}%)` } }
      },
      layout: { padding: 0 }
    },
    plugins: [{
      id: 'datalabels',
      afterDatasetsDraw(chart) {
        const { ctx } = chart;
        chart.data.datasets.forEach((ds, di) => {
          const meta = chart.getDatasetMeta(di);
          const val = ds.data[0];
          if (val / total < 0.06) return;
          const bar = meta.data[0];
          ctx.save();
          ctx.fillStyle = '#ffffff';
          ctx.font = '500 12px sans-serif';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillText(String(val), bar.x, bar.y);
          ctx.restore();
        });
      }
    }]
  });
}

function animateCount(el, target) {
  const start = performance.now();
  const duration = 700;
  function step(now) {
    const t = Math.min(1, (now - start) / duration);
    const eased = 1 - Math.pow(1 - t, 3);
    el.textContent = Math.round(eased * target);
    if (t < 1) requestAnimationFrame(step);
  }
  requestAnimationFrame(step);
}

function renderSummary() {
  let matches = 0;
  QUESTIONS.forEach((q, i) => {
    const majority = q.eu.ja >= q.eu.enth && q.eu.ja >= q.eu.nein ? 'ja' : q.eu.nein >= q.eu.enth ? 'nein' : 'enth';
    if (userVotes[i] === majority) matches += 1;
  });

  root.innerHTML = `
    <h2 class="sr-only">Quizergebnis: Übereinstimmung mit der Mehrheit des EU-Parlaments</h2>
    <div class="eu-anim" style="position: relative; background: #003399; border-radius: 16px; padding: 1.75rem 1.5rem; overflow: hidden; text-align: center;">
      ${parliamentSilhouette(0.16)}
      ${confettiPieces()}
      <div style="position: relative;">
        ${starCircle(72, 10, '#FFCC00')}
        <p style="font-size: 13px; color: #cfdcf5; margin: 12px 0 4px;">Übereinstimmung mit der Mehrheit</p>
        <p class="score-pop" style="font-size: 34px; font-weight: 500; margin: 0; color: #ffffff;"><span id="score-num">0</span> / ${QUESTIONS.length}</p>
      </div>
    </div>
    <div style="display: flex; flex-direction: column; gap: 8px; margin-top: 1.25rem;">
      ${QUESTIONS.map((q, i) => `
        <div class="eu-anim" style="display: flex; align-items: center; justify-content: space-between; gap: 8px; border: 0.5px solid var(--border); border-radius: var(--radius); padding: 8px 12px; animation-delay: ${0.05 + i * 0.05}s;">
          <span style="font-size: 13px; color: var(--text-primary);">${q.title}</span>
          <span style="font-size: 12px; font-weight: 500; padding: 2px 8px; border-radius: var(--radius); white-space: nowrap; display: flex; align-items: center; gap: 4px; ${badgeStyle(userVotes[i])}"><i class="ti ${voteIcon(userVotes[i])}" style="font-size: 12px;" aria-hidden="true"></i>${voteLabel(userVotes[i])}</span>
        </div>
      `).join('')}
    </div>
    <button id="btn-restart" class="vote-btn" style="width: 100%; margin-top: 1.25rem; font-weight: 500;">Quiz neu starten</button>
  `;
  animateCount(document.getElementById('score-num'), matches);
  document.getElementById('btn-restart').onclick = () => { phase = 'intro'; step = 0; userVotes = []; render(); };
}

render();
</script>
