/* ═══════════════════════════════════════════════════════════
   PORTFOLIO SCRIPT — Dark Neon Theme
   ═══════════════════════════════════════════════════════════ */

'use strict';

/* ────────────────────────────────────────────
   DATA
──────────────────────────────────────────── */
const SKILLS = {
  frontend: [
    { name: 'React',       icon: '⚛' },
    { name: 'Next.js',     icon: '▲' },
    { name: 'TypeScript',  icon: 'TS' },
    { name: 'Tailwind CSS',icon: '🌊' },
    { name: 'Vue 3',       icon: '💚' },
    { name: 'Framer Motion',icon:'✦' },
    { name: 'Three.js',    icon: '🌐' },
    { name: 'Figma',       icon: '🎨' },
  ],
  backend: [
    { name: 'Node.js',     icon: '🟢' },
    { name: 'Go',          icon: '🔵' },
    { name: 'Python',      icon: '🐍' },
    { name: 'GraphQL',     icon: '◈' },
    { name: 'REST APIs',   icon: '🔌' },
    { name: 'PostgreSQL',  icon: '🐘' },
    { name: 'Redis',       icon: '🔴' },
    { name: 'Prisma',      icon: '◆' },
  ],
  devops: [
    { name: 'Docker',      icon: '🐳' },
    { name: 'Kubernetes',  icon: '⎈' },
    { name: 'AWS',         icon: '☁' },
    { name: 'GitHub Actions',icon:'⚙' },
    { name: 'Terraform',   icon: '🏗' },
    { name: 'Nginx',       icon: '🔧' },
    { name: 'Linux',       icon: '🐧' },
  ],
};

const PROJECTS = [
  {
    title:   'NeuralDash',
    desc:    'Real-time ML model monitoring dashboard with live metric streams, anomaly alerts, and interactive visualisations.',
    tags:    ['React', 'Python', 'WebSockets', 'D3.js'],
    accent:  '#00C8FF',
    link:    '#',
    github:  '#',
  },
  {
    title:   'VaultFlow',
    desc:    'End-to-end encrypted password manager with zero-knowledge architecture, built for teams and individuals.',
    tags:    ['Next.js', 'Go', 'PostgreSQL', 'AES-256'],
    accent:  '#A78BFA',
    link:    '#',
    github:  '#',
  },
  {
    title:   'Shopify Arc',
    desc:    'Headless commerce storefront with edge-cached product pages, AI recommendations, and sub-second load times.',
    tags:    ['Next.js', 'Shopify', 'Tailwind', 'Vercel'],
    accent:  '#34D399',
    link:    '#',
    github:  '#',
  },
  {
    title:   'GridMapper',
    desc:    'Open-source urban planning tool that layers GIS data, satellite imagery, and demographic overlays.',
    tags:    ['Vue 3', 'Mapbox GL', 'Node.js', 'PostGIS'],
    accent:  '#FB923C',
    link:    '#',
    github:  '#',
  },
  {
    title:   'PulseAPI',
    desc:    'API gateway with rate limiting, JWT auth, and a visual request explorer. Handles 2M+ requests per day.',
    tags:    ['Go', 'Redis', 'Kubernetes', 'Prometheus'],
    accent:  '#F472B6',
    link:    '#',
    github:  '#',
  },
  {
    title:   'DevLog AI',
    desc:    'AI-powered changelog generator that reads Git commits and drafts polished release notes automatically.',
    tags:    ['Python', 'Claude API', 'React', 'SQLite'],
    accent:  '#FBBF24',
    link:    '#',
    github:  '#',
  },
];

const EXPERIENCE = [
  {
    role:    'Senior Full-Stack Engineer',
    company: 'Vercel',
    period:  'Jan 2023 — Present',
    desc:    'Led the redesign of the deployment pipeline UI, reducing p95 build-start latency by 38%. Mentored 4 junior engineers and authored the internal React component library used across 12 product teams.',
    tags:    ['React', 'Go', 'Edge Functions'],
    dot:     '#00C8FF',
  },
  {
    role:    'Full-Stack Developer',
    company: 'Stripe',
    period:  'Jun 2021 — Dec 2022',
    desc:    'Built and shipped the Stripe Tax dashboard, processing real-time tax calculations for 50k+ merchants. Optimised critical GraphQL queries, cutting average response time from 420ms to 85ms.',
    tags:    ['TypeScript', 'GraphQL', 'Ruby on Rails'],
    dot:     '#A78BFA',
  },
  {
    role:    'Frontend Engineer',
    company: 'Figma',
    period:  'Mar 2020 — May 2021',
    desc:    'Developed the branching & version history UI feature used by millions of designers daily. Collaborated with design systems team to standardise component APIs.',
    tags:    ['React', 'WebGL', 'TypeScript'],
    dot:     '#34D399',
  },
  {
    role:    'Junior Web Developer',
    company: 'Freelance / Agency',
    period:  '2018 — 2020',
    desc:    'Delivered 15+ client websites and SPAs across e-commerce, media, and fintech verticals. Established CI/CD pipelines and automated testing suites from scratch.',
    tags:    ['Vue.js', 'Node.js', 'AWS'],
    dot:     '#FB923C',
  },
];


/* ────────────────────────────────────────────
   NAV — scroll behaviour
──────────────────────────────────────────── */
function initNav() {
  const navbar = document.getElementById('navbar');
  window.addEventListener('scroll', () => {
    if (window.scrollY > 40) {
      navbar.style.background  = 'rgba(8,12,18,0.92)';
      navbar.style.backdropFilter = 'blur(16px)';
      navbar.style.borderBottom = '1px solid rgba(26,40,64,0.8)';
    } else {
      navbar.style.background     = 'transparent';
      navbar.style.backdropFilter = 'none';
      navbar.style.borderBottom   = '1px solid transparent';
    }
  }, { passive: true });
}

/* ────────────────────────────────────────────
   HAMBURGER
──────────────────────────────────────────── */
function initHamburger() {
  const btn   = document.getElementById('hamburger');
  const menu  = document.getElementById('mobile-menu');
  const lines = btn.querySelectorAll('.hamburger-line');

  btn.addEventListener('click', () => {
    const open = menu.classList.contains('open');
    menu.classList.toggle('open', !open);
    // Animate lines
    if (!open) {
      lines[0].style.transform = 'translateY(6px) rotate(45deg)';
      lines[1].style.opacity   = '0';
      lines[2].style.transform = 'translateY(-6px) rotate(-45deg)';
    } else {
      lines.forEach(l => { l.style.transform = ''; l.style.opacity = ''; });
    }
  });
}

window.closeMobile = function () {
  const menu  = document.getElementById('mobile-menu');
  const lines = document.querySelectorAll('.hamburger-line');
  menu.classList.remove('open');
  lines.forEach(l => { l.style.transform = ''; l.style.opacity = ''; });
};


/* ────────────────────────────────────────────
   TYPED TEXT
──────────────────────────────────────────── */
function initTyped() {
  const el      = document.getElementById('typed-text');
  const phrases = [
    'I build fast, accessible, beautiful web experiences.',
    'I turn complex problems into elegant interfaces.',
    'I ship production-grade code from day one.',
  ];

  let pi = 0, ci = 0, deleting = false;

  function tick() {
    const phrase  = phrases[pi];
    const current = deleting ? phrase.slice(0, ci--) : phrase.slice(0, ci++);
    el.textContent = current;

    let delay = deleting ? 35 : 65;

    if (!deleting && ci > phrase.length) {
      delay    = 1800;
      deleting = true;
    } else if (deleting && ci < 0) {
      deleting = false;
      pi       = (pi + 1) % phrases.length;
      ci       = 0;
      delay    = 400;
    }
    setTimeout(tick, delay);
  }
  setTimeout(tick, 1000);
}


/* ────────────────────────────────────────────
   PARTICLE CANVAS
──────────────────────────────────────────── */
function initParticles() {
  const canvas = document.getElementById('particle-canvas');
  if (!canvas) return;
  const ctx   = canvas.getContext('2d');
  let W, H, particles;

  function resize() {
    W = canvas.width  = canvas.offsetWidth;
    H = canvas.height = canvas.offsetHeight;
  }

  class Particle {
    constructor() { this.reset(true); }
    reset(initial) {
      this.x  = Math.random() * W;
      this.y  = initial ? Math.random() * H : H + 10;
      this.vx = (Math.random() - 0.5) * 0.3;
      this.vy = -(0.2 + Math.random() * 0.5);
      this.r  = 0.5 + Math.random() * 1.5;
      this.a  = 0;
      this.maxA = 0.3 + Math.random() * 0.4;
    }
    update() {
      this.x += this.vx;
      this.y += this.vy;
      this.a  = Math.min(this.a + 0.005, this.maxA);
      if (this.y < -10) this.reset(false);
    }
    draw() {
      ctx.beginPath();
      ctx.arc(this.x, this.y, this.r, 0, Math.PI * 2);
      ctx.fillStyle = `rgba(0,200,255,${this.a})`;
      ctx.fill();
    }
  }

  function init() {
    resize();
    particles = Array.from({ length: 80 }, () => new Particle());
  }

  function loop() {
    ctx.clearRect(0, 0, W, H);
    // Draw faint connection lines
    for (let i = 0; i < particles.length; i++) {
      for (let j = i + 1; j < particles.length; j++) {
        const dx = particles[i].x - particles[j].x;
        const dy = particles[i].y - particles[j].y;
        const d  = Math.sqrt(dx * dx + dy * dy);
        if (d < 120) {
          ctx.beginPath();
          ctx.moveTo(particles[i].x, particles[i].y);
          ctx.lineTo(particles[j].x, particles[j].y);
          ctx.strokeStyle = `rgba(0,200,255,${0.08 * (1 - d / 120)})`;
          ctx.lineWidth   = 0.5;
          ctx.stroke();
        }
      }
    }
    particles.forEach(p => { p.update(); p.draw(); });
    requestAnimationFrame(loop);
  }

  init();
  loop();
  window.addEventListener('resize', () => { resize(); }, { passive: true });
}


/* ────────────────────────────────────────────
   SKILLS BADGES
──────────────────────────────────────────── */
function initSkills() {
  function render(containerId, skills) {
    const el = document.getElementById(containerId);
    if (!el) return;
    el.innerHTML = skills.map(s => `
      <span class="skill-badge inline-flex items-center gap-2 px-4 py-2 rounded-full text-sm font-body font-medium text-text">
        <span class="text-base leading-none">${s.icon}</span>
        ${s.name}
      </span>`).join('');
  }
  render('skills-frontend', SKILLS.frontend);
  render('skills-backend',  SKILLS.backend);
  render('skills-devops',   SKILLS.devops);
}


/* ────────────────────────────────────────────
   PROJECTS CARDS
──────────────────────────────────────────── */
function initProjects() {
  const grid = document.getElementById('projects-grid');
  if (!grid) return;

  // SVG placeholder patterns (unique per card)
  const patterns = [
    `<svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg"><defs><pattern id="p1" x="0" y="0" width="40" height="40" patternUnits="userSpaceOnUse"><circle cx="20" cy="20" r="1" fill="rgba(0,200,255,0.4)"/></pattern></defs><rect width="100%" height="100%" fill="url(#p1)"/><line x1="0" y1="100%" x2="100%" y2="0" stroke="rgba(0,200,255,0.08)" stroke-width="1"/></svg>`,
    `<svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg"><defs><pattern id="p2" x="0" y="0" width="20" height="20" patternUnits="userSpaceOnUse"><path d="M 20 0 L 0 0 0 20" fill="none" stroke="rgba(167,139,250,0.18)" stroke-width="0.5"/></pattern></defs><rect width="100%" height="100%" fill="url(#p2)"/></svg>`,
    `<svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg"><defs><pattern id="p3" x="0" y="0" width="30" height="30" patternUnits="userSpaceOnUse"><path d="M 15 0 L 30 15 L 15 30 L 0 15 Z" fill="none" stroke="rgba(52,211,153,0.15)" stroke-width="0.5"/></pattern></defs><rect width="100%" height="100%" fill="url(#p3)"/></svg>`,
    `<svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg"><defs><radialGradient id="rg4" cx="50%" cy="50%" r="60%"><stop offset="0%" stop-color="rgba(251,146,60,0.2)"/><stop offset="100%" stop-color="transparent"/></radialGradient></defs><rect width="100%" height="100%" fill="url(#rg4)"/><circle cx="50%" cy="50%" r="30" fill="none" stroke="rgba(251,146,60,0.2)" stroke-width="1"/><circle cx="50%" cy="50%" r="55" fill="none" stroke="rgba(251,146,60,0.1)" stroke-width="1"/></svg>`,
    `<svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg"><defs><pattern id="p5" x="0" y="0" width="24" height="24" patternUnits="userSpaceOnUse"><line x1="0" y1="24" x2="24" y2="0" stroke="rgba(244,114,182,0.15)" stroke-width="0.5"/><line x1="-24" y1="24" x2="0" y2="0" stroke="rgba(244,114,182,0.08)" stroke-width="0.5"/></pattern></defs><rect width="100%" height="100%" fill="url(#p5)"/></svg>`,
    `<svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg"><defs><pattern id="p6" x="0" y="0" width="16" height="16" patternUnits="userSpaceOnUse"><rect x="7" y="7" width="2" height="2" fill="rgba(251,191,36,0.3)"/></pattern></defs><rect width="100%" height="100%" fill="url(#p6)"/><rect x="20%" y="20%" width="60%" height="60%" fill="none" stroke="rgba(251,191,36,0.1)" stroke-width="1" rx="4"/></svg>`,
  ];

  grid.innerHTML = PROJECTS.map((p, i) => `
    <div class="project-card rounded-lg overflow-hidden reveal flex flex-col" style="transition-delay:${i * 0.07}s">

      <!-- Image placeholder -->
      <div class="relative h-44 overflow-hidden" style="background: #0a1018;">
        <div class="absolute inset-0">${patterns[i % patterns.length]}</div>
        <!-- Project icon / title overlay -->
        <div class="absolute inset-0 flex items-center justify-center">
          <span class="font-display font-bold text-3xl" style="color:${p.accent}; text-shadow: 0 0 20px ${p.accent}60; opacity:0.5;">${p.title.slice(0,2).toUpperCase()}</span>
        </div>
        <!-- Hover overlay -->
        <div class="proj-img-overlay absolute inset-0 flex items-center justify-center gap-4 opacity-0 transition-opacity duration-300"
             style="background: rgba(0,0,0,0.65); backdrop-filter: blur(4px);">
          <a href="${p.link}" class="btn-solid px-4 py-2 rounded-sm text-xs">LIVE ↗</a>
          <a href="${p.github}" class="btn-neon px-4 py-2 rounded-sm text-xs">GITHUB</a>
        </div>
      </div>

      <!-- Content -->
      <div class="p-5 flex flex-col flex-1">
        <div class="flex items-start justify-between gap-2 mb-3">
          <h3 class="font-display font-bold text-lg text-white leading-tight">${p.title}</h3>
          <span class="w-2 h-2 rounded-full mt-1.5 flex-shrink-0 animate-pulse-neon" style="background:${p.accent};"></span>
        </div>
        <p class="text-muted text-sm leading-relaxed mb-4 flex-1">${p.desc}</p>
        <div class="flex flex-wrap gap-1.5 mt-auto">
          ${p.tags.map(t => `<span class="tag-chip">${t}</span>`).join('')}
        </div>
      </div>
    </div>`).join('');
}


/* ────────────────────────────────────────────
   EXPERIENCE TIMELINE
──────────────────────────────────────────── */
function initTimeline() {
  const container = document.getElementById('timeline-container');
  if (!container) return;

  const items = EXPERIENCE.map((e, i) => `
    <div class="timeline-item relative pb-12 reveal" style="transition-delay:${i * 0.1}s">

      <!-- Dot -->
      <div class="absolute -left-8 md:-left-[52px] top-1.5 w-3.5 h-3.5 rounded-full border-2 timeline-dot"
           style="background:${e.dot}; border-color:${e.dot};"></div>

      <!-- Card -->
      <div class="timeline-card rounded-lg border border-border bg-card p-6 transition-all duration-300">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-2 mb-3">
          <div>
            <h3 class="font-display font-bold text-white text-lg">${e.role}</h3>
            <p class="font-mono text-sm" style="color:${e.dot}">${e.company}</p>
          </div>
          <span class="font-mono text-xs text-muted border border-border rounded-full px-3 py-1 whitespace-nowrap self-start md:self-auto">${e.period}</span>
        </div>
        <p class="text-text text-sm leading-relaxed mb-4">${e.desc}</p>
        <div class="flex flex-wrap gap-1.5">
          ${e.tags.map(t => `<span class="tag-chip">${t}</span>`).join('')}
        </div>
      </div>
    </div>`).join('');

  // Insert before the line element (append after it)
  container.insertAdjacentHTML('beforeend', items);
}


/* ────────────────────────────────────────────
   SCROLL REVEAL (IntersectionObserver)
──────────────────────────────────────────── */
function initReveal() {
  const obs = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        obs.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });

  document.querySelectorAll('.reveal').forEach(el => obs.observe(el));
}


/* ────────────────────────────────────────────
   CONTACT FORM
──────────────────────────────────────────── */
function initContactForm() {
  const form    = document.getElementById('contact-form');
  const success = document.getElementById('cf-success');
  const spinner = document.getElementById('cf-spinner');
  const btnText = document.getElementById('cf-btn-text');
  const submit  = document.getElementById('cf-submit');

  const fields = {
    name:    { el: document.getElementById('cf-name'),    validate: v => v.trim().length >= 2,     msg: 'Please enter your name (min 2 chars).' },
    email:   { el: document.getElementById('cf-email'),   validate: v => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v), msg: 'Please enter a valid email address.' },
    subject: { el: document.getElementById('cf-subject'), validate: v => v.trim().length >= 3,     msg: 'Subject must be at least 3 characters.' },
    message: { el: document.getElementById('cf-message'), validate: v => v.trim().length >= 10,    msg: 'Message must be at least 10 characters.' },
  };

  // Live validation on blur
  Object.values(fields).forEach(f => {
    f.el.addEventListener('blur', () => validateField(f));
    f.el.addEventListener('input', () => {
      if (f.el.classList.contains('is-error')) validateField(f);
    });
  });

  function validateField(f) {
    const errEl = f.el.parentElement.querySelector('.error-msg');
    const valid = f.validate(f.el.value);
    f.el.classList.toggle('is-error', !valid);
    f.el.style.borderColor = valid ? '' : '#f87171';
    if (errEl) {
      errEl.textContent = valid ? '' : f.msg;
      errEl.classList.toggle('hidden', valid);
    }
    return valid;
  }

  form.addEventListener('submit', async e => {
    e.preventDefault();

    // Validate all
    const valid = Object.values(fields).map(f => validateField(f)).every(Boolean);
    if (!valid) return;

    // Fake submission (replace with actual fetch / formspree / emailjs)
    submit.disabled = true;
    spinner.classList.remove('hidden');
    btnText.textContent = 'SENDING…';

    await new Promise(r => setTimeout(r, 1800));  // simulate network

    form.style.opacity = '0';
    form.style.transition = 'opacity 0.4s ease';
    setTimeout(() => {
      form.style.display = 'none';
      success.classList.remove('hidden');
    }, 400);
  });
}


/* ────────────────────────────────────────────
   CURSOR GLOW (desktop only)
──────────────────────────────────────────── */
function initCursorGlow() {
  if (window.matchMedia('(hover: none)').matches) return;

  const glow = document.createElement('div');
  glow.style.cssText = `
    position: fixed; pointer-events: none; z-index: 9999;
    width: 300px; height: 300px; border-radius: 50%;
    background: radial-gradient(ellipse, rgba(0,200,255,0.05) 0%, transparent 70%);
    transform: translate(-50%, -50%);
    transition: opacity 0.3s ease;
  `;
  document.body.appendChild(glow);

  let mx = -1000, my = -1000;
  document.addEventListener('mousemove', e => {
    mx = e.clientX; my = e.clientY;
    glow.style.left = mx + 'px';
    glow.style.top  = my + 'px';
  }, { passive: true });
}


/* ────────────────────────────────────────────
   ACTIVE NAV HIGHLIGHT ON SCROLL
──────────────────────────────────────────── */
function initActiveNav() {
  const sections = document.querySelectorAll('section[id]');
  const links    = document.querySelectorAll('.nav-link');

  const obs = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const id = entry.target.id;
        links.forEach(l => {
          const active = l.getAttribute('href') === `#${id}`;
          l.style.color = active ? 'var(--neon)' : '';
        });
      }
    });
  }, { threshold: 0.4 });

  sections.forEach(s => obs.observe(s));
}


/* ────────────────────────────────────────────
   COUNTER ANIMATION (stats in hero)
──────────────────────────────────────────── */
function animateCounters() {
  document.querySelectorAll('.neon-text').forEach(el => {
    const text = el.textContent.trim();
    const match = text.match(/^(\d+)(\+?)$/);
    if (!match) return;

    const target  = parseInt(match[1]);
    const suffix  = match[2] || '';
    const duration = 1500;
    const start    = performance.now();

    const obs = new IntersectionObserver(entries => {
      if (!entries[0].isIntersecting) return;
      obs.disconnect();

      function step(now) {
        const t    = Math.min((now - start) / duration, 1);
        const ease = 1 - Math.pow(1 - t, 3); // ease-out cubic
        el.textContent = Math.round(ease * target) + suffix;
        if (t < 1) requestAnimationFrame(step);
      }
      requestAnimationFrame(step);
    }, { threshold: 0.5 });

    obs.observe(el);
  });
}


/* ────────────────────────────────────────────
   STAGGER REVEAL for dynamically injected cards
──────────────────────────────────────────── */
function reobserveReveal() {
  const obs = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        obs.unobserve(entry.target);
      }
    });
  }, { threshold: 0.08 });

  document.querySelectorAll('.reveal:not(.visible)').forEach(el => obs.observe(el));
}


/* ────────────────────────────────────────────
   BOOT
──────────────────────────────────────────── */
document.addEventListener('DOMContentLoaded', () => {
  initNav();
  initHamburger();
  initTyped();
  initParticles();
  initSkills();
  initProjects();
  initTimeline();
  initContactForm();
  initCursorGlow();
  initActiveNav();
  animateCounters();

  // Run reveal after dynamic content is injected
  requestAnimationFrame(() => {
    initReveal();
    reobserveReveal();
  });
});
