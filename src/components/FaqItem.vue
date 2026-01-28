<script setup>
import { ref, watch } from 'vue'
import gsap from 'gsap'
import IconBoxPlus from './icons/IconBoxPlus.vue'

// 1. ACCEPT 'isOpen' FROM PARENT
const props = defineProps({
  title: String,
  content: String,
  isOpen: Boolean,
})

// 2. TELL PARENT WHEN CLICKED
defineEmits(['toggle'])

const answerRef = ref(null)

// 3. WATCH THE PROP FOR CHANGES
watch(
  () => props.isOpen,
  (newVal) => {
    if (newVal) {
      // OPEN: Animate Height AND Opacity
      gsap.to(answerRef.value, {
        height: 'auto',
        opacity: 1, // <--- THIS WAS MISSING
        duration: 0.4,
        ease: 'power2.out',
      })
    } else {
      // CLOSE: Animate Height AND Opacity back to 0
      gsap.to(answerRef.value, {
        height: 0,
        opacity: 0, // <--- THIS WAS MISSING
        duration: 0.3,
        ease: 'power2.in',
      })
    }
  },
)
</script>

<template>
  <div
    class="faq-item"
    :class="{ active: isOpen }"
    @click="$emit('toggle')"
    role="button"
    :aria-expanded="isOpen"
  >
    <div class="faq-header">
      <span class="faq-title">{{ title }}</span>

      <div class="icon-wrapper">
        <IconBoxPlus />
      </div>
    </div>

    <div class="faq-body" ref="answerRef">
      <div class="answer-inner">
        <p>{{ content }}</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.faq-item {
  border-top: 1px solid var(--color-grey);
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;
}

.faq-item:last-child {
  border-bottom: 1px solid var(--color-grey);
}

.faq-header {
  padding: 18px 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.faq-title {
  font-size: 14px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.01em;
  font-family: 'Neue Montreal', sans-serif;
  color: var(--color-white);
  transition: color 0.2s;
}

.icon-wrapper {
  width: 25px;
  height: 25px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-neon);
  transition: color 0.3s ease;
}

/* .center-plus {
  transform-origin: center;
  transform-box: fill-box;
  transition: transform 0.4s ease;
} */

.faq-item.active :deep(.center-plus) {
  transform: rotate(45deg);
}

.faq-item.active .icon-wrapper {
  color: var(--color-neon);
}

.faq-item.active .center-plus {
  transform: rotate(45deg);
}

.faq-item:hover .icon-wrapper {
  color: var(--color-neon);
}

.faq-body {
  height: 0;
  opacity: 0;
  overflow: hidden;
}

.answer-inner {
  padding-bottom: 20px;
}

.faq-body p {
  font-size: 16px;
  line-height: 1.5;
  color: var(--color-cream);
  font-family: 'Neue Montreal', sans-serif;
}
::selection {
  background: var(--color-white);
  color: var(--color-black);
}
</style>
