## Olá! Eu sou o Izael R 🖐️

<!-- assets/cyber-terminal.svg -->
<svg xmlns="http://www.w3.org/2000/svg" width="800" height="340" viewBox="0 0 800 340" role="img" aria-label="Terminal Matrix com Izael codificado">
  <title>Izael Codificado</title>
  <style>
    text { font-family: ui-monospace, Consolas, "Courier New", monospace; }
    .line { opacity: 0; animation: show .4s ease forwards; }
    .d1 { animation-delay: .15s; } .d2 { animation-delay: .75s; }
    .d3 { animation-delay: 1.35s; } .d4 { animation-delay: 1.95s; }
    .d5 { animation-delay: 2.55s; } .d6 { animation-delay: 3.15s; }
    .d7 { animation-delay: 3.75s; } .d8 { animation-delay: 4.35s; }
    @keyframes show { to { opacity: 1; } }
    .cursor { animation: blink 1s step-end infinite; }
    @keyframes blink { 0%,49% { opacity: 1; } 50%,100% { opacity: 0; } }
    .scan { animation: scan 5s linear infinite; }
    @keyframes scan { from { transform: translateY(-70px); } to { transform: translateY(350px); } }
    .bar { transform-box: fill-box; transform-origin: left; transform: scaleX(0); animation: grow 4.4s .3s ease forwards; }
    @keyframes grow { to { transform: scaleX(1); } }
    .f1,.f2,.f3,.f4,.name,.sub { opacity: 0; }
    .f1 { animation: w1 5s linear forwards; } @keyframes w1 { 0%,3%{opacity:0} 4%,16%{opacity:1} 17%,100%{opacity:0} }
    .f2 { animation: w2 5s linear forwards; } @keyframes w2 { 0%,16%{opacity:0} 17%,29%{opacity:.85} 30%,100%{opacity:0} }
    .f3 { animation: w3 5s linear forwards; } @keyframes w3 { 0%,29%{opacity:0} 30%,42%{opacity:.9} 43%,100%{opacity:0} }
    .f4 { animation: w4 5s linear forwards; } @keyframes w4 { 0%,42%{opacity:0} 43%,54%{opacity:.95} 55%,100%{opacity:0} }
    .name { animation: wname 5s linear forwards; }
    @keyframes wname { 0%,54%{opacity:0} 55%{opacity:0;transform:translate(3px,0)} 60%{opacity:1;transform:translate(-3px,0)} 66%{opacity:.4} 72%,100%{opacity:1;transform:translate(0)} }
    .sub { animation: wsub 5s linear forwards; }
    @keyframes wsub { 0%,70%{opacity:0} 71%,100%{opacity:1} }
    .glow { filter: drop-shadow(0 0 8px rgba(0,255,136,.65)); }
  </style>
  <defs>
    <linearGradient id="grad" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#00ff88"/><stop offset="1" stop-color="#00ccff"/>
    </linearGradient>
    <linearGradient id="scanGrad" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#00ff88" stop-opacity="0"/>
      <stop offset=".5" stop-color="#00ff88" stop-opacity=".12"/>
      <stop offset="1" stop-color="#00ff88" stop-opacity="0"/>
    </linearGradient>
    <clipPath id="clip"><rect width="800" height="340" rx="12"/></clipPath>
  </defs>

  <rect width="800" height="340" rx="12" fill="#0d1117"/>
  <g clip-path="url(#clip)">
    <rect width="800" height="37" fill="#161b22"/>
    <rect y="36" width="800" height="1" fill="#21262d"/>
    <circle cx="18" cy="18" r="6" fill="#ff5f56"/>
    <circle cx="38" cy="18" r="6" fill="#ffbd2e"/>
    <circle cx="58" cy="18" r="6" fill="#27c93f"/>
    <rect class="scan" width="800" height="70" fill="url(#scanGrad)"/>
  </g>
  <text x="76" y="23" font-size="12" fill="#8b949e">izael@kali: ~/seguranca — terminal</text>
  <text x="690" y="23" font-size="11" fill="#00ff88">● ONLINE</text>

  <text class="line d1 glow" x="24" y="62" font-size="15" fill="#e6edf3"><tspan fill="#00ff88">$</tspan> whoami</text>
  <text class="line d2" x="24" y="86" font-size="14" fill="#e6edf3"><tspan fill="#00ff88">&gt;</tspan> Izael — Cibersegurança &amp; Desenvolvedor</text>
  <text class="line d3" x="24" y="110" font-size="14" fill="#e6edf3"><tspan fill="#00ff88">$</tspan> decrypt --usuario izael --modo matrix</text>
  <text class="line d4" x="24" y="134" font-size="14"><tspan fill="#8b949e">22/tcp </tspan><tspan fill="#00ff88">open</tspan><tspan fill="#e6edf3"> ssh</tspan><tspan fill="#8b949e"> | 443/tcp </tspan><tspan fill="#00ff88">open</tspan><tspan fill="#e6edf3"> https</tspan><tspan fill="#8b949e"> | 80/tcp </tspan><tspan fill="#00ff88">open</tspan><tspan fill="#e6edf3"> dev</tspan></text>
  <text class="line d5" x="24" y="158" font-size="14" fill="#e6edf3"><tspan fill="#00ff88">$</tspan> ./codificado --liberar</text>
  <text class="line d6" x="24" y="182" font-size="14" fill="#00ff88">[✓] Python [✓] Linux [✓] Redes [✓] Pentest Ético</text>
  <text class="line d7 glow" x="24" y="206" font-size="15" font-weight="bold" fill="#00ff88">ACESSO LIBERADO <tspan class="cursor">▊</tspan></text>
  <text class="line d8" x="24" y="230" font-size="13" fill="#58a6ff">$ git commit -m "evoluindo todos os dias"</text>

  <rect x="24" y="240" width="752" height="6" rx="3" fill="#21262d"/>
  <rect class="bar" x="24" y="240" width="752" height="6" rx="3" fill="url(#grad)"/>
  <line x1="24" y1="256" x2="776" y2="256" stroke="#21262d" stroke-dasharray="4 4"/>

  <text class="f1" x="406" y="300" text-anchor="middle" font-size="42" font-weight="800" letter-spacing="10" fill="#58a6ff">!$%*?</text>
  <text class="f2" x="406" y="300" text-anchor="middle" font-size="42" font-weight="800" letter-spacing="10" fill="#58a6ff">I$%*?</text>
  <text class="f3" x="406" y="300" text-anchor="middle" font-size="42" font-weight="800" letter-spacing="10" fill="#00ff88">IZ$*?</text>
  <text class="f4" x="406" y="300" text-anchor="middle" font-size="42" font-weight="800" letter-spacing="10" fill="#00ff88">IZA!?</text>
  <text class="name glow" x="406" y="300" text-anchor="middle" font-size="42" font-weight="800" letter-spacing="10" fill="#00ff88">IZAEL</text>
  <text class="sub" x="402" y="326" text-anchor="middle" font-size="13" letter-spacing="3" fill="#e6edf3">&gt; CODIFICADO // ACESSO LIBERADO <tspan class="cursor" fill="#00ff88">▊</tspan></text>

  <rect width="800" height="340" rx="12" fill="none" stroke="#00ff88" stroke-opacity=".35"/>
</svg>

## 🔥 Skills
<!-- Skills: Programming Languages -->
  <div style="flex-basis: 48%;">
    <h3>Programming Languages</h3>
    <img align="center" alt="Js" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-plain.svg">
    <img align="center" alt="HTML" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original.svg">
    <img align="center" alt="CSS" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original.svg">
    <img align="center" alt="Python" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg">
    <img align="center" alt="C" height="30" width="40" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg">
  </div>
  
  <!-- Skills: Tools & Frameworks -->
  <div style="flex-basis: 48%;">
    <h3>Tools & Frameworks</h3>
    <img align="center" alt="VScode" height="30" width="40" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg">
    <img align="center" alt="Jupyter" height="30" width="40" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original.svg">
    <img align="center" alt="Chris-AWS" height="30" width="40" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg">
    <img align="center" alt="Bash" height="30" width="40" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg">
  </div>
  
  <!-- Skills: Libraries -->
  <div style="flex-basis: 48%;">
    <h3>Libraries</h3>
    <img align="center" alt="Numpy" height="30" width="40" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg">
    <img align="center" alt="Pandas" src="https://raw.githubusercontent.com/devicons/devicon/2ae2a900d2f041da66e950e4d48052658d850630/icons/pandas/pandas-original.svg" alt="pandas" width="40" height="40"/>
    <img align="center" alt="Seaborn" src="https://seaborn.pydata.org/_images/logo-mark-lightbg.svg" alt="seaborn" width="40" height="40"/>
    <img align="center" alt="Scikit-learn" src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" alt="scikit_learn" width="40" height="40"/>
  </div>
