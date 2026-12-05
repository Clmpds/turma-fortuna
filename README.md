<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Turma Fortuna — Contagem Regressiva</title>
  <style>
    :root {
      --bg-1: #060d17;
      --bg-2: #0c1b2e;
      --card: rgba(14, 29, 48, 0.78);
      --border: rgba(164, 206, 255, 0.16);
      --text: #f3f7fc;
      --muted: #9bb0c9;
      --accent: #f0b429;
      --accent-2: #4ea8de;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      color: var(--text);
      background:
        radial-gradient(circle at 20% 15%, rgba(78, 168, 222, 0.16), transparent 45%),
        radial-gradient(circle at 85% 20%, rgba(240, 180, 41, 0.14), transparent 40%),
        linear-gradient(160deg, var(--bg-1), var(--bg-2));
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 24px 16px 48px;
    }

    body.clean-mode .sim-box,
    body.clean-mode .secondary-actions,
    body.clean-mode footer {
      display: none;
    }

    .topbar {
      width: 100%;
      max-width: 820px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 32px;
      flex-wrap: wrap;
    }

    .badge {
      font-size: 0.85rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--accent);
      border: 1px solid rgba(240, 180, 41, 0.35);
      background: rgba(240, 180, 41, 0.08);
      padding: 6px 12px;
      border-radius: 999px;
    }

    .controls {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    button {
      cursor: pointer;
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      padding: 8px 14px;
      border-radius: 10px;
      font-size: 0.9rem;
      transition: transform 0.15s ease, border-color 0.15s ease, background 0.15s ease;
    }

    button:hover {
      border-color: rgba(240, 180, 41, 0.55);
      transform: translateY(-1px);
    }

    button.primary {
      background: var(--accent);
      color: #08101c;
      border-color: var(--accent);
      font-weight: 600;
    }

    main {
      width: 100%;
      max-width: 820px;
      display: grid;
      gap: 20px;
    }

    .hero {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 32px 24px;
      text-align: center;
      backdrop-filter: blur(10px);
    }

    .hero h1 {
      font-size: clamp(1.8rem, 4vw, 2.75rem);
      margin-bottom: 8px;
    }

    .subtitle {
      color: var(--muted);
      font-size: 1rem;
      margin-bottom: 28px;
    }

    .days-big {
      font-size: clamp(3.5rem, 11vw, 6rem);
      font-weight: 800;
      line-height: 1;
      color: var(--accent);
      margin-bottom: 8px;
    }

    .days-label {
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.12em;
      font-size: 0.85rem;
      margin-bottom: 24px;
    }

    .clock-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      max-width: 480px;
      margin: 0 auto 28px;
    }

    .unit-box {
      background: rgba(6, 13, 23, 0.55);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px 10px;
    }

    .unit-val {
      font-size: 1.5rem;
      font-weight: 700;
      display: block;
    }

    .unit-name {
      font-size: 0.78rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.08em;
    }

    .progress-wrap {
      text-align: left;
      max-width: 620px;
      margin: 0 auto;
    }

    .progress-meta {
      display: flex;
      justify-content: space-between;
      font-size: 0.88rem;
      color: var(--muted);
      margin-bottom: 8px;
    }

    .progress-track {
      width: 100%;
      height: 10px;
      background: rgba(255, 255, 255, 0.08);
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--accent-2), var(--accent));
      border-radius: 999px;
      transition: width 0.25s ease;
    }

    .sim-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 20px 24px;
    }

    .sim-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 12px;
      flex-wrap: wrap;
    }

    .sim-header h2 {
      font-size: 1.05rem;
    }

    .sim-date {
      color: var(--accent);
      font-weight: 600;
      font-size: 0.92rem;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--accent);
      cursor: pointer;
    }

    .secondary-actions {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .status-msg {
      font-size: 0.9rem;
      color: var(--muted);
    }

    footer {
      margin-top: 32px;
      color: var(--muted);
      font-size: 0.85rem;
      text-align: center;
    }
  </style>
</head>
<body>
  <header class="topbar">
    <span class="badge">Turma Fortuna • 2029</span>
    <div class="controls">
      <button id="btnAudio" type="button">♪ Som: Desligado</button>
      <button id="btnClean" type="button">Tela limpa</button>
    </div>
  </header>

  <main>
    <section class="hero" aria-live="polite">
      <h1>Rumo à Formatura — Turma Fortuna</h1>
      <p class="subtitle">Alvo: 13 de dezembro de 2029</p>

      <div class="days-big" id="daysVal">--</div>
      <div class="days-label">dias restantes</div>

      <div class="clock-grid">
        <div class="unit-box">
          <span class="unit-val" id="hoursVal">--</span>
          <span class="unit-name">Horas</span>
        </div>
        <div class="unit-box">
          <span class="unit-val" id="minsVal">--</span>
          <span class="unit-name">Minutos</span>
        </div>
        <div class="unit-box">
          <span class="unit-val" id="secsVal">--</span>
          <span class="unit-name">Segundos</span>
        </div>
      </div>

      <div class="progress-wrap">
        <div class="progress-meta">
          <span id="startLabel">Início do ciclo</span>
          <span id="pctLabel">0%</span>
        </div>
        <div class="progress-track">
          <div class="progress-fill" id="progressFill"></div>
        </div>
      </div>
    </section>

    <section class="sim-box">
      <div class="sim-header">
        <h2>Simulador de data</h2>
        <span class="sim-date" id="simDateLabel">Data real</span>
      </div>
      <input id="simRange" type="range" min="0" max="1000" value="0" aria-label="Simular data da contagem" />
    </section>

    <div class="secondary-actions">
      <div class="controls">
        <button id="btnResetDate" type="button">Voltar para hoje</button>
        <button id="btnCopy" class="primary" type="button">Copiar resumo</button>
      </div>
      <span class="status-msg" id="statusMsg"></span>
    </div>
  </main>

  <footer>
    Publicado em GitHub Pages • Base inicial Turma Fortuna
  </footer>

  <script>
    (function () {
      const START_DATE = new Date("2026-01-01T00:00:00-03:00").getTime();
      const TARGET_DATE = new Date("2029-12-13T00:00:00-03:00").getTime();

      const els = {
        days: document.getElementById("daysVal"),
        hours: document.getElementById("hoursVal"),
        mins: document.getElementById("minsVal"),
        secs: document.getElementById("secsVal"),
        pct: document.getElementById("pctLabel"),
        fill: document.getElementById("progressFill"),
        simRange: document.getElementById("simRange"),
        simDateLabel: document.getElementById("simDateLabel"),
        btnResetDate: document.getElementById("btnResetDate"),
        btnCopy: document.getElementById("btnCopy"),
        btnAudio: document.getElementById("btnAudio"),
        btnClean: document.getElementById("btnClean"),
        statusMsg: document.getElementById("statusMsg")
      };

      let simulatedNow = null;
      let audioCtx = null;
      let audioEnabled = false;

      function playChime() {
        if (!audioEnabled) return;
        try {
          if (!audioCtx) {
            const AudioContextClass = window.AudioContext || window.webkitAudioContext;
            if (!AudioContextClass) return;
            audioCtx = new AudioContextClass();
          }
          if (audioCtx.state === "suspended") {
            audioCtx.resume();
          }
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = "sine";
          osc.frequency.setValueAtTime(523.25, audioCtx.currentTime);
          gain.gain.setValueAtTime(0.04, audioCtx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 0.25);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start();
          osc.stop(audioCtx.currentTime + 0.26);
        } catch (_err) {
          // Ignora falhas de áudio em navegadores restritivos
        }
      }

      function getCurrentTime() {
        return simulatedNow !== null ? simulatedNow : Date.now();
      }

      function formatTwo(n) {
        return String(Math.max(0, Math.floor(n))).padStart(2, "0");
      }

      function updateUI() {
        const now = getCurrentTime();
        const diff = Math.max(0, TARGET_DATE - now);

        const totalSeconds = Math.floor(diff / 1000);
        const days = Math.floor(totalSeconds / 86400);
        const hours = Math.floor((totalSeconds % 86400) / 3600);
        const mins = Math.floor((totalSeconds % 3600) / 60);
        const secs = totalSeconds % 60;

        const span = Math.max(1, TARGET_DATE - START_DATE);
        const rawPct = ((now - START_DATE) / span) * 100;
        const clampedPct = Math.min(100, Math.max(0, rawPct));

        if (els.days) els.days.textContent = days.toLocaleString("pt-BR");
        if (els.hours) els.hours.textContent = formatTwo(hours);
        if (els.mins) els.mins.textContent = formatTwo(mins);
        if (els.secs) els.secs.textContent = formatTwo(secs);
        if (els.pct) els.pct.textContent = clampedPct.toFixed(1) + "% concluído";
        if (els.fill) els.fill.style.width = clampedPct + "%";

        if (els.simDateLabel) {
          if (simulatedNow === null) {
            els.simDateLabel.textContent = "Data real (hoje)";
          } else {
            const d = new Date(simulatedNow);
            els.simDateLabel.textContent = "Simulado: " + d.toLocaleDateString("pt-BR");
          }
        }
      }

      if (els.simRange) {
        els.simRange.addEventListener("input", function () {
          const ratio = Number(els.simRange.value) / 1000;
          simulatedNow = START_DATE + ratio * (TARGET_DATE - START_DATE);
          updateUI();
        });
      }

      if (els.btnResetDate) {
        els.btnResetDate.addEventListener("click", function () {
          simulatedNow = null;
          if (els.simRange) els.simRange.value = "0";
          if (els.statusMsg) els.statusMsg.textContent = "Voltou para a data atual.";
          playChime();
          updateUI();
        });
      }

      if (els.btnCopy) {
        els.btnCopy.addEventListener("click", function () {
          const daysText = els.days ? els.days.textContent : "--";
          const summary = `Turma Fortuna (13/12/2029): faltam ${daysText} dias.`;
          if (navigator.clipboard && navigator.clipboard.writeText) {
            navigator.clipboard.writeText(summary).then(function () {
              if (els.statusMsg) els.statusMsg.textContent = "Resumo copiado!";
            }).catch(function () {
              if (els.statusMsg) els.statusMsg.textContent = summary;
            });
          } else if (els.statusMsg) {
            els.statusMsg.textContent = summary;
          }
          playChime();
        });
      }

      if (els.btnAudio) {
        els.btnAudio.addEventListener("click", function () {
          audioEnabled = !audioEnabled;
          els.btnAudio.textContent = audioEnabled ? "♪ Som: Ligado" : "♪ Som: Desligado";
          if (audioEnabled) playChime();
        });
      }

      if (els.btnClean) {
        els.btnClean.addEventListener("click", function () {
          document.body.classList.toggle("clean-mode");
          const isClean = document.body.classList.contains("clean-mode");
          els.btnClean.textContent = isClean ? "Mostrar controles" : "Tela limpa";
          playChime();
        });
      }

      updateUI();
      setInterval(updateUI, 1000);
    })();
  </script>
</body>
</html>
