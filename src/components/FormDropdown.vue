<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const props = defineProps({
  label: String,
  options: Array,
  modelValue: { type: String, default: '' },
  error: { type: Boolean, default: false },
})

const emit = defineEmits(['update:modelValue'])

const isOpen = ref(false)
const dropdownRef = ref(null)

const selected = computed(() => props.modelValue)

const toggle = () => (isOpen.value = !isOpen.value)

const select = (opt) => {
  emit('update:modelValue', opt)
  isOpen.value = false
}

const handleClickOutside = (e) => {
  if (!dropdownRef.value) return
  if (!dropdownRef.value.contains(e.target)) isOpen.value = false
}

onMounted(() => document.addEventListener('pointerdown', handleClickOutside))
onBeforeUnmount(() => document.removeEventListener('pointerdown', handleClickOutside))
</script>

<template>
  <div ref="dropdownRef" class="dropdown-wrapper" @click.stop>
    <label>{{ label }}</label>

    <div
      class="select-box"
      :class="{
        active: isOpen,
        filled: selected,
        error: error,
      }"
      @click.stop="toggle"
    >
      <span :class="{ 'has-value': selected }">{{ selected || 'SELECT ONE' }}</span>
      <svg class="arrow" width="10" height="6" viewBox="0 0 10 6" fill="none">
        <path d="M5 6L0 0H10L5 6Z" fill="currentColor" />
      </svg>
    </div>

    <transition name="fade">
      <ul v-if="isOpen" class="options-list" @click.stop>
        <li v-for="opt in options" :key="opt" @click.stop="select(opt)">
          {{ opt }}
        </li>
      </ul>
    </transition>
  </div>
</template>

<style scoped>
.dropdown-wrapper {
  position: relative;
  width: 100%;
  margin-bottom: 0px;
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

.select-box {
  border: 1px solid var(--color-grey);
  padding: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: 'Neue Montreal', sans-serif;
  font-weight: 700;
  cursor: pointer;
  transition: border-color 0.2s;
  font-size: 16px;
  text-transform: uppercase;
  color: var(--color-grey);
  border-radius: 10px;
}

.select-box.filled {
  border-color: var(--color-neon);
  color: var(--color-cream);
}

.select-box.error {
  border-color: red !important;
}

.has-value {
  color: var(--color-white);
}

.arrow {
  transition: transform 0.3s ease;
  fill: currentColor;
}

.select-box.active .arrow {
  transform: rotate(180deg);
}

.options-list {
  position: absolute;
  top: 100%;
  left: 0;
  width: 100%;
  background: var(--color-black);
  border: 1px solid var(--color-grey);
  border-top: none;
  list-style: none;
  z-index: 50;
  max-height: 110px;
  border-radius: 10px;
}

.options-list li {
  padding: 4px 14px;
  font-size: 16px;
  font-family: 'Neue Montreal', sans-serif;
  font-weight: 700;
  text-transform: uppercase;
  color: var(--color-cream);
  border-bottom: 1px solid #222;
  cursor: pointer;
  transition: all 0.2s;
}

.options-list li:hover {
  background: var(--color-cream);
  color: var(--color-black);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
