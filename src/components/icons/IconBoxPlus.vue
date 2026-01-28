<template>
  <svg
    width="25"
    height="25"
    viewBox="0 0 25 25"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    class="icon-svg"
  >
    <path d="M10.5 0.5H0.5V10.5" stroke="currentColor" />
    <path d="M14.5 0.5H24.5V10.5" stroke="currentColor" />
    <path d="M14.5 24.5L24.5 24.5L24.5 14.5" stroke="currentColor" />
    <path d="M10.5 24.5L0.5 24.5L0.500001 14.5" stroke="currentColor" />

    <g class="center-plus">
      <path d="M12.5 6.5V18.5" stroke="currentColor" />
      <path d="M18.5 12.5L6.5 12.5" stroke="currentColor" />
    </g>
  </svg>
</template>

<style scoped>
.center-plus {
  transform-origin: center;
  transform-box: fill-box;
  transition: transform 0.4s ease;
}
</style>
