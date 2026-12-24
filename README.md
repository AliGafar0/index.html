# index.html
<!DOCTYPE html>
<html lang="en" class="dark scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ali Gafar Abdelsttar | Electrical Power Engineer</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            surface: '#090d16',
            card: '#111827',
            accent: '#f59e0b',
            cyanGlow: '#22d3ee'
          }
        }
      }
    };
  </script>
  <style>
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="bg-surface text-slate-100 antialiased selection:bg-amber-500/30 selection:text-amber-200">

  <!-- Top Navbar -->
  <header class="sticky top-0 z-40 border-b border-slate-800/80 bg-surface/90 backdrop-blur">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-3">
      <a href="#top" class="flex items-center gap-3 min-w-0">
        <div class="relative h-9 w-9 shrink-0 rounded-full p-[1.5px] bg-gradient-to-tr from-amber-400 to-cyan-400">
          <img
            src="1000617687.jpg"
            alt="Ali Gafar Abdelsttar"
            class="h-full w-full rounded-full object-cover bg-slate-900"
            onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
          />
          <span class="hidden h-full w-full items-center justify-center rounded-full bg-slate-900 text-xs font-bold text-amber-300">AG</span>
        </div>
        <span class="truncate text-sm font-semibold text-white">
          Ali Gafar <span class="text-slate-500">|</span> <span class="text-amber-400">Power Engineer</span>
        </span>
      </a>
      <a href="#contact" class="shrink-0 rounded-full border border-amber-400/40 bg-amber-500/10 px-3.5 py-1.5 text-xs font-medium text-amber-300 hover:bg-amber-500/20">
        Contact
      </a>
    </div>
  </header>

  <!-- Hero Section -->
  <section id="top" class="mx-auto max-w-6xl px-4 pt-12 pb-8">
    <div class="flex flex-col gap-6">
      <div class="flex items-center gap-4 sm:gap-6">
        <div class="relative h-20 w-20 sm:h-24 sm:w-24 shrink-0 rounded-full p-[2px] bg-gradient-to-tr from-amber-400 via-cyan-400 to-amber-300 shadow-lg shadow-amber-500/10">
          <img
            src="1000617687.jpg"
            alt="Ali Gafar Abdelsttar"
            class="h-full w-full rounded-full object-cover bg-slate-900"
            onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
          />
          <span class="hidden h-full w-full items-center justify-center rounded-full bg-slate-900 text-xl font-bold text-amber-300">AG</span>
        </div>
        <div class="min-w-0">
          <h1 class="whitespace-nowrap text-xl sm:text-3xl md:text-4xl lg:text-5xl font-bold tracking-tight text-white">
            Ali Gafar Abdelsttar
          </h1>
          <p class="mt-1 text-sm sm:text-lg font-medium text-cyan-300">
            Electrical Power Engineer
          </p>
        </div>
      </div>

      <!-- Single-Row Quick Navigation Pills -->
      <nav aria-label="Quick navigation" class="flex flex-nowrap gap-2 overflow-x-auto no-scrollbar py-1">
        <a href="#experience" class="shrink-0 whitespace-nowrap rounded-full border border-slate-700 bg-card px-4 py-1.5 text-xs sm:text-sm text-slate-200 hover:border-amber-400/60 hover:text-amber-300">Experience</a>
        <a href="#internships" class="shrink-0 whitespace-nowrap rounded-full border border-slate-700 bg-card px-4 py-1.5 text-xs sm:text-sm text-slate-200 hover:border-amber-400/60 hover:text-amber-300">Internships</a>
        <a href="#projects" class="shrink-0 whitespace-nowrap rounded-full border border-slate-700 bg-card px-4 py-1.5 text-xs sm:text-sm text-slate-200 hover:border-amber-400/60 hover:text-amber-300">Projects</a>
        <a href="#courses" class="shrink-0 whitespace-nowrap rounded-full border border-slate-700 bg-card px-4 py-1.5 text-xs sm:text-sm text-slate-200 hover:border-amber-400/60 hover:text-amber-300">Courses</a>
        <a href="#skills" class="shrink-0 whitespace-nowrap rounded-full border border-slate-700 bg-card px-4 py-1.5 text-xs sm:text-sm text-slate-200 hover:border-amber-400/60 hover:text-amber-300">Skills</a>
        <a href="#contact" class="shrink-0 whitespace-nowrap rounded-full border border-slate-700 bg-card px-4 py-1.5 text-xs sm:text-sm text-slate-200 hover:border-amber-400/60 hover:text-amber-300">Contact</a>
      </nav>
    </div>
  </section>

  <main class="mx-auto max-w-6xl space-y-12 px-4 pb-16">
    <!-- Education -->
    <section id="education" class="rounded-2xl border border-slate-800 bg-card p-6">
      <h2 class="text-xl font-semibold text-white">Education</h2>
      <div class="mt-3 flex flex-wrap items-baseline justify-between gap-2">
        <div>
          <p class="font-medium text-amber-300">B.Sc. Electrical Power and Machines Engineering</p>
          <p class="text-sm text-slate-300">South Valley University, Faculty of Engineering — Cumulative Grade: Very Good</p>
        </div>
        <span class="rounded-full bg-slate-800 px-3 py-1 text-xs text-slate-300">2020–2025</span>
      </div>
    </section>

    <!-- Experience & Obelisk Gallery -->
    <section id="experience" class="rounded-2xl border border-slate-800 bg-card p-6">
      <div class="flex flex-wrap items-baseline justify-between gap-2">
        <div>
          <h2 class="text-xl font-semibold text-white">Experience</h2>
          <p class="mt-2 font-medium text-amber-300">Site Engineer (Solar PV) — Five Builders Company (for Scatec)</p>
          <p class="text-sm text-slate-300">Obelisk 1.1 GW Solar PV Project (with 200 MWh BESS), Egypt</p>
        </div>
        <span class="rounded-full bg-slate-800 px-3 py-1 text-xs text-slate-300">Jul – Sep 2025</span>
      </div>

      <div class="mt-6">
        <div class="mb-3 flex items-center justify-between">
          <h3 class="text-sm font-semibold uppercase tracking-wider text-cyan-300">Obelisk Site Gallery</h3>
          <span class="text-xs text-slate-400">Click any photo to inspect</span>
        </div>
        <div class="grid grid-cols-2 gap-3 sm:grid-cols-4">
          <button type="button" onclick="openLightbox('https://images.unsplash.com/photo-1509391366360-2e959784a276?auto=format&fit=crop&w=1200&q=80', 'Obelisk 1.1 GW Solar PV Array — Field Inspection')" class="group overflow-hidden rounded-xl border border-slate-800 bg-slate-900 text-left">
            <img src="https://images.unsplash.com/photo-1509391366360-2e959784a276?auto=format&fit=crop&w=600&q=75" alt="Solar PV Array" class="h-32 w-full object-cover transition duration-300 group-hover:scale-105" />
          </button>
          <button type="button" onclick="openLightbox('https://images.unsplash.com/photo-1466611653911-95081537e5b7?auto=format&fit=crop&w=1200&q=80', 'Utility-Scale Solar Layout & String Alignment')" class="group overflow-hidden rounded-xl border border-slate-800 bg-slate-900 text-left">
            <img src="https://images.unsplash.com/photo-1466611653911-95081537e5b7?auto=format&fit=crop&w=600&q=75" alt="Solar Layout" class="h-32 w-full object-cover transition duration-300 group-hover:scale-105" />
          </button>
          <button type="button" onclick="openLightbox('https://images.unsplash.com/photo-1508514177221-188b1cf16e9d?auto=format&fit=crop&w=1200&q=80', 'Energy Storage & Grid Interface Readiness')" class="group overflow-hidden rounded-xl border border-slate-800 bg-slate-900 text-left">
            <img src="https://images.unsplash.com/photo-1508514177221-188b1cf16e9d?auto=format&fit=crop&w=600&q=75" alt="Grid Interface" class="h-32 w-full object-cover transition duration-300 group-hover:scale-105" />
          </button>
          <button type="button" onclick="openLightbox('https://images.unsplash.com/photo-1473341304170-971dccb5ac1e?auto=format&fit=crop&w=1200&q=80', 'High-Voltage Power Infrastructure Reference')" class="group overflow-hidden rounded-xl border border-slate-800 bg-slate-900 text-left">
            <img src="https://images.unsplash.com/photo-1473341304170-971dccb5ac1e?auto=format&fit=crop&w=600&q=75" alt="Power Infrastructure" class="h-32 w-full object-cover transition duration-300 group-hover:scale-105" />
          </button>
        </div>
        <p class="mt-2 text-xs text-slate-400">Replace these placeholder URLs with your own Obelisk site photos before final publish if desired.</p>
      </div>
    </section>

    <!-- Internships -->
    <section id="internships" class="rounded-2xl border border-slate-800 bg-card p-6">
      <h2 class="text-xl font-semibold text-white">Internships</h2>
      <ul class="mt-4 grid gap-3 sm:grid-cols-2">
        <li class="rounded-xl border border-slate-800 bg-slate-900/60 p-4">
          <p class="font-medium text-white">Electrical Maintenance Trainee</p>
          <p class="text-xs text-slate-400">GUPCO • Aug 2024</p>
        </li>
        <li class="rounded-xl border border-slate-800 bg-slate-900/60 p-4">
          <p class="font-medium text-white">Technical Office Trainee</p>
          <p class="text-xs text-slate-400">GUPCO • Sep 2023</p>
        </li>
        <li class="rounded-xl border border-slate-800 bg-slate-900/60 p-4">
          <p class="font-medium text-white">Substation Trainee</p>
          <p class="text-xs text-slate-400">Nag Hammadi 500 kV Substation • Aug 2023</p>
        </li>
        <li class="rounded-xl border border-slate-800 bg-slate-900/60 p-4">
          <p class="font-medium text-white">Industrial Electrical Trainee</p>
          <p class="text-xs text-slate-400">Egyptalum • Jul 2023</p>
        </li>
      </ul>
    </section>

    <!-- Projects -->
    <section id="projects" class="rounded-2xl border border-slate-800 bg-card p-6">
      <h2 class="text-xl font-semibold text-white">Graduation Project</h2>
      <div class="mt-3 flex flex-wrap items-baseline justify-between gap-2">
        <div>
          <p class="font-medium text-amber-300">Energy Saving Through Smart Homes Electricity Control (KNX)</p>
          <p class="text-sm text-slate-300">Grade: Excellent</p>
        </div>
        <span class="rounded-full bg-slate-800 px-3 py-1 text-xs text-slate-300">2025</span>
      </div>
    </section>

    <!-- Courses -->
    <section id="courses" class="rounded-2xl border border-slate-800 bg-card p-6">
      <h2 class="text-xl font-semibold text-white">Courses & Diplomas</h2>
      <ul class="mt-4 space-y-2.5 text-sm text-slate-300">
        <li>• Electrical Revit Course <span class="text-slate-500">(Jun 2025)</span></li>
        <li>• Basic Automation &amp; Control Diploma — HA Consulting Group <span class="text-slate-500">(Feb 2025)</span></li>
        <li>• KNX Smart Home &amp; Building Automation Training <span class="text-slate-500">(Dec 2024)</span></li>
        <li>• Electrical Power Distribution Diploma — Eng. Mohamed Emam <span class="text-slate-500">(Oct 2022)</span></li>
      </ul>
    </section>

    <!-- Skills & Languages -->
    <section id="skills" class="grid gap-6 md:grid-cols-2">
      <div class="rounded-2xl border border-slate-800 bg-card p-6">
        <h2 class="text-xl font-semibold text-white">Technical Skills</h2>
        <div class="mt-3 flex flex-wrap gap-2 text-xs">
          <span class="rounded-full bg-slate-800 px-3 py-1.5 text-slate-200">Solar PV &amp; BESS</span>
          <span class="rounded-full bg-slate-800 px-3 py-1.5 text-slate-200">KNX &amp; Smart Buildings</span>
          <span class="rounded-full bg-slate-800 px-3 py-1.5 text-slate-200">Power Distribution</span>
          <span class="rounded-full bg-slate-800 px-3 py-1.5 text-slate-200">Electrical Revit</span>
          <span class="rounded-full bg-slate-800 px-3 py-1.5 text-slate-200">Automation &amp; Control</span>
          <span class="rounded-full bg-slate-800 px-3 py-1.5 text-slate-200">Substations (500 kV)</span>
        </div>
      </div>
      <div class="rounded-2xl border border-slate-800 bg-card p-6">
        <h2 class="text-xl font-semibold text-white">Languages</h2>
        <ul class="mt-3 space-y-2 text-sm text-slate-300">
          <li>Arabic: <span class="font-medium text-white">Native</span></li>
          <li>English: <span class="font-medium text-white">Very Good</span></li>
        </ul>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="rounded-2xl border border-slate-800 bg-card p-6">
      <h2 class="text-xl font-semibold text-white">Contact</h2>
      <div class="mt-4 grid gap-3 sm:grid-cols-2 lg:grid-cols-4">
        <a
          href="https://linkedin.com/in/aligafar22"
          target="_blank"
          rel="noopener noreferrer"
          class="rounded-xl border border-slate-700 bg-slate-900 p-4 hover:border-cyan-400"
        >
          <p class="text-xs text-cyan-300">LinkedIn</p>
          <p class="mt-1 text-sm font-medium text-white">Open Profile</p>
        </a>
        <a
          href="mailto:aligafar932168@gmail.com"
          class="rounded-xl border border-slate-700 bg-slate-900 p-4 hover:border-amber-400"
        >
          <p class="text-xs text-amber-300">Gmail</p>
          <p class="mt-1 truncate text-sm font-medium text-white">aligafar932168@gmail.com</p>
        </a>
        <button
          type="button"
          onclick="openPhoneSheet('+201145819747')"
          class="rounded-xl border border-slate-700 bg-slate-900 p-4 text-left hover:border-amber-400"
        >
          <p class="text-xs text-slate-400">Phone 1</p>
          <p class="mt-1 text-sm font-medium text-white">+201145819747</p>
        </button>
        <button
          type="button"
          onclick="openPhoneSheet('+201026919276')"
          class="rounded-xl border border-slate-700 bg-slate-900 p-4 text-left hover:border-amber-400"
        >
          <p class="text-xs text-slate-400">Phone 2</p>
          <p class="mt-1 text-sm font-medium text-white">+201026919276</p>
        </button>
      </div>
    </section>
  </main>

  <footer class="border-t border-slate-800/80 py-6 text-center text-xs text-slate-500">
    © 2026 Ali Gafar Abdelsttar
  </footer>

  <!-- Phone Action Sheet -->
  <div id="phoneSheet" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 p-4" onclick="if(event.target===this)closePhoneSheet()">
    <div class="w-full max-w-sm rounded-2xl border border-slate-700 bg-card p-5">
      <div class="flex items-center justify-between">
        <h3 id="phoneSheetNumber" class="text-base font-semibold text-white"></h3>
        <button type="button" onclick="closePhoneSheet()" class="text-slate-400 hover:text-white">✕</button>
      </div>
      <div class="mt-4 grid gap-2.5">
        <a id="waLink" target="_blank" rel="noopener noreferrer" class="rounded-xl bg-emerald-600/20 border border-emerald-500/40 px-4 py-2.5 text-center text-sm font-medium text-emerald-300 hover:bg-emerald-600/30">WhatsApp</a>
        <a id="telLink" class="rounded-xl bg-cyan-600/20 border border-cyan-500/40 px-4 py-2.5 text-center text-sm font-medium text-cyan-300 hover:bg-cyan-600/30">Call</a>
        <a id="smsLink" class="rounded-xl bg-amber-600/20 border border-amber-500/40 px-4 py-2.5 text-center text-sm font-medium text-amber-300 hover:bg-amber-600/30">SMS</a>
        <button type="button" onclick="copyPhone()" class="rounded-xl border border-slate-700 bg-slate-900 px-4 py-2.5 text-sm font-medium text-slate-200 hover:bg-slate-800">Copy Number</button>
      </div>
    </div>
  </div>

  <!-- Lightbox Modal -->
  <div id="lightbox" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/85 p-4" onclick="if(event.target===this)closeLightbox()">
    <div class="max-w-3xl w-full rounded-2xl border border-slate-700 bg-card p-4">
      <div class="mb-2 flex items-center justify-between">
        <p id="lightboxCaption" class="text-sm text-slate-200"></p>
        <button type="button" onclick="closeLightbox()" class="text-slate-400 hover:text-white">✕</button>
      </div>
      <img id="lightboxImg" src="" alt="" class="max-h-[75vh] w-full rounded-xl object-contain bg-black" />
    </div>
  </div>

  <!-- Toast -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden rounded-xl border border-emerald-500/40 bg-slate-900 px-4 py-2.5 text-xs font-medium text-emerald-300 shadow-lg">
    Copied to clipboard
  </div>

  <script>
    let currentPhone = '';
    function openPhoneSheet(num) {
      currentPhone = num;
      const digits = num.replace(/\D/g, '');
      document.getElementById('phoneSheetNumber').textContent = num;
      document.getElementById('waLink').href = `https://wa.me/${digits}`;
      document.getElementById('telLink').href = `tel:${num}`;
      document.getElementById('smsLink').href = `sms:${num}`;
      const el = document.getElementById('phoneSheet');
      el.classList.remove('hidden');
      el.classList.add('flex');
    }
    function closePhoneSheet() {
      const el = document.getElementById('phoneSheet');
      el.classList.add('hidden');
      el.classList.remove('flex');
    }
    function copyPhone() {
      navigator.clipboard?.writeText(currentPhone);
      const toast = document.getElementById('toast');
      toast.classList.remove('hidden');
      setTimeout(() => toast.classList.add('hidden'), 2000);
    }
    function openLightbox(src, caption) {
      document.getElementById('lightboxImg').src = src;
      document.getElementById('lightboxCaption').textContent = caption;
      const el = document.getElementById('lightbox');
      el.classList.remove('hidden');
      el.classList.add('flex');
    }
    function closeLightbox() {
      const el = document.getElementById('lightbox');
      el.classList.add('hidden');
      el.classList.remove('flex');
    }
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') { closePhoneSheet(); closeLightbox(); }
    });
  </script>
</body>
</html>
