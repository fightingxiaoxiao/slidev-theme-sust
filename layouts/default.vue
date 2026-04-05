<template>
  <div class="slidev-layout">
    <img class="layout-logo" src="../assets/SUST-h.svg" />
    <slot />
  </div>
</template>

<script setup lang="ts">
import { onMounted, onUpdated } from 'vue'

function updateScrollIndicators() {
  document.querySelectorAll('.slidev-code').forEach((el) => {
    const code = el as HTMLElement
    const wrapper = code.closest('.slidev-code-wrapper') as HTMLElement | null
    if (!wrapper) return

    const scrollable = code.scrollHeight > code.clientHeight + 4
    const atBottom = code.scrollTop + code.clientHeight >= code.scrollHeight - 4
    wrapper.classList.toggle('has-scroll-down', scrollable && !atBottom)

    if (!(code as any)._scrollBound) {
      code.addEventListener('scroll', updateScrollIndicators, { passive: true })
      ;(code as any)._scrollBound = true
    }
  })
}

onMounted(() => setTimeout(updateScrollIndicators, 150))
onUpdated(() => setTimeout(updateScrollIndicators, 150))
</script>
