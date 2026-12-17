<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>officialsachinsingh / README.md — Final GitHub Preview</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Fira Code & Inter Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@500;600&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'BlinkMacSystemFont', '"Segoe UI"', 'Helvetica', 'Arial', 'sans-serif'],
            mono: ['"Fira Code"', 'ui-monospace', 'SFMono-Regular', '"SF Mono"', 'Menlo', 'Consolas', 'monospace']
          }
        }
      }
    };
  </script>
  <style>
    /* Exact GitHub Light & Dark Mode Tokens */
    :root {
      --bg-canvas: #ffffff;
      --bg-subtle: #f6f8fa;
      --bg-card: #ffffff;
      --bg-code: #f6f8fa;
      --border-default: #d0d7de;
      --border-muted: #d8dee4;
      --text-primary: #1f2328;
      --text-secondary: #656d76;
      --link-color: #0969da;
      --btn-bg: #f6f8fa;
      --btn-hover: #eaeef2;
      --tab-active-border: #fd8c73;
      --analytics-bg: #f6f8fa;
      --analytics-border: #e1e4e8;
      --analytics-title: #0969da;
      --analytics-muted: #57606a;
      --analytics-divider: #d0d7de;
    }

    html.dark {
      --bg-canvas: #0d1117;
      --bg-subtle: #161b22;
      --bg-card: #0d1117;
      --bg-code: #161b22;
      --border-default: #30363d;
      --border-muted: #21262d;
      --text-primary: #e6edf3;
      --text-secondary: #8b949e;
      --link-color: #2f81f7;
      --btn-bg: #21262d;
      --btn-hover: #30363d;
      --tab-active-border: #f78166;
      --analytics-bg: #161b22;
      --analytics-border: #21262d;
      --analytics-title: #58a6ff;
      --analytics-muted: #8b949e;
      --analytics-divider: #30363d;
    }

    * {
      box-sizing: border-box;
    }

    body {
      background-color: var(--bg-canvas);
      color: var(--text-primary);
      font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
      transition: background-color 0.25s ease, color 0.25s ease;
      -webkit-font-smoothing: antialiased;
    }

    /* Sticky Toolbar & Card Chrome */
    .gh-toolbar {
      background-color: var(--bg-subtle);
      border-bottom: 1px solid var(--border-default);
      transition: background-color 0.25s ease, border-color 0.25s ease;
    }

    .gh-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-default);
      border-radius: 6px;
      overflow: hidden;
      transition: background-color 0.25s ease, border-color 0.25s ease;
    }

    .gh-card-header {
      background-color: var(--bg-subtle);
      border-bottom: 1px solid var(--border-default);
      transition: background-color 0.25s ease, border-color 0.25s ease;
    }

    .gh-btn {
      background-color: var(--btn-bg);
      border: 1px solid var(--border-default);
      color: var(--text-primary);
      transition: background-color 0.15s ease, border-color 0.15s ease;
    }

    .gh-btn:hover {
      background-color: var(--btn-hover);
    }

    /* Toolbar View Tabs */
    .tab-btn {
      position: relative;
      color: var(--text-secondary);
      padding: 6px 12px;
      border-radius: 6px;
      font-size: 13px;
      font-weight: 500;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      cursor: pointer;
      transition: background-color 0.15s ease, color 0.15s ease;
    }

    .tab-btn:hover {
      background-color: var(--btn-hover);
      color: var(--text-primary);
    }

    .tab-btn.active {
      color: var(--text-primary);
      font-weight: 600;
      background-color: var(--btn-bg);
      border: 1px solid var(--border-default);
    }

    /* GitHub Markdown Typography */
    .markdown-body {
      font-size: 15.5px;
      line-height: 1.6;
      color: var(--text-primary);
      word-wrap: break-word;
    }

    .markdown-body h3 {
      font-size: 1.25em;
      font-weight: 600;
      margin-top: 24px;
      margin-bottom: 14px;
      line-height: 1.25;
      color: var(--text-primary);
    }

    .markdown-body hr {
      height: 1px;
      padding: 0;
      margin: 26px 0;
      background-color: var(--border-muted);
      border: 0;
    }

    .markdown-body ul {
      padding-left: 1.6em;
      list-style-type: disc;
      margin-bottom: 16px;
    }

    .markdown-body li {
      margin-top: 0.35em;
    }

    .markdown-body a.gh-link {
      color: var(--link-color);
      text-decoration: none;
    }

    .markdown-body a.gh-link:hover {
      text-decoration: underline;
    }

    /* Flat-square inline header badges */
    .flat-badge {
      display: inline-flex;
      align-items: center;
      font-size: 11px;
      font-weight: 500;
      border-radius: 2px;
      overflow: hidden;
      line-height: 1;
      vertical-align: middle;
    }

    .flat-badge-label {
      background-color: #555555;
      color: #ffffff;
      padding: 5px 8px;
    }

    .flat-badge-val {
      background-color: #0e75b6;
      color: #ffffff;
      padding: 5px 8px;
      font-weight: 600;
    }

    /* Crisp "for-the-badge" uppercase inline pill badges */
    .pill-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 6px 12px;
      border-radius: 3px;
      color: #ffffff;
      line-height: 1;
      text-decoration: none;
      transition: transform 0.15s ease, opacity 0.15s ease, filter 0.15s ease;
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.12);
    }

    .pill-badge:hover {
      transform: translateY(-1px);
      filter: brightness(1.06);
    }

    .pill-badge.dark-text {
      color: #111111;
    }

    /* Project Repo Cards */
    .repo-card {
      background-color: var(--analytics-bg);
      border: 1px solid var(--border-default);
      border-radius: 6px;
      padding: 16px;
      transition: border-color 0.2s ease, transform 0.15s ease, background-color 0.25s ease;
      text-decoration: none;
      display: block;
    }

    .repo-card:hover {
      border-color: var(--link-color);
      transform: translateY(-1px);
    }

    /* Theme-adaptive Analytics Cards */
    .analytics-card {
      background-color: var(--analytics-bg);
      border: 1px solid var(--analytics-border);
      border-radius: 6px;
      transition: background-color 0.25s ease, border-color 0.25s ease;
    }

    /* Typing Animation Cursor */
    .typing-cursor {
      display: inline-block;
      width: 2px;
      height: 1.15em;
      background-color: #0e75b6;
      margin-left: 3px;
      vertical-align: -0.18em;
      animation: blink 0.8s steps(2, start) infinite;
    }

    @keyframes blink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }

    /* Smooth SVG Wave Drift */
    .wave-path-1 {
      animation: waveDrift1 9s ease-in-out infinite alternate;
      transform-origin: center;
    }

    .wave-path-2 {
      animation: waveDrift2 12s ease-in-out infinite alternate;
      transform-origin: center;
    }

    @keyframes waveDrift1 {
      0% { transform: translateX(0px); }
      100% { transform: translateX(-28px); }
    }

    @keyframes waveDrift2 {
      0% { transform: translateX(-18px); }
      100% { transform: translateX(18px); }
    }

    /* Raw Markdown Pre Block */
    .raw-pre {
      background-color: var(--bg-code);
      color: var(--text-primary);
      font-family: "Fira Code", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 13px;
      line-height: 1.55;
      overflow-x: auto;
      white-space: pre;
      tab-size: 2;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    /* Toast Notification */
    #toast {
      position: fixed;
      bottom: 24px;
      right: 24px;
      z-index: 50;
      transform: translateY(16px);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease, transform 0.2s ease;
    }

    #toast.show {
      transform: translateY(0);
      opacity: 1;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Sticky Top Toolbar -->
  <header class="gh-toolbar sticky top-0 z-30 px-3 sm:px-6 py-2.5">
    <div class="max-w-[940px] mx-auto flex flex-wrap items-center justify-between gap-2.5">
      <!-- 1. Repository Breadcrumb -->
      <div class="flex items-center gap-2 min-w-0">
        <svg class="w-5 h-5 shrink-0" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
          <path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"/>
        </svg>
        <div class="flex items-center gap-1 font-mono text-xs sm:text-sm truncate">
          <a href="https://github.com/officialsachinsingh" target="_blank" rel="noopener noreferrer"
             class="hover:underline font-medium" style="color: var(--link-color);">officialsachinsingh</a>
          <span style="color: var(--text-secondary);">/</span>
          <span class="font-semibold" style="color: var(--text-primary);">README<span style="color: var(--text-secondary);">.md</span></span>
        </div>
      </div>

      <!-- 2. View Tabs & 3. Light/Dark Mode Toggle -->
      <div class="flex items-center gap-2 flex-wrap">
        <nav class="flex items-center gap-1" aria-label="View mode">
          <button id="tabPreview" type="button" class="tab-btn active" aria-pressed="true">
            <svg class="w-4 h-4" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
              <path d="M8 2c1.981 0 3.671.992 4.933 2.078 1.27 1.091 2.187 2.345 2.637 3.023a1.62 1.62 0 0 1 0 1.798c-.45.678-1.367 1.932-2.637 3.023C11.67 13.008 9.981 14 8 14c-1.981 0-3.671-.992-4.933-2.078C1.797 10.83.88 9.576.43 8.898a1.62 1.62 0 0 1 0-1.798c.45-.677 1.367-1.931 2.637-3.022C4.33 2.992 6.019 2 8 2ZM1.679 7.932a.12.12 0 0 0 0 .136c.411.622 1.241 1.75 2.366 2.717C5.176 11.758 6.527 12.5 8 12.5c1.473 0 2.825-.742 3.955-1.715 1.124-.967 1.954-2.096 2.366-2.717a.12.12 0 0 0 0-.136c-.412-.621-1.242-1.75-2.366-2.717C10.824 4.242 9.473 3.5 8 3.5c-1.473 0-2.824.742-3.955 1.715-1.124.967-1.954 2.096-2.366 2.717ZM8 10a2 2 0 1 1-.001-3.999A2 2 0 0 1 8 10Z"/>
            </svg>
            Preview
          </button>
          <button id="tabRaw" type="button" class="tab-btn" aria-pressed="false">
            <svg class="w-4 h-4" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
              <path d="m11.28 3.22 4.25 4.25a.75.75 0 0 1 0 1.06l-4.25 4.25a.749.749 0 0 1-1.275-.326.749.749 0 0 1 .215-.734L13.94 8l-3.72-3.72a.749.749 0 0 1 .326-1.275.749.749 0 0 1 .734.215Zm-6.56 0a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042L2.06 8l3.72 3.72a.749.749 0 0 1-.326 1.275.749.749 0 0 1-.734-.215L.47 8.53a.75.75 0 0 1 0-1.06Z"/>
            </svg>
            Raw Markdown
          </button>
        </nav>

        <div class="h-5 w-px hidden sm:block" style="background-color: var(--border-default);"></div>

        <button id="themeToggle" type="button"
                class="gh-btn inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md text-xs font-medium cursor-pointer"
                aria-label="Toggle Light and Dark Mode">
          <!-- Sun icon (visible in Dark mode) -->
          <svg id="sunIcon" class="w-4 h-4 text-amber-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="5"></circle>
            <line x1="12" y1="1" x2="12" y2="3"></line>
            <line x1="12" y1="21" x2="12" y2="23"></line>
            <line x1="4.22" y1="4.22" x2="5.64" y2="5.64"></line>
            <line x1="18.36" y1="18.36" x2="19.78" y2="19.78"></line>
            <line x1="1" y1="12" x2="3" y2="12"></line>
            <line x1="21" y1="12" x2="23" y2="12"></line>
            <line x1="4.22" y1="19.78" x2="5.64" y2="18.36"></line>
            <line x1="18.36" y1="5.64" x2="19.78" y2="4.22"></line>
          </svg>
          <!-- Moon icon (visible in Light mode) -->
          <svg id="moonIcon" class="w-4 h-4 text-slate-600 hidden" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path>
          </svg>
          <span id="themeLabel">Light</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 w-full max-w-[940px] mx-auto px-3 sm:px-6 py-5 sm:py-8">

    <!-- ===== VIEW 1: PREVIEW ===== -->
    <section id="previewView" class="gh-card shadow-sm">
      <!-- Card Header -->
      <div class="gh-card-header px-4 py-2.5 flex items-center justify-between text-xs font-mono">
        <div class="flex items-center gap-2">
          <svg class="w-4 h-4 shrink-0" style="color: var(--text-secondary);" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
            <path d="M0 1.75A.75.75 0 0 1 .75 1h4.253c1.227 0 2.317.59 3 1.501A3.743 3.743 0 0 1 11.006 1h4.245a.75.75 0 0 1 .75.75v10.5a.75.75 0 0 1-.75.75h-4.507a2.25 2.25 0 0 0-1.591.659l-.622.621a.75.75 0 0 1-1.06 0l-.622-.621A2.25 2.25 0 0 0 5.258 13H.75a.75.75 0 0 1-.75-.75Zm7.251 10.324.004-5.073-.002-2.253A2.25 2.25 0 0 0 5.003 2.5H1.5v9h3.757a3.75 3.75 0 0 1 1.994.574ZM8.755 4.75l-.004 7.322a3.752 3.752 0 0 1 1.992-.572H14.5v-9h-3.495a2.25 2.25 0 0 0-2.25 2.25Z"/>
          </svg>
          <span>README.md</span>
        </div>
        <span style="color: var(--text-secondary);" id="modeIndicator">GitHub Dark</span>
      </div>

      <!-- Rendered Markdown Body -->
      <article class="markdown-body">

        <!-- 1. Animated SVG Waving Header Banner -->
        <div class="w-full overflow-hidden">
          <svg class="block w-full h-[140px] sm:h-[168px]" viewBox="0 0 940 168" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Sachin Kumar Singh animated wave header">
            <defs>
              <linearGradient id="headerWaveGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#0d1117" />
                <stop offset="100%" stop-color="#0e75b6" />
              </linearGradient>
            </defs>
            <!-- Soft back wave -->
            <path class="wave-path-2" d="M-40,126 C180,174 360,92 580,136 C760,170 860,118 1000,128 L1000,0 L-40,0 Z" fill="#0e75b6" opacity="0.32" />
            <!-- Main gradient wave -->
            <path class="wave-path-1" d="M-40,118 C140,164 340,86 560,130 C740,166 860,104 1000,122 L1000,0 L-40,0 Z" fill="url(#headerWaveGrad)" />
            <!-- Subtle crisp bottom arc for visual polish -->
            <text x="470" y="76" text-anchor="middle" fill="#ffffff" font-family="Inter, system-ui, -apple-system, sans-serif" font-size="38" font-weight="700" letter-spacing="-0.02em">
              Sachin Kumar Singh
            </text>
          </svg>
        </div>

        <div class="px-5 sm:px-10 pt-3 pb-7">

          <!-- 2. Live Animated Typing Subtitle -->
          <div class="text-center min-h-[34px] flex items-center justify-center mb-4">
            <span class="font-mono font-semibold text-base sm:text-[21px]" style="color: #0e75b6;">
              <span id="typingText"></span><span class="typing-cursor" aria-hidden="true"></span>
            </span>
          </div>

          <!-- 3. Profile Views & Followers Flat-Square Badges -->
          <div class="flex flex-wrap items-center justify-center gap-2 mb-4">
            <span class="flat-badge" aria-label="Profile Views">
              <span class="flat-badge-label">Profile Views</span>
              <span class="flat-badge-val">1,420</span>
            </span>
            <a href="https://github.com/officialsachinsingh" target="_blank" rel="noopener noreferrer" class="flat-badge hover:opacity-90 transition-opacity" aria-label="GitHub Followers">
              <span class="flat-badge-label">Followers</span>
              <span class="flat-badge-val">GitHub</span>
            </a>
          </div>

          <!-- 4. Centered Tagline -->
          <p class="max-w-2xl mx-auto text-center text-[15px] sm:text-base leading-relaxed mb-2">
            Building scalable backend systems with <strong>Python, Django &amp; DRF</strong> — blending software engineering, <strong>Digital Marketing, SEO, Graphic Design</strong>, and <strong>DJI Drone Instruction</strong> from Nepal 🇳🇵.
          </p>

          <hr />

          <!-- 5. About Me -->
          <h3>👨‍💻 About Me</h3>
          <ul>
            <li>Backend developer specializing in <strong>Python, Django, Django REST Framework (DRF), and PostgreSQL</strong></li>
            <li>Experienced in <strong>Digital Marketing, SEO, Social Media Management, and Graphic Design</strong></li>
            <li><strong>DJI Drone Instructor</strong> training operators in flight operations and safety protocols</li>
            <li>Actively working on <strong>machine learning &amp; explainable AI</strong> research projects</li>
            <li>🌐 <strong>Portfolio:</strong> <a class="gh-link" href="https://www.sachinkumarsingh1.com.np" target="_blank" rel="noopener noreferrer">sachinkumarsingh1.com.np</a></li>
            <li>📫 <strong>Email:</strong> <a class="gh-link" href="mailto:sachinsing0523@gmail.com">sachinsing0523@gmail.com</a></li>
          </ul>

          <hr />

          <!-- 6. Featured Projects -->
          <h3>🚀 Featured Projects</h3>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3.5 mb-2">
            <a href="https://github.com/officialsachinsingh/Explainable-UAV-Swarm-IDS" target="_blank" rel="noopener noreferrer" class="repo-card">
              <div class="flex items-center gap-2 mb-2">
                <svg class="w-4 h-4 shrink-0" style="color: var(--text-secondary);" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
                  <path d="M2 2.5A2.5 2.5 0 0 1 4.5 0h8.75a.75.75 0 0 1 .75.75v12.5a.75.75 0 0 1-.75.75h-2.5a.75.75 0 0 1 0-1.5h1.75v-2h-8a1 1 0 0 0-.714 1.7.75.75 0 1 1-1.072 1.05A2.495 2.495 0 0 1 2 11.5Zm10.5-1h-8a1 1 0 0 0-1 1v6.708A2.486 2.486 0 0 1 4.5 9h8ZM5 12.25a.25.25 0 0 1 .25-.25h3.5a.25.25 0 0 1 .25.25v3.25a.25.25 0 0 1-.4.2l-1.45-1.087a.249.249 0 0 0-.3 0L5.4 15.7a.25.25 0 0 1-.4-.2Z"/>
                </svg>
                <span class="font-semibold text-sm truncate" style="color: var(--link-color);">Explainable-UAV-Swarm-IDS</span>
              </div>
              <p class="text-xs leading-relaxed mb-3" style="color: var(--text-secondary);">
                Lightweight explainable intrusion detection for UAV networks using tree ensembles (Random Forest, LightGBM) and SHAP on the UAVIDS-2025 dataset.
              </p>
              <div class="flex items-center gap-3 text-[11px]" style="color: var(--text-secondary);">
                <span class="inline-flex items-center gap-1.5">
                  <span class="w-2.5 h-2.5 rounded-full" style="background-color: #3572A5;"></span>
                  Python
                </span>
                <span>SHAP • LightGBM</span>
              </div>
            </a>

            <a href="https://github.com/officialsachinsingh/Explainable-Phishing-URL-Classification-" target="_blank" rel="noopener noreferrer" class="repo-card">
              <div class="flex items-center gap-2 mb-2">
                <svg class="w-4 h-4 shrink-0" style="color: var(--text-secondary);" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
                  <path d="M2 2.5A2.5 2.5 0 0 1 4.5 0h8.75a.75.75 0 0 1 .75.75v12.5a.75.75 0 0 1-.75.75h-2.5a.75.75 0 0 1 0-1.5h1.75v-2h-8a1 1 0 0 0-.714 1.7.75.75 0 1 1-1.072 1.05A2.495 2.495 0 0 1 2 11.5Zm10.5-1h-8a1 1 0 0 0-1 1v6.708A2.486 2.486 0 0 1 4.5 9h8ZM5 12.25a.25.25 0 0 1 .25-.25h3.5a.25.25 0 0 1 .25.25v3.25a.25.25 0 0 1-.4.2l-1.45-1.087a.249.249 0 0 0-.3 0L5.4 15.7a.25.25 0 0 1-.4-.2Z"/>
                </svg>
                <span class="font-semibold text-sm truncate" style="color: var(--link-color);">Explainable-Phishing-URL-Classification</span>
              </div>
              <p class="text-xs leading-relaxed mb-3" style="color: var(--text-secondary);">
                Explainable phishing URL detection pipeline on PhiUSIIL featuring domain isolation, feature ablation, SHAP analysis, and multi-model benchmarking.
              </p>
              <div class="flex items-center gap-3 text-[11px]" style="color: var(--text-secondary);">
                <span class="inline-flex items-center gap-1.5">
                  <span class="w-2.5 h-2.5 rounded-full" style="background-color: #3572A5;"></span>
                  Python
                </span>
                <span>PhiUSIIL • XAI</span>
              </div>
            </a>
          </div>

          <hr />

          <!-- 7. Tech Stack & Expertise -->
          <h3>🛠️ Tech Stack &amp; Expertise</h3>

          <p class="text-sm font-semibold mb-2">Backend &amp; Web Development</p>
          <div class="flex flex-wrap gap-2 mb-5">
            <span class="pill-badge" style="background:#3776AB;">Python</span>
            <span class="pill-badge" style="background:#092E20;">Django</span>
            <span class="pill-badge" style="background:#ff1709;">Django REST</span>
            <span class="pill-badge" style="background:#4169E1;">PostgreSQL</span>
            <span class="pill-badge" style="background:#4479A1;">MySQL</span>
            <span class="pill-badge" style="background:#777BB4;">PHP</span>
            <span class="pill-badge dark-text" style="background:#F7DF1E;">JavaScript</span>
            <span class="pill-badge" style="background:#E34F26;">HTML5</span>
            <span class="pill-badge" style="background:#1572B6;">CSS3</span>
          </div>

          <p class="text-sm font-semibold mb-2">Other Languages &amp; Frameworks</p>
          <div class="flex flex-wrap gap-2 mb-5">
            <span class="pill-badge" style="background:#00599C;">C</span>
            <span class="pill-badge" style="background:#00599C;">C++</span>
            <span class="pill-badge" style="background:#239120;">C#</span>
            <span class="pill-badge" style="background:#ED8B00;">Java</span>
            <span class="pill-badge" style="background:#02569B;">Flutter</span>
          </div>

          <p class="text-sm font-semibold mb-2">Marketing, Design &amp; Aviation</p>
          <div class="flex flex-wrap gap-2 mb-2">
            <span class="pill-badge" style="background:#FF6B00;">Digital Marketing</span>
            <span class="pill-badge" style="background:#4285F4;">SEO</span>
            <span class="pill-badge" style="background:#E4405F;">Social Media</span>
            <span class="pill-badge" style="background:#9B59B6;">Graphic Design</span>
            <span class="pill-badge" style="background:#000000; border: 1px solid #30363d;">DJI Drone Instructor</span>
          </div>

          <hr />

          <!-- 8. Connect With Me -->
          <h3>🌐 Connect With Me</h3>
          <div class="flex flex-wrap gap-2 mb-2">
            <a class="pill-badge" style="background:#0e75b6;" href="https://www.sachinkumarsingh1.com.np" target="_blank" rel="noopener noreferrer">Portfolio</a>
            <a class="pill-badge" style="background:#0077B5;" href="https://linkedin.com/in/sachin-singh-a6159b2b7/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
            <a class="pill-badge" style="background:#1877F2;" href="https://fb.com/profile.php?id=100017165984548&mibextid=zbwkwl" target="_blank" rel="noopener noreferrer">Facebook</a>
            <a class="pill-badge" style="background:#E4405F;" href="https://instagram.com/singhsachin_03?igsh=mtnnbgvsbnzodmmwdg==" target="_blank" rel="noopener noreferrer">Instagram</a>
            <a class="pill-badge" style="background:#FF0000;" href="https://www.youtube.com/@sushx_27k" target="_blank" rel="noopener noreferrer">YouTube</a>
            <a class="pill-badge" style="background:#D14836;" href="mailto:sachinsing0523@gmail.com">Email</a>
          </div>

          <hr />

          <!-- 9. GitHub Analytics (Theme-Adaptive Preview Mockups) -->
          <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
            <h3 class="!my-0">📊 GitHub Analytics</h3>
            <span class="text-[11px] font-mono px-2 py-0.5 rounded-full border"
                  style="border-color: var(--border-default); color: var(--text-secondary);">
              Theme-adaptive preview mockup
            </span>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-3.5 mb-3.5">
            <!-- Card A: Sachin's GitHub Stats -->
            <div class="analytics-card p-5 flex flex-col justify-between min-h-[168px]">
              <div class="flex items-center justify-between mb-3">
                <h4 class="text-sm font-semibold" style="color: var(--analytics-title);">Sachin's GitHub Stats</h4>
                <svg class="w-4 h-4" style="color: var(--analytics-muted);" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
                  <path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"/>
                </svg>
              </div>
              <div class="space-y-2 text-xs">
                <div class="flex items-center justify-between">
                  <span style="color: var(--text-primary);">⭐ Total Stars Earned</span>
                  <span class="font-mono font-semibold" style="color: var(--analytics-title);">24</span>
                </div>
                <div class="flex items-center justify-between">
                  <span style="color: var(--text-primary);">🕒 Total Commits (2026)</span>
                  <span class="font-mono font-semibold" style="color: var(--analytics-title);">312</span>
                </div>
                <div class="flex items-center justify-between">
                  <span style="color: var(--text-primary);">🔀 Total PRs</span>
                  <span class="font-mono font-semibold" style="color: var(--analytics-title);">18</span>
                </div>
                <div class="flex items-center justify-between">
                  <span style="color: var(--text-primary);">📦 Contributed to</span>
                  <span class="font-mono font-semibold" style="color: var(--analytics-title);">14</span>
                </div>
              </div>
            </div>

            <!-- Card B: Most Used Languages -->
            <div class="analytics-card p-5 flex flex-col justify-between min-h-[168px]">
              <h4 class="text-sm font-semibold mb-3" style="color: var(--analytics-title);">Most Used Languages</h4>
              <!-- Compact Horizontal Bar -->
              <div class="w-full h-3 rounded-full overflow-hidden flex mb-4" style="background-color: var(--analytics-divider);">
                <div style="width:42%; background:#3572A5;" title="Python 42%"></div>
                <div style="width:18%; background:#e34c26;" title="HTML 18%"></div>
                <div style="width:14%; background:#563d7c;" title="CSS 14%"></div>
                <div style="width:12%; background:#f1e05a;" title="JavaScript 12%"></div>
                <div style="width:8%; background:#4F5D95;" title="PHP 8%"></div>
                <div style="width:6%; background:#555555;" title="C 6%"></div>
              </div>
              <div class="grid grid-cols-2 gap-x-4 gap-y-1.5 text-xs">
                <div class="flex items-center justify-between">
                  <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#3572A5;"></span>Python</span>
                  <span class="font-mono" style="color: var(--analytics-muted);">42%</span>
                </div>
                <div class="flex items-center justify-between">
                  <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#e34c26;"></span>HTML</span>
                  <span class="font-mono" style="color: var(--analytics-muted);">18%</span>
                </div>
                <div class="flex items-center justify-between">
                  <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#563d7c;"></span>CSS</span>
                  <span class="font-mono" style="color: var(--analytics-muted);">14%</span>
                </div>
                <div class="flex items-center justify-between">
                  <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#f1e05a;"></span>JavaScript</span>
                  <span class="font-mono" style="color: var(--analytics-muted);">12%</span>
                </div>
                <div class="flex items-center justify-between">
                  <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#4F5D95;"></span>PHP</span>
                  <span class="font-mono" style="color: var(--analytics-muted);">8%</span>
                </div>
                <div class="flex items-center justify-between">
                  <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#555555;"></span>C</span>
                  <span class="font-mono" style="color: var(--analytics-muted);">6%</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Card C: Centered GitHub Streak -->
          <div class="flex justify-center">
            <div class="analytics-card w-full max-w-[540px] p-5">
              <div class="grid grid-cols-3 text-center">
                <div class="pr-2 border-r" style="border-color: var(--analytics-divider);">
                  <div class="text-xl sm:text-2xl font-bold font-mono" style="color: var(--text-primary);">312</div>
                  <div class="text-xs font-medium mt-0.5" style="color: var(--analytics-title);">Total Contributions</div>
                  <div class="text-[11px] mt-1" style="color: var(--analytics-muted);">2024 – Present</div>
                </div>
                <div class="px-2 border-r" style="border-color: var(--analytics-divider);">
                  <div class="text-xl sm:text-2xl font-bold font-mono" style="color: #0e75b6;">14</div>
                  <div class="text-xs font-medium mt-0.5" style="color: var(--analytics-title);">Current Streak</div>
                  <div class="text-[11px] mt-1" style="color: var(--analytics-muted);">Active</div>
                </div>
                <div class="pl-2">
                  <div class="text-xl sm:text-2xl font-bold font-mono" style="color: var(--text-primary);">42</div>
                  <div class="text-xs font-medium mt-0.5" style="color: var(--analytics-title);">Longest Streak</div>
                  <div class="text-[11px] mt-1" style="color: var(--analytics-muted);">Days</div>
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- 10. Animated SVG Waving Footer Banner -->
        <div class="w-full overflow-hidden">
          <svg class="block w-full h-[90px] sm:h-[104px]" viewBox="0 0 940 104" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Animated wave footer">
            <defs>
              <linearGradient id="footerWaveGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                <stop offset="0%" stop-color="#0e75b6" />
                <stop offset="100%" stop-color="#0d1117" />
              </linearGradient>
            </defs>
            <path class="wave-path-2" d="M-40,42 C180,0 380,82 600,32 C760,0 870,56 1000,38 L1000,104 L-40,104 Z" fill="#0e75b6" opacity="0.28" />
            <path class="wave-path-1" d="M-40,48 C160,12 360,86 580,38 C760,2 880,62 1000,44 L1000,104 L-40,104 Z" fill="url(#footerWaveGrad)" />
          </svg>
        </div>

      </article>
    </section>

    <!-- ===== VIEW 2: RAW MARKDOWN ===== -->
    <section id="rawView" class="gh-card shadow-sm hidden">
      <div class="gh-card-header px-4 py-2.5 flex flex-wrap items-center justify-between gap-2 text-xs font-mono">
        <div class="flex items-center gap-2">
          <span>README.md</span>
          <span style="color: var(--text-secondary);">• Ready to paste on GitHub</span>
        </div>
        <button id="copyBtn" type="button"
                class="gh-btn inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md text-xs font-sans font-medium cursor-pointer">
          <svg class="w-3.5 h-3.5" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
            <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"/>
            <path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"/>
          </svg>
          <span id="copyBtnText">Copy README.md</span>
        </button>
      </div>
      <pre id="rawMarkdownContent" class="raw-pre p-5"></pre>
    </section>

    <p class="text-center text-xs mt-5" style="color: var(--text-secondary);">
      Final preview of <span class="font-mono">officialsachinsingh/README.md</span> • Switch to <strong>Raw Markdown</strong> to copy the ready-to-paste GitHub code.
    </p>
  </main>

  <!-- Toast Notification -->
  <div id="toast" class="px-4 py-2.5 rounded-md text-xs font-medium text-white shadow-lg" style="background-color: #0e75b6;">
    README.md copied to clipboard!
  </div>

  <script>
    // Complete final README.md markdown for the Raw Markdown tab & Copy button
    const FINAL_README = `<div align="center">

<!-- Animated Wave Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:0e75b6&height=160&section=header&text=Sachin%20Kumar%20Singh&fontColor=ffffff&fontSize=42&fontAlignY=40" alt="Sachin Kumar Singh" />

<!-- Typing Animation Subtitle -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=21&pause=1200&color=0E75B6&center=true&vCenter=true&width=680&lines=Python+%26+Django+Developer;DRF+%26+PostgreSQL+Backend+Engineer;Digital+Marketing+%26+SEO+Specialist;Graphic+Designer+%7C+DJI+Drone+Instructor" alt="Typing SVG" />
</a>

<p>
  <img src="https://komarev.com/ghpvc/?username=officialsachinsingh&label=Profile%20Views&color=0e75b6&style=flat-square" alt="Profile Views" />
  <a href="https://github.com/officialsachinsingh">
    <img src="https://img.shields.io/github/followers/officialsachinsingh?label=Followers&style=flat-square&color=0e75b6" alt="GitHub Followers" />
  </a>
</p>

<p>Building scalable backend systems with <strong>Python, Django & DRF</strong> — blending software engineering, <strong>Digital Marketing, SEO, Graphic Design</strong>, and <strong>DJI Drone Instruction</strong> from Nepal 🇳🇵.</p>

</div>

---

### 👨‍💻 About Me

- Backend developer specializing in **Python, Django, Django REST Framework (DRF), and PostgreSQL**
- Experienced in **Digital Marketing, SEO, Social Media Management, and Graphic Design**
- **DJI Drone Instructor** training operators in flight operations and safety protocols
- Actively working on **machine learning & explainable AI** research projects
- 🌐 **Portfolio:** [sachinkumarsingh1.com.np](https://www.sachinkumarsingh1.com.np)
- 📫 **Email:** [sachinsing0523@gmail.com](mailto:sachinsing0523@gmail.com)

---

### 🚀 Featured Projects

- **[Explainable-UAV-Swarm-IDS](https://github.com/officialsachinsingh/Explainable-UAV-Swarm-IDS)** — Lightweight explainable intrusion detection for UAV networks using tree ensembles (Random Forest, LightGBM) and SHAP on the UAVIDS-2025 dataset.
- **[Explainable-Phishing-URL-Classification](https://github.com/officialsachinsingh/Explainable-Phishing-URL-Classification-)** — Explainable phishing URL detection pipeline on PhiUSIIL featuring domain isolation, feature ablation, SHAP analysis, and multi-model benchmarking.

---

### 🛠️ Tech Stack & Expertise

**Backend & Web Development**
<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/Django%20REST-ff1709?style=for-the-badge&logo=django&logoColor=white" alt="Django REST Framework" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
</p>

**Other Languages & Frameworks**
<p align="left">
  <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
</p>

**Marketing, Design & Aviation**
<p align="left">
  <img src="https://img.shields.io/badge/Digital%20Marketing-FF6B00?style=for-the-badge" alt="Digital Marketing" />
  <img src="https://img.shields.io/badge/SEO-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="SEO" />
  <img src="https://img.shields.io/badge/Social%20Media-E4405F?style=for-the-badge" alt="Social Media" />
  <img src="https://img.shields.io/badge/Graphic%20Design-9B59B6?style=for-the-badge" alt="Graphic Design" />
  <img src="https://img.shields.io/badge/DJI%20Drone%20Instructor-000000?style=for-the-badge&logo=dji&logoColor=white" alt="DJI Drone Instructor" />
</p>

---

### 🌐 Connect With Me

<p align="left">
  <a href="https://www.sachinkumarsingh1.com.np" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-0e75b6?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/sachin-singh-a6159b2b7/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://fb.com/profile.php?id=100017165984548&mibextid=zbwkwl" target="_blank">
    <img src="https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Facebook" />
  </a>
  <a href="https://instagram.com/singhsachin_03?igsh=mtnnbgvsbnzodmmwdg==" target="_blank">
    <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
  <a href="https://www.youtube.com/@sushx_27k" target="_blank">
    <img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" />
  </a>
  <a href="mailto:sachinsing0523@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### 📊 GitHub Analytics

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=officialsachinsingh&show_icons=true&hide_border=true&theme=github_dark&bg_color=0d1117&rank_icon=github" />
    <img height="165" src="https://github-readme-stats.vercel.app/api?username=officialsachinsingh&show_icons=true&hide_border=true&theme=default&rank_icon=github" alt="GitHub Stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=officialsachinsingh&layout=compact&langs_count=6&hide_border=true&theme=github_dark&bg_color=0d1117" />
    <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=officialsachinsingh&layout=compact&langs_count=6&hide_border=true&theme=default" alt="Top Languages" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-streak-stats.herokuapp.com/?user=officialsachinsingh&hide_border=true&theme=github-dark-blue&background=0d1117" />
    <img height="165" src="https://github-readme-streak-stats.herokuapp.com/?user=officialsachinsingh&hide_border=true&theme=default" alt="GitHub Streak" />
  </picture>
</p>

<!-- Animated Wave Footer -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0e75b6,100:0d1117&height=100&section=footer" alt="Footer" />`;

    // Populate Raw Markdown view
    const rawPre = document.getElementById('rawMarkdownContent');
    rawPre.textContent = FINAL_README;

    // 1. View Tab Switching (Preview <-> Raw Markdown)
    const tabPreview = document.getElementById('tabPreview');
    const tabRaw = document.getElementById('tabRaw');
    const previewView = document.getElementById('previewView');
    const rawView = document.getElementById('rawView');

    function setActiveTab(tab) {
      const isPreview = tab === 'preview';
      previewView.classList.toggle('hidden', !isPreview);
      rawView.classList.toggle('hidden', isPreview);
      tabPreview.classList.toggle('active', isPreview);
      tabRaw.classList.toggle('active', !isPreview);
      tabPreview.setAttribute('aria-pressed', String(isPreview));
      tabRaw.setAttribute('aria-pressed', String(!isPreview));
    }

    tabPreview.addEventListener('click', () => setActiveTab('preview'));
    tabRaw.addEventListener('click', () => setActiveTab('raw'));

    // 2. Light / Dark Mode Toggle
    const htmlEl = document.documentElement;
    const themeToggle = document.getElementById('themeToggle');
    const sunIcon = document.getElementById('sunIcon');
    const moonIcon = document.getElementById('moonIcon');
    const themeLabel = document.getElementById('themeLabel');
    const modeIndicator = document.getElementById('modeIndicator');

    themeToggle.addEventListener('click', () => {
      const isDark = htmlEl.classList.toggle('dark');
      sunIcon.classList.toggle('hidden', !isDark);
      moonIcon.classList.toggle('hidden', isDark);
      themeLabel.textContent = isDark ? 'Light' : 'Dark';
      modeIndicator.textContent = isDark ? 'GitHub Dark' : 'GitHub Light';
    });

    // 3. Copy README.md Button (using execCommand for iFrame compatibility)
    const copyBtn = document.getElementById('copyBtn');
    const copyBtnText = document.getElementById('copyBtnText');
    const toast = document.getElementById('toast');
    let toastTimer = null;

    copyBtn.addEventListener('click', () => {
      const textarea = document.createElement('textarea');
      textarea.value = FINAL_README;
      textarea.setAttribute('readonly', '');
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();

      try {
        document.execCommand('copy');
        copyBtnText.textContent = 'Copied!';
        toast.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toast.classList.remove('show');
          copyBtnText.textContent = 'Copy README.md';
        }, 2200);
      } catch (err) {
        copyBtnText.textContent = 'Copy failed';
      } finally {
        document.body.removeChild(textarea);
      }
    });

    // 4. Live Animated Typing Subtitle
    const typingEl = document.getElementById('typingText');
    const roles = [
      'Python & Django Developer',
      'DRF & PostgreSQL Backend Engineer',
      'Digital Marketing & SEO Specialist',
      'Graphic Designer | DJI Drone Instructor'
    ];

    let roleIndex = 0;
    let charIndex = 0;
    let isDeleting = false;

    function typeLoop() {
      const current = roles[roleIndex];
      if (!isDeleting) {
        typingEl.textContent = current.slice(0, charIndex + 1);
        charIndex++;
        if (charIndex === current.length) {
          isDeleting = true;
          setTimeout(typeLoop, 1300);
          return;
        }
        setTimeout(typeLoop, 55);
      } else {
        typingEl.textContent = current.slice(0, charIndex - 1);
        charIndex--;
        if (charIndex === 0) {
          isDeleting = false;
          roleIndex = (roleIndex + 1) % roles.length;
          setTimeout(typeLoop, 300);
          return;
        }
        setTimeout(typeLoop, 30);
      }
    }

    typeLoop();
  </script>
</body>
</html>
