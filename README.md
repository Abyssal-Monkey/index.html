# index.html<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Elektra — Cozy Desk</title>
  <style>
    :root {
      --bg: #141210;
      --card: #1f1b18;
      --border: #332c27;
      --accent: #c99768;
      --text: #ece6df;
      --muted: #9e9389;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: radial-gradient(circle at 50% 15%, #2a221c 0%, var(--bg) 65%);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 20px 16px 28px;
    }
    .header {
      width: 100%;
      max-width: 420px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 13px;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--muted);
    }
    .status-dot {
      display: inline-block;
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--muted);
      margin-right: 6px;
      transition: background 0.3s, box-shadow 0.3s;
    }
    .status-dot.speaking {
      background: var(--accent);
      box-shadow: 0 0 10px var(--accent);
    }
    .stage {
      width: 100%;
      max-width: 420px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 22px 18px;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      box-shadow: 0 18px 40px rgba(0,0,0,0.45);
      margin: 14px 0;
    }
    .avatar-ring {
      width: 148px;
      height: 148px;
      border-radius: 50%;
      border: 2px solid var(--border);
      padding: 5px;
      margin-bottom: 16px;
      transition: border-color 0.3s, transform 0.6s ease;
    }
    .avatar-ring.speaking {
      border-color: var(--accent);
      animation: breathe 2.8s ease-in-out infinite;
    }
    @keyframes breathe {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.03); }
    }
    .avatar-img {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      background: linear-gradient(145deg, #2d2621, #191512);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 42px;
      font-weight: 300;
      color: var(--accent);
      letter-spacing: 0.05em;
      object-fit: cover;
    }
    .line-box {
      min-height: 82px;
      font-size: 16px;
      line-height: 1.5;
      color: var(--text);
      margin: 6px 0 4px;
    }
    .mode-label {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--accent);
      margin-bottom: 4px;
    }
    .controls {
      width: 100%;
      max-width: 420px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }
    button {
      background: var(--card);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px 12px;
      font-size: 14px;
      font-weight: 500;
      cursor: pointer;
    }
    button:active {
      background: #2b2520;
      border-color: var(--accent);
    }
    .btn-primary {
      grid-column: span 2;
      background: var(--accent);
      color: #141210;
      border: none;
      font-weight: 600;
      padding: 15px;
    }
    .btn-quiet {
      grid-column: span 2;
      color: var(--muted);
      font-size: 13px;
      padding: 11px;
    }
  </style>
</head>
<body>
  <div class="header">
    <div><span id="dot" class="status-dot"></span>ELEKTRA</div>
    <div>COZY DESK</div>
  </div>

  <div class="stage">
    <div id="ring" class="avatar-ring">
      <!-- To use your reference portrait, save it next to this file as elektra.jpg -->
      <img id="avatar" class="avatar-img" src="elektra.jpg" alt="E"
           onerror="this.style.display='none'; document.getElementById('fallback').style.display='flex';" />
      <div id="fallback" class="avatar-img" style="display:none;">E</div>
    </div>
    <div id="mode" class="mode-label">Standby</div>
    <div id="line" class="line-box">Tap Wake Elektra to unlock audio on your iPhone.</div>
  </div>

  <div class="controls">
    <button class="btn-primary" onclick="speakLine('Wake', lines.wake)">Wake Elektra</button>
    <button onclick="speakLine('Companion', lines.companion)">Check In</button>
    <button onclick="speakLine('Research', lines.research)">Research Frame</button>
    <button onclick="speakLine('Troubleshoot', lines.troubleshoot)">One Step</button>
    <button onclick="speakLine('Reality Check', lines.honest)">Be Direct</button>
    <button class="btn-quiet" onclick="stopSpeech()">Quiet / Pause</button>
  </div>

  <script>
    const lines = {
      wake: "Hey. I'm here. No rush, one thing at a time. What are we looking at today?",
      companion: "Take a second and settle in. I'm not going anywhere, and we don't have to force anything.",
      research: "Let's start from first principles. Separate what's documented from what's inferred, and follow the incentives.",
      troubleshoot: "Slow down. Give me the single step you're stuck on, and we'll confirm it before touching anything else.",
      honest: "I'm an AI, not a human, and I'm not going to flatter you or pretend otherwise. If something doesn't hold up, I'll say so."
    };

    const dot = document.getElementById('dot');
    const ring = document.getElementById('ring');
    const modeEl = document.getElementById('mode');
    const lineEl = document.getElementById('line');

    function setSpeaking(active) {
      dot.classList.toggle('speaking', active);
      ring.classList.toggle('speaking', active);
    }

    function stopSpeech() {
      if ('speechSynthesis' in window) window.speechSynthesis.cancel();
      setSpeaking(false);
      modeEl.textContent = "Quiet";
    }

    function speakLine(mode, text) {
      stopSpeech();
      modeEl.textContent = mode;
      lineEl.textContent = text;
      if (!('speechSynthesis' in window)) return;

      const utter = new SpeechSynthesisUtterance(text);
      utter.rate = 0.78;   // Slow, deliberate pace (~0.8)
      utter.pitch = 0.85;  // Slightly lower register
      const voices = window.speechSynthesis.getVoices();
      const preferred = voices.find(v => /Samantha|Moira|Karen|Serena|Tessa|English/i.test(v.name) && v.lang.startsWith('en'));
      if (preferred) utter.voice = preferred;

      utter.onstart = () => setSpeaking(true);
      utter.onend = () => setSpeaking(false);
      utter.onerror = () => setSpeaking(false);
      window.speechSynthesis.speak(utter);
    }
  </script>
</body>
</html>
