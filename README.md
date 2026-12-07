
```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Meghna Rose — Data Analyst | Portfolio</title>
  <meta name="description" content="Portfolio of Meghna Rose, Data Analyst and Audit Analyst specializing in SQL, Excel VBA, Python, Power BI, Statistical Analysis, and Machine Learning." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            canvas: '#FAF9F6',
            surface: '#FFFFFF',
            ink: '#1C1E26',
            muted: '#525866',
            subtle: '#8B91A0',
            borderline: '#E6E4DD',
            lavender: {
              50: '#F5F3FF',
              100: '#EDE9FE',
              500: '#7C6FA6',
              700: '#5B4E87'
            },
            teal: {
              50: '#F0F9F9',
              100: '#DCEFEF',
              600: '#1F7A7A',
              700: '#175E5E'
            },
            slateaccent: {
              50: '#F1F6F9',
              600: '#3B6E8C'
            }
          },
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            serif: ['Instrument Serif', 'Georgia', 'serif'],
            mono: ['JetBrains Mono', 'monospace']
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #FAF9F6;
      color: #1C1E26;
      font-family: 'Inter', system-ui, sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    .editorial-grid {
      background-image:
        linear-gradient(to right, rgba(28, 30, 38, 0.035) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(28, 30, 38, 0.035) 1px, transparent 1px);
      background-size: 48px 48px;
    }

    .reveal {
      opacity: 0;
      transform: translateY(18px);
      transition: opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1), transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .reveal.is-visible {
      opacity: 1;
      transform: translateY(0);
    }

    @media (prefers-reduced-motion: reduce) {
      .reveal {
        opacity: 1;
        transform: none;
        transition: none;
      }
      html {
        scroll-behavior: auto;
      }
    }

    .card-hover {
      transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
    }

    .card-hover:hover {
      transform: translateY(-3px);
      box-shadow: 0 14px 32px -12px rgba(28, 30, 38, 0.08);
      border-color: #C9C3DF;
    }

    .nav-link-active {
      color: #1F7A7A;
      font-weight: 600;
    }
  </style>
</head>
<body class="selection:bg-lavender-100 selection:text-ink">

  <!-- Sticky Navigation -->
  <header class="sticky top-0 z-40 border-b border-borderline/80 bg-canvas/85 backdrop-blur-md">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-3.5 sm:px-6 lg:px-8">
      <a href="#top" class="flex items-center gap-2.5 group focus:outline-none">
        <span class="flex h-9 w-9 items-center justify-center rounded-xl bg-ink text-xs font-mono font-medium tracking-wider text-canvas transition-colors group-hover:bg-teal-600">
          MR
        </span>
        <div class="leading-tight">
          <span class="block text-sm font-semibold tracking-tight text-ink">Meghna Rose</span>
          <span class="block text-[11px] font-mono uppercase tracking-wider text-subtle">Data Analyst</span>
        </div>
      </a>

      <nav aria-label="Primary navigation" class="hidden md:flex items-center gap-7 text-sm text-muted">
        <a href="#about" class="nav-link hover:text-ink transition-colors">About</a>
        <a href="#skills" class="nav-link hover:text-ink transition-colors">Skills</a>
        <a href="#experience" class="nav-link hover:text-ink transition-colors">Experience</a>
        <a href="#projects" class="nav-link hover:text-ink transition-colors">Projects</a>
        <a href="#education" class="nav-link hover:text-ink transition-colors">Education</a>
        <a href="#contact" class="nav-link hover:text-ink transition-colors">Contact</a>
      </nav>

      <div class="flex items-center gap-2.5">
        <button id="nav-download-btn" type="button" class="hidden sm:inline-flex items-center gap-1.5 rounded-full border border-borderline bg-surface px-3.5 py-1.5 text-xs font-medium text-ink shadow-sm hover:border-teal-600 hover:text-teal-700 transition-colors">
          <i data-lucide="download" class="h-3.5 w-3.5"></i>
          Resume
        </button>
        <a href="#contact" class="inline-flex items-center gap-1.5 rounded-full bg-ink px-4 py-1.5 text-xs font-medium text-canvas hover:bg-teal-600 transition-colors">
          Get in Touch
        </a>
        <button id="mobile-menu-btn" type="button" aria-label="Toggle navigation menu" aria-expanded="false" class="md:hidden inline-flex items-center justify-center rounded-lg border border-borderline bg-surface p-2 text-ink">
          <i data-lucide="menu" class="h-4 w-4"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div id="mobile-menu" class="hidden md:hidden border-t border-borderline bg-surface px-4 py-4">
      <nav aria-label="Mobile navigation" class="flex flex-col gap-3 text-sm text-muted">
        <a href="#about" class="mobile-nav-link py-1 hover:text-ink">About</a>
        <a href="#skills" class="mobile-nav-link py-1 hover:text-ink">Skills</a>
        <a href="#experience" class="mobile-nav-link py-1 hover:text-ink">Experience</a>
        <a href="#projects" class="mobile-nav-link py-1 hover:text-ink">Projects</a>
        <a href="#education" class="mobile-nav-link py-1 hover:text-ink">Education</a>
        <a href="#contact" class="mobile-nav-link py-1 hover:text-ink">Contact</a>
        <button id="mobile-download-btn" type="button" class="mt-2 inline-flex items-center justify-center gap-2 rounded-lg border border-borderline bg-canvas px-4 py-2 text-xs font-medium text-ink">
          <i data-lucide="download" class="h-3.5 w-3.5"></i>
          Download Resume (PDF)
        </button>
      </nav>
    </div>
  </header>

  <main id="top">
    <!-- 1. HERO SECTION -->
    <section class="relative overflow-hidden border-b border-borderline editorial-grid">
      <div class="pointer-events-none absolute -top-24 right-0 h-80 w-80 rounded-full bg-lavender-100/60 blur-3xl"></div>
      <div class="pointer-events-none absolute bottom-0 -left-16 h-72 w-72 rounded-full bg-teal-100/50 blur-3xl"></div>

      <div class="relative mx-auto max-w-6xl px-4 py-14 sm:px-6 sm:py-20 lg:px-8 lg:py-24">
        <div class="grid grid-cols-1 gap-10 lg:grid-cols-12 lg:items-center">
          <!-- Left Column: Intro & CTAs -->
          <div class="lg:col-span-7 space-y-6">
            <div class="inline-flex items-center gap-2 rounded-full border border-borderline bg-surface/90 px-3.5 py-1.5 text-xs font-medium text-muted shadow-sm">
              <span class="h-2 w-2 rounded-full bg-teal-600"></span>
              <span>Audit Analyst · M.Sc. Statistics · SQL, Python &amp; Power BI</span>
            </div>

            <div class="space-y-3">
              <p class="font-serif text-3xl sm:text-4xl text-lavender-700 italic">
                Hi, I'm Meghna Rose.
              </p>
              <h1 class="text-3xl sm:text-5xl font-semibold tracking-tight text-ink leading-[1.12]">
                Data Analyst <span class="text-subtle font-light">|</span> Turning Data into <span class="underline decoration-lavender-500/50 decoration-2 underline-offset-4">Meaningful Insights</span>.
              </h1>
            </div>

            <p class="max-w-xl text-base sm:text-lg leading-relaxed text-muted">
              Data Analyst and Audit Analyst with hands-on experience in retail audit analytics, corporate risk exposure &amp; ESG datasets, and automated business reporting—backed by an M.Sc. in Statistics and strong foundations in SQL, Excel VBA, Python, and Power BI.
            </p>

            <div class="flex flex-wrap items-center gap-3.5 pt-2">
              <a href="#projects" class="inline-flex items-center gap-2 rounded-full bg-ink px-6 py-3 text-sm font-medium text-canvas shadow-sm hover:bg-teal-600 transition-colors">
                Explore My Work
                <i data-lucide="arrow-down-right" class="h-4 w-4"></i>
              </a>
              <button id="hero-download-btn" type="button" class="inline-flex items-center gap-2 rounded-full border border-borderline bg-surface px-6 py-3 text-sm font-medium text-ink shadow-sm hover:border-lavender-500 hover:bg-lavender-50/40 transition-colors">
                <i data-lucide="file-down" class="h-4 w-4 text-lavender-700"></i>
                Download Resume
              </button>
            </div>

            <!-- Quick Verified Highlights -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-4 border-t border-borderline/80">
              <div>
                <p class="font-mono text-lg font-semibold text-ink">M.Sc.</p>
                <p class="text-xs text-muted">Statistics, 2023</p>
              </div>
              <div>
                <p class="font-mono text-lg font-semibold text-ink">4</p>
                <p class="text-xs text-muted">Industry Roles</p>
              </div>
              <div>
                <p class="font-mono text-lg font-semibold text-ink">6</p>
                <p class="text-xs text-muted">Analytics Projects</p>
              </div>
              <div>
                <p class="font-mono text-lg font-semibold text-ink">7</p>
                <p class="text-xs text-muted">Certifications</p>
              </div>
            </div>
          </div>

          <!-- Right Column: Editorial Photo Placeholder + Live Analytics Widget -->
          <div class="lg:col-span-5 space-y-5">
            <!-- Professional Photo Placeholder Card -->
            <div class="rounded-2xl border border-borderline bg-surface p-4 shadow-sm">
              <div class="flex items-center gap-4">
                <div class="relative flex h-24 w-24 shrink-0 flex-col items-center justify-center rounded-xl border border-dashed border-lavender-500/60 bg-gradient-to-br from-lavender-50 via-surface to-teal-50 text-center">
                  <span class="font-serif text-2xl font-semibold text-ink">MR</span>
                  <span class="mt-0.5 text-[9px] font-mono uppercase tracking-wider text-lavender-700">Photo Slot</span>
                </div>
                <div class="min-w-0 flex-1">
                  <div class="flex items-center justify-between gap-2">
                    <h2 class="text-sm font-semibold text-ink truncate">Meghna Rose</h2>
                    <span class="rounded-full bg-teal-50 px-2.5 py-0.5 text-[11px] font-medium text-teal-700">Audit &amp; Data</span>
                  </div>
                  <p class="mt-1 text-xs text-muted">Audit Analyst at APLX (Audit Partnership) · Former Analyst, DOC at MSCI</p>
                  <div class="mt-2.5 flex flex-wrap items-center gap-2 text-[11px] text-subtle font-mono">
                    <span class="inline-flex items-center gap-1"><i data-lucide="graduation-cap" class="h-3 w-3 text-lavender-700"></i> St Joseph's, Bengaluru</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Interactive Analytics Visual (100% Grounded in Resume Counts) -->
            <div class="rounded-2xl border border-borderline bg-surface p-5 shadow-sm">
              <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                <div>
                  <span class="text-[11px] font-mono uppercase tracking-wider text-teal-600">Resume Telemetry</span>
                  <h3 class="text-sm font-semibold text-ink">Competency &amp; Portfolio Profile</h3>
                </div>
                <div class="inline-flex rounded-lg border border-borderline bg-canvas p-0.5 text-xs" role="tablist" aria-label="Chart view toggle">
                  <button type="button" id="chart-tab-skills" role="tab" aria-selected="true" class="rounded-md bg-surface px-2.5 py-1 font-medium text-ink shadow-sm transition-colors">
                    Skills
                  </button>
                  <button type="button" id="chart-tab-domains" role="tab" aria-selected="false" class="rounded-md px-2.5 py-1 font-medium text-muted hover:text-ink transition-colors">
                    Focus Areas
                  </button>
                </div>
              </div>
              <div class="relative h-56 w-full">
                <canvas id="heroAnalyticsChart" aria-label="Interactive chart summarizing Meghna Rose's skills and project focus areas"></canvas>
              </div>
              <p id="chart-caption" class="mt-3 text-[11px] text-subtle">
                Count of verified tools and methods listed per technical skill category in resume.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. ABOUT ME -->
    <section id="about" class="py-16 sm:py-20 border-b border-borderline">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8 reveal">
        <div class="grid grid-cols-1 gap-10 lg:grid-cols-12">
          <div class="lg:col-span-4">
            <span class="text-xs font-mono uppercase tracking-widest text-teal-600">01 / About Me</span>
            <h2 class="mt-2 font-serif text-3xl sm:text-4xl text-ink">Rigorous statistics meets operational audit.</h2>
          </div>

          <div class="lg:col-span-8 space-y-5 text-base leading-relaxed text-muted">
            <p>
              I am a <strong class="font-semibold text-ink">Data Analyst and Audit Analyst</strong> with an <strong class="font-semibold text-ink">M.Sc. in Statistics</strong> from St Joseph's College, Bengaluru, and a <strong class="font-semibold text-ink">B.Sc. in Mathematics</strong> from St Teresa's College, Ernakulam. My work bridges statistical rigor with practical business reporting and data validation.
            </p>
            <p>
              Across my roles in <strong class="font-semibold text-ink">retail audit analytics</strong> at APLX (Audit Partnership) and <strong class="font-semibold text-ink">corporate risk &amp; ESG data</strong> at MSCI, I have extracted and validated multi-store datasets using SQL, detected financial anomalies and potential revenue leakages, and automated reconciliation workflows with Excel VBA macros and advanced formulas.
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-3">
              <div class="rounded-xl border border-borderline bg-surface p-4">
                <div class="flex items-center gap-2 text-xs font-mono uppercase tracking-wider text-lavender-700">
                  <i data-lucide="shield-check" class="h-4 w-4"></i>
                  Audit &amp; Risk
                </div>
                <p class="mt-2 text-sm text-ink font-medium">POS, Inventory &amp; ESG Data</p>
                <p class="mt-1 text-xs text-muted">Anomaly detection, compliance exceptions, and data quality validation.</p>
              </div>
              <div class="rounded-xl border border-borderline bg-surface p-4">
                <div class="flex items-center gap-2 text-xs font-mono uppercase tracking-wider text-teal-600">
                  <i data-lucide="workflow" class="h-4 w-4"></i>
                  Automation
                </div>
                <p class="mt-2 text-sm text-ink font-medium">SQL &amp; Excel VBA Macros</p>
                <p class="mt-1 text-xs text-muted">Multi-store query joins and automated reconciliation reporting.</p>
              </div>
              <div class="rounded-xl border border-borderline bg-surface p-4">
                <div class="flex items-center gap-2 text-xs font-mono uppercase tracking-wider text-slateaccent-600">
                  <i data-lucide="sigma" class="h-4 w-4"></i>
                  Statistics &amp; ML
                </div>
                <p class="mt-2 text-sm text-ink font-medium">EDA &amp; Predictive Modeling</p>
                <p class="mt-1 text-xs text-muted">Hypothesis testing, regression, classification, and clustering.</p>
              </div>
            </div>

            <!-- Languages -->
            <div class="flex flex-wrap items-center gap-2 pt-2">
              <span class="text-xs font-mono uppercase tracking-wider text-subtle mr-2">Languages:</span>
              <span class="rounded-full border border-borderline bg-surface px-3 py-1 text-xs font-medium text-ink">English</span>
              <span class="rounded-full border border-borderline bg-surface px-3 py-1 text-xs font-medium text-ink">Malayalam</span>
              <span class="rounded-full border border-borderline bg-surface px-3 py-1 text-xs font-medium text-ink">Hindi</span>
              <span class="rounded-full border border-borderline bg-surface px-3 py-1 text-xs font-medium text-ink">Tamil</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. TECHNICAL SKILLS -->
    <section id="skills" class="py-16 sm:py-20 border-b border-borderline bg-surface/50">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8 reveal">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-10">
          <div>
            <span class="text-xs font-mono uppercase tracking-widest text-teal-600">02 / Technical Skills</span>
            <h2 class="mt-2 font-serif text-3xl sm:text-4xl text-ink">Core Analytical Toolkit</h2>
          </div>
          <p class="max-w-md text-sm text-muted">
            Organized across querying, programming, visual storytelling, and statistical modeling.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- Category 1: Data Analysis -->
          <div class="card-hover rounded-2xl border border-borderline bg-surface p-6">
            <div class="flex items-center justify-between mb-4">
              <div class="flex items-center gap-3">
                <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-teal-50 text-teal-700">
                  <i data-lucide="database" class="h-5 w-5"></i>
                </span>
                <div>
                  <h3 class="text-base font-semibold text-ink">Data Analysis</h3>
                  <p class="text-xs text-subtle">Extraction, reconciliation &amp; spreadsheet automation</p>
                </div>
              </div>
              <span class="font-mono text-xs text-subtle">06 tools</span>
            </div>
            <div class="flex flex-wrap gap-2">
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-teal-600 hover:bg-teal-50/50 transition-colors">SQL (MySQL)</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-teal-600 hover:bg-teal-50/50 transition-colors">MS Excel</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-teal-600 hover:bg-teal-50/50 transition-colors">PivotTables</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-teal-600 hover:bg-teal-50/50 transition-colors">VLOOKUP</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-teal-600 hover:bg-teal-50/50 transition-colors">INDEX-MATCH</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-teal-600 hover:bg-teal-50/50 transition-colors">VBA Macros</span>
            </div>
          </div>

          <!-- Category 2: Programming -->
          <div class="card-hover rounded-2xl border border-borderline bg-surface p-6">
            <div class="flex items-center justify-between mb-4">
              <div class="flex items-center gap-3">
                <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-lavender-50 text-lavender-700">
                  <i data-lucide="code-2" class="h-5 w-5"></i>
                </span>
                <div>
                  <h3 class="text-base font-semibold text-ink">Programming</h3>
                  <p class="text-xs text-subtle">Data wrangling, transformation &amp; statistical computing</p>
                </div>
              </div>
              <span class="font-mono text-xs text-subtle">04 tools</span>
            </div>
            <div class="flex flex-wrap gap-2">
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-lavender-500 hover:bg-lavender-50/50 transition-colors">Python</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-lavender-500 hover:bg-lavender-50/50 transition-colors">Pandas</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-lavender-500 hover:bg-lavender-50/50 transition-colors">NumPy</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-lavender-500 hover:bg-lavender-50/50 transition-colors">R</span>
            </div>
          </div>

          <!-- Category 3: Data Visualization -->
          <div class="card-hover rounded-2xl border border-borderline bg-surface p-6">
            <div class="flex items-center justify-between mb-4">
              <div class="flex items-center gap-3">
                <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-slateaccent-50 text-slateaccent-600">
                  <i data-lucide="bar-chart-3" class="h-5 w-5"></i>
                </span>
                <div>
                  <h3 class="text-base font-semibold text-ink">Data Visualization &amp; BI</h3>
                  <p class="text-xs text-subtle">Executive dashboards &amp; exploratory plotting</p>
                </div>
              </div>
              <span class="font-mono text-xs text-subtle">04 tools</span>
            </div>
            <div class="flex flex-wrap gap-2">
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-slateaccent-600 hover:bg-slateaccent-50/60 transition-colors">Power BI</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-slateaccent-600 hover:bg-slateaccent-50/60 transition-colors">Excel Dashboards</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-slateaccent-600 hover:bg-slateaccent-50/60 transition-colors">Matplotlib</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-slateaccent-600 hover:bg-slateaccent-50/60 transition-colors">Seaborn</span>
            </div>
          </div>

          <!-- Category 4: Statistics & Machine Learning -->
          <div class="card-hover rounded-2xl border border-borderline bg-surface p-6">
            <div class="flex items-center justify-between mb-4">
              <div class="flex items-center gap-3">
                <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-lavender-50 text-lavender-700">
                  <i data-lucide="brain-circuit" class="h-5 w-5"></i>
                </span>
                <div>
                  <h3 class="text-base font-semibold text-ink">Statistics &amp; Machine Learning</h3>
                  <p class="text-xs text-subtle">Quantitative modeling, testing &amp; audit methodology</p>
                </div>
              </div>
              <span class="font-mono text-xs text-subtle">06 methods</span>
            </div>
            <div class="flex flex-wrap gap-2">
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-lavender-500 hover:bg-lavender-50/50 transition-colors">EDA</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-lavender-500 hover:bg-lavender-50/50 transition-colors">Hypothesis Testing</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-lavender-500 hover:bg-lavender-50/50 transition-colors">Regression</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-lavender-500 hover:bg-lavender-50/50 transition-colors">Classification</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-lavender-500 hover:bg-lavender-50/50 transition-colors">Clustering</span>
              <span class="skill-pill rounded-lg border border-borderline bg-canvas px-3 py-1.5 text-xs font-medium text-ink hover:border-lavender-500 hover:bg-lavender-50/50 transition-colors">Retail Audit Analytics</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. PROFESSIONAL EXPERIENCE (VERTICAL TIMELINE) -->
    <section id="experience" class="py-16 sm:py-20 border-b border-borderline">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8 reveal">
        <div class="mb-12">
          <span class="text-xs font-mono uppercase tracking-widest text-teal-600">03 / Experience</span>
          <h2 class="mt-2 font-serif text-3xl sm:text-4xl text-ink">Career Timeline</h2>
        </div>

        <div class="relative pl-6 sm:pl-8 border-l border-borderline space-y-8">
          <!-- Role 1 -->
          <article class="relative card-hover rounded-2xl border border-borderline bg-surface p-6">
            <span class="absolute -left-[31px] sm:-left-[39px] top-7 flex h-4 w-4 items-center justify-center rounded-full border-2 border-teal-600 bg-canvas">
              <span class="h-1.5 w-1.5 rounded-full bg-teal-600"></span>
            </span>
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="text-lg font-semibold text-ink">Audit Analyst</h3>
                <p class="text-sm font-medium text-teal-700">APLX (Audit Partnership)</p>
              </div>
              <span class="inline-flex w-fit items-center gap-1.5 rounded-full bg-teal-50 px-3 py-1 font-mono text-xs font-medium text-teal-700">
                Oct 2024 – Present
              </span>
            </div>
            <ul class="space-y-2 text-sm text-muted list-disc pl-5">
              <li>Analyze retail POS, inventory, pricing, and store-level audit data to identify discrepancies and compliance exceptions.</li>
              <li>Use SQL to extract, join, and query multi-store datasets, highlighting financial anomalies and potential revenue leakages.</li>
              <li>Automate audit reconciliations and exception reports using Excel VBA macros and advanced formulas, reducing repetitive manual work.</li>
            </ul>
          </article>

          <!-- Role 2 -->
          <article class="relative card-hover rounded-2xl border border-borderline bg-surface p-6">
            <span class="absolute -left-[31px] sm:-left-[39px] top-7 flex h-4 w-4 items-center justify-center rounded-full border-2 border-lavender-500 bg-canvas">
              <span class="h-1.5 w-1.5 rounded-full bg-lavender-500"></span>
            </span>
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="text-lg font-semibold text-ink">Analyst, DOC</h3>
                <p class="text-sm font-medium text-lavender-700">MSCI · Coimbatore</p>
              </div>
              <span class="inline-flex w-fit items-center gap-1.5 rounded-full bg-lavender-50 px-3 py-1 font-mono text-xs font-medium text-lavender-700">
                Jan 2024 – Oct 2024
              </span>
            </div>
            <ul class="space-y-2 text-sm text-muted list-disc pl-5">
              <li>Analyzed corporate risk exposure metrics and ESG datasets to support MSCI ratings and reporting completeness.</li>
              <li>Cleaned and structured large datasets using Excel PivotTables, VLOOKUP, INDEX-MATCH, and complex formulas.</li>
              <li>Performed data quality checks, anomaly detection, and validation to maintain data accuracy and integrity.</li>
            </ul>
          </article>

          <!-- Role 3 -->
          <article class="relative card-hover rounded-2xl border border-borderline bg-surface p-6">
            <span class="absolute -left-[31px] sm:-left-[39px] top-7 flex h-4 w-4 items-center justify-center rounded-full border-2 border-slateaccent-600 bg-canvas">
              <span class="h-1.5 w-1.5 rounded-full bg-slateaccent-600"></span>
            </span>
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="text-lg font-semibold text-ink">Data Analytics Virtual Internship</h3>
                <p class="text-sm font-medium text-slateaccent-600">Trainity</p>
              </div>
              <span class="inline-flex w-fit items-center gap-1.5 rounded-full bg-slateaccent-50 px-3 py-1 font-mono text-xs font-medium text-slateaccent-600">
                Oct 2023
              </span>
            </div>
            <ul class="space-y-2 text-sm text-muted list-disc pl-5">
              <li>Completed analytics projects using MySQL and Excel for data extraction, transformation, and exploratory analysis.</li>
              <li>Used SQL queries and Excel analysis to interpret trends and generate KPI-focused insights.</li>
            </ul>
          </article>

          <!-- Role 4 -->
          <article class="relative card-hover rounded-2xl border border-borderline bg-surface p-6">
            <span class="absolute -left-[31px] sm:-left-[39px] top-7 flex h-4 w-4 items-center justify-center rounded-full border-2 border-subtle bg-canvas">
              <span class="h-1.5 w-1.5 rounded-full bg-subtle"></span>
            </span>
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="text-lg font-semibold text-ink">Data Science &amp; Business Analytics Intern</h3>
                <p class="text-sm font-medium text-muted">The Sparks Foundation</p>
              </div>
              <span class="inline-flex w-fit items-center gap-1.5 rounded-full bg-canvas border border-borderline px-3 py-1 font-mono text-xs font-medium text-muted">
                Nov 2022 – Dec 2022
              </span>
            </div>
            <ul class="space-y-2 text-sm text-muted list-disc pl-5">
              <li>Analyzed business datasets using statistical and machine learning techniques to identify patterns.</li>
              <li>Performed data cleaning, preprocessing, and exploratory analysis to improve analytical reliability.</li>
            </ul>
          </article>
        </div>
      </div>
    </section>

    <!-- 5. FEATURED PROJECTS -->
    <section id="projects" class="py-16 sm:py-20 border-b border-borderline bg-surface/50">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8 reveal">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-8">
          <div>
            <span class="text-xs font-mono uppercase tracking-widest text-teal-600">04 / Featured Projects</span>
            <h2 class="mt-2 font-serif text-3xl sm:text-4xl text-ink">Selected Analytical Work</h2>
          </div>

          <!-- Filter Tabs -->
          <div id="project-filters" class="flex flex-wrap gap-2" role="group" aria-label="Filter projects by category">
            <button type="button" data-filter="all" class="filter-btn rounded-full bg-ink px-4 py-1.5 text-xs font-medium text-canvas transition-colors">All (6)</button>
            <button type="button" data-filter="ml" class="filter-btn rounded-full border border-borderline bg-surface px-4 py-1.5 text-xs font-medium text-muted hover:text-ink transition-colors">Statistical &amp; ML</button>
            <button type="button" data-filter="operations" class="filter-btn rounded-full border border-borderline bg-surface px-4 py-1.5 text-xs font-medium text-muted hover:text-ink transition-colors">Operations</button>
            <button type="button" data-filter="bi" class="filter-btn rounded-full border border-borderline bg-surface px-4 py-1.5 text-xs font-medium text-muted hover:text-ink transition-colors">Business &amp; SQL</button>
          </div>
        </div>

        <div id="projects-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <!-- Rendered by JS from grounded resume data -->
        </div>
      </div>
    </section>

    <!-- 6. EDUCATION & 7. CERTIFICATIONS -->
    <section id="education" class="py-16 sm:py-20 border-b border-borderline">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8 reveal">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10">
          <!-- Education -->
          <div class="lg:col-span-5 space-y-6">
            <div>
              <span class="text-xs font-mono uppercase tracking-widest text-teal-600">05 / Education</span>
              <h2 class="mt-2 font-serif text-3xl text-ink">Academic Foundation</h2>
            </div>

            <div class="space-y-4">
              <div class="card-hover rounded-2xl border border-borderline bg-surface p-6">
                <div class="flex items-center justify-between gap-2">
                  <span class="rounded-full bg-lavender-50 px-2.5 py-0.5 font-mono text-xs font-medium text-lavender-700">2023</span>
                  <i data-lucide="award" class="h-4 w-4 text-lavender-500"></i>
                </div>
                <h3 class="mt-3 text-lg font-semibold text-ink">M.Sc. in Statistics</h3>
                <p class="mt-1 text-sm text-muted">St Joseph's College, Bengaluru</p>
              </div>

              <div class="card-hover rounded-2xl border border-borderline bg-surface p-6">
                <div class="flex items-center justify-between gap-2">
                  <span class="rounded-full bg-teal-50 px-2.5 py-0.5 font-mono text-xs font-medium text-teal-700">2021</span>
                  <i data-lucide="book-open" class="h-4 w-4 text-teal-600"></i>
                </div>
                <h3 class="mt-3 text-lg font-semibold text-ink">B.Sc. in Mathematics</h3>
                <p class="mt-1 text-sm text-muted">St Teresa's College, Ernakulam</p>
              </div>
            </div>
          </div>

          <!-- Certifications -->
          <div class="lg:col-span-7 space-y-6">
            <div>
              <span class="text-xs font-mono uppercase tracking-widest text-teal-600">06 / Certifications &amp; Training</span>
              <h2 class="mt-2 font-serif text-3xl text-ink">Continuous Learning</h2>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div class="card-hover rounded-xl border border-borderline bg-surface p-4">
                <p class="text-xs font-mono text-teal-600">Nov 2023 – Present</p>
                <h3 class="mt-1 text-sm font-semibold text-ink">Data Science and Big Data Analytics Course</h3>
                <p class="mt-1 text-xs text-muted">Luminar Technolab, Kochi</p>
              </div>

              <div class="card-hover rounded-xl border border-borderline bg-surface p-4">
                <p class="text-xs font-mono text-lavender-700">2023</p>
                <h3 class="mt-1 text-sm font-semibold text-ink">8-Week Data Analytics Specialization</h3>
                <p class="mt-1 text-xs text-muted">Trainity</p>
              </div>

              <div class="card-hover rounded-xl border border-borderline bg-surface p-4">
                <p class="text-xs font-mono text-slateaccent-600">2023</p>
                <h3 class="mt-1 text-sm font-semibold text-ink">Excel for Data Analytics</h3>
                <p class="mt-1 text-xs text-muted">IBM · Coursera</p>
              </div>

              <div class="card-hover rounded-xl border border-borderline bg-surface p-4">
                <p class="text-xs font-mono text-muted">2022</p>
                <h3 class="mt-1 text-sm font-semibold text-ink">Learn Python Program Master Class</h3>
                <p class="mt-1 text-xs text-muted">Udemy</p>
              </div>

              <div class="card-hover rounded-xl border border-borderline bg-surface p-4">
                <p class="text-xs font-mono text-muted">Jul – Sep 2021</p>
                <h3 class="mt-1 text-sm font-semibold text-ink">Introduction to R Software</h3>
                <p class="mt-1 text-xs text-muted">IIT Kanpur · NPTEL</p>
              </div>

              <div class="card-hover rounded-xl border border-borderline bg-surface p-4">
                <p class="text-xs font-mono text-muted">Jan – Feb 2020</p>
                <h3 class="mt-1 text-sm font-semibold text-ink">Introduction to Probability and Statistics</h3>
                <p class="mt-1 text-xs text-muted">IIT Madras · NPTEL</p>
              </div>

              <div class="card-hover sm:col-span-2 rounded-xl border border-borderline bg-surface p-4">
                <p class="text-xs font-mono text-muted">2020</p>
                <h3 class="mt-1 text-sm font-semibold text-ink">Data Science Math Skills</h3>
                <p class="mt-1 text-xs text-muted">Duke University · Coursera</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 8. CONTACT SECTION -->
    <section id="contact" class="py-16 sm:py-24 bg-surface/60">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8 reveal">
        <div class="rounded-3xl border border-borderline bg-surface p-8 sm:p-12 shadow-sm">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
            <div class="lg:col-span-6 space-y-5">
              <span class="text-xs font-mono uppercase tracking-widest text-teal-600">07 / Contact</span>
              <h2 class="font-serif text-3xl sm:text-4xl text-ink">Let's turn complex datasets into clear decisions.</h2>
              <p class="text-sm sm:text-base text-muted leading-relaxed">
                Open to Data Analyst, Audit Analytics, and Business Intelligence conversations. Reach out directly via email, LinkedIn, or phone.
              </p>

              <div class="space-y-3 pt-2">
                <div class="flex flex-wrap items-center justify-between gap-2 rounded-xl border border-borderline bg-canvas px-4 py-3">
                  <a href="mailto:meghna18rose@gmail.com" class="flex items-center gap-3 text-sm font-medium text-ink hover:text-teal-700">
                    <i data-lucide="mail" class="h-4 w-4 text-teal-600"></i>
                    meghna18rose@gmail.com
                  </a>
                  <button id="copy-email-btn" type="button" class="rounded-lg border border-borderline bg-surface px-2.5 py-1 text-xs font-medium text-muted hover:text-ink transition-colors">
                    Copy
                  </button>
                </div>

                <a href="https://www.linkedin.com/in/meghna-rose-1b0b6818b" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between rounded-xl border border-borderline bg-canvas px-4 py-3 text-sm font-medium text-ink hover:border-lavender-500 hover:text-lavender-700 transition-colors">
                  <span class="flex items-center gap-3">
                    <i data-lucide="linkedin" class="h-4 w-4 text-lavender-700"></i>
                    linkedin.com/in/meghna-rose-1b0b6818b
                  </span>
                  <i data-lucide="external-link" class="h-4 w-4 text-subtle"></i>
                </a>

                <a href="tel:7356233745" class="flex items-center justify-between rounded-xl border border-borderline bg-canvas px-4 py-3 text-sm font-medium text-ink hover:border-teal-600 hover:text-teal-700 transition-colors">
                  <span class="flex items-center gap-3">
                    <i data-lucide="phone" class="h-4 w-4 text-slateaccent-600"></i>
                    +91 7356233745
                  </span>
                  <span class="text-xs font-mono text-subtle">Call</span>
                </a>
              </div>
            </div>

            <!-- Quick Message Composer (opens pre-filled mailto) -->
            <div class="lg:col-span-6">
              <form id="contact-form" class="space-y-4 rounded-2xl border border-borderline bg-canvas p-6">
                <h3 class="text-sm font-semibold text-ink">Send a Quick Note</h3>
                <div>
                  <label for="sender-name" class="block text-xs font-medium text-muted mb-1">Your Name</label>
                  <input id="sender-name" type="text" required placeholder="Recruiter or Hiring Manager" class="w-full rounded-xl border border-borderline bg-surface px-3.5 py-2.5 text-sm text-ink placeholder:text-subtle focus:border-teal-600 focus:outline-none" />
                </div>
                <div>
                  <label for="sender-subject" class="block text-xs font-medium text-muted mb-1">Topic</label>
                  <input id="sender-subject" type="text" required placeholder="Data Analyst Opportunity" class="w-full rounded-xl border border-borderline bg-surface px-3.5 py-2.5 text-sm text-ink placeholder:text-subtle focus:border-teal-600 focus:outline-none" />
                </div>
                <div>
                  <label for="sender-message" class="block text-xs font-medium text-muted mb-1">Message</label>
                  <textarea id="sender-message" rows="3" required placeholder="Share role details or a brief note..." class="w-full rounded-xl border border-borderline bg-surface px-3.5 py-2.5 text-sm text-ink placeholder:text-subtle focus:border-teal-600 focus:outline-none"></textarea>
                </div>
                <button type="submit" class="w-full inline-flex items-center justify-center gap-2 rounded-xl bg-ink px-5 py-3 text-sm font-medium text-canvas hover:bg-teal-600 transition-colors">
                  <i data-lucide="send" class="h-4 w-4"></i>
                  Compose Email to Meghna
                </button>
              </form>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="border-t border-borderline bg-canvas py-8">
    <div class="mx-auto flex max-w-6xl flex-col sm:flex-row items-center justify-between gap-4 px-4 sm:px-6 lg:px-8 text-xs text-muted">
      <p>&copy; 2026 Meghna Rose · Data Analyst</p>
      <div class="flex items-center gap-5">
        <a href="mailto:meghna18rose@gmail.com" class="hover:text-ink transition-colors">Email</a>
        <a href="https://www.linkedin.com/in/meghna-rose-1b0b6818b" target="_blank" rel="noopener noreferrer" class="hover:text-ink transition-colors">LinkedIn</a>
        <a href="#top" class="inline-flex items-center gap-1 hover:text-ink transition-colors">
          Top <i data-lucide="arrow-up" class="h-3.5 w-3.5"></i>
        </a>
      </div>
    </div>
  </footer>

  <!-- Project Case Study Modal -->
  <div id="project-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ink/45 backdrop-blur-sm p-4" role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div class="relative w-full max-w-2xl rounded-2xl border border-borderline bg-surface p-6 sm:p-8 shadow-2xl max-h-[90vh] overflow-y-auto">
      <button id="modal-close-btn" type="button" aria-label="Close project details" class="absolute right-4 top-4 rounded-lg border border-borderline bg-canvas p-2 text-muted hover:text-ink">
        <i data-lucide="x" class="h-4 w-4"></i>
      </button>
      <div id="modal-content" class="space-y-5"></div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden items-center gap-2 rounded-xl bg-ink px-4 py-2.5 text-xs font-medium text-canvas shadow-lg" role="status" aria-live="polite">
    <i data-lucide="check-circle-2" class="h-4 w-4 text-teal-100"></i>
    <span id="toast-message">Done</span>
  </div>

  <script>
    const RESUME_PDF_BASE64 = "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dXRob3IgKCkgL0NyZWF0aW9uRGF0ZSAoRDoyMDI2MTExNjA3MDIyM1opIC9DcmVhdG9yIChMYVRlWCB3aXRoIGh5cGVycmVmKSAvS2V5d29yZHMgKCkgL01vZERhdGUgKEQ6MjAyNjExMTYwNzAyMjNaKSAvUFRFWC5GdWxsYmFubmVyIChUaGlzIGlzIHBkZlRlWCwgVmVyc2lvbiAzLjE0MTU5MjY1My0yLjYtMS40MC4yOSBcKFRlWCBMaXZlIDIwMjZcKSBrcGF0aHNlYSB2ZXJzaW9uIDYuNC4yKSAvUHJvZHVjZXIgKHBkZlRlWC0xLjQwLjI5KSAvU3ViamVjdCAoKSAvVGl0bGUgKCkgL1RyYXBwZWQgL0ZhbHNlID4+CmVuZG9iago0IDAgb2JqCjw8IC9UeXBlIC9YUmVmIC9MZW5ndGggMjkgL0ZpbHRlciAvRmxhdGVEZWNvZGUgL0RlY29kZVBhcm1zIDw8IC9Db2x1bW5zIDQgL1ByZWRpY3RvciAxMiA+PiAvVyBbIDEgMiAxIF0gL1NpemUgNSAvSUQgWzxlYzc1NzdhODVkMmUwMWJkNTUyMzdjOGFhZTA5YzRlYT48MzM3NWNiMjg1MTMyMTE3MTljNWFkMDUyNzNjMzRmZDA+XSA+PgpzdHJlYW0KeJxjYgACJsZ5sQxMDAzFQII9HkgwWjAAABqzAhkKZW5kc3RyZWFtCmVuZG9iagogICAgICAgICAgICAgICAgIApzdGFydHhyZWYKMjE2CiUlRU9GCg==";

    const PROJECTS = [
      {
        id: "maternity-health",
        title: "Maternity Health Risk Prediction",
        subtitle: "Statistical and ML Models",
        period: "Jan 2023 – May 2023",
        category: "ml",
        categoryLabel: "Statistical & ML",
        accent: "lavender",
        overview: "Built a classification model using demographic, medical history, and prenatal-care data to identify maternity health risk factors.",
        problem: "Identifying maternal health risk factors early from multi-dimensional demographic, medical history, and prenatal-care records.",
        approach: "Prepared the dataset through data cleaning, missing-value imputation, and feature transformation with Pandas and NumPy, then trained and evaluated a classification model using scikit-learn.",
        technologies: ["Python", "Pandas", "NumPy", "scikit-learn", "Classification"],
        outcome: "Identified maternity health risk factors through evaluated classification modeling on structured prenatal-care and medical history data."
      },
      {
        id: "sequencing-problems",
        title: "Sequencing Problems",
        subtitle: "Operations Optimization",
        period: "Nov 2020 – Apr 2021",
        category: "operations",
        categoryLabel: "Operations",
        accent: "teal",
        overview: "Applied operations research and quantitative modeling to develop a job-allocation approach aimed at reducing completion time and improving profitability.",
        problem: "Inefficient job sequencing and resource allocation increasing overall completion times and limiting operational profitability.",
        approach: "Applied operations research methodologies and quantitative modeling to structure an optimized job-allocation sequence.",
        technologies: ["Operations Research", "Quantitative Modeling", "Mathematics"],
        outcome: "Developed a structured job-allocation approach aimed at reducing completion time and improving profitability."
      },
      {
        id: "instagram-analytics",
        title: "Instagram User Analytics",
        subtitle: "Engagement & Growth",
        period: "Analytics Project",
        category: "bi",
        categoryLabel: "Business & SQL",
        accent: "lavender",
        overview: "Analyzed user engagement and retention metrics to identify growth opportunities across social platform activity.",
        problem: "Understanding user interaction patterns and retention behavior to pinpoint where organic growth opportunities exist.",
        approach: "Extracted and queried user activity tables with SQL and Excel to evaluate engagement and retention trends.",
        technologies: ["SQL (MySQL)", "MS Excel", "EDA"],
        outcome: "Surfaced actionable growth opportunities grounded in user engagement and retention metric patterns."
      },
      {
        id: "operations-metric",
        title: "Operations and Metric Analytics",
        subtitle: "Throughput Diagnostics",
        period: "Analytics Project",
        category: "operations",
        categoryLabel: "Operations",
        accent: "teal",
        overview: "Tracked operational KPIs and investigated throughput spikes and drops across operational workflows.",
        problem: "Unexplained fluctuations in operational throughput making it difficult to maintain consistent process performance.",
        approach: "Monitored core operational KPIs and performed exploratory SQL and spreadsheet analysis to isolate anomalies in throughput.",
        technologies: ["SQL (MySQL)", "MS Excel", "KPI Analysis"],
        outcome: "Identified key patterns behind throughput spikes and drops to support operational metric tracking."
      },
      {
        id: "imdb-analytics",
        title: "IMDb Movie Analytics",
        subtitle: "Performance & Revenue Trends",
        period: "Analytics Project",
        category: "bi",
        categoryLabel: "Business & SQL",
        accent: "slate",
        overview: "Queried and visualized movie performance, audience ratings, and revenue trends across film datasets.",
        problem: "Evaluating how movie attributes, ratings, and commercial performance relate across a large catalog of releases.",
        approach: "Structured SQL queries and visual analysis to examine rating distributions, performance indicators, and revenue trends.",
        technologies: ["SQL (MySQL)", "MS Excel", "Data Visualization"],
        outcome: "Delivered clear visual trends comparing movie performance, ratings, and box-office revenue."
      },
      {
        id: "hiring-analytics",
        title: "Hiring Process Analytics",
        subtitle: "Recruitment Funnel & Velocity",
        period: "Analytics Project",
        category: "bi",
        categoryLabel: "Business & SQL",
        accent: "lavender",
        overview: "Evaluated recruitment funnel conversion and time-to-hire metrics to assess hiring efficiency.",
        problem: "Lack of visibility into stage-by-stage candidate drop-off and overall time-to-hire across the recruitment pipeline.",
        approach: "Calculated stage conversion rates and time-to-hire distributions using SQL queries and Excel analytics.",
        technologies: ["SQL (MySQL)", "MS Excel", "Funnel Analytics"],
        outcome: "Mapped recruitment funnel conversion and time-to-hire metrics to highlight pipeline bottlenecks."
      }
    ];

    function showToast(message) {
      const toast = document.getElementById("toast");
      const msg = document.getElementById("toast-message");
      msg.textContent = message;
      toast.classList.remove("hidden");
      toast.classList.add("flex");
      setTimeout(() => {
        toast.classList.add("hidden");
        toast.classList.remove("flex");
      }, 2800);
    }

    function downloadResume() {
      try {
        if (!RESUME_PDF_BASE64 || RESUME_PDF_BASE64 === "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dXRob3IgKCkgL0NyZWF0aW9uRGF0ZSAoRDoyMDI2MTExNjA3MDIyM1opIC9DcmVhdG9yIChMYVRlWCB3aXRoIGh5cGVycmVmKSAvS2V5d29yZHMgKCkgL01vZERhdGUgKEQ6MjAyNjExMTYwNzAyMjNaKSAvUFRFWC5GdWxsYmFubmVyIChUaGlzIGlzIHBkZlRlWCwgVmVyc2lvbiAzLjE0MTU5MjY1My0yLjYtMS40MC4yOSBcKFRlWCBMaXZlIDIwMjZcKSBrcGF0aHNlYSB2ZXJzaW9uIDYuNC4yKSAvUHJvZHVjZXIgKHBkZlRlWC0xLjQwLjI5KSAvU3ViamVjdCAoKSAvVGl0bGUgKCkgL1RyYXBwZWQgL0ZhbHNlID4+CmVuZG9iago0IDAgb2JqCjw8IC9UeXBlIC9YUmVmIC9MZW5ndGggMjkgL0ZpbHRlciAvRmxhdGVEZWNvZGUgL0RlY29kZVBhcm1zIDw8IC9Db2x1bW5zIDQgL1ByZWRpY3RvciAxMiA+PiAvVyBbIDEgMiAxIF0gL1NpemUgNSAvSUQgWzxlYzc1NzdhODVkMmUwMWJkNTUyMzdjOGFhZTA5YzRlYT48MzM3NWNiMjg1MTMyMTE3MTljNWFkMDUyNzNjMzRmZDA+XSA+PgpzdHJlYW0KeJxjYgACJsZ5sQxMDAzFQII9HkgwWjAAABqzAhkKZW5kc3RyZWFtCmVuZG9iagogICAgICAgICAgICAgICAgIApzdGFydHhyZWYKMjE2CiUlRU9GCg==") {
          showToast("Resume file is unavailable in preview.");
          return;
        }
        const byteChars = atob(RESUME_PDF_BASE64);
        const byteNumbers = new Array(byteChars.length);
        for (let i = 0; i < byteChars.length; i++) {
          byteNumbers[i] = byteChars.charCodeAt(i);
        }
        const blob = new Blob([new Uint8Array(byteNumbers)], { type: "application/pdf" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = "Meghna_Rose_Resume_2026.pdf";
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(url), 1000);
        showToast("Downloading Meghna_Rose_Resume_2026.pdf");
      } catch (err) {
        showToast("Unable to trigger download.");
      }
    }

    function renderProjects(filter = "all") {
      const grid = document.getElementById("projects-grid");
      const filtered = filter === "all" ? PROJECTS : PROJECTS.filter((p) => p.category === filter);

      grid.innerHTML = filtered.map((p) => {
        const badgeClass =
          p.accent === "teal"
            ? "bg-teal-50 text-teal-700"
            : p.accent === "slate"
              ? "bg-slateaccent-50 text-slateaccent-600"
              : "bg-lavender-50 text-lavender-700";

        return `
          <article class="card-hover flex flex-col justify-between rounded-2xl border border-borderline bg-surface p-6">
            <div>
              <div class="flex items-center justify-between gap-2 mb-3">
                <span class="rounded-full px-2.5 py-0.5 text-[11px] font-medium ${badgeClass}">${p.categoryLabel}</span>
                <span class="font-mono text-[11px] text-subtle">${p.period}</span>
              </div>
              <h3 class="text-lg font-semibold text-ink leading-snug">${p.title}</h3>
              <p class="text-xs font-medium text-subtle mt-0.5">${p.subtitle}</p>
              <p class="mt-3 text-sm text-muted leading-relaxed">${p.overview}</p>

              <div class="mt-4 space-y-2 border-t border-borderline/70 pt-3 text-xs text-muted">
                <p><strong class="text-ink font-medium">Problem:</strong> ${p.problem}</p>
                <p><strong class="text-ink font-medium">Approach:</strong> ${p.approach}</p>
              </div>
            </div>

            <div class="mt-5 pt-4 border-t border-borderline/70">
              <div class="flex flex-wrap gap-1.5 mb-4">
                ${p.technologies.map((t) => `<span class="rounded-md bg-canvas border border-borderline px-2 py-0.5 font-mono text-[11px] text-ink">${t}</span>`).join("")}
              </div>
              <button type="button" data-project-id="${p.id}" class="open-project-btn inline-flex items-center gap-1.5 text-xs font-semibold text-teal-700 hover:text-ink transition-colors">
                View Case Details
                <i data-lucide="arrow-right" class="h-3.5 w-3.5"></i>
              </button>
            </div>
          </article>
        `;
      }).join("");

      if (window.lucide) {
        window.lucide.createIcons();
      }
    }

    function openProjectModal(projectId) {
      const p = PROJECTS.find((item) => item.id === projectId);
      if (!p) return;

      const modal = document.getElementById("project-modal");
      const content = document.getElementById("modal-content");
      content.innerHTML = `
        <div>
          <span class="font-mono text-xs uppercase tracking-wider text-teal-600">${p.categoryLabel} · ${p.period}</span>
          <h3 id="modal-title" class="mt-1 font-serif text-3xl text-ink">${p.title}</h3>
          <p class="text-sm text-subtle">${p.subtitle}</p>
        </div>
        <div class="space-y-4 text-sm text-muted leading-relaxed">
          <div class="rounded-xl bg-canvas border border-borderline p-4">
            <h4 class="text-xs font-mono uppercase tracking-wider text-ink mb-1">Project Overview</h4>
            <p>${p.overview}</p>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div class="rounded-xl bg-canvas border border-borderline p-4">
              <h4 class="text-xs font-mono uppercase tracking-wider text-ink mb-1">Business Problem</h4>
              <p>${p.problem}</p>
            </div>
            <div class="rounded-xl bg-canvas border border-borderline p-4">
              <h4 class="text-xs font-mono uppercase tracking-wider text-ink mb-1">Analytical Approach</h4>
              <p>${p.approach}</p>
            </div>
          </div>
          <div class="rounded-xl bg-teal-50/60 border border-teal-100 p-4">
            <h4 class="text-xs font-mono uppercase tracking-wider text-teal-700 mb-1">Key Outcome</h4>
            <p class="text-ink">${p.outcome}</p>
          </div>
          <div>
            <h4 class="text-xs font-mono uppercase tracking-wider text-ink mb-2">Technologies Used</h4>
            <div class="flex flex-wrap gap-2">
              ${p.technologies.map((t) => `<span class="rounded-lg border border-borderline bg-canvas px-3 py-1 font-mono text-xs text-ink">${t}</span>`).join("")}
            </div>
          </div>
        </div>
      `;

      modal.classList.remove("hidden");
      modal.classList.add("flex");
      document.body.style.overflow = "hidden";
    }

    function closeProjectModal() {
      const modal = document.getElementById("project-modal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
      document.body.style.overflow = "";
    }

    let heroChart = null;
    function initHeroChart(mode = "skills") {
      const canvas = document.getElementById("heroAnalyticsChart");
      if (!canvas || !window.Chart) return;

      if (heroChart) {
        heroChart.destroy();
      }

      const isSkills = mode === "skills";
      const labels = isSkills
        ? ["Data Analysis", "Statistics & ML", "Programming", "Visualization & BI"]
        : ["Business & SQL", "Operations", "Statistical & ML"];
      const values = isSkills ? [6, 6, 4, 4] : [3, 2, 1];
      const colors = isSkills
        ? ["#1F7A7A", "#7C6FA6", "#3B6E8C", "#5B4E87"]
        : ["#7C6FA6", "#1F7A7A", "#3B6E8C"];

      document.getElementById("chart-caption").textContent = isSkills
        ? "Count of verified tools and methods listed per technical skill category in resume."
        : "Distribution of the 6 featured projects listed in Meghna Rose's resume.";

      heroChart = new Chart(canvas.getContext("2d"), {
        type: "bar",
        data: {
          labels,
          datasets: [{
            label: isSkills ? "Listed Skills" : "Projects",
            data: values,
            backgroundColor: colors,
            borderRadius: 8,
            barThickness: 28
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: "#1C1E26",
              padding: 10,
              cornerRadius: 8
            }
          },
          scales: {
            y: {
              beginAtZero: true,
              ticks: { stepSize: 1, color: "#525866", font: { family: "JetBrains Mono", size: 11 } },
              grid: { color: "rgba(28, 30, 38, 0.06)" }
            },
            x: {
              ticks: { color: "#1C1E26", font: { family: "Inter", size: 11 } },
              grid: { display: false }
            }
          }
        }
      });
    }

    document.addEventListener("DOMContentLoaded", () => {
      if (window.lucide) {
        window.lucide.createIcons();
      }

      renderProjects("all");
      initHeroChart("skills");

      // Resume download buttons
      ["nav-download-btn", "mobile-download-btn", "hero-download-btn"].forEach((id) => {
        const el = document.getElementById(id);
        if (el) el.addEventListener("click", downloadResume);
      });

      // Mobile menu toggle
      const mobileBtn = document.getElementById("mobile-menu-btn");
      const mobileMenu = document.getElementById("mobile-menu");
      mobileBtn.addEventListener("click", () => {
        const isHidden = mobileMenu.classList.contains("hidden");
        mobileMenu.classList.toggle("hidden");
        mobileBtn.setAttribute("aria-expanded", String(isHidden));
      });
      document.querySelectorAll(".mobile-nav-link").forEach((link) => {
        link.addEventListener("click", () => {
          mobileMenu.classList.add("hidden");
          mobileBtn.setAttribute("aria-expanded", "false");
        });
      });

      // Chart tabs
      const tabSkills = document.getElementById("chart-tab-skills");
      const tabDomains = document.getElementById("chart-tab-domains");
      tabSkills.addEventListener("click", () => {
        tabSkills.classList.add("bg-surface", "text-ink", "shadow-sm");
        tabSkills.classList.remove("text-muted");
        tabDomains.classList.remove("bg-surface", "text-ink", "shadow-sm");
        tabDomains.classList.add("text-muted");
        tabSkills.setAttribute("aria-selected", "true");
        tabDomains.setAttribute("aria-selected", "false");
        initHeroChart("skills");
      });
      tabDomains.addEventListener("click", () => {
        tabDomains.classList.add("bg-surface", "text-ink", "shadow-sm");
        tabDomains.classList.remove("text-muted");
        tabSkills.classList.remove("bg-surface", "text-ink", "shadow-sm");
        tabSkills.classList.add("text-muted");
        tabDomains.setAttribute("aria-selected", "true");
        tabSkills.setAttribute("aria-selected", "false");
        initHeroChart("domains");
      });

      // Project filter buttons
      document.getElementById("project-filters").addEventListener("click", (e) => {
        const btn = e.target.closest(".filter-btn");
        if (!btn) return;
        document.querySelectorAll(".filter-btn").forEach((b) => {
          b.classList.remove("bg-ink", "text-canvas");
          b.classList.add("border", "border-borderline", "bg-surface", "text-muted");
        });
        btn.classList.add("bg-ink", "text-canvas");
        btn.classList.remove("border", "border-borderline", "bg-surface", "text-muted");
        renderProjects(btn.dataset.filter);
      });

      // Project modal delegation
      document.getElementById("projects-grid").addEventListener("click", (e) => {
        const btn = e.target.closest(".open-project-btn");
        if (btn) openProjectModal(btn.dataset.projectId);
      });
      document.getElementById("modal-close-btn").addEventListener("click", closeProjectModal);
      document.getElementById("project-modal").addEventListener("click", (e) => {
        if (e.target.id === "project-modal") closeProjectModal();
      });
      document.addEventListener("keydown", (e) => {
        if (e.key === "Escape") closeProjectModal();
      });

      // Copy email
      document.getElementById("copy-email-btn").addEventListener("click", async () => {
        const email = "meghna18rose@gmail.com";
        try {
          if (navigator.clipboard && navigator.clipboard.writeText) {
            await navigator.clipboard.writeText(email);
          } else {
            const ta = document.createElement("textarea");
            ta.value = email;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand("copy");
            ta.remove();
          }
          showToast("Email copied to clipboard");
        } catch {
          showToast("Email: meghna18rose@gmail.com");
        }
      });

      // Contact form mailto
      document.getElementById("contact-form").addEventListener("submit", (e) => {
        e.preventDefault();
        const name = document.getElementById("sender-name").value.trim();
        const subject = document.getElementById("sender-subject").value.trim();
        const message = document.getElementById("sender-message").value.trim();
        const body = `Hi Meghna,\n\n${message}\n\nBest regards,\n${name}`;
        window.location.href = `mailto:meghna18rose@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
        showToast("Opening your email client...");
      });

      // Scroll reveal animations
      const observer = new IntersectionObserver((entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add("is-visible");
            observer.unobserve(entry.target);
          }
        });
      }, { threshold: 0.1 });
      document.querySelectorAll(".reveal").forEach((el) => observer.observe(el));
    });
  </script>
</body>
</html>
```
