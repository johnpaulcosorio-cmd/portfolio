<script setup>
import { ref, reactive, onMounted, onUnmounted } from 'vue'

const isDarkMode = ref(false)

const toggleDarkMode = () => {
  isDarkMode.value = !isDarkMode.value
  const theme = isDarkMode.value ? 'dark' : 'light'
  document.documentElement.setAttribute('data-theme', theme)
  localStorage.setItem('theme', theme)
}

const profile = {
  name: 'John Paul C. Osorio',
  role: 'Executive Assistant & AI Automation Specialist',
  tagline: 'Executive support and AI automation — backed by a web developer who can fix the tech too',
  niche: 'Executive Support · AI Automation',
  location: 'Mabini, Davao de Oro, PH',
  email: 'johnpaulcosorio13@gmail.com',
  phone: '0945-893-6495',
  status: 'Open to work',
}

const services = [
  { index: '01', category: 'Support',  name: 'Executive Assistance',    detail: 'Inbox management, calendar scheduling, and coordination' },
  { index: '02', category: 'Support',  name: 'Admin & Office Ops',     detail: 'Document formatting, file organization, and general office support' },
  { index: '03', category: 'Data',     name: 'Data Management',       detail: 'Data entry, spreadsheet cleanup, trackers, dashboards, and recurring reports' },
  { index: '04', category: 'AI',       name: 'AI Automation',        detail: 'Workflow automation, AI-assisted documents, prompts, and integrations' },
  { index: '05', category: 'Dev',      name: 'Web Development',        detail: 'Technical edge — Laravel, Vue 3, React, Figma-to-code' },
]

const experience = [
  {
    dateStart: 'AY 2023',
    dateEnd: '2024',
    role: 'Executive Assistant, Events Management',
    org: 'Desiniano — Events Management, USeP',
    bullets: [
      "Assisted in leading the Events Management unit's team, supporting coordination among members.",
      "Assisted in organizing and coordinating events and schedules to support the team's planning and logistics.",
    ],
  },
  {
    dateStart: 'AY 2024',
    dateEnd: '2025',
    role: 'Vice President, Events Management',
    org: 'Desiniano — Events Management, USeP',
    bullets: [
      "Led the Events Management unit's team, guiding members and delegating tasks to ensure smooth execution.",
      'Organized and coordinated events and schedules, keeping planning, logistics, and timelines on track.',
    ],
  },
  {
    dateStart: 'JUN 2025',
    dateEnd: 'DEC 2025',
    role: 'Full-Stack Developer (OJT)',
    org: 'ITPR 401 (IT Practicum) — Corporate Enterprise Development Unit (CEDU), USeP Tagum-Mabini Campus',
    bullets: [
      'Contributed to full-stack development tasks involving front-end implementation, back-end integration, and system debugging.',
      'Collaborated with the CEDU team on user-focused system design and functionality testing.',
    ],
  }
]

// Add your projects here. Each entry can include:
// { title, type, year, description, features: [], stack: [], image: '/screenshots/...' }
const projects = [
  {
    title: 'AI Automation Project',
    type: 'Mock project',
    year: '2026',
    description: 'An automation concept: collect, clean, and enrich lead lists, then draft personalized outreach — built on n8n workflows.',
    features: ['Data cleanup pipeline', 'Prompt templates for personalization', 'Review-before-send guardrails'],
    stack: ['n8n', 'ChatGPT API', 'Google Sheets'],
    images: ['/screenshots/3.png', '/screenshots/4.png'],
  },
  {
    title: 'Email & Calendar Setup',
    type: 'Mock project',
    year: '2026',
    description: 'A sample setup for running an executive\'s inbox and calendar — labeling rules, calendar color codes, scheduling buffers, and a weekly planning block.',
    features: ['Inbox labels and filter rules', 'Calendar color-coding and buffers', 'Weekly planning'],
    stack: ['Gmail', 'Google Calendar', 'Notion'],
    images: ['/screenshots/5.png', '/screenshots/1.png'],
  },
]

const galleryIndex = reactive({})
const lightboxOpen = ref(false)
const lightboxProject = ref(null)
const lightboxImage = ref('')
const autoPlayIntervals = reactive({})

function projectImages(p) {
  return p.images || []
}

function galleryGo(p, dir) {
  const idx = galleryIndex[p.title] || 0
  const imgs = projectImages(p)
  if (!imgs.length) return
  const next = (idx + dir + imgs.length) % imgs.length
  galleryIndex[p.title] = next
}

function setGalleryImage(p, idx) {
  galleryIndex[p.title] = idx
}

function startAutoPlay(p) {
  stopAutoPlay(p)
  const imgs = projectImages(p)
  if (imgs.length <= 1) return

  autoPlayIntervals[p.title] = setInterval(() => {
    galleryGo(p, 1)
  }, 3000)
}

function stopAutoPlay(p) {
  if (autoPlayIntervals[p.title]) {
    clearInterval(autoPlayIntervals[p.title])
    delete autoPlayIntervals[p.title]
  }
}

function openLightbox(p, img) {
  lightboxProject.value = p
  lightboxImage.value = img
  lightboxOpen.value = true
}

function closeLightbox() {
  lightboxOpen.value = false
  lightboxProject.value = null
  lightboxImage.value = ''
}

function lightboxGo(dir) {
  if (!lightboxProject.value) return
  const imgs = projectImages(lightboxProject.value)
  const idx = imgs.indexOf(lightboxImage.value)
  if (idx === -1) return
  const next = (idx + dir + imgs.length) % imgs.length
  lightboxImage.value = imgs[next]
  galleryIndex[lightboxProject.value.title] = next
}

function lightboxPrev() {
  lightboxGo(-1)
}

function lightboxNext() {
  lightboxGo(1)
}

const catColors = { Support: '#ff6b6b', Data: '#4ecdc4', AI: '#ffa726', Dev: '#5dade2' }

const toolGroups = [
  { name: 'Office & Productivity', tools: ['Google Workspace', 'MS 365', 'Notion', 'Trello', 'Zoom'] },
  { name: 'Data, AI & Automation', tools: ['Excel', 'Google Sheets', 'ChatGPT', 'Claude', 'n8n'] },
  { name: 'Design & Dev Edge', tools: ['Canva', 'Figma', 'Adobe Photoshop', 'Vue 3', 'Laravel', 'Tailwind CSS'] },
]

// Add real client testimonials here — { quote, name, role }. The section hides until filled.
const testimonials = []

const education = {
  degree: 'Bachelor of Science in Information Technology',
  org: 'University of Southeastern Philippines, Tagum-Mabini Campus',
  dateStart: 'AUG 2022',
  dateEnd: 'JUNE 2026',
  thesis: '"GADConnect: A Progressive Web Application for Gender-Responsive Profiling and Project Evaluation." Focused on full-stack web development, database management, UI/UX design, and hardware-software integration.',
}

const trainings = [
  { name: 'Career Pathing: A Preparatory Challenge for a Healthy Job-Seeking Mindset', org: 'USeP', date: 'AUG 2025' },
  { name: 'Drafting Research Articles and Technical Reports', org: 'USeP', date: 'JUN 2025' },
  { name: 'Patent-Search and Patent-Drafting Workshop', org: 'USeP', date: 'JUN 2025' },
  { name: 'DICT Cybersecurity Awareness Seminar', org: 'USeP', date: 'APR 2025' },
  { name: 'Blockchain and Web Deployment (ICT Con 2024)', org: 'City Hall of Tagum', date: 'OCT 2024' },
  { name: 'DICT Girls in ICT Career Talk', org: 'USeP', date: 'APR 2024' },
  { name: 'DICT Cybersecurity Seminar', org: 'USeP', date: 'MAR 2024' },
]

const references = [
  { name: 'Engr. Editha L. Hebron, PhD', role: 'Department Head, CTET-USeP', email: 'e.hebron@usep.edu.ph' },
  { name: 'Luchi A. Dela Cruz, MIT', role: 'Instructor, CTET-USeP', email: 'l.delacruz@usep.edu.ph' },
  { name: 'Fraulein B. Silva, PhDc', role: 'Coordinator / Asst. Prof. II, CAC-USeP', email: 'f.silva@usep.edu.ph' },
]

// TODO: replace the placeholder URLs below with your real profile links.
const socials = [
  { name: 'Facebook', url: 'https://www.facebook.com/profile.php?id=61591871669494', path: 'M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z' },
  { name: 'Instagram', url: 'https://instagram.com/', path: 'M12 0C8.74 0 8.333.015 7.053.072 5.775.132 4.905.333 4.14.63c-.789.306-1.459.717-2.126 1.384S.935 3.35.63 4.14C.333 4.905.131 5.775.072 7.053.012 8.333 0 8.74 0 12s.015 3.667.072 4.947c.06 1.277.261 2.148.558 2.913.306.788.717 1.459 1.384 2.126.667.666 1.336 1.079 2.126 1.384.766.296 1.636.499 2.913.558C8.333 23.988 8.74 24 12 24s3.667-.015 4.947-.072c1.277-.06 2.148-.262 2.913-.558.788-.306 1.459-.718 2.126-1.384.666-.667 1.079-1.335 1.384-2.126.296-.765.499-1.636.558-2.913.06-1.28.072-1.687.072-4.947s-.015-3.667-.072-4.947c-.06-1.277-.262-2.149-.558-2.913-.306-.789-.718-1.459-1.384-2.126C21.319 1.347 20.651.935 19.86.63c-.765-.297-1.636-.499-2.913-.558C15.667.012 15.26 0 12 0zm0 2.16c3.203 0 3.585.016 4.85.071 1.17.055 1.805.249 2.227.415.562.217.96.477 1.382.896.419.42.679.819.896 1.381.164.422.36 1.057.413 2.227.057 1.266.07 1.646.07 4.85s-.015 3.585-.074 4.85c-.061 1.17-.256 1.805-.421 2.227-.224.562-.479.96-.899 1.382-.419.419-.824.679-1.38.896-.42.164-1.065.36-2.235.413-1.274.057-1.649.07-4.859.07-3.211 0-3.586-.015-4.859-.074-1.171-.061-1.816-.256-2.236-.421-.569-.224-.96-.479-1.379-.899-.421-.419-.69-.824-.9-1.38-.165-.42-.359-1.065-.42-2.235-.045-1.26-.061-1.649-.061-4.844 0-3.196.016-3.586.061-4.861.061-1.17.255-1.814.42-2.234.21-.57.479-.96.9-1.381.419-.419.81-.689 1.379-.898.42-.166 1.051-.361 2.221-.421 1.275-.045 1.65-.06 4.859-.06l.045.03zm0 3.678c-3.405 0-6.162 2.76-6.162 6.162 0 3.405 2.76 6.162 6.162 6.162 3.405 0 6.162-2.76 6.162-6.162 0-3.405-2.76-6.162-6.162-6.162zM12 16c-2.21 0-4-1.79-4-4s1.79-4 4-4 4 1.79 4 4-1.79 4-4 4zm7.846-10.405c0 .795-.646 1.44-1.44 1.44-.795 0-1.44-.646-1.44-1.44 0-.794.646-1.439 1.44-1.439.793-.001 1.44.645 1.44 1.439z' },
]

const navLinks = [
  { href: '#services', label: 'Services' },
  { href: '#experience', label: 'Experience' },
  { href: '#projects', label: 'Work Samples' },
  { href: '#education', label: 'Education' },
  { href: '#contact', label: 'Contact' },
]

const titleBlock = [
  { k: 'Name', v: profile.name },
  { k: 'Role', v: 'Executive Assistant · AI Automation' },
  { k: 'Sheet', v: '01 / 01' },
  { k: 'Rev', v: 'A' },
  { k: 'Date', v: 'Nov 2026' },
]

const year = new Date().getFullYear()

// Scroll animations - simplified and more aggressive
const animateOnScroll = () => {
  const elements = document.querySelectorAll('.animate-on-scroll')

  elements.forEach(el => {
    const rect = el.getBoundingClientRect()
    const isVisible = rect.top <= window.innerHeight * 1.2 // Trigger earlier

    if (isVisible) {
      el.classList.add('visible')
    }
  })
}

let scrollHandler = null

onMounted(() => {
  // Initialize theme
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme) {
    isDarkMode.value = savedTheme === 'dark'
    document.documentElement.setAttribute('data-theme', savedTheme)
  } else {
    // Check system preference
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
    isDarkMode.value = prefersDark
    document.documentElement.setAttribute('data-theme', prefersDark ? 'dark' : 'light')
  }

  // Add scroll listener for navigation
  scrollHandler = () => {
    const nav = document.querySelector('nav')
    if (nav) {
      if (window.scrollY > 50) {
        nav.classList.add('scrolled')
      } else {
        nav.classList.remove('scrolled')
      }
    }
    animateOnScroll()
  }

  window.addEventListener('scroll', scrollHandler)
  scrollHandler() // Run once on load

  // Fallback: ensure all elements become visible after 2 seconds
  setTimeout(() => {
    document.querySelectorAll('.animate-on-scroll').forEach(el => {
      el.classList.add('visible')
    })
  }, 2000)
})

onUnmounted(() => {
  Object.values(autoPlayIntervals).forEach(interval => clearInterval(interval))
  if (scrollHandler) {
    window.removeEventListener('scroll', scrollHandler)
  }
})
</script>

<template>
  <div class="site">
    <nav>
      <div class="wrap nav-row">
        <a href="#top" class="brand">Osorio<span class="brand-dot">.</span></a>
        <div class="links">
          <a v-for="l in navLinks" :key="l.href" :href="l.href">{{ l.label }}</a>
        </div>
        <div class="nav-actions">
          <button class="theme-toggle" @click="toggleDarkMode" :aria-label="isDarkMode ? 'Switch to light mode' : 'Switch to dark mode'">
            <svg v-if="isDarkMode" viewBox="0 0 24 24" width="20" height="20" fill="currentColor"><path d="M12 7c-2.76 0-5 2.24-5 5s2.24 5 5 5 5-2.24 5-5-2.24-5-5-5zM2 13h2c.55 0 1-.45 1-1s-.45-1-1-1H2c-.55 0-1 .45-1 1s.45 1 1 1zm18 0h2c.55 0 1-.45 1-1s-.45-1-1-1h-2c-.55 0-1 .45-1 1s.45 1 1 1zM11 2v2c0 .55.45 1 1 1s1-.45 1-1V2c0-.55-.45-1-1-1s-1 .45-1 1zm0 18v2c0 .55.45 1 1 1s1-.45 1-1v-2c0-.55-.45-1-1-1s-1 .45-1 1zM5.99 4.58c-.39-.39-1.03-.39-1.41 0-.39.39-.39 1.03 0 1.41l1.06 1.06c.39.39 1.03.39 1.41 0s.39-1.03 0-1.41L5.99 4.58zm12.37 12.37c-.39-.39-1.03-.39-1.41 0-.39.39-.39 1.03 0 1.41l1.06 1.06c.39.39 1.03.39 1.41 0 .39-.39.39-1.03 0-1.41l-1.06-1.06zm1.06-10.96c.39-.39.39-1.03 0-1.41-.39-.39-1.03-.39-1.41 0l-1.06 1.06c-.39.39-.39 1.03 0 1.41s1.03.39 1.41 0l1.06-1.06zM7.05 18.36c.39-.39.39-1.03 0-1.41-.39-.39-1.03-.39-1.41 0l-1.06 1.06c-.39.39-.39 1.03 0 1.41s1.03.39 1.41 0l1.06-1.06z"/></svg>
            <svg v-else viewBox="0 0 24 24" width="20" height="20" fill="currentColor"><path d="M12 3c-4.97 0-9 4.03-9 9s4.03 9 9 9 9-4.03 9-9c0-.46-.04-.92-.1-1.36-.98 1.37-2.58 2.26-4.4 2.26-2.98 0-5.4-2.42-5.4-5.4 0-1.81.89-3.42 2.26-4.4-.44-.06-.9-.1-1.36-.1z"/></svg>
          </button>
          <a class="nav-cta" href="#contact">Let's talk</a>
        </div>
      </div>
    </nav>

    <header id="top" class="hero">
      <div class="wrap">
        <div class="hero-copy">
          <div class="eyebrow mono-label">Open to Executive Assistant &amp; AI Automation roles</div>
          <h1 class="display hero-animate">John Paul<br /><em>C. Osorio</em></h1>
          <p class="hero-role hero-animate">{{ profile.role }}</p>
          <p class="hero-sub hero-animate">
            Web developer turned virtual assistant — taking care of
            inbox, calendar, spreadsheet, and busywork off an executive's
            plate, plus AI automations that save hours every week. My dev
            background means I can fix the tools I support, not just use
            them.
          </p>
          <div class="hero-actions hero-animate">
            <a class="btn btn-primary" href="#projects">View work samples</a>
          </div>
          <div class="hero-meta mono-label hero-animate">
            <span>{{ profile.status }}</span>
            <span class="sep"></span>
            <span>{{ profile.location }}</span>
            <span class="sep"></span>
            <a :href="`mailto:${profile.email}`">{{ profile.email }}</a>
          </div>
        </div>
      </div>
    </header>

    <!-- Section backgrounds alternate: 0 (base) / 1 (alt) / 0 / 1 / 0 / 1 -->
    <section id="services" class="section">
      <div class="wrap">
        <div class="section-head">
          <div class="mono-label" style="color: var(--accent)">01 — Services</div>
          <h2 class="display">Services offered</h2>
          <p class="section-note">Everything below is work I can start on Monday — inbox to automation.</p>
        </div>
        <div class="cap-grid">
          <article class="cap-card animate-on-scroll" v-for="c in services" :key="c.index">
            <div class="cap-top">
              <span class="cap-index mono-label">{{ c.index }}</span>
              <span class="cap-cat mono-label" :style="{ color: catColors[c.category] }">{{ c.category }}</span>
            </div>
            <h3>{{ c.name }}</h3>
            <p>{{ c.detail }}</p>
          </article>
        </div>
      </div>
    </section>

    <section id="experience" class="section section-alt">
      <div class="wrap">
        <div class="section-head">
          <div class="mono-label" style="color: var(--accent)">02 — Experience</div>
          <h2 class="display">Where I've been</h2>
          <p class="section-note">Roles that shaped how I build, collaborate, and deliver.</p>
        </div>
        <div class="exp-list">
          <article class="exp-item animate-on-scroll" v-for="e in experience" :key="e.role">
            <div class="exp-date mono-label">
              <span>{{ e.dateStart }}</span>
              <span class="exp-sep">to</span>
              <span>{{ e.dateEnd }}</span>
            </div>
            <div class="exp-body">
              <h3>{{ e.role }}</h3>
              <div class="exp-org mono-label">{{ e.org }}</div>
              <ul>
                <li v-for="b in e.bullets" :key="b">{{ b }}</li>
              </ul>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="projects" class="section">
      <div class="wrap">
        <div class="section-head">
          <div class="mono-label" style="color: var(--accent)">03 — Work samples</div>
          <h2 class="display">Featured projects</h2>
          <p class="section-note">A showcase of my work — from automation workflows to administrative systems.</p>
        </div>

        <div v-if="projects.length" class="project-showcase">
          <article class="project-hero animate-on-scroll" v-for="(p, idx) in projects" :key="p.title" :class="{ 'project-hero-alt': idx % 2 === 1 }">
            <div class="project-visual">
              <div class="project-image-wrapper" v-if="projectImages(p).length" @mouseenter="startAutoPlay(p)" @mouseleave="stopAutoPlay(p)">
                <div class="project-image-container" @click="openLightbox(p, projectImages(p)[galleryIndex[p.title] || 0])">
                  <img :key="projectImages(p)[galleryIndex[p.title] || 0]" :src="projectImages(p)[galleryIndex[p.title] || 0]" :alt="p.title" class="project-main-image" />
                  <button v-if="projectImages(p).length > 1" class="project-nav-arrow project-nav-prev" @click.stop="galleryGo(p, -1)" aria-label="Previous">
                    <svg viewBox="0 0 24 24" width="24" height="24" fill="currentColor"><path d="M15.41 7.41L14 6l-6 6 6 6 1.41-1.41L10.83 12l4.58-4.59z"/></svg>
                  </button>
                  <button v-if="projectImages(p).length > 1" class="project-nav-arrow project-nav-next" @click.stop="galleryGo(p, 1)" aria-label="Next">
                    <svg viewBox="0 0 24 24" width="24" height="24" fill="currentColor"><path d="M10 6L8.59 7.41 13.17 12l-4.58 4.59L10 18l6-6z"/></svg>
                  </button>
                  <div class="project-image-overlay">
                    <div class="overlay-content">
                      <svg viewBox="0 0 24 24" width="48" height="48" fill="white"><path d="M15.5 14h-.79l-.28-.27C15.41 12.59 16 11.11 16 9.5 16 5.91 13.09 3 9.5 3S3 5.91 3 9.5 5.91 16 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"/></svg>
                      <span class="overlay-text">View gallery</span>
                    </div>
                    <div class="autoplay-indicator" v-if="projectImages(p).length > 1">
                      <div class="autoplay-dots">
                        <span v-for="(img, i) in projectImages(p)" :key="i" class="autoplay-dot" :class="{ active: (galleryIndex[p.title] || 0) === i }"></span>
                      </div>
                    </div>
                  </div>
                </div>
                <div v-if="projectImages(p).length > 1" class="project-thumbs">
                  <button v-for="(img, i) in projectImages(p)" :key="i" class="project-thumb" :class="{ active: (galleryIndex[p.title] || 0) === i }" @click="setGalleryImage(p, i)">
                    <img :src="img" :alt="`${p.title} thumbnail ${i + 1}`" />
                  </button>
                </div>
              </div>
              <div class="project-visual-placeholder" v-else>
                <div class="placeholder-icon">
                  <svg viewBox="0 0 24 24" width="64" height="64" fill="currentColor"><path d="M21 19V5c0-1.1-.9-2-2-2H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2zM8.5 13.5l2.5 3.01L14.5 12l4.5 6H5l3.5-4.5z"/></svg>
                </div>
                <span class="mono-label">{{ p.type || 'Project' }}</span>
              </div>
            </div>
            <div class="project-content">
              <div class="project-badge mono-label">{{ p.type }}</div>
              <h3 class="project-title">{{ p.title }}</h3>
              <p class="project-description">{{ p.description }}</p>
              <div class="project-features" v-if="p.features && p.features.length">
                <div class="feature-item" v-for="f in p.features" :key="f">
                  <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/></svg>
                  <span>{{ f }}</span>
                </div>
              </div>
              <div class="project-tech" v-if="p.stack && p.stack.length">
                <span class="tech-tag" v-for="s in p.stack" :key="s">{{ s }}</span>
              </div>
              <div class="project-meta-footer">
                <span class="project-year mono-label">{{ p.year }}</span>
              </div>
            </div>
          </article>
        </div>

        <div v-else class="project-empty">
          <div class="project-empty-mark mono-label">Reserved</div>
          <h3 class="display">New builds are on the way.</h3>
          <p>This space is reserved for selected projects. Add entries to the <code>projects</code> array in <code>src/App.vue</code> to populate it.</p>
        </div>
      </div>
    </section>

    <section id="education" class="section section-alt">
      <div class="wrap">
        <div class="section-head">
          <div class="mono-label" style="color: var(--accent)">04 — Education</div>
          <h2 class="display">Credentials</h2>
        </div>
        <article class="edu-card animate-on-scroll">
          <div class="edu-main">
            <h3>{{ education.degree }}</h3>
            <div class="edu-org mono-label">{{ education.org }}</div>
            <p class="edu-thesis">{{ education.thesis }}</p>
          </div>
          <div class="edu-date mono-label">
            <span>{{ education.dateStart }}</span>
            <span class="to">to</span>
            <span>{{ education.dateEnd }}</span>
          </div>
        </article>
      </div>
    </section>

    <section id="trainings" class="section">
      <div class="wrap">
        <div class="section-head">
          <div class="mono-label" style="color: var(--accent)">05 — Trainings</div>
          <h2 class="display">Always learning</h2>
          <p class="section-note">Logged as attended, not claimed as expertise.</p>
        </div>
        <div class="train-list">
          <div class="train-item animate-on-scroll" v-for="t in trainings" :key="t.name">
            <span class="train-name">{{ t.name }}</span>
            <span class="train-meta mono-label">{{ t.org }} · {{ t.date }}</span>
          </div>
        </div>
      </div>
    </section>

    <section id="references" class="section section-alt">
      <div class="wrap">
        <div class="section-head">
          <div class="mono-label">06 — Testimonials &amp; references</div>
          <h2 class="display">Kind words &amp; people who can vouch</h2>
        </div>
        <div v-if="testimonials.length" class="ref-grid testi-grid">
          <article class="ref-card" v-for="t in testimonials" :key="t.name">
            <div class="ref-tag mono-label">“</div>
            <p class="quote">{{ t.quote }}</p>
            <h3>{{ t.name }}</h3>
            <div class="ref-role">{{ t.role }}</div>
          </article>
        </div>
        <div class="ref-grid">
          <article class="ref-card animate-on-scroll" v-for="r in references" :key="r.email">
            <div class="ref-tag mono-label">Ref.</div>
            <h3>{{ r.name }}</h3>
            <div class="ref-role">{{ r.role }}</div>
            <a class="ref-email mono-label" :href="`mailto:${r.email}`">{{ r.email }}</a>
          </article>
        </div>
      </div>
    </section>

    <footer id="contact">
      <div class="wrap footer-inner">
        <div class="mono-label">Contact</div>
        <h2 class="display">Let's work together.</h2>
        <p>
          Open to executive assistant, admin, data, and AI automation
          roles — fully remote, PH timezone. My web dev background means I can
          support the technical side too.
        </p>
        <div class="social-row">
          <a v-for="s in socials" :key="s.name" class="social-link" :href="s.url" :aria-label="s.name" target="_blank" rel="noopener noreferrer">
            <svg viewBox="0 0 24 24" width="17" height="17" fill="currentColor" aria-hidden="true"><path :d="s.path" /></svg>
          </a>
        </div>
        <div class="email-row">
          <a :href="`mailto:${profile.email}`" class="email-link">
            <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor" aria-hidden="true"><path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/></svg>
            <span>{{ profile.email }}</span>
          </a>
        </div>
      </div>

      <div class="wrap title-block">
        <div class="tb-cell" v-for="t in titleBlock" :key="t.k">
          <span class="tb-k mono-label">{{ t.k }}</span>
          <span class="tb-v">{{ t.v }}</span>
        </div>
      </div>
      <div class="wrap footer-bottom mono-label">
        <span>© {{ year }} {{ profile.name }}</span>
      </div>
    </footer>

    <div v-if="lightboxOpen" class="lightbox" @click="closeLightbox">
      <button class="lightbox-close" @click="closeLightbox" aria-label="Close">
        <svg viewBox="0 0 24 24" width="24" height="24" fill="currentColor"><path d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"/></svg>
      </button>
      <div class="lightbox-content" @click.stop>
        <img :src="lightboxImage" :alt="lightboxProject?.title" />
        <button class="lightbox-arrow lightbox-prev" @click="lightboxGo(-1)" aria-label="Previous">
          <svg viewBox="0 0 24 24" width="28" height="28" fill="currentColor"><path d="M15.41 7.41L14 6l-6 6 6 6 1.41-1.41L10.83 12l4.58-4.59z"/></svg>
        </button>
        <button class="lightbox-arrow lightbox-next" @click="lightboxGo(1)" aria-label="Next">
          <svg viewBox="0 0 24 24" width="28" height="28" fill="currentColor"><path d="M10 6L8.59 7.41 13.17 12l-4.58 4.59L10 18l6-6z"/></svg>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* ---- nav ---- */
nav {
  position: sticky;
  top: 0;
  z-index: 50;
  backdrop-filter: blur(20px);
  background: rgba(255, 255, 255, 0.8);
  border-bottom: 1px solid var(--line);
  transition: background var(--transition-base), box-shadow var(--transition-base);
}

[data-theme="dark"] nav {
  background: rgba(15, 14, 12, 0.8);
}

nav.scrolled {
  background: rgba(255, 255, 255, 0.95);
  box-shadow: var(--shadow);
}

[data-theme="dark"] nav.scrolled {
  background: rgba(15, 14, 12, 0.95);
}
.nav-row {
  height: 68px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}
.brand {
  font-family: 'Inter', system-ui, sans-serif;
  font-size: 22px;
  font-weight: 600;
  color: var(--ink);
  letter-spacing: -0.01em;
  transition: color var(--transition-fast);
}
.brand:hover { color: var(--accent); }
.brand-dot { color: var(--accent); }
.links { display: flex; gap: 28px; }
.links a {
  font-size: 14px;
  color: var(--ink-soft);
  position: relative;
  padding-bottom: 2px;
}
.links a::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--accent);
  transition: width var(--transition-base);
}
.links a:hover { color: var(--accent); }
.links a:hover::after { width: 100%; }
.nav-cta {
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--ink);
  border: 1px solid var(--line-strong);
  padding: 9px 16px;
  border-radius: 8px;
  transition: all var(--transition-base);
}

.nav-cta:hover {
  background: var(--ink);
  color: var(--bg);
  border-color: var(--ink);
  transform: translateY(-1px);
  box-shadow: var(--shadow);
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

@media (max-width: 480px) {
  .nav-actions {
    gap: 8px;
  }
}

.theme-toggle {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--line-strong);
  background: var(--card);
  color: var(--ink);
  border-radius: 8px;
  cursor: pointer;
  transition: all var(--transition-base);
}

.theme-toggle:hover {
  background: var(--accent);
  color: #fff;
  border-color: var(--accent);
  transform: translateY(-1px);
  box-shadow: var(--shadow);
}

@media (max-width: 820px) {
  .links { display: none; }
  .nav-cta { display: none; }
  .theme-toggle { display: flex; }
}

@media (max-width: 480px) {
  .nav-row {
    height: 60px;
    padding: 0 16px;
  }
  .brand {
    font-size: 18px;
  }
  .theme-toggle {
    width: 36px;
    height: 36px;
  }
  .theme-toggle svg {
    width: 18px;
    height: 18px;
  }
}

/* ---- buttons ---- */
.btn {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  letter-spacing: 0.02em;
  padding: 13px 22px;
  border: 1px solid transparent;
  display: inline-block;
  transition: all var(--transition-base);
}
.btn-lg {
  font-size: 14px;
  padding: 16px 32px;
}
.btn-primary {
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  color: #fff;
  box-shadow: 0 4px 20px rgba(255, 107, 107, 0.3);
  border-radius: 12px;
}

.btn-primary:hover {
  background: linear-gradient(135deg, var(--accent-dark), var(--accent));
  transform: translateY(-2px);
  box-shadow: 0 8px 32px rgba(255, 107, 107, 0.4);
}
.btn-primary:active { transform: translateY(0); }
.btn-ghost {
  color: var(--ink);
  border-color: var(--line-strong);
}
.btn-ghost:hover {
  border-color: var(--ink);
  transform: translateY(-1px);
  box-shadow: var(--shadow);
}
.btn-light { background: var(--bg); color: var(--ink); }
.btn-outline-light { color: var(--bg); border-color: rgba(255, 255, 255, 0.3); }

[data-theme="dark"] .btn-outline-light { color: var(--ink); border-color: rgba(0, 0, 0, 0.3); }
.btn-outline-light:hover {
  border-color: var(--bg);
  transform: translateY(-1px);
}

/* ---- hero ---- */
.hero {
  padding: 120px 0 100px;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, var(--bg) 0%, var(--bg-2) 100%);
  border-bottom: 1px solid var(--line);
}
.hero::before {
  content: '';
  position: absolute;
  top: -100px;
  right: -80px;
  width: 500px;
  height: 500px;
  background: radial-gradient(closest-side, rgba(255, 107, 107, 0.15), rgba(255, 167, 38, 0.08) 55%, transparent);
  pointer-events: none;
  animation: float 8s ease-in-out infinite;
}

[data-theme="dark"] .hero::before {
  background: radial-gradient(closest-side, rgba(245, 158, 11, 0.2), rgba(245, 158, 11, 0.1) 55%, transparent);
}

.hero::after {
  content: '';
  position: absolute;
  bottom: -120px;
  left: -100px;
  width: 400px;
  height: 400px;
  background: radial-gradient(closest-side, rgba(255, 167, 38, 0.12), transparent);
  pointer-events: none;
  animation: float 10s ease-in-out infinite reverse;
}

[data-theme="dark"] .hero::after {
  background: radial-gradient(closest-side, rgba(245, 158, 11, 0.15), transparent);
}
@keyframes float {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(20px, -20px); }
}
.hero-copy {
  max-width: 720px;
  animation: fadeInUp 0.8s ease-out;
}
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: var(--accent);
  margin-bottom: 22px;
  padding: 8px 16px;
  background: rgba(255, 107, 107, 0.1);
  border: 1px solid rgba(255, 107, 107, 0.2);
  border-radius: 20px;
  transition: all var(--transition-base);
}
.eyebrow:hover {
  background: rgba(255, 107, 107, 0.15);
  border-color: rgba(255, 107, 107, 0.3);
  transform: translateY(-1px);
}
.display {
  font-family: 'Inter', system-ui, sans-serif;
  font-weight: 700;
  font-size: clamp(44px, 7vw, 76px);
  line-height: 1.1;
  letter-spacing: -0.02em;
  color: var(--ink);
  margin: 0;
  background: linear-gradient(135deg, var(--ink) 0%, #2d3748 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.display em {
  font-style: italic;
  display: inline-block;
  padding-right: 0.06em;
  color: var(--accent);
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
h1.display { margin-bottom: 18px; line-height: 1.1; }
.hero-role {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--ink-soft);
  margin: 0 0 20px;
}
.hero-sub {
  max-width: 58ch;
  font-size: 17px;
  line-height: 1.75;
  color: var(--ink-soft);
  margin: 0 0 36px;
}
.hero-actions { display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 28px; }

@media (max-width: 480px) {
  .hero-actions {
    flex-direction: column;
    gap: 12px;
  }
  .hero-actions .btn {
    width: 100%;
    text-align: center;
  }
  .hero-meta {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }
  .hero-meta .sep {
    display: none;
  }
}
.hero-meta {
  display: flex;
  align-items: center;
  gap: 14px;
  flex-wrap: wrap;
  color: var(--muted);
  font-size: 11px;
}
.hero-meta .sep { width: 4px; height: 4px; border-radius: 50%; background: var(--line-strong); }
.hero-meta a:hover { color: var(--accent); }


.stack-strip {
  margin-top: 56px;
  padding-top: 24px;
  border-top: 1px solid var(--line);
  display: flex;
  align-items: center;
  gap: 18px;
  flex-wrap: wrap;
}
.strip-label { color: var(--muted); }
.chips { display: flex; flex-wrap: wrap; gap: 8px; }
.chip {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11.5px;
  letter-spacing: 0.04em;
  color: var(--ink-soft);
  border: 1px solid var(--line-strong);
  padding: 7px 13px;
  background: var(--card);
}
.chip-sm { font-size: 11px; padding: 5px 10px; }

/* ---- sections ---- */
.section {
  padding: 80px 0;
  position: relative;
  overflow: hidden;
  background: var(--bg);
}

@media (max-width: 600px) {
  .section {
    padding: 60px 0;
  }
}

.section::before {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 300px;
  height: 300px;
  background: radial-gradient(closest-side, rgba(255, 107, 107, 0.04), transparent);
  pointer-events: none;
}

[data-theme="dark"] .section::before {
  background: radial-gradient(closest-side, rgba(245, 158, 11, 0.03), transparent);
}

.section-alt {
  background: var(--bg-2);
  background-image:
    radial-gradient(circle at 10% 90%, rgba(255, 167, 38, 0.04) 0%, transparent 40%);
  background-size: 100% 100%;
}

[data-theme="dark"] .section-alt {
  background-image:
    radial-gradient(circle at 10% 90%, rgba(245, 158, 11, 0.03) 0%, transparent 40%);
}
.section-head { margin-bottom: 40px; max-width: 640px; animation: fadeInUp 0.6s ease-out; }

@media (max-width: 600px) {
  .section-head {
    margin-bottom: 32px;
  }
}

.section-head .mono-label {
  color: var(--ink);
  display: inline-block;
  margin-bottom: 14px;
  padding: 6px 14px;
  background: rgba(0, 0, 0, 0.03);
  border-radius: 6px;
  letter-spacing: 0.16em;
}

[data-theme="dark"] .section-head .mono-label {
  background: rgba(244, 239, 230, 0.05);
}

.section-head h2 {
  margin: 0 0 12px;
  font-size: clamp(30px, 4vw, 44px);
}

.section-note {
  margin: 0;
  color: var(--ink-soft);
  font-size: 15px;
  line-height: 1.7;
}

/* ---- capabilities ---- */
#services::before {
  content: '';
  position: absolute;
  top: -50px;
  left: -50px;
  width: 400px;
  height: 400px;
  background: radial-gradient(closest-side, rgba(255, 107, 107, 0.06), transparent);
  pointer-events: none;
}

[data-theme="dark"] #services::before {
  background: radial-gradient(closest-side, rgba(245, 158, 11, 0.05), transparent);
}
.cap-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}
@media (max-width: 900px) { .cap-grid { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 600px) { .cap-grid { grid-template-columns: 1fr; } }
.cap-card {
  background: var(--card);
  padding: 32px;
  border-radius: 20px;
  border: 1px solid var(--line);
  box-shadow: var(--shadow);
  transition: all var(--transition-base);
  position: relative;
  overflow: hidden;
}

.cap-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-lg);
  border-color: var(--accent);
}

.cap-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, var(--accent), var(--accent-2));
  transform: scaleX(0);
  transform-origin: left;
  transition: transform var(--transition-base);
}

.cap-card:hover::before {
  transform: scaleX(1);
}
.cap-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 18px;
}
.cap-index { color: var(--muted); }
.cap-cat {
  color: var(--accent);
  padding: 4px 10px;
  background: rgba(255, 107, 107, 0.1);
  border-radius: 6px;
  font-size: 10px;
}
.cap-card h3 {
  margin: 0 0 8px;
  font-family: 'Inter', system-ui, sans-serif;
  font-weight: 500;
  font-size: 19px;
  color: var(--ink);
  transition: color var(--transition-fast);
}
.cap-card:hover h3 { color: var(--accent); }
.cap-card p { margin: 0; font-size: 13.5px; color: var(--ink-soft); line-height: 1.6; }

/* ---- experience ---- */
#experience::before {
  content: '';
  position: absolute;
  bottom: -80px;
  right: -80px;
  width: 300px;
  height: 300px;
  background: radial-gradient(closest-side, rgba(255, 167, 38, 0.06), transparent);
  pointer-events: none;
}

[data-theme="dark"] #experience::before {
  background: radial-gradient(closest-side, rgba(245, 158, 11, 0.05), transparent);
}

.exp-item {
  display: grid;
  grid-template-columns: 150px 1fr;
  gap: 32px;
  padding: 32px;
  border-top: 1px solid var(--line);
  border-radius: 16px;
  background: var(--card);
  box-shadow: var(--shadow);
  transition: all var(--transition-base);
}

@media (max-width: 600px) {
  .exp-item {
    padding: 20px;
    gap: 16px;
  }
}

.exp-item:hover {
  transform: translateX(8px);
  box-shadow: var(--shadow-lg);
  border-color: var(--accent);
}

.exp-item:last-child { border-bottom: 1px solid var(--line); }

@media (max-width: 700px) { .exp-item { grid-template-columns: 1fr; gap: 12px; } }
.exp-date {
  color: var(--accent);
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding-top: 4px;
}
.exp-date .exp-sep { color: var(--muted); font-size: 10px; text-transform: none; letter-spacing: 0; }
.exp-body h3 {
  margin: 0 0 6px;
  font-family: 'Inter', system-ui, sans-serif;
  font-weight: 500;
  font-size: 22px;
  color: var(--ink);
  transition: color var(--transition-fast);
}
.exp-item:hover .exp-body h3 { color: var(--accent); }
.exp-org { color: var(--muted); margin-bottom: 14px; font-size: 11px; }
.exp-body ul { margin: 0; padding-left: 18px; color: var(--ink-soft); font-size: 14.5px; line-height: 1.8; }
.exp-body li { margin-bottom: 4px; }

/* ---- projects ---- */
#projects::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 450px;
  height: 450px;
  background: radial-gradient(closest-side, rgba(255, 107, 107, 0.05), transparent);
  pointer-events: none;
}

[data-theme="dark"] #projects::before {
  background: radial-gradient(closest-side, rgba(245, 158, 11, 0.04), transparent);
}
.project-showcase {
  display: flex;
  flex-direction: column;
  gap: 60px;
}

@media (max-width: 600px) {
  .project-showcase {
    gap: 40px;
  }
}

.project-hero {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 48px;
  align-items: center;
  position: relative;
}

@media (max-width: 900px) {
  .project-hero {
    grid-template-columns: 1fr;
    gap: 32px;
  }
}

.project-hero-alt {
  direction: rtl;
}

.project-hero-alt .project-content {
  direction: ltr;
}
.project-visual {
  position: relative;
}
.project-image-wrapper {
  position: relative;
}
.project-image-container {
  position: relative;
  border-radius: 24px;
  overflow: hidden;
  background: linear-gradient(135deg, #1a1a1a 0%, #2d3748 100%);
  box-shadow: var(--shadow-xl);
  transition: all var(--transition-base);
  cursor: pointer;
  border: 1px solid var(--line);
}

[data-theme="dark"] .project-image-container {
  background: linear-gradient(135deg, #0f0e0c 0%, #1a1917 100%);
}

.project-image-container:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 24px 60px rgba(255, 107, 107, 0.2);
  border-color: var(--accent);
}

.project-image-container::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(255, 107, 107, 0.1) 0%, rgba(255, 167, 38, 0.1) 100%);
  opacity: 0;
  transition: opacity 0.5s ease;
  z-index: 1;
  pointer-events: none;
}

.project-image-container:hover::before {
  opacity: 1;
}
.project-main-image {
  width: 100%;
  height: auto;
  display: block;
  aspect-ratio: 16 / 10;
  object-fit: cover;
  transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  animation: fadeIn 0.5s ease;
}
.project-image-container:hover .project-main-image {
  transform: scale(1.05);
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: scale(1.05);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}
.project-image-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.8) 0%, transparent 60%);
  display: flex;
  align-items: flex-end;
  justify-content: center;
  padding: 32px;
  opacity: 0;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  transform: translateY(20px);
}
.project-image-container:hover .project-image-overlay {
  opacity: 1;
  transform: translateY(0);
}
.project-nav-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 2;
  transition: all var(--transition-base);
  opacity: 0;
}
.project-image-container:hover .project-nav-arrow {
  opacity: 1;
}
.project-nav-arrow:hover {
  background: rgba(0, 0, 0, 0.8);
  transform: translateY(-50%) scale(1.1);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
}
.project-nav-prev { left: 16px; }
.project-nav-next { right: 16px; }
.overlay-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  color: white;
}
.autoplay-indicator {
  position: absolute;
  bottom: 16px;
  left: 50%;
  transform: translateX(-50%);
}
.autoplay-dots {
  display: flex;
  gap: 8px;
}
.autoplay-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.3);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}
.autoplay-dot.active {
  background: white;
  width: 24px;
  border-radius: 4px;
  box-shadow: 0 0 12px rgba(255, 255, 255, 0.6);
}
.overlay-text {
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}
.project-thumbs {
  display: flex;
  gap: 12px;
  margin-top: 16px;
  justify-content: center;
}
.project-thumb {
  width: 80px;
  height: 50px;
  border-radius: 8px;
  overflow: hidden;
  border: 2px solid transparent;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  background: var(--bg-2);
  opacity: 0.6;
}
.project-thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}
.project-thumb:hover {
  border-color: var(--accent);
  transform: translateY(-4px) scale(1.05);
  opacity: 1;
}
.project-thumb:hover img {
  transform: scale(1.1);
}
.project-thumb.active {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(255, 107, 107, 0.2);
  opacity: 1;
  transform: translateY(-2px);
}

[data-theme="dark"] .project-thumb.active {
  box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.2);
}
.project-visual-placeholder {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
  padding: 80px 40px;
  background: linear-gradient(135deg, var(--bg-2) 0%, var(--bg) 100%);
  border-radius: 24px;
  border: 2px dashed var(--line-strong);
}
.placeholder-icon {
  color: var(--muted);
  opacity: 0.5;
}
.project-visual-placeholder .mono-label {
  color: var(--muted);
  font-size: 12px;
}
.project-content {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.project-badge {
  display: inline-block;
  padding: 8px 16px;
  background: linear-gradient(135deg, rgba(255, 107, 107, 0.1), rgba(255, 167, 38, 0.08));
  color: var(--accent);
  border: 1px solid rgba(255, 107, 107, 0.2);
  border-radius: 20px;
  font-size: 11px;
  letter-spacing: 0.12em;
  width: fit-content;
  font-weight: 600;
}
.project-title {
  font-family: 'Inter', system-ui, sans-serif;
  font-weight: 700;
  font-size: clamp(28px, 4vw, 42px);
  color: var(--ink);
  margin: 0;
  line-height: 1.2;
  background: linear-gradient(135deg, var(--ink) 0%, #2d3748 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.project-description {
  font-size: 16px;
  line-height: 1.8;
  color: var(--ink-soft);
  margin: 0;
}
.project-features {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.feature-item {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 14px;
  color: var(--ink-soft);
}
.feature-item svg {
  color: var(--accent);
  flex-shrink: 0;
}
.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}
.tech-tag {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  letter-spacing: 0.06em;
  color: var(--ink-soft);
  padding: 8px 14px;
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 8px;
  transition: all var(--transition-fast);
}
.tech-tag:hover {
  border-color: var(--accent);
  color: var(--accent);
  transform: translateY(-2px);
}
.project-meta-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 24px;
  border-top: 1px solid var(--line);
  margin-top: 8px;
}
.project-year {
  color: var(--muted);
  font-size: 12px;
}
.project-action {
  font-size: 13px;
  padding: 12px 24px;
}

/* ---- lightbox ---- */
.lightbox {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.9);
  backdrop-filter: blur(8px);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px;
}
.lightbox-close {
  position: absolute;
  top: 24px;
  right: 24px;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all var(--transition-base);
}
.lightbox-close:hover { background: rgba(255, 255, 255, 0.2); }

[data-theme="dark"] .lightbox-close:hover { background: rgba(0, 0, 0, 0.3); }

.lightbox-content {
  position: relative;
  max-width: 90vw;
  max-height: 85vh;
}
.lightbox-content img {
  max-width: 100%;
  max-height: 85vh;
  object-fit: contain;
  border-radius: 12px;
  box-shadow: 0 32px 80px rgba(0, 0, 0, 0.6);
}
.lightbox-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all var(--transition-base);
}
.lightbox-arrow:hover { background: rgba(255, 255, 255, 0.2); }

[data-theme="dark"] .lightbox-arrow:hover { background: rgba(0, 0, 0, 0.3); }

.lightbox-prev { left: -70px; }
.lightbox-next { right: -70px; }
@media (max-width: 900px) {
  .lightbox { padding: 20px; }
  .lightbox-close { top: 16px; right: 16px; width: 40px; height: 40px; }
  .lightbox-prev { left: -50px; }
  .lightbox-next { right: -50px; }
  .lightbox-arrow { width: 44px; height: 44px; }
}

.project-media-empty {
  display: flex;
  align-items: center;
  justify-content: center;
  border-bottom: 1px solid var(--line);
  background: linear-gradient(135deg, var(--bg-2) 0%, var(--bg) 100%);
}

.project-media-empty .mono-label { color: var(--muted); }
.project-body {
  padding: 24px;
  background: var(--card);
  border-radius: 0 0 20px 20px;
  border: 1px solid var(--line);
  border-top: none;
}

.project-meta {
  display: flex;
  justify-content: space-between;
  color: var(--muted);
  margin-bottom: 12px;
  font-size: 11px;
}
.project-body h3 {
  margin: 0 0 10px;
  font-family: 'Inter', system-ui, sans-serif;
  font-weight: 500;
  font-size: 22px;
  color: var(--ink);
  transition: color var(--transition-fast);
}

.project-empty {
  background: var(--card);
  padding: 64px 32px;
  text-align: center;
  border-radius: 20px;
  border: 1px solid var(--line);
}
.project-empty-mark { color: var(--accent); margin-bottom: 16px; }
.project-empty h3 { margin: 0 0 12px; font-size: clamp(26px, 3.5vw, 36px); }
.project-empty p { margin: 0 auto; max-width: 46ch; color: var(--ink-soft); font-size: 14.5px; line-height: 1.7; }
.project-empty code {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.9em;
  background: var(--bg-2);
  padding: 2px 6px;
  border: 1px solid var(--line);
}

/* ---- education ---- */
#education::before {
  content: '';
  position: absolute;
  top: -60px;
  right: 20%;
  width: 400px;
  height: 400px;
  background: radial-gradient(closest-side, rgba(255, 107, 107, 0.06), transparent);
  pointer-events: none;
}

[data-theme="dark"] #education::before {
  background: radial-gradient(closest-side, rgba(245, 158, 11, 0.05), transparent);
}

.edu-card {
  background: var(--card);
  padding: 40px;
  border-radius: 20px;
  border: 1px solid var(--line);
  box-shadow: var(--shadow);
  display: flex;
  justify-content: space-between;
  gap: 32px;
  flex-wrap: wrap;
  transition: all var(--transition-base);
}

@media (max-width: 600px) {
  .edu-card {
    padding: 24px;
    flex-direction: column;
    gap: 20px;
  }
  .edu-date {
    text-align: left;
    white-space: normal;
  }
}

.edu-card:hover {
  box-shadow: var(--shadow-lg);
  transform: translateY(-6px);
  border-color: var(--accent);
}

.edu-main { max-width: 640px; }

.edu-main h3 {
  margin: 0 0 8px;
  font-family: 'Inter', system-ui, sans-serif;
  font-weight: 700;
  font-size: 24px;
  color: var(--ink);
  transition: color var(--transition-fast);
  line-height: 1.3;
}

.edu-card:hover .edu-main h3 { color: var(--accent); }
.edu-org { color: var(--muted); margin-bottom: 16px; font-size: 12px; }
.edu-thesis { margin: 0; font-size: 14px; line-height: 1.75; color: var(--ink-soft); }
.edu-date {
  color: var(--accent);
  display: flex;
  flex-direction: column;
  gap: 2px;
  white-space: nowrap;
  padding-top: 4px;
}

.edu-date .to { color: var(--muted); font-size: 10px; text-transform: none; letter-spacing: 0; }

/* ---- trainings ---- */
#trainings::before {
  content: '';
  position: absolute;
  bottom: -60px;
  left: 10%;
  width: 350px;
  height: 350px;
  background: radial-gradient(closest-side, rgba(255, 167, 38, 0.06), transparent);
  pointer-events: none;
}

[data-theme="dark"] #trainings::before {
  background: radial-gradient(closest-side, rgba(245, 158, 11, 0.05), transparent);
}

.train-list {
  display: grid;
  grid-template-columns: 1fr 1fr;
  column-gap: 48px;
}

@media (max-width: 700px) { .train-list { grid-template-columns: 1fr; } }

.train-item {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 24px;
  border-top: 1px solid var(--line);
  border-radius: 12px;
  background: var(--card);
  box-shadow: var(--shadow);
  transition: all var(--transition-base);
}

.train-item:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
  border-color: var(--accent);
}

.train-name {
  font-size: 14.5px;
  font-weight: 600;
  color: var(--ink);
  line-height: 1.5;
  transition: color var(--transition-fast);
}

.train-item:hover .train-name { color: var(--accent); }
.train-meta { color: var(--muted); font-size: 11px; }

/* ---- references ---- */
#references::before {
  content: '';
  position: absolute;
  top: 30%;
  right: -60px;
  width: 380px;
  height: 380px;
  background: radial-gradient(closest-side, rgba(255, 167, 38, 0.06), transparent);
  pointer-events: none;
}

[data-theme="dark"] #references::before {
  background: radial-gradient(closest-side, rgba(245, 158, 11, 0.05), transparent);
}

.ref-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
@media (max-width: 820px) { .ref-grid { grid-template-columns: 1fr; } }

.ref-card {
  background: var(--card);
  padding: 32px;
  border-radius: 20px;
  border: 1px solid var(--line);
  box-shadow: var(--shadow);
  transition: all var(--transition-base);
}

.ref-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
  border-color: var(--accent);
}

.ref-tag { color: var(--accent); margin-bottom: 14px; font-size: 24px; }

.ref-card h3 {
  margin: 0 0 4px;
  font-family: 'Inter', system-ui, sans-serif;
  font-weight: 700;
  font-size: 17px;
  color: var(--ink);
  transition: color var(--transition-fast);
}

.ref-card:hover h3 { color: var(--accent); }
.ref-role { font-size: 13px; color: var(--ink-soft); margin-bottom: 12px; }
.ref-email { color: var(--muted); }
.ref-email:hover { color: var(--accent); }

.quote {
  margin: 0 0 14px;
  font-size: 14px;
  line-height: 1.7;
  color: var(--ink-soft);
  font-style: italic;
}

.testi-grid { margin-bottom: 24px; }

.social-row { display: flex; justify-content: center; gap: 16px; margin-top: 32px; }
.social-link {
  width: 48px;
  height: 48px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #f8f9fa;
  border-radius: 50%;
  transition: all var(--transition-base);
}

.social-link:hover {
  background: var(--accent);
  color: #fff;
  border-color: var(--accent);
  transform: translateY(-4px) scale(1.05);
  box-shadow: 0 8px 24px rgba(255, 107, 107, 0.3);
}

.email-row {
  margin-top: 24px;
  display: flex;
  justify-content: center;
}

.email-link {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: #f8f9fa;
  text-decoration: none;
  font-size: 15px;
  font-weight: 600;
  font-family: 'JetBrains Mono', monospace;
  user-select: text;
  -webkit-user-select: text;
  padding: 14px 28px;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  transition: all var(--transition-base);
  box-shadow: var(--shadow);
}

.email-link:hover {
  color: var(--accent);
  border-color: var(--accent);
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
  background: rgba(255, 255, 255, 0.15);
}

/* ---- footer ---- */
footer {
  background: #1a1a1a;
  color: #f8f9fa;
  padding: 80px 0 0;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

@media (max-width: 600px) {
  footer {
    padding: 60px 0 0;
  }
}

.footer-inner { text-align: center; padding-bottom: 60px; }

@media (max-width: 600px) {
  .footer-inner {
    padding-bottom: 40px;
  }
}

.footer-inner .mono-label { color: var(--accent); display: block; margin-bottom: 16px; }

.footer-inner h2 {
  margin: 0 0 18px;
  font-size: clamp(34px, 5.4vw, 56px);
  line-height: 1.35;
  display: inline-block;
  padding-right: 0.06em;
  padding-bottom: 0.04em;
  background: linear-gradient(135deg, var(--accent), var(--accent-2));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: transparent;
}

.footer-inner p { max-width: 46ch; margin: 0 auto 32px; color: rgba(248, 249, 250, 0.7); font-size: 15px; line-height: 1.7; }
.footer-actions { display: flex; justify-content: center; gap: 12px; flex-wrap: wrap; }

.title-block {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

@media (max-width: 700px) { .title-block { grid-template-columns: repeat(2, 1fr); } }

@media (max-width: 480px) { .title-block { grid-template-columns: 1fr; } }

.tb-cell {
  border-right: 1px solid rgba(255, 255, 255, 0.1);
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

@media (max-width: 480px) {
  .tb-cell {
    padding: 16px;
  }
}

.tb-cell:last-child { border-right: none; }
.tb-k { color: rgba(248, 249, 250, 0.5); }
.tb-v { font-family: 'JetBrains Mono', monospace; font-size: 12.5px; color: #f8f9fa; }
.footer-bottom {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  padding: 20px 0 28px;
  color: rgba(248, 249, 250, 0.5);
}

@media (max-width: 600px) {
  .footer-bottom {
    flex-direction: column;
    align-items: center;
    text-align: center;
    gap: 8px;
  }
}
</style>