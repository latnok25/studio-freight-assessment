<script setup>
import { ref, watch, computed } from 'vue'
import gsap from 'gsap'
import Dropdown from './FormDropdown.vue'
import FaqItem from './FaqItem.vue'

const props = defineProps({
  isOpen: Boolean,
})

const budget = ref('')
const submitAttempted = ref(false)
const showSuccess = ref(false)

const errors = computed(() => {
  return {
    firstName: !firstName.value,
    lastName: !lastName.value,
    company: !company.value,
    email: !email.value || !isEmailValid.value,
    timeline: !timeline.value,
    budget: !budget.value,
    projectTypes: selectedTypes.value.length === 0,
  }
})

const hasErrors = computed(() => Object.values(errors.value).some(Boolean))

const handleSubmit = () => {
  submitAttempted.value = true
  if (hasErrors.value) return
  showSuccess.value = true
}

const projectDescription = ref('')
const timeline = ref('')
const referral = ref('')
const favorite = ref('')

const firstName = ref('')
const lastName = ref('')
const company = ref('')
const email = ref('')

const isEmailValid = computed(() => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return emailRegex.test(email.value)
})

const emit = defineEmits(['close'])

const drawerRef = ref(null)
const overlayRef = ref(null)
const selectedTypes = ref([])

// Toggle Project Types (Pills)
const toggleType = (type) => {
  if (selectedTypes.value.includes(type)) {
    selectedTypes.value = selectedTypes.value.filter((t) => t !== type)
  } else {
    selectedTypes.value.push(type)
  }
}

// Close Function to use emit properly
const closeDrawer = () => {
  emit('close')
}

const faqData = [
  {
    title: 'JOB INQUIRIES',
    content:
      'Send us your portfolio, tell us about yourself, and share why you\'re interested in Studio Freight at hello@studiofreight.com. Please put "Job Inquiry: Role" in the subject line.',
  },
  {
    title: 'PRESS INQUIRIES',
    content:
      'Looking to say bad things about Studio Freight? Go here. Looking to say nice things Reach out to press@studiofreight.com.',
  },
  {
    title: 'COLLABORATOR INQUIRIES',
    content:
      "Let's work together. If you're a freelancer, studio, or agency wanting to collaborate on projects, hit us with your wild ideas at hello@studiofreight.com.",
  },
  {
    title: 'FOOD RECOMMENDATIONS',
    content:
      "If you’re in Columbus, we recommend Sycamore, The Pearl, and Momo Ghar. In New York City, check out Los Tacos No. 1, Ivan Ramen, and Sarge's. In Mar del Plata, don't miss Sarasanegro or Caldo.",
  },
]

// 2. TRACK WHICH ONE IS OPEN (null = all closed)
const activeIndex = ref(null)

// 3. TOGGLE LOGIC
const handleToggle = (index) => {
  // If clicking the one that is ALREADY open, close it (set to null)
  if (activeIndex.value === index) {
    activeIndex.value = null
  } else {
    // Otherwise, open the new one
    activeIndex.value = index
  }
}

// Animation Watcher
watch(
  () => props.isOpen,
  (newVal) => {
    if (newVal) {
      // OPEN
      gsap.set(drawerRef.value, { x: '100%' })
      gsap.to(overlayRef.value, { autoAlpha: 1, duration: 0.6 })
      gsap.to(drawerRef.value, {
        x: '0%',
        duration: 0.8,
        ease: 'power3.out',
      })
      document.body.style.overflow = 'hidden'
    } else {
      // CLOSE
      gsap.to(drawerRef.value, {
        x: '100%',
        duration: 0.6,
        ease: 'power3.in',
      })
      gsap.to(overlayRef.value, { autoAlpha: 0, duration: 0.4, delay: 0.2 })
      document.body.style.overflow = ''
    }
  },
)

const budgetOptions = ['LESS THAN $40K', 'MORE THAN $40K', 'MORE THAN $100K', 'MORE THAN $200K']
const projectTypes = ['BRAND', 'WEBSITE', 'ART DIRECTION', 'CAMPAIGN', 'OTHER']
</script>

<template>
  <div class="drawer-container">
    <div ref="overlayRef" class="overlay" @click="closeDrawer"></div>

    <div ref="drawerRef" class="drawer">
      <div class="header">
        <span class="corner-plus left">+</span>
        <div class="header-line"></div>
        <span class="corner-plus right">+</span>
        <button class="close-btn" @click="closeDrawer">CLOSE</button>
      </div>

      <div class="content">
        <div v-if="showSuccess">
          <div class="status">THANKS FOR REACHING OUT</div>

          <p class="intro">
            While you anxiously await our reply, you can play
            <span style="color: var(--color-neon)">this game</span>
            we built for Lunchbox, create ASCII art with
            <span style="color: var(--color-neon)">Aniso</span>, or get in the zone with our latest
            <span style="color: var(--color-neon)">playlist</span>. We’ll be in touch soon.
          </p>
        </div>
        <div v-else>
          <div class="status">PROJECT INQUIRY</div>
          <p class="intro">
            Hey! We’d love to learn about what you're working towards to ensure we're a good fit. As
            a next step, please review the details below and submit our "Ship It" form.
            <br /><br />
            <strong>Timing.</strong> We're an independent creative studio dedicated to top-caliber
            outcomes, so we work with full devotion for a few select clients at a time such that
            inquiries with rushed timelines are generally not possible. <br /><br />
            <strong>Scope.</strong> We mostly focus on brand strategy, visual identity, website
            design and development, and campaign. We're open to other requests (!) but generally
            want to work on the biggest opportunities — we don’t often take on projects needing
            quick fixes or incremental improvements. <br /><br />
            <strong>Budget.</strong> While budgets vary based on deliverables, timelines, and
            stakes, our smallest engagements typically begin at $80k and more comprehensive
            offerings can extend up to $250k+. If your expectations are different, please don't be
            discouraged from continuing the conversation and sharing any budget limitations.
          </p>

          <div class="form-row">
            <div class="field">
              <label>FIRST NAME*</label>
              <input
                v-model.trim="firstName"
                type="text"
                placeholder="TYPE HERE"
                :class="{
                  active: firstName,
                  error: submitAttempted && errors.firstName,
                }"
              />
            </div>

            <div class="field">
              <label>LAST NAME*</label>
              <input
                v-model.trim="lastName"
                type="text"
                placeholder="TYPE HERE"
                :class="{
                  active: lastName,
                  error: submitAttempted && errors.lastName,
                }"
              />
            </div>
          </div>

          <div class="form-row">
            <div class="field">
              <label>COMPANY NAME*</label>
              <input
                v-model.trim="company"
                type="text"
                placeholder="TYPE HERE"
                :class="{
                  active: company,
                  error: submitAttempted && errors.company,
                }"
              />
            </div>

            <div class="field">
              <label>YOUR EMAIL*</label>
              <input
                v-model.trim="email"
                type="email"
                placeholder="TYPE HERE"
                :class="{
                  active: email && isEmailValid,
                  error: submitAttempted && errors.email,
                }"
              />
            </div>
          </div>

          <div class="field full">
            <label>SELECT ALL PROJECT TYPES THAT APPLY*</label>

            <div class="pills-container" :class="{ error: submitAttempted && errors.projectTypes }">
              <button
                v-for="type in projectTypes"
                :key="type"
                class="pill"
                :class="{ active: selectedTypes.includes(type) }"
                type="button"
                @click="toggleType(type)"
              >
                {{ type }}
              </button>
            </div>
          </div>

          <div class="field full">
            <label>PROJECT DESCRIPTION</label>
            <textarea
              v-model.trim="projectDescription"
              placeholder="Type here..."
              :class="{ active: projectDescription }"
            ></textarea>
          </div>

          <div class="form-row">
            <Dropdown
              v-model="budget"
              label="BUDGET EXPECTATION*"
              :options="budgetOptions"
              :error="submitAttempted && errors.budget"
            />

            <div class="field">
              <label>TIMELINE EXPECTATION*</label>
              <input
                v-model.trim="timeline"
                type="text"
                placeholder="TYPE HERE"
                :class="{
                  active: timeline,
                  error: submitAttempted && errors.timeline,
                }"
              />
            </div>
          </div>

          <div class="form-row">
            <div class="field">
              <label>HOW DID YOU FIND US?</label>
              <input
                v-model.trim="referral"
                type="text"
                placeholder="TYPE HERE"
                :class="{ active: referral }"
              />
            </div>

            <div class="field">
              <label>FAVORITE MOVIE OR ALBUM</label>
              <input
                v-model.trim="favorite"
                type="text"
                placeholder="TYPE HERE"
                :class="{ active: favorite }"
              />
            </div>
          </div>

          <button class="submit-btn" type="button" @click="handleSubmit">LFG</button>

          <div class="faq-section">
            <div class="faq-label">FAQ</div>

            <FaqItem
              v-for="(item, index) in faqData"
              :key="index"
              :title="item.title"
              :content="item.content"
              :is-open="activeIndex === index"
              @toggle="handleToggle(index)"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.drawer-container {
  position: fixed;
  inset: 0;
  z-index: 999;
  pointer-events: none;
}

.overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.7);
  opacity: 0;
  visibility: hidden;
  pointer-events: auto;
}

.drawer {
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  width: 640px;
  max-width: 100vw;
  background: var(--color-black);
  display: flex;
  flex-direction: column;
  pointer-events: auto;
  transform: translateX(100%);
}

.header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: var(--color-black);
  padding: 24px 32px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-line {
  position: absolute;
  bottom: 0;
  left: 32px;
  right: 32px;
  height: 1px;
  background: var(--color-grey);
}

.corner-plus {
  position: absolute;
  bottom: -9px;
  font-size: 20px;
  color: var(--color-grey);
  font-weight: 400;
  line-height: 1;
}

.corner-plus.left {
  left: 12px;
}

.corner-plus.right {
  right: 12px;
}

.status {
  margin-top: 10px;
  font-size: 14px;
  font-weight: 700;
  color: var(--color-grey);
  letter-spacing: 1%;
  height: 18px;
  font-family: 'Neue Montreal', sans-serif;
}

.dot {
  margin-right: 6px;
}

.close-btn {
  color: var(--color-neon);
  border: 1px solid var(--color-neon);
  padding: 4px 8px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 700;
  font-family: 'Neue Montreal', sans-serif;
  font-style: normal;
  cursor: pointer;
  transition: all 0.2s;
  text-transform: uppercase;
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
}

.close-btn:hover {
  background: var(--color-neon);
  border-color: var(--color-neon);
  color: var(--color-black);
}

.content {
  flex: 1;
  overflow-y: auto;
  padding: 20px 12px;
}

.intro {
  margin-top: 20px;
  font-size: 14px;
  line-height: 140%;
  color: var(--color-cream);
  margin-bottom: 48px;
  font-weight: 400;
  font-family: 'Neue Montreal', sans-serif;
  font-style: normal;
  letter-spacing: 1%;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 20px;
}

.field {
  width: 100%;
  margin-bottom: 0px;
}

.field.full {
  margin-bottom: 20px;
}

label {
  display: block;
  font-size: 10px;
  font-weight: 400;
  font-family: 'Messina Sans Mono', sans-serif;
  color: var(--color-grey);
  line-height: 1.25;
  margin-bottom: 8px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

input,
textarea {
  width: 100%;
  background: transparent;
  border: 1px solid var(--color-grey);
  padding: 10px;
  font-family: 'Neue Montreal', sans-serif;
  font-weight: 700;
  font-size: 16px;
  line-height: 1.1; /* 110% */
  letter-spacing: 0.01em; /* 1% */
  text-transform: uppercase;
  color: var(--color-cream);
  transition: border-color 0.2s;
  border-radius: 10px;
}

input.active,
textarea.active,
.field.full textarea.active {
  background: transparent;
  border-color: var(--color-neon);
}

input.error,
textarea.error {
  border-color: red !important;
}

.pills-container.error .pill {
  border-color: red !important;
  color: red !important;
}

.field.full textarea {
  width: 100%;
  height: 177px;
  border-radius: 8px;
  border: 1px solid var(--color-grey);
  font-family: 'Neue Montreal', sans-serif;
  font-weight: 400;
  font-size: 16px;
  line-height: 1.4;
  letter-spacing: 0.01em;
  text-transform: none;
  padding: 14px;
  resize: none;
}

.field.full textarea::placeholder {
  font-family: 'Neue Montreal', sans-serif;
  font-weight: 400;
  font-style: normal;
  font-size: 16px;
  text-transform: none;
  line-height: 1.4;
  letter-spacing: 0.01em;
  color: var(--color-grey);
  opacity: 1;
}

textarea {
  height: 120px;
  resize: none;
}

.pills-container {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
}

.pill {
  border: 1px solid var(--color-grey);
  padding: 13px 16px;
  border-radius: 50px;
  font-size: 14px;
  font-weight: 700;
  font-family: 'Neue Montreal', sans-serif;
  text-transform: uppercase;
  cursor: pointer;
  transition: all 0.2s;
}

.pill:hover {
  background: transparent;
  border-color: var(--color-neon);
  color: var(--color-neon);
}

.pill.active {
  background: transparent;
  border-color: var(--color-neon);
  color: var(--color-neon);
}

.submit-btn {
  width: 100%;
  padding: 13px;
  border: 1px solid var(--color-neon);
  color: var(--color-neon);
  font-weight: 900;
  font-size: 14px;
  text-transform: uppercase;
  text-align: center;
  font-family: 'Neue Montreal', sans-serif;
  cursor: pointer;
  margin: 5px 0 50px 0;
  transition: all 0.2s;
  border-radius: 10px;
}

.submit-btn:hover {
  background: var(--color-neon);
  color: var(--color-black);
}

.faq-section {
  margin-bottom: 70px;
}

.faq-label {
  font-size: 14px;
  font-weight: 700;
  color: var(--color-grey);
  margin-bottom: 24px;
  letter-spacing: 1%;
  text-transform: uppercase;
  font-family: 'Neue Montreal', sans-serif;
}
</style>
