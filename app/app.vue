<script setup>
const profileImage = '/profile-pic.svg'

const appHighlights = [
  { title: 'UI Flow', detail: 'Clean components' },
  { title: 'Live Apps', detail: 'Fast & fluid' },
  { title: 'Anime Mood', detail: 'Neon glow' }
]

const skills = [
  'HTML5',
  'CSS3',
  'JavaScript',
  'Vue / Nuxt',
  'Responsive UI',
  'Accessibility'
]

const projects = [
  {
    title: 'Studio Dashboard',
    description: 'A polished admin experience for managing campaigns and launch metrics.',
    tags: ['Nuxt', 'Charts', 'UI'],
    demo: 'https://example.com',
    code: 'https://github.com/'
  },
  {
    title: 'Focus Notes',
    description: 'A distraction-light note app focused on speed, readability, and focus.',
    tags: ['Vue', 'Local Storage', 'CSS'],
    demo: 'https://example.com',
    code: 'https://github.com/'
  },
  {
    title: 'Pixel Commerce',
    description: 'A modern storefront concept with a crisp product flow and smooth interactions.',
    tags: ['HTML', 'JavaScript', 'Design'],
    demo: 'https://example.com',
    code: 'https://github.com/'
  }
]

const form = reactive({
  name: '',
  email: '',
  message: ''
})

const showScrollTop = ref(false)
const formMessage = ref('')

const onScroll = () => {
  showScrollTop.value = window.scrollY > 600
}

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const handleSubmit = () => {
  if (!form.name || !form.email || !form.message) {
    formMessage.value = 'Please complete all fields before sending your message.'
    return
  }

  formMessage.value = 'Thanks for reaching out. I will get back to you soon.'
  form.name = ''
  form.email = ''
  form.message = ''
}

onMounted(() => {
  onScroll()
  window.addEventListener('scroll', onScroll)
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
})

useHead({
  title: 'Agbay | Frontend Portfolio',
  meta: [
    { name: 'description', content: 'Personal portfolio for an IT student focused on frontend development.' }
  ]
})
</script>

<template>
  <div class="page-shell">
    <header class="topbar">
      <a class="brand" href="#intro">AGBAY</a>
      <nav class="nav-links" aria-label="Main navigation">
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section id="intro" class="hero section-card">
        <div class="hero-copy">
          <p class="eyebrow">IT Student • Frontend Developer</p>
          <h1>I create thoughtful digital experiences with a fresh anime-inspired edge.</h1>
          <p class="hero-text">
            I blend clean UI, modern code, and interactive visuals to build web experiences that feel polished, lively, and memorable.
          </p>
          <div class="hero-actions">
            <a class="button primary" href="#projects">View my work</a>
            <a class="button secondary" href="#contact">Let’s connect</a>
          </div>
        </div>

        <div class="hero-visual" aria-hidden="true">
          <div class="profile-card">
            <img :src="profileImage" alt="Profile portrait" />
            <div class="profile-badge">Creative Dev</div>
          </div>

          <div class="mini-apps">
            <div v-for="item in appHighlights" :key="item.title" class="mini-app-card">
              <span class="mini-app-dot" />
              <div>
                <strong>{{ item.title }}</strong>
                <p>{{ item.detail }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="about" class="about section-card">
        <div>
          <p class="eyebrow">About me</p>
          <h2>Building a strong foundation in technology and design.</h2>
        </div>
        <p>
          I am an IT student with a growing focus on frontend development, user experience, and clean interfaces. My journey has been shaped by curiosity, hands-on projects, and a constant drive to learn modern web tools that make products feel polished and intuitive.
        </p>
        <p>
          I am currently expanding my knowledge in web development, UI systems, and responsive design while building practical projects that solve real problems with simplicity.
        </p>
      </section>

      <section id="skills" class="section-card">
        <p class="eyebrow">Core skills</p>
        <h2>Tools and technologies I work with.</h2>
        <div class="skills-grid">
          <div v-for="skill in skills" :key="skill" class="skill-pill">{{ skill }}</div>
        </div>
      </section>

      <section id="projects" class="section-card">
        <div class="section-heading">
          <div>
            <p class="eyebrow">Selected work</p>
            <h2>Projects that reflect my growing design and development skills.</h2>
          </div>
        </div>

        <div class="projects-grid">
          <article v-for="project in projects" :key="project.title" class="project-card">
            <div class="project-visual">
              <span>Preview</span>
            </div>
            <div class="project-content">
              <h3>{{ project.title }}</h3>
              <p>{{ project.description }}</p>
              <div class="tag-list">
                <span v-for="tag in project.tags" :key="tag" class="tag">{{ tag }}</span>
              </div>
              <div class="project-actions">
                <a class="button secondary" :href="project.demo" target="_blank" rel="noreferrer">Live Demo</a>
                <a class="button ghost" :href="project.code" target="_blank" rel="noreferrer">GitHub Code</a>
              </div>
            </div>
          </article>
        </div>
      </section>

      <section id="contact" class="section-card contact-card">
        <div>
          <p class="eyebrow">Contact</p>
          <h2>Let’s build something meaningful together.</h2>
          <p class="contact-copy">Whether you are looking for a collaborative project or just want to connect, I would love to hear from you.</p>
        </div>

        <form class="contact-form" @submit.prevent="handleSubmit">
          <label>
            Name
            <input v-model="form.name" type="text" placeholder="Your name" />
          </label>
          <label>
            Email
            <input v-model="form.email" type="email" placeholder="you@example.com" />
          </label>
          <label>
            Message
            <textarea v-model="form.message" rows="5" placeholder="Tell me about your idea" />
          </label>
          <button class="button primary" type="submit">Send message</button>
          <p v-if="formMessage" class="form-message">{{ formMessage }}</p>
        </form>
      </section>
    </main>

    <button v-if="showScrollTop" class="back-top" type="button" @click="scrollToTop" aria-label="Back to top">↑</button>
  </div>
</template>

<style scoped>
:global(body) {
  margin: 0;
  font-family: Inter, 'Segoe UI', Roboto, sans-serif;
  background: #06080b;
  color: #f5f7fa;
}

:global(html) {
  scroll-behavior: smooth;
}

* {
  box-sizing: border-box;
}

.page-shell {
  min-height: 100vh;
  background:
    radial-gradient(circle at top left, rgba(255, 196, 0, 0.15), transparent 22%),
    #06080b;
}

.topbar {
  position: sticky;
  top: 0;
  z-index: 20;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  background: rgba(6, 8, 11, 0.9);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.brand {
  color: #ffffff;
  font-weight: 700;
  letter-spacing: 0.24em;
  text-decoration: none;
}

.nav-links {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.nav-links a {
  color: #cfd8e3;
  text-decoration: none;
  font-size: 0.95rem;
  transition: color 0.2s ease;
}

.nav-links a:hover,
.nav-links a:focus-visible {
  color: #4da3ff;
}

main {
  width: min(1120px, calc(100% - 2rem));
  margin: 0 auto;
  padding: 1.2rem 0 4rem;
}

.section-card {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 24px;
  padding: 2rem;
  margin-bottom: 1.2rem;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.25);
}

.hero {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 2rem;
  align-items: center;
  padding: 3rem 2rem;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
  margin-top: 1.2rem;
}

.eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.24em;
  font-size: 0.8rem;
  color: #ffd84d;
  margin-bottom: 0.7rem;
}

h1,
h2,
h3 {
  margin: 0 0 0.7rem;
  line-height: 1.1;
}

h1 {
  font-size: clamp(2rem, 3.4vw, 3.3rem);
}

h2 {
  font-size: clamp(1.5rem, 2.2vw, 2rem);
}

.hero-text,
.about p,
.contact-copy,
.project-content p {
  color: #b2becd;
  line-height: 1.7;
  font-size: 1rem;
}

.button {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  padding: 0.8rem 1.1rem;
  border-radius: 999px;
  text-decoration: none;
  font-weight: 600;
  transition: transform 0.2s ease, background 0.2s ease;
}

.button:hover,
.button:focus-visible {
  transform: translateY(-1px);
}

.button.primary {
  background: linear-gradient(135deg, #ffd84d, #4da3ff);
  color: #03110f;
}

.button.secondary {
  background: rgba(77, 163, 255, 0.12);
  color: #4da3ff;
  border: 1px solid rgba(77, 163, 255, 0.25);
}

.button.ghost {
  background: transparent;
  color: #f5f7fa;
  border: 1px solid rgba(255, 255, 255, 0.16);
}

.hero-visual {
  position: relative;
  min-height: 340px;
  border-radius: 28px;
  background: linear-gradient(135deg, rgba(255, 216, 77, 0.24), rgba(77, 163, 255, 0.18));
  border: 1px solid rgba(77, 163, 255, 0.22);
  padding: 1.2rem;
  display: grid;
  gap: 1rem;
  overflow: hidden;
  box-shadow: inset 0 1px 0 rgba(255,255,255,0.08);
}

.hero-visual::before {
  content: '';
  position: absolute;
  inset: -20% 10% auto auto;
  width: 220px;
  height: 220px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 216, 77, 0.28), transparent 70%);
  filter: blur(8px);
}

.profile-card {
  position: relative;
  z-index: 1;
  border-radius: 24px;
  overflow: hidden;
  border: 1px solid rgba(255,255,255,0.12);
  background: rgba(7, 17, 29, 0.85);
  padding: 0.8rem;
  display: grid;
  gap: 0.6rem;
}

.profile-card img {
  width: 100%;
  border-radius: 18px;
  display: block;
}

.profile-badge {
  display: inline-flex;
  align-self: start;
  padding: 0.45rem 0.7rem;
  border-radius: 999px;
  background: linear-gradient(135deg, #ffd84d, #4da3ff);
  color: #07111D;
  font-size: 0.78rem;
  font-weight: 700;
  width: fit-content;
}

.mini-apps {
  position: relative;
  z-index: 1;
  display: grid;
  gap: 0.7rem;
}

.mini-app-card {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  padding: 0.75rem 0.9rem;
  border-radius: 16px;
  background: rgba(7, 17, 29, 0.8);
  border: 1px solid rgba(255,255,255,0.1);
}

.mini-app-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: linear-gradient(135deg, #ffd84d, #4da3ff);
  box-shadow: 0 0 12px rgba(77, 163, 255, 0.5);
}

.mini-app-card p {
  margin: 0.15rem 0 0;
  color: #8da3bf;
  font-size: 0.84rem;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.9rem;
  margin-top: 1rem;
}

.skill-pill {
  padding: 1rem;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  text-align: center;
  color: #f5f7fa;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
  margin-top: 1rem;
}

.project-card {
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 20px;
  overflow: hidden;
}

.project-visual {
  min-height: 140px;
  display: grid;
  place-items: center;
  background: linear-gradient(135deg, rgba(255, 216, 77, 0.24), rgba(77, 163, 255, 0.18));
  color: #ffd84d;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.project-content {
  padding: 1rem;
}

.tag-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
  margin: 0.7rem 0 1rem;
}

.tag {
  padding: 0.35rem 0.6rem;
  border-radius: 999px;
  background: rgba(77, 163, 255, 0.15);
  color: #a7d2ff;
  font-size: 0.82rem;
}

.project-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
}

.contact-card {
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  gap: 1.5rem;
}

.contact-form {
  display: grid;
  gap: 0.8rem;
}

.contact-form label {
  display: grid;
  gap: 0.4rem;
  color: #e6ebf2;
  font-size: 0.95rem;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  border: 1px solid rgba(255, 255, 255, 0.12);
  background: rgba(255, 255, 255, 0.04);
  color: #f5f7fa;
  border-radius: 12px;
  padding: 0.8rem 0.9rem;
  font: inherit;
}

.contact-form input:focus,
.contact-form textarea:focus {
  outline: 2px solid rgba(77, 163, 255, 0.35);
  border-color: rgba(77, 163, 255, 0.5);
}

.form-message {
  color: #a7d2ff;
  margin: 0;
}

.back-top {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
  border: none;
  border-radius: 999px;
  width: 48px;
  height: 48px;
  background: linear-gradient(135deg, #ffd84d, #4da3ff);
  color: #03110f;
  font-size: 1.2rem;
  cursor: pointer;
  box-shadow: 0 10px 24px rgba(77, 163, 255, 0.25);
}

@media (max-width: 900px) {
  .hero,
  .contact-card {
    grid-template-columns: 1fr;
  }

  .projects-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 780px) {
  .hero-visual {
    min-height: auto;
  }
}

@media (max-width: 680px) {
  .topbar {
    padding: 1rem;
  }

  main {
    width: min(100% - 1rem, 1120px);
  }

  .section-card {
    padding: 1.2rem;
  }

  .hero {
    padding: 1.5rem 1.1rem;
  }

  .skills-grid,
  .projects-grid {
    grid-template-columns: 1fr;
  }

  .nav-links {
    gap: 0.7rem;
  }
}
</style>
