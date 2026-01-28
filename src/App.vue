<script setup>
import { ref } from 'vue'
import ContactDrawer from './components/ContactDrawer.vue'

const drawerOpen = ref(false)

const projects = [
  { name: 'IRYS', category: 'WEB3' },
  { name: 'BREX', category: 'FINANCE' },
  { name: 'PERPLEXITY', category: 'AI' },
  { name: 'LA MARZOCCO', category: 'COMMERCE' },
  { name: 'RRE VENTURES', category: 'VENTURE' },
  { name: 'BREX AI', category: 'FINANCE' },
  { name: 'HYPERBOLIC', category: 'AI & COMPUTE' },
]

const services = ['Brand Strategy', 'Verbal Identity', 'Visual Identity', 'Web Design']
</script>

<template>
  <main class="page-container">
    <header class="header">
      <div class="header-left">
        <div class="icon-circle">✻</div>
        <div class="icon-circle">$</div>
        <div class="icon-circle">✦</div>
      </div>

      <div class="header-center">
        <span>// 01 DESIGN EVERYTHING // 02 ADOPT NEW REALITIES // 03 USE YOUR HEAD</span>
      </div>

      <div class="header-right">
        <button class="contact-pill" @click="drawerOpen = true">CONTACT</button>
      </div>
    </header>

    <section class="hero-section">
      <h1 class="giant-title">STUDIO FREIGHT</h1>
    </section>

    <div class="main-grid">
      <div class="col col-1">
        <div class="section-block">
          <h3 class="label">ABOUT</h3>
          <p class="body-text">
            Studio Freight is an independent creative studio building brands, digital experiences,
            and technology to move missions forward.
          </p>
          <p class="body-text">
            Our clients see us as trusted partners who care as much as they do, which is just a ruse
            because we actually care even more. While our clients work in many industries, they're
            all serious about earning a meaningful place in the lives of their audiences and users.
          </p>
        </div>

        <div class="section-block services">
          <h3 class="label">SERVICES</h3>
          <ul>
            <li v-for="item in services" :key="item">→ {{ item }}</li>
          </ul>
        </div>
      </div>

      <div class="col col-2">
        <div class="col-header">
          <h3 class="label">PROJECTS</h3>
        </div>
        <ul class="project-list">
          <li
            v-for="(p, index) in projects"
            :key="index"
            class="project-row"
            :class="{ active: index === 0 }"
          >
            <span class="p-name"> <span v-if="index === 0" class="dot">●</span> {{ p.name }} </span>
            <span class="p-cat">{{ p.category }}</span>
          </li>
        </ul>
      </div>

      <div class="col col-3">
        <div class="col-header">
          <h3 class="label">PROJECT DETAIL</h3>
          <span class="info-tag">INFO</span>
        </div>

        <div class="image-wrapper">
          <div class="graphic-content">
            <h2 class="graphic-text">IRYS</h2>
            <div class="lightning-bolt">⚡</div>
          </div>
          <button class="enlarge-btn">[+] ENLARGE</button>
        </div>
      </div>
    </div>

    <footer class="footer">
      <div class="foot-col">
        <a href="#" class="cap-link">CAPABILITIES DECK ↓</a>
        <div class="copyright">© 2026</div>
      </div>

      <div class="foot-col">
        <div class="fill-box">Fill</div>
      </div>

      <div class="foot-col links">
        <a href="#">GITHUB</a>
        <a href="#">LENIS</a>
      </div>

      <div class="foot-col links">
        <a href="#">AWWWARDS</a>
        <a href="#">TWITTER</a>
      </div>

      <div class="foot-col links">
        <a href="#">INSTAGRAM</a>
        <a href="#">VIMEO</a>
      </div>

      <div class="foot-col contact-details">
        <span>P: +1 380.238.9363</span>
        <span>E: HELLO@STUDIOFREIGHT.COM</span>
      </div>
    </footer>

    <ContactDrawer :isOpen="drawerOpen" @close="drawerOpen = false" />
  </main>
</template>

<style scoped>
/* --- BASE RESET --- */
.page-container {
  background-color: #050505;
  color: #eaeaea;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  min-height: 100vh;
  width: 100vw;
  overflow-x: hidden;
  display: flex;
  flex-direction: column;
}

/* --- HEADER --- */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 24px;
  border-bottom: 1px solid #333;
}

.header-left {
  display: flex;
  gap: 8px;
}
.icon-circle {
  width: 28px;
  height: 28px;
  border: 1px solid #666;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
}

.header-center {
  font-size: 10px;
  font-weight: 700;
  color: #666;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  display: none;
}
@media (min-width: 1024px) {
  .header-center {
    display: block;
  }
}

.contact-pill {
  background: transparent;
  color: var(--color-neon);
  border: 1px solid var(--color-neon);
  padding: 8px 20px;
  border-radius: 8px;
  font-size: 11px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s;
}
.contact-pill:hover {
  background: #00ff00;
  color: black;
}

/* --- HERO TITLE --- */
.hero-section {
  border-bottom: 1px solid #333;
  padding: 10px 0;
  overflow: hidden;
  display: flex;
  justify-content: center;
}

.giant-title {
  font-size: 11vw;
  font-weight: 900;
  line-height: 0.8;
  margin: 0;
  letter-spacing: -0.04em;
  transform: scaleX(1.15);
  white-space: nowrap;
}

/* --- MAIN GRID --- */
.main-grid {
  display: grid;
  grid-template-columns: 1fr;
  flex: 1;
}
@media (min-width: 1024px) {
  .main-grid {
    grid-template-columns: 1fr 1fr 1.5fr;
  }
}

.col {
  padding: 30px;
  border-bottom: 1px solid #333;
}
@media (min-width: 1024px) {
  .col {
    border-bottom: none;
    border-right: 1px solid #333;
  }
  .col:last-child {
    border-right: none;
  }
}

.label {
  font-size: 12px;
  color: #666;
  font-weight: 800;
  margin-bottom: 24px;
}

/* Col 1 */
.body-text {
  font-size: 16px;
  line-height: 1.4;
  margin-bottom: 30px;
  max-width: 90%;
}
.services ul {
  list-style: none;
  padding: 0;
}
.services li {
  font-size: 16px;
  line-height: 1.6;
}

/* Col 2 */
.project-list {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}
.project-row {
  display: flex;
  justify-content: space-between;
  padding: 15px 0;
  border-bottom: 1px solid #222;
  font-size: 13px;
  font-weight: 700;
  cursor: pointer;
  transition: color 0.2s;
}
.project-row:first-child {
  border-top: 1px solid #222;
}
.project-row:hover,
.project-row.active {
  color: #00ff00;
}
.dot {
  color: #00ff00;
  margin-right: 5px;
}

/* Col 3 */
.col-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}
.info-tag {
  font-size: 10px;
  color: #00ff00;
}

.image-wrapper {
  background: #0a0a0a;
  height: 400px;
  width: 100%;
  border: 1px solid #222;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}
.graphic-text {
  font-size: 60px;
  font-weight: 900;
  font-style: italic;
  letter-spacing: -0.05em;
  color: white;
  margin: 0;
  z-index: 1;
}
.lightning-bolt {
  font-size: 80px;
  position: absolute;
  color: #00ff00;
  opacity: 0.8;
  z-index: 0;
}
.enlarge-btn {
  position: absolute;
  bottom: 15px;
  left: 15px;
  background: transparent;
  border: none;
  color: #00ff00;
  font-size: 10px;
  font-weight: 700;
  cursor: pointer;
}

/* --- FOOTER --- */
.footer {
  border-top: 1px solid #333;
  display: grid;
  grid-template-columns: 1fr 1fr;
  padding: 40px 24px;
  gap: 30px;
}
@media (min-width: 1024px) {
  .footer {
    grid-template-columns: repeat(6, 1fr);
    gap: 10px;
  }
}

.cap-link {
  color: #00ff00;
  font-size: 11px;
  font-weight: 700;
  text-decoration: none;
  display: block;
  margin-bottom: 50px;
}
.copyright {
  color: #666;
  font-size: 11px;
}

.fill-box {
  width: 40px;
  height: 50px;
  background: #ff6600;
  color: white;
  font-size: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.links a {
  display: block;
  color: #eaeaea;
  text-decoration: none;
  font-size: 11px;
  font-weight: 700;
  margin-bottom: 8px;
}
.links a:hover {
  color: #00ff00;
}

.contact-details {
  text-align: right;
  grid-column: span 2;
}
@media (min-width: 1024px) {
  .contact-details {
    grid-column: span 1;
  }
}

.contact-details span {
  display: block;
  font-size: 11px;
  font-weight: 700;
  margin-bottom: 5px;
}
</style>
